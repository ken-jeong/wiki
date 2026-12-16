---
aliases: []
type:
  - Lecture
tags:
  - 3-1/운영체제
draft: false
date: 2026-04-01
prev:
  - "[[02_OS Overview]]"
next:
  - "[[04_Thread]]"
---
## 0. 운영 체제의 기본 요구조건
> 운영 체제는 프로세스 관리를 위해 다음 사항을 충족해야 한다.

**인터리빙**(Interleaving)
- 여러 프로세스를 번갈아 수행하여
- 처리기(CPU) 이용률을 극대화하고 적절한 응답 시간을 제공

**자원 할당**
- 교착 상태(Deadlock)를 회피하며,
- 우선순위 등의 특정 정책에 맞게 자원을 할당

**통신 및 생성 지원**
- [[05_파이프 IPC|IPC]]와 사용자 프로세스 생성을 지원하여
- 응용 프로그램의 구조화를 도움

## 1. 프로세스란?
|        **프로그램**(Program)        |         **프로세스**(Process)          |
| :-----------------------------: | :--------------------------------: |
|         단순한 코드 파일인 프로그램         | 실행 중인 프로그램(a program in execution) |
|                -                |     수행 중인 프로그램의 인스턴스(instance)     |
| 디스크에 저장된 수동적 개체(passive entity) |  처리기에 할당되는 활동의 단위(active entity)   |

> 멀티프로그래밍과 시분할 시스템의 핵심 개념
> 구조적으로 프로그램 코드, 데이터, 스택, 프로세스 정보로 구성

- **프로세스 구성 요소**(Element)
	- 식별자, 상태, 우선순위, 프로그램 카운터, 메모리 포인터, 문맥 데이터, I/O 상태 정보, 어카운팅 정보

## 2. 프로세스 상태(Process States)
### 2.1. 2-state Model
![|500](https://media.geeksforgeeks.org/wp-content/uploads/20250426121014152349/Two-State-process-model.webp)

- **수행**(Running)과 **비수행**(Not-running) 두 가지 상태만 존재
	- 비수행 프로세스들은 큐(queue)에서 대기

	- *OS는 큐에 있는 PCB 포인터를 관리하며 디스패치(Dispatch)를 수행한다.*

### 2.2. 5-state Model
![|500](https://avcton.github.io/attachments/Abraham-Silberschatz-Operating-System-Concepts-10th-2018-P147-20230917192548-20230917192548-97ae1i3.png)

|     상태      |        설명        |
| :---------: | :--------------: |
|   생성(New)   | 프로세스가 막 만들어진 상태  |
|  준비(Ready)  |   실행 대기 중인 상태    |
| 수행(Running) |  CPU에서 실행 중인 상태  |
| 블록(Blocked) | 이벤트(I/O 등) 대기 상태 |
|  종료(Exit)   |    실행 완료된 상태     |

- **주요 상태 전이**
	- 생성→준비 (승인)
	- 준비→수행 (디스패치)
	- 수행→준비 (시간만료/선점)
	- 수행→블록 (이벤트 대기)
	- 블록→준비 (이벤트 발생)

### 2.3. 스와핑 & 보류(Suspended) 상태
- **스왑-아웃**(swap-out)
	- 메모리 부족 시 프로세스 이미지를 디스크의 스왑 공간으로 내보낸다.
- **스왑-인**(swap-in)
	- 다시 메모리로 불러온다.

> 이에 따라 Ready/Suspend, Blocked/Suspend 상태가 추가된다.

- **프로세스 생성 이유**
	- 새로운 일괄처리 작업, 대화형 로그온, OS가 서비스 제공, 기존 프로세스에 의한 생성(spawn)

- **프로세스 종료 이유**
	- 정상 완료, 시간 한도 초과, 메모리 부족, 경계범위 위반, 보호 오류, 산술 오류, 부모 종료 등

### 2.4. 7-state Model
![[7-state_Process_Model.png]]
```mermaid
%%{init: {"flowchart": {"nodeSpacing": 28, "rankSpacing": 38, "padding": 12}}}%%
graph TB
    C(["생성 · Created"])
    T(["종료 · Terminated"])
    subgraph MM ["주기억 장치 · Main Memory"]
        R(["준비 · Ready"])
        RUN(["실행 · Running"])
        B(["대기 · Blocked"])
    end
    subgraph SW ["보조기억장치 · Swap Space"]
        RS(["준비 / 보류<br/>Ready Suspended"])
        BS(["대기 / 보류<br/>Blocked Suspended"])
    end
    C -->|"Admit"| R
    C -->|"Admit"| RS
    R -->|"Dispatch"| RUN
    RUN -->|"시간 만료 · 선점"| R
    RUN -->|"Exit"| T
    RUN -->|"I/O 요청 · 이벤트 대기"| B
    B -->|"I/O 완료 · 이벤트 발생"| R
    R -->|"Swap out"| RS
    RS -->|"Swap in"| R
    B -->|"Swap out"| BS
    BS -->|"Swap in"| B
    BS -->|"I/O 완료 · 이벤트 발생"| RS
    classDef good fill:#DCFCE7,stroke:#15803D,color:#14532D
    class RUN good
    classDef warn fill:#FEF3C7,stroke:#B45309,color:#78350F
    class B,BS warn
```

- *메모*
	- Ready: CPU를 할당받으면 바로 동작 가능한 집합
	- Dispatch: 고르는 작업 - CPU 스케줄링, 디스패처가 작업
	- Blocked Suspended: 준비 안 된 Blocked를 먼저 내려보내는게 유리하다.

## 3. 프로세스 기술(Process Description)
### 3.1. OS 제어 구조
- OS는 각 프로세스와 자원의 현재 상태를 관리하기 위해 네 종류의 테이블을 유지한다.
	1. **메모리 테이블**: 주기억 장치 및 2차 메모리 할당 정보, 가상 메모리 관리 정보
	2. **I/O 테이블**: I/O 장치 할당 및 전송에 필요한 정보
	3. **파일 테이블**: 디스크 내파일 위치, 상태, 속성 정보
	4. **프로세스 테이블**: 프로세스 위치 및 PCB 속성 정보

### 3.2. 프로세스 메모리 레이아웃
운영 체제가 실행 중인 프로그램(프로세스)에게 가상 메모리를 할당할 때 논리적으로 구분해 놓은 구조다.

> 프로그램 → 메모리: 프로세스 이미지 (낮은 주소에서 높은 주소 순서)

| 영역 | 저장 내용 | 할당 시기 | 해제 시기 |
| :---: | :---: | :---: | :---: |
| **코드 영역** | 프로그램의 읽기 전용 기계어 명령어 | 프로그램 시작 | 프로그램 종료 |
| **데이터 영역** | 전역 변수, 정적 변수 | 프로그램 시작 | 프로그램 종료 |
| **힙 영역** | 동적 할당 변수 | 런타임 | 런타임 |
| *Free Area* | *사용 가능한 여유 메모리 공간* | *-* | *-* |
| **스택 영역** | 지역 변수, 매개변수, 반환 값 등 | 함수 호출 | 함수 종료 |
| **커널 영역** | PCB(PID, 프로세스 상태, CPU 레지스터, PC 등) | 프로세스 생성 | 프로세스 종료 |

#### (1) 코드 영역 (텍스트 영역)
- 실행할 프로그램의 기계어 명령어(코드)가 저장된다.
- 실행 중 내용이 바뀌면 안 되므로 읽기 전용(Read-Only)으로 설정되며, 여러 프로세스가 같은 프로그램을 실행할 때 메모리 절약을 위해 공유(Share)하기도 한다.

#### (2) 데이터 영역
전역(Global) 변수와 정적(Static) 변수가 저장되며, 초기화 여부에 따라 나뉜다.
- **데이터 세그먼트**: 초깃값이 있는 전역·정적 변수(`int a = 10;`, `static int count = 1;`). 읽기/쓰기 가능.
- **BSS 세그먼트**(Block Started by Symbol): 초기화되지 않았거나 `0`으로 초기화된 전역·정적 변수(`int b;`, `static int count = 0;`). 실행 시 OS가 자동으로 `0`으로 초기화하므로 실행 파일 용량을 줄일 수 있다.

#### (3) 힙 영역
- 런타임(Runtime)에 **동적으로 할당**하고 해제하는 영역이다(`malloc()`/`free()`, `new`/`delete`, 객체 생성 등).
- 낮은 주소에서 높은 주소 방향으로 자라며, 해제하지 않으면 메모리 누수(Memory Leak)가, 과도하게 할당하면 **Heap Overflow**(OOM)가 발생한다.

#### (4) 스택 영역
- **함수 호출** 시 생성되는 스택 프레임이 저장되는 후입선출(LIFO) 영역이다. 높은 주소에서 낮은 주소 방향으로 자라며 힙보다 빠르다.
- ==유저 스택 프레임== 구성: ① **지역 변수**(Local Variable) ② **이전 프레임 포인터**(Saved Base Pointer) ③ **복귀 주소**(Return Address) ④ **인자**(Argument)
- 공간을 초과해 영역을 침범하면 **Stack Overflow**가 발생한다.

#### (5) 커널 영역
- **커널 코드**: 스케줄러, 메모리 관리자(페이징 등), 파일 시스템, 네트워크 프로토콜 스택 등 OS 핵심 코드
- **커널 데이터**: **PCB**(Linux `task_struct`), 가상→물리 주소 변환용 페이지 테이블(Page Table)
- **커널 스택**: 시스템 콜 등으로 커널 모드에 진입했을 때 사용하는 프로세스/스레드별 전용 스택(유저 모드 복귀 주소·스택 포인터 저장)
- **디바이스 드라이버**: 하드웨어를 직접 제어하는 코드

#### 주소 확인 실습
```c
// gcc mem_layout.c -o mem_layout
#include <stdio.h>
#include <stdlib.h>

int glob1, glob2;

void func2() {
    int a, b;
    printf("func2 local : %p, %p\n", (void*)&a, (void*)&b);
}

void func1() {
    int a, b;
    func2();
    printf("func1 local : %p, %p\n", (void*)&a, (void*)&b);
}

int main(void) {
    int a, b;
    void *heap = malloc(16);

    printf("functions   : %p, %p, %p\n", (void*)func2, (void*)func1, (void*)main);
    printf("global      : %p, %p\n", (void*)&glob1, (void*)&glob2);
    printf("dynamic     : %p\n", heap);
    func1();
    printf("main local  : %p, %p\n", (void*)&a, (void*)&b);

    free(heap);
    return 0;
}
```

```sh
functions   : 0x5ec316a8b1a9, 0x5ec316a8b1fa, 0x5ec316a8b255
global      : 0x5ec316a8e014, 0x5ec316a8e018
dynamic     : 0x5ec31eb9e2a0
func2 local : 0x7ffccd035f90, 0x7ffccd035f94
func1 local : 0x7ffccd035fb0, 0x7ffccd035fb4
main local  : 0x7ffccd035fd8, 0x7ffccd035fdc
```

### 3.3. PCB
OS가 관리하는 핵심 자료 구조로 다음을 포함한다.
- **프로세스 식별**: PID(자신), PPID(부모), UID(사용자) 등
- **처리기 상태 정보**: 사용자 가시 레지스터, 프로그램 카운터, 조건 코드, 스택 포인터
- **프로세스 제어 정보**: 스케줄링 정보(상태, 우선순위, 이벤트), 프로세스 간 포인터, IPC 정보, 프로세스 권한, 메모리 관리, 자원 이용률

### 3.4. 프로세스 문맥
> [[01-1_프로세스 문맥#4. 프로세스 문맥]]

## 4. 프로세스 제어(Process Control)
### 4.1. 모드 전환
- 대부분의 처리기는 두 가지 실행 모드를 제공한다.
	- **유저 모드**(User Mode): 제한된 권한
	- **커널 모드**(Kernel Mode; System): 특권 명령 실행 가능

- 모드 전환은 서비스 호출, 인터럽트, I/O 인터럽트 등으로 발생한다. *(+ System Call)*

### 4.2. 문맥 전환
> [[01-1_프로세스 문맥#5.3. 문맥 전환]]

> 모드 전환은 현재 프로세스의 상태 변경 없이도 발생할 수 있지만,
> 문맥 전환은 반드시 상태 변경을 수반한다.

**문맥 전환**(Context Switching), 프로세스 교환(Process Switching)
- 현재 실행 중인 프로세스의 문맥(레지스터, 상태 등)을 PCB에 저장하고,
- 새로운 프로세스의 문맥을 복원하여 CPU의 제어권을 완전히 넘기는 작업
- *(+ 오버헤드 발생)*

**문맥 전환 유발 사건**
- 클록 인터럽트: 시간 만료 (수행 → 준비)
- 메모리 폴트: 페이지 부재 시 디스크에서 읽어옴 (수행 → 블록)
- I/O 인터럽트: 입출력 완료 (블록 → 준비)
- 트랩: 오류나 예외 상황 발생
- 슈퍼바이저 호출: 시스템 콜(OS 서비스) 요청 발생

**프로세스 교환 절차**
1. 현재 프로세스(PA)의 처리기 문맥 저장
2. PA의 PCB 갱신
3. PA의 PCB를 적절한 큐에 삽입
4. 실행할 프로세스(PB) 선택
5. PB의 PCB 갱신
6. 메모리 관리 자료 구조 갱신
7. PB의 문맥 복원(restore)

### 4.3. 프로세스 생성 절차
- 유일한 PID 할당
- → 주소 공간 할당
- → PCB 초기화(PC, SP, 우선순위 등)
- → 준비큐에 삽입
- → 관련 자료 구조 생성

## 5. 운영 체제의 실행 방식
> OS가 실행되는 방식은 세 가지이다.

- **(a) 분리된 커널**
	- OS 코드가 특권 모드에서 독립된 개체로 실행

- **(b) 사용자 프로세스 내 실행**
	- 각 프로세스의 주소 공간 안에 OS 기능이 포함되어,
	- OS 코드 실행 시 커널 모드로 전환

- **(c) 프로세스 기반 OS**
	- OS 자체가 시스템 프로세스들의 집합으로 구현되며,
	- 다중 처리기 환경에 유용

## cf. UNIX SVR4 프로세스 관리
> *오래된 것이긴 하지만 참고*

- UNIX SVR4는 **OS가 사용자 프로세스 환경 내에서 실행**되는 모델을 사용하며, **9개의 프로세스 상태**를 정의한다.
	- 사용자 수행, 커널 수행, 메모리 상의 준비, 스왑된 준비, 메모리 상의 수면, 스왑된 수면, 선점, 생성, 좀비

- **주요 프로세스**
	- **pid 0**: swapper (스와퍼 프로세스)
	- **pid 1**: init (초기화 프로세스)

- **프로세스 이미지 구성**
	- 유저 레벨 문맥 (텍스트, 데이터, 사용자 스택, 공유 메모리)
	- 레지스터 문맥 (PC, 처리기 상태 레지스터, 스택 포인터)
	- 시스템 수준 문맥 (프로세스 테이블 항목, U area, 커널 스택)

- 프로세스 생성 - **fork() 동작 순서**
	- 프로세스 테이블 슬롯 할당
	- → PID 할당
	- → 부모 이미지 복사
	- → 파일 참조계수 증가
	- → 자식을 준비 상태로 설정
	- → 부모에게 자식 PID 반환, 자식에게 0 반환
