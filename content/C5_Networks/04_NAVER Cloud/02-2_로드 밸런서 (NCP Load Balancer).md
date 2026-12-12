---
aliases: []
type:
  - Lecture
tags:
  - 2-2/NAVER-Cloud
draft: false
date: 2025-10-25
prev:
  - "[[02-1_모니터링 (NCP Cloud Insight)]]"
next:
  - "[[02-3_Auto Scaling (NCP)]]"
---
> [!tip] 로드 밸런서
> 클라이언트 요청을 여러 가상 서버에 분산하여, 처리량과 서비스 가용성을 높인다.
> - [[05_로드 밸런서 (AWS ELB)]] (Elastic Load Balancing)
> - [[02-2_로드 밸런서 (NCP Load Balancer)]]

> [!summary] 핵심 요약
> - **로드 밸런서**는 단일 진입점으로 들어온 트래픽을 여러 정상 서버에 분산해 처리량과 가용성을 높인다.
> - **Listener**는 요청을 받는 입구(프로토콜·포트), **Target Group**은 요청을 전달할 서버 집합, **Health Check**는 대상 서버의 정상 여부를 판별하는 장치이다.

## 1. 로드 밸런서 종류
처리하는 네트워크 계층과 프로토콜에 따라 세 가지 유형으로 구분한다.

| 종류 | 프로토콜 | 주요 특성 |
| :--- | :--- | :--- |
| **NLB** (Network Load Balancer) | TCP | 전송 계층 기반, 대용량 네트워크 트래픽을 고속 분산 |
| **NPLB** (Network Proxy Load Balancer) | TCP / TLS | 프록시 방식으로 TCP·TLS 연결을 중계·분산 |
| **ALB** (Application Load Balancer) | HTTP / HTTPS | 응용 계층(L7) 기반, HTTP 요청 내용을 해석해 유연하게 분기 |

## 2. 요청 분산 알고리즘
로드 밸런서는 설정된 알고리즘에 따라 요청을 보낼 대상 서버를 선택한다.

| 알고리즘 | 선택 기준 | 특징 |
| :--- | :--- | :--- |
| **Round Robin** | 등록된 서버에 순서대로 요청 배정 | 구현이 단순하며 균일한 서버 환경에 적합 |
| **Least Connection** | 현재 활성 연결 수가 가장 적은 서버 선택 | 요청 처리 시간 편차가 클 때 부하 균형에 유리 |
| **Source IP Hash** | 클라이언트 IP의 해시 값으로 대상 서버 고정 | 같은 클라이언트가 동일 서버에 연결되도록 유지 |

> [!note] 알고리즘과 서버 자원
> 로드 밸런서가 항상 CPU 사용률이 가장 낮은 서버를 자동으로 선택하는 것은 아니며,
> 실제 분산은 설정된 알고리즘(순서·연결 수·IP 해시)에 따라 결정된다.

## 3. 핵심 구성 요소와 트래픽 흐름
```mermaid
flowchart TB
    client["클라이언트"] -->|"HTTP 80"| alb["Public LB Subnet: ALB Listener"]
    alb --> tg["Target Group"]
    tg -->|"HTTP 80"| s1["웹 서버 1"]
    tg -->|"HTTP 80"| s2["Private Subnet: 웹 서버 2"]
    tg -->|"HTTP 80"| s3["Private Subnet: 웹 서버 3"]
    alb -.->|"Health Check"| s1
    alb -.->|"Health Check"| s2
    alb -.->|"Health Check"| s3
```

| 구성 요소 | 핵심 역할 |
| :--- | :--- |
| **Load Balancer** | 클라이언트 요청의 단일 진입점. 전용 LB Subnet에 배치되며 Public/Private 네트워크 선택 가능 |
| **Listener** | 외부 요청을 수신하는 입구(프로토콜 및 포트 지정, 예: `HTTP / 80`) |
| **Target Group** | Listener가 받은 요청을 전달할 대상 서버(Target)들의 집합 |
| **Health Check** | Target의 정상 응답 여부를 주기적으로 검사하여, 비정상 서버를 제외하고 정상 서버로만 트래픽 전달 |

## 4. 핵심 점검 포인트
- **보안 아키텍처 이점**: 실제 웹 서버를 **Private Subnet**에 배치하고 **Public ALB**만 외부에 노출하면, 서버에 공인 IP를 부여하지 않고도 안전하게 웹 서비스를 제공할 수 있다.
- **세 요소의 역할 구분**: `Listener(입구)` → `Target Group(대상 집합)` → `Health Check(정상 서버 선별)`의 순서로 요청이 전달된다.
