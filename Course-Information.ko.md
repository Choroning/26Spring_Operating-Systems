# 강의 정보

[레포지토리 안내](README.ko.md) | [English](Course-Information.md) | [한국어](Course-Information.ko.md)

> **최종 수정일:** 2026-12-16

## 목차

- [1. 교수자 및 연구실](#1-교수자-및-연구실)
- [2. 수업 일정 및 형식](#2-수업-일정-및-형식)
- [3. 평가](#3-평가)
- [4. 수업 운영 규정](#4-수업-운영-규정)
- [5. 주차별 계획 및 진도](#5-주차별-계획-및-진도)
- [6. 참고 자료](#6-참고-자료)

---

<br>

## 1. 교수자 및 연구실

- **교수자:** 이웅기 교수 (Prof. Unggi Lee)
- **연구실:** [LEAP Lab](https://codingchild2424.github.io/lab-website/)에서 교육 분야 생성형 AI, 교수학적 정렬, 대규모 언어 모델, 지식 추적을 연구합니다.

---

<br>

## 2. 수업 일정 및 형식

- **교과목 개요:** 하드웨어 자원을 효율적으로 관리하고 사용자와 응용 프로그램에 필수 서비스를 제공하는 운영체제의 기본 개념, 구조, 설계 원리를 실제 시스템에서 구현되고 동작하는 방식에 중점을 두고 다룹니다. 프로세스와 스레드, CPU 스케줄링, 동기화와 교착 상태, 메모리 관리, 가상 메모리, 파일 시스템, 입출력 시스템을 Linux와 UNIX 계열 운영체제의 예와 함께 배웁니다.
- **이수구분:** 전공필수
- **개설학과:** 컴퓨터소프트웨어학과
- **선수 과목:** 자료구조와 컴퓨터구조(또는 컴퓨터시스템기초) 이수를 강력히 권장하며, 큐, 스택, 리스트, 트리 같은 자료구조 지식과 컴퓨터구조의 기본 이해가 필요합니다.
- **학점:** 3학점 (주 3시간)
- **수업 시간:** 수요일 5~6교시, 목요일 8교시
- **강의실:** 과학기술2관 310호
- **수업 형식:** 영어로 강의하며, 1교시에 이론 강의(전반부)와 퀴즈, 2교시에 이론 강의(후반부), 3교시에 실습을 진행합니다. 실습은 RISC-V용 xv6를 사용하며 [MIT 6.1810](https://pdos.csail.mit.edu/6.1810/) 자료를 참고합니다.

---

<br>

## 3. 평가

| 항목 | 비율 |
|:-----|-----:|
| 과제 (퀴즈 5%, 가정 과제 5%) | 10% |
| 중간고사 (필기) | 30% |
| 기말고사 (필기) | 30% |
| 텀 프로젝트 | 30% |

- **과제:** 가정 과제는 2~6주차에 총 5회 실시합니다. 과제의 해설은 [`Coursework` 색인](Coursework/README.ko.md)에 있습니다.
- **퀴즈:** 3\~7주차와 9\~13주차 1교시에 총 10회 실시합니다.
- **텀 프로젝트:** 9주차에 시작하는 팀 단위 텀 프로젝트로, 첫 주 강의자료에서는 기말고사(프로젝트)로 분류합니다. 3~4명으로 팀을 구성해 운영체제 시제품을 설계하고 개발하며, 명세서와 프로젝트 보고서를 작성해 14주차에 대면 발표를 진행합니다. 평가는 교수자 평가와 동료 평가가 각각 절반을 차지합니다.
- **중간고사:** 8주차에 손글씨 필기시험으로 1시간 동안 치렀으며, 전자기기는 사용할 수 없습니다. 출제 유형으로 개념 서술형 문항, 알고리즘 계산 문항(스케줄링, 간트 차트 등), 코드 분석 문항(fork, 스레드, IPC 등), 비교 문항(Rate-Monotonic과 EDF, PCS와 SCS 등)이 안내되었습니다.
- **중간고사 범위:** `W01_LEC_Introduction`부터 `W07_LEC_CPU-Scheduling-2`까지이며, 교재로는 1\~5장(서론과 운영체제 구조, 프로세스, 스레드와 동시성, CPU 스케줄링)입니다. 강의 노트로는 1\~7주차에 해당합니다.
- **기말고사:** 15주차에 손글씨 필기시험으로 1시간 동안 치렀으며, 전자기기는 사용할 수 없습니다. 출제 유형으로 개념 서술형 문항, 알고리즘 계산 문항(페이지 교체, 디스크 스케줄링 등), 코드 분석 문항(동기화, 접근 제어 등), 비교와 분석 문항(ACL과 Capability, 대칭키와 비대칭키 등)이 안내되었습니다.
- **기말고사 범위:** `W09_LEC_Synchronization`부터 `W14_LEC_Security-And-Protection`까지이며, 교재로는 6\~11장과 16\~17장(동기화, 교착 상태, 주 메모리, 가상 메모리, 저장 장치 관리, 보안과 보호)입니다. 강의 노트로는 9\~14주차에 해당합니다.

---

<br>

## 4. 수업 운영 규정

- **출석:** 출석 점수는 없지만, 전체 수업 시수의 3분의 1을 초과해 결석하면 성적이 부여되지 않습니다.
- **생성형 AI 사용:** 과제와 텀 프로젝트에서 생성형 AI 도구를 사용할 수 있으며 사용을 권장합니다. 이때 자신의 추론과 설계 결정을 설명해야 합니다.

---

<br>

## 5. 주차별 계획 및 진도

| 주차 | 수업일 (수, 목) | 계획된 주제 | 진행한 강의자료 |
|:-----|:-----|:-----|:-----|
| 1주차 | 3/4, 3/5 | 운영체제 소개 | W01_LEC_Introduction<br>W01_LAB_Coding-Agents |
| 2주차 | 3/11, 3/12 | 프로세스 1 | W02_LEC_Process-1<br>W02_LAB_Process-System-Calls<br>HW1 |
| 3주차 | 3/18, 3/19 | 프로세스 2 | W03_LEC_Process-2<br>W03_LAB_Exploring-XV6-Internals<br>HW2 |
| 4주차 | 3/25, 3/26 | 스레드와 동시성 1 | W04_LEC_Thread-And-Concurrency-1<br>W04_LAB_Pthread-Basics<br>HW3 |
| 5주차 | 4/1, 4/2 | 스레드와 동시성 2 | W05_LEC_Thread-And-Concurrency-2<br>W05_LAB_Implicit-Threading-And-Threading-Issues<br>HW4 |
| 6주차 | 4/8, 4/9 | CPU 스케줄링 1 | W06_LEC_CPU-Scheduling-1<br>W06_LAB_Context-Switching<br>HW5 |
| 7주차 | 4/15, 4/16 | CPU 스케줄링 2 | W07_LEC_CPU-Scheduling-2 |
| 8주차 | 4/22, 4/23 | 중간고사 | 중간고사 |
| 9주차 | 4/29, 4/30 | 동기화 도구와 사례 | W09_LEC_Synchronization<br>W09_LAB_Sleep-Wakeup-And-Pipes<br>텀 프로젝트 시작 |
| 10주차 | 5/6, 5/7 | 교착 상태 | W10_LEC_Deadlocks<br>W10_LAB_Deadlocks |
| 11주차 | 5/13, 5/14 | 주 메모리 | W11_LEC_Main-Memory<br>W11_LAB_Page-Tables |
| 12주차 | 5/20, 5/21 | 가상 메모리 | W12_LEC_Virtual-Memory<br>W12_LAB_COW-Fork-And-Lazy-Allocation |
| 13주차 | 5/27, 5/28 | 저장 장치 관리, 보안 및 보호 | W13_LEC_Storage-Management<br>W13_LAB_File-System-Internals |
| 14주차 | 6/3 (공휴일), 6/4 | 기말고사 (텀 프로젝트) | W14_LEC_Security-And-Protection |
| 15주차 | 6/10, 6/11 | 기말고사 (필기) | - |
| 16주차 | 6/17, 6/18 | 자율학습 주간 | - |

`Ch14`와 `Ch18`은 수업에서 다루지 않은 교재의 장(파일 시스템, 가상 머신)을 보충한 단원이므로, 위 진도 표의 어느 주차에도 대응하지 않습니다.

---

<br>

## 6. 참고 자료

| 유형 | 내용 |
|:-----|:-----|
| 교재 | A. Silberschatz, P. B. Galvin, and G. Gagne, *Operating System Concepts*, 10th ed. Hoboken, NJ, USA: Wiley, 2018. (공룡책) |
| 참고 도서 | R. Cox, F. Kaashoek, and R. Morris, *xv6: a simple, Unix-like teaching operating system*, Sep. 2025. (xv6 교재) |
| 참고 강의 | MIT 6.1810 Operating System Engineering ([강의 웹사이트](https://pdos.csail.mit.edu/6.1810/)), 실습 환경인 RISC-V용 xv6의 자료 |
| 강의자료 | [교수자 제공 Markdown 노트와 슬라이드 (GitHub)](https://github.com/codingchild2424/2026-lecture-operating-system) |
| 보충 단원 참고 자료 | R. H. Arpaci-Dusseau and A. C. Arpaci-Dusseau, *Operating Systems: Three Easy Pieces*, ver. 1.10. Arpaci-Dusseau Books, 2023. (OSTEP) |
