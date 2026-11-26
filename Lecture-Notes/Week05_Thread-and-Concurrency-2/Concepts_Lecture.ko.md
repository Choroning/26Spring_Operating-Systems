# 5주차 이론 — 스레드와 동시성 (2)

[레포지토리 안내](../../README.ko.md) | [English](Concepts_Lecture.md) | [한국어](Concepts_Lecture.ko.md)

> **최종 수정일:** 2026-11-27
>
> Operating System Concepts, Silberschatz, Galvin, and Gagne, Ch 4 (4.5-4.7)

> **학습 목표:**
> 1. 암묵적 스레딩(Implicit Threading)이 무엇인지 설명하고 그 필요성을 이해할 수 있다
> 2. 다섯 가지 암묵적 스레딩 기법(스레드 풀, Fork-Join, OpenMP, GCD, Intel TBB)을 비교할 수 있다
> 3. fork()/exec() 의미론, 시그널 처리, 스레드 취소, TLS, 스케줄러 활성화 같은 스레딩 이슈를 분석할 수 있다
> 4. Windows와 Linux가 OS 수준에서 스레드를 어떻게 구현하는지 설명할 수 있다
> 5. OpenMP 지시어를 사용하여 병렬 프로그램을 작성할 수 있다

---

## 목차

- [1. 암묵적 스레딩](#1-암묵적-스레딩)
  - [1.1 암묵적 스레딩 개요](#11-암묵적-스레딩-개요)
  - [1.2 태스크 vs 스레드](#12-태스크-vs-스레드)
- [2. 스레드 풀](#2-스레드-풀)
  - [2.1 스레드 풀 개념](#21-스레드-풀-개념)
  - [2.2 스레드 풀의 장점](#22-스레드-풀의-장점)
  - [2.3 스레드 풀: Windows API](#23-스레드-풀-windows-api)
  - [2.4 스레드 풀: Java ExecutorService](#24-스레드-풀-java-executorservice)
  - [2.5 Java ExecutorService 상세](#25-java-executorservice-상세)
- [3. Fork-Join 병렬처리](#3-fork-join-병렬처리)
  - [3.1 Fork-Join 개념](#31-fork-join-개념)
  - [3.2 Fork-Join과 분할 정복](#32-fork-join과-분할-정복)
  - [3.3 Java에서의 Fork-Join: ForkJoinPool](#33-java에서의-fork-join-forkjoinpool)
  - [3.4 Java에서의 Fork-Join: SumTask 구현](#34-java에서의-fork-join-sumtask-구현)
  - [3.5 작업 훔치기 (Work Stealing)](#35-작업-훔치기-work-stealing)
- [4. OpenMP](#4-openmp)
  - [4.1 OpenMP 개요](#41-openmp-개요)
  - [4.2 parallel for](#42-parallel-for)
  - [4.3 추가 기능](#43-추가-기능)
  - [4.4 reduction 예제](#44-reduction-예제)
- [5. Grand Central Dispatch (GCD)](#5-grand-central-dispatch-gcd)
  - [5.1 GCD 개요](#51-gcd-개요)
  - [5.2 직렬 큐 vs 동시 큐](#52-직렬-큐-vs-동시-큐)
  - [5.3 블록과 클로저](#53-블록과-클로저)
  - [5.4 GCD 내부 아키텍처](#54-gcd-내부-아키텍처)
- [6. Intel Thread Building Blocks (TBB)](#6-intel-thread-building-blocks-tbb)
  - [6.1 Intel TBB 개요](#61-intel-tbb-개요)
  - [6.2 parallel_for 예제](#62-parallel_for-예제)
  - [6.3 parallel_reduce 예제](#63-parallel_reduce-예제)
- [7. 암묵적 스레딩 기법 5가지 비교](#7-암묵적-스레딩-기법-5가지-비교)
- [8. 스레딩 이슈](#8-스레딩-이슈)
  - [8.1 스레딩 이슈 개요](#81-스레딩-이슈-개요)
  - [8.2 fork()와 exec()의 의미론](#82-fork와-exec의-의미론)
  - [8.3 시그널 처리: 개념과 패턴](#83-시그널-처리-개념과-패턴)
  - [8.4 시그널 처리: 멀티스레드 환경](#84-시그널-처리-멀티스레드-환경)
  - [8.5 스레드 취소: 개념](#85-스레드-취소-개념)
  - [8.6 비동기 취소 vs 지연 취소](#86-비동기-취소-vs-지연-취소)
  - [8.7 스레드 취소: Pthreads API](#87-스레드-취소-pthreads-api)
  - [8.8 취소 지점과 정리 핸들러](#88-취소-지점과-정리-핸들러)
  - [8.9 스레드 취소: Java](#89-스레드-취소-java)
  - [8.10 스레드 로컬 저장소 (TLS)](#810-스레드-로컬-저장소-tls)
  - [8.11 TLS: 언어별 구현](#811-tls-언어별-구현)
  - [8.12 스케줄러 활성화: LWP와 업콜](#812-스케줄러-활성화-lwp와-업콜)
  - [8.13 스케줄러 활성화: 업콜 메커니즘](#813-스케줄러-활성화-업콜-메커니즘)
- [9. 운영체제 사례](#9-운영체제-사례)
  - [9.1 Windows 스레드: 개요](#91-windows-스레드-개요)
  - [9.2 Windows 스레드: 자료 구조](#92-windows-스레드-자료-구조)
  - [9.3 Linux 스레드: 태스크 개념](#93-linux-스레드-태스크-개념)
  - [9.4 Linux: clone() 시스템 콜](#94-linux-clone-시스템-콜)
  - [9.5 Linux: fork()와 clone() 비교](#95-linux-fork와-clone-비교)
- [10. 실습: OpenMP 병렬 프로그래밍](#10-실습-openmp-병렬-프로그래밍)
  - [10.1 실습: OpenMP 행렬 곱셈 병렬화](#101-실습-openmp-행렬-곱셈-병렬화)
  - [10.2 실습: 스레드 수별 성능 비교](#102-실습-스레드-수별-성능-비교)
  - [10.3 실습: OpenMP reduction 실습](#103-실습-openmp-reduction-실습)
- [요약](#요약)
- [점검 문제](#점검-문제)

---

<br>

## 1. 암묵적 스레딩

### 1.1 암묵적 스레딩 개요

**암묵적 스레딩(Implicit Threading)** 은 스레드의 생성과 관리를 **컴파일러와 런타임 라이브러리**에 위임하는 전략이다.

명시적 스레딩(4주차)은 셰프가 주방의 모든 작업자를 직접 관리하는 것과 같다. 셰프가 업무를 배정하고 타이밍과 충돌을 관리한다. 암묵적 스레딩에서는 레스토랑 매니저가 인력과 일정을 관리하고, 셰프는 만들 요리만 결정한다.

**필요성**
- 수백에서 수천 개의 스레드를 사용하는 애플리케이션이 등장했다.
- 멀티스레드 프로그래밍의 **정확성(correctness)** 을 보장하기가 극히 어렵다.
- 프로그래머가 직접 스레드를 관리하면 복잡도가 폭발적으로 증가한다.

**핵심 아이디어**: 개발자는 **병렬화 가능한 태스크만 식별** → 라이브러리가 스레드 매핑을 처리

**다섯 가지 주요 기법**:
1. 스레드 풀(Thread Pools)
2. Fork-Join 병렬처리
3. OpenMP
4. Grand Central Dispatch (GCD)
5. Intel Thread Building Blocks (TBB)

> **핵심:** 명시적 스레딩에서 암묵적 스레딩으로의 전환은 시스템 프로그래밍의 더 넓은 흐름을 반영한다: **저수준 세부사항을 추상화** 하여 개발자가 *어떻게* 스레드를 관리할지가 아니라 *무엇을* 병렬화할지에 집중할 수 있게 하는 것이다. 이는 가비지 컬렉션 언어가 개발자를 수동 메모리 관리로부터 해방시킨 것과 유사하다.

### 1.2 태스크 vs 스레드

**태스크 기반 접근법**:
- 태스크는 일반적으로 **함수**로 작성된다.
- 런타임 라이브러리가 태스크를 개별 스레드에 매핑한다.
- 일반적으로 **다대다(Many-to-Many) 모델**을 활용한다.
- 개발자는 스레드 수, 생성 시점, 스케줄링에 대해 신경 쓸 필요가 없다.

```text
┌──────────────────────────────────────┐
│          Application Code            │
│      (identify parallel tasks)       │
├──────────────────────────────────────┤
│     Compiler / Runtime Library       │
│   (create threads, assign tasks,     │
│        manage scheduling)            │
├──────────────────────────────────────┤
│          Operating System            │
│     (kernel thread management)       │
└──────────────────────────────────────┘
```

*그림 1. 암묵적 스레딩의 계층 구조*

이 계층 구조에서 애플리케이션 프로그래머는 가장 높은 추상화 수준에서 작업한다. 컴파일러와 런타임 계층은 똑똑한 번역기 역할을 한다. 이 계층은 사용 가능한 코어 수와 현재 시스템 부하를 알고 있으며, 프로그래머가 애플리케이션마다 수동으로 관리하기에는 비현실적인 스레드 생성과 스케줄링을 결정한다.

---

<br>

## 2. 스레드 풀

### 2.1 스레드 풀 개념

**문제 시나리오** (웹 서버 예시):
- 매 요청마다 새 스레드를 생성하면?
  - 스레드 생성에 시간이 걸린다 → 완료 후 파괴됨 (낭비)
  - 동시 스레드 수에 **제한이 없다** → 시스템 자원 고갈 위험

**스레드 풀 해결책**:
- 시작 시 **고정된 수의 스레드를 미리 생성** 하여 풀에서 대기시킨다.
- 요청이 들어오면 풀에서 **유휴 스레드를 깨워** 태스크를 처리한다.
- 유휴 스레드가 없으면 → 태스크는 **큐에서 대기** 한다.
- 태스크 완료 후 스레드는 재사용을 위해 풀로 **반환** 된다.

```mermaid
flowchart LR
    r1["요청"] --> q["태스크 큐"]
    r2["요청"] --> q
    r3["요청"] --> q
    subgraph pool["스레드 풀"]
        t1["Thread 1 (작업중)"]
        t2["Thread 2 (유휴)"]
        t3["Thread 3 (작업중)"]
        t4["Thread 4 (유휴)"]
    end
    q --> pool
    pool --> ex["실행"]
```

*그림 2. 스레드 풀의 요청 처리 흐름*

> **참고:** **비유.** 스레드 풀은 공항의 택시 승강장과 같다. 승객마다 새 차를 제조하고 한 번 태운 뒤 폐차하는 대신(스레드 생성/파괴), 택시 무리가 승강장에서 대기한다. 승객이 오면 가용 택시가 태우고, 끝나면 승강장으로 돌아온다. 모든 택시가 바쁘면 승객은 줄을 선다.

### 2.2 스레드 풀의 장점

**교재의 세 가지 장점** (p.178):

1. **속도(Speed)**: 기존 스레드를 재사용 → 새 스레드 생성 대기 시간 제거
2. **자원 제한(Resource bound)**: 동시 스레드 수를 **제한** → 시스템 과부하 방지
3. **실행과 생성의 분리(Separation of execution and creation)**: 태스크 실행과 생성 메커니즘을 분리
   - 지연 실행, 주기적 실행 등 다양한 전략 가능

**풀 크기 결정**:
- CPU 수, 물리 메모리, 예상 동시 요청 수를 기반으로 **경험적(heuristic)** 으로 설정
- 동적으로 조정 가능 (예: GCD는 시스템 부하에 따라 자동 조정)

스레드 풀의 세 가지 장점(속도, 자원 제한, 실행과 생성의 분리)은 4주차의 스레드의 네 가지 장점(응답성, 자원 공유, 경제성, 확장성)과 밀접하게 관련된다. 스레드 풀은 반복적인 생성/파괴 오버헤드를 제거함으로써 경제성(Economy) 이점을 더욱 증폭시킨다.

### 2.3 스레드 풀: Windows API

Windows는 스레드를 만드는 `CreateThread()`와 유사하게 사용할 수 있는 스레드 풀 API를 제공한다.

Windows는 고유한 타입 이름을 사용한다: `DWORD` = 32비트 부호 없는 정수, `PVOID` = `void *`, `ULONG` = unsigned long이며, 모두 Windows SDK에 정의되어 있다.

```c
// Define a function to be executed as a separate thread
DWORD WINAPI PoolFunction(PVOID Param) {
    /* this function runs as a separate thread. */
}

// Submit work to the thread pool
QueueUserWorkItem(&PoolFunction, NULL, 0);
```

**`QueueUserWorkItem()`의 세 가지 매개변수**:
1. `LPTHREAD_START_ROUTINE Function`: 별도 스레드로 실행할 함수 포인터이다.
2. `PVOID Param`: 함수에 전달할 매개변수이다.
3. `ULONG Flags`: 스레드 풀이 스레드를 생성하고 관리하는 방법을 지정하는 플래그이다.

추가 유틸리티: **주기적 실행**, **비동기 I/O 완료 시 콜백** 등

### 2.4 스레드 풀: Java ExecutorService

`java.util.concurrent` 패키지가 제공하는 세 가지 스레드 풀 아키텍처:

| 팩토리 메서드 | 설명 |
|--------------|------|
| `newSingleThreadExecutor()` | 크기 1의 풀 생성 |
| `newFixedThreadPool(int size)` | 고정 크기 풀 생성 |
| `newCachedThreadPool()` | 무제한 풀, 유휴 스레드 재사용 |

*표 1. Executors의 스레드 풀 팩토리 메서드*

```java
import java.util.concurrent.*;

public class ThreadPoolExample {
    public static void main(String[] args) {
        int numTasks = Integer.parseInt(args[0].trim());

        /* Create the thread pool */
        ExecutorService pool = Executors.newCachedThreadPool();

        /* Run each task using a thread in the pool */
        for (int i = 0; i < numTasks; i++)
            pool.execute(new Task());

        /* Shut down the pool once all threads have completed */
        pool.shutdown();
    }
}
```

위 코드는 Java에서 스레드 풀을 생성하는 예이다(교재 Figure 4.15, p.180).

이 예제는 4주차의 Java Executor 프레임워크 절에서 소개되었다. 여기서 핵심적인 차이는 **관점**이다. 4주차에서는 Executor API를 스레드 라이브러리로서 배웠고, 여기서는 스레드 풀을 라이브러리가 스레드를 대신 관리해 주는 **암묵적 스레딩 기법**으로 본다.

### 2.5 Java ExecutorService 상세

**ExecutorService 인터페이스 구조**:

```mermaid
graph TD
    ex["Executor (인터페이스)"] --> es["ExecutorService (인터페이스)"]
    es --> m1["execute()<br/>(Runnable)"]
    es --> m2["submit()<br/>(Callable)"]
    es --> m3["shutdown()<br/>(종료 요청)"]
```

*그림 3. ExecutorService 인터페이스 구조*

**execute() vs submit()**:
- `execute(Runnable)`: 반환 값 없이 태스크를 실행한다.
- `submit(Callable<T>)`: `Future<T>`를 반환하므로 나중에 결과를 조회할 수 있다.

**shutdown() 호출 시**:
- 추가 태스크 제출을 거부한다.
- 이미 제출된 태스크(실행 중인 것과 큐에서 대기 중인 것)를 모두 마친 뒤 풀이 종료된다. `shutdown()` 호출 자체는 완료를 기다리지 않으며, 기다리려면 `awaitTermination()`을 쓴다.

**Android AIDL**: 원격 서비스에 스레드 풀을 제공하여, 풀의 개별 스레드로 다수의 동시 요청을 처리한다.

Android에서 AIDL(Android Interface Definition Language)은 프로세스 간 통신을 가능하게 한다. 클라이언트가 원격 서비스 메서드를 호출하면, AIDL 프레임워크가 서비스의 스레드 풀에서 스레드를 하나 꺼내 해당 호출을 처리하므로 개발자가 직접 스레드를 만들 필요가 없다. 이것은 프레임워크 수준의 암묵적 스레딩의 또 다른 예이다.

---

<br>

## 3. Fork-Join 병렬처리

### 3.1 Fork-Join 개념

**Fork-Join 모델**:
- 메인(부모) 스레드가 하나 이상의 자식 태스크를 **fork**(생성)한다.
- 자식 태스크들이 병렬로 실행된다.
- 모든 자식이 완료되면 **join**(합류)하여 결과를 결합한다.

**암묵적 스레딩 관점에서**:
- 스레드를 직접 생성하는 대신, **병렬 태스크를 명시** 한다.
- 라이브러리가 스레드 수를 결정하고 태스크를 배정한다.
- 동기 스레드 풀의 변형이다.

![그림 4. Fork-join 병렬처리](../../images/Week05_Figure-4-16.png)

*그림 4. Fork-join 병렬처리*

Fork-Join 모델은 팀 리더가 하위 업무를 위임하는 것과 같다. 리더(부모 스레드)가 팀원들에게 작업을 fork하고, 모든 사람이 결과를 가지고 join할 만남의 장소에서 기다린다. Fork-Join 라이브러리는 몇 명을 고용하고 어떻게 업무를 효율적으로 배분할지 결정하는 프로젝트 매니저이다.

### 3.2 Fork-Join과 분할 정복

Fork-Join은 **재귀적 분할 정복(divide-and-conquer)** 알고리즘에 특히 적합하다:

```text
Task(problem):
    if problem is small enough:
        solve the problem directly
    else:
        subtask1 = fork(new Task(subset of problem))
        subtask2 = fork(new Task(subset of problem))
        result1 = join(subtask1)
        result2 = join(subtask2)
        return combined results
```

![그림 5. Java에서의 Fork-join](../../images/Week05_Figure-4-17.png)

*그림 5. Java에서의 Fork-join*

> **[알고리즘]** **분할 정복(divide and conquer)** 은 문제를 같은 형태의 작은 하위 문제로 나누어 재귀적으로 풀고 그 결과를 합치는 알고리즘 설계 기법이며, 병합 정렬(merge sort)과 퀵 정렬(quicksort)이 대표적인 예이다. 분할 정복은 자연스럽게 fork-join에 매핑된다. 각 재귀 호출이 fork된 태스크가 되고, 병합 단계가 join이 된다. 차이점은 fork-join이 실제로 **하위 태스크를 여러 스레드에서 병렬로 실행** 한다는 것이며, 일반 재귀 호출은 스택에서 순차적으로 실행된다.

### 3.3 Java에서의 Fork-Join: ForkJoinPool

Java 1.7에서 도입된 Fork-Join 프레임워크:
- **ForkJoinPool**: 워커 스레드 풀
- **ForkJoinTask\<V\>**: 추상 기본 클래스

```java
ForkJoinPool pool = new ForkJoinPool();
// array contains the integers to be summed
int[] array = new int[SIZE];
SumTask task = new SumTask(0, SIZE - 1, array);
int sum = pool.invoke(task);
```

**클래스 계층** (Figure 4.19):

```mermaid
graph TD
    fjt["ForkJoinTask#lt;V#gt; (추상)"] --> rt["RecursiveTask#lt;V#gt;<br/>(V를 반환)"]
    fjt --> ra["RecursiveAction<br/>(반환값 없음)"]
```

*그림 6. ForkJoinTask의 클래스 계층*

![그림 7. Fork-Join UML 클래스 다이어그램](../../images/Week05_Figure-4-19.png)

*그림 7. Fork-Join UML 클래스 다이어그램*

`RecursiveTask<V>`는 계산된 결과를 반환해야 할 때(합계 등), `RecursiveAction`은 부수 효과만 있는 태스크(제자리 정렬 등)에 사용된다.

### 3.4 Java에서의 Fork-Join: SumTask 구현

다음 코드는 Java API를 사용한 Fork-join 계산이다(교재 Figure 4.18, p.183).

```java
import java.util.concurrent.*;

public class SumTask extends RecursiveTask<Integer> {
    static final int THRESHOLD = 1000;
    private int begin;
    private int end;
    private int[] array;

    public SumTask(int begin, int end, int[] array) {
        this.begin = begin;
        this.end = end;
        this.array = array;
    }

    protected Integer compute() {
        if (end - begin < THRESHOLD) {
            int sum = 0;
            for (int i = begin; i <= end; i++)
                sum += array[i];
            return sum;
        } else {
            int mid = (begin + end) / 2;
            SumTask leftTask = new SumTask(begin, mid, array);
            SumTask rightTask = new SumTask(mid + 1, end, array);
            leftTask.fork();
            rightTask.fork();
            return rightTask.join() + leftTask.join();
        }
    }
}
```

**코드 분석:**
1. 범위가 THRESHOLD(1000)보다 작으면 직접 계산한다. 이것이 **기저 조건(base case)** 이다.
2. 그렇지 않으면 범위를 반으로 나누고, 양쪽을 하위 태스크로 fork한다.
3. `fork()`는 하위 태스크를 ForkJoinPool에 제출하여 병렬 실행시킨다.
4. `join()`은 하위 태스크가 완료되어 결과를 반환할 때까지 블로킹한다.
5. 결과는 `+`로 결합된다.

이것은 재귀적 병합 정렬과 정확히 같은 모양인데, 각 재귀 호출이 풀이 다른 스레드에서 실행할 수 있는 **별도의 태스크**로 실행된다는 점이 다르다.

### 3.5 작업 훔치기 (Work Stealing)

**작업 훔치기(Work Stealing) 알고리즘**:
- 각 스레드가 자신만의 **태스크 큐**를 유지한다.
- 자기 큐가 비면 → **다른 스레드의 큐에서 태스크를 훔친다**
- 소수의 워커 스레드로 수천 개의 태스크를 효율적으로 처리한다.

```text
Thread 1: [Task A] [Task B] [Task C]
Thread 2: [Task D]  (empty)  (empty) ← steals Task C from Thread 1
Thread 3: [Task E] [Task F]  (empty)
Thread 4:  (empty)  (empty)  (empty) ← steals Task F from Thread 3
```

*그림 8. 작업 훔치기에서 스레드별 태스크 큐의 상태*

**THRESHOLD 결정**:
- 문제가 충분히 작은지 판단하는 기준이다.
- 교재 예제에서 THRESHOLD = 1000
- 실무에서는 **타이밍 실험**을 통해 최적값을 결정해야 한다.

> **핵심:** 작업 훔치기가 fork-join을 실제로 효율적으로 만드는 핵심이다. 작업 훔치기가 없으면 태스크가 불균등하게 분배될 때 일부 스레드는 놀고 다른 스레드는 과부하에 걸린다. 작업 훔치기는 **양방향 큐(deque)** 를 사용한다. 소유 스레드는 양방향 큐의 한쪽 끝에서 태스크를 푸시/팝하고(LIFO, 경합이 거의 없음), 도둑은 반대쪽 끝에서 훔쳐 가므로(FIFO) 경합이 최소화된다. 소유자와 도둑이 같은 쪽을 거의 건드리지 않으므로 간단한 compare-and-swap만으로 충분하며 무거운 락이 필요 없다.

> **[병렬컴퓨팅]** 작업 훔치기 전략은 중앙 스케줄러 없이 **부하 분산(load balancing)** 을 달성한다. 각 스레드가 독립적으로 행동한다: 먼저 자기 일을 하고, 끝나면 남의 일을 훔친다. 이 분산 접근법은 모든 스레드가 공유하는 단일 태스크 큐의 병목을 피하므로 잘 확장된다.

---

<br>

## 4. OpenMP

### 4.1 OpenMP 개요

**OpenMP (Open Multi-Processing)**:
- C, C++, Fortran을 위한 **컴파일러 지시어** 기반 병렬 프로그래밍 API
- **공유 메모리** 환경에서의 병렬 프로그래밍을 지원한다.
- 개발자가 **병렬 영역(parallel region)** 을 지시어로 표시한다.
- OpenMP 런타임 라이브러리가 해당 영역을 병렬로 실행한다.

**기본 사용법**:

```c
#include <omp.h>
#include <stdio.h>

int main(int argc, char *argv[]) {
    /* sequential code */

    #pragma omp parallel
    {
        printf("I am a parallel region.");
    }

    /* sequential code */
    return 0;
}
```

`#pragma omp parallel` → **자동으로 처리 코어 수만큼 스레드를 생성** 한다
- 듀얼코어 → 2개 스레드, 쿼드코어 → 4개 스레드

**`#pragma`** 는 구현체 특정 지침을 제공하는 C/C++ 컴파일러 지시어이다. OpenMP 지시어(`#pragma omp ...`)는 OpenMP를 지원하지 않는 컴파일러에서는 무시되므로 코드는 여전히 유효한 C이며, 단지 순차적으로 실행될 뿐이다. 이것이 큰 장점이다. **동일한 코드가 OpenMP 유무에 관계없이 동작** 하므로(지시어만 사용한 경우에 해당하며, `omp_*` 런타임 함수를 호출하는 코드는 OpenMP 지원 없이 빌드되지 않는다), 기존 순차 코드에 병렬성을 쉽게 추가할 수 있다.

### 4.2 parallel for

**for 루프의 자동 병렬화**: `#pragma omp parallel for`

```c
#pragma omp parallel for
for (i = 0; i < N; i++) {
    c[i] = a[i] + b[i];
}
```

- 배열 `a`와 `b`의 원소를 `c`에 더하는 연산을 **자동으로 분할** 한다.
- OpenMP가 반복 공간을 사용 가능한 스레드 수만큼 분할한다.
- 예시: N=1000, 4개 스레드 → 각 스레드가 250번 반복 처리

**실행 모델**:

```mermaid
flowchart LR
    s1["순차 코드"] --> p
    subgraph p["#pragma omp parallel for"]
        t0["Thread 0: i=0..249"]
        t1["Thread 1: i=250..499"]
        t2["Thread 2: i=500..749"]
        t3["Thread 3: i=750..999"]
    end
    p -->|"암묵적 배리어"| s2["순차 코드"]
```

*그림 9. parallel for의 실행 모델*

> **용어 정의:** **암묵적 배리어(Implicit barrier).** `parallel for` 영역의 끝에서 모든 스레드가 동기화된다. 모든 스레드가 자기 반복을 끝낼 때까지 어떤 스레드도 배리어를 지나 진행하지 않는다. 이는 병렬 영역 이후의 순차 코드가 완전한 결과를 볼 수 있게 보장한다.

> **[병렬컴퓨팅]** `parallel for` 패턴은 4주차의 **데이터 병렬성(Data Parallelism)** 에 직접 매핑된다. 각 스레드가 *동일한 연산*(`c[i] = a[i] + b[i]`)을 *다른 데이터 부분집합*에 수행한다. 이는 GPU 컴퓨팅에서도 사용되는 모델이다(CUDA의 `<<<blocks, threads>>>` 구문이 유사한 분할을 달성한다).

### 4.3 추가 기능

**스레드 수 수동 설정**:

```c
#include <omp.h>
#include <stdio.h>

int main() {
    omp_set_num_threads(4);  // set number of threads to 4

    #pragma omp parallel
    {
        printf("Thread %d of %d\n",
            omp_get_thread_num(),
            omp_get_num_threads());
    }

    return 0;
}
```

**데이터 공유 속성**:
- `shared(var)`: 모든 스레드가 변수를 공유한다.
- `private(var)`: 각 스레드가 변수의 자체 사본을 가진다.
- `reduction(+:sum)`: 지정된 연산으로 각 스레드의 결과를 결합한다.

**컴파일**: `gcc -fopenmp program.c -o program`

> **주의:** **데이터 공유 속성은 정확성에 매우 중요하다.** 이것들을 지정하지 않으면 `parallel` 영역 밖에서 선언된 변수는 기본적으로 `shared`이다(영역 안에서 선언한 변수와 `parallel for`의 루프 카운터는 기본적으로 `private`이다). 흔한 버그는 `private`이어야 할 변수를 실수로 공유하는 것이며, 이는 4주차 실습에서 설명한 공유 `total` 변수의 경우처럼 경쟁 조건을 유발한다.

### 4.4 reduction 예제

**reduction을 사용한 배열 합산 병렬화**:

```c
#include <omp.h>
#include <stdio.h>

int main() {
    int sum = 0;
    int a[1000];

    // Initialize array
    for (int i = 0; i < 1000; i++)
        a[i] = i + 1;

    // reduction: automatically sums partial results from each thread
    #pragma omp parallel for reduction(+:sum)
    for (int i = 0; i < 1000; i++) {
        sum += a[i];
    }

    printf("Sum = %d\n", sum);  // 500500
    return 0;
}
```

- 각 스레드가 `sum`의 **개인 복사본**을 유지한다.
- 병렬 영역 끝에서 모든 스레드의 합이 **+ 연산으로 결합** 된다.
- 경쟁 조건 없이 안전한 합산이 가능하다.

4주차 실습에서 설명한 공유 `total` 변수의 경쟁 조건과 비교하면 차이가 분명하다. 모든 스레드가 `total += array[i]`처럼 같은 변수에 더하면 비원자적 읽기-수정-쓰기 때문에 갱신이 유실된다. OpenMP의 `reduction` 절은 이것을 우아하게 해결한다. 각 스레드가 자신만의 개인 복사본을 가지고, 런타임이 마지막에 안전하게 합친다. 락도 없고, 경쟁 조건도 없고, 코드 한 줄이면 된다.

---

<br>

## 5. Grand Central Dispatch (GCD)

### 5.1 GCD 개요

**GCD (Grand Central Dispatch)**:
- Apple이 macOS/iOS용으로 개발한 기술
- **런타임 라이브러리 + API + 언어 확장**의 조합
- OpenMP와 유사하게 스레딩 세부사항을 자동으로 관리한다.

**핵심 메커니즘**: **디스패치 큐(Dispatch Queue)**
- 디스패치 큐에 놓인 태스크는 GCD가 **스레드 풀에서 스레드를 배정** 하여 실행한다.

**두 가지 유형의 디스패치 큐**:

| 유형 | 설명 |
|------|------|
| **직렬 큐(Serial Queue)** | FIFO 순서로 디큐, 한 번에 하나의 태스크만 실행 |
| **동시 큐(Concurrent Queue)** | FIFO 순서로 디큐, 여러 태스크를 동시에 실행 |

*표 2. 디스패치 큐의 두 가지 유형*

> **핵심:** 두 큐 유형 모두 FIFO 순서로 디큐하지만, 직렬 큐는 현재 태스크가 완료될 때까지 다음 태스크를 시작하지 않고, 동시 큐는 이전 태스크가 완료되지 않았어도 새 태스크를 시작할 수 있다. 비유하자면 직렬 큐는 계산대 한 줄이고, 동시 큐는 같은 대기 공간에서 여러 계산대가 고객을 받는 것이다.

### 5.2 직렬 큐 vs 동시 큐

**직렬 큐** (= 프라이빗 디스패치 큐):
- 각 프로세스는 자체 직렬 큐(**메인 큐**)를 가진다.
- 개발자가 추가 직렬 큐를 생성할 수 있다.
- **순차 실행이 필요한 태스크**에 유용하다.

**동시 큐** (= 글로벌 디스패치 큐):
- 시스템 전체 큐
- 네 가지 **QoS (Quality of Service)** 클래스:

| QoS 클래스 | 설명 | 예시 |
|------------|------|------|
| `QOS_CLASS_USER_INTERACTIVE` | UI/이벤트 처리, 작은 태스크 | 애니메이션 |
| `QOS_CLASS_USER_INITIATED` | 사용자가 결과를 기다리는 중 | 파일/URL 열기 |
| `QOS_CLASS_UTILITY` | 장시간 실행 태스크, 즉각적 결과 불필요 | 데이터 가져오기 |
| `QOS_CLASS_BACKGROUND` | 사용자에게 보이지 않는 태스크 | 인덱싱, 백업 |

*표 3. 글로벌 디스패치 큐의 QoS 클래스*

> **참고:** **모바일 개발.** QoS 클래스는 iOS/macOS 개발에서 매우 중요하다. 시스템은 이 우선순위를 사용하여 CPU 시간을 할당하고 전력 소비를 관리한다. 흔한 실수는 네트워크 요청을 `USER_INTERACTIVE`에서 실행하는 것이다. 이렇게 하면 시스템이 애니메이션과 터치 처리를 희생하고 네트워크 I/O를 과도하게 우선시하므로 UI 반응성이 저하된다. 사용자가 시작한 네트워크 요청에는 `USER_INITIATED`가, 프리페칭에는 `UTILITY`나 `BACKGROUND`가 적합하다.

### 5.3 블록과 클로저

**C/C++/Objective-C의 블록(Block)**: `^{ }` 구문으로 독립된 작업 단위를 정의한다.

C/Objective-C의 **블록(Block)** 은 익명 함수로, 인라인으로 작성하여 값으로 전달할 수 있으며, Java의 람다와 유사하다. `^` 기호가 블록의 시작을 표시하며, 블록은 주변 범위의 변수를 자동으로 캡처할 수 있다.

```c
// block definition
^{ printf("I am a block"); }

// create a serial queue and submit work
dispatch_queue_t q =
    dispatch_queue_create("my.queue", NULL);

// use concurrent global queue
dispatch_queue_t gq =
    dispatch_get_global_queue(
        DISPATCH_QUEUE_PRIORITY_DEFAULT, 0);

// submit asynchronous work
dispatch_async(gq, ^{
    printf("Running in background\n");
});
```

**Swift의 클로저(Closure)**: 블록과 같은 개념이며 `^` 없이 사용한다.

```swift
let queue = dispatch_get_global_queue(QOS_CLASS_USER_INITIATED, 0)
dispatch_async(queue, { print("I am a closure.") })
```

블록과 클로저는 GCD에서의 태스크 단위이다. OpenMP가 `#pragma` 지시어로 병렬 영역을 표시하는 것처럼, GCD는 블록/클로저로 작업 단위를 정의한다. 핵심 차이점은 GCD 태스크가 **큐**에 제출(비동기 또는 동기)된다는 것으로, 개발자에게 실행 순서와 동시성에 대한 더 많은 제어권을 준다.

### 5.4 GCD 내부 아키텍처

**GCD의 스레드 풀 관리**:
- 내부적으로 **POSIX 스레드**로 구성된다.
- GCD가 풀 크기를 **동적으로 조정** 한다 (확장/축소)
- 애플리케이션 수요와 시스템 용량에 따라 자동 관리된다.

**libdispatch 라이브러리**:
- GCD의 구현체
- Apple이 **Apache License 2.0**으로 오픈소스화했다.
- FreeBSD 등 다른 운영체제에도 포팅됨

```text
┌──────────────────────────────────────────┐
│  Application  (blocks / closures)        │
├──────────────────────────────────────────┤
│  Dispatch Queues (serial / concurrent)   │
├──────────────────────────────────────────┤
│  libdispatch (GCD runtime)               │
│  - Dynamic thread pool management        │
│  - QoS-based scheduling                  │
├──────────────────────────────────────────┤
│  POSIX Threads (pthreads)                │
├──────────────────────────────────────────┤
│  Kernel Threads                          │
└──────────────────────────────────────────┘
```

*그림 10. GCD의 계층 아키텍처*

이 계층 아키텍처는 GCD가 애플리케이션 코드에서 커널 스레드까지 스레딩을 완전히 추상화하는 모습을 보여 준다. 개발자는 최상위에서 블록/클로저를 작성하고, 4단계의 추상화가 나머지를 모두 처리한다. GCD가 궁극적으로 POSIX 스레드 위에 놓인다는 점에 주목할 필요가 있다. Apple의 마법 같은 스레딩도 4주차에서 배운 것과 같은 Pthreads 위에 구축되어 있다.

---

<br>

## 6. Intel Thread Building Blocks (TBB)

### 6.1 Intel TBB 개요

**Intel TBB (Threading Building Blocks)**:
- 병렬 애플리케이션 설계를 위한 **C++ 템플릿 라이브러리**
- **특별한 컴파일러나 언어 확장이 필요 없다** (라이브러리만으로 동작)
- 개발자가 **병렬화 가능한 태스크를 식별** 하면, TBB 태스크 스케줄러가 스레드에 매핑한다.

**TBB 태스크 스케줄러 특성**:
- **부하 분산(Load balancing)**: 스레드 간 작업량을 균등하게 분배
- **캐시 인지(Cache aware)**: 캐시에 데이터가 있을 가능성이 높은 태스크를 우선 처리

**제공하는 주요 기능**:
- 병렬 루프 구조 (`parallel_for`, `parallel_reduce`)
- 원자적 연산
- 상호 배제 잠금
- 동시 자료 구조 (해시 맵, 큐, 벡터)

**OpenMP와의 비교:** OpenMP는 **컴파일러 지시어**(`#pragma`)를 사용하므로 OpenMP를 지원하는 컴파일러가 필요하다. TBB는 순수 **C++ 템플릿과 라이브러리**를 사용하므로 어떤 표준 C++ 컴파일러에서든 동작한다. 이는 TBB를 일부 환경에서 더 이식성 있게 만들지만, OpenMP가 구문적으로 더 간단하다.

### 6.2 parallel_for 예제

**순차 코드**:

```cpp
for (int i = 0; i < n; i++) {
    apply(v[i]);
}
```

**TBB `parallel_for`로 변환**:

```cpp
#include <tbb/tbb.h>
using namespace tbb;

parallel_for(size_t(0), n, [=](size_t i) {
    apply(v[i]);
});
```

**작동 방식**:
- 처음 두 매개변수: 반복 공간 (0부터 n-1까지)
- 세 번째 매개변수: **C++ 람다 함수** `[=](size_t i)` → 각 `i`에 대해 실행

  람다는 인라인으로 작성하는 익명 함수이다. C++에서 `[=](size_t i) { ... }`는 매개변수 `i`를 받고, 본문에서 사용하는 지역 변수를 모두 값으로 캡처하는 함수를 뜻한다. `size_t`는 크기와 인덱스에 사용되는 부호 없는 정수 타입이다.
- TBB가 루프 반복을 **청크(chunk)** 로 분할
- 여러 태스크를 생성하고 가용 스레드에 배정
- Java의 Fork-Join과 유사한 접근법

람다의 `[=]`은 본문에서 사용하는 변수를 모두 값으로 캡처한다. 이는 스레드 안전성에 중요하다. 각 스레드가 캡처된 변수의 자체 복사본으로 작업하기 때문이다. 공유 상태를 수정해야 한다면 `[&]`(참조 캡처)를 적절한 동기화와 함께 사용해야 한다.

### 6.3 parallel_reduce 예제

**`parallel_reduce`를 사용한 배열 합산 구현**:

`blocked_range<int>(0, n)`은 TBB에 반복 공간이 인덱스 0부터 n-1까지임을 알린다. TBB가 이 범위를 하위 범위로 분할하여 스레드들에 나누어 할당하며, 람다 내부에서 `r.begin()`과 `r.end()`가 해당 하위 범위의 시작과 끝을 반환한다.

```cpp
#include <tbb/tbb.h>
using namespace tbb;

// Using parallel_reduce
int sum = parallel_reduce(
    blocked_range<int>(0, n),  // iteration space
    0,                          // initial value
    [&](const blocked_range<int>& r, int local_sum) {
        for (int i = r.begin(); i < r.end(); i++)
            local_sum += data[i];
        return local_sum;
    },
    [](int x, int y) { return x + y; }  // combine function
);
```

- 태스크 분할과 스케줄링은 **라이브러리가 자동으로 처리** 한다.
- **작업 훔치기(work-stealing)** 알고리즘으로 부하 분산을 유지한다.
- 상용 및 오픈소스 버전 모두 사용 가능 (Windows, Linux, macOS)

**OpenMP reduction과의 비교:** 둘 다 동일한 목표(병렬 배열 합산)를 달성하지만, 접근법이 다르다:
- OpenMP는 `#pragma omp parallel for reduction(+:sum)`이라는 지시어 한 줄로 표현한다.
- TBB는 `parallel_reduce(range, init, body, combine)`처럼 람다를 포함한 명시적 함수 호출로 표현한다.

OpenMP가 더 간결하고, TBB가 더 유연하다. TBB는 결합 함수를 람다로 바로 넘겨 임의의 결합 연산을 정의할 수 있다(OpenMP도 4.0부터 `declare reduction`으로 사용자 정의 reduction을 지원한다).

---

<br>

## 7. 암묵적 스레딩 기법 5가지 비교

| 기법 | 언어/플랫폼 | 접근법 | 핵심 특징 |
|------|------------|--------|-----------|
| **스레드 풀** | Java, Windows, Android | 스레드를 풀에 미리 생성 | 범용, 재사용 |
| **Fork-Join** | Java 1.7+ | 분할 정복 | 작업 훔치기 |
| **OpenMP** | C/C++/Fortran | 컴파일러 지시어 | 가장 간단한 구문 |
| **GCD** | macOS/iOS (C, Swift) | 디스패치 큐 | QoS 기반 |
| **Intel TBB** | C++ | 템플릿 라이브러리 | 캐시 인지 |

*표 4. 다섯 가지 암묵적 스레딩 기법 비교*

**공통 특성**:
- 개발자는 **태스크(병렬 작업 단위)만 식별** 한다.
- 스레드 생성/관리/스케줄링은 **라이브러리/런타임이 처리** 한다.
- 프로그램의 정확성을 향상시키고 개발 복잡도를 줄인다.

> **핵심:** 다섯 가지 기법은 각각 구별되는 특징을 가진다. 다섯 기법을 기억하는 데 도움이 되는 약어는 **T-F-O-G-I**(Thread pool, Fork-join, OpenMP, GCD, Intel TBB)이다. 다섯 가지 모두 **개발자는 태스크를 정의하고, 시스템이 스레드를 관리한다**는 핵심 아이디어를 공유한다.

---

<br>

## 8. 스레딩 이슈

### 8.1 스레딩 이슈 개요

멀티스레드 프로그래밍에서 고려해야 할 다섯 가지 핵심 이슈:

1. **fork()와 exec()의 의미론**: 멀티스레드 프로세스의 복제
2. **시그널 처리**: 멀티스레드 환경에서의 시그널 전달
3. **스레드 취소**: 실행 중인 스레드의 취소
4. **스레드 로컬 저장소 (TLS)**: 스레드별 고유 데이터
5. **스케줄러 활성화**: 커널과 스레드 라이브러리 간의 통신

이러한 이슈들은 멀티스레딩의 근본적인 긴장에서 비롯된다: 스레드는 프로세스의 자원을 공유하고(이것이 스레드를 효율적으로 만든다), 때로는 독립적인 동작이 필요하다(이것이 복잡성을 만든다). 아래의 각 이슈는 공유-독립 경계가 문제를 일으키는 구체적인 사례이다.

### 8.2 fork()와 exec()의 의미론

**문제**: 멀티스레드 프로세스에서 한 스레드가 `fork()`를 호출하면 어떻게 되는가?

**두 가지 가능한 동작**:
1. **모든 스레드를 복제**: 새 프로세스가 부모의 모든 스레드를 갖는다.
2. **호출한 스레드만 복제**: 새 프로세스는 단일 스레드이다.

```text
  Parent Process              Child Process (Option 1)
  ┌─────────────┐             ┌─────────────┐
  │ Thread 1    │   fork()    │ Thread 1'   │
  │ Thread 2 ───┼──────────→  │ Thread 2'   │  All threads duplicated
  │ Thread 3    │             │ Thread 3'   │
  └─────────────┘             └─────────────┘

  Parent Process              Child Process (Option 2)
  ┌─────────────┐             ┌─────────────┐
  │ Thread 1    │   fork()    │             │
  │ Thread 2 ───┼──────────→  │ Thread 2'   │  Only calling thread
  │ Thread 3    │             │             │      duplicated
  └─────────────┘             └─────────────┘
```

*그림 11. 멀티스레드 프로세스에서 fork()의 두 가지 복제 방식*

**선택 기준:**

| 시나리오 | fork() 동작 | 이유 |
|---------|-------------|------|
| fork() 직후 exec() 호출 | 호출 스레드만 복제 | exec()가 전체 프로세스를 교체하므로 다른 스레드 복제는 낭비 |
| fork() 후 exec() 없이 실행 | 모든 스레드 복제 | 자식 프로세스도 모든 스레드가 필요 |

*표 5. 상황에 따른 fork() 복제 방식 선택*

**exec() 호출 시**:
- 전체 프로세스를 (**모든 스레드 포함**) 새 프로그램으로 **교체** 한다.
- 따라서 fork() + exec() 패턴에서는 호출 스레드만 복제하면 충분하다.

**일부 UNIX 시스템**: 두 가지 버전의 fork()를 모두 제공한다

> **핵심:** 실제로 `fork()` 직후 `exec()`를 호출하는 것이 가장 흔한 패턴이다(2주차). 이 경우 모든 스레드를 복제하는 것은 `exec()`가 어차피 전체 주소 공간을 버리기 때문에 낭비이다. POSIX의 `fork()`는 호출 스레드만 복제하고, 일부 시스템은 모든 스레드를 복제하는 `forkall()`을 제공한다.

> **주의:** fork()가 호출 스레드만 복제할 때, 다른 스레드가 보유한 뮤텍스는 자식 프로세스에서 잠긴 채 남아있지만, 그것을 해제할 스레드가 존재하지 않는다. 이는 자식 프로세스에서 **데드락**으로 이어질 수 있으며, 이것이 fork()+exec()가 선호되는 또 다른 이유이다.

### 8.3 시그널 처리: 개념과 패턴

**시그널(Signal)**: UNIX 시스템에서 특정 이벤트가 발생했음을 프로세스에 알리는 메커니즘

**모든 시그널이 따르는 3단계 패턴**:
1. 특정 이벤트에 의해 시그널이 **생성** 된다.
2. 시그널이 프로세스에 **전달** 된다.
3. 전달된 시그널이 **처리** 된다.

**시그널 핸들러의 유형**:
1. **기본 시그널 핸들러(Default signal handler)**: 커널에 의해 실행되는 기본 핸들러
2. **사용자 정의 시그널 핸들러(User-defined signal handler)**: 프로그래머가 정의한 커스텀 핸들러

| 범주 | 동기 시그널 | 비동기 시그널 |
|------|-----------|-------------|
| **원인** | 프로세스 자신이 유발 | 외부에서 생성 |
| **전달 대상** | 해당 행동을 수행한 프로세스 | 다른 프로세스에 전달 |
| **예시** | 잘못된 메모리 접근, 0으로 나누기 | `Ctrl+C`, 타이머 만료 |

*표 6. 동기 시그널과 비동기 시그널 비교*

여기서 **동기(synchronous)** 는 시그널이 실행 중인 스레드 자신의 동작, 예를 들어 0으로 나누기 때문에 발생했다는 뜻이며, 외부 요인으로 발생한 시그널은 비동기 시그널이다.

**동기 시그널**은 스레드 자신의 행동의 결과이다. 0으로 나누거나 잘못된 메모리에 접근하는 경우가 그렇다. 스레드가 시그널을 유발했으므로 전달이 간단하다. **비동기 시그널**은 프로세스 외부에서 온다(사용자가 Ctrl+C를 누르거나, 타이머가 만료되거나, 다른 프로세스가 시그널을 보내는 경우). 멀티스레딩의 복잡성이 발생하는 곳이 바로 여기이다: *어떤* 스레드가 받아야 하는가?

### 8.4 시그널 처리: 멀티스레드 환경

**단일 스레드**: 시그널은 항상 해당 프로세스에 전달된다 (간단)

**멀티스레드**: 시그널을 어디에 전달해야 하는가?

**네 가지 옵션** (교재 p.189):
1. **시그널을 유발한 스레드**에 전달 (동기 시그널에 적합)
2. **프로세스의 모든 스레드**에 전달 (예: `Ctrl+C`)
3. **특정 스레드에만** 전달 (시그널을 차단하지 않은 스레드)
4. **전담 시그널 처리 스레드**를 지정

```c
// UNIX: deliver signal to a specific process
kill(pid_t pid, int signal);

// Pthreads: deliver signal to a specific thread
pthread_kill(pthread_t tid, int signal);
```

**POSIX**: 각 스레드가 어떤 시그널을 수락/차단할지 지정할 수 있다
- 비동기 시그널 → 시그널을 차단하지 않은 **첫 번째 스레드**에 전달
- **Windows**: 시그널 대신 **APC (Asynchronous Procedure Call)** 를 사용하며, APC는 특정 스레드에 직접 전달된다.

> **핵심:** 네 가지 시그널 전달 옵션은 (1) 유발자, (2) 모두, (3) 일부(차단하지 않은 스레드), (4) 전담 스레드 하나로 정리할 수 있다. 실무에서는 옵션 4(전담 시그널 처리 스레드)가 서버 애플리케이션에서 흔한 패턴이다. 다른 모든 스레드는 시그널을 차단하고, 지정된 한 스레드가 제어된 루프에서 시그널을 처리한다.

### 8.5 스레드 취소: 개념

**스레드 취소(Thread Cancellation)**: 스레드가 **완료되기 전에** 종료시키는 것

**사용 예시**:
- 여러 스레드가 DB를 검색 → 하나가 결과를 찾으면 **나머지 스레드를 취소**
- 웹 브라우저에서 중지 버튼 누르기 → 이미지 로딩 스레드를 **모두 취소**

취소 대상 스레드를 **대상 스레드(target thread)** 라 한다.

**두 가지 취소 접근법**:

| 접근법 | 설명 | 안전성 |
|--------|------|--------|
| **비동기 취소(Asynchronous cancellation)** | 즉시 종료 | 위험 |
| **지연 취소(Deferred cancellation)** | 취소 지점에서 종료 | 안전 |

*표 7. 두 가지 스레드 취소 방식*

### 8.6 비동기 취소 vs 지연 취소

**비동기 취소의 문제점**:
- 자원이 할당된 상태에서 즉시 종료 → **자원 누수(resource leak)**
- 공유 데이터 업데이트 중 취소 → **데이터 불일치**
- OS가 시스템 자원은 회수하지만 **모든 자원을 회수할 수는 없다**
- Pthreads 문서에서 **사용을 권장하지 않는다**

**지연 취소**:
- 스레드에 취소 요청만 보낸다.
- 대상 스레드가 **취소 지점(cancellation point)** 에 도달할 때만 실제 종료
- 안전한 자원 정리가 가능하다.

```mermaid
flowchart LR
    subgraph async["비동기"]
        a1["취소"] --> a2["즉시 종료!<br/>(자원 정리 없음)"]
    end
    subgraph deferred["지연"]
        d1["취소"] --> d2["계속 실행"]
        d2 --> d3["취소 지점"]
        d3 --> d4["정리 후 종료"]
    end
```

*그림 12. 비동기 취소와 지연 취소의 진행 흐름*

> **참고:** **비유.** 비동기 취소는 컴퓨터의 전원 플러그를 뽑는 것과 같다. 빠르지만 데이터 손상과 자원 누수의 위험이 있다. 지연 취소는 "종료" 버튼을 클릭하는 것과 같다. 시스템이 중요한 작업을 마치고, 상태를 저장하고, 자원을 해제한 뒤 깔끔하게 종료한다.

### 8.7 스레드 취소: Pthreads API

**Pthreads의 세 가지 취소 모드**:

| 모드 | 상태 | 유형 |
|------|------|------|
| **Off** | 비활성 | - |
| **Deferred** (기본값) | 활성 | 지연 |
| **Asynchronous** | 활성 | 비동기 |

*표 8. Pthreads의 세 가지 취소 모드*

```c
pthread_t tid;

/* create the thread */
pthread_create(&tid, 0, worker, NULL);

/* cancel the thread */
pthread_cancel(tid);

/* wait for the thread to terminate */
pthread_join(tid, NULL);
```

- `pthread_cancel(tid)`: 취소 **요청**만 보내며, 즉시 종료시키지 않는다.
- 실제 취소는 대상 스레드의 취소 모드에 의해 결정된다.
- 취소가 **비활성**이면 요청은 **보류(pending)** 상태로 남는다.

`pthread_cancel()`은 **요청**이지 명령이 아니다. 대상 스레드가 요청을 언제 이행할지(또는 이행할지 여부)를 결정한다. 이는 시그널을 보내 대개 프로세스를 즉시 종료시키는 `kill()`과 근본적으로 다르다. 지연 모델은 대상 스레드에게 자신의 종료에 대한 제어권을 준다.

### 8.8 취소 지점과 정리 핸들러

**취소 지점(Cancellation Point)**:
- 지연 취소에서 스레드가 취소될 수 있는 지점이다.
- POSIX/표준 C 라이브러리의 대부분의 **블로킹 시스템 콜**이 취소 지점이다.
  - 예시: `read()`, `write()`, `sleep()`, `pthread_join()` 등
- 전체 목록은 `man pthreads`로 확인할 수 있다.

```c
while (1) {
    /* do some work for a while */
    ...

    /* check if there is a cancellation request */
    pthread_testcancel();
}
```

**`pthread_testcancel()`**:
- 명시적으로 취소 지점을 생성한다.
- 보류 중인 취소 요청이 있으면 → 스레드 종료
- 없으면 → 정상 반환, 실행 계속

**정리 핸들러(Cleanup Handler)**: 스레드가 취소될 때 자원(메모리, 파일, 락 등)을 안전하게 해제하는 함수

블로킹 시스템 콜을 하지 않는 장시간 실행 워커 스레드는 주기적으로 `pthread_testcancel()`을 호출해야 한다. 이것이 없으면 취소 지점이 없어서 지연 취소 요청이 영원히 보류 상태로 남는다. 그러면 스레드가 취소 요청을 무시하는 것처럼 보인다.

### 8.9 스레드 취소: Java

Java는 **Pthreads의 지연 취소와 유사한** 정책을 사용한다:

```java
Thread worker;
...

/* set the interruption status of the thread */
worker.interrupt();
```

`interrupt()`: 대상 스레드의 **인터럽트 상태를 true로** 설정한다

```java
while (!Thread.currentThread().isInterrupted()) {
    // ... do work ...
}
```

**`isInterrupted()`**: 스레드의 인터럽트 상태를 boolean으로 반환한다

**Pthreads와의 비교**:

| | Pthreads | Java |
|--|---------|------|
| 취소 요청 | `pthread_cancel(tid)` | `worker.interrupt()` |
| 상태 확인 | `pthread_testcancel()` | `isInterrupted()` |
| 자동 취소 지점 | 블로킹 시스템 콜 | 블로킹 메서드 (sleep, wait, join) |

*표 9. Pthreads와 Java의 스레드 취소 비교*

Linux에서 Pthreads 취소는 내부적으로 **시그널**을 사용하여 구현된다.

Java의 접근법은 Pthreads보다 더 안전하다: `interrupt()`는 boolean 플래그만 설정한다. 스레드가 명시적으로 `isInterrupted()`를 확인하거나, `InterruptedException`을 던지는 블로킹 메서드에 있어야 한다. 이로 인해 안전하지 않은 지점에서 스레드를 실수로 종료시키는 것이 불가능하다.

### 8.10 스레드 로컬 저장소 (TLS)

**TLS (Thread-Local Storage)**: 각 스레드가 데이터의 자신만의 **복사본을 유지** 하는 메커니즘

**필요성**
- 스레드는 근본적으로 프로세스 데이터를 **공유** 한다.
- 그러나 때로는 스레드가 **자신만의 고유한 데이터**가 필요하다.
- 예시: 트랜잭션 처리 시스템에서 각 스레드에 **고유한 트랜잭션 ID**를 배정

**TLS vs 지역 변수**:

| | 지역 변수 | TLS |
|--|----------|-----|
| 수명 | 함수 호출 중에만 | **스레드의 전체 수명 동안** |
| 가시성 | 함수 범위 내 | 모든 함수에서 접근 가능 |
| 유사성 | 스택에 할당 | **정적 데이터**와 유사 (단, 스레드별로 고유) |

*표 10. 지역 변수와 TLS 비교*

TLS는 각 스레드가 사무실에 자기만의 사물함을 갖는 것과 같다. 모든 사람이 같은 개방형 업무 공간(공유 데이터)을 사용하지만, 각자 근무 기간(스레드 수명) 동안 유지되는 개인 사물함(TLS)을 가지고 있으며 본인만 접근할 수 있다. 지역 변수는 회의 중에 사용하는 포스트잇에 가까우며, 회의가 끝나면 버려진다.

### 8.11 TLS: 언어별 구현

**언어/컴파일러별 TLS 지원**:

```c
// GCC: __thread keyword
static __thread int threadID;

// C11 standard: _Thread_local keyword
_Thread_local int var = 0;
```

```java
// Java: ThreadLocal<T> class
ThreadLocal<Integer> value =
    ThreadLocal.withInitial(() -> 0);

value.set(42);           // set value for the current thread
int v = value.get();     // get the current thread's value
```

```csharp
// C#: [ThreadStatic] attribute
[ThreadStatic]
static int threadLocalVar;
```

**특히 스레드 풀 환경에서 유용**: 스레드 생성을 개발자가 직접 제어하지 않더라도 각 워커 스레드가 고유한 상태를 유지할 수 있다
- Pthreads: `pthread_key_t` 타입을 사용하여 TLS 키를 생성/조회/삭제한다.

> **[시스템프로그래밍]** TLS는 플랫폼에 따라 내부적으로 다르게 구현된다. Linux/x86-64에서 TLS 데이터는 `fs` 세그먼트 레지스터를 통해 접근되며, 이 레지스터는 각 스레드 자신의 TLS 블록을 가리킨다. 따라서 TLS 접근은 일반 전역 변수 접근과 거의 같은 속도이며, 락이나 해시 테이블 조회가 관여하지 않는다.

### 8.12 스케줄러 활성화: LWP와 업콜

**문제**: 다대다(Many-to-Many) / 두 수준(Two-Level) 모델에서 커널과 스레드 라이브러리 간의 **통신**이 필요하다

**LWP (Lightweight Process)**:
- 사용자 스레드와 커널 스레드 사이의 **중간 자료 구조**
- 사용자 수준 스레드 라이브러리에게 **가상 프로세서**로 보인다.
- 각 LWP는 **하나의 커널 스레드에 부착** 된다.

LWP(경량 프로세스)는 사용자 스레드와 커널 스레드 사이에 있는 OS 관리 실행 슬롯이다. 커널 스케줄러가 인식하는 슬롯으로 생각하면 된다. 사용자 수준 스레드 라이브러리가 사용자 스레드를 가용한 LWP 슬롯에 할당하고, 각 슬롯은 실제 커널 스레드에 의해 뒷받침된다.

![그림 13. 경량 프로세스(LWP)](../../images/Week05_Figure-4-20.png)

*그림 13. 경량 프로세스(LWP)*

**LWP 수**: 단일 프로세서에서 실행되는 CPU 바운드 애플리케이션은 LWP 1개로 충분하고, I/O 집약적 애플리케이션은 대개 동시 블로킹 I/O 연산 수만큼 필요하다.

4주차에서는 다대다 모델과 두 수준 모델, 그리고 업콜을 소개했다. 여기서는 그 모델들이 실제로 동작하는 맥락에서 LWP를 본다. LWP는 커널과 사용자 수준 스레드 라이브러리 간의 통신 채널이다. 커널이 스레드 라이브러리에 이벤트(스레드 블로킹 등)를 알려야 할 때 LWP를 통해 수행한다.

### 8.13 스케줄러 활성화: 업콜 메커니즘

**업콜(Upcall)**: 커널에서 사용자 수준 스레드 라이브러리로의 **이벤트 알림**

**작업 흐름** (스레드가 블로킹될 때):

```text
1. Thread A blocks on an I/O request
   ┌───────────────────────────────────┐
   │ Kernel: "Thread A is blocking"    │ ──→ Upcall
   └───────────────────────────────────┘

2. Kernel allocates a new virtual processor (LWP)

3. Thread library executes the upcall handler:
   - Saves the state of the blocking thread
   - Schedules another eligible thread on the new LWP

4. When the blocking event completes:
   ┌───────────────────────────────────┐
   │ Kernel: "Thread A is ready"       │ ──→ Upcall
   └───────────────────────────────────┘

5. Thread library transitions Thread A back to runnable state
```

*그림 14. 스레드가 블로킹될 때의 업콜 처리 흐름*

> **참고:** **업콜과 시스템 콜.** 시스템 콜은 I/O 수행처럼 사용자가 커널에 서비스를 요청하는 **하향** 요청(사용자 → 커널)이다. 업콜은 스레드가 방금 블로킹되었음을 커널이 사용자 스레드 라이브러리에 알리는 **상향** 알림(커널 → 사용자 스레드 라이브러리)이다. 이 양방향 통신이 다대다 모델을 작동하게 한다. 업콜이 없으면 스레드 라이브러리는 사용자 스레드가 커널에서 블로킹되었는지 알 수 없고, 그 자리에 다른 스레드를 스케줄링할 수 없다.

스케줄러 활성화는 주로 다대다 모델과 관련된다. 대부분의 현대 시스템은 일대일 모델을 사용하므로(Linux, Windows), 스케줄러 활성화는 실무에서 덜 자주 접하게 된다. 그러나 하이브리드 스레딩 모델의 작동 방식을 이해하는 데 이 개념은 여전히 중요하다.

---

<br>

## 9. 운영체제 사례

### 9.1 Windows 스레드: 개요

**Windows 스레드 구현**:
- **일대일(One-to-One) 모델** 사용 (각 사용자 수준 스레드 → 커널 스레드)
- Windows API의 `CreateThread()`로 스레드를 생성한다.

**스레드의 일반적 구성요소** (스레드의 **컨텍스트**):
- 스레드 ID (고유 식별자), 레지스터 집합 (프로세서 상태), 프로그램 카운터
- **사용자 스택** (사용자 모드용) + **커널 스택** (커널 모드용)
- 프라이빗 저장 영역 (런타임 라이브러리, DLL이 사용)

**세 가지 핵심 자료 구조** (Figure 4.21):

| 구조 | 위치 | 주요 내용 |
|------|------|-----------|
| **ETHREAD** | 커널 공간 | 스레드 시작 주소, 부모 프로세스 포인터, KTHREAD 포인터 |
| **KTHREAD** | 커널 공간 | 스케줄링/동기화 정보, 커널 스택, TEB 포인터 |
| **TEB** | 사용자 공간 | 스레드 ID, 사용자 모드 스택, TLS 배열 |

*표 11. Windows 스레드의 세 가지 핵심 자료 구조*

ETHREAD는 Executive Thread, KTHREAD는 Kernel Thread, TEB는 Thread Environment Block의 약자이다. 이름은 Windows의 계층화된 커널 아키텍처를 따른다. Executive 계층(ETHREAD)은 상위 수준 스레드 관리를 담당하고, Kernel 계층(KTHREAD)은 스케줄링을 담당하며, TEB는 사용자 공간에서 접근 가능한 정보를 제공한다.

### 9.2 Windows 스레드: 자료 구조

![그림 15. Windows 스레드 자료 구조](../../images/Week05_Figure-4-21.png)

*그림 15. Windows 스레드 자료 구조*

- ETHREAD, KTHREAD → **커널만 접근 가능** (커널 공간)
- TEB → **사용자 모드에서 접근 가능** (사용자 공간)
- 연결: ETHREAD → KTHREAD → TEB

```mermaid
flowchart LR
    subgraph ks["커널 공간"]
        et["ETHREAD<br/>시작 주소<br/>프로세스 포인터"] --> kt["KTHREAD<br/>스케줄링<br/>커널 스택"]
    end
    subgraph us["사용자 공간"]
        teb["TEB<br/>스레드 ID<br/>사용자 스택<br/>TLS 배열"]
    end
    kt --> teb
```

*그림 16. ETHREAD, KTHREAD, TEB의 연결 구조*

> **핵심:** ETHREAD → KTHREAD → TEB가 Windows 스레드 자료 구조의 핵심 연결 고리이다. ETHREAD와 KTHREAD는 커널 공간에(보호됨), TEB는 사용자 공간에(애플리케이션 접근 가능) 있다. TEB의 TLS 배열은 Windows가 OS 수준에서 스레드 로컬 저장소를 구현하는 방법이다.

### 9.3 Linux 스레드: 태스크 개념

**Linux의 독특한 접근법**:
- 프로세스와 스레드를 **구분하지 않는다**
- 모든 실행 흐름을 **태스크(task)** 라 부른다.
- 각 태스크는 자신만의 고유한 **struct task_struct**를 갖는다.

`task_struct`는 데이터를 직접 저장하지 않고 다른 자료 구조에 대한 **포인터**를 포함한다.

```mermaid
graph LR
    ts["task_struct<br/>pid, state, priority, ..."] -->|"*files"| f["열린 파일 테이블"]
    ts -->|"*signal"| sg["시그널 처리 정보"]
    ts -->|"*mm"| mm["메모리 디스크립터"]
    ts -->|"*fs"| fs["파일시스템 정보"]
```

*그림 17. task_struct가 포인터로 가리키는 자료 구조*

> **핵심:** Linux의 설계는 우아할 정도로 단순하다. 프로세스와 스레드는 모두 `task_struct`일 뿐이다. 둘의 차이는 **얼마나 공유하는가**이다. 새 프로세스(`fork()`)는 모든 것의 자체 복사본을 갖는다. 새 스레드(`clone()` + 공유 플래그)는 부모의 자료 구조에 대한 포인터를 공유한다. 이 통합 모델은 프로세스와 스레드 관리를 위한 별도의 코드 경로를 유지할 필요를 없앤다.

### 9.4 Linux: clone() 시스템 콜

**`clone()`**: Linux에서 태스크를 생성하는 시스템 콜
- **플래그**가 부모와 자식 간의 **공유 수준**을 결정한다.

**사용 패턴**:

```text
fork() = clone(no flags)
  → Nothing shared (complete copy)

thread = clone(CLONE_VM | CLONE_FS | CLONE_FILES | CLONE_SIGHAND)
  → Almost everything shared (= thread creation)
```

![그림 18. clone() 플래그](../../images/Week05_Figure-4-22.png)

*그림 18. clone() 플래그*

주요 clone 플래그:

| 플래그 | 공유 대상 |
|--------|----------|
| `CLONE_VM` | 가상 메모리 (주소 공간) |
| `CLONE_FS` | 파일시스템 정보 (루트 디렉토리, 현재 디렉토리) |
| `CLONE_FILES` | 열린 파일 디스크립터 |
| `CLONE_SIGHAND` | 시그널 핸들러 |

*표 12. 주요 clone() 플래그와 공유 대상*

Linux에서 `pthread_create()`가 호출되면 내부적으로 모든 공유 플래그가 설정된 `clone()`을 호출한다. 이것이 Linux에서 Pthreads가 주소 공간, 파일 디스크립터, 시그널 핸들러를 공유하는 스레드를 생성하는 이유이며, 모두 `clone()` 플래그에 의해 제어된다.

### 9.5 Linux: fork()와 clone() 비교

**fork() 호출 시**: 새 태스크 + 부모의 모든 자료 구조를 **복사**

**clone() 호출 시 (공유 플래그 포함)**: 새 태스크 + 포인터를 통해 부모의 자료 구조를 **공유**

```mermaid
graph TD
    subgraph fk["fork(): 공유 없음 (서로 다른 복사본)"]
        p1["부모 task_struct"] -->|"*mm"| a1["A"]
        p1 -->|"*files"| b1["B"]
        c1["자식 task_struct"] -->|"*mm"| a2["A'"]
        c1 -->|"*files"| b2["B'"]
    end
    subgraph cl["clone(): 공유 플래그 있음 (같은 자료 구조를 공유)"]
        p2["부모 task_struct"] -->|"*mm, *files"| sh["공유됨"]
        c2["자식 task_struct"] -->|"*mm, *files"| sh
    end
```

*그림 19. fork()와 clone()의 자료 구조 공유 비교*

**clone()의 확장(컨테이너)**: 특정 플래그로 네임스페이스를 격리하면 컨테이너(Docker, LXC)를 생성할 수 있다(교재 18장).

> **[시스템프로그래밍]** 시스템 프로그래밍에서 프로세스는 `fork()` 같은 시스템 콜로 생성하는데, Linux에서는 이 시스템 콜들의 바탕에 `clone()`이 있다. `clone()`은 다음의 기본 빌딩 블록이다:
> - **스레드**: 모든 것을 공유 (`CLONE_VM | CLONE_FILES | ...`)
> - **프로세스**: 아무것도 공유하지 않음 (일반 `fork()`)
> - **컨테이너**: 선택적 공유 + 네임스페이스 격리 (`CLONE_NEWNS`, `CLONE_NEWPID` 등)
>
> 프로세스의 완전 격리, 스레드의 완전 공유, 컨테이너의 선택적 격리는 모두 같은 시스템 콜로 제어된다. 이는 Linux의 우아한 설계 결정 중 하나이다.

---

<br>

## 10. 실습: OpenMP 병렬 프로그래밍

### 10.1 실습: OpenMP 행렬 곱셈 병렬화

```c
#include <omp.h>
#include <stdio.h>
#include <stdlib.h>
#include <time.h>
#define N 1000

double A[N][N], B[N][N], C[N][N];

void multiply_parallel(int num_threads) {
    omp_set_num_threads(num_threads);
    double start = omp_get_wtime();

    /* collapse(2): merge the i and j loops into one parallel iteration space */
    #pragma omp parallel for collapse(2)
    for (int i = 0; i < N; i++)
        for (int j = 0; j < N; j++) {
            C[i][j] = 0.0;
            for (int k = 0; k < N; k++)
                C[i][j] += A[i][k] * B[k][j];
        }

    double end = omp_get_wtime();
    printf("Threads: %d, Time: %.3f sec\n",
           num_threads, end - start);
}
```

컴파일: `gcc -fopenmp matrix_mul.c -o matrix_mul`

**`collapse(2)`** 는 바깥 두 루프(`i`와 `j`)를 N*N = 1,000,000회 반복의 단일 반복 공간으로 합친 뒤 스레드 간에 분배한다. `collapse` 없이는 가장 바깥 루프(`i`)만 병렬화되어 1,000회 반복만 분배된다. 분배할 반복이 많을수록 스레드 간 작업량을 더 고르게 나눌 수 있어 일반적으로 부하 분산이 개선된다.

가장 안쪽 `k` 루프는 `C[i][j]`가 합계를 누적하므로 병렬화되지 **않는다**. 병렬화하려면 reduction이 필요하다. 바깥 루프들은 독립적이므로(서로 다른 `(i,j)` 쌍이 서로 다른 `C[i][j]` 원소에 쓴다) 동기화 없이도 안전하게 병렬화할 수 있다.

### 10.2 실습: 스레드 수별 성능 비교

```c
int main() {
    srand(time(NULL));
    for (int i = 0; i < N; i++)
        for (int j = 0; j < N; j++) {
            A[i][j] = (double)rand() / RAND_MAX;
            B[i][j] = (double)rand() / RAND_MAX;
        }

    multiply_parallel(1);
    multiply_parallel(2);
    multiply_parallel(4);
    multiply_parallel(8);
    return 0;
}
```

**실험에서 관찰할 사항**:
- 스레드 수가 증가함에 따른 실행 시간 변화
- 암달의 법칙과 실제 속도 향상의 비교
- 코어 수보다 많은 스레드를 생성할 때의 성능 영향
- 캐시 효과와 메모리 대역폭 병목

> **[컴퓨터구조]** 행렬 곱셈은 이론적 속도 향상과 실제 속도 향상 간의 격차를 관찰하는 고전적 벤치마크이다. 순수 병렬 워크로드(암달의 법칙에서 직렬 비율 S ≈ 0)라 해도 선형 속도 향상을 볼 수 없는 이유:
> 1. **메모리 대역폭**: 모든 스레드가 같은 메모리 버스를 놓고 경쟁한다.
> 2. **캐시 효과**: `B[k][j]` 접근 패턴의 공간 지역성이 나쁘다(행 우선 배열에서 열 우선 접근).
> 3. **스레드 오버헤드**: 스레드 생성과 동기화에는 비용이 든다.
>
> 물리적 코어 수보다 많은 스레드를 생성하면 문맥 교환 오버헤드로 인해 성능이 오히려 **저하** 될 수 있다.

### 10.3 실습: OpenMP reduction 실습

```c
#include <omp.h>
#include <stdio.h>
#include <stdlib.h>
#define SIZE 10000000

int main() {
    double *arr = malloc(SIZE * sizeof(double));
    double sum = 0.0;

    // Initialize array
    for (int i = 0; i < SIZE; i++)
        arr[i] = 1.0 / (i + 1);

    // Sequential execution
    double start = omp_get_wtime();
    for (int i = 0; i < SIZE; i++)
        sum += arr[i];
    printf("Sequential sum: %.6f, Time: %.4f sec\n",
           sum, omp_get_wtime() - start);

    // Parallel execution (reduction)
    sum = 0.0;
    start = omp_get_wtime();
    #pragma omp parallel for reduction(+:sum)
    for (int i = 0; i < SIZE; i++)
        sum += arr[i];
    printf("Parallel   sum: %.6f, Time: %.4f sec\n",
           sum, omp_get_wtime() - start);

    free(arr);
    return 0;
}
```

이 실습은 조화급수의 부분합을 계산한다: 1/1 + 1/2 + 1/3 + ... + 1/10000000. 순차 버전과 병렬 버전 모두 **같은 결과**를 생성해야 한다(또는 매우 근사한 값을 생성한다. 부동소수점 덧셈은 결합법칙을 완벽하게 만족하지 않으므로 연산 순서에 따라 미세한 차이가 발생할 수 있다). 핵심 관찰 포인트는 **시간 차이**이다. 멀티코어 머신에서 병렬 버전이 상당히 빨라야 한다.

4주차 실습에서는 배열을 Pthreads로 수동 분할하고, 경쟁 조건을 피하기 위해 `partial_sum[]` 배열을 사용했다. 여기서는 OpenMP의 `reduction` 절이 이 모든 것을 하나의 지시어로 자동 처리한다. 이것이 암묵적 스레딩의 힘이다. Pthreads 코드로 약 50줄이 걸렸던 같은 병렬화가 OpenMP로는 1줄이면 된다.

---

<br>

## 요약

| 개념 | 핵심 요약 |
|:-----|:-----|
| 암묵적 스레딩 | 스레드 관리를 컴파일러와 런타임에 위임하고, 개발자는 병렬 태스크만 식별한다. |
| 스레드 풀 | 스레드를 미리 생성하여 재사용하며, 속도, 자원 제한, 실행과 생성의 분리라는 세 가지 장점이 있다. |
| Fork-Join | 분할 정복 방식의 병렬처리이며, 작업 훔치기로 부하를 분산한다. |
| OpenMP | 컴파일러 지시어(`#pragma omp`)를 쓰는 C, C++, Fortran용 API로, 구문이 가장 간단하다. |
| GCD | Apple의 디스패치 큐 시스템으로, QoS를 기준으로 태스크를 스케줄링한다. |
| Intel TBB | C++ 템플릿 라이브러리이며, 캐시를 인지하는 태스크 스케줄러를 제공한다. |
| 멀티스레드에서의 fork()/exec() | fork()는 모든 스레드를 복제하거나 호출 스레드만 복제할 수 있고, exec()는 전체 프로세스를 교체한다. |
| 시그널 처리 | 멀티스레드 환경에는 네 가지 전달 옵션이 있으며, 각 스레드는 시그널을 차단하거나 수락할 수 있다. |
| 스레드 취소 | 지연 취소는 취소 지점에서 종료하므로 안전하고, 비동기 취소는 즉시 종료하므로 위험하다. |
| TLS | 스레드별 고유 데이터로, 스레드 수명 동안 유지되며 모든 함수에서 접근할 수 있다. |
| 스케줄러 활성화 | LWP를 가상 프로세서로 제공하고, 업콜로 커널이 사용자 스레드 라이브러리에 이벤트를 알린다. |
| Windows 스레드 | 일대일 모델을 쓰며, ETHREAD → KTHREAD → TEB로 이어지는 자료 구조를 가진다. |
| Linux 스레드 | 프로세스와 스레드를 구분하지 않고 모두 태스크로 다루며, clone() 플래그가 공유 수준을 정한다. |
| 교재 범위 | 이 단원은 교재 4장의 4.5~4.7절을 다룬다. |

---

<br>

## 점검 문제

1. 암묵적 스레딩이란 무엇이며 왜 필요하게 되었는가? 이 단원에서 다룬 다섯 가지 기법을 나열하라.

   <details>
   <summary>정답</summary>

   **암묵적 스레딩**은 스레드 생성과 관리를 프로그래머가 아닌 컴파일러와 런타임 라이브러리에 위임하는 방식이다. 멀티코어가 확산되고 수동 스레딩의 복잡도가 커지면서 필요해졌다. 다섯 기법은 ① **스레드 풀**, ② **Fork-Join**, ③ **OpenMP**, ④ **Grand Central Dispatch (GCD)**, ⑤ **Intel TBB**이다.

   </details>

2. 스레드 풀의 세 가지 장점을 설명하라. 스레드 풀은 요청마다 새 스레드를 생성하는 것과 어떻게 다른가?

   <details>
   <summary>정답</summary>

   ① 요청마다 드는 스레드 생성과 소멸 비용을 없앤다(속도). ② 활성 스레드 수에 상한을 두어 부하가 급증할 때 자원 고갈을 막는다(자원 제한). ③ 수행할 태스크(요청 처리)와 스레드 생성 및 관리 메커니즘을 분리한다(실행과 생성의 분리). 요청마다 스레드를 생성하면 트래픽이 폭주할 때 OS 자원이 고갈될 위험이 있지만, 풀은 고정된 워커 집합을 태스크 큐로 재사용한다.

   </details>

3. Fork-Join 모델에서 작업 훔치기(Work Stealing)란 무엇이며, 왜 성능에 중요한가?

   <details>
   <summary>정답</summary>

   자신의 큐를 비운 워커가 다른 바쁜 워커의 양방향 큐(deque)에서, 소유 스레드가 작업하는 쪽의 반대쪽 끝에서 **작업을 훔쳐 와** 실행하는 기법이다. 작업이 워커 간에 불균등하게 분포해도 모든 코어가 계속 일하게 만들므로, 부하가 불균형할 때도 처리량과 확장성이 유지된다.

   </details>

4. `reduction`을 사용하여 배열 합산을 병렬화하는 간단한 OpenMP 프로그램을 작성하라. `reduction` 절 없이는 어떻게 되는가?

   <details>
   <summary>정답</summary>

   ```c
   int sum = 0;
   #pragma omp parallel for reduction(+:sum)
   for (int i = 0; i < N; i++)
       sum += arr[i];
   ```
   `reduction`이 없으면 여러 스레드가 공유 `sum`에 동시에 쓰기 때문에 경쟁 조건이 발생하고, 결과가 비결정적이며 대개 틀린다. `reduction(+:sum)`은 스레드별 부분합을 만든 뒤 마지막에 안전하게 합친다.

   </details>

5. 멀티스레드 프로세스가 `fork()`를 호출할 때, 모든 스레드를 복제해야 하는가 아니면 호출 스레드만 복제해야 하는가? 두 경우 모두에 대한 근거를 설명하라.

   <details>
   <summary>정답</summary>

   POSIX의 `fork()`는 **호출 스레드만 복제** 한다. `fork()` 직후 `exec()`를 호출하면 `exec()`가 전체 프로세스를 교체하므로, 다른 스레드까지 복제하는 것은 낭비이고 호출 스레드만 복제하면 충분하다. 다만 호출 스레드만 복제하면 고아 락(orphaned lock) 위험이 있다. 다른 스레드가 `fork()` 시점에 뮤텍스를 쥐고 있었다면, 자식은 잠긴 뮤텍스를 상속하지만 그것을 풀 스레드가 자식에 없다. 그래서 안전한 패턴은 `fork()` 직후 `exec()`로 새 이미지를 적재하는 것이다. 모든 스레드 복제는 자식이 `exec()` 없이 계속 실행하면서 전체 스레드가 필요한 드문 경우에만 유용하며, 이때도 `fork()` 전후로 모든 락을 신중히 관리해야 한다.

   </details>

6. 멀티스레드 환경에서 시그널을 전달하는 네 가지 옵션은 무엇인가?

   <details>
   <summary>정답</summary>

   ① 시그널이 적용되는 스레드에만 전달한다(SIGSEGV 같은 동기 시그널). ② 프로세스 내 모든 스레드에 전달한다. ③ 프로세스 내 일부 스레드에만 전달한다. ④ 프로세스의 시그널을 모두 받는 전담 시그널 처리 스레드를 지정한다.

   </details>

7. 비동기 취소와 지연 취소를 비교하라. Pthreads가 지연 취소를 기본으로 하는 이유는 무엇인가?

   <details>
   <summary>정답</summary>

   **비동기 취소**는 대상 스레드를 즉시 종료한다. 락을 쥔 채로 끝나 자원이 해제되지 못할 수 있으므로 위험하다. **지연 취소**는 스레드가 정의된 취소 지점(`pthread_testcancel` 등)에 도달했을 때만 종료하므로, 자원을 깔끔하게 해제할 기회가 있다. Pthreads는 **안전** 때문에 지연 취소를 기본값으로 한다.

   </details>

8. 스레드 로컬 저장소(TLS)란 무엇이며 지역 변수와 어떻게 다른가?

   <details>
   <summary>정답</summary>

   **TLS**는 스레드별 전역 변수와 같다. 함수 호출 경계를 넘어 스레드 수명 동안 유지되며, 스레드마다 독립적인 복사본을 본다. 지역 변수는 스택에 있고 함수가 끝나면 사라지며, 재귀 호출마다 새로 생긴다. C에서는 `__thread`(GCC), `_Thread_local`(C11)로 TLS를 선언하거나 Pthreads API(`pthread_key_create`)로 만든다.

   </details>

9. Windows의 세 가지 스레드 자료 구조(ETHREAD, KTHREAD, TEB)와 각각의 위치를 설명하라.

    <details>
    <summary>정답</summary>

    **ETHREAD**는 소유 프로세스 포인터 등 상위 Executive 정보를 **커널 공간**에 저장한다. **KTHREAD**는 상태, 우선순위, 커널 스택 등 스케줄링과 동기화 정보를 **커널 공간**에 저장한다. **TEB**는 TLS, 예외 목록, 마지막 오류 등 사용자 모드에서 접근 가능한 스레드별 정보를 **사용자 공간**에 둔다.

    </details>

10. Linux의 `clone()` 시스템 콜은 프로세스와 스레드 생성을 어떻게 통합하는가? 공유 플래그는 무엇을 제어하는가?

    <details>
    <summary>정답</summary>

    `clone()`은 `fork()`와 `pthread_create()`를 모두 구현하는 단일 시스템 콜이며, 자식이 부모와 **공유**하는 자원을 플래그로 제어한다. 주요 플래그는 `CLONE_VM`(주소 공간), `CLONE_FS`(파일시스템 정보), `CLONE_FILES`(파일 디스크립터 테이블), `CLONE_SIGHAND`(시그널 핸들러), `CLONE_THREAD`(같은 스레드 그룹)이다. 공유 플래그를 모두 켜면 `pthread_create()`에 가깝고, 모두 끄면 `fork()`에 가깝다.

    </details>
