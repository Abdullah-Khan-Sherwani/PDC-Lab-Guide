# PDC Final Exam — Study Guide Index
### Labs 7 through 12

---

> **Legend used in all files:**
> - Normal entries = functions/constructs directly used in lab code
> - **[BEGINNER EXTRA]** = NOT in lab code, but closely related and beginner-friendly — may appear on exam

---

## Files in This Folder

| File | Lab | Topic |
|------|-----|-------|
| [01_GPGPU_Theory.md](01_GPGPU_Theory.md) | Lab 7 | GPGPU concepts, arithmetic intensity, gather/scatter |
| [02_CUDA_Programming.md](02_CUDA_Programming.md) | Lab 8 | CUDA kernels, memory, threads, Thrust, CuBLAS |
| [03_IPC.md](03_IPC.md) | Lab 9 | Pipes, Shared Memory, Message Queues, Sockets |
| [04_MPI.md](04_MPI.md) | Lab 10 | MPI point-to-point, collective, custom types, topology |
| [05_Distributed_Theory.md](05_Distributed_Theory.md) | Lab 11 | Lamport clocks, Vector clocks, Two-Generals, Byzantine |
| [06_Hadoop_Spark.md](06_Hadoop_Spark.md) | Lab 12 | HDFS, MapReduce, Spark RDDs, DataFrames, MLlib |

---

## Quick Exam Tips

- **Lab 8 (CUDA):** Know the global index formula `i = blockIdx.x * blockDim.x + threadIdx.x`, the `if (i < n)` guard, `cudaMalloc/cudaMemcpy/cudaFree`, and `__syncthreads()`.
- **Lab 9 (IPC):** Know the difference between pipes, shared memory, message queues, and sockets. Know `fork()`, `pipe()`, `shmget/shmat`, `msgsnd/msgrcv`, `socket/bind/listen/accept`.
- **Lab 10 (MPI):** Know `MPI_Init/Finalize`, `MPI_Send/Recv`, `MPI_Isend/Irecv/Wait`, and the four collectives: `Bcast`, `Scatter`, `Gather`, `Reduce`.
- **Lab 11 (Theory):** Know the Lamport clock rules, Vector clock rules, and what "concurrent" means for each. Know Two-Generals impossibility and Byzantine N >= 3f+1.
- **Lab 12 (Spark):** Know the RDD operations (`map`, `filter`, `flatMap`, `reduceByKey`), actions (`collect`, `count`), and the MapReduce word-count pattern.
