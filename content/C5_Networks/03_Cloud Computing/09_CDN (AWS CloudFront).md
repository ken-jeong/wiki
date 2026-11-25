---
aliases: []
type:
  - Lecture
tags:
  - 3-2/클라우드컴퓨팅
draft: false
date: 2026-11-11
prev:
  - "[[08_객체 스토리지 (AWS S3)]]"
next:
  - "[[10_DNS (AWS Route 53)]]"
---
> [!tip] CDN
> 오리진의 콘텐츠를 전 세계 엣지 로케이션에 캐시하여 사용자에게 빠르게 전달한다.
> - AWS **CloudFront**
> - NCP **Global Edge**

## 1. CloudFront와 CDN
### 1.1. 개념 및 원리
- **CDN (Content Delivery Network, 콘텐츠 전송 네트워크)**: 콘텐츠를 전 세계 사용자에게 빠르게 전송하기 위한 네트워크
- **Amazon CloudFront**: AWS에서 제공하는 CDN 서비스
- **동작 원리 (캐싱, Caching)**: 원본 데이터를 전 세계 곳곳의 **엣지 로케이션(Edge Location)**에 캐싱해 두고, 사용자 요청 시 가장 가까운 엣지 로케이션에서 캐시된 데이터를 응답해 전송 속도를 높인다

### 1.2. 주요 특징
- **성능 가속**: 이미지, HTML 등의 콘텐츠를 캐싱하여 빠른 응답 제공
- **전 세계 엣지 로케이션**: 글로벌 곳곳에 분산된 캐시 서버 활용
- **글로벌 고속 백본 네트워크**: AWS 전용 고속 네트워크를 통한 안정적인 데이터 전송
- **데이터 전송 비용 절감**: AWS 서비스 ↔ CloudFront 간 데이터 전송 무료
- **기본 DDoS 방어 제공**: AWS Shield Standard 무료 포함

## 2. AWS 글로벌 인프라와 보안
### 2.1. 엣지 로케이션 (Edge Location)
- CloudFront 같은 CDN 서비스에서 **원본 데이터가 캐싱되는 서버가 위치한 거점**

**AWS 글로벌 인프라 규모**
- 교재 기준: 리전 31개 / 가용 영역 99개 / 엣지 로케이션 400개 이상
- 최신 업데이트 기준 (2025년 11월 약): 리전 39개 / 가용 영역 124개 / 엣지 로케이션 750개 이상

### 2.2. AWS Shield Standard
- AWS에서 실행되는 애플리케이션을 보호하는 DDoS 방어 서비스
- CloudFront 사용 시 **L3·L4 계층의 DDoS 보호**가 추가 비용 없이 기본 포함된다

## 3. 핵심 구성요소 (기본 용어)
| 용어      | 영문           | 설명                                                                                             |
| :------ | :----------- | :--------------------------------------------------------------------------------------------- |
| **배포**  | Distribution | CloudFront의 가장 기본적인 단위. 각 배포마다 고유의 도메인이 부여되며, **Route 53**(AWS DNS 서비스)을 통해 직접 구입한 도메인과 연결 가능. |
| **오리진** | Origin       | CloudFront가 원본 파일을 가져오는 위치. 기본값은 **Amazon S3**이며, **EC2**, **ELB**, **외부 서버** 등으로 커스텀 설정 가능.   |

### 3.1. 요청 처리 구조
```text
[클라이언트 요청] ⇄ [CloudFront (CDN / Edge Location)] ⇄ [S3 등 (Origin)]
```
- 클라이언트가 오리진(예: S3)에 직접 접근하는 것이 아니라, CloudFront 배포를 경유하여 콘텐츠를 전달받는 구조

## 4. 배포 주요 설정 및 보안·확장 개념
### 4.1. 원본 액세스 제어 (OAC, Origin Access Control)
- 오리진(S3)에 접근할 수 있는 권한을 제어하는 권장 보안 설정
- **목적**: 사용자의 S3 객체 URL **직접 접근을 차단(`AccessDenied`)**하고, 지정된 **CloudFront 배포를 통해서만** S3 객체에 접근하도록 제한

**S3 버킷 정책 연동 핵심 요소**
- `Principal`: `cloudfront.amazonaws.com` (CloudFront 서비스 주체 허용)
- `Action`: `s3:GetObject` (읽기 전용 권한 부여)
- `Resource`: `<버킷 ARN>/*` (`/*`를 포함해 버킷 내 모든 객체에 정책 적용)
- `Condition (AWS:SourceArn)`: 특정 CloudFront 배포 ARN을 지정하여 해당 배포의 요청만 허용

### 4.2. 캐시 및 응답 설정
- **기본 캐시 동작 (Default Cache Behavior)**: 뷰어 프로토콜 정책(HTTP/HTTPS), 허용 HTTP 메서드 등 캐시가 동작하는 규칙을 정의
- **기본값 루트 객체 (Default Root Object)**: 사용자가 특정 파일 경로 없이 CloudFront 배포의 기본 도메인 URL로 접속했을 때 기본적으로 반환할 시작 문서(객체)

### 4.3. 확장 및 보안 연동 기능
- **함수 연결 (Function Associations)**: 캐시 동작(요청/응답) 시점에 **CloudFront Functions** 또는 **Lambda@Edge** 함수를 호출해 엣지 단에서 로직을 실행하는 기능
- **AWS WAF (Web Application Firewall)**: 웹 애플리케이션을 다양한 보안 취약점으로부터 보호하는 방화벽 기능(유료 옵션)

## 5. 캐시 동작 확인 (`X-Cache` 응답 헤더)
브라우저의 HTTP 응답 헤더(`X-Cache`)를 통해 요청이 엣지 캐시에서 처리되었는지 확인할 수 있다.

| 상태 | `X-Cache` 헤더 값 | 의미 |
| :--- | :--- | :--- |
| **Cache Miss** | `Miss from cloudfront` | 엣지 로케이션에 캐시된 데이터가 없어(주로 첫 요청) 오리진에서 원본 데이터를 가져와 응답한 상태. |
| **Cache Hit** | `Hit from cloudfront` | 엣지 로케이션에 이미 캐싱된 데이터를 사용하여(반복 요청) 오리진을 거치지 않고 빠르게 응답한 상태. |

## 6. 배포 수명 주기(삭제) 특징
- CloudFront 배포는 활성 상태에서 즉시 삭제할 수 없다
- 삭제하려면 반드시 먼저 **비활성화(Disable)**를 실행하고, 전 세계 엣지 로케이션에 상태 변경이 반영될 때까지 기다린 후 비활성화가 완료된 상태에서 삭제해야 한다
