---
aliases: []
type:
  - Lecture
tags:
  - 2-2/NAVER-Cloud
draft: false
date: 2025-10-25
prev:
  - "[[02-2_로드 밸런서 (NCP Load Balancer)]]"
next:
  - "[[03-1_계정 및 권한 관리 (NCP Sub Account)]]"
---
> [!tip] Auto Scaling
> 필요한 만큼 가상 서버의 수를 자동으로 조절한다.
> - [[06_Auto Scaling (AWS)]]
> - [[02-3_Auto Scaling (NCP)]]

> [!summary] 핵심 요약
> - **Auto Scaling**은 트래픽과 부하 변화에 맞춰 서버 대수를 자동으로 증감(**Scale Out / Scale In**)하고, 비정상 서버를 교체해 서비스 가용성을 유지한다.
> - `내 서버 이미지 + Init Script → Launch Configuration → Auto Scaling Group → Target Group` 구조로 연결되며, 동적 확장은 [[02-1_모니터링 (NCP Cloud Insight)|Cloud Insight]] Event Rule과 연동해 동작한다.

## 1. 확장(Scaling) 이론
### 1.1. 수평 확장 vs 수직 확장
| 방식 | 변경 대상 | 확장 | 축소 |
| :--- | :--- | :--- | :--- |
| **수평 확장** (Horizontal) | 서버 **대수** | **Scale Out**: 서버 추가 | **Scale In**: 서버 감소 |
| **수직 확장** (Vertical) | 단일 서버의 **사양** | **Scale Up**: CPU·메모리 증설 | **Scale Down**: 사양 축소 |

### 1.2. 서버 수 조정 방식
| 조정 방식 | 트리거 기준 | 특징 |
| :--- | :--- | :--- |
| **Manual Scaling** (수동 확장) | 운영자가 최소·기대 용량을 직접 변경 | 테스트나 일회성 증설에 활용 |
| **Dynamic Scaling** (동적 확장) | CPU 사용률 등 모니터링 지표의 임계치 | 부하 변화에 실시간으로 자동 대응 |
| **시간대 · 일정 기반 조정** | 미리 정해 둔 시간·일정(예약 스케줄) | 이벤트·출근 시간 등 예측 가능한 트래픽 패턴에 적합 |

## 2. Auto Scaling 구성요소와 의존 관계
Auto Scaling으로 동일한 환경의 서버를 자동 생성하고 서비스에 투입하려면 아래 네 가지 구성요소가 순서대로 연결된다.

```mermaid
flowchart LR
    source["기준 서버<br/>(앱·설정 완료)"] --> image["내 서버 이미지"]
    image --> launch["Launch Configuration"]
    script["Init Script"] --> launch
    key["인증키 · 서버 사양"] --> launch
    launch --> asg["Auto Scaling Group (ASG)"]
    subnet["Private Subnet"] --> asg
    asg --> instances["자동 생성된 서버들"]
    instances --> targets["ALB Target Group 자동 등록"]
```

| 구성요소 | 역할 |
| :--- | :--- |
| **내 서버 이미지** | 웹 서버·패키지 등이 설치된 기존 서버의 상태를 복제해 둔 기반 이미지 |
| **Init Script** | 새 서버가 부팅될 때 자동으로 실행되는 초기화 셸 스크립트 (시간대 설정, 서비스 재시작, 초기 파일 생성 등) |
| **Launch Configuration** | 서버 이미지, 사양, Init Script, 인증키 등 **서버 생성 규칙을 묶은 템플릿** |
| **Auto Scaling Group (ASG)** | 서버 수(용량), 배치 Subnet, 헬스 체크, Target Group 연동, 확장 정책을 통합 관리하는 단위 |

> [!note] Init Script 실행 시점
> Init Script는 **서버 최초 생성·부팅 시 1회 실행**된다. 따라서 스크립트 안에서 `$(date)` 등으로 생성한 HTML 내용은 서버 생성 시점의 값이 고정 기록된다.

## 3. ASG 주요 설정 파라미터
| 항목 | 개념과 역할 |
| :--- | :--- |
| **최소 / 최대 용량** | ASG가 유지할 서버 수의 하한과 상한 |
| **기대 용량 (Desired)** | ASG가 현재 목표로 삼아 유지하려는 서버 대수 |
| **쿨다운 (Cooldown)** | 한 번의 스케일링 작업 후 다음 스케일링이 연속 발동되는 것을 막기 위한 대기 시간 |
| **헬스 체크 보류 기간** | 신규 서버가 부팅되고 초기화(Init Script 등)를 마칠 때까지 헬스 체크 실패 판정을 유예하는 시간 |
| **헬스 체크 유형** | 서버 정상 여부를 판단할 기준 (서버 자체 상태 또는 **로드 밸런서 Health Check**) |

> [!important] 쿨다운 vs 헬스 체크 보류 기간
> 두 설정 모두 시간(예: 300초)으로 지정하지만 목적이 다르다. **쿨다운**은 과도한 반복 확장을 방지하고, **헬스 체크 보류 기간**은 갓 생성된 서버가 준비되기 전에 비정상으로 오판·교체되는 것을 방지한다.

## 4. Dynamic Auto Scaling 동작 흐름
동적 확장은 **Cloud Insight(감지) → Auto Scaling 정책(증설) → ALB Target Group(트래픽 투입)**의 연동으로 완성된다.

```mermaid
flowchart TD
    load["ASG 서버에 부하 발생"] --> metric["Cloud Insight가 CPU 지표 관찰"]
    metric --> condition{"임계치 조건 충족?<br/>(예: CPU 1분 평균 80% 이상)"}
    condition -->|"아니요"| metric
    condition -->|"예"| event["Event Rule 발동"]
    event --> notify["통보 대상자에게 알림 발송"]
    event --> policy["확장 정책 실행 (Scale Out)"]
    policy --> launch["Launch Configuration으로 서버 생성"]
    launch --> init["Init Script 실행 및 웹 서비스 준비"]
    init --> target["Target Group 등록 · Health Check 통과"]
    target --> traffic["ALB가 정상 서버로 트래픽 분산"]
```

## 5. 핵심 구분 및 주의 사항
- **Scale Out과 Scale In 정책은 별개**: 확장(Scale Out) 정책만 설정해 둔 상태에서는 부하가 줄어들어도 서버가 자동으로 축소(Scale In)되지 않는다. 자동 축소에는 별도의 축소 조건과 정책이 필요하다.

- **ASG 서버 수 vs Target Group 수**: Target Group에는 ASG가 관리하는 서버 외에 수동 등록한 기존 서버가 함께 포함될 수 있으므로, ASG 대수와 Target Group의 전체 Target 수는 구분해 파악해야 한다.

- **서버 생성 ≠ 즉시 서비스 투입**: 새 서버가 실제 요청을 처리하려면 `서버 생성 → Init Script 완료 → Target Group 등록 → Health Check 정상` 단계를 모두 통과해야 한다.

- **클라우드 운영 도구별 책임 요약**:
	- **Cloud Insight**: 자원 지표 수집 및 임계치 조건 판단
	- **Auto Scaling**: 정책에 따른 서버 대수 자동 조정 및 비정상 서버 교체
	- **Load Balancer**: 정상 서버로 클라이언트 요청 분산
	- **WMS**: 외부 URL 기준 웹 서비스 응답·장애 감시
	- **Notification Recipient**: 알림 수신자 관리
