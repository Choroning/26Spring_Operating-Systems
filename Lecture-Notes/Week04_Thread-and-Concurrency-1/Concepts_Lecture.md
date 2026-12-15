# Week 4 Lecture — Threads and Concurrency (1)

[Repository Guide](../../README.md) | [English](Concepts_Lecture.md) | [한국어](Concepts_Lecture.ko.md)

> **Last Updated:** 2026-12-16
>
> Operating System Concepts, Silberschatz, Galvin, and Gagne, Ch 4 (4.1-4.4)

> **Learning Objectives:**
> 1. Explain what a thread is and how it differs from a process
> 2. Distinguish concurrency from parallelism
> 3. Compare multithreading models (Many-to-One, One-to-One, Many-to-Many)
> 4. Write basic multithreaded programs using Pthreads
> 5. Apply Amdahl's Law to estimate parallel speedup limits

---

## Table of Contents

- [1. Thread Concepts](#1-thread-concepts)
  - [1.1 The Concept of a Thread](#11-the-concept-of-a-thread)
  - [1.2 Single-Threaded vs Multithreaded Processes](#12-single-threaded-vs-multithreaded-processes)
  - [1.3 Thread vs Process Comparison](#13-thread-vs-process-comparison)
  - [1.4 Why Use Threads: Real-World Examples](#14-why-use-threads-real-world-examples)
  - [1.5 Multithreaded Web Server](#15-multithreaded-web-server)
- [2. Benefits of Multithreading](#2-benefits-of-multithreading)
  - [2.1 Four Benefits of Threads](#21-four-benefits-of-threads)
- [3. Multicore Programming](#3-multicore-programming)
  - [3.1 Concurrency vs Parallelism](#31-concurrency-vs-parallelism)
  - [3.2 Single-Core vs Multicore Execution Comparison](#32-single-core-vs-multicore-execution-comparison)
  - [3.3 Five Challenges of Multicore Programming](#33-five-challenges-of-multicore-programming)
  - [3.4 Amdahl's Law](#34-amdahls-law)
  - [3.5 Types of Parallelism](#35-types-of-parallelism)
- [4. User Threads and Kernel Threads](#4-user-threads-and-kernel-threads)
- [5. Multithreading Models](#5-multithreading-models)
  - [5.1 Many-to-One Model](#51-many-to-one-model)
  - [5.2 One-to-One Model](#52-one-to-one-model)
  - [5.3 Many-to-Many Model](#53-many-to-many-model)
  - [5.4 Two-Level Model](#54-two-level-model)
  - [5.5 Multithreading Model Summary](#55-multithreading-model-summary)
- [6. Thread Libraries](#6-thread-libraries)
  - [6.1 Thread Library Overview](#61-thread-library-overview)
  - [6.2 Asynchronous vs Synchronous Threading](#62-asynchronous-vs-synchronous-threading)
  - [6.3 Pthreads Overview](#63-pthreads-overview)
  - [6.4 Pthreads Example: Integer Summation (Figure 4.11)](#64-pthreads-example-integer-summation-figure-411)
  - [6.5 Pthreads: Creating and Joining Multiple Threads](#65-pthreads-creating-and-joining-multiple-threads)
  - [6.6 pthread_create() Details](#66-pthread_create-details)
  - [6.7 Windows Thread Example (Figure 4.13)](#67-windows-thread-example-figure-413)
- [7. Java Threads](#7-java-threads)
  - [7.1 Java Thread Overview](#71-java-thread-overview)
  - [7.2 Runnable Interface](#72-runnable-interface)
  - [7.3 Lambda Expressions](#73-lambda-expressions)
  - [7.4 join()](#74-join)
  - [7.5 Comparison with Pthreads/Windows](#75-comparison-with-pthreadswindows)
- [8. Java Executor Framework](#8-java-executor-framework)
  - [8.1 Executor Overview](#81-executor-overview)
  - [8.2 Thread Pool Types](#82-thread-pool-types)
  - [8.3 Benefits of Thread Pools](#83-benefits-of-thread-pools)
  - [8.4 Callable and Future: Returning Results](#84-callable-and-future-returning-results)
  - [8.5 execute() vs submit()](#85-execute-vs-submit)
  - [8.6 JVM and Host OS Relationship](#86-jvm-and-host-os-relationship)
- [9. Lab: Pthreads Multithreaded Programming](#9-lab-pthreads-multithreaded-programming)
  - [9.1 Lab Overview: Splitting Array Summation Across Multiple Threads](#91-lab-overview-splitting-array-summation-across-multiple-threads)
  - [9.2 Thread Function Implementation](#92-thread-function-implementation)
  - [9.3 Main Function](#93-main-function)
  - [9.4 Code Analysis](#94-code-analysis)
  - [9.5 Why the thread_ids Array Is Needed](#95-why-the-thread_ids-array-is-needed)
  - [9.6 Observing Race Conditions](#96-observing-race-conditions)
  - [9.7 Pthreads Integer Summation (Textbook Example Variant)](#97-pthreads-integer-summation-textbook-example-variant)
  - [9.8 Lab Key Takeaways](#98-lab-key-takeaways)
- [Summary](#summary)
- [Self-Check Questions](#self-check-questions)
- [References](#references)

---

<br>

## 1. Thread Concepts

### 1.1 The Concept of a Thread

A **Thread** is the **basic unit of CPU utilization** within a process.

If a process is a factory, then threads are the workers inside it. They share the same building (code, data, files) but each has their own workstation (stack) and tracks their own progress (PC, registers).

What each thread **owns independently**:
- Thread ID
- Program Counter (PC)
- Register Set
- **Stack** (function calls, local variables)

> **Definition:** The **Program Counter (PC)** is a register that holds the memory address of the next instruction to be executed.

> **Definition:** The **Register Set** is the collection of CPU registers (general-purpose, status, etc.) whose values define a thread's execution state.

What threads within the same process **share**:
- Code section (program code)
- Data section (global variables)
- OS resources (open files, signals, etc.)

A traditional process has a single thread of control,
while a modern process can have **multiple threads** of control.

> **Key Point:** Threads are sometimes called **lightweight processes**. If a process is the **unit of resource ownership** (address space, files, etc.), a thread is the **unit of scheduling** (PC, stack, registers). Multiple execution flows can be created within a single process, saving resources while achieving parallelism.

### 1.2 Single-Threaded vs Multithreaded Processes

![Figure 1. Structure of a single-threaded process](../../images/Week04_Figure-4-1-Single.png)

*Figure 1. Structure of a single-threaded process*

![Figure 2. Structure of a multithreaded process](../../images/Week04_Figure-4-1-Multi.png)

*Figure 2. Structure of a multithreaded process*

- Single-threaded: one execution flow, one PC, one stack
- Multithreaded: **multiple execution flows**, each with its own independent PC and stack
- **Code, data, and files are shared across all threads**

> **[Computer Architecture]** The CPU fetches the instruction at the address in the PC and then updates the PC to the next instruction's address to continue execution. Each thread having an independent PC therefore means that each thread can execute different locations in the code simultaneously. During a context switch, the kernel saves/restores the thread's PC, registers, stack pointer, etc.

### 1.3 Thread vs Process Comparison

| Category | Process | Thread |
|----------|---------|--------|
| Creation cost | **High** (memory and resource allocation) | **Low** (only stack and registers needed) |
| Context switching | **Slow** (address space switch) | **Fast** (same address space) |
| Memory sharing | Isolated by default (IPC (Inter-Process Communication) such as pipes or sockets required) | **Naturally shared** (code, data) |
| Independence | High (one dying has little effect on others) | Low (one dying can affect the entire process) |
| Communication | IPC required (pipes, sockets, etc.) | Direct communication via global variables |

*Table 1. Comparison of processes and threads*

**IPC (Inter-Process Communication)** was covered in detail in Week 3. Since threads share the same address space, they can communicate directly through shared memory without IPC.

Threads have the advantage in creation cost and context switching because the threads of one process share an address space. A new thread needs only its own stack and registers, and a switch between threads of the same process does not change the address space.

> **[Computer Architecture]** The **TLB (Translation Lookaside Buffer)** is a hardware cache that stores recent virtual-to-physical address translations to speed up translation, and a **page table** is the OS's mapping from a program's logical addresses to physical RAM locations. Each process has its own page table, so switching processes forces the CPU to load a different one.
>
> Thread context switching is faster than process switching because threads of the same process share the address space, so **no TLB flush is needed**. When switching processes, the page table changes, so unless TLB entries are tagged with an address-space identifier such as an ASID, the TLB must be invalidated, which causes frequent TLB misses and degrades performance.

Threads are called **Lightweight Processes** because, as the table shows, their creation and switching costs are lower than those of processes.

The difference between threads and processes, and the reason threads are called lightweight processes, come down to distinguishing what is **shared** (code, data, files) from what is **independent** (PC, registers, stack).

### 1.4 Why Use Threads: Real-World Examples

**Web Browser:**
- Thread 1: Receiving data from the network
- Thread 2: Rendering images and text
- Thread 3: Handling user input

**Word Processor:**
- Thread 1: Displaying the document on screen
- Thread 2: Handling keystrokes
- Thread 3: Spell/grammar checking (background)

**Thumbnail Generation in a Photo App:**
- A separate thread processes each image in the collection
- Parallel processing reduces total elapsed time

### 1.5 Multithreaded Web Server

![Figure 3. Multithreaded server architecture](../../images/Week04_Figure-4-2.png)

*Figure 3. Multithreaded server architecture*

**Traditional approach**: Create a new **process** per request → time-consuming, resource-wasteful

**Modern approach**: Create a new **thread** per request
- Shares the same address space, so it is **fast and lightweight**
- Advantageous for handling a large number of concurrent connections

The Linux kernel itself is multithreaded. `kthreadd` (pid=2) is the parent of all other kernel threads.

> **Note:** Modern high-performance servers have evolved beyond the thread-per-request model to use **event loop** architectures. For example, Nginx uses a few worker processes, each running an event loop that handles tens of thousands of concurrent connections via I/O multiplexing with `epoll`/`kqueue`. Node.js also uses a single-threaded event loop. However, the thread-per-request model remains important as a fundamental concept, and Java servlet containers (Tomcat, etc.) use this model.

---

<br>

## 2. Benefits of Multithreading

### 2.1 Four Benefits of Threads

**1. Responsiveness**
- The UI thread can continue responding
- Long-running tasks execute **asynchronously** in a separate thread
- Example: The interface remains responsive during lengthy processing after a button click

**2. Resource Sharing**
- Sharing between processes requires shared memory or message passing
- Threads **share code, data, and files by default**
- Multiple activities can be performed within the same address space

**3. Economy**
- Thread creation is **much cheaper** than process creation
  - Lower memory and resource allocation costs
- Context switching between threads is also **much faster**
  - Same address space, so no TLB flush is needed

**4. Scalability**
- True **parallel execution** is possible on multiprocessor/multicore systems
- A single-threaded process uses only **1 core** regardless of how many cores are available
- A multithreaded process can execute each thread on a different core simultaneously

| Benefit | Key Description | Representative Example |
|---------|----------------|----------------------|
| **Responsiveness** | Program stays responsive during blocking | Web browser UI |
| **Resource Sharing** | Automatic resource sharing within the same address space | Global variable access |
| **Economy** | Lower creation/switching costs than processes | Web server request handling |
| **Scalability** | Parallel execution on multicore | Video encoding, scientific computing |

*Table 2. Four benefits of threads with representative examples*

When a web server creates threads instead of processes for each request, overhead is significantly reduced.

> **Key Point:** Each of the four benefits of threads (Responsiveness, Resource Sharing, Economy, Scalability) comes down to one **key reason**. The program stays responsive during blocking, threads share the address space, creation and switching are cheap, and threads run in parallel on multiple cores.

---

<br>

## 3. Multicore Programming

### 3.1 Concurrency vs Parallelism

**Concurrency**
- Multiple tasks **making progress** at the same time
- Possible even on a single core through **interleaving** by time-sharing

![Figure 4. Concurrent execution on a single-core system](../../images/Week04_Figure-4-3.png)

*Figure 4. Concurrent execution on a single-core system*

**Parallelism**
- Multiple tasks **actually executing simultaneously**
- Only possible on multicore (or multiprocessor) systems, where each core runs a different thread

![Figure 5. Parallel execution on a multicore system](../../images/Week04_Figure-4-4.png)

*Figure 5. Parallel execution on a multicore system*

Concurrency without parallelism is possible, but parallelism without concurrency is not.

Concurrency is one person alternating between cooking and laundry (both in progress, but only one at a time). Parallelism is two people (one cooking, one doing laundry) truly working at the same time.

> **Key Point:** The distinction between concurrency and parallelism must be clearly understood. Concurrency is a **logical concept** that includes tasks alternating execution on a single core. Parallelism is a **physical concept** meaning actual simultaneous execution across multiple cores.

### 3.2 Single-Core vs Multicore Execution Comparison

**Single-Core System (Figure 4):**
- 4 threads: T1, T2, T3, T4
- Only one runs at a time → concurrency achieved through **interleaving**
- Not true parallelism

**Multicore System (Figure 5):**
- Core 1: Alternates between T1 and T3
- Core 2: Alternates between T2 and T4
- T1 and T2 execute **simultaneously** → **true parallelism**

| Category | Single-Core | Multicore |
|----------|------------|-----------|
| Concurrency | Yes (interleaving) | Yes (parallel) |
| Parallelism | No | **Yes** |
| Performance gain | Only time-sharing | Actual throughput increase |

*Table 3. Comparison of single-core and multicore systems*

### 3.3 Five Challenges of Multicore Programming

Challenges that must be overcome to **effectively utilize** multicore systems:

**1. Identifying tasks**
- Must find separable, **independent** tasks
- Ideally, there should be no dependencies between tasks

**2. Balance**
- Must distribute **equal workloads** to each core
- Allocating a separate core to a low-contribution task is inefficient

**3. Data splitting**
- Must **properly partition data** alongside tasks and distribute to each core
- Example: Dividing an array into N equal parts with each core handling one portion

**4. Data dependency**
- If there are data dependencies between tasks, **synchronization** is needed
- If Task B requires the result of Task A, the order must be guaranteed
- Synchronization is covered in detail in Week 9

**5. Testing and debugging**
- Parallel execution allows for **various execution paths**
- **Non-deterministic** results can occur
- Hard-to-reproduce bugs (heisenbugs) emerge

Due to these challenges, many experts argue that the multicore era requires **fundamentally new** software design approaches.

The term **heisenbug** derives from Heisenberg's Uncertainty Principle and refers to bugs that disappear when you try to observe (debug) them. A classic example in multithreaded programs is when attaching a debugger changes the timing, preventing the bug from reproducing.

### 3.4 Amdahl's Law

A law that describes the limit of overall performance improvement when only **a portion** of the system is improved.

$$
\text{speedup} \leq \frac{1}{S + \frac{1-S}{N}}
$$

- **S** = serial execution fraction (proportion of the serial portion)
- **N** = number of processing cores

In this formula, S is the fraction of the program that must execute serially (cannot be parallelized), and N is the number of cores. The denominator represents: serial time (S) + parallel time divided among N cores ((1-S)/N).

Key implications:
- Even as N approaches infinity, the speedup converges to **1/S**
- The serial portion acts as a **bottleneck**

**Numerical examples:**

| S (serial fraction) | N = 2 | N = 4 | N = 8 | N → ∞ |
|:---:|:---:|:---:|:---:|:---:|
| 5% | 1.90x | 3.48x | 5.93x | **20.00x** |
| 10% | 1.82x | 3.08x | 4.71x | **10.00x** |
| 25% | 1.60x | 2.29x | 2.91x | **4.00x** |
| 50% | 1.33x | 1.60x | 1.78x | **2.00x** |

*Table 4. Maximum speedup by serial fraction and number of cores*

Example: A program that is 75% parallel + 25% serial
- 2 cores → **1.6x** speedup
- 4 cores → about **2.29x** speedup
- No matter how many cores are added, the maximum is **4x** (= 1/0.25)

The larger the serial fraction, the more **limited** the performance improvement from adding cores.

![Figure 6. Speedup versus number of cores under Amdahl's Law](../../images/Week04_Amdahl.png)

*Figure 6. Speedup versus number of cores under Amdahl's Law*

- The smaller S is (higher parallelization ratio), the greater the effect of adding cores
- If S = 0.50, the maximum is 2x regardless of the number of cores

> **Key Point:** Substituting S and N into the Amdahl's Law formula gives the upper bound on speedup with N cores. In particular, **speedup = 1/S when N → ∞**.

> **[Parallel Computing]** Amdahl's Law is a core concept in parallel algorithm design. No matter how excellent a parallel algorithm is, if there are portions that must execute sequentially (e.g., result merging, initialization), those portions determine the upper bound of speedup.

### 3.5 Types of Parallelism

**Data Parallelism**
- Distributes **the same operation** across **subsets of data**
- Data is partitioned, and each core performs the same task
- Example: Summing an array of size N
  - Core 0: Sum [0] to [N/2-1]
  - Core 1: Sum [N/2] to [N-1]

**Task Parallelism**
- Distributes **different operations (tasks)** to each thread
- Different tasks may operate on the same data
- Example: For an array
  - Core 0: Calculate mean
  - Core 1: Calculate standard deviation

**Data Parallelism vs Task Parallelism Comparison:**

![Figure 7. Data parallelism and task parallelism](../../images/Week04_Figure-4-5.png)

*Figure 7. Data parallelism and task parallelism*

| Category | Data Parallelism | Task Parallelism |
|----------|-----------------|------------------|
| Data distribution | **Partitioned** and distributed | Same data possible |
| Operation type | **Same** operation | **Different** operations |
| Scalability | Proportional to data size | Depends on number of tasks |

*Table 5. Comparison of data parallelism and task parallelism*

In practice, **hybrid** forms are common.

GPU programming (CUDA, OpenCL) is a representative use case of data parallelism. Thousands of cores perform the same operation on different data fragments simultaneously. In contrast, microservice architectures are closer to task parallelism because different services perform different functions.

---

<br>

## 4. User Threads and Kernel Threads

![Figure 8. User threads and kernel threads](../../images/Week04_Figure-4-6.png)

*Figure 8. User threads and kernel threads*

**User Threads:**
- Managed by user-level libraries (without kernel support)
- Examples: POSIX Pthreads, Windows threads, Java threads

Pure user-level threads are managed entirely by a library in user space. The library maintains its own thread table and performs context switches without kernel involvement. The kernel is unaware of these threads, which means if one user thread makes a blocking system call, all threads in that process may be blocked. This is the many-to-one model of Section 5.1.

**Kernel Threads:**
- **Directly managed** by the OS kernel
- Supported by virtually all modern OSes: Windows, Linux, macOS

The key question is **how** user threads should be **mapped** to kernel threads.

> **Key Point:** A common source of confusion with the terms user thread and kernel thread is that Pthreads and Java threads are ultimately mapped to kernel threads for execution. Here, a user thread means **a thread created and managed through user-level APIs**, while a kernel thread means **a thread that the kernel's scheduler recognizes and directly schedules**. The mapping model (many-to-one, one-to-one, many-to-many) determines the relationship between the two.

The examples listed (Pthreads, Java threads) are called user threads because they are created via user-level APIs. However, on modern Linux, each user thread maps one-to-one to a kernel thread, and Section 5 explains why.

---

<br>

## 5. Multithreading Models

### 5.1 Many-to-One Model

![Figure 9. Many-to-one model](../../images/Week04_Figure-4-7.png)

*Figure 9. Many-to-one model*

Multiple user threads map to **a single** kernel thread.

Advantages:
- Thread management is **efficient** since it is done in user space

Disadvantages:
- If one thread makes a **blocking system call** → **the entire process blocks**
- **True parallelism is impossible**. Because there is only one kernel thread, the kernel can schedule only one thread at a time

Use cases:
- Former Solaris Green Threads
- Early Java (Green Threads)
- **Rarely used** in modern systems

### 5.2 One-to-One Model

![Figure 10. One-to-one model](../../images/Week04_Figure-4-8.png)

*Figure 10. One-to-one model*

Each user thread maps to **one** kernel thread.

Advantages:
- If one thread blocks, **other threads can continue executing**
- **True parallelism** achievable on multiprocessors

Disadvantages:
- Creating a user thread requires **creating a kernel thread** as well → overhead
- Creating too many threads can **degrade system performance**

Use cases:
- Used by **Linux** and **Windows** operating systems
- The most widely used model today

### 5.3 Many-to-Many Model

![Figure 11. Many-to-many model](../../images/Week04_Figure-4-9.png)

*Figure 11. Many-to-many model*

Multiple user threads map to **an equal or smaller number of** kernel threads.

Advantages:
- Developers can create as many user threads as desired
- Kernel threads can execute **in parallel**
- If one thread blocks, the kernel can **schedule another thread**

Disadvantages:
- **Very complex to implement**

The complexity arises from needing a user-level scheduler that coordinates with the kernel scheduler, plus mechanisms like upcalls for the kernel to notify the user-level scheduler about events. An upcall is a mechanism where the kernel sends a notification to a user-level scheduler, for example, alerting it that a thread is about to block so the scheduler can switch to a different user thread.

Theoretically the most flexible, but in practice the one-to-one model dominates.

> **Note:** **One-to-One Kernels and User-Level Scheduling in Runtimes.** The widely used general-purpose operating systems settled on one-to-one. NPTL, the Pthreads implementation in glibc since 2.3.2 for the Linux 2.6 kernel, maps each thread to one kernel scheduling entity [1], Windows treats each thread as the basic unit to which it allocates processor time [2], and macOS implements Pthreads on top of Mach kernel threads [3]. The many-to-many idea is used again one layer up, in language runtimes. The Go runtime multiplexes many goroutines onto a set of OS threads and, when one goroutine blocks in a system call, moves the others on the same thread to a different thread. It does so because a goroutine starts with a few kilobytes of stack, so hundreds of thousands fit in one address space [4]. The scheduler of JDK 21 (2023) likewise assigns virtual threads to OS threads in an M:N manner, and the operating system schedules those OS threads as usual [5].

### 5.4 Two-Level Model

![Figure 12. Two-level model](../../images/Week04_Figure-4-10.png)

*Figure 12. Two-level model*

**Many-to-many** + allows **one-to-one**

- Most user threads are managed with many-to-many
- Specific **critical threads** can be **directly bound** to kernel threads
  - Example: Threads requiring real-time processing

In practice, the one-to-one model became standard due to implementation complexity; many-to-many is used internally by some concurrency libraries.

### 5.5 Multithreading Model Summary

| Model | Mapping | Advantages | Disadvantages | OS Used |
|-------|---------|------------|---------------|---------|
| Many-to-One | N:1 | Efficient management | Entire process blocks on blocking, no parallelism | Former Solaris |
| **One-to-One** | 1:1 | High concurrency, parallel execution | Thread count limited (overhead) | **Linux, Windows** |
| Many-to-Many | N:M | Flexible, parallel + non-blocking | Complex implementation | Some libraries |
| Two-Level | N:M + 1:1 | Flexible + critical thread binding | Complex implementation | Former Solaris, IRIX |

*Table 6. Comparison of multithreading models*

Key points:
- As processing cores increased, kernel thread count limits became less important
- Most modern OSes adopt the **one-to-one** model

---

<br>

## 6. Thread Libraries

### 6.1 Thread Library Overview

A **thread library** provides an **API** for thread creation and management.

Two implementation approaches:

**1. User-level library (user space)**
- All code and data structures reside in user space
- Library function call = **local function call** (not a system call)

**2. Kernel-level library (kernel space)**
- Code and data structures reside in kernel space
- Library function call = **system call**

Three major thread libraries:
1. **POSIX Pthreads**: user-level or kernel-level
2. **Windows Threads**: kernel-level
3. **Java Threads**: runs on the JVM, uses the host OS's library

### 6.2 Asynchronous vs Synchronous Threading

Two main thread creation strategies:

**Asynchronous Threading**
- Once the parent thread creates a child thread, they execute **independently**
- **Little data sharing** between parent and child
- Example: In a multithreaded web server, each request is handled by an independent thread

**Synchronous Threading**
- The parent thread **waits (joins)** for all child threads to complete
- Child threads **deliver results** to the parent upon completion
- **Significant data sharing** between tasks
- Example: In parallel summation, the parent merges partial sums from each thread

The examples in Sections 6.4-6.7 all follow the **synchronous threading** pattern.

### 6.3 Pthreads Overview

**POSIX Pthreads** is the IEEE 1003.1c standard.

This is a **specification**, not an **implementation**.
OS designers are free to choose their implementation approach.

Key API functions:

| Function | Description |
|----------|-------------|
| `pthread_create()` | Create a new thread |
| `pthread_join()` | Wait for thread termination |
| `pthread_exit()` | Terminate the current thread |
| `pthread_attr_init()` | Initialize thread attributes |

*Table 7. Key Pthreads API functions*

Supported environments: UNIX, Linux, macOS
- Windows does not natively support it (third-party implementations exist)

### 6.4 Pthreads Example: Integer Summation (Figure 4.11)

```c
#include <pthread.h>
#include <stdio.h>
#include <stdlib.h>

int sum;  /* Global variable: shared data between threads */
void *runner(void *param);  /* Function to be executed by the thread */

int main(int argc, char *argv[])
{
    pthread_t tid;           /* Thread identifier */
    pthread_attr_t attr;     /* Thread attributes */

    pthread_attr_init(&attr);           /* Initialize default attributes */
    pthread_create(&tid, &attr,         /* Create thread */
                   runner, argv[1]);
    pthread_join(tid, NULL);            /* Wait for thread completion */

    printf("sum = %d\n", sum);
}

void *runner(void *param)
{
    int i, upper = atoi(param);
    sum = 0;
    for (i = 1; i <= upper; i++)
        sum += i;
    pthread_exit(0);  /* Terminate thread */
}
```

**Execution flow** (input = 5):

1. `main()` calls `pthread_attr_init(&attr)` to set default attributes
2. `pthread_create(&tid, &attr, runner, argv[1])`
   - Creates a new thread, starts execution at `runner("5")`
3. With `pthread_join(tid, NULL)`, the parent **waits** for the child to complete
4. Child thread (`runner`):
   - `upper = 5`, sum = 1+2+3+4+5 = **15**
   - Terminates with `pthread_exit(0)`
5. Parent: `printf("sum = %d\n", sum)` → prints **"sum = 15"**

> **Key Point:**
> - `sum` is a **global variable** → shared by all threads
> - Without `pthread_join()`, the parent might terminate first
> - `runner()` takes a `void *` parameter and returns `void *`

### 6.5 Pthreads: Creating and Joining Multiple Threads

**Multiple thread join pattern (Figure 4.12):**

```c
#define NUM_THREADS 10

pthread_t workers[NUM_THREADS];

/* Create threads */
for (int i = 0; i < NUM_THREADS; i++)
    pthread_create(&workers[i], NULL, task_func, &args[i]);

/* Wait for all threads to complete */
for (int i = 0; i < NUM_THREADS; i++)
    pthread_join(workers[i], NULL);
```

- The creation loop and join loop are **separated**
- All threads execute **in parallel**, then are joined sequentially
- A commonly used pattern on multicore systems

### 6.6 pthread_create() Details

```c
int pthread_create(
    pthread_t *thread,             /* Variable to store thread ID */
    const pthread_attr_t *attr,    /* Thread attributes (NULL = defaults) */
    void *(*start_routine)(void*), /* Function for the thread to execute */
    void *arg                      /* Argument to pass to the function */
);
```

**Parameter descriptions:**

| Parameter | Role |
|-----------|------|
| `thread` | Stores the ID of the newly created thread |
| `attr` | Stack size, scheduling info, etc. (defaults if NULL) |
| `start_routine` | Function pointer of the form `void *func(void *param)` |
| `arg` | Argument to be passed to start_routine (void * type) |

*Table 8. Parameters of `pthread_create()`*

**Reading the declaration:** In `void *(*start_routine)(void*)`, `start_routine` is a pointer to a function that takes a `void *` parameter and returns `void *`. The `void *` type acts as a generic pointer and can point to an object of any data type.

Return value: 0 on success, error number on failure

### 6.7 Windows Thread Example (Figure 4.13)

Windows defines its own type aliases: `DWORD` (32-bit unsigned integer), `HANDLE` (opaque OS resource identifier), `LPVOID` (equivalent to `void *`), and `WINAPI` (calling-convention keyword, which can be treated as decoration when reading the code).

```c
#include <windows.h>
#include <stdio.h>

DWORD Sum;  /* Shared data (unsigned 32-bit integer) */

DWORD WINAPI Summation(LPVOID Param)
{
    DWORD Upper = *(DWORD*)Param;
    for (DWORD i = 1; i <= Upper; i++)
        Sum += i;
    return 0;
}

int main(int argc, char *argv[])
{
    DWORD ThreadId;
    HANDLE ThreadHandle;
    int Param = atoi(argv[1]);

    ThreadHandle = CreateThread(
        NULL,        /* Default security attributes */
        0,           /* Default stack size */
        Summation,   /* Thread function */
        &Param,      /* Parameter to pass to thread function */
        0,           /* Default creation flags */
        &ThreadId);  /* Returns thread identifier */

    WaitForSingleObject(ThreadHandle, INFINITE);
    CloseHandle(ThreadHandle);
    printf("sum = %d\n", Sum);
}
```

**Comparison with Pthreads:**

| Category | Pthreads | Windows Threads |
|----------|---------|-----------------|
| Header | `<pthread.h>` | `<windows.h>` |
| Thread creation | `pthread_create()` | `CreateThread()` |
| Wait for termination | `pthread_join()` | `WaitForSingleObject()` |
| Wait for multiple | for loop + `pthread_join()` | `WaitForMultipleObjects()` |
| Thread termination | `pthread_exit()` | `return 0;` or `ExitThread()` |
| Handle cleanup | Automatic | `CloseHandle()` required |
| Shared data | Global variables | Global variables (DWORD, etc.) |

*Table 9. API comparison of Pthreads and Windows threads*

**WaitForMultipleObjects() example:**
```c
/* Wait until all N thread handles in the array have completed */
WaitForMultipleObjects(N, THandles, TRUE, INFINITE);
```

---

<br>

## 7. Java Threads

Java threads are presented here for comparison with Pthreads. The C examples in this note, including the lab in Section 9, use Pthreads. The concepts of creating, starting, and joining threads matter more than the Java syntax.

### 7.1 Java Thread Overview

In Java, threads are the **fundamental model of program execution**.
- Every Java program runs in at least one thread (the main thread)
- Runs on the **JVM** → uses the host OS's thread library
  - Windows → Windows API
  - Linux/macOS → Pthreads API

Two ways to create threads:

1. **Extend the Thread class** and override `run()`
2. **Implement the Runnable interface** (more common)

The Runnable approach is recommended because Java does not support multiple inheritance of classes, so a class that extends Thread cannot extend any other class.

### 7.2 Runnable Interface

**Method 1: Implement the Runnable interface**

```java
class Task implements Runnable {
    public void run() {
        System.out.println("I am a thread.");
    }
}

// Create and start a thread
Thread worker = new Thread(new Task());
worker.start();  // Executes run() in a new thread
```

What the `start()` method does:
1. **Allocates memory and initializes** a new thread in the JVM
2. Calls the `run()` method to make the thread **runnable**

> **Caution:** If you call `run()` directly, no new thread is created and it executes in the **same thread** that called it.
> You must call `start()` to create a new thread.

### 7.3 Lambda Expressions

**Method 2: Lambda expressions (Java 8+)**

A lambda expression is a compact, anonymous function written inline, which eliminates the need to define a whole class. A functional interface is any interface with exactly one abstract method, which lets Java infer what the lambda should implement.

Runnable is a **functional interface** with only one abstract method → lambda can be used

```java
// Concisely expressed with lambda
Runnable task = () -> {
    System.out.println("I am a thread.");
};

Thread worker = new Thread(task);
worker.start();
```

Even more concise:

```java
new Thread(() -> {
    System.out.println("I am a thread.");
}).start();
```

Using lambda expressions allows defining thread tasks inline without a separate class definition, making **code more concise**.

### 7.4 join()

To wait for a child thread to complete, the parent uses `join()`:

```java
Thread worker = new Thread(new Task());
worker.start();

try {
    worker.join();  // Wait until worker finishes
} catch (InterruptedException ie) {
    // Handle interrupt during wait
}

System.out.println("Worker finished!");
```

**Multiple thread join pattern:**

```java
Thread[] workers = new Thread[10];
for (int i = 0; i < 10; i++) {
    workers[i] = new Thread(new Task());
    workers[i].start();
}
for (int i = 0; i < 10; i++) {
    try { workers[i].join(); }
    catch (InterruptedException ie) { }
}
```

### 7.5 Comparison with Pthreads/Windows

| Category | Pthreads (C) | Windows (C) | Java |
|----------|-------------|-------------|------|
| Creation | `pthread_create()` | `CreateThread()` | `new Thread().start()` |
| Waiting | `pthread_join()` | `WaitForSingleObject()` | `thread.join()` |
| Termination | `pthread_exit()` | `return` / `ExitThread()` | `run()` returns |
| Shared data | Global variables | Global variables | **Object fields** (no global variables) |
| Returning results | Difficult (`void *`) | Difficult | **Callable/Future** |

*Table 10. Comparison of Pthreads, Windows, and Java threads*

Java characteristics:
- **No concept of global data**
- Data sharing between threads is **explicitly set up through objects**
- The JVM internally uses the host OS's thread library

---

<br>

## 8. Java Executor Framework

### 8.1 Executor Overview

Available since Java 5 in the `java.util.concurrent` package.

**Executor interface:**
```java
public interface Executor {
    void execute(Runnable command);
}
```

Difference from the traditional approach:
```java
// Traditional: Create thread directly
Thread t = new Thread(new Task());
t.start();

// Executor approach: Separate thread creation from execution
Executor service = new SomeExecutor();
service.execute(new Task());
```

> **Definition:** The **producer-consumer model** is a pattern where one part of the program generates work items (producer) and another part executes them (consumer). In an Executor, your code produces tasks (`Runnable` objects) and the thread pool's threads consume and run them.

> **[Software Engineering]** The **Strategy Pattern** is a design pattern that encapsulates an algorithm or execution policy in a separate object so that it can be swapped without changing the code that uses it, and the Executor pattern is an example of it. By separating the task (what to do) from the execution strategy (how to execute), the same task can be run in various ways: single thread, thread pool, scheduling, etc.

### 8.2 Thread Pool Types

Factory methods of the `Executors` class:

| Method | Description |
|--------|-------------|
| `newSingleThreadExecutor()` | Thread pool of size 1, guarantees sequential execution |
| `newFixedThreadPool(int n)` | Maintains a fixed pool of n threads |
| `newCachedThreadPool()` | Creates threads as needed, **reuses** idle threads |

*Table 11. Thread pool factory methods of the `Executors` class*

```java
// Fixed thread pool example
ExecutorService pool = Executors.newFixedThreadPool(4);

for (int i = 0; i < 100; i++) {
    pool.execute(new Task());  // 100 tasks, processed by 4 threads
}

pool.shutdown();  // Shut down pool after all tasks complete
```

Using thread pools reduces thread creation/destruction costs and **limits** the number of concurrent threads.

### 8.3 Benefits of Thread Pools

**1. Fast response through reusing existing threads**
- Saves the cost of creating threads each time
- Already existing threads perform tasks immediately

**2. Limiting the number of threads**
- Prevents excessive system resource usage
- Fixed pool: Only up to n threads execute concurrently

**3. Separation of task and execution mechanism**
- Separates task definition (what to do) from execution strategy (how to execute)
- Various strategies possible: delayed execution, periodic execution, etc.

Pool size should be configured considering **CPU count, memory, and expected concurrent requests**.

### 8.4 Callable and Future: Returning Results

**Problem**: Runnable's `run()` has no return value (`void`)

**Solution**: `Callable<V>` interface + `Future<V>`

```java
import java.util.concurrent.*;

class Summation implements Callable<Integer> {
    private int upper;

    public Summation(int upper) {
        this.upper = upper;
    }

    public Integer call() {
        int sum = 0;
        for (int i = 1; i <= upper; i++)
            sum += i;
        return new Integer(sum);
    }
}
```

- `Callable`'s `call()` method can **return a result**
- The returned result is received through a `Future` object

**Full example (Figure 4.14):**

```java
import java.util.concurrent.*;

class Summation implements Callable<Integer> {
    private int upper;
    public Summation(int upper) { this.upper = upper; }

    public Integer call() {
        int sum = 0;
        for (int i = 1; i <= upper; i++)
            sum += i;
        return new Integer(sum);
    }
}

public class Driver {
    public static void main(String[] args) {
        int upper = Integer.parseInt(args[0]);
        ExecutorService pool =
            Executors.newSingleThreadExecutor();
        Future<Integer> result =
            pool.submit(new Summation(upper));

        try {
            System.out.println("sum = " + result.get());
        } catch (InterruptedException |
                 ExecutionException ie) { }
    }
}
```

- `submit()` → Submits a task and returns a **Future**
- `result.get()` → **Blocks** until the result is ready

### 8.5 execute() vs submit()

| Method | Parameter | Return Value | When to Use |
|--------|-----------|-------------|-------------|
| `execute(Runnable)` | Runnable | None (`void`) | Tasks that do not need results |
| `submit(Callable)` | Callable | `Future<V>` | Tasks that **need results** |
| `submit(Runnable)` | Runnable | `Future<?>` | Only checking completion status |

*Table 12. Comparison of `execute()` and `submit()`*

**Thread pool example (Figure 4.15):**

```java
import java.util.concurrent.*;

public class ThreadPoolExample {
    public static void main(String[] args) {
        int numTasks = Integer.parseInt(args[0].trim());
        ExecutorService pool = Executors.newCachedThreadPool();

        for (int i = 0; i < numTasks; i++)
            pool.execute(new Task());

        pool.shutdown();  // Reject new tasks, shut down after existing tasks complete
    }
}
```

### 8.6 JVM and Host OS Relationship

```text
 ┌──────────────────────────────┐
 │      Java Application        │
 │   (Thread, Executor, ...)    │
 ├──────────────────────────────┤
 │             JVM              │
 │     Java Thread API impl.    │
 ├──────────────────────────────┤
 │           Host OS            │
 │    Windows → Windows API     │
 │    Linux/macOS → Pthreads    │
 └──────────────────────────────┘
```

*Figure 13. Layers of a Java application, the JVM, and the host OS*

- The JVM specification does not prescribe **how** Java threads are **mapped** to the OS
- It depends on the implementation:
  - **Windows**: One-to-one model → each Java thread maps to a kernel thread
  - **Linux/macOS**: Maps using the Pthreads API
- As a result, Java threads are also managed by the **OS scheduler**

---

<br>

## 9. Lab: Pthreads Multithreaded Programming

### 9.1 Lab Overview: Splitting Array Summation Across Multiple Threads

**Goal**: Split the summation of a 1000-element array across 4 threads

**Applying data parallelism:**
- Thread 0: Sum [0] to [249]
- Thread 1: Sum [250] to [499]
- Thread 2: Sum [500] to [749]
- Thread 3: Sum [750] to [999]

```mermaid
graph TD
    A["Array"] -->|"0 ~ 249"| T0["Thread 0<br/>partial[0]"]
    A -->|"250 ~ 499"| T1["Thread 1<br/>partial[1]"]
    A -->|"500 ~ 749"| T2["Thread 2<br/>partial[2]"]
    A -->|"750 ~ 999"| T3["Thread 3<br/>partial[3]"]
    T0 --> S["Total Sum"]
    T1 --> S
    T2 --> S
    T3 --> S
```

*Figure 14. Data-parallel split of a 1000-element array summation across four threads*

### 9.2 Thread Function Implementation

```c
#include <pthread.h>
#include <stdio.h>

#define NUM_THREADS 4
#define ARRAY_SIZE  1000

int array[ARRAY_SIZE];
int partial_sum[NUM_THREADS];

void *sum_array(void *arg)
{
    int id    = *(int *)arg;
    int chunk = ARRAY_SIZE / NUM_THREADS;
    int start = id * chunk;
    int end   = start + chunk;

    partial_sum[id] = 0;
    for (int i = start; i < end; i++)
        partial_sum[id] += array[i];

    printf("Thread %d: partial_sum = %d\n",
           id, partial_sum[id]);
    pthread_exit(NULL);
}
```

- Each thread handles a **different segment** of the array based on `id`
- Results are stored in `partial_sum[id]` (**separate index** for each thread)

### 9.3 Main Function

```c
int main()
{
    pthread_t threads[NUM_THREADS];
    int thread_ids[NUM_THREADS];

    /* Initialize array: array[i] = i + 1 */
    for (int i = 0; i < ARRAY_SIZE; i++)
        array[i] = i + 1;

    /* Create threads */
    for (int i = 0; i < NUM_THREADS; i++) {
        thread_ids[i] = i;
        pthread_create(&threads[i], NULL,
                       sum_array, &thread_ids[i]);
    }

    /* Wait for all threads and accumulate results */
    int total = 0;
    for (int i = 0; i < NUM_THREADS; i++) {
        pthread_join(threads[i], NULL);
        total += partial_sum[i];
    }

    printf("Total sum = %d\n", total);
    /* Expected value: 1+2+...+1000 = 500500 */
    return 0;
}
```

### 9.4 Code Analysis

**Execution flow:**
1. `array[i] = i + 1` → [1, 2, 3, ..., 1000]
2. 4 threads created, each handling 250 elements
3. Thread 0: 1+2+...+250 = 31375
4. Thread 1: 251+252+...+500 = 93875
5. Thread 2: 501+502+...+750 = 156375
6. Thread 3: 751+752+...+1000 = 218875
7. `pthread_join()` waits for all threads to complete
8. Total = 31375 + 93875 + 156375 + 218875 = **500500**

**Compiling and running:**
```text
gcc -pthread lab_sum.c -o lab_sum
./lab_sum
```

The `-pthread` flag is required (links the Pthreads library).

### 9.5 Why the thread_ids Array Is Needed

**Incorrect code** (common mistake):
```c
for (int i = 0; i < NUM_THREADS; i++) {
    pthread_create(&threads[i], NULL,
                   sum_array, &i);  /* Dangerous! */
}
```

**Problem:**
- All threads share **the same address of variable `i`**
- By the time a thread runs, `i`'s value may have already changed
- Example: All 4 threads might read `id = 4`

**Correct code:**
```c
int thread_ids[NUM_THREADS];
for (int i = 0; i < NUM_THREADS; i++) {
    thread_ids[i] = i;  /* Separate variable for each thread */
    pthread_create(&threads[i], NULL,
                   sum_array, &thread_ids[i]);
}
```

This is a classic example of a **race condition**, where new threads read the variable `i` while the main thread changes it, and it shows the **data dependency** challenge of Section 3.3.

> **Key Point:** You cannot pass `&i` directly because `pthread_create()` creates threads asynchronously, so by the time the thread actually reads `*(int*)arg`, the value of `i` may have already changed.

### 9.6 Observing Race Conditions

Imagine two people checking the same bank account balance simultaneously and each withdrawing 10,000 won. Both see 50,000 won and both withdraw, but only one withdrawal is recorded, so the bank loses money.

What if all threads share a **single global variable** instead of `partial_sum[id]`?

```c
int global_sum = 0;  /* Shared by all threads */

void *sum_array_bad(void *arg) {
    int id    = *(int *)arg;
    int start = id * (ARRAY_SIZE / NUM_THREADS);
    int end   = start + (ARRAY_SIZE / NUM_THREADS);

    for (int i = start; i < end; i++)
        global_sum += array[i];  /* Race condition! */

    pthread_exit(NULL);
}
```

A **race condition** occurs:
- `global_sum += array[i]` is a 3-step read-modify-write operation
- If multiple threads execute simultaneously, **values can be lost**
- Running multiple times can produce **different results**

Synchronization is covered in detail in Week 9.

> **Key Point:** The root cause of the race condition is that `global_sum += array[i]` is **not an atomic operation**. This single line of C code actually executes in three steps: (1) LOAD `global_sum` into a register, (2) ADD `array[i]`, (3) STORE the result back to `global_sum`. If two threads read the same value simultaneously, one thread's update gets overwritten.

### 9.7 Pthreads Integer Summation (Textbook Example Variant)

Computes the sum from 1 to N for an integer N received as a command-line argument:

```c
#include <pthread.h>
#include <stdio.h>
#include <stdlib.h>

int sum = 0;

void *runner(void *param)
{
    int upper = atoi(param);
    for (int i = 1; i <= upper; i++)
        sum += i;
    pthread_exit(0);
}

int main(int argc, char *argv[])
{
    if (argc != 2) {
        fprintf(stderr, "Usage: %s <integer>\n", argv[0]);
        return 1;
    }
    pthread_t tid;
    pthread_attr_t attr;
    pthread_attr_init(&attr);
    pthread_create(&tid, &attr, runner, argv[1]);
    pthread_join(tid, NULL);
    printf("sum = %d\n", sum);
    return 0;
}
```

Execution: `./a.out 10` → "sum = 55"

### 9.8 Lab Key Takeaways

**Basic Pthreads pattern:**
1. `pthread_attr_init()`: Initialize attributes (defaults are sufficient)
2. `pthread_create()`: Create thread (function pointer + argument)
3. Perform work in the thread function (share results via global variables)
4. `pthread_join()`: Wait for termination
5. Collect and print results

**Precautions:**
- Use **separate variables** when passing arguments to thread functions (to prevent race conditions)
- **Synchronization** is needed when accessing shared variables (avoided in this lab by using separate indices)
- The `-pthread` flag is required when compiling

---

<br>

## Summary

| Concept | Key Summary |
|:--------|:-----------|
| Thread | A thread is the basic unit of CPU utilization within a process that shares code, data, and files but has its own PC, registers, and stack. |
| Benefits of Threads | Threads provide four benefits: responsiveness, resource sharing, economy, and scalability. |
| Multicore Programming | Multicore programming distinguishes concurrency from parallelism and faces five challenges: identifying tasks, balance, data splitting, data dependency, and testing and debugging. |
| Amdahl's Law | The serial fraction S is the bottleneck, so speedup is at most 1/(S + (1-S)/N) and cannot exceed 1/S even as N → ∞. |
| Data Parallelism and Task Parallelism | Data parallelism partitions data and applies the same operation to each part, whereas task parallelism distributes different tasks to threads. |
| Multithreading Models | Many-to-one is rarely used, **one-to-one** is adopted by Linux and Windows, and many-to-many is flexible but complex to implement. |
| Pthreads | Pthreads is the POSIX standard API that creates, waits for, and terminates threads with `pthread_create()`, `pthread_join()`, and `pthread_exit()`. |
| Windows Threads | Windows threads are created with `CreateThread()`, waited for with `WaitForSingleObject()`, and cleaned up with `CloseHandle()`. |
| Java Threads | Java threads define work by implementing `Runnable` or with a lambda, start with `Thread.start()`, and wait with `Thread.join()`. |
| Java Executor Framework | The Executor framework separates tasks from execution with thread pools and returns results through `Callable` and `Future`. |
| Race Condition | A race condition occurs with non-atomic read-modify-write on shared variables and requires synchronization (Week 9). |

---

<br>

## Self-Check Questions

1. **Shared and per-thread resources:** What do threads in the same process share? What does each thread own independently?

   <details>
   <summary>Answer</summary>

   Threads **share** the code segment, data segment, heap, open file descriptors, signal handlers, and process ID. Each thread **independently** owns its thread ID, program counter, register set, and stack.

   </details>

2. **TLB flush:** Why does a thread switch within the same process not require a TLB flush?

   <details>
   <summary>Answer</summary>

   Threads in the same process share the **same address space** (same page table), so virtual-to-physical mappings are identical. Existing TLB entries remain valid, so no flush is needed. A process context switch, by contrast, changes address space and requires either a TLB flush or ASID tagging.

   </details>

3. **Amdahl's Law calculation:** If a program has 20% serial code, what is the maximum speedup with 8 cores according to Amdahl's Law? What about with infinite cores?

   <details>
   <summary>Answer</summary>

   The speedup is $1 / (S + (1-S)/N)$. With S = 0.2 and N = 8, it is $1 / (0.2 + 0.8/8) = 1/0.3 \approx 3.33$ times. With N → ∞, it is $1 / 0.2 = 5$ times. No matter how many cores are added, the serial portion bounds speedup at **5x**.

   </details>

4. **Concurrency and parallelism:** Explain the difference between concurrency and parallelism with an example.

   <details>
   <summary>Answer</summary>

   **Concurrency** is logically overlapping multiple tasks, which includes interleaving them on a single core via time-sharing. **Parallelism** is physically running tasks at the same time, which requires multiple cores. For example, when a browser on a single core interleaves playing music and loading a page, there is concurrency only. When four threads compute simultaneously on a quad-core CPU, there is true parallelism.

   </details>

5. **Why one-to-one is adopted:** Why is the one-to-one multithreading model the most widely used in modern operating systems, despite its overhead of creating a kernel thread for each user thread?

   <details>
   <summary>Answer</summary>

   First, if one thread makes a blocking system call, the others keep running in the kernel, which solves the fatal limitation of the many-to-one model. Second, multiple threads can run truly in parallel on multicore CPUs. Third, the kernel scheduler can adjust each thread's priority individually. The per-thread overhead has been reduced by making kernel thread structures lightweight, and kernel thread count limits matter less as the number of processing cores grows, so the benefits outweigh the cost.

   </details>

---

<br>

## References

1. Linux man-pages project, "pthreads(7): POSIX threads," *Linux man-pages 6.20*, 2026. https://man7.org/linux/man-pages/man7/pthreads.7.html
2. Microsoft, "Processes and Threads," *Microsoft Learn*. https://learn.microsoft.com/en-us/windows/win32/procthread/processes-and-threads
3. Apple Inc., "Mach Overview," in *Kernel Programming Guide*, Aug. 2013. https://developer.apple.com/library/archive/documentation/Darwin/Conceptual/KernelProgramming/Mach/Mach.html
4. The Go Authors, "Frequently Asked Questions (FAQ)," *The Go Programming Language*. https://go.dev/doc/faq
5. R. Pressler and A. Bateman, "JEP 444: Virtual Threads," *OpenJDK*, 2023. https://openjdk.org/jeps/444
