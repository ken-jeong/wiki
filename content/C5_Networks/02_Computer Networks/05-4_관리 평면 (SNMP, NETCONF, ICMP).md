---
aliases:
  - "05_네트워크 계층: 제어 평면"
type:
  - Lecture
tags:
  - 3-2/컴퓨터네트워크
draft: false
date: 2026-12-03
prev:
  - "[[05-3_SDN 제어 평면]]"
next:
---
## 1. ICMP
> **ICMP**(Internet Control Message Protocol, 인터넷 제어 메시지 프로토콜; 프로토콜 번호 `1`)

### 1.1. 개요 및 구조
**역할**
- 호스트와 라우터 간에 네트워크 계층의 상태 정보를 교환하기 위한 프로토콜
- **에러 보고**: 도달 불가능한 호스트·네트워크·포트·프로토콜 등 오류 통보

**계층 위치**
- IP 상위 계층에 위치하며, ICMP 메시지는 IP 데이터그램에 캡슐화되어 전송

**메시지 구성**
- `Type`, `Code` 필드와 함께 에러를 유발한 원본 IP 데이터그램의 처음 8바이트를 포함

### 1.2. 주요 ICMP 메시지 (Type / Code)
| Type | Code | 설명                               |
| :--- | :--- | :------------------------------- |
| 0    | 0    | Echo reply (`ping` 응답)           |
| 3    | 0    | Destination network unreachable  |
| 3    | 1    | Destination host unreachable     |
| 3    | 2    | Destination protocol unreachable |
| 3    | 3    | Destination port unreachable     |
| 3    | 6    | Destination network unknown      |
| 3    | 7    | Destination host unknown         |
| 4    | 0    | Source quench (혼잡 제어용, 현재 미사용)   |
| 8    | 0    | Echo request (`ping` 요청)         |
| 9    | 0    | Route advertisement              |
| 10   | 0    | Router discovery                 |
| 11   | 0    | TTL expired                      |
| 12   | 0    | Bad IP header                    |

### 1.3. ping
> #3-2/컴퓨터네트워크/출제

- ICMP 요청을 보내, 응답으로 대상 서버 도달 여부 및 응답 속도를 확인한다.
```
ping -c 3 google.com

PING google.com (142.250.21.101): 56 data bytes
64 bytes from 142.250.21.101: icmp_seq=0 ttl=110 time=39.938 ms
64 bytes from 142.250.21.101: icmp_seq=1 ttl=110 time=37.622 ms
64 bytes from 142.250.21.101: icmp_seq=2 ttl=110 time=39.309 ms

--- google.com ping statistics ---
3 packets transmitted, 3 packets received, 0.0% packet loss
round-trip min/avg/max/stddev = 37.622/38.956/39.938/0.978 ms
```
- 패킷 크기, IP 주소, 시퀀스 번호, 홉 카운트, 패킷 왕복 시간
- 보낸 패킷 수, 받은 패킷 수, 패킷 손실률
- 패킷 왕복 시간의 최소/평균/최대/==표준편차== 

### 1.4. traceroute
- 목적지까지의 경로 및 병목 구간을 확인한다.
- Linux/macOS(`traceroute`): UDP
- Windows(`tracert`): ICMP
```
traceroute google.com

traceroute to google.com (142.250.21.101), 64 hops max, 40 byte packets
1 192.168.45.1 (192.168.45.1) 7.828 ms 8.912 ms 10.666 ms
2 192.168.55.1 (192.168.55.1) 6.661 ms 3.966 ms 3.180 ms
3 * * *
```
- 홉 순서, 호스트 이름 (IP 주소), 응답 시간(왕복, RTT) 측정 1~3회
	- 특정 홉에서 응답 시간이 급격히 늘어나면 해당 구간이 지연(병목) 지점이다.
- `* * *`은 라우터가 응답을 차단했거나 타임아웃된 표시이다.
	- 다음 홉이 정상 출력되면 실제 통신에는 문제가 없는 경우가 많다.

#### ICMP 활용 원리
1. **탐색 패킷 전송**
	- 발신지가 목적지로 일련의 UDP 세그먼트를 전송
	- (첫 세그먼트 `TTL=1`, 다음 `TTL=2` 순으로 증가시키며 각 단계마다 3개의 probe 전송)

2. **중간 라우터 응답**
	- $n$번째 데이터그램이 $n$번째 라우터에 도달하면 TTL 만료로 폐기되며,
	- 라우터는 발신지로 ICMP 메시지(`type 11, code 0` — TTL expired)를 반환 (라우터 이름과 IP 주소 포함)

3. **RTT 측정**
	- 발신지는 ICMP 메시지를 수신할 때마다 왕복 시간(RTT)을 기록

4. **정지 조건**
	- UDP 세그먼트가 최종 목적지에 도착하면 목적지가 `port unreachable` ICMP 메시지(`type 3, code 3`)를 반환하며,
	- 발신지가 이를 수신하면 종료

## 2. 네트워크 관리 개요
### 2.1. 정의 및 필요성
**네트워크 관리**(Network Management)
- 실시간 운영 성능 및 서비스 품질(QoS) 요구 사항을 합리적인 비용으로 충족하기 위해 하드웨어·소프트웨어의 배포 및 통합과 모니터링, 테스트, 조사(polling), 구성, 분석, 평가, 네트워크 및 요소 리소스 제어를 수행하는 활동

**필요성**
- 자율 동작하는 시스템(AS)은 상호 작용하는 수천 개의 하드웨어·소프트웨어 요소로 구성된 복잡한 시스템이므로 지속적인 모니터링과 제어가 필수적

### 2.2. 네트워크 구성 관리 요소
| 구성 요소                                    | 설명                                                                     |
| :--------------------------------------- | :--------------------------------------------------------------------- |
| **관리 서버 (Managing Server / Controller)** | 네트워크 관리자가 사용하는 중앙 관리 애플리케이션                                            |
| **피관리 장치 (Managed Device)**              | 구성 가능한 하드웨어·소프트웨어 요소를 갖춘 관리 대상 장비. 내부에 관리 서버와 통신하는 **에이전트(Agent)**가 동작 |
| **데이터 (Data)**                           | 피관리 장치의 상태·구성 데이터, 작동 데이터, 장치 통계 등                                     |
| **네트워크 관리 프로토콜**                         | 관리 서버가 장치를 조회·구성·관리하거나, 장치가 관리 서버에 데이터와 이벤트를 알리기 위해 사용하는 프로토콜          |

### 2.3. 네트워크 운영자의 관리 접근 방식
| 접근 방식                            | 특징                                                                                                      |
| :------------------------------- | :------------------------------------------------------------------------------------------------------ |
| **CLI (Command Line Interface)** | 운영자가 개별 장치에 직접 접속하여 명령어를 입력하거나 스크립트를 실행                                                                 |
| **SNMP / MIB**                   | SNMP를 이용해 개별 장치의 관리 데이터(MIB)를 탐색하고 설정                                                                   |
| **NETCONF / YANG**               | 보다 추상화된 방식으로 네트워크 전반의 **다중 장치 구성 관리**에 중점 (YANG: 데이터 모델링 언어, NETCONF: 원격 장치 간 YANG 호환 작업을 지원하는 통신 프로토콜) |

### cf. 주요 네트워크 진단 명령어
#### nslookup (Name Server Lookup)
- 도메인-IP 변환 결과를 확인한다.
- DNS (기본 UDP 53, 응답이 크면 TCP 53)
```
nslookup google.com 8.8.8.8

Server: 8.8.8.8
Address: 8.8.8.8#53

Non-authoritative answer:
Name: google.com
Address: 142.251.119.113
```
- 상단 **`Server` / `Address`**: 질의를 처리한 DNS 서버 정보이다.
- `Non-authoritative answer`: 캐시된 DNS 응답이라는 뜻으로 정상이다.
- 하단 **`Name` / `Address`**: 조회한 도메인에 연결된 실제 IP 주소이다.

#### netstat (Network Statistics)
- 열린 포트 및 현재 네트워크 연결 상태를 확인한다.
- 별도 통신 프로토콜 없음 (OS의 TCP/UDP 소켓 상태 조회)

- 프로토콜, Recv-Q, Send-Q, 내 로컬 IP 주소 및 포트, 상대 IP 주소 및 포트
- TCP 연결 상태: `LISTEN`(포트가 열려 접속 대기 중), `ESTABLISHED`(정상 연결 중), `TIME_WAIT`(연결 종료 후 대기 상태)

#### curl (Client for URLs; see URL)
- 웹 서버 응답 본문 및 상태 코드를 확인한다.
	- 기본 실행 시 서버가 내려준 응답 본문(HTML, JSON 등)을 그대로 출력한다.
	- `-i` 또는 `-v` 옵션을 추가하면 HTTP 상태 코드(`200 OK` 정상, `404` 리소스 없음, `500` 서버 오류 등)와 요청·응답 헤더, TLS 연결 과정을 함께 확인할 수 있다.
- HTTP/HTTPS (그 외 FTP, SFTP, SMTP 등 지원)

## 3. SNMP
> **SNMP** (Simple Network Management Protocol, 단순 네트워크 관리 프로토콜)

### 3.1. 동작 모드
MIB 정보를 전달하기 위한 두 가지 방식을 제공
- ==Request / Response 모드==(161): 관리 서버가 피관리 장치(에이전트)에 요청(`request`)을 보내고 응답(`response`)을 받는 질의-응답 방식
- ==Trap 모드==(162): 피관리 장치(에이전트)가 예외 상황 발생 시 관리 서버에 `trap message`를 능동적으로 전송하는 방식

### 3.2. 메시지 종류
| 메시지 종류                                             | 방향         | 기능                                        |
| :------------------------------------------------- | :--------- | :---------------------------------------- |
| `GetRequest` / `GetNextRequest` / `GetBulkRequest` | 관리자 → 에이전트 | 데이터 요청 (단일 데이터 인스턴스, 리스트의 다음 데이터, 블록 데이터) |
| `SetRequest`                                       | 관리자 → 에이전트 | MIB 값 설정                                  |
| `Response`                                         | 에이전트 → 관리자 | 관리자의 요청에 대한 응답                            |
| `Trap`                                             | 에이전트 → 관리자 | 관리자에게 예외 사항 정보 전송                         |

### 3.3. 메시지 형식 (SNMP PDU)
**Message types 0–3** (Get / Set / Response 계열)
- `PDU type (0-3)`
- **Get/set header**: `Request ID`, `Error Status (0-5)`, `Error Index`
- **Variables to get/set**: 조회/설정 대상 `Name`, `Value` 쌍 목록

**Message type 4** (Trap)
- `PDU type 4`
- **Trap header**: `Enterprise`, `Agent Addr`, `Trap Type (0-7)`, `Specific code`, `Time stamp`
- **Trap info**: 이벤트 관련 `Name`, `Value` 쌍 목록

### 3.4. MIB와 SMI
**MIB (Management Information Base)**
- 관리 대상 장치의 작동 데이터(및 일부 구성 데이터)의 집합으로, 대상 장치의 MIB 모듈에 저장 (RFC에 정의된 다수의 표준·벤더 MIB 모듈 존재)

**SMI (Structure of Management Information)**
- MIB 데이터를 정의하기 위한 데이터 정의 언어

## 4. NETCONF와 YANG
### 4.1. NETCONF 개요
**목표**
- 네트워크 전체에서 여러 장치를 능동적으로 관리 및 구성

**주요 기능** (관리 서버 ↔ 피관리 장치)
- 장치 구성의 검색, 설정, 수정, 활성화
- 여러 장치에 걸친 **원자 커밋(atomic-commit)** 작업 지원
- 운영 데이터·통계 조회 및 장치 알림 구독

**통신 패러다임 및 전송**
- **원격 프로시저 호출(RPC, Remote Procedure Call)** 패러다임 기반
- 프로토콜 메시지는 **XML** 형식으로 인코딩
- **TLS** 등과 같이 안전하고 신뢰성 있는 전송 프로토콜 위에서 교환

### 4.2. NETCONF 세션 흐름
1. **세션 초기화 및 기능 교환 (Capabilities Exchange)**: `<hello>`
2. **작업 요청 및 응답**: `<rpc>` (관리 서버 → 에이전트) / `<rpc-reply>` (에이전트 → 관리 서버)
3. **비동기 이벤트 알림**: `<notification>` (에이전트 → 관리 서버)
4. **세션 종료**: `<close-session>`

### 4.3. 주요 NETCONF 작업
| 작업 (RPC)                                  | 설명                                                                                     |
| :---------------------------------------- | :------------------------------------------------------------------------------------- |
| `<get-config>`                            | 지정된 구성의 전부 또는 일부를 검색 (장치에 여러 구성이 존재할 수 있음)                                             |
| `<get>`                                   | 구성 상태 및 작동 상태 데이터의 전부 또는 일부를 검색                                                        |
| `<edit-config>`                           | 피관리 장치의 지정된 구성(실행 중인 구성 포함)을 변경. 장치의 `<rpc-reply>`에는 `<OK>` 또는 롤백과 함께 `<rpcerror>`가 포함 |
| `<lock>`, `<unlock>`                      | 피관리 장치의 구성 데이터 스토어를 잠금 또는 잠금 해제                                                        |
| `<create-subscription>`, `<notification>` | 구독 종료 시까지 특정 이벤트에 대한 `<notification>`을 피관리 장치에서 관리 서버로 비동기 전송                          |

### 4.4. YANG
**YANG**(Yet Another Next Generation, 또 다른 차세대)
- 네트워크 관리 데이터의 **구조, 구문, 의미**를 지정하는 데이터 모델링 언어 (SNMP의 SMI와 유사한 역할)

**핵심 특징**
- YANG 문서로부터 장치를 기술하는 XML 문서와 기능을 생성하여 NETCONF RPC 메시지에 활용
- 유효한 NETCONF 구성이 만족해야 하는 데이터 간 제약 조건을 표현할 수 있어, 구성의 **정확성과 일관성** 검증 가능

> [!note] SNMP / SMI vs. NETCONF / YANG 비교
> **SNMP / SMI**는 개별 장비의 가벼운 모니터링에 적합한 전통적 방식이며, **NETCONF / YANG**은 다중 장비의 안전한 설정과 자동화에 특화된 현대적 방식
>
> | 구분 | SNMP / SMI | NETCONF / YANG |
> | :--- | :--- | :--- |
> | **핵심 용도** | 개별 장비 모니터링 (상태 조회·장애 알림) | 다중 장비 구성 관리 및 자동화 (CLI 대체) |
> | **데이터 모델** | SMI로 MIB 정의 (숫자 OID 기반, 가독성 낮음) | YANG (설정·상태 분리, 제약 조건 정의, 높은 가독성) |
> | **통신·전송** | UDP 기반, Request-Response·Trap | TCP(SSH/TLS) 기반, RPC·Notification (XML) |
> | **트랜잭션** | 부족 (복잡한 설정 변경에 부적합) | 강력 (사전 검증·원자 커밋·롤백 지원) |
>
> - **SNMP / SMI (전통적 모니터링 중심)**
> 	- UDP 기반으로 동작해 CPU 사용량·트래픽 등 단순 상태 감시에 가볍고 효율적
> 	- 숫자 트리(OID) 구조로 직관성이 떨어지며, 일괄 설정 적용 및 오류 복구 기능이 부족해 실제 설정은 주로 CLI 수작업에 의존
> - **NETCONF / YANG (현대적 설정·자동화 중심)**
> 	- SSH/TLS 위에서 XML로 통신해 보안성·신뢰성이 높고, 변경 가능한 설정(Config)과 읽기 전용 상태(State)를 명확히 구분
> 	- 사전 검증(Validate), 다중 장비 동시 적용(Commit), 롤백(Rollback)을 지원해 Ansible 등 NetDevOps·SDN 자동화 환경에 적합
