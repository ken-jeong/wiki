---
aliases: []
type:
  - Lecture
tags:
  - 3-2/UNIX시스템프로그래밍
draft: false
date: 2026-10-26
prev:
  - "[[04_시간 관리]]"
next:
  - "[[06_시스템 V IPC]]"
---
## 요약
> 간접 블록 포인터를 사용하지 않으며,
> 읽기, 쓰기 포인터 필드를 유지한다.

### 1. 익명 파이프
**셸 명령어 수준 익명 파이프** (pipe; `|`)
- ==프로세스 간, 단방향 데이터 통신 채널==
- 한 명령어의 표준 출력(stdout)을 다음 명령어의 표준 입력(stdin)으로 연결한다.

```mermaid
flowchart LR
    Child["자식 (Writer)<br/>p[1] 유지, p[0] 닫음"] -->|"write()"| Pipe[("커널 파이프")]
    Pipe -->|"read()"| Parent["부모 (Reader)<br/>p[0] 유지, p[1] 닫음"]
```
**시스템 콜 수준 익명 파이프** (`pipe(int fd[0/1]);`)
- FD 상속 관계가 있는 프로세스 간, 커널 파이프 버퍼를 통해, 단방향 바이트 스트림으로 통신
- (메시지 경계가 없어, 합쳐지거나 나뉘어 읽힐 수 있음)
```mermaid
flowchart TD
	S1["pipe(fd[])"]
	S2["fork()<br/>FD 상속"]
	
	S1 --> S2
	
	subgraph Parent ["부모 프로세스 (읽기 역할)"]
		direction TB
		P3["(exec()을 위한 FD 복제)<br/>dup2()"]
		P4["close(fd[1])<br/>쓰기 끝 닫기"]
		P5["exec()"]
		P3 --> P4 --> P5
	end
	
	subgraph Child ["자식 프로세스 (쓰기 역할)"]
		direction TB
		C3["(exec()을 위한 FD 복제)<br/>dup2()"]
		C4["close(fd[0])<br/>읽기 끝 닫기"]
		C5["exec()"]
		C3 --> C4 --> C5
	end
	
	S2 --> P3
	S2 --> C3
	
	S6["write() / read()"]
	
	P5 --> S6
	C5 --> S6
	
	S7_EOF["읽기 종료 → EOF<br/>(모든 쓰기 끝 닫힘 + 남은 데이터까지 읽음)"]
	S7_SIG["쓰기 종료 → SIGPIPE<br/>(모든 읽기 끝이 닫힌 파이프에 쓰기 시도)"]
	
	S6 --> S7_EOF
	S6 --> S7_SIG
```

읽기 파이프가 모두 닫혔을 때 쓰기 시도 -> SIGPIPE
쓰기 파이프가 모두 닫혔을 때 읽기 시도 -> EOF

**익명 파이프를 논블로킹 모드로 바꾸기** (`fcntl(fd, F_SETFL, flags | O_NONBLOCK);`)
- 빈 파이프 읽기(-1 반환 후 전역 변수 errno에 EAGAIN 설정)나
- 찬 파이프 쓰기에 블록하지 않는다.
- `flags`는 미리 `fcntl(fd, F_GETFL, 0)`으로 조회

**익명 파이프를 I/O 멀티플렉싱 하기** (`select(nfds, rfds, wfds, efds, timeout);`)
- `nfds`는 최대 번호+1
- 반환되는 집합은 다음 호출에 재사용하면 안 된다.
- select()는 EOF도 읽기 준비된 것으로 본다.

### 2. 네임드 파이프 (FIFO)
> 파일 경로 형식의 이름를 알고 있는 프로세스 간 통신
> 삭제 전까지 영구적으로 존재

**셸 명령어 수준에서 네임드 파이프를 리디렉션하기**
- 예: `mkfifo myfifo`로 생성 후, `echo "hi" > myfifo` 쓰기, `cat < myfifo` 읽기

**라이브러리 수준 네임드 파이프** (`mkfifo()`)
1. `mkfifo(path, mode=0666);`
2. `open(path, flags);` 시스템 콜
	- `O_WRONLY`/`O_RDONLY`: 쓰기/읽기 (읽기/쓰기 쪽이 열릴 때까지 블로킹)
	- `O_WRONLY | O_NONBLOCK`/`O_RDONLY | O_NONBLOCK`: 논블로킹 모드 쓰기/읽기

## 1. 파이프 개요
### 1.1. 정의 및 특징
**파이프 (Pipe)**
- 프로세스 간 **단방향(unidirectional) 통신 채널**
- 파이프를 지나가는 데이터의 흐름은 운영 체제에 의해 **자동적이고 보이지 않게** 처리된다.
- 명령어 수준(`pr doc | lp`)에서 임시 파일(`tmpfile`)을 생성·읽기·삭제하는 과정을 대체하여, ==디스크 I/O 없이 메모리 기반으로 데이터를 전달한다.==

### cf. 컴퓨터 시스템의 전형적인 수행 시간
> 디스크 접근(임시 파일 사용)과 메모리/컨텍스트 스위치 간 속도 차이를 보여주는 배경 지표

| 항목       | 수행 시간                       | 사람의 시간으로 환산 |
| :------- | :-------------------------- | :---------- |
| 프로세서 사이클 | `0.5 ns` (2 GHz)            | 1초          |
| 캐시 접근    | `1 ns` (1 GHz)              | 2초          |
| 메모리 접근   | `15 ns`                     | 30초         |
| 문맥 전환    | `5,000 ns` (`5 μs`)         | 167분        |
| 디스크 접근   | `7,000,000 ns` (`7 ms`)     | 162일        |
| 타임 퀀텀    | `100,000,000 ns` (`100 ms`) | 6.3년        |

## 2. 파이프 생성 및 프로세스 간 연결 구조
### 2.1. 파이프 생성 시스템 콜
**함수 원형**
```c
int pipe(int fd[2]);
```

> 커널 공간에 데이터를 임시 저장할 메모리 버퍼가 생성되고,
> 이 버퍼에 접근할 수 있는 **두 개의 파일 디스크립터**를 배열에 담아 반환한다.

**파일 디스크립터 구성**
- `filedes[0]`: **읽기용 파이프** (read end)
- `filedes[1]`: **쓰기용 파이프** (write end)

> 반환 값은 성공 시 0, 실패 시 -1

### 2.2. `fork()`와 함께 사용하는 구조
1. **생성 직후**
	- `pipe()` 호출 후 `fork()`를 수행하면,
	- 부모와 자식 프로세스 모두 `p[0]`(읽기)과 `p[1]`(쓰기) 파일 기술자를 공유하게 된다.

```mermaid
flowchart TD
    subgraph Fork["fork()를 통한 파일 디스크립터(FD) 상속"]
        direction LR
        subgraph Parent["부모 프로세스 (pipe(p) 호출)"]
            direction TB
            P0["p[0] (읽기 FD)"]
            P1["p[1] (쓰기 FD)"]
        end
    
        subgraph Child["자식 프로세스 (복제됨)"]
            direction TB
            C0["p[0] (읽기 FD)"]
            C1["p[1] (쓰기 FD)"]
        end
    
        P0 -.->|"복사·상속"| C0
        P1 -.->|"복사·상속"| C1
    end
    
    Pipe[("커널 파이프<br/>(동일 파이프 공유)")]
    
    P0 -->|"읽기"| Pipe
    P1 -->|"쓰기"| Pipe
    C0 -->|"읽기"| Pipe
    C1 -->|"쓰기"| Pipe
```

2. **단방향 채널 구성**
	- 통신 방향을 명확히 하고 정상적인 종료(EOF 감지 등)를 위해,
	- 각 프로세스는 **사용하지 않는 쪽의 파일 기술자를 닫는다(`close`)**.
	- 데이터를 보내는 프로세스(예: 자식): `p[0]`을 닫고 `p[1]`에 `write()`
	- 데이터를 받는 프로세스(예: 부모): `p[1]`을 닫고 `p[0]`에서 `read()`

```mermaid
flowchart LR
    subgraph Child["자식 프로세스 (Writer)"]
        direction TB
        C0["p[0] (읽기) ✕<br/>close(p[0])로 닫음"]
        C1["p[1] (쓰기)"]
    end
    
    Pipe[("커널 파이프<br/>(단방향)")]
    
    subgraph Parent["부모 프로세스 (Reader)"]
        direction TB
        P0["p[0] (읽기)"]
        P1["p[1] (쓰기) ✕<br/>close(p[1])로 닫음"]
    end
    
    C1 -->|"write()"| Pipe
    Pipe -->|"read()"| P0
    
    style C0 stroke-dasharray: 5 5
    style P1 stroke-dasharray: 5 5
```

## 3. 파이프의 크기, 블로킹 및 닫기 동작
### 3.1. 파이프의 크기
- 파이프의 버퍼 크기는 **유한**하다.
- POSIX 표준 최소 크기는 **512바이트**이며, 실제 대부분의 시스템은 이보다 훨씬 큰 용량을 제공한다.
	- (`fpathconf(p[0], _PC_PIPE_BUF)`로 확인 가능)

### 3.2. 입출력 블로킹 동작
**파이프가 가득 찼을 때 (`write`)**
- 파이프 용량을 초과할 수 있는 `write`가 시도되면,
- 다른 프로세스가 데이터를 읽어 충분한 공간이 확보될 때까지 쓰기 프로세스의 수행이 일시 중단(block)된다.

```mermaid
flowchart LR
    Start(["write() 시도"])
    Start -->|"Read 열림 + 여유 공간 있음"| OK["정상 쓰기<br/>(파이프에 데이터 기록)"]
    Start -->|"Read 열림 + 파이프 꽉 참"| Block["여유 공간 생길 때까지 블록"]
    Start -->|"Read 파이프 모두 닫힘"| Sig["커널로부터<br/>SIGPIPE 시그널 수신"]
```

**파이프가 비어 있을 때 (`read`)**
- 읽을 데이터가 없으면,
- 데이터가 들어올 때까지 읽기 프로세스가 블록된다.

```mermaid
flowchart LR
    Start(["read() 시도"])
    Start -->|"파이프에 데이터 있음"| OK["정상 읽기<br/>(데이터 반환)"]
    Start -->|"비어있음 + Write 열림"| Block["데이터 쓰일 때까지 블록"]
    Start -->|"비어있음 + Write 모두 닫힘"| EOF["0 반환 (EOF)<br/>통신 종료 인식"]
```

### 3.3. 파이프 닫기(Close) 시 동작
| 상황                   | 동작 결과                                                          |
| :------------------- | :------------------------------------------------------------- |
| **Write 파이프가 닫혔을 때** | 파이프에 대한 `read()`는 파일의 끝(EOF)에 도달한 것과 마찬가지로 **`0`을 반환**한다.      |
| **Read 파이프가 닫혔을 때**  | 해당 파이프에 `write()`를 시도하는 모든 프로세스는 커널로부터 **`SIGPIPE` 시그널**을 받는다. |

> 2026-10-27

## 4. 논블로킹 모드 파이프
파이프 I/O 시 프로세스가 봉쇄(block)되지 않도록 하는 기법이다.

### 4.1. 구현 방법
1. **`fcntl` 사용**
	- 파일 기술자에 `O_NONBLOCK` 플래그를 설정 (`<fcntl.h>`)
	- 호출 형태: `fcntl(fd, F_SETFL, O_NONBLOCK)`

2. **`fstat` 사용**
	- **단일 프로세스**만이 파이프에서 데이터를 읽는 경우에 사용

### 4.2. Non-blocking 상태에서의 동작
- 파이프가 비어 있을 때 `read()`를 호출하면 대기하지 않고 즉시 `-1`을 반환하며, `errno`가 **`EAGAIN`**으로 설정된다.
- 쓰기 파이프가 닫힌 경우에는 동일하게 `0`을 반환한다.

## 5. 다수의 파이프 취급: `select()` 시스템 콜
### 5.1. 개념 및 적용 대상
- **여러 개의 파이프를 동시에 감시·처리(I/O 다중화)**할 수 있는 메커니즘
- 파이프뿐만 아니라 일반 파일, 터미널(표준 입력 등), FIFO, 소켓(socket)에도 사용 가능하다.

### 5.2. 함수 원형 및 매개변수
```c
#include <sys/select.h>

int select(
	int nfds,
	fd_set *readfds,
	fd_set *writefds,
	fd_set *exceptfds,
	struct timeval *timeout
);

void FD_ZERO (        fd_set *set);  /* fds를 모두 0으로 초기화 */
void FD_SET  (int fd, fd_set *set);  /* fds에 특정 fd 추가 */
void FD_CLR  (int fd, fd_set *set);  /* fds에서 특정 fd 제거 */
int  FD_ISSET(int fd, fd_set *set);  /* select() 호출 후, fd에 이벤트가 발생했으면 양수 반환 */

struct timeval {  /* <sys/select.h> */
	time_t      tv_sec;   /* 초 */
	suseconds_t tv_usec;  /* 마이크로초 */
};
```

- `nfds`: 검사해야 할 파일 기술자의 개수 (감시 대상 중 가장 큰 파일 기술자 번호 + 1)

- `readfds`, `writefds`, `errorfds`: 각각 읽기·쓰기·오류 이벤트를 감시할 `fd_set` 비트마스크 포인터
	- `select()` 호출 시 전달된 비트마스크가 이벤트 발생 결과로 덮어씌워지므로, 원본 마스크(`master`)를 따로 두고 매 호출 전 복사본을 넘겨 사용한다.

> [!caution] 주의
> `select()` 호출이 끝나면 인자로 넘긴 `fd_set` 변수의 비트가 이벤트가 발생한 것만 남도록 **변경**된다.
> 따라서 반복문에서 `select()`를 계속 호출할 때는 원본 마스크(`master`)를 따로 보관해 두고 매번 복사(`set = master`)하여 사용해야 한다.

- `timeout`: `struct timeval` (`tv_sec`: 초, `tv_usec`: 마이크로초) 포인터
	- `NULL`: 이벤트가 발생할 때까지 **무기한 blocking**
	- 값이 `0`인 구조체: 대기하지 않고 **즉시 반환** (non-blocking 검사)
	- `0`이 아닌 값의 구조체: **지정된 시간 동안 대기** 후 반환

### 5.3. `fd_set` 비트 조작 매크로
```c
FD_ZERO (        fd_set *fdset);  /* fdset이 가리키는 비트마스크를 0으로 초기화 */
FD_SET  (int fd, fd_set *fdset);  /* 마스크 내 fd에 해당하는 비트를 1로 설정 */
FD_ISSET(int fd, fd_set *fdset);  /* 마스크 내 fd에 해당하는 비트가 설정되어 있는지 확인 */
FD_CLR  (int fd, fd_set *fdset);  /* 마스크 내 fd에 해당하는 비트를 0으로 해제 */
```

## 6. 파이프와 `exec()` 시스템 콜
### 6.1. 핵심 원리
- 프로세스에서 개방되어 있는 파일 기술자는 **`exec` 시스템 콜을 수행한 이후에도 닫히지 않고 유지**된다.

### 6.2. 셸 파이프라인(`ls | wc`) 구성 방식
`exec`으로 각 명령어를 실행하기 전에 **`dup2()`**를 이용해 표준 입출력을 파이프에 연결한다.
- 앞 명령어(`ls`): 표준 출력(`1`)을 쓰기 파이프(`p[1]`)에 연결 → `dup2(p[1], 1)`
- 뒤 명령어(`wc`): 표준 입력(`0`)을 읽기 파이프(`p[0]`)에 연결 → `dup2(p[0], 0)`
- 복제 완료 후 원래 파이프 기술자(`p[0]`, `p[1]`)는 파일 기술자 절약을 위해 모두 `close()`한다.

**프로세스 계층 구조 (`join` 기법)**
1. **Parent(셸)**: `fork()`로 Child 생성 후 `wait()`로 완료 대기
2. **Child (`com2`)**: 파이프 생성 후 다시 `fork()`로 Grandchild 생성, 자신의 `stdin`을 `p[0]`에 연결하여 뒤 명령어 실행
3. **Grandchild (`com1`)**: 자신의 `stdout`을 `p[1]`에 연결하여 앞 명령어 실행

## 7. 네임드 파이프 (FIFO)
### 7.1. 익명 파이프 vs. 네임드 파이프 (FIFO)
| 구분        | 익명 파이프                      | 네임드 파이프 (FIFO)                                 |
| :-------- | :-------------------------- | :--------------------------------------------- |
| **통신 대상** | 부모-자식 등 **관련된 프로세스** 간에만 가능 | 관련 없는 **임의의 두 프로세스** 간 연결 가능                   |
| **지속성**   | 프로세스 종료 시 소멸 (**비영구적**)     | 파일 시스템에 남아 있음 (**영구적**)                        |
| **식별 방식** | 파일 기술자(`filedes[2]`)        | **UNIX 파일 이름** 부여 (파일 유형 `p`, 예: `prw-rw-r--`) |

### 7.2. 생성 방법
**명령어 수준**
```sh
/etc/mknod <파일명> p  # 또는 mkfifo <파일명>

# 예:
echo "hi" > <파일명>
cat < <파일명>
```

**프로그래밍 수준**
```c
int mkfifo(const char *path, mode_t mode);
```

### 7.3. FIFO `open()` 시 블로킹 동작
**기본 `open` (`O_WRONLY`)**
- 다른 프로세스가 읽기용으로 해당 FIFO를 `open()`할 때까지 **block**된다.

**Non-blocking `open` (`O_WRONLY | O_NONBLOCK`)**
- 읽기 프로세스가 없어도 block되지 않고 즉시 오류(`-1`)를 반환한다.
