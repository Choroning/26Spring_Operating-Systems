# Chapter 14 — File Systems and Crash Recovery

[Repository Guide](../../README.md) | [English](Concepts_Lecture.md) | [한국어](Concepts_Lecture.ko.md)

> **Last Updated:** 2026-12-16

> **Learning Objectives:**
> 1. Explain how files, directories, and inode numbers relate, and trace how a pathname is resolved to data blocks on a disk laid out as a superblock, bitmaps, an inode table, and a data region
> 2. Compare contiguous, linked, and indexed allocation, and compute the maximum file size of a multi-level index
> 3. Analyze, case by case, the disk state left when the writes that append one block are cut short, and explain the crash-consistency problem
> 4. Explain how fsck works and where it falls short, and trace the journal write, commit, checkpoint, and recovery steps of journaling
> 5. Compare data journaling and ordered journaling by write cost and by what they guarantee after a crash

---

## Table of Contents

- [1. Files and Directories](#1-files-and-directories)
  - [1.1 Files and Inode Numbers](#11-files-and-inode-numbers)
  - [1.2 Directories and Pathnames](#12-directories-and-pathnames)
- [2. On-Disk Layout and Path Resolution](#2-on-disk-layout-and-path-resolution)
  - [2.1 The Four Regions on Disk](#21-the-four-regions-on-disk)
  - [2.2 Locating an Inode](#22-locating-an-inode)
  - [2.3 A Path Resolution Example](#23-a-path-resolution-example)
- [3. Block Allocation Methods](#3-block-allocation-methods)
  - [3.1 Contiguous Allocation](#31-contiguous-allocation)
  - [3.2 Linked Allocation](#32-linked-allocation)
  - [3.3 Indexed Allocation and the Multi-Level Index](#33-indexed-allocation-and-the-multi-level-index)
  - [3.4 Comparison of the Three Methods](#34-comparison-of-the-three-methods)
- [4. Free-Space Management](#4-free-space-management)
- [5. The Crash-Consistency Problem](#5-the-crash-consistency-problem)
  - [5.1 Writes Needed to Append One Block](#51-writes-needed-to-append-one-block)
  - [5.2 States Left by Partial Writes](#52-states-left-by-partial-writes)
- [6. fsck](#6-fsck)
  - [6.1 How fsck Works](#61-how-fsck-works)
  - [6.2 Limits and Cost](#62-limits-and-cost)
- [7. Journaling](#7-journaling)
  - [7.1 The Journal and Transactions](#71-the-journal-and-transactions)
  - [7.2 The Data Journaling Protocol](#72-the-data-journaling-protocol)
  - [7.3 Recovery](#73-recovery)
  - [7.4 Ordered Journaling](#74-ordered-journaling)
- [Summary](#summary)
- [Self-Check Questions](#self-check-questions)
- [References](#references)

---

<br>

## 1. Files and Directories

Week 13 went as far as viewing a storage device as an array of logical blocks numbered from 0 (Week 13, Section 3.2). A **file system** is the part of the operating system that builds files and directories, which can be found by name, on top of that block array and makes that structure survive a loss of power. This chapter first explains how blocks are organized into files (Sections 1-4) and then covers how that organization is protected when the system stops in the middle of a write (Sections 5-7). Because the Week 13 lab covers the xv6 implementation at the code level, this chapter explains the principles of file systems in general and points to the matching part of xv6 by the section number of the lab.

### 1.1 Files and Inode Numbers

A **file** is an array of bytes that can be read and written. The operating system does not interpret whether the content is text or a picture; it only stores the bytes and returns them unchanged. Each file carries metadata (type, size, owner and permissions, locations of its data blocks), and the on-disk data structure that holds it is the inode (defined in Week 13 Lab, Section 1.3). Inside the file system, the name that refers to a file is not the name a person gave it but its **inode number**. The inode number is the index of the slot that holds the inode of that file in the on-disk array of inodes.

### 1.2 Directories and Pathnames

> **Definition:** A **directory** is a special file whose content is a list of (name, inode number) pairs. One pair is called a directory entry.

A directory is also a file with an inode and data blocks, and it differs only in that its data blocks hold entries instead of user bytes. Because an entry can refer to another directory, directories form a tree, and the top of the tree is called the **root directory** (`/`). A **pathname** is the sequence of names passed through from the root to the target, joined by `/` (for example, `/foo/bar`).

Because the name lives in the directory entry and not in the inode, the following two properties hold.

- **Hard link:** Different entries can refer to the same inode number. The inode records the **link count**, which is the number of entries that refer to it.
- **Deletion:** The operation that removes a file removes one entry and decreases the link count by 1. The inode and data blocks are freed only when the link count reaches 0 and no process has the file open (for `unlink()` in xv6, see Week 13 Lab, Section 4.5).

---

<br>

## 2. On-Disk Layout and Path Resolution

### 2.1 The Four Regions on Disk

In a simple Unix-style file system, the logical formatting of Week 13, Section 6.1 divides the blocks of a partition into the following four regions and initializes them.

| Region | Content |
|:-----|:-----|
| Superblock | Information about the whole file system, such as the numbers of blocks and inodes and where each region starts |
| Bitmaps | An inode bitmap and a data bitmap, each recording with 1 bit per slot whether the slot is in use (1) or free (0) |
| Inode table | The array of inodes |
| Data region | File contents, directory entries, and the indirect blocks of Section 3.3 |

*Table 1. The four regions a file system keeps on disk*

> **Definition:** The **superblock** is the block that records the layout of the whole file system. When the operating system mounts a file system, that is, attaches the file system on a disk to the directory tree so that it can be used, it reads the superblock first to learn where the other regions are.

The examples in Sections 2-3 use a small file system made of 64 blocks of 4 KB each [1].

```text
  block:    0       1        2       3 - 7         8 - 63
        +-------+--------+--------+---------+----------------+
        | super | inode  |  data  |  inode  |      data      |
        | block | bitmap | bitmap |  table  |     region     |
        +-------+--------+--------+---------+----------------+
```

*Figure 1. Layout of the 64-block example file system*

If one inode is 256 bytes, one block holds $4096 / 256 = 16$ of them, so the 5 blocks of the inode table hold 80 inodes. The remaining 56 blocks are the data region. The xv6 layout (Week 13 Lab, Section 1.2) is this layout with a boot block and a log region added and the inode bitmap removed, and xv6 tells a free inode by whether its `type` is 0.

### 2.2 Locating an Inode

Because inodes have the same size and are stored as an array, the disk location of an inode can be computed from its inode number alone. When the inode table starts at block $s$ and one block holds $k$ inodes, the block $b$ that contains the inode with inode number $i$ and its slot number $r$ inside that block are as follows.

$$
b = s + \lfloor i / k \rfloor, \qquad r = i \bmod k
$$

In the layout of Figure 1, $s = 3$ and $k = 16$. For inode number 44, $b = 3 + \lfloor 44 / 16 \rfloor = 5$ and $r = 44 \bmod 16 = 12$, so the inode starts at byte $12 \times 256 = 3072$ of block 5.

### 2.3 A Path Resolution Example

Let us trace opening `/foo/bar` in the file system of Figure 1 and reading all of its 12 KB (3 blocks) of content [1]. The assumptions are as follows.

- The inode number of the root directory is 2, that of `foo` is 44, and that of `bar` is 70.
- The entries of each directory fit in one data block.
- No block is cached in memory.

| Step | Block read | How its location is known | What the read yields |
|:-----|:-----|:-----|:-----|
| 1 | Block 3 | Inode 2: $b = 3 + 0$, $r = 2$ | Data block number 8 of the root |
| 2 | Block 8 | Pointer in the root inode | Entry (`foo`, 44) |
| 3 | Block 5 | Inode 44: $b = 3 + 2$, $r = 12$ | Data block number 20 of `foo` |
| 4 | Block 20 | Pointer in the `foo` inode | Entry (`bar`, 70) |
| 5 | Block 7 | Inode 70: $b = 3 + 4$, $r = 6$ | Size 12 KB of `bar` and its data block numbers 30, 31, 32 |
| 6-8 | Blocks 30, 31, 32 | Pointers in the `bar` inode | The file content |

*Table 2. Disk reads when opening and reading /foo/bar*

`open()` ends at step 5. The operating system checks the permissions in the inode of `bar` and returns a file descriptor, and steps 6-8 are performed by the `read()` calls that follow. Each name in the path costs one read of a directory inode and one read of its data block, so opening a path with $n$ names takes $2n + 1$ reads under the assumptions above (5 reads for $n = 2$). The inode number of the root must be a fixed value because the root has no parent directory that could supply the number. Many Unix file systems use 2 [1], and xv6 uses 1 (Week 13 Lab, Section 4.5). A real system keeps blocks it has read in the buffer cache (Week 13 Lab, Section 2), so opening the same path again reads almost nothing from disk.

> **Caution:** The bitmaps are not read while a file is being read. A block that an inode points to is already allocated, so there is nothing to check, and the bitmaps are read and written only when a new inode or block is allocated or freed [1].

---

<br>

## 3. Block Allocation Methods

There are three ways to record which disk block holds the $j$-th block of a file (logical block number $j$, counted from 0).

### 3.1 Contiguous Allocation

**Contiguous allocation** places a file in consecutive disk blocks and records only the starting block number and the length. Logical block $j$ is the block at the starting block number plus $j$, so it is found with one calculation, and the head of an HDD hardly moves during a sequential read (Week 13, Section 1.5). There are two weaknesses. For a file to grow, the block right after it must be free, and as files are repeatedly created and deleted, the free space splits into many pieces and the external fragmentation of Week 11, Section 3.5 appears. For example, even when 10 blocks are free in total, a 6-block file cannot be placed if the longest free run is 4 blocks.

### 3.2 Linked Allocation

**Linked allocation** writes the number of the next block in each block, making the file a linked list, and records only the number of the first block separately. Any free block can be used wherever it is, so there is no external fragmentation and a file grows easily. The weakness is random access. To reach logical block $j$, the $j$ blocks before it must be read in turn to follow the pointers. The FAT file system moves the next-block numbers out of the data blocks into a single table and loads that table into memory, so the chain can be followed without reading data blocks [1].

### 3.3 Indexed Allocation and the Multi-Level Index

> **Definition:** **Indexed allocation** gathers the block numbers of a file in one place as an array (the index) ordered by logical block number. The location of logical block $j$ is the $j$-th element of the array.

The array of block pointers in the inode is the index. Because the inode has a fixed size and can hold only a few pointers, blocks that contain nothing but pointers are set aside for large files.

> **Definition:** A **multi-level index** is a structure in which the inode holds a few direct pointers that point straight to data blocks together with indirect pointers that point to indirect blocks full of pointers. A single indirect pointer points to a block of data block numbers, and a double indirect pointer points to a block of single indirect block numbers.

The maximum file size is set by the number of data blocks the pointers can reach. With 4 KB blocks, 4-byte block numbers, and an inode that has 12 direct pointers, 1 single indirect pointer, and 1 double indirect pointer, the calculation is as follows [1].

```text
  pointers per block = 4096 / 4        =     1,024
  direct                               =        12 blocks
  single indirect                      =     1,024 blocks
  double indirect    = 1,024 * 1,024   = 1,048,576 blocks
  total                                = 1,049,612 blocks
  maximum file size  = 1,049,612 * 4 KB = 4,198,448 KB (about 4.004 GB)
```

Adding one triple indirect pointer adds $1024^3 = 1{,}073{,}741{,}824$ blocks and raises the maximum size to about 4 TB. The calculation for xv6, which has a different block size and pointer count, is in Week 13 Lab, Sections 5.1 and 5.3.

The access cost differs by level. With the inode in memory, a block under a direct pointer is read with one disk read, a block in the single indirect range with two, and a block in the double indirect range with three. The reason for using such a lopsided structure is that most files are small [1]. A file of 48 KB or less, which fits in the 12 direct pointers, is read fastest with no indirect block, and only the rare large file pays for the extra reads.

> **[Data Structures]** A multi-level index is a tree with the inode as the root, indirect blocks as internal nodes, and data blocks as leaves. Each internal node has 1024 children, so each added level of depth multiplies the number of reachable blocks by 1024, and it is an unbalanced tree in which the depth of a leaf depends on the kind of pointer.

> **Caution:** An indirect block occupies a block of the data region but is not file content. Do not add the number of indirect blocks to the data blocks when counting the maximum file size. Also, the number of pointers in one block is the block size divided by the pointer size, so when the block size changes, both the amount one block holds and the pointer count change together.

An extent (Week 13 Lab, Section 5.3), which records a run of consecutive blocks as one (starting block, length) pair instead of keeping a pointer per block, obtains the fast sequential access of contiguous allocation inside an index structure, and Linux ext4 uses this approach [1].

### 3.4 Comparison of the Three Methods

| Method | What is recorded | Cost of finding logical block $j$ | Weakness |
|:-----|:-----|:-----|:-----|
| Contiguous allocation | Starting block number and length | One calculation | External fragmentation, hard to grow a file |
| Linked allocation | First block number and a next-block number in each block | Reading the $j$ blocks before it (FAT follows the table in memory) | Slow random access |
| Indexed allocation | An array of block numbers (direct pointers and indirect blocks) | As many extra reads as there are indirect levels | Space taken by pointers, indirect reads for large files |

*Table 3. Comparison of block allocation methods*

---

<br>

## 4. Free-Space Management

Allocating a new block requires knowing which blocks are free. Two ways of recording this are typical.

- **Bitmap:** One bit is kept per block. Allocation finds a 0 bit and sets it to 1, and freeing turns the 1 back to 0. One 4 KB bitmap block records the use of $4096 \times 8 = 32{,}768$ blocks, that is, 128 MB. When Linux ext2 and ext3 give blocks to a new file, they look in the bitmap for a run of consecutive free blocks and allocate it at once, which places the blocks of the file next to each other [1].
- **Free list:** The superblock points to the first free block, and each free block stores the number of the next free block [1]. It takes no extra space, but the order of the list is unrelated to the order on disk, so picking out neighboring free blocks requires reading along the list.

xv6 uses a bitmap for data blocks, and the behavior of `balloc()` is in Week 13 Lab, Section 5.2.

> **Key Point:** Adding one block to a file takes several writes that separately change the bitmap (free space), the inode or an indirect block (pointer and size), and the data block (content). The fact that these writes are spread over different blocks creates the problem of Section 5.

---

<br>

## 5. The Crash-Consistency Problem

### 5.1 Writes Needed to Append One Block

> **Definition:** A **crash** is an event in which the system stops without warning because of a power loss or a kernel error. The contents of memory are lost, and only what was already written to disk remains.

Consider a small file system with only 8 inodes and 8 data blocks, in which one block is appended to a one-block file [2]. The inode of the file is number 2 and its content `Da` is in data block 4. The content to append, `Db`, goes into data block 5. Unlike in Section 2, the block numbers in Sections 5-7 are counted from 0 within the data region and not over the whole disk.

```text
                   data bitmap        inode 2                data block
                   0 1 2 3 4 5 6 7                            4      5
  before append:   0 0 0 0 1 0 0 0    size 1, ptr {4}       [ Da ] [ old ]
  after append:    0 0 0 0 1 1 0 0    size 2, ptr {4, 5}    [ Da ] [ Db  ]
                   B[v1] -> B[v2]     I[v1] -> I[v2]                 Db
```

*Figure 2. Disk state before and after appending one block*

`old` in the figure is whatever was in block 5 before, for example bytes left behind by another file that was deleted. The append needs three writes to three different blocks.

1. Data bitmap `B[v2]`: set the bit of block 5 to 1.
2. Inode `I[v2]`: increase the size to 2 blocks and store 5 in the second pointer.
3. Data block `Db`: write the new content to block 5.

The three changed blocks stay in the buffer cache in memory and go out to disk later, and the disk handles requests one at a time. A crash can therefore happen at any point between the three writes, and which write reaches the disk first is not fixed either.

### 5.2 States Left by Partial Writes

There are six cases in which only some of the three writes reached the disk [2].

| Writes that reached the disk | State left behind | Outcome |
|:-----|:-----|:-----|
| `Db` | The bitmap and inode are as before, and block 5 remains a free block | Metadata agrees, only the appended content is lost |
| `I[v2]` | The inode points to block 5, but the bitmap says block 5 is free | Inconsistent, reading the file returns `old`, and block 5 can be allocated again to another file |
| `B[v2]` | The bitmap says block 5 is in use, but no inode points to it | Inconsistent, a space leak in which nobody can use block 5 |
| `I[v2]`, `B[v2]` | The inode and bitmap agree, and block 5 holds `old` | Metadata agrees, but the file returns `old` |
| `I[v2]`, `Db` | The inode and data are right, but the bitmap says block 5 is free | Inconsistent, block 5 can be allocated again to another file |
| `B[v2]`, `Db` | The bitmap and data are written, but no inode points to the block | Inconsistent, a space leak, and it is unknown which file `Db` belongs to |

*Table 4. Cases in which only some of the three writes of the append were recorded*

> **Definition:** The **crash-consistency** problem is the problem of carrying out an update that must change several blocks so that the on-disk data structures do not contradict each other no matter when a crash occurs.

The desired behavior is that the disk moves in one step from the consistent state before the update to the consistent state after it, that is, that all three writes take effect or none does. Because the disk completes the write of only one block at a time, this atomicity does not come for free.

> **Caution:** Metadata that agrees is not the same as file content that is correct. In the fourth row of Table 4 the inode and bitmap agree, so no check can find anything wrong, yet the file returns content that was never written to it.

---

<br>

## 6. fsck

### 6.1 How fsck Works

Early file systems let inconsistencies happen and repaired them at reboot. **fsck** (file system checker) is a Unix tool that scans the whole disk before the file system is mounted and finds and repairs contradictions in the metadata [2]. Its main checks are as follows.

- **Superblock:** It checks that the values are reasonable, for example that the file system size is not smaller than the number of allocated blocks.
- **Free blocks:** It scans every inode and indirect block to build the set of blocks actually in use and corrects the bitmaps to match that set. When an inode and a bitmap disagree, it trusts the inode.
- **Link counts:** It walks the whole directory tree from the root, recounts the entries for each inode, and corrects the link count. An inode that is allocated but referred to by no directory is moved to the `lost+found` directory.
- **Pointers:** It finds duplicates, in which two inodes point to the same block, and pointers outside the range of the partition.

Applied to Table 4, when only `I[v2]` was written and when `I[v2]` and `Db` were written, it trusts the inode and sets the bit of block 5 to 1, and when only `B[v2]` was written and when `B[v2]` and `Db` were written, no inode points to the block, so it turns the bit back to 0.

### 6.2 Limits and Cost

fsck has two limits.

- **It cannot recover content.** The only goal of fsck is to make the metadata agree. When only `I[v2]` was written, setting the bit to 1 leaves the file still returning `old` [2].
- **Its cost is proportional to the whole disk.** Even when the interrupted update was only three blocks, fsck must read every inode and the whole directory tree, and on a large volume this takes from tens of minutes to hours [2], [3].

To estimate the cost, assume that there are 2 million directory blocks and indirect blocks in total and that they are scattered over the disk. The HDD of Week 13, Section 1.5 takes 12.18 ms per random access, so reading these blocks alone takes $2{,}000{,}000 \times 12.18\ \text{ms} = 24{,}360$ seconds, about 6.8 hours. During that time the file system is not mounted and cannot be used.

---

<br>

## 7. Journaling

### 7.1 The Journal and Transactions

> **Definition:** **Journaling** is a technique that first records an update to the file system in a reserved area of the disk, the journal, before writing it in place, and after a crash reads the journal to finish the update.

Journaling applies the write-ahead log defined in Week 13 Lab, Section 3.1 to a file system, and the journal corresponds to the log region of xv6. A group of writes that must take effect together is called a **transaction**, and the append of Section 5.1 is recorded in the journal as follows [2].

```text
  journal:   | TxB | I[v2] | B[v2] | Db | TxE |
```

*Figure 3. One append transaction recorded in the journal*

`TxB` is the begin block of the transaction and holds the transaction number and the final locations of the blocks that follow. The three blocks in the middle are the exact contents of the changed blocks. `TxE` is the block that marks the end of the transaction.

> **Definition:** A **commit record** is the mark that says a transaction has been recorded in the journal in full, and it is the `TxE` of the figure above. A transaction whose commit record is on disk is said to be committed.

### 7.2 The Data Journaling Protocol

Putting both metadata and data in the journal, as in Figure 3, is called **data journaling**. The update proceeds in four steps [2].

```mermaid
graph LR
    J["1. Journal write<br/>TxB, I[v2], B[v2], Db"] --> C["2. Journal commit<br/>TxE"]
    C --> K["3. Checkpoint<br/>I[v2], B[v2], Db in place"]
    K --> F["4. Free<br/>reuse journal space"]
    style C fill:#c8e6c9
```

*Figure 4. The four steps of data journaling*

1. **Journal write:** Write `TxB` and the changed blocks to the journal and wait for the writes to finish.
2. **Journal commit:** Write `TxE` to the journal and wait for the write to finish. The moment this write finishes is the commit point.
3. **Checkpoint:** Write the changed blocks to their home locations in the file system.
4. **Free:** Mark the journal space of the checkpointed transaction as reusable.

> **Definition:** A **checkpoint** is the act of writing the blocks of a committed transaction from the journal to their final locations in the file system.

There is a reason for writing `TxE` separately instead of sending it out together with the other blocks. A disk may internally reorder several writes it received at once, so if the five blocks are sent together, power can be lost in a state where `TxE` was recorded before `Db`. The journal then holds a transaction that looks intact because it has both a begin and an end, and recovery copies the garbage in the slot of `Db` to block 5. Writing `TxE` after the earlier writes have finished prevents this. In addition, a disk guarantees that the write of one 512-byte sector is either recorded completely or not at all, so making `TxE` a single 512-byte block makes the commit atomic [2].

`commit()` in xv6 (Week 13 Lab, Section 3.4) follows the same four steps and differs only in how it marks them.

| Step | xv6 function | How commit status is indicated |
|:-----|:-----|:-----|
| Journal write | `write_log()` | `n` in the on-disk header is still 0 |
| Journal commit | `write_head()` | `n` in the on-disk header is greater than 0 |
| Checkpoint | `install_trans()` | No change |
| Free | Second `write_head()` | `n` in the on-disk header is set back to 0 |

*Table 5. The four steps of journaling and their counterparts in xv6 commit()*

xv6 has no separate `TxB` and `TxE`; it stores the block count `n` and the block numbers in a single log header block, and the one write of that block plays the role of the commit record. Also, `writei()` records data blocks with `log_write()` as well (Week 13 Lab, Section 4.3), so the xv6 log is data journaling.

### 7.3 Recovery

After a reboot, the file system scans the journal from the start before mounting and looks for committed transactions. There are two rules [2].

- **A transaction without a commit record is discarded.** Nothing has been written in place yet, so the disk is in the consistent state before the update.
- **A transaction with a commit record is replayed.** The blocks in the journal are written again to their home locations in order. How far the checkpoint had progressed does not matter.

Applied to the append of Section 5.1, the results are as follows.

| Time of the crash | State of the journal | File after recovery |
|:-----|:-----|:-----|
| Before step 2 finishes | No `TxE` | 1 block (`Da`), as if the append never happened |
| After step 2, during step 3 | `TxE` present | 2 blocks (`Da`, `Db`), all three blocks are written again |
| After step 3, before step 4 | `TxE` present | 2 blocks (`Da`, `Db`), blocks that are already right are overwritten with the same content |

*Table 6. Recovery result of the append by the time of the crash*

Writing the same block again with the same content gives the same result, so replay is safe however many times it is repeated (idempotence, Week 13 Lab, Section 3.5). In no row does any of the six states of Table 4 remain. Losing the appended content in the first row is an allowed outcome. What journaling guarantees is not that an update always survives but atomicity: if it survives, all of it does, and otherwise none of it does.

> **Key Point:** fsck reads the whole disk to find out what went wrong, whereas journaling writes down in advance what it was about to do, so recovery reads only the journal. The recovery cost is proportional to the size of the journal and not to the size of the disk, and the price is the cost of writing to the journal on every ordinary write.

### 7.4 Ordered Journaling

Data journaling writes every data block twice, once to the journal and once in place. Appending 100 MB records about 200 MB on disk. **Metadata journaling** puts only metadata such as inodes and bitmaps in the journal and writes data blocks once, in place, which removes this cost [2]. The journal of the append shrinks as follows.

```text
  journal:   | TxB | I[v2] | B[v2] | TxE |
```

*Figure 5. The append transaction recorded in the journal under metadata journaling*

The time at which `Db` is written now matters. If `Db` is written after the transaction commits, a crash between the commit and the write of `Db` makes recovery replay `I[v2]` and `B[v2]` and produce the fourth row of Table 4, the state in which the inode points to `old`.

> **Definition:** **Ordered journaling** is metadata journaling in which a data block is written in place first, and only then is the transaction of the metadata that points to it committed.

The steps of ordered journaling are as follows [2].

1. **Data write:** Write `Db` to block 5.
2. **Journal metadata write:** Write `TxB`, `I[v2]`, and `B[v2]` to the journal.
3. **Journal commit:** Write `TxE` after both step 1 and step 2 have finished.
4. **Checkpoint metadata:** Write `I[v2]` and `B[v2]` in place.
5. **Free:** Mark the journal space as reusable.

Steps 1 and 2 may be issued at the same time, but step 3 must not start before both have finished. If a crash occurs before step 3, the result is the first row of Table 4, in which only `Db` was written to block 5 and the metadata is as before, and if it occurs after step 3, block 5, to which the replayed inode points, already holds `Db`. This order, writing the pointed-to object before the pointer that points to it, keeps a pointer from pointing to garbage [2].

| Mode | What goes in the journal | Number of writes per data block | Guarantee after a crash |
|:-----|:-----|:-----|:-----|
| Data journaling | Metadata and data | 2 | Metadata and data take effect together, atomically |
| Ordered journaling | Metadata | 1 | Metadata agrees, and a committed pointer points to data that has finished being written |

*Table 7. Comparison of data journaling and ordered journaling*

Linux ext3 offers both modes, and Windows NTFS and XFS use metadata journaling [2].

> **Note:** **Copy-on-write file systems.** Consistency can also be obtained by avoiding overwrites in place. A copy-on-write file system such as ZFS does not overwrite blocks in place; it writes the changed content to free locations and then, as the last step, changes the root structure of the file system once so that it points to the new blocks [2]. If a crash occurs before the root is changed, the old tree remains intact, and if it occurs after, the new tree does.

---

<br>

## Summary

| Concept | Key Summary |
|:-----|:-----|
| Files and directories | A file is an array of bytes identified by an inode number, and a directory is a file that holds (name, inode number) pairs. |
| On-disk layout | The disk is divided into the superblock, the inode and data bitmaps, the inode table, and the data region, and inode number $i$ is in slot $i \bmod k$ of block $s + \lfloor i / k \rfloor$. |
| Path resolution | Starting from the root inode, the inode and data block of a directory are read in turn for each name, and the bitmaps are not read. |
| Block allocation | Contiguous allocation gives fast access but causes external fragmentation, linked allocation has slow random access, and indexed allocation supports random access with an array of block numbers. |
| Multi-level index | It combines direct pointers with single and double indirect pointers, and with 4 KB blocks and 4-byte pointers the maximum size with 12 direct pointers up to double indirect is 1,049,612 blocks (about 4.004 GB). |
| Free-space management | A bitmap records use with 1 bit per block, and a free list chains the free blocks with pointers. |
| Crash consistency | Appending one block requires separate writes of the bitmap, the inode, and the data block, and when only some are recorded, inconsistency, space leaks, and garbage data remain. |
| fsck | It scans the whole disk and makes the metadata agree, but it cannot recover content and its cost is proportional to the size of the disk. |
| Journaling | A transaction is written to the journal, the commit record is written, and then the blocks are checkpointed in place, and recovery replays only committed transactions. |
| Ordered journaling | It writes data blocks in place first and journals only metadata, which avoids writing data twice while keeping pointers from pointing to garbage. |
| Copy-on-write | It does not overwrite blocks but writes to new locations and then switches the root structure in one step to obtain consistency. |

---

<br>

## Self-Check Questions

1. **Inode location and path resolution:** In the file system of Figure 1, in which block and in which slot is inode number 37? Also, under the same assumptions as Section 2.3, how many disk reads does `open()` on `/a/b/c` need?

   <details>
   <summary>Answer</summary>

   $b = 3 + \lfloor 37 / 16 \rfloor = 3 + 2 = 5$ and $r = 37 \bmod 16 = 5$, so it is slot 5 (counted from 0) of block 5 and starts at byte $5 \times 256 = 1280$ within the block. `/a/b/c` has 3 names, so the answer is $2 \times 3 + 1 = 7$ reads. The inode and data block of the root, `a`, and `b` are each read (6 reads), and finally the inode of `c` is read (1 read).

   </details>

2. **Maximum file size:** Blocks are 1 KB, block numbers are 4 bytes, and the inode has 10 direct pointers, 1 single indirect pointer, and 1 double indirect pointer. What is the maximum file size in blocks and in MB? How many disk reads does reading logical block 300 take when the inode is in memory?

   <details>
   <summary>Answer</summary>

   One block holds $1024 / 4 = 256$ pointers. The maximum size is $10 + 256 + 256^2 = 10 + 256 + 65{,}536 = 65{,}802$ blocks, that is, 65,802 KB (about 64.26 MB). Logical blocks 0-9 are direct and 10-265 are in the single indirect range, so 300 is in the double indirect range. The double indirect block, the single indirect block under it, and the data block are read in turn, 3 reads in total.

   </details>

3. **Choosing an allocation method:** Which of the three allocation methods suits a read-only medium holding files that never change size once written and are only read in order from start to end? Also state why the same method causes trouble in a general-purpose file system.

   <details>
   <summary>Answer</summary>

   Contiguous allocation suits it. A file is described by just a starting block number and a length, sequential reads are fastest, and because files neither grow nor get deleted, its weaknesses do not show. In a general-purpose file system, the block right after a file must be free for the file to grow, and as creation and deletion repeat, the free space fragments, producing external fragmentation in which no free run is long enough for a large file even though the total free space is sufficient.

   </details>

4. **Analyzing a partial write:** In the append of Section 5.1, only `I[v2]` and `Db` were written to disk before a crash. What can happen if a file system without journaling simply continues to be used? How does fsck repair this state?

   <details>
   <summary>Answer</summary>

   The inode points to block 5 and block 5 holds the correct `Db`, but the bitmap records block 5 as free. If use continues, the allocator can hand block 5 to another file, and then two files point to the same block and a write by one overwrites the content of the other. fsck scans every inode, learns that block 5 is in use, trusts the inode, and sets the bit in the bitmap to 1. In this case the repaired state is the same as the state in which the append completed.

   </details>

5. **A case fsck cannot catch:** In Table 4, which case has wrong file content even though running fsck reports no problem, and why?

   <details>
   <summary>Answer</summary>

   It is the case in which only `I[v2]` and `B[v2]` were written. The inode points to block 5 and the bitmap also says block 5 is in use, so there is no contradiction among the metadata. fsck checks only whether the metadata agrees and does not know what the content of a user data block should be, so it cannot discover that block 5 holds the old content instead of `Db`.

   </details>

6. **Order of the commit record:** Under data journaling, `TxB`, `I[v2]`, `B[v2]`, `Db`, and `TxE` were sent to disk all at once, and power was lost with only the four blocks other than `Db` recorded. What does recovery do and what is the result? How does the order of Section 7.2 prevent this?

   <details>
   <summary>Answer</summary>

   Because the journal holds both `TxB` and `TxE`, recovery treats this transaction as committed and replays it. The journal slot where `Db` was to be recorded holds old garbage, so recovery copies that garbage to block 5 and the file returns wrong content. The order of Section 7.2 writes `TxE` separately after confirming that the writes of `TxB` and the changed blocks have all finished, so when `TxE` is on disk, all the blocks before it are guaranteed to have been recorded.

   </details>

7. **A crash under ordered journaling:** While the append of Section 5.1 was being carried out with ordered journaling, a crash occurred (a) after steps 1 and 2 finished and before step 3, and (b) after step 3 finished and before step 4. For each, give the size of the file and the content of block 5 after recovery. Compared with data journaling, what does this mode save?

   <details>
   <summary>Answer</summary>

   (a) The journal has no `TxE`, so the transaction is discarded. The file remains 1 block, and although `Db` is recorded in block 5, the bitmap records block 5 as free and no inode points to it, so this is a consistent state like the first row of Table 4. (b) `TxE` is present, so `I[v2]` and `B[v2]` are replayed. The file becomes 2 blocks, and block 5, to which the inode points, holds the `Db` written in step 1. Ordered journaling does not write data blocks to the journal, so the writes per data block drop from 2 to 1.

   </details>

---

<br>

## References

1. R. H. Arpaci-Dusseau and A. C. Arpaci-Dusseau, "File System Implementation," in *Operating Systems: Three Easy Pieces*, ver. 1.10, Arpaci-Dusseau Books, 2023, ch. 40. [Online]. Available: https://pages.cs.wisc.edu/~remzi/OSTEP/file-implementation.pdf
2. R. H. Arpaci-Dusseau and A. C. Arpaci-Dusseau, "Crash Consistency: FSCK and Journaling," in *Operating Systems: Three Easy Pieces*, ver. 1.10, Arpaci-Dusseau Books, 2023, ch. 42. [Online]. Available: https://pages.cs.wisc.edu/~remzi/OSTEP/file-journaling.pdf
3. R. Cox, F. Kaashoek, and R. Morris, *xv6: a simple, Unix-like teaching operating system*, rev. 4, Aug. 2024. [Online]. Available: https://pdos.csail.mit.edu/6.1810/2024/xv6/book-riscv-rev4.pdf
