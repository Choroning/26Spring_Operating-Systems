# Chapter 18 — Virtual Machines and Containers

[Repository Guide](../../README.md) | [English](Concepts_Lecture.md) | [한국어](Concepts_Lecture.ko.md)

> **Last Updated:** 2026-12-16

> **Learning Objectives:**
> 1. Explain the three properties a virtual machine monitor must have and the difference between type 1 and type 2 hypervisors
> 2. Explain how trap-and-emulate works and why it requires every sensitive instruction to trap
> 3. Compare how binary translation, paravirtualization, and hardware-assisted virtualization each solve the x86 `popf` problem
> 4. Trace the two-stage address translation of nested paging step by step and compute the number of memory references for one TLB miss
> 5. Explain how namespaces, cgroups, and layered images build a container, and compare virtual machines and containers in isolation, startup, overhead, and kernel sharing

---

## Table of Contents

- [1. Virtual Machines and Virtual Machine Monitors](#1-virtual-machines-and-virtual-machine-monitors)
  - [1.1 What a Virtual Machine Monitor Provides](#11-what-a-virtual-machine-monitor-provides)
  - [1.2 Type 1 and Type 2 Hypervisors](#12-type-1-and-type-2-hypervisors)
- [2. CPU Virtualization](#2-cpu-virtualization)
  - [2.1 Trap-and-Emulate](#21-trap-and-emulate)
  - [2.2 The Popek and Goldberg Condition](#22-the-popek-and-goldberg-condition)
  - [2.3 Binary Translation and Paravirtualization](#23-binary-translation-and-paravirtualization)
  - [2.4 Hardware-Assisted Virtualization](#24-hardware-assisted-virtualization)
- [3. Memory and I/O Virtualization](#3-memory-and-io-virtualization)
  - [3.1 Three Kinds of Addresses and Shadow Page Tables](#31-three-kinds-of-addresses-and-shadow-page-tables)
  - [3.2 Nested Paging and Two-Stage Address Translation](#32-nested-paging-and-two-stage-address-translation)
  - [3.3 Memory Reclamation and I/O Virtualization](#33-memory-reclamation-and-io-virtualization)
- [4. Containers](#4-containers)
  - [4.1 Operating-System-Level Virtualization](#41-operating-system-level-virtualization)
  - [4.2 Namespaces](#42-namespaces)
  - [4.3 cgroups](#43-cgroups)
  - [4.4 Layered Images](#44-layered-images)
- [5. Comparison of Virtual Machines and Containers](#5-comparison-of-virtual-machines-and-containers)
  - [5.1 Item-by-Item Comparison](#51-item-by-item-comparison)
  - [5.2 Choosing by Use Case](#52-choosing-by-use-case)
- [Summary](#summary)
- [Self-Check Questions](#self-check-questions)
- [References](#references)

---

<br>

## 1. Virtual Machines and Virtual Machine Monitors

### 1.1 What a Virtual Machine Monitor Provides

An operating system makes each process believe that it has the CPU and memory to itself (the abstraction of Week 1, Section 1.2). Virtualization repeats the same work one layer lower, and what it deceives is not a process but an entire operating system.

> **Definition:** A **virtual machine (VM)** is an execution environment in which software provides the same interface as real hardware (instruction set, memory, devices), so that an operating system and its applications run inside it as they would on a real machine.

> **Definition:** A **virtual machine monitor (VMM)** is software that sits between the hardware and operating systems, lets each operating system believe that it alone controls the whole machine, and divides the real hardware among several virtual machines. It is also called a **hypervisor**[1].

The operating system that runs inside a virtual machine is the **guest OS**, and the real machine on which the VMM runs is the **host**. In 1974 Popek and Goldberg stated that a control program must have the following three properties to be called a VMM[2].

| Property | Content |
|:-----|:-----|
| **Efficiency** | Instructions unrelated to system resources or the mode are executed directly by the hardware, with no intervention by the VMM. |
| **Resource control** | A program inside a virtual machine cannot change the resources allocated to it (such as memory) without going through the VMM. |
| **Equivalence** | A program running on the VMM behaves indistinguishably from the same program running without the VMM. Execution time and the amount of available resources are the exceptions. |

*Table 1. The three properties of a VMM stated by Popek and Goldberg*

Both an operating system and a VMM virtualize hardware, but the interfaces they provide differ. An operating system creates new abstractions such as processes and files, whereas a VMM presents again the very interface of the hardware[1]. A guest OS therefore runs unmodified, and VMMs are used to run different operating systems together on one machine or to consolidate several lightly used servers onto one machine[1].

> **Caution:** **Confusion with emulation.** The QEMU of Week 1, Section 1.9 imitates a RISC-V machine on a host that is not RISC-V. When the guest and host instruction sets differ, the hardware cannot execute any guest instruction directly, so such emulation does not satisfy the efficiency property. Virtualization in this unit means the case in which the guest and the host share one instruction set and most guest instructions execute directly on the CPU.

### 1.2 Type 1 and Type 2 Hypervisors

Hypervisors fall into two types, type 1 and type 2, according to what they run on[3].

```mermaid
graph TB
    subgraph T1["Type 1 (bare-metal)"]
        A1["Guest OS A"] --> H1["Hypervisor"]
        B1["Guest OS B"] --> H1
        H1 --> HW1["Hardware"]
    end
    subgraph T2["Type 2 (hosted)"]
        A2["Guest OS"] --> H2["Hypervisor (a process)"]
        H2 --> OS2["Host OS"]
        P2["Other host processes"] --> OS2
        OS2 --> HW2["Hardware"]
    end
```

*Figure 1. Layer structure of type 1 and type 2 hypervisors*

| Item | Type 1 | Type 2 |
|:-----|:-------|:-------|
| Where it runs | Directly on the hardware | On a host OS (one application from the host OS's point of view) |
| Resource management | The hypervisor schedules virtual machine resources directly onto the hardware | Virtual machine resources are scheduled through the host OS |
| Main use | Servers and data centers | Running another operating system on a personal computer, development and testing |
| Examples | Microsoft Hyper-V, VMware vSphere | VMware Workstation, Oracle VirtualBox |

*Table 2. Comparison of type 1 and type 2 hypervisors[3]*

A type 2 hypervisor need not reimplement the functions of the host OS and is easy to install, but guest I/O passes through the host OS once more. A type 1 hypervisor has no such layer, but it must itself provide the resource-management functions of an operating system.

> **Caution:** **A misconception about type 2.** Type 2 does not mean that every guest instruction is interpreted through the host OS. In both types the CPU executes ordinary guest instructions directly (efficiency), and the difference lies in who manages the hardware resources at the moments when the VMM must intervene.

---

<br>

## 2. CPU Virtualization

### 2.1 Trap-and-Emulate

The kernel of a guest OS assumes that it is in kernel mode and executes privileged instructions (Week 1, Section 1.4). If left alone, the guest OS would take over the machine, so the VMM runs the guest OS in a less privileged mode.

> **Definition:** **Trap-and-emulate** is a virtualization technique that executes the guest OS directly at a reduced privilege level and, when the guest executes a privileged instruction and traps, has the VMM emulate the effect of that instruction against the virtual state of that virtual machine before returning to the guest[4].

For each virtual machine the VMM keeps a **virtual CPU state** (registers, a virtual mode, a virtual interrupt-enable flag, and so on) as a data structure. The real CPU stays in the less privileged mode, and the fact that the guest kernel is in kernel mode is recorded only in this data structure[2].

Following a system call (Week 1, Section 1.5) made by a guest process step by step gives the following[1].

1. The guest process executes the system-call instruction and a trap occurs.
2. The real trap handler belongs to the VMM, so the CPU switches to kernel mode and enters the VMM.
3. The VMM does not know how to handle this system call. It does remember, however, that the guest OS tried to register the address of its own trap handler at boot (that registration was also a privileged instruction and trapped). The VMM records the virtual mode as kernel and jumps to the guest OS's trap handler, still at reduced privilege.
4. The guest OS handles the system call and executes the return-from-trap instruction. This is also a privileged instruction, so it traps into the VMM again.
5. The VMM sets the virtual mode back to user and performs the real return from trap, and the guest process continues.

On a system without virtualization there is one trap into the kernel, but here there are two traps into the VMM (steps 1 and 4). This is why system calls are slower under trap-and-emulate[1].

### 2.2 The Popek and Goldberg Condition

Trap-and-emulate works only if every operation the VMM must know about causes a trap. Popek and Goldberg expressed this condition as a classification of instructions[2].

> **Definition:** A **sensitive instruction** is an instruction that changes the allocation of system resources or the processor mode (control sensitive), or one whose result depends on the processor mode or on its location in memory (behavior sensitive)[2].

A privileged instruction is one that traps when executed in user mode and does not trap in kernel mode. An instruction that is not sensitive is an **innocuous instruction**. Their theorem is as follows.

> **Key Point:** If the set of sensitive instructions is a subset of the set of privileged instructions, a VMM can be constructed for that computer[2]. The theorem is a sufficient condition. Every sensitive instruction traps at reduced privilege, so the VMM can intercept and emulate all of them, and innocuous instructions give the same result when executed directly.

If even one instruction is sensitive but not privileged, it executes at reduced privilege without a trap and produces a result different from the real machine without the VMM knowing. The x86 before hardware support had this structure, and the standard example is `popf`, which pops the flags register from the stack and restores it[4].

1. The guest kernel ends a section that ran with interrupts blocked and restores the flags with `popf`, intending to set the interrupt-enable flag IF to 1.
2. In kernel mode on a real machine, IF becomes 1 and interrupts are delivered again.
3. In the deprivileged guest kernel, the x86 CPU ignores only the attempt to change IF and restores the other flags. No trap occurs[4].
4. Because the VMM was not invoked, the virtual IF in the virtual CPU state remains 0. The guest kernel believes that it enabled interrupts, but the VMM does not deliver interrupts to this virtual machine.

`popf` is a sensitive instruction because the same instruction behaves differently depending on the mode, yet it is not a privileged instruction. As a result the equivalence property is broken. The three techniques of Sections 2.3 and 2.4 are all ways of solving this problem.

> **Caution:** **Confusing privileged and sensitive instructions.** Being privileged is a property about whether the hardware traps in the lower mode, and being sensitive is a property about whether the VMM must intercept the instruction. If the set of sensitive instructions is a subset of the set of privileged instructions, a machine can be virtualized by trap-and-emulate alone.

### 2.3 Binary Translation and Paravirtualization

> **Definition:** **Binary translation** is a technique in which the VMM reads the guest's machine code just before it executes and runs instead a translated copy in which the problematic instructions are replaced by code that operates on the VMM's virtual state[4].

VMware's x86 VMM applied binary translation to guest kernel code. Most instructions are copied unchanged, and only instructions such as `popf` are replaced by code that reads and writes the virtual IF[4]. The guest OS need not be modified, so operating systems without available source can run, but the VMM must contain a translator and is complex to implement.

> **Definition:** **Paravirtualization** is a technique in which the VMM presents an interface that is similar but not identical to the real hardware, and the source of the guest OS is modified to fit that interface[5].

Instead of executing a problematic instruction, the modified guest OS calls the VMM directly through a **hypercall**. A hypercall is a synchronous call from the guest OS into the VMM, corresponding to the system call by which a process calls the kernel[5]. Xen in 2003 ran the guest OS in Ring 1 of the x86 (rings are covered in Week 14, Section 7) and had it request privileged operations such as page-table updates through hypercalls. Applications did not need to be modified[5]. Fewer traps make it fast, but an operating system that cannot be modified cannot run.

### 2.4 Hardware-Assisted Virtualization

Intel (VT-x) and AMD (SVM, marketed as AMD-V) added extensions that make trap-and-emulate work on the x86, and by 2006 the extensions of both companies had been introduced[4]. The central idea is one more execution mode that is independent of the rings.

| Intel VT-x term | Meaning |
|:-----|:-----|
| VMX root operation | The mode in which the VMM runs |
| VMX non-root operation | The mode in which a guest runs. Certain instructions and events cause a VM exit instead of their ordinary behavior |
| VM entry, VM exit | The transition from root into non-root and the transition in the opposite direction |
| VMCS | An in-memory data structure that holds the guest's state and the conditions that cause a VM exit. One can be used per virtual CPU |

*Table 3. Execution modes and transitions of Intel VT-x[6]*

AMD's extension has the same structure and uses the names host mode and guest mode, the data structure VMCB, and the entry instruction `vmrun`[4]. Non-root operation can restrict even code in Ring 0, so the guest kernel runs in Ring 0, the level for which it was designed[6]. The consequences are as follows.

- `popf` in the guest kernel acts on the guest's own flags as it would in a real kernel, so the problem of Section 2.2 disappears[4].
- A guest system call enters the guest kernel without VMM intervention, because the guest's trap vectors are loaded onto the hardware[4]. The two traps of Section 2.1 are gone.
- Only the operations that the VMM must intercept (such as I/O instructions) are selected by control bits in the VMCS to cause a VM exit, and the VMM reads the exit reason, emulates it, and performs a VM entry again[4].

This root mode is what the table in Week 14, Section 7.2 summarizes as the addition of Ring -1 by VT-x. It is not one more ring number but a mode distinction separate from Ring 0-3, and on ARMv8 the same role is played by EL2 (Week 14, Section 7.2).

| Technique | Handling of instructions such as `popf` | Guest OS modification | Main cost |
|:-----|:-----|:-----|:-----|
| Binary translation | Replaced in the translated copy by code that operates on virtual state | Not required | Translation and VMM complexity |
| Paravirtualization | Replaced by a hypercall in the guest OS | Required | Porting work for each operating system |
| Hardware assistance | Executed directly in non-root operation | Not required | Transition time of VM exits and VM entries |

*Table 4. Three techniques that solve the x86 virtualization problem*

---

<br>

## 3. Memory and I/O Virtualization

### 3.1 Three Kinds of Addresses and Shadow Page Tables

A guest OS believes that it owns all of physical memory starting from frame 0 and builds a page table (Week 11, Section 4) for each process. What the guest regards as a physical address, however, is a value that the VMM must translate once more, so there are three kinds of addresses[1].

| Address | Abbreviation | Who produces it | Table that defines the translation |
|:-----|:-----|:-----|:-----|
| Guest virtual address | gVA | A guest process | The guest OS's page table (gVA → gPA) |
| Guest physical address | gPA | The value the guest OS believes to be a physical address | A table the VMM keeps per virtual machine (gPA → hPA) |
| Host physical address | hPA | An address of real memory | None |

*Table 5. The three kinds of addresses in a virtualized system*

The MMU of the x86 walks one page table by itself on a TLB miss (Week 11, Section 5.2). If the guest's page table were given to the MMU as it is, a gPA would be used as a real memory address and would reach the memory of another virtual machine.

> **Definition:** A **shadow page table** is a gVA → hPA page table that the VMM builds by combining the guest's page table with its own gPA → hPA table, and that is loaded into the MMU in place of the guest's page table[1].

With a shadow page table the hardware completes a translation with a single table walk as usual. In exchange, the shadow must be kept consistent whenever the guest modifies its own page table, so the VMM write-protects the guest's page tables and takes a trap on every update. Operations with many page-table updates, such as process creation, become especially slow[4], [5].

### 3.2 Nested Paging and Two-Stage Address Translation

> **Definition:** **Nested paging** is a scheme in which the hardware itself walks both the guest's page table (gVA → gPA) and the VMM's nested page table (gPA → hPA) on a TLB miss. Intel calls it EPT (extended page table)[4], [6].

The guest modifies its own page tables freely without VMM intervention, and the VMM manages only the nested page table. The update traps of shadow page tables disappear, but the walk for one TLB miss becomes longer. The guest's page table itself is located at a gPA, so a nested translation is needed first every time one of its entries is read[7].

For simplicity, assume a 4 KB page size, 8-byte entries, and a single level for both tables, and translate gVA `0x2ABC`. The guest's page table is in guest frame 5 (gPA `0x5000`).

```text
gVA 0x2ABC  =  page 2 | offset 0xABC

guest page table (at gPA 0x5000)        nested page table (per VM, owned by VMM)
  page 2 -> guest frame 3                 guest frame 3 -> host frame 6
                                          guest frame 5 -> host frame 9

step 2  nested lookup : guest frame 5 -> host frame 9    (real location of the guest table)
step 3  guest entry   : read hPA 0x9010  -> guest frame 3
step 4  nested lookup : guest frame 3 -> host frame 6    (real location of the data page)
result  hPA 0x6ABC ; the TLB caches  page 2 -> host frame 6
```

*Figure 2. Two-stage address translation with two single-level tables*

1. Dividing gVA `0x2ABC` by 4 KB gives page number 2 and offset `0xABC`.
2. The location of the guest page table, gPA `0x5000`, is guest frame 5. In the nested page table guest frame 5 is host frame 9, so the table is actually at hPA `0x9000`.
3. The entry for page 2 is at `0x9000 + 2 × 8 = 0x9010`, and reading it gives guest frame 3. The gPA is therefore `0x3ABC`.
4. In the nested page table guest frame 3 is host frame 6, so the hPA is `0x6ABC`.
5. The TLB records only the final result, from page 2 of the gVA to host frame 6[4].

This example makes one memory reference in each of steps 2-4, three in all. In general, with an $n$-level guest table and an $m$-level nested table, reading one guest entry costs $m$ nested references plus 1 read of the entry, and at the end $m$ more nested references translate the gPA of the data.

$$
n(m+1) + m = (n+1)(m+1) - 1
$$

With the four-level tables of x86-64 (Week 11, Section 9.3) on both sides, $n = m = 4$, so one TLB miss needs up to 24 references. Without virtualization it needs 4[7].

> **Caution:** **The misconception that every access is translated twice.** The TLB stores the final result from gVA to hPA, so a TLB hit has no additional cost. The cost of nested paging appears only on a TLB miss, which is why the difference is large for workloads with frequent TLB misses.

### 3.3 Memory Reclamation and I/O Virtualization

**Memory reclamation.** When the memory given to the virtual machines adds up to more than the real memory, the VMM must take some back[8]. The VMM, however, does not know which guest pages matter less. This problem of the VMM not knowing the situation of the guest OS is called the information gap[1]. A **balloon driver** leaves the decision to the guest. A driver placed inside the guest OS obtains pages from the guest's page allocator and hands them to the VMM, and takes them back when needed[5]. When the driver takes pages, memory pressure in the guest OS rises, and when memory runs short the guest OS itself chooses the pages to reclaim with its own memory-management algorithms (the page replacement of Week 12, Section 3)[8].

**I/O virtualization.** There are three ways to handle a guest's device accesses.

| Method | Operation | Trade-offs |
|:-----|:-----|:-----|
| Device emulation | Every guest I/O instruction causes a VM exit, and the VMM imitates the behavior of a real device with a software model[4] | The guest's existing drivers work unchanged, but the many exits make it slow |
| Paravirtual device | A dedicated driver is placed in the guest, and the guest and the VMM exchange requests in batches through a circular queue in shared memory[5] | Fewer exits make it fast, but the guest needs the driver |
| Direct assignment | One real device is handed over entirely to one virtual machine, and the IOMMU confines that device's DMA to the memory of that virtual machine[9] | It is the fastest, but sharing the device among several virtual machines is difficult |

*Table 6. Three methods of I/O virtualization*

---

<br>

## 4. Containers

### 4.1 Operating-System-Level Virtualization

A virtual machine virtualizes hardware, so each virtual machine has its own guest kernel. A container raises the boundary of virtualization by one layer: there is a single kernel, and what is virtualized is what the kernel shows to processes.

> **Definition:** A **container** is a group of processes that shares the host's kernel while the kernel restricts the range of system resources it can see and the amount of resources it can use.

The Linux kernel has no single object called a container. A container is built by using three independent mechanisms together. Namespaces restrict what is visible, cgroups restrict how much is used, and a layered image provides the file system that the processes see. A process in a container is an ordinary process of the host kernel, and the host's scheduler schedules it together with all other processes.

### 4.2 Namespaces

> **Definition:** A **namespace** is a kernel abstraction that wraps a global system resource so that the processes inside it appear to have their own isolated instance of that resource[10].

Week 5, Section 9.5 stated that passing flags such as `CLONE_NEWPID` to `clone()` creates a container, and each such flag creates one kind of namespace. Linux man-pages 6.20 lists eight kinds, of which the main ones are the following[10].

| Namespace | `clone()` flag | What it isolates |
|:-----|:-----|:-----|
| PID | `CLONE_NEWPID` | Process IDs |
| Mount | `CLONE_NEWNS` | Mount points (the visible file-system tree) |
| Network | `CLONE_NEWNET` | Network devices, protocol stacks, ports |
| UTS | `CLONE_NEWUTS` | Hostname |
| User | `CLONE_NEWUSER` | User IDs and group IDs |

*Table 7. Main namespaces and what they isolate*

Running a shell in new PID, mount, and UTS namespaces with the `unshare` command shows what a process in a container sees. The following is the result of running it as root on Linux 6.6.

```text
host# unshare --pid --fork --mount-proc --uts bash
box# hostname box
box# echo $$
1
box# ps -e
    PID TTY          TIME CMD
      1 pts/0    00:00:00 bash
      4 pts/0    00:00:00 ps
```

- **PID.** The first process in a new PID namespace receives PID 1 and acts as the init of that namespace[11]. That is why the shell's PID is 1.
- **Visible processes.** `--mount-proc` remounted `/proc` in the new mount namespace, and `/proc` shows only the processes visible in the PID namespace of the process that mounted it[11]. The host had 38 processes, but `ps` lists only two.
- **Hostname.** `hostname box` changed only the name in the new UTS namespace, and running `hostname` on the host still prints the original name.
- **The view from the host.** At the same moment `ps` on the host showed this shell as an ordinary process with PID 166822. PID namespaces nest, and a process has one PID in each layer in which it is visible. A parent namespace sees the processes of a child namespace, but not the other way around[11].

When PID 1 of a namespace terminates, the kernel sends `SIGKILL` to every process in that namespace[11]. This is why the whole container ends when its first process ends.

> **Caution:** **Isolation that namespaces alone do not give.** Namespaces change only what is visible and do not limit how much is used. The shell above cannot see other processes, yet it can use the host's memory and CPU without limit, so the amount of resources must be limited separately with the cgroups of Section 4.3.

### 4.3 cgroups

> **Definition:** A **cgroup (control group)** is a Linux kernel feature that organizes processes into hierarchical groups and limits and monitors the amount of resources each group uses[12].

For each kind of resource a kernel component called a **controller** enforces the limit. There are `cpu`, `memory`, `io`, `pids`, and others, and `pids` limits the number of processes that a group and its descendant groups may create[12]. cgroups first appeared in Linux 2.6.24, and the redesigned version 2 became official in Linux 4.5[12]. The interface is a file system: creating a directory creates a group, and writing a value to a file sets a limit.

```bash
mkdir /sys/fs/cgroup/demo                     # create a cgroup
echo 3 > /sys/fs/cgroup/demo/pids.max         # allow at most 3 processes
echo $$ > /sys/fs/cgroup/demo/cgroup.procs    # move this shell into the cgroup
```

The first line creates the group, the second sets the limit of the `pids` controller to 3, and the third writes the shell's PID to `cgroup.procs` to move the shell into the group[12]. After that, once this shell and its descendants number 3, the next `fork()` fails with the `EAGAIN` error[13]. Even if a program that calls `fork()` endlessly runs inside a container, the host's process table does not fill up. CPU time is divided by the `cpu` controller in the Proportional Share manner of Week 7, Section 5.11.

### 4.4 Layered Images

The root file system that a container's processes see comes from an **image**. A Docker image is a stack of read-only **layers**, and creating a container adds one writable layer on top[14]. The Linux overlay file system implements this structure by merging a lower directory and an upper directory into a single tree[15].

| Operation | Handling |
|:-----|:-----|
| Read | If the file exists in the upper layer that copy is read, and otherwise the file in the lower layer is read[15] |
| Write | When a file in the lower layer is first modified, it is copied to the upper layer (copy-up) and the copy is modified[15] |
| Delete | The lower file is left as it is, and a whiteout mark created in the upper layer hides it[15] |

*Table 8. Reading, writing, and deleting in a layered file system*

This scheme follows the same idea as the copy-on-write of Week 12, Section 2, with the unit of copying being a file instead of a page. Even when 100 containers start from the same image, the read-only layers are stored on disk only once and each container adds only a thin writable layer[14]. In summary, a container runtime merges the layers of an image into a root file system, starts a process in new namespaces, and places that process in a cgroup. The Docker daemon, which Week 3, Section 5.2 described as communicating with the CLI over a socket, initiates these steps.

> **Caution:** **Lifetime of files written inside a container.** Deleting a container also deletes its writable layer[14]. Data that must persist, such as database files, should be written not to the writable layer but to a host directory or separate storage mounted into the container.

---

<br>

## 5. Comparison of Virtual Machines and Containers

### 5.1 Item-by-Item Comparison

The differences between the two technologies come from where the isolation boundary lies. The boundary of a virtual machine is the hardware interface, and the boundary of a container is the system-call interface.

| Item | Virtual machine | Container |
|:-----|:-----|:-----|
| Kernel | Each virtual machine has its own guest kernel | All containers share the one host kernel |
| Isolation | A guest reaches the outside only through the narrow interface presented by the VMM. A vulnerability in a guest kernel stays inside that virtual machine | Every system call reaches the shared kernel. One kernel vulnerability affects all containers and the host |
| Startup | Virtual hardware must be created and a guest OS booted | Namespaces and cgroups are set up and a single process is started |
| Overhead | Each virtual machine costs the memory of a guest kernel, plus the cost of VM exits and two-stage address translation | System calls and address translation are the same as for an ordinary process, so the added cost is small |
| What can run | Operating systems and kernel versions different from the host | Only programs that work with the system calls of the host kernel |

*Table 9. Comparison of virtual machines and containers*

> **Caution:** **The misconception that a container is a lightweight virtual machine.** There is no kernel inside a container. Programs in a Linux container invoke the system calls of a Linux kernel, so using Linux containers on a host with a different operating system requires first starting a Linux virtual machine and running the containers inside it.

### 5.2 Choosing by Use Case

- **When a virtual machine fits.** When code from mutually distrusting users runs on one machine, when an operating system or kernel version different from the host is needed, or when kernel modules or kernel settings must differ per user. This is the same reason the table in Week 14, Section 12.1 classifies a virtual machine as complete isolation at the hardware level.
- **When a container fits.** When many services of one organization are packed densely onto one machine, when a program and its libraries are bundled into one image to run identically in development and production environments, or when instances must be added and removed quickly with demand.
- **When both are used.** The two are not mutually exclusive. Drawing the boundary between users with virtual machines and dividing one user's services into containers inside that virtual machine gives strong isolation and high density together. This applies the defense in depth of Week 14, Section 6.2 to isolation technology.

> **Key Point:** The criterion for the choice is what may be shared. Between parties that may share a kernel, containers are fast and light, and between parties that must not share even a kernel, virtual machines are required.

---

<br>

## Summary

| Concept | Key Summary |
|:-----|:---------|
| Virtual machine monitor | Software that presents the same interface as the hardware to several guest OSes, and it must have efficiency, resource control, and equivalence. |
| Type 1 and type 2 | Type 1 runs directly on the hardware, and type 2 runs as a process on a host OS. |
| Trap-and-emulate | The guest OS runs at reduced privilege, and the VMM takes the traps of privileged instructions and emulates them against virtual state. |
| Popek and Goldberg condition | If every sensitive instruction is privileged, a VMM can be built with trap-and-emulate. |
| `popf` on x86 | At reduced privilege it ignores a change to IF without a trap, so it is a sensitive but unprivileged instruction. |
| Binary translation and paravirtualization | In binary translation the VMM rewrites guest code before running it, and in paravirtualization the source of the guest OS is modified to use hypercalls. |
| Hardware-assisted virtualization | Root and non-root modes separate from the rings let the guest kernel run directly in Ring 0, and a VM exit occurs only on designated operations. |
| Shadow page table | The VMM builds a gVA → hPA table and gives it to the MMU, and every guest page-table update requires a trap. |
| Nested paging | The hardware walks both gVA → gPA and gPA → hPA, and one TLB miss makes up to $(n+1)(m+1)-1$ memory references. |
| Namespace | It isolates the range of PIDs, mounts, network, hostname, and so on visible to processes. |
| cgroup | It limits the amount of CPU, memory, number of processes, and so on used by a group of processes. |
| Layered image | Read-only layers are shared and each container has a writable layer, and a file is copied up when first modified. |
| Virtual machines and containers | A virtual machine has even its own kernel and isolates strongly, and a container shares the kernel, so it starts fast and has little overhead. |

---

<br>

## Self-Check Questions

1. On a certain CPU the sensitive instructions are {A, B, C} and the privileged instructions are {A, B, D}. Can this CPU be virtualized by trap-and-emulate alone? Answer with a reason.

   <details>
   <summary>Answer</summary>

   It cannot. C is a sensitive instruction but not a privileged one, so no trap occurs when a guest kernel running at reduced privilege executes C. The VMM does not learn of the execution of C and cannot reflect it in the virtual state, and the guest obtains a result different from the real machine. D is privileged but not sensitive, and it merely causes one more trap without harming the condition. Either the hardware must be changed so that C traps, or C must be replaced through binary translation or paravirtualization.

   </details>

2. When a guest process makes one system call, state how many times control passes to the VMM under (a) trap-and-emulate and (b) hardware-assisted virtualization, and explain why they differ.

   <details>
   <summary>Answer</summary>

   (a) Twice. The system-call trap enters the VMM, which passes it to the guest OS's handler, and the guest OS's return-from-trap instruction is privileged and traps into the VMM again. (b) Zero times. In non-root operation the guest's trap vectors are loaded onto the hardware and the guest kernel runs in Ring 0, so the system call and the return both complete inside the guest without VMM intervention.

   </details>

3. The page size is 4 KB, and both the guest page table and the nested page table have a single level. The guest page table maps page 1 to guest frame 7, and the nested page table maps guest frame 7 to host frame 2. (a) Find the gPA and hPA of gVA `0x1F00`. (b) If the guest table has 3 levels and the nested table has 3 levels, how many memory references at most does one TLB miss need?

   <details>
   <summary>Answer</summary>

   (a) `0x1F00` is page 1 with offset `0xF00`. In the guest table page 1 is guest frame 7, so the gPA is `0x7F00`. In the nested table guest frame 7 is host frame 2, so the hPA is `0x2F00`. (b) With $n = m = 3$, $n(m+1) + m = 3 \times 4 + 3 = 15$ references. Each of the 3 guest entries costs 3 nested references and 1 read of the entry, and 3 nested references for the final data address are added.

   </details>

4. Between shadow page tables and nested paging, choose the one that is better for (a) a workload that creates and destroys processes frequently and (b) a workload whose page tables rarely change but whose TLB misses are very frequent, and give the reasons.

   <details>
   <summary>Answer</summary>

   (a) Nested paging is better. Process creation and termination modify guest page tables heavily; the shadow scheme traps into the VMM on every update, whereas with nested paging the guest modifies them without VMM intervention. (b) Shadow page tables are better. A shadow table completes gVA → hPA with a single table walk, whereas nested paging performs the two-stage walk on every TLB miss and makes far more references.

   </details>

5. In the example of Section 4.2 the shell inside the container sees its own PID as 1, and the host sees the same shell as PID 166822. (a) Explain why the two values differ. (b) If the host sends `SIGKILL` to PID 166822, what happens to the other processes in that namespace?

   <details>
   <summary>Answer</summary>

   (a) PID namespaces nest, and a process has one PID in each layer in which it is visible. The shell is the first process of the new namespace and is therefore 1 inside it, and in the parent namespace of the host it has the number the host assigned. (b) That shell is the init of the namespace, so when it terminates the kernel sends `SIGKILL` to all remaining processes of the namespace and they all terminate.

   </details>

6. For each of the following situations, choose between a virtual machine and a container and give the reason. (a) One Linux server operates 40 web services built by the same team. (b) A service runs arbitrary programs uploaded by customers, isolated per customer. (c) A program made only for a different operating system must run on a Linux host.

   <details>
   <summary>Answer</summary>

   (a) Containers. The services trust one another and may share a kernel, and with no guest kernels more of them fit on one machine and they start quickly. A cgroup per service limits the amount of resources. (b) Virtual machines. Customer code cannot be trusted, so a structure in which one vulnerability of a shared kernel affects other customers and the host must be avoided. A combination with one virtual machine per customer and containers inside it is also possible. (c) A virtual machine. A container uses the system calls of the host kernel, so it cannot run a program that needs the kernel of a different operating system.

   </details>

---

<br>

## References

1. R. H. Arpaci-Dusseau and A. C. Arpaci-Dusseau, "Virtual machine monitors," in *Operating Systems: Three Easy Pieces*, version 1.10. Arpaci-Dusseau Books, 2023. https://pages.cs.wisc.edu/~remzi/OSTEP/vmm-intro.pdf
2. G. J. Popek and R. P. Goldberg, "Formal requirements for virtualizable third generation architectures," *Communications of the ACM*, vol. 17, no. 7, pp. 412-421, Jul. 1974.
3. Red Hat, "What is a hypervisor?," *Red Hat Topics: Virtualization*, Jan. 2023. https://www.redhat.com/en/topics/virtualization/what-is-a-hypervisor
4. K. Adams and O. Agesen, "A comparison of software and hardware techniques for x86 virtualization," in *Proc. 12th Int. Conf. Architectural Support for Programming Languages and Operating Systems (ASPLOS XII)*, San Jose, CA, USA, 2006, pp. 2-13.
5. P. Barham *et al.*, "Xen and the art of virtualization," in *Proc. 19th ACM Symp. Operating Systems Principles (SOSP '03)*, Bolton Landing, NY, USA, 2003, pp. 164-177.
6. Intel Corporation, *Intel 64 and IA-32 Architectures Software Developer's Manual, Volume 3C: System Programming Guide, Part 3*, Order No. 326019-079US, Mar. 2023. https://cdrdv2-public.intel.com/774497/326019-sdm-vol-3c.pdf
7. R. Bhargava, B. Serebrin, F. Spadini, and S. Manne, "Accelerating two-dimensional page walks for virtualized systems," in *Proc. 13th Int. Conf. Architectural Support for Programming Languages and Operating Systems (ASPLOS XIII)*, Seattle, WA, USA, 2008, pp. 26-35.
8. C. A. Waldspurger, "Memory resource management in VMware ESX Server," in *Proc. 5th Symp. Operating Systems Design and Implementation (OSDI '02)*, Boston, MA, USA, 2002, pp. 181-194.
9. The Linux Kernel Developers, "VFIO - 'Virtual Function I/O'," *The Linux Kernel Documentation*. https://docs.kernel.org/driver-api/vfio.html
10. Linux man-pages project, "namespaces(7): overview of Linux namespaces," *Linux man-pages 6.20*, 2026. https://man7.org/linux/man-pages/man7/namespaces.7.html
11. Linux man-pages project, "pid_namespaces(7): overview of Linux PID namespaces," *Linux man-pages 6.20*, 2026. https://man7.org/linux/man-pages/man7/pid_namespaces.7.html
12. Linux man-pages project, "cgroups(7): Linux control groups," *Linux man-pages 6.20*, 2026. https://man7.org/linux/man-pages/man7/cgroups.7.html
13. The Linux Kernel Developers, "Control Group v2," *The Linux Kernel Documentation*. https://docs.kernel.org/admin-guide/cgroup-v2.html
14. Docker Inc., "Storage drivers," *Docker Documentation*. https://docs.docker.com/engine/storage/drivers/
15. The Linux Kernel Developers, "Overlay filesystem," *The Linux Kernel Documentation*. https://docs.kernel.org/filesystems/overlayfs.html
