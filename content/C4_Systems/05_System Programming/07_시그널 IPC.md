---
aliases: []
type:
  - Lecture
tags:
  - 3-2/UNIX시스템프로그래밍
draft: false
date: 2026-11-10
prev:
  - "[[06_시스템 V IPC]]"
next:
  - "[[08_파일, 파일 시스템, 파일 입출력]]"
---
## 요약
**협력 프로세스**
- 다른 프로세스의 실행에 영향을 주거나 받기
1. **정보 공유** (Information sharing): 여러 프로세스가 동일한 데이터나 파일에 접근 가능
2. **연산 속도 향상** (Computation speed-up): 작업을 분할하여 병렬 처리 가능
3. **모듈성** (Modularity): 시스템 기능을 여러 프로세스/모듈로 분리하여 설계
4. **편의성** (Convenience): 한 사용자가 여러 작업을 동시에 수행 가능

### 1. 시그널의 개념과 라이프사이클
> 프로세스에게 비동기적 사건이나 예외 상황의 발생을 알리는 **소프트웨어 인터럽트**

==시그널의 라이프 사이클==
1. **생성**: 이벤트 발생 또는 함수 호출로 시그널 생성 → `kill()`(다른 프로세스), `raise()`(자기 자신), `alarm()`(타이머)
2. **블록/보류**: 시그널 마스크로 블록되어 전달 대기 상태 → `sigprocmask()`, 조회는 `sigpending()`
	- **`SIG_BLOCK`** ($M \cup S$): 블록 대상 추가
	- **`SIG_UNBLOCK`** ($M - S$): 블록 대상 제거
	- ==**`SIG_SETMASK`**== ($S$): 마스크 전체 교체 *(임계 구간 보호 후 이전 마스크 복원에 사용)*
3. **전달**: 블록 해제 시 커널이 프로세스에 전달 (수신 대기: `sigsuspend()`, `sigwait()`, `pause()`)
4. **처리**: 기본 동작, 무시, 핸들러 실행 → `sigaction()`

### 2. 핵심 특성
- **표준 시그널 병합**: 블록된 동안 같은 시그널이 여러 번 발생해도 큐잉되지 않고 **비트 1개로 병합** (블록 해제 후 1회만 전달)

- ==**제어 불가 시그널 (`SIGKILL`, `SIGSTOP`)**==: 핸들러 포착, 무시, 블록 모두 **절대 불가**

- **주소 공간 독립성**: `fork()`로 분기된 부모·자식은 전역 변수를 공유하지 않는다. (스레드와의 차이)

### 3. 주요 시그널
| 분류          | 시그널                              | 발생 원인                          |       기본 동작        | 핵심 특징                            |
| :---------- | :------------------------------- | :----------------------------- | :----------------: | :------------------------------- |
| **터미널 제어**  | `SIGINT` / `SIGQUIT` / `SIGTSTP` | `Ctrl+C` / `Ctrl+\` / `Ctrl+Z` | 종료 / 코어덤프 / **정지** | `SIGTSTP`는 핸들러 재정의 가능            |
| **종료·재개**   | `SIGTERM` / `SIGCONT`            | 정상 종료 요청 / 정지 프로세스 재개          |      종료 / 재개       | `SIGTERM`은 정리 작업 후 종료 가능         |
| **강제 제어**   | ==`SIGKILL` / `SIGSTOP`==        | 강제 종료 / 강제 정지                  |      종료 / 정지       | **포착·무시·블록 절대 불가**               |
| **타이머·IPC** | `SIGALRM` / `SIGPIPE`            | 타이머 만료 / 독자 없는 파이프 쓰기          |         종료         | `SIGPIPE` 무시 시 쓰기 오류(`EPIPE`) 반환 |
| **사용자 정의**  | ==`SIGUSR1`, `SIGUSR2`==         | 프로세스 간 사용자 정의 신호               |     ==**종료**==     | 핸들러 미등록 시 프로세스 종료                |
| **자식 상태**   | `SIGCHLD`                        | 자식 종료·정지·재개                    |       **무시**       | 좀비 회수에는 `wait()` 필요              |
| **동기적 예외**  | `SIGSEGV` / `SIGFPE`             | 잘못된 메모리 참조 / 산술 예외             |        코어덤프        | 명령어 실행 중 동기 발생                   |
데몬 프로세스가 설정 파일을 다시 읽도록 알릴 때 SIGHUP

### 4. 시그널 제어 메커니즘
- **마스크 보존 비지역 점프 (`sigsetjmp` / `siglongjmp`)**: 핸들러에서 복귀 지점으로 점프할 때 일반 `setjmp`와 달리 **시그널 마스크까지 함께 저장·복원**

## 1. 협력 프로세스
### 1.1. 독립 프로세스 vs. 협력 프로세스
**독립 프로세스 (Independent Process)**
- 다른 프로세스의 실행에 영향을 주거나 받지 않는 프로세스
- 프로세스는 본질적으로 독립적인 실행 단위이다.

**협력 프로세스 (Cooperating Process)**
- 다른 프로세스의 실행에 영향을 주거나 받을 수 있는 프로세스
- *예시*: 생산자-소비자(Producer-Consumer), 공유 자원 접근, 병렬 행렬 처리 등

**프로세스 협력의 장점**
1. **정보 공유** (Information sharing): 여러 프로세스가 동일한 데이터나 파일에 접근 가능
2. **연산 속도 향상** (Computation speed-up): 작업을 분할하여 병렬 처리 가능
3. **모듈성** (Modularity): 시스템 기능을 여러 프로세스/모듈로 분리하여 설계
4. **편의성** (Convenience): 한 사용자가 여러 작업을 동시에 수행 가능

### 1.2. 협력 프로세스 간 통신 인터페이스
**동일 시스템 내 (Same site)**
- 동기화
- 익명 파이프, 네임드 파이프 (FIFO)
- 시스템 V IPC (메시지 큐, 공유 메모리)
- 시그널
- STREAM

**서로 다른 시스템 간 (Different site)**
- 소켓
- RPC (Remote Procedure Call)
- RMI, DCOM, CORBA 등

## 2. 시그널의 개요
### 2.1. 정의 및 특징
**소프트웨어 인터럽트 (Software Interrupt)**
- 비동기적 사건(asynchronous event)의 발생을 태스크(프로세스)에게 알리는 메커니즘

**예외 상황 처리**
- 실행 중 발생하는 예외적 조건(exceptional conditions)을 처리하기 위한 수단

**전송 주체**
- 커널이 프로세스에게 전송하거나, 프로세스 간에 `kill()` 시스템 콜 등을 이용해 서로 전송 가능

**정의 위치 및 개수**
- `<signal.h>`에 정의되며, 리눅스 기준 최대 64개 존재

### 2.2. 시그널에 의한 프로세스 종료 유형
**정상 종료 (Normal termination)**
- 대부분의 시그널은 수신 시 프로세스를 정상 종료시킨다.

**비정상 종료 (Abnormal termination)**
- 아래 시그널 수신 시 비정상 종료 발생
- `SIGABRT`, `SIGBUS`, `SIGSEGV`, `SIGQUIT`, `SIGILL`, `SIGTRAP`, `SIGSYS`, `SIGXCPU`, `SIGXFSZ`, `SIGFPE`
- `abort()` 호출 시 `SIGABRT`가 발생하며 **core dump**를 생성해 디버깅에 활용

## 3. 리눅스 시그널의 종류
> [!important] `SIGKILL`과 `SIGSTOP`
> 무시하거나 포착할 수 없다.

### 3.1. 프로세스 종료
| 시그널                 | 발생 원인 / 용도                                                                   | 기본 동작 (Default) |
| :------------------ | :--------------------------------------------------------------------------- | :-------------- |
| `SIGHUP`            | 제어 터미널 연결 해제, 세션 리더 종료 시 포그라운드 프로세스 그룹에 전송 / 데몬 프로세스에 설정 파일 재읽기 요청용으로 관례적 사용 | 종료              |
| `SIGINT`            | 터미널 인터럽트 키 입력 (`Ctrl-C` / `DEL`)                                             | 종료              |
| `SIGQUIT`           | 터미널 종료 키 입력 (`Ctrl-\`)                                                       | 종료 (with core)  |
| `SIGABRT`, `SIGIOT` | 비정상 종료(`abort()`), 하드웨어 오류                                                   | 종료              |
| `SIGKILL`           | 취소 불가능한(irrevocable) 강제 종료 *(무시·포착 불가)*                                      | 종료              |
| `SIGTERM`           | `kill` 명령의 기본 종료 시그널                                                         | 종료              |

### 3.2. 물리적/하드웨어 예외
| 시그널         | 발생 원인 / 용도                         | 기본 동작 (Default) |
| :---------- | :--------------------------------- | :-------------- |
| `SIGILL`    | 잘못된 명령어 (illegal instruction)      | 종료              |
| `SIGTRAP`   | 프로그램 브레이크포인트 (`ptrace`)            | 종료 (with core)  |
| `SIGBUS`    | 버스 오류 (bus error)                  | 종료              |
| `SIGFPE`    | 산술 오류 (부동소수점 예외, 0으로 나누기 등)        | 종료              |
| `SIGSEGV`   | 잘못된 메모리 주소 참조                      | 종료 (with core)  |
| `SIGSTKFLT` | 수학 보조 프로세서 스택 오버플로 (Intel 아키텍처 전용) | 종료              |

### 3.3. 프로그래머 정의
| 시그널                  | 발생 원인 / 용도            | 기본 동작 (Default) |
| :------------------- | :-------------------- | :-------------- |
| `SIGUSR1`, `SIGUSR2` | 사용자가 임의의 목적으로 정의하여 사용 | 종료              |

### 3.4. 파이프 오류
| 시그널       | 발생 원인 / 용도                  | 기본 동작 (Default) |
| :-------- | :-------------------------- | :-------------- |
| `SIGPIPE` | 읽는 쪽(reader)이 닫힌 파이프에 쓰기 시도 | 종료              |

### 3.5. 자원 제한 초과
| 시그널       | 발생 원인 / 용도   | 기본 동작 (Default) |
| :-------- | :----------- | :-------------- |
| `SIGXCPU` | CPU 시간 제한 초과 | 종료              |
| `SIGXFSZ` | 파일 크기 제한 초과  | 종료              |

### 3.6. 중단 및 재개
| 시그널                 | 발생 원인 / 용도                 | 기본 동작 (Default) |
| :------------------ | :------------------------- | :-------------- |
| `SIGCHLD`, `SIGCLD` | 자식 프로세스 종료                 | 무시              |
| `SIGCONT`           | 중단된 프로세스의 실행 재개            | 재개              |
| `SIGSTOP`           | 프로세스 일시 중단 *(변경·무시·포착 불가)* | 중단              |
| `SIGTSTP`           | 터미널 일시 중단 키 입력 (`Ctrl-Z`)  | 중단              |
| `SIGTTIN`           | 백그라운드 프로세스의 터미널 읽기 시도      | 중단              |
| `SIGTTOU`           | 백그라운드 프로세스의 터미널 쓰기 시도      | 중단              |

### 3.7. 알람/타이머 관리
| 시그널         | 발생 원인 / 용도                        | 기본 동작 (Default) |
| :---------- | :-------------------------------- | :-------------- |
| `SIGALRM`   | `ITIMER_REAL` 타이머 또는 `alarm()` 만료 | 종료              |
| `SIGVTALRM` | `ITIMER_VIRTUAL` 타이머 만료           | 종료              |
| `SIGPROF`   | `ITIMER_PROF` 타이머 만료              | 종료              |

### 3.8. 입출력 관리
| 시그널                | 발생 원인 / 용도             | 기본 동작 (Default) |
| :----------------- | :--------------------- | :-------------- |
| `SIGWINCH`         | 윈도우 크기 변경 (X11 등에서 사용) | 무시              |
| `SIGIO`, `SIGPOLL` | 입출력 가능한 데이터 존재         | 종료              |
| `SIGURG`           | 소켓에 긴급(urgent) 데이터 도착  | 무시              |

### 3.9. 전원 장애
| 시그널                 | 발생 원인 / 용도 | 기본 동작 (Default) |
| :------------------ | :--------- | :-------------- |
| `SIGPWR`, `SIGINFO` | 전원 공급 오류   | 종료              |

## 4. 시그널의 라이프 사이클
> [!summary] 시그널의 라이프 사이클
> 생성 → 대기 → 전달 → 처리

```mermaid
flowchart TD
    A["이벤트 발생<br/>하드웨어 예외, Ctrl+C 입력, kill() 호출, 타이머 만료 등"] --> B["1. 시그널 생성<br/>커널이 사건에 맞는 시그널 생성"]
    B --> C["2. 시그널 대기<br/>대상 프로세스의 대기 집합에 등록"]
    C --> D{"시그널 블록(Mask) 여부"}
    D -->|"블록됨 (Masked)"| C
    D -->|"허용됨 (Unmasked)"| E["3. 시그널 전달<br/>커널 → 사용자 모드 전환 시 프로세스에 전달"]
    E --> F{"4. 시그널 처리"}
    F -->|"기본 동작 (SIG_DFL)"| H["프로세스 종료 / 중지 / 코어 덤프 등"]
    F -->|"무시 (SIG_IGN)"| G["기존 실행 흐름으로 복귀"]
    F -->|"핸들러 실행 (Catch)"| I["사용자 정의 시그널 핸들러 실행"]
    I --> G
```

### 4.1. 시그널의 생성
**시그널 생성 원인**
1. **터미널 특수키 입력**: `Ctrl-C`, `Ctrl-\`, `Ctrl-Z` 등
2. **하드웨어 오류**: 0으로 나누기, 잘못된 메모리 참조 등
3. **`kill()` 함수 호출**: 특정 프로세스나 프로세스 그룹에 시그널 전송 (대상 프로세스에 대한 권한 필요)
4. **`kill` 명령 실행**: 내부적으로 `kill()` 시스템 콜을 실행
5. **소프트웨어적 조건**: 네트워크 데이터 오류(`SIGURG`), 파이프 오류(`SIGPIPE`), 알람 만료(`SIGALRM`) 등

#### (1) 다른 프로세스에게 전송: `kill(pid, sig)`
```c
int kill(pid_t pid, int sig);
```

`pid` 값에 따라 시그널 전송 대상이 달라진다:
- **`pid > 0`**: 해당 `pid`를 가진 단일 프로세스에 전송
- **`pid == 0`**: 송신 프로세스와 **같은 프로세스 그룹**에 속한 모든 프로세스에 전송
- **`pid == -1` (EUID가 root가 아닌 경우)**: 송신 프로세스의 `euid`와 동일한 `real uid`를 가진 모든 프로세스에 전송
- **`pid == -1` (EUID가 root인 경우)**: 특수 시스템 프로세스를 제외한 모든 프로세스에 전송
- **`pid < -1`**: 프로세스 그룹 ID(`pgid`)가 `|pid|`와 같은 모든 프로세스에 전송

#### (2) 자신에게 전송: `raise()` & `alarm()`
```c
int raise(int sig);
```
- **`raise(sig)`**: 현재 실행 중인 프로세스 자신에게 시그널 전송

```c
unsigned int alarm(unsigned int secs);
```
- **`alarm(secs)`**: 지정한 시간(초)이 경과하면 자신에게 `SIGALRM` 전송 (`alarm(0)` 호출 시 설정된 알람 취소)

### 4.2. 시그널의 대기
- **대기 (Pending)**: 시그널이 발생했으나 아직 전달되지 못한 상태

- **블록 (Block)**: 블록이 해제되거나 무시(ignore)로 변경될 때까지 시그널이 지연(pending) 상태로 유지된다.

- **시그널 마스크 (Signal Mask)**: 현재 블록되도록 설정된 시그널들의 집합

#### (1) 시그널 집합 (`sigset_t`)
여러 시그널의 목록을 표현하기 위한 자료형이며, 다음 연산으로 초기화 및 조작한다:
- **초기화**: `sigemptyset()` (빈 집합 생성), `sigfillset()` (모든 시그널이 채워진 집합 생성)
- **조작**: `sigaddset()` (특정 시그널 추가), `sigdelset()` (특정 시그널 제거)

```c
/* 초기화 */
int sigemptyset(sigset_t *set);  /* 빈 집합으로 초기화 */
int sigfillset(sigset_t *set);   /* 모든 시그널을 포함하도록 초기화 */

/* 원소 추가/삭제 */
int sigaddset(sigset_t *set, int signo);  /* 집합에 특정 시그널 추가 */
int sigdelset(sigset_t *set, int signo);  /* 집합에서 특정 시그널 제거 */
```

#### (2) 시그널 블로킹 (`sigprocmask()`)
프로세스가 중요하고 민감한 연산(delicate operations)을 완료할 때까지 시그널 처리를 지연시키는 메커니즘

```c
int sigprocmask(
    int how,
    const sigset_t *set,
    sigset_t *oset
);
```

**`sigprocmask(how, set, oset)`의 동작 모드 (`how`)**
- `SIG_SETMASK`: 현재 시그널 마스크를 `set`으로 완전히 교체
- `SIG_BLOCK`: 현재 시그널 마스크에 `set`의 시그널들을 추가
- `SIG_UNBLOCK`: 현재 시그널 마스크에서 `set`의 시그널들을 제거

```c
sigset_t new_set, old_set, pending_set;
sigemptyset(&new_set);
sigaddset(&new_set, SIGINT);

sigprocmask(SIG_BLOCK, &new_set, &old_set);
/* 중요한 작업 */
sigprocmask(SIG_SETMASK, &old_set, NULL);
```

### 4.3. 시그널의 전달
- **전달 (Delivery)**: 발생한 시그널이 대상 프로세스에 수신되어 지정된 방법대로 처리되는 것

#### (1) 시그널 대기: `pause()`
```c
int pause(void);
```
- 임의의 시그널이 도착하여 처리될 때까지 프로세스 수행을 일시 중단
	- *임의의 시그널이 전달될 때까지 프로세스를 대기시킴 (구형 방식)*

### 4.4. 시그널의 처리
**프로세스의 3가지 시그널 처리 방식**
1. **기본 행동 수행 (`SIG_DFL`)**
	- 별도의 처리 방법을 지정하지 않은 경우 기본 동작 수행
	- (대부분 프로세스 종료)

2. **시그널 무시 (`SIG_IGN`)**
	- `SIGKILL`과 `SIGSTOP`을 제외한 모든 시그널 무시 가능
	- *(단, 하드웨어 오류 시그널을 무시할 때는 주의 필요)*

3. **시그널 포착 (Catch), 사용자 정의 함수 실행**
	- 시그널 발생 시 미리 등록된 사용자 수준 시그널 처리 함수(signal handler) 실행
	- *활용 개념*: 이전 행동 저장 및 복원, 종료 전 임시 파일 삭제 등을 수행하는 **우아한 퇴장(Graceful exit)**

#### (1) 시그널 행동 지정 (`sigaction()`)
```c
int sigaction(
    int signo,
    const struct sigaction *act,
    struct sigaction *oact
);
```

```c
struct sigaction {
    void (*sa_handler)(int);
    void (*sa_sigaction)(int, siginfo_t *, void *);
    sigset_t sa_mask;
    int sa_flags;
    void (*sa_restorer)(void);
};
```

`struct sigaction` 구조체를 통해 시그널 처리 방식을 세밀하게 제어한다.
- `sa_handler`: 취할 행동 지정 (핸들러 함수 포인터, `SIG_DFL`, `SIG_IGN`)
- `sa_mask`: 해당 시그널을 처리하는 동안 추가로 봉쇄(block)할 시그널 집합
- `sa_sigaction`: 추가 정보(`siginfo_t`)를 전달받는 확장 시그널 핸들러 포인터
- `sa_flags`: 시그널 처리 형태에 영향을 주는 플래그

| `sa_flags`                   | 설명                                          |
| :--------------------------- | :------------------------------------------ |
| `SA_NOCLDSTOP`               | 자식 프로세스가 중단(stop)되어도 부모에게 `SIGCHLD`를 보내지 않는다 |
| `SA_NODEFER`, `SA_NOMASK`    | 시그널 핸들러를 실행하는 동안 해당 시그널을 자동으로 마스크하지 않는다     |
| `SA_RESETHAND`, `SA_ONESHOT` | 시그널 핸들러를 한 번 실행한 뒤 기본 행동(`SIG_DFL`)으로 초기화   |
| `SA_ONSTACK`                 | 시그널 핸들러 실행 시 별도의 대체 스택(alternate stack) 사용  |
| `SA_RESTART`                 | 시그널에 의해 인터럽트된 시스템 콜을 자동으로 재시작               |
| `SA_SIGINFO`                 | 시그널 핸들러에 추가 정보(`siginfo_t`) 제공              |

```c
struct sigaction sa;

/* 다음 중 하나 */
sa.sa_handler = SIG_DFL;        /* 1. 기본 동작 */
sa.sa_handler = SIG_IGN;        /* 2. 무시 */
sa.sa_handler = handle_sigint;  /* 3. 실행할 핸들러 함수 지정 */

sigemptyset(&sa.sa_mask);       /* 핸들러 실행 중 추가로 막을 시그널 없음 */
sa.sa_flags = 0;                /* 필요 시 SA_RESTART 등 플래그 지정 */
sigaction(SIGINT, &sa, NULL);
```

> 2026-11-16

## 5. 시그널 시스템 콜 및 함수
### 5.1. 시그널 시스템 콜
#### 일반 시그널
| 시스템 콜                     | 설명                     |
| :------------------------ | :--------------------- |
| `kill()`                  | 프로세스에 시그널 전송           |
| `sigaction()`, `signal()` | 시그널 수신 시 수행할 행동 변경     |
| `sigpending()`            | 지연(pending) 중인 시그널 확인  |
| `sigprocmask()`           | 봉쇄(blocked)할 시그널 집합 변경 |
| `sigsuspend()`            | 시그널 도착 대기              |

#### 실시간 시그널
| 시스템 콜                                                                                                                               | 설명                              |
| :---------------------------------------------------------------------------------------------------------------------------------- | :------------------------------ |
| `rt_sigaction()`,<br>`rt_sigpending()`,<br>`rt_sigprocmask()`,<br>`rt_sigqueueinfo()`,<br>`rt_sigsuspend()`,<br>`rt_sigtimedwait()` | 실시간(real-time) 시그널을 위한 확장 시스템 콜 |

### 5.2. 시그널과 시스템 콜의 관계
- **일반적인 경우**: 시스템 콜 수행 중 시그널이 도착해도 해당 호출이 끝날 때까지 영향을 받지 않는다.

- **인터럽트되는 시스템 콜**: 느린 장치(slow device)에 대한 `read`, `write`, `open` 등은 시그널 도착 시 중단되며, **`-1`을 반환하고 `errno`에 `EINTR`을 저장**

- **중첩 불가 (Non-stackable)**: 일반 UNIX 시그널은 누적(stacking)되지 않으므로, 어느 한 순간 한 프로세스에 대해 미처리된 시그널은 **각 유형별로 최대 1개**만 유지된다.

### 5.3. 비지역 점프
```c
int sigsetjmp(sigjmp_buf env, int savemask);
```
- **`sigsetjmp(env, savemask)`**: 현재 프로그램의 스택 환경(실행 위치)과 시그널 마스크를 저장
	- 순차 실행으로 직접 호출된 경우: `0` 반환
	- `siglongjmp()`를 통해 되돌아온 경우: `0`이 아닌 값(`val`) 반환

```c
void siglongjmp(sigjmp_buf env, int val);
```
- **`siglongjmp(env, val)`**: 저장된 위치와 시그널 마스크 상태로 제어를 복귀시키는 비지역(non-local) `goto` (호출한 곳으로 리턴하지 않는다)

## 6. 시그널의 커널 내부 구현
### 6.1. 시그널 처리를 위한 커널의 4가지 핵심 기능
1. **시그널 보내기** (`kill`)
2. **시그널 발견**: **커널 모드 수행에서 사용자 모드 수행으로 전이할 때** 확인
3. **사용자 수준 시그널 처리 함수 등록** (`signal` / `sigaction`)
4. **사용자 수준 시그널 처리 함수 호출**

### 6.2. 커널 자료 구조 (Linux 기준)
1. `task_struct` (프로세스 제어 블록)
	- `sig`: `struct signal_struct`를 가리키는 포인터
	- `signal`: 수신되어 대기 중인 시그널 비트맵 (`sigset_t`, 최대 64비트)
	- `blocked`: 봉쇄(mask)된 시그널 비트맵 (`sigset_t`)
	- `sigpending`: 처리해야 할 대기 시그널이 있는지 나타내는 플래그

2. `struct signal_struct`
	- `count`: 참조 카운트
	- `action[_NSIG]`: 각 시그널 번호에 대응하는 `struct sigaction` 배열
	- `siglock`: 동기화용 락

3. `struct sigaction`
	- `sa_handler`, `sa_flags`, `sa_restorer`, `sa_mask`로 구성

### 6.3. 커널 내 처리 흐름
1. **핸들러 등록**
	- `sys_signal()` → `do_sigaction()`이 호출되어 `task_struct -> sig -> action[sig]`의 `sa_handler` 등 필드를 갱신

2. **시그널 전송**
	- `sys_kill()` → `kill_proc_info()` → `send_sig_info()` 순으로 실행되며, 대상 태스크 `t`에 대해
	- `sigaddset(t->signal, sig)`로 시그널 비트 설정
	- `t->sigpending = 1`로 대기 플래그 표시

3. **시그널 발견 및 분기**
	- 커널 모드에서 사용자 모드로 복귀할 때(`entry.S`) `current->sigpending`을 검사
	- 참이면 `do_signal()` 호출 → `dequeue_signal()`로 처리할 시그널 추출
	- `SIG_IGN` 또는 `SIG_DFL`이면 커널이 직접 처리
	- 사용자 핸들러가 등록되어 있으면 `handle_signal()` 호출

4. **사용자 핸들러 실행 (스택 프레임 조작)**
	- `handle_signal()`이 사용자 스택에 기존 복귀 정보 아래로 **커널로의 복귀 주소(return address to kernel)**와 **시그널 핸들러의 인자 및 핸들러 복귀 주소** 프레임을 추가로 구성
	- 사용자 모드로 전환 시 등록된 시그널 핸들러가 먼저 실행되고, 종료 후 커널을 거쳐 원래 실행하던 지점으로 복귀한다.
