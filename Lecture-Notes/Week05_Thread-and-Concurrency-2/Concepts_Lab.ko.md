# 5주차 실습 — 암묵적 스레딩과 스레딩 이슈

[레포지토리 안내](../../README.ko.md) | [English](Concepts_Lab.md) | [한국어](Concepts_Lab.ko.md)

> **최종 수정일:** 2026-11-27

> **학습 목표:**
> 1. 태스크 큐와 미리 생성된 워커 스레드를 사용하여 스레드 풀을 구현할 수 있다
> 2. OpenMP 컴파일러 지시어를 사용하여 루프를 자동 병렬화할 수 있다
> 3. 다중 스레드 프로그램에서 fork()가 호출 스레드만 복제하는 이유를 설명할 수 있다
> 4. 스레드 로컬 저장소(TLS)를 사용하여 전역 상태의 경쟁 조건을 방지할 수 있다

---

## 목차

- [1. 실습 개요](#1-실습-개요)
- [2. 실습 1: 스레드 풀](#2-실습-1-스레드-풀)
- [3. 실습 2: OpenMP 병렬화](#3-실습-2-openmp-병렬화)
- [4. 실습 3: 다중 스레드 프로그램에서의 fork()](#4-실습-3-다중-스레드-프로그램에서의-fork)
- [5. 실습 4: 스레드 로컬 저장소 (TLS)](#5-실습-4-스레드-로컬-저장소-tls)
- [요약](#요약)
- [점검 문제](#점검-문제)

---

<br>

## 1. 실습 개요

- **목표**: 암묵적 스레딩 기법을 실습하고 일반적인 스레딩 이슈를 이해한다.
- **주제**: 스레드 풀(Thread Pool), OpenMP, 스레드와 `fork()`, 스레드 로컬 저장소(TLS)

네 실습은 교재 4.5절의 암묵적 스레딩과 4.6절의 스레딩 이슈로 나뉜다.

```mermaid
graph TD
    IT["암묵적 스레딩<br/>(교재 4.5절)"] --> TP["스레드 풀<br/>미리 생성된 워커"]
    IT --> OMP["OpenMP<br/>컴파일러 지시어"]
    TI["스레딩 이슈<br/>(교재 4.6절)"] --> FK["fork() + 스레드<br/>호출자만 복사됨"]
    TI --> TLS["TLS<br/>스레드별 전역 변수"]
    style IT fill:#c8e6c9
    style TI fill:#bbdefb
    style TP fill:#c8e6c9
    style OMP fill:#c8e6c9
    style FK fill:#ffcdd2
    style TLS fill:#fff3e0
```

*그림 1. 암묵적 스레딩과 스레딩 이슈로 나눈 실습 주제*

실습은 다음 순서로 진행한다.

```mermaid
graph LR
    L1["실습 1<br/>스레드 풀"] --> L2["실습 2<br/>OpenMP"]
    L2 --> L3["실습 3<br/>fork() + 스레드"]
    L3 --> L4["실습 4<br/>TLS"]
    style L1 fill:#c8e6c9
    style L2 fill:#bbdefb
    style L3 fill:#ffcdd2
    style L4 fill:#fff3e0
```

*그림 2. 네 실습의 진행 순서*

**전체 빌드**:

```bash
gcc -Wall -pthread -o lab1_thread_pool   lab1_thread_pool.c
gcc -Wall -fopenmp -o lab2_openmp_parallel lab2_openmp_parallel.c
gcc -Wall -pthread -o lab3_fork_threads  lab3_fork_threads.c
gcc -Wall -pthread -o lab4_tls           lab4_tls.c
```

> **참고:** 실습 1, 3, 4는 POSIX 스레드를 위해 `-pthread`를 사용한다. 실습 2는 OpenMP 컴파일러 지시어를 활성화하기 위해 `-fopenmp`를 사용한다. macOS에서는 `brew install libomp`를 설치하고 기본 `clang` 대신 `gcc-13`(또는 이후 버전)을 사용해야 할 수 있다.

---

<br>

## 2. 실습 1: 스레드 풀

**목표**: 미리 생성된 워커 스레드로 태스크 큐를 구현한다 (교재 4.5.1절).

```bash
./lab1_thread_pool    # 4 workers process 12 tasks
```

### 스레드 풀을 쓰는 이유

요청마다 새 스레드를 생성하는 것은 비용이 크다. 스레드 풀은 고정 개수의 워커 스레드를 미리 생성하여 태스크를 대기하게 한다:

```mermaid
graph LR
    M["메인 스레드<br/>태스크 제출"] --> Q["태스크 큐"]
    Q --> W0["워커 0"]
    Q --> W1["워커 1"]
    Q --> W2["워커 2"]
    Q --> W3["워커 3"]
    style M fill:#e3f2fd
    style Q fill:#fff3e0
    style W0 fill:#c8e6c9
    style W1 fill:#c8e6c9
    style W2 fill:#c8e6c9
    style W3 fill:#c8e6c9
```

*그림 3. 태스크 큐와 워커 스레드로 구성된 스레드 풀*

**스레드 풀의 세 가지 장점**:

| 장점 | 설명 |
|------|------|
| 속도 | 기존 스레드를 재사용하므로 생성 오버헤드가 없음 |
| 자원 제한 | 스레드 수를 제한하여 자원 고갈 방지 |
| 실행과 생성의 분리 | *무엇을* 실행할지와 *어떻게* 실행할지를 분리 |

*표 1. 스레드 풀의 세 가지 장점*

### 자료 구조

```c
#define POOL_SIZE   4     /* number of worker threads */
#define QUEUE_SIZE  16    /* max tasks in queue */

/* A task is simply a function pointer + argument */
/* void (*function)(int) is a function pointer; it stores the address of
   a function that takes one int parameter and returns nothing (void).
   This allows each task to specify which function to run. */
struct task {
    void (*function)(int);
    int arg;
};

/* Thread pool structure */
struct thread_pool {
    pthread_t workers[POOL_SIZE];

    struct task queue[QUEUE_SIZE];
    int head;           /* dequeue index */
    int tail;           /* enqueue index */
    int count;          /* current number of tasks */

    pthread_mutex_t lock;
    pthread_cond_t not_empty;   /* signaled when a task is added */
    pthread_cond_t not_full;    /* signaled when a task is removed */
    int shutdown;               /* 1 = pool is shutting down */
};
```

### 워커 스레드 (소비자)

**조건 변수**(`pthread_cond_t`)는 조건이 참이 될 때까지 스레드를 수면시킨다. `pthread_cond_wait(&cv, &lock)`은 원자적으로 락을 해제하고 스레드를 수면시키며, 반환 전에 락을 재획득한다.

```c
void *worker_thread(void *arg)
{
    int id = *(int *)arg;
    printf("[Worker %d] started\n", id);

    while (1) {
        struct task t;

        pthread_mutex_lock(&pool.lock);

        /* Wait while queue is empty and not shutting down */
        while (pool.count == 0 && !pool.shutdown)
            pthread_cond_wait(&pool.not_empty, &pool.lock);

        if (pool.shutdown && pool.count == 0) {
            pthread_mutex_unlock(&pool.lock);
            break;
        }

        /* Dequeue a task */
        t = pool.queue[pool.head];
        pool.head = (pool.head + 1) % QUEUE_SIZE;
        pool.count--;
        pthread_cond_signal(&pool.not_full);

        pthread_mutex_unlock(&pool.lock);

        /* Execute the task outside the lock */
        printf("[Worker %d] executing task(%d)\n", id, t.arg);
        t.function(t.arg);
    }

    printf("[Worker %d] exiting\n", id);
    return NULL;
}
```

> **참고:** **대기 루프에 `if` 대신 `while`을 쓰는 이유.** 조건 변수에서는 **가짜 깨어남(spurious wakeup)** 이 발생할 수 있다. 즉, 시그널이 없어도 스레드가 깨어날 수 있다. `while`을 사용하면 조건을 재확인하여, 큐에 실제로 태스크가 있을 때만 진행한다.

### 태스크 제출 (생산자)

```c
void pool_submit(void (*function)(int), int arg)
{
    pthread_mutex_lock(&pool.lock);

    while (pool.count == QUEUE_SIZE)
        pthread_cond_wait(&pool.not_full, &pool.lock);

    pool.queue[pool.tail].function = function;
    pool.queue[pool.tail].arg = arg;
    pool.tail = (pool.tail + 1) % QUEUE_SIZE;
    pool.count++;
    pthread_cond_signal(&pool.not_empty);

    pthread_mutex_unlock(&pool.lock);
}
```

### 정상 종료

```c
void pool_shutdown(void)
{
    pthread_mutex_lock(&pool.lock);
    pool.shutdown = 1;
    pthread_cond_broadcast(&pool.not_empty);  /* wake all waiting workers */
    pthread_mutex_unlock(&pool.lock);

    for (int i = 0; i < POOL_SIZE; i++)
        pthread_join(pool.workers[i], NULL);
}
```

**패턴**: 생산자(메인)가 태스크 제출 → 큐 → 소비자(워커)가 실행

- 큐가 비면 워커는 수면 상태가 된다(`pthread_cond_wait`를 사용하므로 바쁜 대기가 없다).
- 종료할 때는 플래그를 설정하고 `pthread_cond_broadcast`로 수면 중인 모든 워커를 깨운다.
- 이 구조는 4주차에서 본 Java의 `Executors.newFixedThreadPool(4)`와 같은 고정 크기 스레드 풀이다.

> **[자료구조]** 여기서 태스크 큐는 뮤텍스로 보호되는 **유한 원형 버퍼(Bounded Circular Buffer)**, 즉 배열로 구현한 원형 큐이다. `head`와 `tail`을 `% QUEUE_SIZE`로 증가시켜 배열의 끝에서 처음으로 되돌아간다. 생산자-소비자 조율에는 두 개의 조건 변수(`not_empty`와 `not_full`)를 사용하며, 이는 9주차에서 다루는 유한 버퍼 문제와 같은 패턴이다.

> **핵심:** 워커는 `t.function(t.arg)`를 **임계 구역 바깥**에서 실행한다 (`pthread_mutex_unlock`이 먼저). 이렇게 하면 락은 공유 큐에 접근할 때만 보유하고 태스크 실행 중에는 보유하지 않으므로 동시성이 극대화된다.

---

<br>

## 3. 실습 2: OpenMP 병렬화

**목표**: 컴파일러 지시어를 사용한 암묵적 스레딩 (교재 4.5.3절).

```bash
./lab2_openmp_parallel
OMP_NUM_THREADS=2 ./lab2_openmp_parallel   # control thread count
```

이 실습은 단계적으로 진행되는 **3개의 데모**로 구성되어 있다.

### 데모 1: Parallel Hello

가장 간단한 OpenMP 프로그램으로, 각 스레드가 자신의 ID를 출력한다:

```c
#pragma omp parallel
{
    int tid = omp_get_thread_num();
    int total = omp_get_num_threads();
    printf("[Thread %d/%d] Hello from OpenMP!\n", tid, total);
}
```

`#pragma omp parallel` 지시어가 **스레드 팀**을 생성한다. 각 스레드가 동일한 블록을 실행하지만, `omp_get_thread_num()`으로 고유한 ID를 얻는다.

### 데모 2: Parallel For와 속도 향상

`#pragma omp parallel for`로 배열 초기화를 병렬화한다:

```c
/* Sequential version */
t_start = omp_get_wtime();
for (int i = 0; i < ARRAY_SIZE; i++)
    array[i] = (double)i * 1.5;
t_end = omp_get_wtime();
printf("Sequential: %.4f sec\n", t_end - t_start);

/* Parallel version */
t_start = omp_get_wtime();
#pragma omp parallel for
for (int i = 0; i < ARRAY_SIZE; i++)
    array[i] = (double)i * 1.5;
t_end = omp_get_wtime();
printf("Parallel:   %.4f sec\n", t_end - t_start);
```

> **참고:** `omp_get_wtime()`은 이식성 있는 벽시계 시간 측정을 제공한다. 배열은 **5천만** 개 원소(`ARRAY_SIZE = 50000000`)로, 명확한 속도 향상을 관찰하기에 충분히 크다.

### 데모 3: Reduction

가장 중요한 데모인 병렬 합산이다:

```c
/* Sequential sum */
double sum_seq = 0.0;
for (int i = 0; i < ARRAY_SIZE; i++)
    sum_seq += array[i];

/* Parallel sum with reduction */
double sum_par = 0.0;
#pragma omp parallel for reduction(+:sum_par)
for (int i = 0; i < ARRAY_SIZE; i++)
    sum_par += array[i];
```

### 주요 지시어

| 지시어 | 효과 |
|--------|------|
| `#pragma omp parallel` | 스레드 팀 생성 |
| `#pragma omp parallel for` | 루프 반복을 스레드에 분배 |
| `reduction(+:var)` | 각 스레드가 사본을 갖고, 마지막에 합산 |

*표 2. OpenMP의 주요 지시어와 reduction 절*

### `reduction`의 동작 원리

```text
Without reduction:           With reduction(+:sum):

Thread 0: sum += a[0]       Thread 0: local_sum0 += a[0]
Thread 1: sum += a[1]       Thread 1: local_sum1 += a[1]
         ↓                               ↓
   RACE CONDITION!          sum = local_sum0 + local_sum1
                                (safe merge at end)
```

*그림 4. reduction 유무에 따른 공유 변수 갱신의 비교*

> **[프로그래밍언어]** OpenMP는 **선언적(declarative)** 병렬성 모델이다. 컴파일러에 *무엇을* 병렬화할지 알려 주고, *어떻게* 할지는 지정하지 않는다. 런타임이 스레드 수, 스케줄링, 동기화를 결정한다. 4주차에서 모든 세부 사항을 직접 관리했던 **명령적(imperative)** `pthread_create` 접근법과 대비된다.

---

<br>

## 4. 실습 3: 다중 스레드 프로그램에서의 fork()

**목표**: `fork()`가 **호출 스레드만** 복제함을 관찰한다 (교재 4.6.1절).

```bash
./lab3_fork_threads
```

이 실습은 **2개의 데모**로 구성된다: 첫 번째는 문제를 보여주고, 두 번째는 안전한 패턴을 보여준다.

### fork()의 두 가지 의미론

1. **모든** 스레드를 복제 (거의 사용되지 않음)
2. **호출 스레드만** 복제 (POSIX `fork()`의 동작)

경험 법칙은 다음과 같다.
- 자식이 즉시 `exec()`를 호출하면 호출 스레드만 복제해도 안전하다.
- 자식이 `exec()` 없이 실행을 계속하면 사라진 스레드와 잠긴 락에 주의해야 한다.

### 데모 1: fork()는 호출 스레드만 복사한다

프로그램이 공유 카운터를 증가시키는 3개의 백그라운드 스레드를 생성한 후 `fork()`를 호출한다:

```c
volatile int counter = 0;

void *background_work(void *arg)
{
    int tid = *(int *)arg;
    while (1) {
        counter++;
        usleep(200000);  /* 200ms */
    }
    return NULL;
}
```

```text
Before fork():                After fork():

Parent Process                Parent Process       Child Process
┌──────────────┐             ┌──────────────┐     ┌──────────────┐
│ Main Thread  │             │ Main Thread  │     │ Main Thread  │ (copy)
│ Thread 1     │    fork()   │ Thread 1     │     │              │ (gone!)
│ Thread 2     │ ─────────→  │ Thread 2     │     │              │ (gone!)
│ Thread 3     │             │ Thread 3     │     │              │ (gone!)
│ counter = 7  │             │ counter = 10 │     │ counter = 7  │ (frozen)
└──────────────┘             └──────────────┘     └──────────────┘
```

*그림 5. `fork()` 전후 부모 프로세스와 자식 프로세스의 스레드*

**핵심 관찰**:

- **부모**: 모든 스레드가 살아 있어 counter가 계속 증가한다.
- **자식**: 다른 스레드가 복사되지 않아 counter가 7에서 고정된다.
- 자식 프로세스는 `fork()` 시점의 메모리 **스냅샷**을 받지만, 다른 스레드는 포함되지 않는다.

### 위험한 이유

다른 스레드가 `fork()` 시점에 뮤텍스를 보유하고 있었다면, 자식은 **잠긴 뮤텍스**를 상속받지만 이를 해제할 스레드가 없다. 따라서 자식이 그 뮤텍스를 획득하려 하면 **데드락(Deadlock)** 이 발생한다.

### 데모 2: 안전한 패턴인 fork() + exec()

```c
pid_t pid = fork();
if (pid == 0) {
    /* Child: call exec() right away */
    printf("[Child] About to exec 'echo'\n");
    execlp("echo", "echo", "Hello from exec!", NULL);
    perror("exec failed");
    exit(1);
} else {
    waitpid(pid, NULL, 0);
    printf("[Parent] Child finished exec.\n");
}
```

`exec()` 호출은 **전체 주소 공간**을 교체하므로, 상속된 잠긴 뮤텍스 문제가 사라진다. 프로세스 이미지 전체가 교체되므로 다른 스레드가 없어도 상관없다.

> **참고:** **다중 스레드 프로세스의 `fork()`.** 2~3주차에서 `fork()`가 호출 프로세스의 복사본을 생성한다고 배웠다. 단일 스레드 프로세스에서는 모든 것이 복사된다. 그러나 다중 스레드 프로세스에서 POSIX는 호출 스레드만 복제하도록 명시한다. 이 설계는 스레드 동기화 상태를 복제하는 복잡성을 피하기 위한 것이지만, 자식이 `exec()`를 호출할 때까지 취약한 상태에 놓인다는 것을 의미한다.

---

<br>

## 5. 실습 4: 스레드 로컬 저장소 (TLS)

**목표**: `__thread`를 사용하여 스레드별 사적 전역 상태를 만든다 (교재 4.6.4절).

```bash
./lab4_tls
# shared_var = 287453 (expected 400000) RACE CONDITION!
# Each thread's tls_var was 100000 (always correct)
```

이 실습은 **2개의 데모**로 구성된다: 첫 번째는 공유 변수와 TLS를 비교하고, 두 번째는 errno와 유사한 패턴을 보여준다.

### TLS 구현 방법

| 방법 | 언어/플랫폼 |
|------|-------------|
| `__thread` | GCC 확장 |
| `_Thread_local` | C11 표준 |
| `pthread_key_t` | Pthreads API |

*표 3. TLS 구현 방법*

### 데모 1: 공유 전역 변수 vs 스레드 로컬

```c
/* Regular global variable: shared by all threads */
int shared_var = 0;

/* Thread-local variable: each thread gets its own copy */
__thread int tls_var = 0;

void *demo1_worker(void *arg)
{
    int tid = *(int *)arg;

    for (int i = 0; i < ITERATIONS; i++) {
        shared_var++;   /* shared: race condition! */
        tls_var++;      /* thread-local: safe, private copy */
    }

    printf("[Thread %d] tls_var = %d (expected %d)\n",
           tid, tls_var, ITERATIONS);
    return NULL;
}
```

4개 스레드가 모두 완료된 후 (각각 100,000회 반복):

```text
shared_var = 287453 (expected 400000)  RACE CONDITION!
Each thread's tls_var was 100000       (always correct)
```

### TLS의 동작 원리

```text
Memory layout:

shared_var: [     one copy, all threads read/write      ]
                     ↓ RACE CONDITION

tls_var:    [ Thread 0 copy ] [ Thread 1 copy ] [ Thread 2 copy ] [ Thread 3 copy ]
                     ↓ each thread has its own, no conflict
```

*그림 6. 공유 변수와 스레드 로컬 변수의 메모리 배치*

`__thread` 키워드는 컴파일러에 각 스레드를 위한 **별도의 인스턴스**를 생성하도록 지시한다. 각 스레드가 자신의 복사본을 읽고 쓰므로 동기화가 필요 없다.

### 데모 2: 스레드별 상태 (errno 패턴)

`errno`는 시스템 콜이 실패할 때 에러 코드를 저장하는 C 라이브러리의 전역 변수이다 (예: `errno = ENOENT`는 파일이나 디렉토리가 없음을 뜻한다). TLS 없이는 동시 실행 스레드들이 서로의 `errno`를 덮어쓰므로, 현대 C 라이브러리는 TLS를 사용하여 각 스레드에 사적 복사본을 제공한다.

`errno`의 동작 방식을 모방한 실용적인 TLS 데모:

```c
__thread int thread_error = 0;
__thread const char *thread_name = NULL;

void set_error(int code) { thread_error = code; }
int get_error(void) { return thread_error; }

void *demo2_worker(void *arg)
{
    int tid = *(int *)arg;
    char name_buf[32];

    sprintf(name_buf, "Worker-%d", tid);
    thread_name = name_buf;

    set_error((tid + 1) * 100);    /* each thread sets its own error code */

    usleep(50000);                 /* sleep so threads overlap */

    printf("[%s] error = %d (expected %d)\n",
           thread_name, get_error(), (tid + 1) * 100);
    return NULL;
}
```

각 스레드가 `set_error()`로 에러 코드를 설정하고 `get_error()`로 읽어온다. 동시에 실행되어도 각 스레드의 값은 독립적이며, 이는 C 라이브러리의 `errno`와 같은 방식이다.

> **핵심:** TLS는 함수 매개변수로 데이터를 전달하는 오버헤드 없이 스레드별 전역 상태가 필요할 때 유용하다. **독립적인** 복사본에만 사용할 수 있다. 스레드가 같은 데이터를 공유하고 조율해야 한다면, 적절한 동기화(뮤텍스, 9주차에서 다룸)가 필요하다.

---

<br>

## 요약

| 개념 | 핵심 요약 |
|:-----|:---------|
| 스레드 풀 (실습 1) | 미리 생성한 워커 스레드가 태스크 큐에서 작업을 기다리므로 스레드를 재사용하고 동시성의 상한을 둘 수 있다. |
| OpenMP (실습 2) | `#pragma omp parallel for reduction(+:var)` 같은 컴파일러 지시어로 루프를 자동 병렬화한다. |
| `fork()`와 스레드 (실습 3) | `fork()`는 호출 스레드만 복사하므로 자식은 즉시 `exec()`를 호출하는 것이 안전하다. |
| TLS (실습 4) | `__thread` 변수는 스레드마다 별도의 복사본을 가지므로 락 없이 사용할 수 있다. |

---

<br>

## 점검 문제

1. **스레드 풀의 장점:** 태스크마다 새 스레드를 생성하는 대신 스레드 풀을 사용하는 세 가지 장점은 무엇인가?

   <details>
   <summary>정답</summary>

   첫째, 기존 스레드를 재사용하므로 태스크마다 스레드를 생성하고 소멸하는 비용이 없다. 둘째, 활성 스레드 수에 상한을 두어 부하가 급증할 때 자원 고갈을 막는다. 셋째, 태스크 제출과 스레드 관리를 깔끔하게 분리한다. 태스크마다 스레드를 생성하면 트래픽이 폭주할 때 프로세스가 다운될 수 있다.

   </details>

2. **조건의 재검사:** 워커 스레드가 `pthread_cond_wait` 전에 `if (pool.count == 0)` 대신 `while (pool.count == 0)`을 사용하는 이유는 무엇인가?

   <details>
   <summary>정답</summary>

   두 가지 이유가 있다. 첫째, 커널이나 라이브러리가 시그널 없이도 대기자를 깨우는 **가짜 깨어남(spurious wakeup)** 이 발생할 수 있다. 둘째, `pthread_cond_broadcast`가 여러 스레드를 동시에 깨우면 그 스레드들이 같은 조건을 두고 경쟁한다. `while`로 조건을 재검사해야 깨어난 뒤에도 조건이 여전히 참임을 보장할 수 있다. `if`를 쓰면 조건이 거짓인데도 진행하여 버그가 발생한다.

   </details>

3. **실습 2의 지시어:** 실습 2의 세 가지 데모는 각각 어떤 OpenMP 지시어를 사용하는가?

   <details>
   <summary>정답</summary>

   데모 1(Parallel Hello)은 `#pragma omp parallel`로 스레드 팀을 만들어 모든 스레드가 같은 블록을 실행하게 한다. 데모 2(Parallel For와 속도 향상)는 `#pragma omp parallel for`로 배열 초기화 루프의 반복을 스레드에 분배한다. 데모 3(Reduction)은 `#pragma omp parallel for reduction(+:sum_par)`로 각 스레드가 사적 복사본에 부분합을 누적한 뒤 루프가 끝나면 안전하게 합산한다.

   </details>

4. **다중 스레드 프로그램의 `fork()`:** 다중 스레드 프로그램에서 `fork()`를 호출하면 자식 프로세스에는 몇 개의 스레드가 있는가? 이것이 왜 위험한가?

   <details>
   <summary>정답</summary>

   자식에는 **호출 스레드 하나**만 존재한다(POSIX `fork()`의 동작). 다른 스레드가 `fork()` 시점에 뮤텍스를 쥐고 있었다면 자식은 해제할 주인 스레드가 없는 잠긴 뮤텍스를 상속하므로, 그 뮤텍스를 획득하려 하면 데드락에 빠진다. `malloc` 같은 라이브러리 내부 락이 특히 문제가 된다. 표준 권장 사항은 `fork()` 직후 `exec()`를 호출하는 것이다.

   </details>

5. **실습 4의 두 데모:** 실습 4의 데모 1과 데모 2의 차이점은 무엇인가? 데모 2와 같은 패턴을 사용하는 실제 예는 무엇인가?

   <details>
   <summary>정답</summary>

   데모 1은 공유 전역 변수 `shared_var`와 스레드 로컬 변수 `tls_var`를 같은 루프에서 증가시켜 비교한다. 공유 변수는 경쟁 조건으로 갱신이 손실되어 400000보다 작아질 수 있지만, 각 스레드의 `tls_var`는 항상 정확히 100000이 된다. 데모 2는 `__thread` 변수 `thread_error`와 `thread_name`에 스레드별 에러 코드와 이름을 저장하여, 스레드들이 겹쳐 실행되어도 각자 설정한 값을 그대로 읽음을 보인다. 데모 2와 같은 패턴을 쓰는 실제 예는 C 라이브러리의 `errno`이며, 현대 C 라이브러리는 `errno`를 스레드마다 별도로 둔다.

   </details>

6. **TLS 선언 방법:** C에서 스레드 로컬 변수를 선언하는 세 가지 방법을 말하라.

   <details>
   <summary>정답</summary>

   ① `__thread int x;`(GCC/Clang 확장), ② `_Thread_local int x;`(C11 표준), ③ `pthread_key_create(&key, NULL); pthread_setspecific(key, ptr);`(POSIX API)의 세 가지이다.

   </details>

---
