---
aliases: []
type:
  - Lecture
tags:
  - 3-2/클라우드컴퓨팅
draft: false
date: 2026-11-25
prev:
  - "[[14_서버리스 함수 (AWS Lambda)]]"
next:
---
AWS SDK와 CLI는 각각 **애플리케이션 코드**와 **터미널 명령줄**에서 AWS 서비스를 제어·자동화하기 위한 도구이며, 로컬 환경에서는 **공유 자격 증명(Shared Credentials)**을 통해 인증한다.

## 1. AWS SDK (Software Development Kit)
### 1.1. 정의 및 역할
- **Software Development Kit(소프트웨어 개발 키트)**의 약자로, 애플리케이션을 만들기 위한 소프트웨어 개발 도구의 집합
- **AWS SDK**는 언어별 API와 도구를 제공하여, 개발 중인 애플리케이션 코드에서 AWS 서비스를 손쉽게 연동·제어할 수 있도록 지원

### 1.2. 지원 언어 및 플랫폼
개발하려는 환경과 프레임워크에 맞는 SDK를 선택하여 사용한다.

| 구분 | 지원 대상 |
| :--- | :--- |
| **일반 언어 / 런타임** | JavaScript, Node.js, Python, Java, PHP, .NET, Ruby, Go, C++ |
| **프론트엔드 웹 (Web)** | JavaScript, React, Angular, Vue, Next.js |
| **모바일 (Mobile)** | Android, iOS, React Native, Ionic, Flutter |

## 2. AWS CLI (Command Line Interface)
### 2.1. 정의 및 역할
- **Command Line Interface(명령행 도구)**의 약자로, 터미널이나 셸에서 명령어를 입력해 실행하는 도구
- **AWS CLI**는 명령줄에서 AWS 리소스를 직접 관리·제어하고, 스크립트를 활용해 반복 작업을 자동화하는 데 사용

### 2.2. AWS가 제공하는 주요 CLI 도구
- **AWS CLI** (기본 통합 명령행 도구)
- **PowerShell Tools**
- **Amazon EC2 API Tools**
- **AWS Elastic Beanstalk CLI**
- **Amazon ECS CLI**
- **AWS Amplify CLI**
- **AWS SAM (Serverless Application Model) CLI**
- **AWS Copilot**

## 3. SDK vs. CLI 비교
| 구분        | AWS SDK                         | AWS CLI                         |
| :-------- | :------------------------------ | :------------------------------ |
| **약자**    | Software Development Kit        | Command Line Interface          |
| **사용 환경** | 애플리케이션 소스 코드 내부                 | 터미널 / 셸 (명령줄)                   |
| **주요 목적** | 애플리케이션과 AWS 서비스 연동              | 리소스 직접 관리 및 스크립트 기반 작업 자동화      |
| **공통 인증** | Shared Credentials(공유 자격 증명) 참조 | Shared Credentials(공유 자격 증명) 참조 |

## 4. 공유 자격 증명 (Shared Credentials)
### 4.1. 정의 및 역할
- 로컬 컴퓨터에 AWS 인증 정보를 파일로 저장해 두고, **AWS SDK와 CLI가 별도 설정 없이 공통으로 참조**해 AWS에 인증할 수 있게 하는 방식

### 4.2. 설정 파일 및 기본 경로
`config`와 `credentials` 파일 중 하나만 생성하여 사용할 수 있다.

| 운영 체제 | 기본 경로 및 파일명 |
| :--- | :--- |
| **Linux / macOS** | `~/.aws/config` 또는 `~/.aws/credentials` |
| **Windows** | `%USERPROFILE%\.aws\config` 또는 `%USERPROFILE%\.aws\credentials` |

### 4.3. 주요 구성요소
- **프로필(Profile)**: 인증 세트를 구분하는 이름 (기본값: `[default]`)
- **리전(`region`)**: 요청을 보낼 AWS 리전 (예: 서울 리전 `ap-northeast-2`)
- **액세스 키 ID(`aws_access_key_id`)** 및 **비밀 액세스 키(`aws_secret_access_key`)**: IAM 사용자에 대해 발급된 인증 키 쌍

## 5. 권한 및 보안 원칙
### 5.1. IAM 권한 연동
- AWS SDK와 CLI는 공유 자격 증명에 연결된 **IAM 사용자의 권한 범위 안에서만** 서비스를 제어할 수 있다
	- 예: `AmazonS3FullAccess` 권한만 부여된 자격 증명으로는 S3만 제어 가능하며, EC2 인스턴스 생성 등은 불가

### 5.2. 보안 및 최소 권한 원칙 (Least Privilege)
**최소 권한 부여**
- 실습용 `FullAccess` 정책 대신, 운영 환경에서는 작업에 꼭 필요한 최소한의 권한만 부여

**비밀 키 보관**
- 비밀 액세스 키는 **최초 생성 시점에만 확인·다운로드** 가능하며 이후 다시 표시되지 않는다

**노출 방지 및 관리**
- 키 값과 `credentials` 파일은 소스 코드, Git 등 버전 관리(공개 저장소), 화면·문서에 절대 노출 금지
- 파일 접근 권한을 제한하고, 키가 불필요해지거나 유출된 경우 즉시 비활성화 및 폐기

## 6. 실습에 등장하는 주요 기술 개념
### 6.1. Node.js / npm 및 JavaScript SDK 구조
- **Node.js**: JavaScript로 네트워크 애플리케이션을 실행할 수 있는 런타임 환경
- **npm (Node Package Manager)**: 프로젝트에 필요한 외부 패키지의 버전과 의존성을 관리하고 설치·삭제하는 도구 (Node.js 설치 시 포함)
- **`package.json`**: 프로젝트 메타데이터, 의존성(`dependencies`), 실행 설정을 관리하는 Node.js 구성 파일
- **ES Module (ESM)**: `package.json`에 `"type": "module"`을 지정해 Node.js에서 `import` 기반 모듈 문법을 활성화
- **모듈형 클라이언트-커맨드 구조**: 필요한 서비스 패키지만 개별 설치(예: `@aws-sdk/client-s3`)하고, 클라이언트(`S3Client`)를 통해 작업별 커맨드 객체(`CreateBucketCommand`, `PutObjectCommand`)를 비동기(`async`/`await`)로 전송

### 6.2. S3 리소스 제어 개념 (CLI 기준)
- **전역 고유성**: S3 버킷 이름은 AWS 전역에서 고유해야 한다
- **비어 있지 않은 버킷 삭제 제한**: 버킷 내부에 객체가 남아 있으면 일반 삭제 시 `BucketNotEmpty` 오류로 실패하므로, 객체를 먼저 비우거나 `--force` 옵션으로 객체와 버킷을 함께 제거
- **주요 S3 명령어 의미**: `ls`(목록 조회), `mb`(make bucket, 버킷 생성), `cp`(copy, 파일 복사/업로드), `rb`(remove bucket, 버킷 삭제)
