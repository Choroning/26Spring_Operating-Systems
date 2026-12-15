# Course Information

[Repository Guide](README.md) | [English](Course-Information.md) | [한국어](Course-Information.ko.md)

> **Last Updated:** 2026-12-16

## Table of Contents

- [1. Instructor and Research Lab](#1-instructor-and-research-lab)
- [2. Schedule and Class Format](#2-schedule-and-class-format)
- [3. Assessment](#3-assessment)
- [4. Course Policies](#4-course-policies)
- [5. Weekly Plan and Progress](#5-weekly-plan-and-progress)
- [6. References](#6-references)

---

<br>

## 1. Instructor and Research Lab

- **Instructor:** Prof. Unggi Lee
- **Research Lab:** [LEAP Lab](https://codingchild2424.github.io/lab-website/), studying generative AI in education, pedagogical alignment, large language models, and knowledge tracing.

---

<br>

## 2. Schedule and Class Format

- **Course Description:** The course introduces the fundamental concepts, structures, and design principles of operating systems, which manage hardware resources efficiently and provide essential services to users and application programs, with an emphasis on how they are implemented and how they operate in real systems. It covers processes and threads, CPU scheduling, synchronization and deadlocks, memory management, virtual memory, file systems, and input/output systems, with examples from Linux and UNIX-based operating systems.
- **Course Type:** Major required
- **Department:** Department of Computer Science and Software Engineering
- **Prerequisites:** Completing Data Structures and Computer Architecture (or Computer Systems Fundamentals) beforehand is strongly recommended, and knowledge of data structures such as queues, stacks, lists, and trees and a basic understanding of computer architecture are needed.
- **Credits:** 3 credits (3 hours per week)
- **Class Times:** Wednesday periods 5-6, Thursday period 8
- **Classroom:** Science and Technology Building 2, Room 310
- **Class Format:** Lectures are given in English, with the lecture (part 1) and a quiz in the 1st period, the lecture (part 2) in the 2nd period, and a hands-on lab in the 3rd period. The labs use xv6 for RISC-V, with [MIT 6.1810](https://pdos.csail.mit.edu/6.1810/) resources.

---

<br>

## 3. Assessment

| Item | Weight |
|:-----|-----:|
| Assignments (quizzes 5%, take-home assignments 5%) | 10% |
| Midterm Exam (written) | 30% |
| Final Exam (written) | 30% |
| Term Project | 30% |

- **Assignments:** There are five take-home assignments in Weeks 2-6. Explanations of the assignments are in the [`Coursework` index](Coursework/README.md).
- **Quizzes:** There are ten quizzes, held in the 1st period in Weeks 3-7 and 9-13.
- **Term Project:** A team-based term project beginning in Week 9, classified as the final exam (project) in the first week's lecture deck. Teams of 3-4 design and develop an OS prototype, prepare a specification and project report, and present in person in Week 14. The grade is split evenly between instructor and peer evaluation.
- **Midterm Exam:** Held in Week 8 as a one-hour handwritten exam, with no electronic devices allowed. The announced question types were conceptual essay questions, algorithm calculation problems (scheduling, Gantt charts, etc.), code analysis (fork, threads, IPC, etc.), and compare/contrast questions (Rate-Monotonic vs. EDF, PCS vs. SCS, etc.).
- **Midterm Exam Scope:** from the `W01_LEC_Introduction` deck through the `W07_LEC_CPU-Scheduling-2` deck (textbook Chapters 1-5: introduction and OS structures, processes, threads and concurrency, CPU scheduling), that is, Weeks 1-7.
- **Final Exam:** Held in Week 15 as a one-hour handwritten exam, with no electronic devices allowed. The announced question types were conceptual essay questions, algorithm computation problems (page replacement, disk scheduling, etc.), code analysis (synchronization, access control, etc.), and comparison/analysis questions (ACL vs. capability, symmetric vs. asymmetric, etc.).
- **Final Exam Scope:** from the `W09_LEC_Synchronization` deck through the `W14_LEC_Security-And-Protection` deck (textbook Chapters 6-11 and 16-17: synchronization, deadlocks, main memory, virtual memory, storage management, security and protection), that is, Weeks 9-14.

---

<br>

## 4. Course Policies

- **Attendance:** There is no attendance score, but a grade is not awarded if a student misses more than one third of the total class hours.
- **Use of Generative AI:** Generative AI tools are permitted and encouraged for assignments and the term project. Students must explain their own reasoning and design decisions.

---

<br>

## 5. Weekly Plan and Progress

| Week | Class Dates (Wed, Thu) | Planned Topic | Lecture Decks Covered |
|:-----|:-----|:-----|:-----|
| W01 | 3/4, 3/5 | Introduction | W01_LEC_Introduction<br>W01_LAB_Coding-Agents |
| W02 | 3/11, 3/12 | Process 1 | W02_LEC_Process-1<br>W02_LAB_Process-System-Calls<br>HW1 |
| W03 | 3/18, 3/19 | Process 2 | W03_LEC_Process-2<br>W03_LAB_Exploring-XV6-Internals<br>HW2 |
| W04 | 3/25, 3/26 | Thread and Concurrency 1 | W04_LEC_Thread-And-Concurrency-1<br>W04_LAB_Pthread-Basics<br>HW3 |
| W05 | 4/1, 4/2 | Thread and Concurrency 2 | W05_LEC_Thread-And-Concurrency-2<br>W05_LAB_Implicit-Threading-And-Threading-Issues<br>HW4 |
| W06 | 4/8, 4/9 | CPU Scheduling 1 | W06_LEC_CPU-Scheduling-1<br>W06_LAB_Context-Switching<br>HW5 |
| W07 | 4/15, 4/16 | CPU Scheduling 2 | W07_LEC_CPU-Scheduling-2 |
| W08 | 4/22, 4/23 | Midterm Exam | Midterm exam |
| W09 | 4/29, 4/30 | Synchronization Tools and Examples | W09_LEC_Synchronization<br>W09_LAB_Sleep-Wakeup-And-Pipes<br>Term project starts |
| W10 | 5/6, 5/7 | Deadlocks | W10_LEC_Deadlocks<br>W10_LAB_Deadlocks |
| W11 | 5/13, 5/14 | Main Memory | W11_LEC_Main-Memory<br>W11_LAB_Page-Tables |
| W12 | 5/20, 5/21 | Virtual Memory | W12_LEC_Virtual-Memory<br>W12_LAB_COW-Fork-And-Lazy-Allocation |
| W13 | 5/27, 5/28 | Storage Management, Security and Protection | W13_LEC_Storage-Management<br>W13_LAB_File-System-Internals |
| W14 | 6/3 (public holiday), 6/4 | Final Exam (Term Project) | W14_LEC_Security-And-Protection |
| W15 | 6/10, 6/11 | Final Exam (Written) | - |
| W16 | 6/17, 6/18 | Study Week | - |

`Ch14` and `Ch18` are supplementary units on textbook chapters that the classes did not cover (file systems, virtual machines), so they correspond to no week in the progress table above.

---

<br>

## 6. References

| Type | Contents |
|:-----|:-----|
| Textbook | A. Silberschatz, P. B. Galvin, and G. Gagne, *Operating System Concepts*, 10th ed. Hoboken, NJ, USA: Wiley, 2018. (the Dinosaur Book) |
| Reference Book | R. Cox, F. Kaashoek, and R. Morris, *xv6: a simple, Unix-like teaching operating system*, Sep. 2025. (the xv6 book) |
| Reference Course | MIT 6.1810 Operating System Engineering ([course website](https://pdos.csail.mit.edu/6.1810/)), resources for the RISC-V xv6 lab environment |
| Lecture Slides | [Instructor's Markdown notes and slides (GitHub)](https://github.com/codingchild2424/2026-lecture-operating-system) |
| Supplementary-Unit Reference | R. H. Arpaci-Dusseau and A. C. Arpaci-Dusseau, *Operating Systems: Three Easy Pieces*, ver. 1.10. Arpaci-Dusseau Books, 2023. (OSTEP) |
