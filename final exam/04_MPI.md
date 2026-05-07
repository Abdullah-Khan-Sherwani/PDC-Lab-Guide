# Lab 10 — MPI (Message Passing Interface)

---

## Theory

### What is MPI?

MPI is a **standard** (not a language) for writing distributed-memory parallel programs. Each MPI process has its own private memory — processes communicate by explicitly sending and receiving messages. It runs on clusters (many machines), unlike OpenMP which is limited to a single shared-memory machine.

### Key Concepts

| Term | Meaning |
|---|---|
| **Process** | An independent program instance with its own memory |
| **Rank** | Unique integer ID assigned to each process (0-indexed) |
| **Communicator** | A group of processes that can communicate. `MPI_COMM_WORLD` = all processes |
| **Point-to-Point** | Communication between exactly two specific processes |
| **Collective** | Communication involving all processes in a communicator simultaneously |
| **Blocking** | Function does not return until the operation is complete |
| **Non-blocking** | Function returns immediately; operation continues in background |

### How MPI Programs Are Compiled and Run

```bash
# Compile
mpicc -o myprog myprog.c

# Run with 4 processes
mpirun -np 4 ./myprog
```

Every process runs the **same program** (SPMD — Single Program Multiple Data). The `rank` tells each process who it is and what data to work on.

---

## Initialization and Finalization

### `MPI_Init(int *argc, char ***argv)`

```c
#include <mpi.h>

int main(int argc, char *argv[]) {
    MPI_Init(&argc, &argv);
    // ... all MPI code goes here ...
    MPI_Finalize();
    return 0;
}
```

**What it does:** Initializes the MPI execution environment. Sets up internal communication infrastructure.  
**Must be called:** Before any other MPI function.  
**Arguments:** Pass pointers to `main`'s `argc` and `argv`.

---

### `MPI_Finalize()`

```c
MPI_Finalize();
```

**What it does:** Cleans up all MPI resources. After this, no MPI functions may be called.  
**Must be called:** As the last MPI function, by every process before it exits.  
**Note:** It is a collective call — all processes must call it.

---

## Process Identity

### `MPI_Comm_rank(MPI_Comm comm, int *rank)`

```c
int rank;
MPI_Comm_rank(MPI_COMM_WORLD, &rank);
printf("I am process %d\n", rank);
```

**What it does:** Gets the rank (ID) of the calling process within the communicator.  
**Arguments:**
- `comm` — the communicator (always `MPI_COMM_WORLD` for now)
- `rank` — output: integer 0 to size-1 identifying this process
**When to use:** Called by every process to find out "who am I?" — used to decide what data to process.

---

### `MPI_Comm_size(MPI_Comm comm, int *size)`

```c
int size;
MPI_Comm_size(MPI_COMM_WORLD, &size);
printf("Total processes: %d\n", size);
```

**What it does:** Gets the total number of processes in the communicator.  
**When to use:** To know how many workers exist — used for dividing work, computing chunk sizes, etc.

---

### `MPI_Get_processor_name(char *name, int *resultlen)`

```c
char name[MPI_MAX_PROCESSOR_NAME];
int len;
MPI_Get_processor_name(name, &len);
printf("Running on node: %s\n", name);
```

**What it does:** Gets the name of the physical machine (hostname) the calling process is running on.  
**When to use:** To verify that processes are distributed across different nodes in a cluster (Lab 10 Task 5).

---

## Point-to-Point Communication

Point-to-point means exactly one sender and one receiver.

### `MPI_Send(void *buf, int count, MPI_Datatype dtype, int dest, int tag, MPI_Comm comm)`

```c
int data = 42;
MPI_Send(&data, 1, MPI_INT, 1, 0, MPI_COMM_WORLD);
// Sends 1 integer (value 42) to process rank 1, with tag 0
```

**What it does:** Sends a message. Blocks until the send buffer can be reused (either the message was copied to a system buffer or the receiver has started receiving).  
**Arguments:**
- `buf` — pointer to data to send
- `count` — number of elements
- `dtype` — MPI datatype (see table below)
- `dest` — rank of the destination process
- `tag` — integer label for the message (used to match sends/receives; use 0 if you don't care)
- `comm` — communicator (`MPI_COMM_WORLD`)

---

### `MPI_Recv(void *buf, int count, MPI_Datatype dtype, int source, int tag, MPI_Comm comm, MPI_Status *status)`

```c
int data;
MPI_Status status;
MPI_Recv(&data, 1, MPI_INT, 0, 0, MPI_COMM_WORLD, &status);
// Receive 1 integer from process rank 0, with tag 0
```

**What it does:** Receives a message. Blocks until a matching message arrives.  
**Arguments:**
- `buf` — buffer to store received data
- `count` — maximum number of elements to receive
- `dtype` — expected MPI datatype
- `source` — rank of sender; use `MPI_ANY_SOURCE` to accept from anyone
- `tag` — expected tag; use `MPI_ANY_TAG` to accept any tag
- `comm` — communicator
- `status` — output struct containing: `status.MPI_SOURCE` (who actually sent), `status.MPI_TAG`, etc.; pass `MPI_STATUS_IGNORE` if you don't need it

---

### MPI Datatypes

| C Type | MPI Datatype |
|---|---|
| `int` | `MPI_INT` |
| `float` | `MPI_FLOAT` |
| `double` | `MPI_DOUBLE` |
| `char` | `MPI_CHAR` |
| `long` | `MPI_LONG` |
| Custom struct | `MPI_Type_create_struct(...)` |

---

### `MPI_Sendrecv(sendbuf, sendcount, sendtype, dest, sendtag, recvbuf, recvcount, recvtype, source, recvtag, comm, status)`

```c
MPI_Sendrecv(send_buf, 1, MPI_INT, right_neighbor, 0,
             recv_buf, 1, MPI_INT, left_neighbor,  0,
             MPI_COMM_WORLD, MPI_STATUS_IGNORE);
```

**What it does:** Performs a send and receive simultaneously in a single call. Avoids deadlock that can occur when processes all try to `MPI_Send` before `MPI_Recv`.  
**When to use:** Ring/grid patterns where every process must send to a neighbor AND receive from a neighbor. If all processes call `MPI_Send` first, no one is receiving — deadlock. `MPI_Sendrecv` solves this.

---

## Non-Blocking Communication

Non-blocking calls return immediately — the actual communication happens in the background. This allows you to **overlap communication with computation**.

### `MPI_Isend(buf, count, dtype, dest, tag, comm, MPI_Request *request)`

```c
MPI_Request send_req;
char message[256];
sprintf(message, "Hello from rank %d", rank);
MPI_Isend(message, strlen(message)+1, MPI_CHAR, dest, 1, MPI_COMM_WORLD, &send_req);
// Returns immediately — send happens in background
// Do other work here...
MPI_Wait(&send_req, MPI_STATUS_IGNORE);  // Wait for send to complete before reusing buffer
```

**What it does:** Initiates a non-blocking send. Returns an `MPI_Request` handle to track completion.  
**When to use:** When you want to start a send and do other computation while the message is in transit.

---

### `MPI_Irecv(buf, count, dtype, source, tag, comm, MPI_Request *request)`

```c
MPI_Request recv_req;
char buf[256];
MPI_Irecv(buf, 256, MPI_CHAR, source, 1, MPI_COMM_WORLD, &recv_req);
// Returns immediately — receive is pending
// Do other work here...
MPI_Wait(&recv_req, MPI_STATUS_IGNORE);  // Wait for message to arrive
// Now buf contains the received data
```

**What it does:** Initiates a non-blocking receive. Returns an `MPI_Request` handle.  
**When to use:** Same rationale as `MPI_Isend` — overlap communication with computation.

---

### `MPI_Wait(MPI_Request *request, MPI_Status *status)`

```c
MPI_Wait(&send_req, MPI_STATUS_IGNORE);
MPI_Wait(&recv_req, MPI_STATUS_IGNORE);
```

**What it does:** Blocks until the non-blocking operation associated with `request` completes.  
**When to use:** After `MPI_Isend` / `MPI_Irecv`, before accessing the buffer (to ensure the operation is done).

---

### `MPI_Waitall(int count, MPI_Request *requests, MPI_Status *statuses)`

```c
MPI_Request reqs[2] = {send_req, recv_req};
MPI_Waitall(2, reqs, MPI_STATUSES_IGNORE);
```

**What it does:** Waits for ALL requests in the array to complete.  
**When to use:** When you have multiple pending non-blocking operations and need all of them done before continuing.

---

## Collective Communication

Collective operations involve **all processes** in the communicator simultaneously. Every process in the communicator must call the same collective function — if one skips it, all others will block forever.

### `MPI_Bcast(void *buf, int count, MPI_Datatype dtype, int root, MPI_Comm comm)`

```c
int data;
if (rank == 0) data = 42;   // Only root has the value

MPI_Bcast(&data, 1, MPI_INT, 0, MPI_COMM_WORLD);
// After this, all processes have data == 42
```

**What it does:** The root process sends its buffer to ALL processes. Everyone calls `MPI_Bcast` — root sends, others receive.  
**Arguments:**
- `buf` — root sends from here; all others receive into here (same buffer)
- `root` — rank of the process that broadcasts the data
**When to use:** Sharing configuration, parameters, or input size with all workers. "One process tells everyone."

```
Process 0: [42] → Bcast → Process 0: [42]
                        → Process 1: [42]
                        → Process 2: [42]
                        → Process 3: [42]
```

---

### `MPI_Scatter(sendbuf, sendcount, sendtype, recvbuf, recvcount, recvtype, root, comm)`

```c
int scatter_data[4] = {0, 10, 20, 30};  // Only exists on root (rank 0)
int my_chunk;

MPI_Scatter(scatter_data, 1, MPI_INT,   // Send 1 int per process from scatter_data
            &my_chunk, 1, MPI_INT,       // Each process receives into my_chunk
            0, MPI_COMM_WORLD);
// Process 0 gets 0, process 1 gets 10, process 2 gets 20, process 3 gets 30
```

**What it does:** Root divides its array into equal chunks and sends one chunk to each process (including itself).  
**When to use:** Distributing work — "give each worker its piece of the data."

```
Root [0, 10, 20, 30] → Process 0: [0]
                      → Process 1: [10]
                      → Process 2: [20]
                      → Process 3: [30]
```

---

### `MPI_Gather(sendbuf, sendcount, sendtype, recvbuf, recvcount, recvtype, root, comm)`

```c
int my_result = rank * 100;   // Each process has a result
int all_results[4];            // Only root needs this

MPI_Gather(&my_result, 1, MPI_INT,    // Each sends 1 int
           all_results, 1, MPI_INT,   // Root collects into all_results
           0, MPI_COMM_WORLD);
// Root now has: all_results = [0, 100, 200, 300]
```

**What it does:** Each process sends its data to the root, which collects it all in order.  
**When to use:** After parallel work, collect results from all workers back to root. The inverse of Scatter.

```
Process 0: [0]   →
Process 1: [100] →  Root collects: [0, 100, 200, 300]
Process 2: [200] →
Process 3: [300] →
```

---

### `MPI_Reduce(sendbuf, recvbuf, count, dtype, op, root, comm)`

```c
int local_sum = rank * 10;   // Each process has a local value
int global_sum;              // Result only needed at root

MPI_Reduce(&local_sum, &global_sum, 1, MPI_INT, MPI_SUM, 0, MPI_COMM_WORLD);
// Root now has global_sum = 0+10+20+30 = 60
```

**What it does:** Combines all processes' values into one result at the root using the given operation.  
**Common operations:**

| Op | Meaning |
|---|---|
| `MPI_SUM` | Sum all values |
| `MPI_MAX` | Maximum value |
| `MPI_MIN` | Minimum value |
| `MPI_PROD` | Product of all values |
| `MPI_LAND` | Logical AND |
| `MPI_LOR` | Logical OR |

**When to use:** Computing a global aggregate — total sum, global maximum, count of results across all workers.

```
Process 0: [0]  →
Process 1: [10] → MPI_Reduce(SUM) → Root gets [60]
Process 2: [20] →
Process 3: [30] →
```

---

### `MPI_Reduce_scatter(sendbuf, recvbuf, recvcounts, dtype, op, comm)`

```c
int send_data[4] = {rank+0, rank+1, rank+2, rank+3};
int recv_result[1];
int recv_counts[4] = {1, 1, 1, 1};  // Each process gets 1 element

MPI_Reduce_scatter(send_data, recv_result, recv_counts, MPI_INT, MPI_SUM, MPI_COMM_WORLD);
// Process i gets the sum of send_data[i] from all processes
```

**What it does:** Reduces an array (like `MPI_Reduce`) then scatters the results so each process gets its portion. Combines Reduce + Scatter in one efficient call.  
**When to use:** When the reduced result is a vector and each process only needs a slice of it.

---

### `MPI_Barrier(MPI_Comm comm)`

```c
MPI_Barrier(MPI_COMM_WORLD);
// All processes synchronize here before continuing
```

**What it does:** No process moves past this line until ALL processes in the communicator have called it.  
**When to use:** When you need to ensure all processes have completed some phase before any starts the next phase (e.g., all workers finish writing results before the master reads them).

---

### **[BEGINNER EXTRA]** `MPI_Allreduce(sendbuf, recvbuf, count, dtype, op, comm)`

```c
int local = rank * 5;
int global;
MPI_Allreduce(&local, &global, 1, MPI_INT, MPI_SUM, MPI_COMM_WORLD);
// EVERY process gets global = total sum (not just root)
```

**What it does:** Like `MPI_Reduce` but the result is available at ALL processes, not just root.  
**When to use:** When every worker needs the global result to make a decision — e.g., checking global convergence in iterative algorithms.

---

### **[BEGINNER EXTRA]** `MPI_Allgather(sendbuf, sendcount, sendtype, recvbuf, recvcount, recvtype, comm)`

```c
int my_val = rank;
int all_vals[4];
MPI_Allgather(&my_val, 1, MPI_INT, all_vals, 1, MPI_INT, MPI_COMM_WORLD);
// ALL processes have all_vals = [0, 1, 2, 3]
```

**What it does:** Like `MPI_Gather` but the gathered result goes to ALL processes.  
**When to use:** When every process needs everyone else's value — e.g., sharing local sums so every process can compute percentages.

---

## Custom Derived Datatypes

When you need to send a C struct, you must describe its layout to MPI so it can pack/unpack it correctly across different machines.

### `MPI_Type_create_struct(count, blocklengths, displacements, types, newtype)`

```c
typedef struct {
    int sensor_id;       // offset 0
    float temperature;   // offset 4 (after int)
    char status[20];     // offset 8 (after int+float)
} SensorData;

int block_lengths[3]    = {1,            1,             20};
MPI_Aint displacements[3] = {0,          sizeof(int),   sizeof(int)+sizeof(float)};
MPI_Datatype types[3]   = {MPI_INT, MPI_FLOAT,     MPI_CHAR};
MPI_Datatype sensor_type;

MPI_Type_create_struct(3, block_lengths, displacements, types, &sensor_type);
MPI_Type_commit(&sensor_type);

// Now use it in Send/Recv:
MPI_Send(&task, 1, sensor_type, dest, 0, MPI_COMM_WORLD);
MPI_Recv(&task, 1, sensor_type, src,  0, MPI_COMM_WORLD, MPI_STATUS_IGNORE);
```

**What it does:** Creates a new MPI datatype that describes the layout of your struct.  
**Arguments:**
- `count` — number of blocks (fields) in the struct
- `blocklengths` — array: how many elements in each field
- `displacements` — array: byte offset of each field from the start of the struct
- `types` — array: MPI datatype of each field
- `newtype` — output: your new custom MPI datatype

---

### `MPI_Type_commit(MPI_Datatype *datatype)`

```c
MPI_Type_commit(&sensor_type);
```

**What it does:** Finalizes the datatype so it can be used in communication. Must be called after `MPI_Type_create_struct` and before using the type in `MPI_Send`/`MPI_Recv`.

---

### `MPI_Type_free(MPI_Datatype *datatype)`

```c
MPI_Type_free(&sensor_type);
```

**What it does:** Releases the custom datatype. Call when done using it, before `MPI_Finalize`.

---

## Virtual Topologies (Cartesian Grid)

MPI can organize processes into logical grid shapes to simplify neighbor-finding in structured computations.

### `MPI_Dims_create(int nnodes, int ndims, int dims[])`

```c
int dims[2] = {0, 0};  // 0 means "let MPI decide"
MPI_Dims_create(4, 2, dims);
// With 4 processes: dims = {2, 2} → 2×2 grid
```

**What it does:** Suggests optimal grid dimensions for `nnodes` processes in `ndims` dimensions. Pass `0` for dimensions you want MPI to choose automatically.

---

### `MPI_Cart_create(comm, ndims, dims, periods, reorder, newcomm)`

```c
int dims[2] = {2, 2};
int periods[2] = {1, 1};  // 1 = wrap-around (torus), 0 = no wrap
int reorder = 1;
MPI_Comm cart_comm;

MPI_Cart_create(MPI_COMM_WORLD, 2, dims, periods, reorder, &cart_comm);
```

**What it does:** Creates a new communicator with Cartesian topology. Each process gets 2D grid coordinates.  
**`periods`:** Whether the grid wraps around (torus topology). With `periods={1,1}`, the rightmost column's right neighbor is the leftmost column.

---

### `MPI_Cart_shift(comm, direction, disp, rank_source, rank_dest)`

```c
int up, down, left, right;
MPI_Cart_shift(cart_comm, 0, 1, &up,   &down);   // Shift in dimension 0
MPI_Cart_shift(cart_comm, 1, 1, &left, &right);  // Shift in dimension 1
```

**What it does:** Returns the ranks of the neighbors in the given direction. Handles wrap-around automatically if the topology is periodic.  
**When to use:** In grid-based computations (stencils, simulations) to find which process to send/receive from in each direction. Eliminates manual rank calculation.

---

## The Farm Skeleton in MPI (Lab 10 Task 3)

The Master-Worker (Farm) pattern in MPI:

```
Master (rank 0):
  1. Send tasks to all workers
  2. When a worker replies, send it the next task
  3. When all tasks done, send termination signals (-1)

Worker (rank > 0):
  1. Receive task
  2. If task == termination signal, break
  3. Process task, send result to master
  4. Go to step 1
```

**Termination signal pattern:** A special value (like `sensor_id = -1`) signals "no more work." Workers check for this and exit cleanly.

---

## MPI Quick Reference

| Function | Purpose |
|---|---|
| `MPI_Init(&argc, &argv)` | Initialize MPI |
| `MPI_Finalize()` | Shutdown MPI |
| `MPI_Comm_rank(comm, &rank)` | Get my rank |
| `MPI_Comm_size(comm, &size)` | Get total processes |
| `MPI_Send(buf, n, type, dest, tag, comm)` | Blocking send |
| `MPI_Recv(buf, n, type, src, tag, comm, &status)` | Blocking receive |
| `MPI_Sendrecv(...)` | Combined send+receive (avoids deadlock) |
| `MPI_Isend(buf, n, type, dest, tag, comm, &req)` | Non-blocking send |
| `MPI_Irecv(buf, n, type, src, tag, comm, &req)` | Non-blocking receive |
| `MPI_Wait(&req, &status)` | Wait for one non-blocking op |
| `MPI_Waitall(n, reqs, statuses)` | Wait for all non-blocking ops |
| `MPI_Bcast(buf, n, type, root, comm)` | One → All broadcast |
| `MPI_Scatter(sbuf, sn, st, rbuf, rn, rt, root, comm)` | Root → chunks to all |
| `MPI_Gather(sbuf, sn, st, rbuf, rn, rt, root, comm)` | All → root collect |
| `MPI_Reduce(sbuf, rbuf, n, type, op, root, comm)` | All → root aggregate |
| `MPI_Allreduce(sbuf, rbuf, n, type, op, comm)` | Reduce result to ALL |
| `MPI_Barrier(comm)` | Synchronize all processes |
| `MPI_Type_create_struct(...)` | Define custom struct type |
| `MPI_Type_commit(&type)` | Activate custom type |
| `MPI_Type_free(&type)` | Free custom type |
| `MPI_Cart_create(...)` | Create Cartesian topology |
| `MPI_Cart_shift(...)` | Find grid neighbors |
| `MPI_STATUS_IGNORE` | Ignore status output |
| `MPI_ANY_SOURCE` | Receive from any sender |
| `MPI_ANY_TAG` | Receive any tag |
