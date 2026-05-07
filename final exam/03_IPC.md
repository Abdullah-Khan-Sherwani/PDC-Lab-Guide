# Lab 9 — Inter-Process Communication (IPC)

---

## Theory

### What is IPC?

Processes have completely **isolated address spaces** — one process cannot simply read another process's memory. IPC provides controlled mechanisms to exchange data between processes.

### The Four IPC Mechanisms in This Lab

| Mechanism | Direction | Speed | Persistence | Use when |
|---|---|---|---|---|
| **Pipes** | One-way (bidirectional requires 2 pipes) | Fast | Gone when closed | Simple parent↔child data passing |
| **Shared Memory** | Bidirectional (shared buffer) | Fastest (no copy) | Until explicitly deleted | Large data, minimal overhead |
| **Message Queues** | Bidirectional (typed messages) | Medium | Until explicitly deleted | Structured messages, multiple types |
| **Unix Sockets** | Bidirectional (stream) | Medium-Fast | Until closed | Unrelated processes, network-style API |

### Process vs Thread

- A **thread** lives inside a process and shares its memory automatically.
- A **process** is an independent program with its own memory space. IPC is needed to communicate between processes.
- `fork()` creates a new process (child) — a copy of the parent. They have separate memory after forking, but share file descriptors created before `fork()`.

---

## Process Control Functions

### `fork()`

```c
#include <unistd.h>

pid_t pid = fork();

if (pid == 0) {
    // This code runs in the CHILD process
    printf("I am the child, my PID is %d\n", getpid());
} else if (pid > 0) {
    // This code runs in the PARENT process
    // pid holds the child's PID
    printf("I am the parent, child PID is %d\n", pid);
} else {
    // pid == -1 means error
    perror("fork failed");
}
```

**What it does:** Creates a new child process that is an exact copy of the calling (parent) process. Both processes continue execution from the line after `fork()`.  
**Returns:** `0` inside the child, child's PID inside the parent, `-1` on error.  
**When to use:** Whenever you need a new independent process. Called before every IPC setup in Lab 9.  
**Key fact:** File descriptors (pipes, sockets) created BEFORE `fork()` are inherited by the child — this is how IPC works.

---

### `wait(NULL)` / `waitpid(pid, status, options)`

```c
#include <sys/wait.h>

wait(NULL);               // Block until ANY child terminates
waitpid(pid, NULL, 0);    // Block until SPECIFIC child (pid) terminates
```

**What `wait` does:** Blocks the parent until one of its child processes exits. Cleans up the child's entry in the process table (prevents zombie processes).  
**When to use:** In the parent after forking, to wait for the child to finish before the parent reads IPC results or exits.  
**Why important for IPC:** Without `wait`, the parent might read from shared memory or a pipe before the child has written to it.

---

### **[BEGINNER EXTRA]** `exit(int status)`

```c
exit(0);   // 0 = success, non-zero = error
```

**What it does:** Terminates the calling process immediately with the given exit code.  
**When to use:** In a child process after it finishes work — signals the parent's `wait()` to unblock.

---

## Pipes

A pipe is a **unidirectional, buffered byte stream** between two processes. Data written at the write end comes out the read end in FIFO order. Pipes work between related processes (parent-child or siblings created from the same parent).

### `pipe(int fd[2])`

```c
#include <unistd.h>

int fd[2];
pipe(fd);
// fd[0] = read end  (you read from this)
// fd[1] = write end (you write to this)
```

**What it does:** Creates a pipe and fills `fd[0]` (read) and `fd[1]` (write) with file descriptors.  
**When to use:** Before `fork()`, so both parent and child inherit both ends. Then each process closes the end it doesn't need.

**Two-pipe bidirectional pattern (Lab 9 a1):**
```c
int p2c[2];  // parent writes, child reads
int c2p[2];  // child writes, parent reads
pipe(p2c);
pipe(c2p);

if (fork() == 0) {  // Child
    close(p2c[1]);  close(c2p[0]);   // Close unused ends
    // read from p2c[0], write to c2p[1]
} else {            // Parent
    close(p2c[0]);  close(c2p[1]);   // Close unused ends
    // write to p2c[1], read from c2p[0]
}
```

---

### `read(int fd, void *buf, size_t count)`

```c
char buf[100];
ssize_t bytes = read(fd[0], buf, sizeof(buf));
buf[bytes] = '\0';  // Null-terminate if reading a string
```

**What it does:** Reads up to `count` bytes from file descriptor `fd` into `buf`.  
**Returns:** Number of bytes actually read; `0` if the write end was closed (EOF); `-1` on error.  
**Blocking behavior:** If no data is available and the write end is still open, `read` blocks (waits) until data arrives.  
**When to use:** Reading from a pipe read end (`fd[0]`), a socket, or a file.

---

### `write(int fd, const void *buf, size_t count)`

```c
char msg[] = "Hello from parent";
write(fd[1], msg, strlen(msg) + 1);  // +1 to include the null terminator
```

**What it does:** Writes exactly `count` bytes from `buf` to file descriptor `fd`.  
**Returns:** Number of bytes written; `-1` on error.  
**When to use:** Writing to a pipe write end (`fd[1]`), a socket, or a file.

---

### `close(int fd)`

```c
close(fd[0]);  // Close the read end when you only need to write
```

**What it does:** Closes a file descriptor, releasing the OS resource.  
**Why critical for pipes:** A `read` on a pipe only returns EOF (0 bytes) when ALL write ends of that pipe are closed. If the parent forgets to close its copy of the write end, the child's `read` will block forever — even after the parent has finished writing.  
**Rule:** Always close the end of a pipe you are not using, in both parent and child.

---

### `dup2(int oldfd, int newfd)`

```c
#include <unistd.h>

// Redirect stdout to the pipe's write end:
dup2(fd[1], STDOUT_FILENO);  // STDOUT_FILENO = 1
close(fd[1]);                 // Original fd[1] no longer needed
// Now printf/puts writes go into the pipe
```

**What it does:** Makes `newfd` a duplicate of `oldfd`. If `newfd` is already open, it is closed first. After this call, both `oldfd` and `newfd` refer to the same underlying file/pipe.  
**When to use:** Building shell-style pipelines (`ls | wc -l`). Redirect a child's stdout to the pipe write end so its output goes into the pipe, and redirect another child's stdin to the pipe read end.

---

### `execlp(const char *file, const char *arg0, ..., NULL)`

```c
execlp("ls", "ls", NULL);         // Run "ls" (no args)
execlp("wc", "wc", "-l", NULL);   // Run "wc -l"
```

**What it does:** Replaces the calling process image with a new program. After this, the calling process becomes `ls` / `wc` — its own code no longer exists.  
**Arguments:** Program name (searched in PATH), then argument strings ending with `NULL`.  
**When to use:** In a child after `fork()` when you want it to run a different program (Lab 9 a2 shell pipeline).  
**Note:** If successful, never returns. If it returns, there was an error.

---

### **[BEGINNER EXTRA]** `execvp(const char *file, char *const argv[])`

```c
char *args[] = {"ls", "-l", "/tmp", NULL};
execvp("ls", args);
```

**What it does:** Like `execlp` but takes an array of arguments. Easier when arguments are built dynamically at runtime.

---

## Shared Memory (System V IPC)

Shared memory lets multiple processes map the **same physical memory** into their address spaces. It is the **fastest IPC** — no data is copied, processes read and write the same bytes directly.

**Typical flow:** `ftok` → `shmget` → `shmat` → [use] → `shmdt` → `shmctl(IPC_RMID)`

---

### `ftok(const char *pathname, int proj_id)`

```c
#include <sys/ipc.h>

key_t key = ftok("shmfile", 65);
```

**What it does:** Generates a unique IPC key from a filename and a project integer. Both processes must call `ftok` with the **same arguments** to get the same key and thus refer to the same shared memory segment.  
**Arguments:**
- `pathname` — any existing file path (just an anchor; the file's inode is used)
- `proj_id` — any non-zero integer (just a disambiguator)
**Returns:** A `key_t` used by `shmget`, `msgget`, etc.  
**Prerequisite:** The file (`shmfile`) must exist before calling `ftok`. Create it with `touch shmfile`.

---

### `shmget(key_t key, size_t size, int shmflg)`

```c
#include <sys/shm.h>

int shmid = shmget(key, 1024, 0666 | IPC_CREAT);
```

**What it does:** Creates a new shared memory segment or opens an existing one.  
**Arguments:**
- `key` — from `ftok`
- `size` — bytes to allocate
- `shmflg` — permission flags: `IPC_CREAT` creates if not existing; `0666` = read/write by all
**Returns:** A shared memory ID integer (`shmid`).

---

### `shmat(int shmid, const void *shmaddr, int shmflg)`

```c
char *shm = (char *) shmat(shmid, NULL, 0);
// Now 'shm' points to the shared memory — use like a normal pointer
strcpy(shm, "Hello from parent");
```

**What it does:** **Attaches** the shared memory segment to the process's address space. After this, `shm` is a usable pointer.  
**Arguments:**
- `shmid` — from `shmget`
- `shmaddr` — pass `NULL` to let OS choose the address
- `shmflg` — `0` for read/write; `SHM_RDONLY` for read-only
**Returns:** Pointer to the shared memory region.

---

### `shmdt(const void *shmaddr)`

```c
shmdt(shm);
```

**What it does:** **Detaches** the shared memory from this process's address space. The segment still exists — just this process cannot access it through that pointer anymore.  
**When to use:** When a process is done using the shared memory, before it exits.

---

### `shmctl(int shmid, int cmd, struct shmid_ds *buf)`

```c
shmctl(shmid, IPC_RMID, NULL);
```

**What it does:** Performs control operations. `IPC_RMID` marks the segment for deletion — it is removed once all processes detach.  
**When to use:** In the parent process after all processes have detached, to clean up. If you skip this, the segment persists after your program exits (run `ipcs -m` to see orphaned segments, `ipcrm -m shmid` to delete them manually).

---

## Message Queues (System V IPC)

Message queues let processes send and receive discrete, **typed messages**. Unlike pipes (raw byte stream), each message carries a `type` field allowing **selective receive** — a process can pick only messages of a certain type.

**Typical flow:** `ftok` → `msgget` → `msgsnd` / `msgrcv` → `msgctl(IPC_RMID)`

---

### `msgget(key_t key, int msgflg)`

```c
#include <sys/msg.h>

int msqid = msgget(key, 0666 | IPC_CREAT);
```

**What it does:** Creates or opens a message queue.  
**Arguments:** Same pattern as `shmget` — key from `ftok`, permissions with `IPC_CREAT`.  
**Returns:** Message queue ID (`msqid`).

---

### Message Buffer Structure

```c
struct msgbuf {
    long mtype;       // MUST be > 0 — used for selective receive
    char mtext[256];  // Payload — can be any data, not just char[]
};
```

**Rules:** `mtype` must be a **positive long** — this is enforced by the OS. You use it to tag messages so receivers can select which type they want. `mtext` can be any data structure you define.

---

### `msgsnd(int msqid, const void *msgp, size_t msgsz, int msgflg)`

```c
struct msgbuf msg;
msg.mtype = 1;   // Tag this message as type 1
snprintf(msg.mtext, sizeof(msg.mtext), "Hello from parent");
msgsnd(msqid, &msg, sizeof(msg.mtext), 0);
```

**What it does:** Sends a message to the queue.  
**Arguments:**
- `msqid` — queue ID
- `msgp` — pointer to the message struct
- `msgsz` — size of the **data portion only** (NOT including `mtype`) — always `sizeof(msg.mtext)`
- `msgflg` — `0` = block if queue is full; `IPC_NOWAIT` = return error immediately if full
**Note:** The message is copied into the kernel queue — the sender can safely reuse the buffer after the call returns.

---

### `msgrcv(int msqid, void *msgp, size_t msgsz, long msgtyp, int msgflg)`

```c
// Blocking receive of type-1 message:
msgrcv(msqid, &msg, sizeof(msg.mtext), 1, 0);

// Non-blocking attempt:
int ret = msgrcv(msqid, &msg, sizeof(msg.mtext), 2, IPC_NOWAIT);
if (ret == -1 && errno == ENOMSG) {
    printf("No message available yet\n");
}
```

**What it does:** Receives a message from the queue.  
**Arguments:**
- `msqid` — queue ID
- `msgp` — buffer to store received message
- `msgsz` — max data size (use `sizeof(msg.mtext)`)
- `msgtyp` — which type to receive:
  - `0` = receive any message (oldest first)
  - `> 0` = receive only messages of exactly that type
  - `< 0` = receive the lowest-type message with type ≤ |msgtyp|
- `msgflg` — `0` = block until a matching message arrives; `IPC_NOWAIT` = return immediately with `-1` if no match
**Returns:** Number of bytes received on success; `-1` with `errno=ENOMSG` if non-blocking and no match.

---

### `msgctl(int msqid, int cmd, struct msqid_ds *buf)`

```c
msgctl(msqid, IPC_RMID, NULL);
```

**What it does:** `IPC_RMID` deletes the message queue. Any messages still in the queue are discarded.  
**When to use:** Cleanup by the last process using the queue. Like `shmctl` for shared memory.

---

## Sockets (Unix Domain)

Unix domain sockets provide a **bidirectional, stream-based** channel using a filesystem path as the address. They behave exactly like TCP sockets but work only within one machine (no network overhead).

### `socketpair(int domain, int type, int protocol, int sv[2])`

```c
#include <sys/socket.h>

int sv[2];
socketpair(AF_UNIX, SOCK_STREAM, 0, sv);
// sv[0] and sv[1] are two ends of a connected, bidirectional channel
```

**What it does:** Creates a pair of connected, anonymous sockets. Either end can send and receive.  
**Arguments:**
- `AF_UNIX` — Unix domain (local, no network)
- `SOCK_STREAM` — reliable ordered byte stream (like TCP)
- `0` — default protocol for the type
- `sv[2]` — filled with two connected file descriptors
**When to use:** Bidirectional communication between parent and child — the simplest socket setup (Lab 9 c1). Unlike two pipes, one `socketpair` gives you both directions.

**Usage pattern:**
```c
socketpair(AF_UNIX, SOCK_STREAM, 0, sv);
if (fork() == 0) {
    close(sv[0]);           // Child uses sv[1]
    read(sv[1], buf, n);    // Receive
    write(sv[1], reply, n); // Send
} else {
    close(sv[1]);            // Parent uses sv[0]
    write(sv[0], msg, n);   // Send
    read(sv[0], buf, n);    // Receive
}
```

---

### `socket(int domain, int type, int protocol)`

```c
int server_fd = socket(AF_UNIX, SOCK_STREAM, 0);
```

**What it does:** Creates a single, unconnected socket endpoint.  
**When to use:** When building a server-client relationship (not `socketpair`). The server creates a socket, binds it to a path, and listens. The client creates a socket and connects.  
**Arguments:** Same meanings as `socketpair`.

---

### `bind(int sockfd, const struct sockaddr *addr, socklen_t addrlen)`

```c
#include <sys/un.h>

struct sockaddr_un addr;
memset(&addr, 0, sizeof(addr));
addr.sun_family = AF_UNIX;
strncpy(addr.sun_path, "/tmp/mysocket", sizeof(addr.sun_path) - 1);

unlink("/tmp/mysocket");  // Remove stale socket file if it exists
bind(server_fd, (struct sockaddr *)&addr, sizeof(addr));
```

**What it does:** Assigns a filesystem path to the socket so clients know where to connect.  
**When to use:** Server side only — after `socket()`, before `listen()`.  
**Important:** Always call `unlink(path)` before `bind()` to remove any leftover socket file from a previous run.

---

### `listen(int sockfd, int backlog)`

```c
listen(server_fd, 5);
```

**What it does:** Marks the socket as a passive (listening) socket that will accept incoming connections. `backlog` is the maximum length of the queue of pending connections.  
**When to use:** Server side — after `bind()`, before `accept()`.

---

### `accept(int sockfd, struct sockaddr *addr, socklen_t *addrlen)`

```c
int client_fd = accept(server_fd, NULL, NULL);
// Now use client_fd to communicate with this specific client
```

**What it does:** Blocks waiting for a client to connect. When one connects, returns a **new** file descriptor representing that specific connection.  
**Important:** `server_fd` keeps listening for more connections. `client_fd` is the communication channel with this particular client.  
**When to use:** Server side — in the accept loop.

---

### `connect(int sockfd, const struct sockaddr *addr, socklen_t addrlen)`

```c
connect(fd, (struct sockaddr *)&addr, sizeof(addr));
```

**What it does:** Connects the socket to the server's bound address.  
**When to use:** Client side — after `socket()`, to initiate a connection to the server.

---

### `unlink(const char *pathname)`

```c
unlink("/tmp/mysocket");
```

**What it does:** Deletes a filesystem entry. For Unix sockets, removes the socket file.  
**When to use:** Before `bind()` (to clear stale socket from last run) and after closing (cleanup).

---

## IPC Quick Reference

### Choosing an IPC Mechanism

```
Need bidirectional communication?
├── Between parent and child only?
│   ├── Small/simple → Use 2 pipes or socketpair
│   └── Large data → Use shared memory
├── Between unrelated processes?
│   ├── Need message types? → Message queue
│   └── Need stream? → Unix domain socket
└── Large data, zero-copy? → Shared memory
```

### Function Summary

| Function | Header | IPC Type | Purpose |
|---|---|---|---|
| `fork()` | `<unistd.h>` | All | Create child process |
| `wait(NULL)` | `<sys/wait.h>` | All | Wait for child to exit |
| `pipe(fd)` | `<unistd.h>` | Pipe | Create pipe (fd[0]=read, fd[1]=write) |
| `read(fd, buf, n)` | `<unistd.h>` | Pipe/Socket | Read from fd |
| `write(fd, buf, n)` | `<unistd.h>` | Pipe/Socket | Write to fd |
| `close(fd)` | `<unistd.h>` | All | Close file descriptor |
| `dup2(old, new)` | `<unistd.h>` | Pipe | Redirect file descriptor |
| `execlp(prog, arg..., NULL)` | `<unistd.h>` | Pipe | Replace process with new program |
| `ftok(file, id)` | `<sys/ipc.h>` | SHM/MQ | Generate IPC key |
| `shmget(key, size, flags)` | `<sys/shm.h>` | Shared Mem | Create/get shared memory segment |
| `shmat(shmid, NULL, 0)` | `<sys/shm.h>` | Shared Mem | Attach segment to process |
| `shmdt(ptr)` | `<sys/shm.h>` | Shared Mem | Detach segment |
| `shmctl(id, IPC_RMID, NULL)` | `<sys/shm.h>` | Shared Mem | Delete segment |
| `msgget(key, flags)` | `<sys/msg.h>` | Msg Queue | Create/get message queue |
| `msgsnd(id, &msg, size, 0)` | `<sys/msg.h>` | Msg Queue | Send message |
| `msgrcv(id, &msg, size, type, 0)` | `<sys/msg.h>` | Msg Queue | Receive message |
| `msgctl(id, IPC_RMID, NULL)` | `<sys/msg.h>` | Msg Queue | Delete queue |
| `socketpair(AF_UNIX, SOCK_STREAM, 0, sv)` | `<sys/socket.h>` | Socket | Create connected pair |
| `socket(AF_UNIX, SOCK_STREAM, 0)` | `<sys/socket.h>` | Socket | Create single socket |
| `bind(fd, addr, len)` | `<sys/socket.h>` | Socket | Assign path to socket |
| `listen(fd, backlog)` | `<sys/socket.h>` | Socket | Mark as server |
| `accept(fd, NULL, NULL)` | `<sys/socket.h>` | Socket | Accept connection |
| `connect(fd, addr, len)` | `<sys/socket.h>` | Socket | Connect to server |
| `unlink(path)` | `<unistd.h>` | Socket | Remove socket file |
