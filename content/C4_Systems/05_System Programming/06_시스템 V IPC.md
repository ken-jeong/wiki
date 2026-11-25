---
aliases: []
type:
  - Lecture
tags:
  - 3-2/UNIX시스템프로그래밍
draft: false
date: 2026-11-03
prev:
  - "[[05_파이프 IPC]]"
next:
  - "[[07_시그널 IPC]]"
---
## 요약
### 1. 레코드 로킹 (`fcntl()`)
> 파일의 특정 바이트 구간에 록을 걸어,
> 임계 영역(`읽기 → 판단 → 쓰기`) 보호 및 경쟁 상태 방지

- **충돌 규칙** (`RW Lock`과 동일): ==읽기 록(`F_RDLCK`)끼리만 공존== 가능하며, 쓰기 록(`F_WRLCK`)이 하나라도 포함되면 충돌

**동작 모드**
- **조회 (`F_GETLK`)**: 충돌하는 기존 록 존재 여부 확인
- ==**대기 (`F_SETLKW`)**==: 충돌하는 록이 해제될 때까지 **블로킹(Blocking)** 대기 - 교착 주의?
- **비대기 (`F_SETLK`)**: 설정·해제 시 충돌하면 대기하지 않고 즉시 실패 반환

**핵심 특성**
- **협력적(Advisory) 록**: 록 확인 없이 직접 수행하는 일반 `read`/`write`는 강제로 차단하지 못한다.
- **비상속**: `fork()` 시 자식 프로세스에게 상속되지 않는다.
- **교착 상태(Deadlock) 방지**: 여러 구간을 잠글 때는 항상 동일한 순서로 획득해야 한다.

`flock`의 필드를 `l_whence = SEEK_CUR`, `l_start = 10`, `l_len = 50`으로 설정하여 `fcntl` 록킹을 수행했을 때, 실제로 잠기는 바이트 범위
30~79

### 2. 시스템 V IPC 공통 구조
**식별 체계**: `Key`(외부 약속 이름), `IPC ID`(커널 내부 식별자)
- `ftok()` 함수의 역할: 경로명과 정수 ID를 조합해 고유한 key_t를 생성한다.
- **커널 영속성**: 프로세스가 종료되어도 IPC 객체가 커널에 잔존하므로 반드시 명시적 삭제(`IPC_RMID`)가 필요

| 구분         | 생성 및 접근 연산 | 제어 연산    | 특화 연산             | 제거 명령어             |
| ---------- | ---------- | -------- | ----------------- | ------------------ |
| **메시지 큐**  | `msgget`   | `msgctl` | `msgsnd`/`msgrcv` | `ipcrm -q <msgid>` |
| **공유 메모리** | `shmget`   | `shmctl` | `shmat`/`shmdt`   | `ipcrm -m <shmid>` |
| **세마포어**   | `semget`   | `semctl` | `semop` p/v 연산    | `ipcrm -s <semid>` |

### 3. 메시지 큐 (`msg*`)
```mermaid
flowchart LR
    A["송신 프로세스"] -->|"msgsnd()<br/>메시지 전송"| Q[("커널 메시지 큐<br/>(타입 + 본문)")]
    Q -->|"msgrcv()<br/>메시지 수신"| B["수신 프로세스"]
```
> 메시지 단위의 데이터 송수신 (메시지 경계 유지)
> 수신 성공 시 큐에서 제거

**메시지 구조**
- 커널 큐에 **양수 타입(`mtype > 0`) + 본문** 단위로 저장

`msgget()`을 호출할 때, `IPC_CREAT`와 `IPC_EXCL` 플래그를 함께 설정하는 목적
- 해당 키의 메시지 큐가 이미 존재할 경우 중복 생성 방지

`msgrcv()` 함수를 호출할 때 `msg_type` 인자를 음수(예: `-MAXPRIOR`)로 지정하면 메시지 큐에서
**선택 수신 규칙 (`msg_type`)**
- `0`: 큐의 맨 앞 메시지 수신 (FIFO)
- **양수 `N`**: 타입이 `N`과 일치하는 첫 번째 메시지 수신
- ==**음수 `-N`**==: 타입이 `N` 이하인 메시지 중 ==가장 작은 타입==의 첫 번째 메시지 수신 (==우선순위 처리==)

### 4. 공유 메모리 (`shm*`)
```mermaid
flowchart TB
    subgraph User["사용자 영역"]
        A["프로세스 A"]
        B["프로세스 B"]
    end
    subgraph Memory["커널 / 물리 메모리"]
        M[("공유 메모리<br/>(Shared Memory)")]
    end
    
    A <-->|"매핑 후 직접 읽기/쓰기"| M
    B <-->|"매핑 후 직접 읽기/쓰기"| M
```
> 커널 복사 없이 직접 접근한다.
> 효율적(대용량 데이터 고속 공유)이다.
> 동기화가 필요하다.

- **생명 주기**: 세그먼트 생성(ID 획득) → 프로세스 주소 공간에 **부착(Attach)** 해 포인터로 직접 접근 → 사용 후 **분리(Detach)**
- **지연 삭제**: 분리는 해당 프로세스의 매핑만 해제하며, 삭제 요청(`IPC_RMID`)은 **모든 프로세스의 부착이 해제된 후** 실제로 회수

==**이중 버퍼링 동기화 원리**== *(생산자-소비자 파이프라이닝)*:
- 공유 메모리는 자체 동기화가 없으므로 공유 버퍼 2개와 초기값 `0`인 세마포어 2개(**준비 알림** / **인계 응답**)를 교대로 사용
- 소비자가 출력 완료 전에 인계 응답을 보내도 덮어쓰기가 발생하지 않는 이유:
	1. 인계 응답은 출력 완료가 아니라 **버퍼 인계 확인**이며, 생산자는 즉시 **다른 버퍼**를 채우러 이동
	2. 생산자가 이전 버퍼로 다시 돌아오려면 다음 버퍼의 인계 응답까지 통과해야 한다.
	3. 소비자는 이전 버퍼의 출력을 끝낸 뒤에야 다음 버퍼를 인계받으므로 기존 버퍼 출력 완료가 구조적으로 보장된다.

### 5. 세마포어 (`sem*`)
> 프로세스 간 상호 배제, 실행 순서 동기화, 임계 영역 보호

- **구조**: 커널이 관리하는 **세마포어 집합**(집합 ID, 집합 내 인덱스, 자원·신호 개수 값)
- **초기값의 의미**: `1` = **상호 배제(Mutex)** / `0` = **실행 순서 동기화**

**연산 원리 (`sem_op`)**
- **`-N` (P 연산)**: 세마포어 값이 **`N` 이상이 될 때까지 대기**한 뒤 원자적으로 `N` 감소
- **`+N` (V 연산)**: 값을 `N` 증가시키고 대기 중인 프로세스를 깨운다.
- **`0`**: 세마포어 값이 `0`이 될 때까지 대기

- **비정상 종료 복구 (`SEM_UNDO`)**: 프로세스가 비정상 종료될 때 커널이 변경분을 원상복구해 영구 대기를 방지

### 6. IPC 관리 명령어 (`ipcs`, `ipcrm`)
- `ipcs`: 현재 시스템에 존재하는 IPC 설비의 상태 정보(`T`, `ID`, `KEY`, `MODE`, `OWNER`, `GROUP`)를 출력
- `ipcrm`: 시스템으로부터 IPC 설비를 직접 제거

## 1. 레코드 로킹
**레코드 로킹** (Record Locking)
- 현재 사용 중인 **파일의 특정 영역(일부)**을 잠그는 기법
- **원자적 연산(Atomic operation)**으로 수행된다.

**특징**
- 프로세스가 종료(`exit`)하면 해당 프로세스가 설정한 록은 자동으로 해제된다.
- 서로 다른 프로세스가 상대방이 점유한 록을 대기할 경우 **교착 상태(Deadlock)**가 발생할 수 있다.

### 1.1. 록의 종류
| 종류 | 상수 | 특징 |
| :--- | :--- | :--- |
| **읽기 록 (Read Lock)** | `F_RDLCK` | 여러 프로세스가 같은 구역에 동시에 설정 가능 (단, 쓰기 록 적용 불가) |
| **쓰기 록 (Write Lock)** | `F_WRLCK` | 다른 프로세스의 읽기 록 및 쓰기 록 모두 불허 |
| **록 해제 (Unlock)** | `F_UNLCK` | 설정된 록을 해제 |

### 1.2. `fcntl` 함수
```c
#include <fcntl.h>
int fcntl(int filedes, int cmd, struct flock *ldata);
```
- **`cmd` 종류**
	- `F_GETLK`: `ldata`를 통해 록 상태 정보를 획득
	- `F_SETLK`: 록을 적용(또는 해제)하고 즉시 반환 (이미 잠겨 있으면 대기하지 않고 `-1` 반환, `errno`는 `EACCES` 또는 `EAGAIN`)
	- `F_SETLKW`: 록을 적용하되, 타 프로세스에 의해 봉쇄되면 해제될 때까지 대기(`sleep`)

### 1.3. `struct flock` 구조체
| 타입      | 필드         | 설명                                            |
| :------ | :--------- | :-------------------------------------------- |
| `short` | `l_type`   | 록의 유형 (`F_RDLCK`, `F_WRLCK`, `F_UNLCK`)       |
| `short` | `l_whence` | 변위 기준 위치 (`SEEK_SET`, `SEEK_CUR`, `SEEK_END`) |
| `off_t` | `l_start`  | `l_whence`로부터의 시작 오프셋(offset)                 |
| `off_t` | `l_len`    | 록을 적용할 영역의 길이(length)                         |
| `pid_t` | `l_pid`    | `F_GETLK` 호출 시 해당 영역을 잠근 프로세스의 PID 저장         |

## 2. 시스템 V IPC
**시스템 V IPC**
- *유닉스 시스템 V 버전에서 도입한 3가지 IPC 메커니즘이다.*
1. **메시지 큐** (Message Passing)
2. **공유 메모리** (Shared Memory)
3. **세마포어** (Semaphore)

### 2.1. IPC 설비 키 (Facility Key)
- 파일 이름처럼 IPC 객체를 식별하기 위해 사용하는 숫자 (자료형: `key_t`)
- **`ftok()`**: 파일 경로와 식별자 값을 IPC 키로 변환하는 함수
```c
key_t ftok(const char *path, int id);
```

### 2.2. 공통 IPC 연산 구조
| 구분         | 생성 및 접근 연산 | 제어 연산    | 특화 연산             | 제거 명령어             |
| ---------- | ---------- | -------- | ----------------- | ------------------ |
| **메시지 큐**  | `msgget`   | `msgctl` | `msgsnd`/`msgrcv` | `ipcrm -q <msgid>` |
| **공유 메모리** | `shmget`   | `shmctl` | `shmat`/`shmdt`   | `ipcrm -m <shmid>` |
| **세마포어**   | `semget`   | `semctl` | `semop` p/v 연산    | `ipcrm -s <semid>` |

**생성 및 접근 (`get` 연산)**
- 파일의 `create` / `open`과 유사
- 결과로 **IPC facility identifier**를 반환 (파일 디스크립터 `fd`와 유사하지만 시스템 내에서 고유하다)

**제어 연산 (`ctl` 연산)**
- 상태 정보 조회(`IPC_STAT`), 설정 변경(`IPC_SET`), 객체 삭제(`IPC_RMID`) 등

**특화 연산**
- 각 IPC 기법별 고유 연산

### 2.3. 공통 플래그 (`permflags`)
- `IPC_CREAT`: IPC 객체가 없으면 새로 생성 (이미 존재하면 덮어쓰지 않고 기존 객체에 접근)

- `IPC_EXCL`: `IPC_CREAT`와 함께 사용 시 객체가 이미 존재하면 실패(`-1` 반환)하여 중복 생성을 방지

### 2.4. 상태 자료 구조 및 허가 구조 (`ipc_perm`)
- 각 IPC 객체가 생성될 때 해당 facility마다 상태 구조체가 하나씩 생성된다.

- 모든 IPC 상태 구조체는 공통 접근 권한 구조체인 `ipc_perm`을 포함:
	- `uid_t cuid` / `gid_t cgid`: IPC 객체 생성자의 UID / GID
	- `uid_t uid` / `gid_t gid`: 유효(effective) UID / GID
	- `mode_t mode` (교재 표기 `umode`): 접근 권한(permissions)

## 3. 메시지 큐
```mermaid
flowchart LR
    A["송신 프로세스"] -->|"msgsnd() 메시지 전송"| Q[("커널 메시지 큐<br/>(타입 + 본문)")]
    Q -->|"msgrcv() 메시지 수신"| B["수신 프로세스"]
```

**메시지 큐** (Message Passing)
- **메시지**: 문자나 바이트의 열
- **메시지 큐 (Message Queue)**: `msgget`으로 생성되는 메시지 전송 통로

### 3.1. 주요 함수
1. **큐 생성 및 접근 (`msgget`)**
```c
int msgget(key_t key, int permflags);
```
- `key`로 식별되는 메시지 큐를 생성/접근하고
- 메시지 큐 식별자(`mqid`) 반환

2. **메시지 송신 (`msgsnd`)**
```c
int msgsnd(int mqid, const void *message, size_t size, int flags);
```
- `mqid`가 가리키는 큐에 메시지를 추가
- **메시지 템플릿**
	- 첫 필드는 반드시 `long mtype`이어야 하며,
	- 그 뒤에 메시지 본문(`mtext`)이 온다.
```c
struct mymsg {
    long mtype;             /* message type */
    char mtext[SOMEVALUE];  /* message text */
};
```

3. **메시지 수신 (`msgrcv`)**
```c
int msgrcv(int mqid, void *message, size_t size, long msg_type, int flags);
```
- `mqid`가 가리키는 큐에서 메시지를 읽고, **읽은 메시지는 큐에서 제거**
- **`msg_type` 동작 방식**
	- `msg_type == 0`: 큐의 첫 번째 메시지 수신
	- `msg_type > 0`: `mtype`이 `msg_type`과 일치하는 첫 메시지 수신
	- `msg_type < 0`: `|msg_type|` 이하의 `mtype` 중 가장 작은 값을 갖는 메시지 수신 (우선순위 큐 구현에 활용)
- **주요 `flags`**
	- `IPC_NOWAIT`: 조건에 맞는 메시지가 없거나 큐가 가득 찼을 때 대기하지 않고 즉시 반환 (non-blocking)
	- `MSG_NOERROR`: 수신 메시지가 지정 크기보다 클 경우 오류 없이 초과분을 절단(truncate)

4. **메시지 큐 제어 (`msgctl`)**
```c
int msgctl(int mqid, int command, struct msqid_ds *msq_stat);
```
- **목적**
	- 상태 정보 획득, 큐 관련 제한 변경, 큐 제거
- **`command`**
	- `IPC_STAT`: 큐의 상태 정보를 `msq_stat`에 저장
	- `IPC_SET`: 큐에 대한 제어 변수 값 지정
	- `IPC_RMID`: 메시지 큐 삭제
- **`msqid_ds` 주요 필드**
	- `msg_perm`, `msg_qnum`(메시지 수), `msg_qbytes`(최대 바이트 수), `msg_lspid`(마지막 송신 PID), `msg_lrpid`(마지막 수신 PID), `msg_stime`, `msg_rtime`, `msg_ctime`

## 4. 공유 메모리
```mermaid
flowchart TB
    subgraph User["사용자 영역"]
        A["프로세스 A"]
        B["프로세스 B"]
    end
    subgraph Memory["커널 / 물리 메모리"]
        M[("공유 메모리<br/>(Shared Memory)")]
    end
    
    A <-->|"매핑 후 직접 읽기/쓰기"| M
    B <-->|"매핑 후 직접 읽기/쓰기"| M
```

**공유 메모리** (Shared Memory)
- 두 개 이상의 프로세스가 **물리적 메모리의 일부를 직접 공유**하는 기법
- 세 가지 고급 IPC 기법(Message Passing, Semaphore, Shared Memory) 중 가장 ==효율적==
- 자체 동기화 기능이 없으므로 필요 시 세마포어 등과 함께 사용하여 ==동기화== 처리

**사용 흐름**
- `shmget` (생성/접근) → `shmat` (부착) → 데이터 읽기/쓰기 → `shmdt` (분리) → `shmctl` (제거)

### 4.1. 주요 함수
1. **공유 메모리 생성 및 접근 (`shmget`)**
```c
int shmget(key_t key, size_t size, int permflags);
```
- `size` 크기의 공유 메모리 영역을 생성/접근하고 식별자(`shmid`) 반환

2. **공유 메모리 부착 (`shmat`)**
```c
void *shmat(int shmid, const void *daddr, int shmflags);
```
- 생성된 공유 메모리 영역을 호출 프로세스의 **논리적 주소 공간에 부착(attach)**
- **`daddr`**
	- `NULL`: 시스템이 사용 가능한 첫 주소에 자동 부착
	- `NULL`이 아닐 때: 지정된 주소 또는 그 근처 주소에 부착
- **`shmflags`**
	- `SHM_RDONLY`: 읽기 전용으로 부착
	- `SHM_RND`: 부착 주소를 페이지 경계에 맞춘다.

3. **공유 메모리 분리 (`shmdt`)**
```c
int shmdt(const void *memptr);
```
- 공유 메모리 세그먼트를 프로세스의 논리적 주소 공간에서 분리(detach)

4. **공유 메모리 제어 (`shmctl`)**
```c
int shmctl(int shmid, int command, struct shmid_ds *shm_stat);
```
- `command`: `IPC_STAT` (상태 조회), `IPC_SET` (설정 변경), `IPC_RMID` (공유 메모리 삭제)

## 5. 세마포어
**세마포어** (Semaphore)
- 프로세스 간 동기화 및 **임계 영역(Critical Section)** 보호를 위한 정수 변수(`sem`)

**기본 연산**
- **`p(sem)` / `wait(sem)`**: `sem != 0`이면 `sem--`, `0`이면 `0`이 아닐 때까지 대기 후 감소
- **`v(sem)` / `signal(sem)`**: `sem++`, 대기 큐에 프로세스가 있으면 첫 번째 프로세스를 재시작

> [!tip] System V (1983) vs. POSIX (1988)
> semop()의 `p()` 연산 (proberen; 시도하다) → `sem_wait()`
> semop()의 `v()` 연산 (verhogen; 증가시키다) → `sem_post()`

**임계 영역 보호 패턴**
- `p(sem)` → 임계 영역 수행 → `v(sem)`

### 5.1. 주요 함수
1. **세마포어 집합 생성 및 접근 (`semget`)**
```c
int semget(key_t key, int nsems, int permflags);
```
- `nsems`개의 세마포어(`Index 0` ~ `nsems - 1`, 각각 `semval` 보유)로 구성된 **세마포어 집합**을 생성/접근하고 식별자(`semid`) 반환

2. **세마포어 제어 (`semctl`)**
```c
int semctl(int semid, int sem_num, int command, union semun ctl_arg);

union semun {
    int val;
    struct semid_ds *buf;
    unsigned short *array;
};
```
- `sem_num`
	- 집합 내 특정 세마포어를 지정하는 인덱스
- **`command` 분류**
	- **표준 IPC 기능**
		- `IPC_STAT`: 상태 정보를 `ctl_arg.buf`에 저장
		- `IPC_SET`: 소유권과 허가 지정
		- `IPC_RMID`: 시스템에서 해당 세마포어 집합 삭제
	- **단일 세마포어 연산**
		- `GETVAL`: `semval` 반환
		- `SETVAL`: `semval`을 `ctl_arg.val`로 설정
		- `GETPID`: 가장 최근 접근한 프로세스의 `sempid` 반환
		- `GETNCNT`: 세마포어 값이 현재보다 커지기를 대기하는 프로세스 수(`semncnt`) 반환
		- `GETZCNT`: 세마포어 값이 `0`이 되기를 대기하는 프로세스 수(`semzcnt`) 반환
	- **전체 세마포어 연산**
		- `GETALL`: 집합 내 모든 `semval`을 `ctl_arg.array`에 저장
		- `SETALL`: `ctl_arg.array` 값으로 집합 내 모든 `semval` 설정

3. **세마포어 연산 수행 (`semop`)**
```c
int semop(int semid, struct sembuf *op_array, size_t num_ops);
```
- `num_ops`: 수행할 `sembuf` 연산 배열의 개수
```c
struct sembuf {
    unsigned short sem_num;
    short sem_op;
    short sem_flg;
};
```
- `sem_num`: 세마포어 집합 내 인덱스
- `sem_op`: 수행할 동작 지정
	- **음수**: `p()` 연산 (자원 획득 / 값 감소)
	- **양수**: `v()` 연산 (자원 반환 / 값 증가)
	- **`0`**: `semval`이 `0`이 될 때까지 대기
- `sem_flg`:
	- `IPC_NOWAIT`: non-blocking 모드
	- `SEM_UNDO`: 프로세스 종료 시 해당 프로세스가 변경한 세마포어 값을 자동 복원

## 6. IPC 관리 명령어 (`ipcs`, `ipcrm`)
`ipcs`
- 현재 시스템에 존재하는 IPC 설비(Message Queues, Shared Memory, Semaphores)의 상태 정보(`T`, `ID`, `KEY`, `MODE`, `OWNER`, `GROUP`)를 출력

`ipcrm`
- 시스템으로부터 IPC 설비를 직접 제거
