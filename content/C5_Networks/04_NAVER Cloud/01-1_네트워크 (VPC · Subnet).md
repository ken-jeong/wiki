---
aliases: []
type:
  - Lecture
tags:
  - 2-2/NAVER-Cloud
draft: false
date: 2025-10-18
prev:
  - "[[00_NAVER Cloud OT]]"
next:
  - "[[01-2_가상 서버 (NCP Server)]]"
---
> [!summary] 핵심 요약
> - **VPC**는 클라우드 안에 만드는 고객 전용 격리 네트워크이며, **Subnet**은 VPC를 가용 영역(Zone)과 용도(Public·Private·LB·NAT)에 따라 나눈 하위 네트워크이다.
> - **ACG**는 서버 단위의 **Stateful** 방화벽이고, **Network ACL**은 서브넷 단위의 **Stateless** 방화벽이다.
> - **Private Subnet**의 서버는 외부에서 직접 접속할 수 없으므로, Public 서버(Bastion)를 경유해 접근한다.

## 1. VPC와 Subnet
### 1.1. 핵심 구성 요소
| 개념 | 역할 |
| :--- | :--- |
| **VPC** (Virtual Private Cloud) | 클라우드 내에 생성하는 고객 전용의 논리적으로 격리된 사설 네트워크 |
| **Subnet** | VPC의 IP 주소 공간을 가용 영역(Zone)과 용도에 따라 분할한 하위 네트워크 |
| **Public Subnet** | 외부 인터넷과 통신하는 리소스(공인 IP를 가진 서버 등)를 배치하는 서브넷 |
| **Private Subnet** | 외부 직접 접근을 차단하고 내부 통신용 서버·DB 등을 배치하는 서브넷 |
| **ACG** (Access Control Group) | 서버(인스턴스) 단위로 네트워크 접근 규칙을 제어하는 가상 방화벽 |
| **Network ACL** (NACL) | 서브넷 단위로 네트워크 접근을 제어하는 방화벽 |

### 1.2. RFC 1918 사설 IP 대역
VPC를 구성할 때는 인터넷과 충돌하지 않는 표준 사설 IP(RFC 1918) 대역을 사용한다.

| CIDR | 주소 범위 |
| :--- | :--- |
| `10.0.0.0/8` | `10.0.0.0` ~ `10.255.255.255` |
| `172.16.0.0/12` | `172.16.0.0` ~ `172.31.255.255` |
| `192.168.0.0/16` | `192.168.0.0` ~ `192.168.255.255` |

### 1.3. 가용 영역(Zone) 및 용도별 서브넷 설계
하나의 VPC(`10.0.0.0/16` 예시)는 고가용성을 위해 여러 가용 영역(KR-1, KR-2)으로 나누고, 각 영역 안에서 리소스 역할별로 서브넷을 분리한다.

```mermaid
flowchart TB
    V["VPC (예: 10.0.0.0/16)"]
    V --> Z1["KR-1 (Zone 1)"]
    V --> Z2["KR-2 (Zone 2)"]

    Z1 --> P1["Public 일반 서버용"]
    Z1 --> R1["Private 일반 서버용"]
    Z1 --> L1["Load Balancer 전용 (Public · Private)"]
    Z1 --> N1["NAT Gateway 전용 (Public)"]

    Z2 --> P2["Public 일반 서버용"]
    Z2 --> R2["Private 일반 서버용"]
    Z2 --> L2["Load Balancer 전용 (Public · Private)"]
    Z2 --> N2["NAT Gateway 전용 (Public)"]
```

| 서브넷 용도 | 역할 |
| :--- | :--- |
| **Public 일반** | 공인 IP를 부여해 외부 요청이나 관리자 접속을 받는 서버 배치 |
| **Private 일반** | 외부 노출을 막아야 하는 내부 서버·WAS·DB 배치 |
| **Load Balancer 전용** | Public 또는 Private 로드 밸런서를 배치하기 위한 전용 대역 |
| **NAT Gateway 전용** | Private 서버가 외부 인터넷으로 나갈 때 경유하는 NAT Gateway 배치용 |

> [!note] 서브넷 용도 구분
> LB용·NAT용 서브넷은 해당 리소스가 배치될 네트워크 공간을 미리 확보하는 역할이며,
> 서브넷 생성만으로 로드 밸런서나 NAT Gateway가 자동 생성되는 것은 아니다.

## 2. 네트워크 접근 제어: Stateful vs. Stateless
방화벽이 연결 상태(세션)를 기억하는지 여부에 따라 **Stateful**과 **Stateless**로 구분한다.

| 구분 | 상태 저장(Stateful) | 상태 비저장(Stateless) |
| :--- | :--- | :--- |
| **동작 원리** | 연결 상태(세션)를 기억하여 응답 트래픽을 자동 허용 | 세션 정보를 저장하지 않고 모든 패킷을 독립적으로 검사 |
| **규칙 설정** | Inbound 규칙만 허용하면 해당 연결의 Outbound는 자동 허용 | Inbound와 Outbound 규칙을 각각 명시적으로 설정 필요 |
| **적용 단위** | 서버(인스턴스) 단위 | 서브넷(Subnet) 단위 |
| **대표 서비스** | NCP **ACG**, AWS **Security Group** | **Network ACL (NACL)** |

- 일반적으로 기본 NACL을 유지하면서,
- 서버별 **ACG(Stateful)**를 통해 SSH(22), HTTP(80) 등 필요한 포트와 출발지 IP를 세밀하게 제어한다.

## 3. Private 서버 접속과 네트워크 진단
### 3.1. Public 경유 접속 (Bastion 구조)
Private Subnet의 서버는 공인 IP가 없어 외부에서 직접 SSH로 접속할 수 없다.
따라서 외부 접속이 가능한 **Public 서버를 경유**하거나 클라우드의 서버 접속 콘솔을 이용한다.

```mermaid
flowchart LR
    U["사용자"] -->|"SSH (공인 IP)"| P["Public 서버 (Bastion)"]
    P -->|"SSH (사설 IP)"| M["Private 서버"]
```

### 3.2. VPC 격리와 기본 네트워크 진단 도구
서로 다른 VPC는 기본적으로 논리적으로 격리되어 있어, 별도의 VPC 연결(Peering 등)·라우팅·접근 제어 설정 없이는 사설 IP 간 통신이 이루어지지 않는다.
네트워크 도달 여부와 패킷 수신 여부는 다음 도구로 진단한다.

| 명령어 | 역할 |
| :--- | :--- |
| `ping <대상 IP>` | ICMP 요청을 보내 대상 서버의 네트워크 응답 여부 확인 |
| `tcpdump -nni eth0 icmp -vvv` | 지정한 네트워크 인터페이스(`eth0`)로 도착하는 ICMP 패킷을 실시간 캡처·관찰 |
