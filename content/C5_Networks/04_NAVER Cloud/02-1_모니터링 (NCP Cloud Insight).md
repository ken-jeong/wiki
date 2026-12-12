---
aliases: []
type:
  - Lecture
tags:
  - 2-2/NAVER-Cloud
draft: false
date: 2025-10-25
prev:
  - "[[01-4_공유 파일 시스템 (NCP NAS)]]"
next:
  - "[[02-2_로드 밸런서 (NCP Load Balancer)]]"
---
> [!tip] 메트릭 모니터링
> - [[12_모니터링 (AWS CloudWatch)]]
> - [[02-1_모니터링 (NCP Cloud Insight)]]

> [!summary] 핵심 요약
> - **Cloud Insight**는 CPU·메모리·네트워크 등 **인프라 자원 지표**를 감시하고 Event Rule로 자동 대응(알림, [[02-3_Auto Scaling (NCP)|Auto Scaling]] 등)을 트리거한다.
> - **WMS**는 별도 Agent 없이 URL·시나리오 기반으로 **사용자 관점의 웹 서비스 응답과 장애**를 관찰한다.
> - 오픈 소스 생태계에서는 **Exporter → Prometheus(수집·저장) → Grafana(시각화)** 조합이 대표적이다.

## 1. 모니터링의 두 관점: Cloud Insight vs. WMS
인프라 자원이 정상이어도 웹 서버 프로세스가 중단되면 사용자는 서비스 장애를 겪는다.
따라서 **자원 관점**(Cloud Insight)과 **서비스 응답 관점**(WMS)을 함께 모니터링한다.

| 구분 | Cloud Insight | WMS (Web service Monitoring System) |
| :--- | :--- | :--- |
| **관찰 관점** | 인프라 자원 (서버 내부 상태) | 사용자 체감 웹 서비스 품질 (외부 응답) |
| **관찰 대상** | CPU·메모리·네트워크·스토리지 등 성능·운영 지표 | HTTP 응답 상태, 오류 여부, 지역별 응답 지연 |
| **구성 방식** | 감시 리소스, 메트릭, 임계 조건, 이벤트 액션 | 대상 URL, 모니터링 지역·주기, 시나리오, 알림 조건 |
| **Agent 필요 여부** | 서비스별 기본/상세 모니터링 설정 | **Agentless** (별도 설치·코드 수정 없이 URL 기반 감시) |
| **시각화** | 시계열 대시보드, 기간별 지표 조회 | 지역별(국내·해외 등) 응답 시간 및 장애 이력 |
| **대표 연동 액션** | SMS·이메일 알림, Integration, Cloud Functions, **Auto Scaling 정책** | 장애 조건 충족 시 SMS·이메일 알림 발송 |

## 2. Cloud Insight 핵심 개념
- **지표**(Metric): CPU 사용률, 메모리, 네트워크 트래픽 등 시계열로 수집되는 리소스 상태 수치이다.
- **상세 모니터링 & Extended Metric**: 기본 지표 외에 더 세밀한 성능·운영 지표를 확인하려면 상세 모니터링을 활성화하거나 콘솔·API에서 Extended Metric 수집을 설정한다.
- **Event Rule**: `감시 대상 + 메트릭 + 임계 조건 + 실행 액션`을 하나로 묶은 규칙이다. 조건이 충족되면 알림 발송이나 [[02-3_Auto Scaling (NCP)|Auto Scaling 정책]] 실행으로 이어진다.
- **Notification Recipient**: Cloud Insight나 WMS에서 발생한 장애·임계치 알림(SMS·이메일)을 수신할 대상자(그룹)를 중앙에서 관리한다.

> [!note] 부하 테스트 개념 (`stress`)
> `stress --cpu 2`에서 숫자 `2`는 **CPU 부하를 생성하는 작업자(Worker) 프로세스 수**를 의미하며, CPU 사용률 2%를 뜻하지 않는다.

## 3. WMS 장애 감지 흐름
WMS는 지정된 주기로 대상 URL에 HTTP 요청을 보내 정상 응답 여부를 검증한다.
웹 서비스가 외부에서 정상 응답하려면 서버 내부에서 웹 데몬(예: Nginx)이 실행 중이어야 할 뿐 아니라,
**ACG에서 HTTP(TCP 80) 인바운드 트래픽이 허용**되어 있어야 한다.

```mermaid
sequenceDiagram
    participant wms as WMS
    participant web as 웹 서버 (Nginx)
    participant recipient as 통보 대상자
    wms->>web: 등록한 URL 주기적 검사
    web-->>wms: 정상 HTTP 응답
    Note over web: 프로세스 중단 또는 HTTP 오류 발생
    wms->>web: URL 재검사
    web--xwms: 정상 응답 불가
    wms->>wms: 장애 발생 조건 · 발송 기준 충족 판단
    wms-->>recipient: SMS 또는 이메일 알림 발송
```

## 4. 오픈 소스 모니터링 아키텍처
클라우드 네이티브 환경에서는 **Prometheus**와 **Grafana** 조합이 널리 쓰인다.

| 도구 | 역할 | 핵심 특징 |
| :--- | :--- | :--- |
| **Exporter** | 서버·DB·애플리케이션의 지표를 수집 가능한 형식으로 노출 | 대상 시스템별로 다양한 Exporter 존재 |
| **Prometheus** | 메트릭을 수집·저장하고 시계열 데이터를 조회·분석 | Pull 방식으로 Exporter의 지표를 수집 |
| **Grafana** | 여러 데이터 소스를 연결해 대시보드로 시각화 | Prometheus 등과 연동해 운영 상태를 한눈에 파악 |

```mermaid
flowchart LR
    systems["서버 · 애플리케이션 · DB"] --> exporters["Exporter"]
    exporters -->|"메트릭 수집"| prometheus["Prometheus<br/>(시계열 저장·조회)"]
    prometheus --> grafana["Grafana<br/>(대시보드 시각화)"]
    grafana --> operator["운영자 상태 파악"]
```

## 5. 핵심 점검 포인트
**자원 상태와 서비스 상태의 분리**
- 서버의 CPU·메모리 지표(Cloud Insight)가 정상이어도 웹 서버 프로세스가 중단되거나 HTTP 오류가 발생하면 WMS가 장애를 감지한다.

**도구별 책임 구분**
- **Cloud Insight**: 인프라 지표 수집 및 임계치 기반 이벤트·액션 트리거
- **WMS**: 외부 URL·시나리오 기반 웹 서비스 응답 및 지연 모니터링
- **Notification Recipient**: 알림 수신 대상자 관리
