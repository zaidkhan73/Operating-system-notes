# Operating-system-notes

# 🖥️ Operating System Notes

> Comprehensive notes covering all major OS concepts — from process management to disk scheduling.

---

## 📑 Table of Contents

1. [Introduction to Operating System](#1-introduction-to-operating-system)
2. [Process Management](#2-process-management)
3. [CPU Scheduling](#3-cpu-scheduling)
4. [Process Synchronization](#4-process-synchronization)
5. [Deadlock](#5-deadlock)
6. [Inter-Process Communication (IPC)](#6-inter-process-communication-ipc)
7. [Memory Management](#7-memory-management)
8. [File Systems](#8-file-systems)
9. [Disk Management](#9-disk-management)

---

## 1. Introduction to Operating System

### What is an Operating System?
An **Operating System** is system software that acts as an **intermediary between user applications and computer hardware**.

Examples: Windows, Linux, macOS, Android

### Why Do We Need an OS?
- **Complex and Bulky Applications** — Without an OS, each app would need its own hardware interaction code, making programs massive and development difficult.
- **Uncontrolled Resource Usage** — Without an OS, one application could monopolize CPU, memory, or I/O devices.
- **Lack of Memory Protection** — Applications could access or overwrite each other's memory, causing data corruption and crashes.

### Goals of an OS
- **Convenience** — Ease of use
- **Efficiency** — Proper resource allocation
- **Energy Conservation**
- **Minimal User Interference**

### Main Functions of an OS

| Function | Description |
|---|---|
| Process Management | Handles creation, scheduling, and termination of processes |
| Resource Allocation | Manages hardware and software resources fairly |
| Memory Management | Manages allocation/deallocation of RAM |
| File System Management | Organises, stores, retrieves, and manages data on storage |
| Device Management | Controls I/O devices through drivers |
| Security & Protection | Protects data and resources from unauthorized access |
| Process Scheduling | Determines which processes run when, optimizing CPU usage |

### History & Evolution of OS

| Era | Description |
|---|---|
| Batch Systems | No direct user interaction; punch cards submitted to operator |
| Time-Sharing | Multiple users could use the computer simultaneously |
| GUI-Based | Systems like Windows and macOS |
| Modern Day | Android, iOS, cloud-based, and embedded OS (smartwatches, TVs) |

### Types of Operating Systems

| Type | Description |
|---|---|
| **Batch Processing** | Executes batches of jobs without manual intervention |
| **Multiprogramming** | Keeps multiple programs in memory and switches between them |
| **Multitasking** | Allows a single user to run multiple programs simultaneously |
| **Real-Time (RTOS)** | Responds to inputs immediately with minimal delay (e.g., satellites) |
| **Distributed** | Manages a group of computers as a single system |

### Kernel
The **kernel** is the part of the OS that interacts directly with hardware and performs the most crucial tasks. It is known as the **heart of the OS**.

### User Mode vs Kernel Mode

| Mode | Description |
|---|---|
| **Kernel Mode** | Privileged mode — OS has full access to all hardware and system resources |
| **User Mode** | Restricted mode — applications run with limited access for safety and stability |

### OS Structures

| Structure | Description | Example |
|---|---|---|
| **Monolithic Kernel** | Entire OS runs as one large program in kernel mode | UNIX, Linux |
| **Microkernel** | Only essential services run in kernel mode; others in user mode | Mach, MINIX |
| **Layered Architecture** | OS divided into layers, each built on top of the other | THE |
| **Modular Architecture** | OS built using independent modules that can be added/removed | Linux |

### System Calls
A **system call** is a mechanism by which a user program can request a service from the kernel for which it does not have permission to perform.

System calls trigger a switch from **User Mode → Kernel Mode**.

Examples: `fork`, `exec`, `getpid`, `wait`, `exit`

#### Types of System Calls

| Type | Description | Linux Examples | Windows Examples |
|---|---|---|---|
| **Process Control** | Create, execute, terminate processes | `fork()`, `execve()`, `exit()` | `CreateProcess()`, `ExitProcess()` |
| **File Management** | Open, read, write, close files | `open()`, `read()`, `write()` | `CreateFile()`, `ReadFile()` |
| **Device Management** | Interact with hardware devices | `ioctl()`, `read()`, `write()` | `SetConsoleMode()`, `ReadConsole()` |
| **Information Maintenance** | Get/set system and process info | `getpid()`, `uname()` | `GetProcessId()`, `GetSystemInfo()` |
| **Communication** | Enable inter-process communication | `pipe()`, `socket()` | `CreatePipe()`, `CreateNamedPipe()` |

---

## 2. Process Management

### Program vs Process

| Aspect | Program | Process |
|---|---|---|
| **Nature** | Passive (just code/instructions) | Active (executing instance of a program) |
| **Stored In** | Disk (e.g., .exe, .py) | Main memory (RAM) during execution |
| **Multiplicity** | Can be executed multiple times | Multiple processes can run the same program |

### What is a Process?
A process is an **instance of a program being executed**. It comprises:
- **Text Section** — Program code
- **Current Activity** — Program counter and registers
- **Program Stack**
- **Data Section** — Global variables
- **Heap**

### Process Control Block (PCB)
The PCB stores **all information about a process**:
- Process ID (PID)
- Process State
- Program Counter
- CPU Registers
- Memory Limits
- List of Open Files

> PCB is stored in protected memory areas inaccessible to user-mode programs.

### Process States

```
New → Ready → Running → Waiting → Terminated
                ↕
            Suspended
```

| State | Description |
|---|---|
| **New** | Process is being created; OS is setting up resources |
| **Ready** | Process is waiting to be assigned to the CPU |
| **Running** | Process is currently being executed on the CPU |
| **Waiting** | Process is waiting for I/O operation to complete |
| **Terminated** | Process has finished or been killed; resources released |
| **Suspended** | Process is temporarily paused by OS or user |

### Context Switching
Context switching is the process of **saving the state of a running process** and **restoring the state of another process** ready to run.

**How it works:**
1. CPU saves context (registers, PC, etc.) of current process into its PCB
2. Kernel loads context of the next scheduled process from its PCB into the CPU

**Why it's needed:**
- Multitasking support
- Fair CPU sharing
- Better system responsiveness
- Efficient handling of I/O waits

> Context switching is considered **overhead** — no useful work is done during the switch.

### Threads
A **thread** is the smallest unit of execution within a process. Often called a **"lightweight process"**.

#### What Threads Share:
- Code section
- Data section
- Open files, signals, and OS resources

#### What is Unique to Each Thread:
- Thread ID
- Program Counter
- Register Set
- Own Stack

#### Process vs Thread

| Aspect | Process | Thread |
|---|---|---|
| Memory | Own address space | Shares address space with other threads |
| Communication | IPC (complex & slower) | Easier (shared memory) |
| Context Switch | Slower | Faster |
| Creation | Slower, more overhead | Faster, less overhead |
| Crash Impact | One crash doesn't affect others | One crash can affect entire process |
| Control Block | PCB | TCB (Thread Control Block) |

#### User-Level vs Kernel-Level Threads

| Aspect | User-Level Thread (ULT) | Kernel-Level Thread (KLT) |
|---|---|---|
| Managed By | User-level thread library | Operating System |
| Kernel Awareness | Kernel unaware | Kernel aware and manages |
| Context Switch | Fast (no kernel involvement) | Slow (involves system calls) |
| Blocking | One block can block entire process | Only the blocking thread is paused |
| Scheduling | Done by user-level library | Done by the kernel |

### Multithreading
Multithreading allows a **single process to run multiple threads concurrently**.
- **Single-core CPU** — Provides concurrency by switching between threads
- **Multi-core CPU** — Enables true parallelism (threads execute simultaneously)

### CPU Bound vs I/O Bound Processes

| Type | Description |
|---|---|
| **CPU Bound** | Spends most time using the CPU for computations; few I/O operations; long CPU bursts |
| **I/O Bound** | Spends more time waiting for I/O; frequent I/O operations; short CPU bursts |

---

## 3. CPU Scheduling

### What is CPU Scheduling?
The process used by the OS to decide **which process in the ready queue should be executed next** by the CPU.

### Goals of CPU Scheduling
- Maximize CPU utilization and throughput
- Minimize turnaround time, waiting time, and response time
- Ensure fairness and prevent starvation

### Types of CPU Scheduling

| Type | Description |
|---|---|
| **Non-Preemptive** | Once a process gets the CPU, it runs to completion without interruption |
| **Preemptive** | CPU can be taken away from a running process if a higher-priority task arrives |

### Types of Queues

| Queue | Description |
|---|---|
| **Job Queue** | All processes submitted to the system (secondary memory) |
| **Ready Queue** | Processes loaded in memory, waiting for CPU |
| **Waiting (Blocked) Queue** | Processes waiting for I/O completion |
| **Swapped-Out Queue** | Processes temporarily moved to disk due to memory limitations |

### Types of Schedulers

| Scheduler | Role | Frequency |
|---|---|---|
| **Long-Term (Job)** | Selects processes from job queue to main memory; controls degree of multiprogramming | Infrequent |
| **Short-Term (CPU)** | Picks a process from ready queue for CPU execution | Very frequent (every few ms) |
| **Medium-Term** | Handles swapping — suspends and resumes processes | As needed |

### Dispatcher
The dispatcher gives control of the CPU to the process selected by the short-term scheduler. It performs:
- Context switching
- Switching from kernel mode to user mode
- Jumping to the starting instruction of the selected process

### Key Terminologies

| Term | Formula / Definition |
|---|---|
| **Arrival Time (AT)** | Time a process enters the ready queue |
| **Burst Time (BT)** | Time required for a process to complete execution on the CPU |
| **Completion Time (CT)** | Time a process finishes execution |
| **Turnaround Time (TAT)** | CT − AT |
| **Waiting Time (WT)** | TAT − BT |
| **Response Time (RT)** | Time from arrival to first execution |
| **Throughput** | Processes completed per unit time |
| **CPU Utilization** | Percentage of time CPU is actively working |

### CPU Scheduling Algorithms

#### i. First-Come, First-Served (FCFS) — Non-Preemptive
Processes are scheduled in **order of arrival**.
- ✅ Simple and fair
- ❌ **Convoy Effect** — Short processes get stuck behind long ones
- ❌ High average waiting time

#### ii. Shortest Job First (SJF) — Non-Preemptive
Schedules the process with the **smallest burst time** first.
- ✅ Optimal for minimizing average waiting time
- ❌ Requires knowledge of burst times in advance
- ❌ **Starvation** — Long processes may be delayed indefinitely

#### iii. Shortest Remaining Time First (SRTF) — Preemptive
Preemptive version of SJF; runs the process with the **least remaining time**.
- ✅ Best for minimum average turnaround time
- ❌ Frequent context switching
- ❌ Starvation of longer processes

#### iv. Round Robin (RR) — Preemptive
Each process gets a **fixed time quantum** in cyclic order.
- ✅ Good for time-sharing systems; all processes get equal CPU time
- ❌ High context switching overhead if quantum is too small
- ❌ Poor performance if quantum is too large

#### v. Priority Scheduling — Preemptive/Non-Preemptive
Each process is assigned a **priority**; CPU given to highest-priority process.
- ✅ Handles important tasks first
- ❌ **Starvation** of low-priority processes
- ❌ Requires **aging** to prevent starvation

#### vi. Multilevel Queue Scheduling
Multiple queues for different process types, each with its own algorithm.
- ✅ Separates different types of processes
- ❌ **Rigid** — processes cannot move between queues
- ❌ Possible starvation of lower-priority queues

#### vii. Multilevel Feedback Queue (MLFQ)
Similar to multilevel queue, but **processes can move between queues** based on behavior and aging.
- ✅ Highly flexible; reduces starvation
- ❌ Complex to implement and tune

### Example: Scheduling Comparison
Given: P1(AT=0, BT=8), P2(AT=1, BT=4), P3(AT=2, BT=2), P4(AT=3, BT=1)

| Algorithm | Avg TAT | Avg WT | Avg RT |
|---|---|---|---|
| FCFS | 10.75 | 7.00 | 8.50 |
| SJF | 9.25 | 5.50 | 7.00 |
| SRTF | 6.50 | 2.75 | 1.75 |
| Round Robin (q=2) | 9.75 | 5.25 | 3.00 |

---

## 4. Process Synchronization

### Cooperating vs Independent Processes

| Type | Description |
|---|---|
| **Cooperating** | Shares data, resources, or communicates with other processes |
| **Independent** | Does not share data or resources; no synchronization needed |

### Race Condition
A **race condition** occurs when multiple processes access and manipulate the same data concurrently, and the final outcome depends on the **unpredictable order of execution**.

### Critical Section
A part of the code where **shared resources are accessed**. Only one process should execute its critical section at a time.

### Conditions for a Synchronization Algorithm

| Condition | Description |
|---|---|
| **Mutual Exclusion** | Only one process allowed in its critical section at a time |
| **Progress** | Decision of which process enters critical section should eventually be made |
| **Bounded Wait** | A limit exists on how many times other processes can enter before the waiting process gets its turn |
| **No Busy Waiting** (Optional) | Processes should not waste CPU cycles continuously checking |

### Solutions to the Critical Section Problem

#### i. Peterson's Solution
- Software-based solution for **two-process synchronization**
- Uses two variables: `flag[2]` (intent) and `turn` (whose turn it is)
- Ensures mutual exclusion, progress, and bounded waiting
- **Limitation:** Only works for two processes

#### ii. Bakery Algorithm
- Generalizes Peterson's solution for **multiple processes**
- Inspired by "take-a-number" systems in bakeries
- Each process takes a number; the lowest number gets access

#### iii. Semaphores
Synchronization tools (counters) used to control access to shared resources.

| Type | Description |
|---|---|
| **Counting Semaphore** | Any non-negative integer; used when multiple instances of a resource exist |
| **Binary Semaphore** | Only 0 or 1; works like a lock |

**Operations:**
```
wait(S):        // P operation
  while S <= 0  // busy wait
  S = S - 1

signal(S):      // V operation
  S = S + 1
```
> These are **atomic operations** and cannot be interrupted.

#### iv. Hardware Synchronization

| Method | Description |
|---|---|
| **Disable Interrupts** | Disables all interrupts while in critical section; simple but not suited for multi-core |
| **Test and Set** | Tests a memory location and sets it atomically; causes busy waiting |
| **Compare and Swap** | Compares memory location to a value and swaps if they match; useful for lock-free programming |

#### v. Monitors
A **high-level synchronization construct** that combines mutual exclusion and condition synchronization using **condition variables**.
- Only one thread executes a monitor function at a time
- Condition variables let threads `wait` or `signal` each other

### Classic Synchronization Problems

| Problem | Core Issue | Semaphore Strategy |
|---|---|---|
| **Producer-Consumer** | Balance buffer access (producer waits if full, consumer waits if empty) | `mutex`, `empty`, `full` |
| **Dining Philosophers** | 5 philosophers, 5 forks — avoid deadlock and starvation | `mutex`, `semaphore[i]`, state testing |
| **Reader-Writer** | Multiple readers OK simultaneously; only one writer, no readers during write | `mutex`, `writeLock`, `readCount` |

---

## 5. Deadlock

### What is a Deadlock?
A situation where a **set of processes become permanently blocked** because each process is waiting for a resource that another process is holding.

**Example:** P1 holds Resource A and waits for B; P2 holds Resource B and waits for A → Both stuck.

### Necessary Conditions for Deadlock
All **four conditions must hold simultaneously**:

| Condition | Description |
|---|---|
| **Mutual Exclusion** | At least one resource held in non-shareable mode |
| **Hold and Wait** | A process holds at least one resource and waits for additional ones |
| **No Preemption** | Resources cannot be forcibly taken from a holding process |
| **Circular Wait** | A circular chain of processes, each waiting for a resource held by the next |

### Resource Allocation Graph (RAG)
A directed graph representing the state of resource allocation.

**Components:**
- **Process Nodes** (P₁, P₂, ...) — Represent processes
- **Resource Nodes** (R₁, R₂, ...) — Represent resources
- **Request Edge** (P → R) — Process is requesting a resource
- **Assignment Edge** (R → P) — Resource is allocated to a process

**Detecting Deadlock via RAG:**
- **Single-instance resources** — A cycle in RAG **always** indicates a deadlock
- **Multi-instance resources** — A cycle may or may not indicate a deadlock

### Handling Deadlocks

#### i. Deadlock Prevention
Ensure at least one of the four necessary conditions **never occurs**.
- Eliminate Mutual Exclusion — Use sharable resources
- Eliminate Hold and Wait — Require processes to request all resources at once
- Eliminate No Preemption — Allow forcibly taking resources
- Eliminate Circular Wait — Impose a global ordering on resources

- ✅ Deadlock guaranteed not to occur
- ❌ Low resource utilization; reduced concurrency

#### ii. Deadlock Avoidance
Dynamically decide whether resource allocation is safe using **Banker's Algorithm**.
- ✅ Avoids deadlock without unnecessarily denying resources
- ❌ Requires advance knowledge of maximum resource demands

#### iii. Deadlock Detection & Recovery
Let deadlock occur, then detect and recover.
- Run detection algorithm periodically (RAG for single instance; Banker's for multiple)
- On detection: terminate involved processes or preempt resources and roll back
- ✅ Higher resource utilization
- ❌ Deadlock may impact performance until recovery

#### iv. Ostrich Algorithm (Ignore)
Do nothing and assume deadlock will not happen.
- Used when deadlocks are very rare (e.g., Windows, Linux)
- ✅ Simple; no overhead
- ❌ Deadlocks can cause serious issues if they do occur

### Banker's Algorithm

**Goal:** Ensure the system never enters an unsafe state.

**Key Data Structures:**
- `Available[m]` — Available instances of each resource
- `Max[n][m]` — Maximum demand of each process
- `Allocation[n][m]` — Currently allocated resources
- `Need[n][m]` = Max − Allocation

**Safety Check Steps:**
1. Initialize `Work = Available`, `Finish[i] = false` for all i
2. Find a process Pᵢ where `Finish[i] == false` AND `Need[i] ≤ Work`
3. If found: `Work = Work + Allocation[i]`, `Finish[i] = true` → Repeat
4. If all `Finish[i] == true` → **Safe State**; else → **Unsafe State**

**Resource Request Algorithm:**
1. Check `Request[i] ≤ Need[i]` (else error)
2. Check `Request[i] ≤ Available` (else wait)
3. Pretend to allocate; run safety check
4. If safe → allow; if unsafe → roll back and wait

---

## 6. Inter-Process Communication (IPC)

### What is IPC?
When two or more processes need to **exchange data**, they use IPC — whether on the same or different computers.

### IPC Mechanisms

#### i. Message Passing
Processes send and receive structured messages. **No shared memory.**
- ✅ Simple, works across machines, safer
- ❌ Slower than shared memory
- **Use cases:** Client-server, distributed systems

#### ii. Shared Memory
Processes share a region of memory where they can read and write.
- ✅ Very fast (no message overhead)
- ❌ Needs synchronization to avoid data clashes
- **Use cases:** Real-time video/audio streaming

#### iii. Pipes
One-way communication, usually between related processes (parent-child).
- **Named Pipes (FIFOs)** — One-way but can be used between unrelated processes
- ✅ Simple
- ❌ Unidirectional (need two pipes for two-way)
- **Use case:** Shell command chaining (`ls | grep txt`)

#### iv. Sockets
Allows communication between processes on **different machines** or the same machine over a network.
- **TCP Sockets** — Reliable connection
- **UDP Sockets** — Faster, no delivery guarantee
- ✅ Full-duplex (two-way); works over LAN/Internet
- **Use cases:** Web servers, chat apps, multiplayer games

#### v. Signals
Notifications sent by the OS to a process that an event occurred.
- ✅ Asynchronous; can happen anytime
- ❌ Limited information sent
- **Use cases:** Graceful shutdowns, alarm handling

#### vi. Message Queues
A queue (buffer) where processes can store and retrieve messages in FIFO order.
- ✅ Can send priority messages; persistent across restarts (System V)
- **Use cases:** Task queues, email systems, print spoolers

---

## 7. Memory Management

### Memory Hierarchy
An arrangement of memory devices by performance, access time, and cost per bit:

```
Level 0  →  CPU Registers         (Fastest, Most Expensive)
Level 1  →  Cache Memory (SRAM)
Level 2  →  Main Memory (DRAM)
Level 3  →  Magnetic Disk
Level 4  →  Optical Disk
Level 5  →  Magnetic Tape         (Slowest, Cheapest)
```

### Memory Management Unit (MMU)
A **hardware component** that translates **logical (virtual) addresses** generated by the CPU into **physical addresses** used in RAM.

**Functions:**
- Address Translation
- Memory Protection
- Access Control (read/write/execute permissions)
- Segmentation and Paging support

### Logical vs Physical Address

| Feature | Logical Address | Physical Address |
|---|---|---|
| Definition | Generated by the CPU | Actual address in RAM |
| Visible To | User/program | Hardware only |
| Generated By | CPU during execution | MMU |
| Mapping | Requires page table/MMU | Directly accessed by hardware |

### Swapping
Moves **inactive processes to disk** (swap space) to free up RAM; brings them back when needed.
- ✅ Increases multitasking
- ❌ Slower due to disk access

### Fragmentation

| Type | Description | Solution |
|---|---|---|
| **Internal Fragmentation** | Wasted space inside allocated memory blocks | Variable partitioning or paging |
| **External Fragmentation** | Wasted space between allocated blocks | Compaction or paging |

### Memory Management Techniques

#### Contiguous Memory Allocation

**i. Fixed Partitioning**
- Memory divided into fixed-size partitions at startup
- ✅ Simple; supports multiprogramming
- ❌ Internal fragmentation; limits process size

**ii. Variable Partitioning**
- Memory divided dynamically based on process size
- ✅ Better utilization; no internal fragmentation
- ❌ External fragmentation; requires compaction

#### Non-Contiguous Memory Allocation

**i. Paging**
- Memory → fixed-size **frames**; Process → fixed-size **pages**
- Page table maps pages to frames
- ✅ Eliminates fragmentation
- ❌ Extra memory needed for page tables

**ii. Multilevel Paging**
- Large page tables split into multiple levels
- ✅ Supports large address spaces efficiently
- ❌ Increases memory access time; more complex

**iii. Inverted Paging**
- One global page table for the entire system (not per process)
- Each entry stores process ID and page number
- ✅ Saves memory (one global table)
- ❌ Slower address translation

**iv. Segmentation**
- Process divided into logical segments (code, stack, heap, data)
- Each segment has a base address and limit
- ✅ Logical division improves modularity
- ❌ External fragmentation; complex management

**v. Segmented Paging**
- Combines segmentation and paging
- Process → segments → each segment → pages
- ✅ Reduces both types of fragmentation
- ❌ Complex address translation; higher overhead

### Allocation Methods (Contiguous)

| Method | Description |
|---|---|
| **First Fit** | Allocates the first available block large enough |
| **Next Fit** | Like First Fit but starts searching from where it last left off |
| **Best Fit** | Allocates the smallest block that is big enough |
| **Worst Fit** | Allocates the largest block available |

### Virtual Memory
Makes the computer think it has more RAM by using part of the **hard disk as extra memory**.
- ✅ Enables larger programs; process isolation; efficient utilization
- ❌ Accessing disk is slower than RAM; can lead to thrashing

### Demand Paging
Pages are loaded into memory **only when needed**, not in advance.
- When a page is needed → **Page Fault** → OS loads page from disk
- ✅ Saves memory; faster program startup
- ❌ Initial page faults; costly if frequent

### Page Replacement Algorithms

| Algorithm | Removes | Practical Use | Accuracy |
|---|---|---|---|
| **FIFO** | Oldest loaded page | Moderate | Low (can cause Belady's Anomaly) |
| **LIFO** | Most recently loaded | Rare | Poor |
| **LRU** | Least recently used | Common | Good |
| **Optimal** | Page not used for longest future time | No (theoretical) | Best |
| **Random** | Random page | Rare | Varies |

> **Belady's Anomaly:** In FIFO, adding more frames can sometimes increase page faults. Does not occur in LRU or Optimal.

### Thrashing
Occurs when the system spends **more time swapping pages** than executing actual processes.

**Causes:** Too many processes with insufficient RAM; frequent page faults

**Solutions:**
- Reduce degree of multiprogramming
- Use a working set model
- Apply better page replacement algorithms

### Translation Lookaside Buffer (TLB)
A **small, fast cache** used by the MMU to store recent logical-to-physical address translations.
- **TLB Hit** → Gets physical address quickly
- **TLB Miss** → Looks up page table in memory, updates TLB

### Compaction
Process of shifting all allocated memory blocks to one end and combining all free spaces into one large block to eliminate **external fragmentation**.

---

## 8. File Systems

### What is a File System?
Organizes and manages how data is **stored and retrieved** on storage devices.

**Common examples:** NTFS (Windows), ext4 (Linux), FAT32, HFS+

### File Attributes

| Attribute | Description |
|---|---|
| **Name** | Human-readable identifier |
| **Type** | File format (.txt, .exe) |
| **Size** | File size in bytes |
| **Location** | Physical location on disk |
| **Timestamps** | Created, modified, accessed times |
| **Permissions** | Read, write, execute rights |
| **Owner** | User who owns the file |

### File Access Methods

| Method | Description | Use Case |
|---|---|---|
| **Sequential** | Data accessed in order | Audio files, logs |
| **Direct** | Jump to any block directly | Databases |
| **Indexed** | Uses an index block/table to locate data | Random access files |

### Directory Structures

| Structure | Advantages | Disadvantages |
|---|---|---|
| **Single-Level** | Simple | Name conflicts; not scalable |
| **Two-Level** | No name conflicts between users | No sharing between users |
| **Tree Structure** | Hierarchical; organized; scalable | Complex traversal |
| **Acyclic Graph (DAG)** | Allows shared files/directories | Deletion is complex |

### File Allocation Methods

| Method | Access Type | Fragmentation | File Growth | Space Overhead |
|---|---|---|---|---|
| **Contiguous** | Fast (sequential & direct) | External | Difficult | None |
| **Linked** | Slow (direct) | None | Easy | Pointer per block |
| **Indexed** | Fast (direct) | None | Easy | Index block needed |

#### Contiguous Allocation
Each file occupies **adjacent blocks** on the disk.
- ✅ Fast access; simple
- ❌ External fragmentation; difficult to grow

#### Linked Allocation
Each file is a **linked list of blocks**; each block contains a pointer to the next.
- ✅ No external fragmentation; easy to grow
- ❌ Slow direct access; pointer space overhead; reliability risk if pointer corrupted

#### Indexed Allocation
Each file has a separate **index block** containing all addresses of its data blocks.
- ✅ Direct access; no external fragmentation; easy to grow
- ❌ Extra space for index block; multilevel indexing needed for large files

### Free Space Management

| Technique | Description |
|---|---|
| **Bitmaps** | Series of bits; '1' = allocated, '0' = free |
| **Free List** | Linked list of free blocks |
| **Grouping** | Store addresses of free blocks in groups |
| **Counting** | Store starting address + count of free blocks |

### Unix File System (UFS) Structure

| Component | Purpose |
|---|---|
| **Boot Block** | Contains bootloader |
| **Superblock** | Contains metadata about the file system |
| **Inode Table** | Stores metadata of individual files |
| **Data Blocks** | Actual file contents |

---

## 9. Disk Management

### Disk Structure

| Component | Description |
|---|---|
| **Platters** | Circular disks coated with magnetic material for storing data |
| **Spindle** | Central axis that holds and spins all platters at constant speed (e.g., 7200 RPM) |
| **Read/Write Heads** | Tiny magnetic heads that read/write data; one per platter surface |
| **Actuator Arm** | Moves the read/write heads across the disk surface |
| **Tracks** | Concentric circles on each platter where data is stored |
| **Sectors** | Smallest unit of storage (usually 512 bytes or 4 KB); each track is divided into sectors |
| **Cylinders** | Set of tracks vertically aligned across all platters at the same radius |
| **Disk Blocks** | Group of sectors managed by the file system |
| **Cache (Buffer)** | Small high-speed memory in the disk controller |

### Key Terms in Disk Scheduling

| Term | Description |
|---|---|
| **Seek Time** | Time for the disk arm to move the head to the correct track (primary optimization goal) |
| **Rotational Latency** | Time for the desired sector to rotate under the head |
| **Transfer Time** | Time to transfer data after head is positioned |
| **Access Time** | Seek Time + Rotational Latency + Transfer Time |
| **Starvation** | A request never served because closer requests keep getting priority (common in SSTF) |

### Disk Scheduling Algorithms

#### i. FCFS (First Come First Serve)
Requests processed in the **order they arrive**.
- ✅ Simple and fair
- ❌ High total seek time; ignores request proximity

#### ii. SSTF (Shortest Seek Time First)
Selects the request **closest to the current head position**.
- ✅ Lower average seek time than FCFS
- ❌ **Starvation** possible for far requests

#### iii. SCAN (Elevator Algorithm)
Head moves in **one direction** servicing all requests, then **reverses**.
- Seek sequence: 50 → 82 → 140 → 170 → 190 → reverse → 43 → 24 → 16
- ✅ More uniform wait times
- ❌ Edge requests may wait longer

#### iv. C-SCAN (Circular SCAN)
Moves in **one direction only**, then **jumps to start** (track 0) and continues without servicing on the way back.
- Seek sequence: 50 → 82 → 140 → 190 → jump to 0 → 16 → 24 → 43
- ✅ Uniform wait time across requests
- ❌ Longer travel distance

#### v. LOOK
Similar to SCAN but head only goes as far as the **last request** in each direction (no full sweep to disk end).
- Seek sequence: 50 → 82 → 140 → 190 → reverse → 43 → 24 → 16
- ✅ Avoids unnecessary movement
- ❌ Directional bias

#### vi. C-LOOK
Like C-SCAN but only goes to the **last request**, then **jumps back to the lowest request**.
- Seek sequence: 50 → 82 → 140 → 190 → jump to 16 → 24 → 43
- ✅ More efficient than C-SCAN
- ❌ Slightly more complex

### Disk Scheduling Comparison

| Algorithm | Strategy | Starvation Risk | Efficiency |
|---|---|---|---|
| **FCFS** | Order of arrival | Low | Low |
| **SSTF** | Closest request first | High | High (local) |
| **SCAN** | Sweep and reverse | Low | Good |
| **C-SCAN** | One-way sweep, jump to start | Low | Good |
| **LOOK** | Sweep to last request, reverse | Low | Better than SCAN |
| **C-LOOK** | One-way to last request, jump | Low | Best practical |

---

## 📝 Quick Reference: Important Formulas

```
Turnaround Time (TAT)  =  Completion Time (CT) − Arrival Time (AT)
Waiting Time (WT)      =  Turnaround Time (TAT) − Burst Time (BT)
Response Time (RT)     =  First CPU Time − Arrival Time (AT)
Access Time (Disk)     =  Seek Time + Rotational Latency + Transfer Time
Need (Banker's)        =  Max − Allocation
```

---

## 📚 Topics Covered Summary

| # | Topic | Key Concepts |
|---|---|---|
| 1 | Intro to OS | Types, Kernel, System Calls, OS Structures |
| 2 | Process Management | PCB, Process States, Threads, Context Switching |
| 3 | CPU Scheduling | FCFS, SJF, SRTF, RR, Priority, MLFQ |
| 4 | Process Synchronization | Race Conditions, Semaphores, Monitors, Classical Problems |
| 5 | Deadlock | Conditions, RAG, Banker's Algorithm, Handling Strategies |
| 6 | IPC | Shared Memory, Message Passing, Pipes, Sockets, Signals |
| 7 | Memory Management | Paging, Segmentation, Virtual Memory, Page Replacement, TLB |
| 8 | File Systems | File Attributes, Allocation Methods, Directory Structures |
| 9 | Disk Management | Disk Structure, FCFS/SSTF/SCAN/C-SCAN/LOOK/C-LOOK |

---

> **Note:** Topics marked with ⭐ in the original notes are considered important for exams. These include: Why we need an OS, Main functions of OS, System calls, Process states, Context switching, CPU scheduling algorithms, Synchronization conditions, Deadlock conditions, Banker's Algorithm, Memory management techniques, Virtual memory, and Disk scheduling algorithms.
