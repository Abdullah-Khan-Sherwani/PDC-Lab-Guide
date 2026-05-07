# Lab 7 — GPGPU Theory
### General-Purpose Computing on Graphics Processing Units

> This lab was entirely conceptual. No code was written. These ideas are the foundation for CUDA (Lab 8).

---

## What is GPGPU?

**GPGPU** = General-Purpose computing on Graphics Processing Units. It means using a GPU — originally designed only for drawing pixels — to run scientific, mathematical, or data-parallel computations that have nothing to do with graphics.

GPUs are effective for GPGPU because they contain thousands of small processing cores designed to do the same operation on many data items at once.

---

## Two Key Attributes That Map Well to GPUs

The article identified two properties a computation must have to benefit from a GPU:

### 1. Data Parallelism
The **same operation** is applied to many independent data elements simultaneously. If you need to do the exact same math on a million numbers, a GPU can run it all at once.

**Example:** Multiply every pixel in a 4K image by 1.2 (brighten) — each pixel is independent, same operation, runs on millions of pixels at once.

### 2. Independence (Few Dependencies)
Each element's computation should NOT depend on the result of another element's computation. Dependencies force sequential execution, which kills GPU parallelism.

**Example:** A simple array sum is hard to parallelize because `sum[i]` depends on `sum[i-1]`. A simple array square is easy because `result[i] = input[i]^2` depends on nothing else.

---

## Arithmetic Intensity

**Definition:**
```
Arithmetic Intensity = (Number of arithmetic operations performed) / (Number of bytes transferred from memory)
```

**Why it matters:**
GPUs allocate far more transistors to arithmetic units than to memory. They can execute trillions of floating-point operations per second, but their memory bandwidth (speed of reading/writing data) is comparatively limited.

- **High arithmetic intensity** = many operations per byte loaded → GPU stays busy computing → **GPUs excel here**
- **Low arithmetic intensity** = mostly just copying/reading data, little computation → bottleneck is memory bandwidth, not compute → **GPU advantage is small**

**Concrete examples:**

| Computation | Intensity | Suitable for GPU? |
|---|---|---|
| Matrix multiplication (NxN) | O(N³) work, O(N²) data = high | Yes — excellent |
| Array element squaring | 1 op per element = low | Somewhat — overhead may not be worth it for small N |
| Array copy (memcpy) | 0 ops per element = zero | No |
| Neural network training | Very high | Yes — this is why GPUs dominate ML |

---

## GPU vs CPU Architecture

| Property | CPU | GPU |
|---|---|---|
| Core count | 4–32 large, complex cores | Thousands of small, simple cores |
| Clock speed | 3–5 GHz per core | ~1–2 GHz per core |
| Optimization | **Latency**: finish one task as fast as possible | **Throughput**: finish as many tasks as possible simultaneously |
| Memory | Large RAM (GB–TB), lower bandwidth | Smaller VRAM (GB), very high bandwidth |
| Branching | Excellent (branch prediction, out-of-order execution) | Poor (divergent branches kill performance) |
| Best for | Sequential logic, OS, databases, anything with complex control flow | Uniform data-parallel computation |

**Key mental model:** A CPU is a racing car — incredibly fast on a straight road but can only carry one passenger. A GPU is a bus — slower per passenger but carries thousands at once.

---

## Gather vs Scatter

These describe two communication patterns between processing elements and memory.

### Gather
A processing element **reads** (pulls in) data from multiple locations to compute its single output. The processor is the collector.

```
Memory:  [A] [B] [C] [D] [E]
           ↓   ↓   ↓
Processor: reads A, C, E → computes result
```

- **GPUs support gather well** — fragment/pixel processors can read from any texture coordinate.
- **Example:** Blending neighboring pixels together (each output pixel reads from several input pixels).

### Scatter
A processing element **writes** (pushes out) its result to multiple memory locations. The processor is the broadcaster.

```
Processor: computes value
                ↓   ↓   ↓
Memory:  [ ] [X] [ ] [X] [X]  ← writes to various locations
```

- **GPUs have limited scatter support** — fragment processors cannot decide where to write; the output location is fixed before the shader runs.
- **Vertex processors** can scatter (they transform vertex positions).
- **Example:** Particle physics — one particle needs to contribute its force to many neighbors.

**Practical implication for CUDA:** Scatter is possible in CUDA via global memory writes and atomics, but must be handled carefully to avoid race conditions.

---

## Vertex Processors vs Fragment Processors (Historical Context)

Before CUDA (pre-2007), GPGPU was done by hacking the graphics pipeline. Understanding this explains why CUDA was revolutionary.

### Vertex Processor
- Processes each vertex (3D point) in a mesh.
- Runs once per input vertex.
- Can **scatter** (change where the vertex goes), but **cannot gather** (cannot read from other vertices or textures freely).
- GPU analogy: like a function that maps one input to one output, but can change the output address.

### Fragment Processor (Pixel Shader)
- Processes each pixel/fragment after rasterization.
- Runs once per pixel.
- Can **gather** (read from textures at any coordinate), but **cannot scatter** (output is always to the fixed pixel position).
- Output location is determined by the rasterizer BEFORE the shader runs — the shader cannot change where it writes.
- **GPU analogy for CPU:** Fragment Programs ≈ CPU inner loop body; GPU Textures ≈ CPU arrays.

**Why this mattered:** GPGPU before CUDA meant expressing all computation as pixel shading — forcing your math into a model that outputs colors. This was awkward. CUDA eliminated this restriction.

---

## Render-to-Texture (GPU Feedback Loop)

In the pre-CUDA graphics programming model:

1. Run a fragment shader that computes something and **renders to a texture** (writes output to a texture buffer instead of the screen).
2. Use that texture as **input** to the next shader pass.

This is the GPU equivalent of one computation pass feeding the next — like writing to an array in one loop pass and reading it in the next. Without this, multi-step computation was impossible on a GPU.

**CUDA equivalent:** Simply use global memory. Write results in one kernel, launch the next kernel to read them. Much cleaner.

---

## Reduction on GPU — Why It's Hard

A **reduction** takes N elements and combines them into one value (e.g., sum, max, min).

**On a CPU:** Trivial — one loop, one accumulator.

**On a GPU:** Hard because:
1. Thousands of threads all need to contribute to one answer.
2. Threads within a block can synchronize and share via shared memory, but threads across blocks cannot directly communicate.
3. Requires **O(log N) steps** using a tree structure.

**Pre-CUDA approach (graphics pipeline):** Required O(log N) rendering passes, alternating between two render targets. Each pass halved the number of elements. Very complex to implement.

**CUDA approach:** Use `atomicAdd` / `atomicMax` for simple reductions, or use shared-memory tree reduction within blocks followed by a second kernel, or use `thrust::reduce`.

---

## Summary: What to Know for the Exam

1. **Two GPU-suitable properties:** Data parallelism + Independence.
2. **Arithmetic intensity formula** and why high intensity = good for GPU.
3. **Gather vs Scatter** — gather reads from many places; scatter writes to many places. GPUs support gather well, scatter poorly (in old model).
4. **CPU = latency-optimized, GPU = throughput-optimized.**
5. **Fragment programs ≈ CPU inner loops; Textures ≈ CPU arrays.**
6. **Render-to-texture** = GPU feedback for multi-step computation.
7. **Reduction on GPU** requires O(log N) passes / atomic operations.
