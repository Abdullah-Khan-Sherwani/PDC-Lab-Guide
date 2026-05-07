# Lab 8 — CUDA Programming

---

## Theory

### Host and Device

| Term | Meaning |
|---|---|
| **Host** | The CPU and its RAM. Regular C code runs here. |
| **Device** | The GPU and its VRAM. Kernels run here. |

Data must be **explicitly moved** between host and device memory using `cudaMemcpy`. They cannot directly access each other's memory.

### Thread Hierarchy

CUDA organizes threads in a two-level hierarchy:

```
Grid  (the entire launch)
 └── Blocks  (groups of threads on one SM)
      └── Threads  (individual execution units)
```

- **Thread:** Runs one instance of your kernel. Identified by `threadIdx`.
- **Block:** Group of threads sharing the same Streaming Multiprocessor (SM) and shared memory. Threads within a block can synchronize with `__syncthreads()`.
- **Grid:** All the blocks launched for one kernel call.

### The Global Index Formula

The most important line in CUDA — used in almost every kernel:

```c
int i = blockIdx.x * blockDim.x + threadIdx.x;
```

This converts a thread's position in the grid hierarchy into a unique flat index so it knows which array element to work on.

**The `if (i < n)` guard:**
When you launch more threads than data elements (ceiling division), the extra threads must be prevented from accessing out-of-bounds memory:

```c
__global__ void kernel(int *data, int n) {
    int i = blockIdx.x * blockDim.x + threadIdx.x;
    if (i < n) {          // ALWAYS include this
        data[i] *= 2;
    }
}
```

---

## Function Qualifiers

These keywords go before a function declaration to tell CUDA where it runs and from where it can be called.

### `__global__`

```c
__global__ void addArrays(int *a, int *b, int *c, int n) {
    int i = blockIdx.x * blockDim.x + threadIdx.x;
    if (i < n) c[i] = a[i] + b[i];
}
```

**Runs on:** GPU (device).  
**Called from:** CPU (host) only — via `<<<...>>>` syntax.  
**Must return:** `void` (kernels never return values).  
**When to use:** Every function you want to run in parallel on the GPU. This is the core CUDA construct.

---

### `__device__`

```c
__device__ int square(int x) { return x * x; }

__global__ void kernel(int *data, int n) {
    int i = blockIdx.x * blockDim.x + threadIdx.x;
    if (i < n) data[i] = square(data[i]);  // call __device__ from __global__
}
```

**Runs on:** GPU.  
**Called from:** GPU code only (`__global__` or other `__device__` functions).  
**When to use:** Helper functions you want to call from inside a kernel — for code organization.

---

### `__host__`

```c
__host__ void regularCpuFunction() { ... }
```

**Runs on:** CPU.  
**Called from:** CPU only.  
**Note:** All normal C functions are implicitly `__host__`. You rarely need to write it explicitly.

---

### `__shared__`

```c
__global__ void useSharedMemory(int *input, int *output) {
    __shared__ int tile[256];   // Fast memory shared by all threads in this block

    int tid = threadIdx.x;
    tile[tid] = input[tid];     // Load from slow global memory to fast shared memory

    __syncthreads();            // Wait for all threads to finish loading

    output[tid] = tile[tid] * 2;
}
```

**What it is:** Declares a variable in **shared memory** — a small, very fast scratchpad shared by all threads within the same block.  
**Why use it:** Global memory (GPU VRAM) has ~200 cycle latency. Shared memory has ~4 cycle latency — ~50x faster. Load data once into shared memory, operate on it many times.  
**Scope:** Lives only for the duration of the block. Different blocks have independent copies.  
**Size limit:** ~48 KB per block total.  
**When to use:** When multiple threads in the same block read the same global memory locations — load it into shared memory once instead of many times.

---

## Built-in Variables (Read-Only Inside Kernels)

### `threadIdx.x` / `.y` / `.z`

```c
int local_id = threadIdx.x;  // This thread's ID within its block (0-indexed)
```

**What it is:** Index of the current thread within its block.  
**Range:** 0 to `blockDim.x - 1`.  
**Use for:** Indexing shared memory, identifying which thread-local work to do.

---

### `blockIdx.x` / `.y` / `.z`

```c
int block_id = blockIdx.x;  // Which block is currently executing (0-indexed)
```

**What it is:** Index of the current block within the grid.  
**Use for:** Combined with `threadIdx` and `blockDim` to compute the global array index.

---

### `blockDim.x` / `.y` / `.z`

```c
int tpb = blockDim.x;  // Threads per block (constant for all blocks)
```

**What it is:** Number of threads per block in dimension x.  
**Use for:** The global index formula and grid-stride loops.

---

### `gridDim.x` / `.y` / `.z`

```c
int total_blocks = gridDim.x;
```

**What it is:** Total number of blocks in the grid.  
**Use for:** Grid-stride loops: `stride = blockDim.x * gridDim.x`.

---

## Kernel Launch Syntax

```c
myKernel<<<blocksPerGrid, threadsPerBlock>>>(arg1, arg2, arg3);
```

The `<<<...>>>` is the **execution configuration**:
- **First argument:** Number of blocks in the grid (int or `dim3`).
- **Second argument:** Number of threads per block (int or `dim3`).

**Standard formula to cover N elements:**
```c
int threadsPerBlock = 256;                              // Multiple of 32 (warp size)
int blocksPerGrid = (N + threadsPerBlock - 1) / threadsPerBlock;  // Ceiling division
myKernel<<<blocksPerGrid, threadsPerBlock>>>(d_data, N);
```

**Why ceiling division?** For N=1000, threadsPerBlock=256:
- `1000 / 256 = 3` (only 768 threads — misses last 232 elements!)
- `(1000 + 256 - 1) / 256 = 4` (1024 threads — covers all, extra 24 handled by `if(i<n)`)

---

### `dim3` — 2D/3D Grid Configuration

```c
dim3 threads(16, 16);                     // 16×16 = 256 threads per block
dim3 blocks((N+15)/16, (M+15)/16);        // Enough blocks to cover N×M matrix

matMulKernel<<<blocks, threads>>>(d_A, d_B, d_C, N);
```

**What it is:** A struct with `.x`, `.y`, `.z` fields for specifying 2D or 3D configurations.  
**When to use:** For 2D data (matrices). The global 2D index is:
```c
int row = blockIdx.y * blockDim.y + threadIdx.y;
int col = blockIdx.x * blockDim.x + threadIdx.x;
```

---

## Memory Management

### `cudaMalloc(void **devPtr, size_t size)`

```c
int *d_array;
cudaMalloc(&d_array, N * sizeof(int));
```

**What it does:** Allocates `size` bytes on the GPU (device memory).  
**Arguments:**
- `devPtr` — address of your GPU pointer (note: double pointer `**`)
- `size` — bytes to allocate (always use `N * sizeof(type)`)
**When to use:** Before copying data to GPU or using GPU memory in a kernel. GPU's `malloc`.  
**Important:** GPU and CPU memory are separate — you cannot use a CPU pointer on the GPU or vice versa.

---

### `cudaFree(void *devPtr)`

```c
cudaFree(d_array);
```

**What it does:** Frees GPU memory previously allocated with `cudaMalloc`.  
**When to use:** After you are done with GPU data. GPU's `free`.

---

### `cudaMemcpy(void *dst, const void *src, size_t count, cudaMemcpyKind kind)`

```c
// CPU → GPU
cudaMemcpy(d_input, h_input, N * sizeof(int), cudaMemcpyHostToDevice);

// GPU → CPU
cudaMemcpy(h_output, d_output, N * sizeof(int), cudaMemcpyDeviceToHost);
```

**What it does:** Copies `count` bytes between host and device memory.  
**Arguments:**
- `dst` — destination pointer
- `src` — source pointer
- `count` — bytes to copy
- `kind` — direction flag:
  - `cudaMemcpyHostToDevice` — CPU RAM → GPU VRAM
  - `cudaMemcpyDeviceToHost` — GPU VRAM → CPU RAM
  - `cudaMemcpyDeviceToDevice` — GPU to GPU (within same device)
**When to use:**
- BEFORE a kernel launch: copy input data from CPU to GPU.
- AFTER a kernel launch (and after `cudaDeviceSynchronize`): copy results back to CPU.
**Note:** Synchronous by default — CPU waits until the copy finishes.

---

### `cudaDeviceSynchronize()`

```c
myKernel<<<blocks, threads>>>(d_data, N);
cudaDeviceSynchronize();   // Block CPU here until GPU finishes
cudaMemcpy(h_result, d_result, N*sizeof(int), cudaMemcpyDeviceToHost);
```

**What it does:** Blocks the CPU until all previously issued GPU operations (kernels, async copies) have completed.  
**Why needed:** Kernel launches are **asynchronous** — the CPU immediately continues after `<<<>>>` without waiting. If you copy results back before the kernel finishes, you get garbage data.  
**When to use:** After a kernel launch and before reading GPU results back to the CPU.

---

## Synchronization Inside Kernels

### `__syncthreads()`

```c
__global__ void kernel(int *input, int *output) {
    __shared__ int tile[256];
    tile[threadIdx.x] = input[threadIdx.x];   // All threads write to shared memory

    __syncthreads();   // BARRIER: wait for ALL threads in block to finish writing

    // Now safe to read neighbors — they have definitely been written
    if (threadIdx.x > 0)
        output[threadIdx.x] = tile[threadIdx.x] + tile[threadIdx.x - 1];
}
```

**What it does:** Acts as a barrier for all threads in the same block. No thread passes this line until every thread in the block has reached it.  
**When to use:** After writing to shared memory and before reading from it — prevents a thread from reading a value another thread hasn't written yet.  
**Scope:** Block-level only. Cannot synchronize threads across different blocks.  
**Critical rule:** Every thread in the block MUST reach `__syncthreads()`. Never put it inside a conditional (`if`) that only some threads execute — this causes a deadlock where some threads wait forever.

---

## Atomic Operations

Atomic operations perform a **read-modify-write as one indivisible hardware instruction**. No other thread can interrupt between the read and the write.

Without atomics:
```
Thread A reads counter=5
Thread B reads counter=5   ← reads BEFORE A writes
Thread A writes counter=6
Thread B writes counter=6  ← overwrites A's update! Counter should be 7
```

With atomics:
```
Thread A atomically increments: counter 5→6
Thread B atomically increments: counter 6→7
Correct result: 7
```

### `atomicAdd(int *address, int val)`

```c
__global__ void countEvens(int *data, int *count, int n) {
    int i = blockIdx.x * blockDim.x + threadIdx.x;
    if (i < n && data[i] % 2 == 0)
        atomicAdd(count, 1);  // Safe parallel increment
}
```

**What it does:** Atomically performs `*address += val`. Returns old value.  
**When to use:** Counting or summing into a single location from many threads simultaneously.

---

### `atomicMax(int *address, int val)`

```c
// Initialize before kernel launch:
int startVal = INT_MIN;
cudaMemcpy(d_max, &startVal, sizeof(int), cudaMemcpyHostToDevice);

// Inside kernel:
atomicMax(d_max, in[i]);
```

**What it does:** Atomically performs `*address = max(*address, val)`. Returns old value.  
**When to use:** Finding the maximum value across all threads (Lab 8 Task 4).  
**Pattern:** Initialize the result to `INT_MIN` before the kernel, then each thread atomically proposes its value.

---

### **[BEGINNER EXTRA]** `atomicMin(int *address, int val)`

```c
atomicMin(d_min, in[i]);
```

**What it does:** Atomically performs `*address = min(*address, val)`.  
**When to use:** Finding the minimum value across all threads. Initialize result to `INT_MAX` before the kernel.

---

### **[BEGINNER EXTRA]** `atomicSub(int *address, int val)`

```c
atomicSub(counter, 1);
```

**What it does:** Atomically subtracts `val` from `*address`. Equivalent to `atomicAdd(addr, -val)`.

---

## Grid-Stride Loop Pattern

```c
__global__ void kernel(int *data, int n) {
    int i = blockIdx.x * blockDim.x + threadIdx.x;
    int stride = blockDim.x * gridDim.x;  // Total number of threads launched

    for (int idx = i; idx < n; idx += stride) {
        data[idx] *= 2;
    }
}
```

**What it does:** Instead of each thread handling exactly one element, each thread handles every element separated by `stride` (the total thread count).  
**When to use:** When the number of threads launched is LESS than the number of data elements (Lab 8 Task 1b — 100 threads for 999 elements).  
**Advantage:** The kernel works correctly regardless of how many threads you launch. Removing the need for exact block/thread count calculation.

---

## Full Workflow Example

```c
int N = 4096;
int *h_a, *h_b, *h_c;          // Host arrays
int *d_a, *d_b, *d_c;          // Device arrays

// 1. Allocate host memory
h_a = (int*)malloc(N * sizeof(int));
h_b = (int*)malloc(N * sizeof(int));
h_c = (int*)malloc(N * sizeof(int));

// 2. Initialize host data
for (int i = 0; i < N; i++) { h_a[i] = i; h_b[i] = i*2; }

// 3. Allocate device memory
cudaMalloc(&d_a, N * sizeof(int));
cudaMalloc(&d_b, N * sizeof(int));
cudaMalloc(&d_c, N * sizeof(int));

// 4. Copy host → device
cudaMemcpy(d_a, h_a, N * sizeof(int), cudaMemcpyHostToDevice);
cudaMemcpy(d_b, h_b, N * sizeof(int), cudaMemcpyHostToDevice);

// 5. Launch kernel
int threads = 256;
int blocks = (N + threads - 1) / threads;
addArrays<<<blocks, threads>>>(d_a, d_b, d_c, N);

// 6. Wait for GPU
cudaDeviceSynchronize();

// 7. Copy device → host
cudaMemcpy(h_c, d_c, N * sizeof(int), cudaMemcpyDeviceToHost);

// 8. Free device memory
cudaFree(d_a); cudaFree(d_b); cudaFree(d_c);

// 9. Free host memory
free(h_a); free(h_b); free(h_c);
```

---

## Thrust Library

Thrust is a high-level CUDA library providing GPU-accelerated algorithms with an STL-like interface. You get parallelism without writing kernels.

### `thrust::device_vector<T>`

```c
#include <thrust/device_vector.h>

thrust::device_vector<int> d_vec = {8, 3, 1, 6};
// OR copy from host vector:
thrust::host_vector<int> h(N);
thrust::device_vector<int> d = h;   // Automatically copies to GPU
```

**What it is:** A dynamic array in GPU memory. Automatically handles `cudaMalloc` and `cudaFree`.  
**When to use:** When using Thrust algorithms — no manual memory management needed.

---

### `thrust::host_vector<T>`

```c
thrust::host_vector<int> h(N, 0);  // CPU vector of N zeros
```

**What it is:** Like `std::vector` but compatible with Thrust. Lives in CPU RAM.

---

### `thrust::sort(begin, end)`

```c
thrust::device_vector<int> d = {5, 2, 8, 1, 9, 3};
thrust::sort(d.begin(), d.end());   // Sorted on GPU
// d is now: {1, 2, 3, 5, 8, 9}
```

**What it does:** Sorts elements in ascending order on the GPU.  
**When to use:** Sorting large arrays — far faster than CPU sort for large N. Used in Lab 8 Task 5.

---

### **[BEGINNER EXTRA]** `thrust::reduce(begin, end, init, op)`

```c
#include <thrust/reduce.h>
int sum = thrust::reduce(d_vec.begin(), d_vec.end(), 0, thrust::plus<int>());
int maxval = thrust::reduce(d_vec.begin(), d_vec.end(), INT_MIN, thrust::maximum<int>());
```

**What it does:** Reduces all elements to a single value using the given binary operation.  
**Arguments:** start iterator, end iterator, initial value, binary operation (`thrust::plus`, `thrust::maximum`, `thrust::minimum`, etc.)  
**When to use:** Summing or finding max/min of a GPU vector without writing a reduction kernel.

---

### **[BEGINNER EXTRA]** `thrust::transform(in_begin, in_end, out_begin, op)`

```c
#include <thrust/transform.h>
thrust::transform(d_in.begin(), d_in.end(), d_out.begin(), thrust::negate<int>());
// Negates every element: [1, 2, 3] → [-1, -2, -3]
```

**What it does:** Applies a unary operation to every element — the GPU equivalent of the Map skeleton.  
**When to use:** Transforming every element of a GPU array in parallel without writing a kernel.

---

## CuBLAS — GPU-Accelerated Linear Algebra

CuBLAS provides hand-tuned implementations of BLAS operations (Basic Linear Algebra Subprograms) on the GPU.

### `cublasCreate(cublasHandle_t *handle)`

```c
#include <cublas_v2.h>

cublasHandle_t handle;
cublasCreate(&handle);
```

**What it does:** Initializes the cuBLAS library and creates a context handle.  
**Must be called before** any other cuBLAS function.  
**The handle** is passed to every subsequent cuBLAS function call.

---

### `cublasDestroy(cublasHandle_t handle)`

```c
cublasDestroy(handle);
```

**What it does:** Releases all resources held by the cuBLAS handle.  
**When to use:** At the end of your program, after all cuBLAS calls are done.

---

### `cublasSgemm(handle, transa, transb, m, n, k, alpha, A, lda, B, ldb, beta, C, ldc)`

```c
const float alpha = 1.0f, beta = 0.0f;
cublasSgemm(handle,
    CUBLAS_OP_N, CUBLAS_OP_N,  // Do not transpose A or B
    N, N, N,                    // m=N, n=N, k=N (square matrices)
    &alpha,                     // C = alpha * A*B + beta * C
    d_A, N,                     // A and its leading dimension
    d_B, N,                     // B and its leading dimension
    &beta,
    d_C, N);                    // C and its leading dimension
```

**What it does:** Computes `C = alpha * A * B + beta * C` where A is M×K, B is K×N, C is M×N. The `S` in `Sgemm` means single-precision float.  
**Key arguments:**
- `transa / transb` — `CUBLAS_OP_N` = no transpose; `CUBLAS_OP_T` = transpose
- `m, n, k` — dimensions: rows of C, cols of C, shared inner dimension
- `alpha, beta` — scalars; use `1.0f` and `0.0f` for plain C = A*B
- `lda, ldb, ldc` — leading dimensions (= number of rows for column-major storage)
**When to use:** Any time you need fast matrix multiplication. cuBLAS is heavily optimized and will beat any hand-written kernel.

---

## CuPy — GPU NumPy (Python)

CuPy is a Python library that mirrors NumPy's API but runs on the GPU.

```python
import cupy as cp

A = cp.random.rand(1000, 1000).astype(cp.float32)   # GPU array
B = cp.random.rand(1000, 1000).astype(cp.float32)

C = cp.matmul(A, B)                                  # Matrix multiply on GPU
cp.cuda.Stream.null.synchronize()                    # Wait for GPU to finish
```

**When to use:** When you already write NumPy code and want GPU acceleration — minimal code change required.

---

## Quick CUDA Reference Card

| Item | Purpose |
|---|---|
| `__global__` | Kernel: called from CPU, runs on GPU |
| `__device__` | GPU helper function, called from GPU |
| `__shared__` | Fast per-block shared memory variable |
| `threadIdx.x` | Thread's local ID within its block |
| `blockIdx.x` | Block's ID within the grid |
| `blockDim.x` | Threads per block |
| `gridDim.x` | Blocks per grid |
| `<<<blocks, threads>>>` | Kernel launch syntax |
| `dim3` | 2D/3D block/grid dimensions |
| `cudaMalloc(&ptr, size)` | Allocate GPU memory |
| `cudaMemcpy(dst, src, size, kind)` | Transfer data CPU↔GPU |
| `cudaFree(ptr)` | Free GPU memory |
| `cudaDeviceSynchronize()` | Wait for GPU to finish |
| `__syncthreads()` | Sync all threads in a block |
| `atomicAdd(ptr, val)` | Thread-safe addition |
| `atomicMax(ptr, val)` | Thread-safe max |
| `thrust::sort(begin, end)` | GPU sort |
| `thrust::reduce(begin, end, init, op)` | GPU reduce |
| `cublasCreate(&handle)` | Init cuBLAS |
| `cublasSgemm(...)` | GPU matrix multiply |
