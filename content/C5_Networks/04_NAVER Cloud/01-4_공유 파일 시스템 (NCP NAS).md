---
aliases: []
type:
  - Lecture
tags:
  - 2-2/NAVER-Cloud
draft: false
date: 2025-10-18
prev:
  - "[[01-3_블록 스토리지 (NCP Block Storage)]]"
next:
  - "[[02-1_모니터링 (NCP Cloud Insight)]]"
---
> [!tip] 공유 파일 시스템
> - AWS **EFS** (Elastic File System)
> - NCP **NAS** (Network Attached Storage)

> [!summary] 핵심 요약
> - **NAS**는 여러 서버가 네트워크(NFS/CIFS)를 통해 동일한 파일 시스템을 동시에 공유하는 저장공간이다.
> - 각 서버의 로컬 마운트 경로가 달라도 동일한 NAS 볼륨을 마운트하면 같은 파일을 실시간으로 공유하며, ACL로 접근 가능한 서버와 권한을 제어한다.

## 1. 개념과 프로토콜
**NAS**는 여러 서버가 네트워크를 통해 하나의 저장공간에 동시에 접근해 파일을 공유하는 공유 파일 스토리지이다.

```mermaid
flowchart LR
    A["서버 A (Zone 1)"] <-->|"NFS · Read/Write"| N["공유 NAS 볼륨"]
    B["서버 B (Zone 2)"] <-->|"NFS · Read/Write"| N
```

| 구분 | 내용 |
| :--- | :--- |
| **Linux 프로토콜** | **NFS** (Network File System) — `nfs-utils` 패키지 및 `rpcbind` 데몬 필요 |
| **Windows 프로토콜** | **CIFS** (Common Internet File System) |
| **접근 제어**(ACL) | 볼륨에 접근할 수 있는 서버와 권한(Read/Write 등)을 지정 |
| **공유 원리** | 각 서버의 로컬 마운트 경로 이름이 다르더라도 **동일한 NAS 볼륨**을 마운트하면 같은 파일을 실시간으로 공유 |

## 2. Linux NFS 마운트 구성 요소
```sh
# 1. NFS 클라이언트 유틸리티 및 RPC 서비스 준비
yum install nfs-utils -y
systemctl enable --now rpcbind

# 2. NAS 볼륨 마운트
mount -t nfs -o vers=3 <NAS_IP>:/<볼륨명> <마운트_경로>
```

## 3. Block Storage vs. NAS 비교
| 비교 항목 | [[01-3_블록 스토리지 (NCP Block Storage)\|Block Storage]] | NAS |
| :--- | :--- | :--- |
| **저장 방식** | 블록 단위 가상 디스크 | 파일 단위 네트워크 공유 스토리지 |
| **동시 공유** | 단일 서버 전용 연결 | 여러 서버가 동시에 Read/Write 공유 가능 |
| **OS 준비 작업** | 파티션 분할 + 파일 시스템 포맷 + 마운트 | NFS/CIFS 클라이언트 도구 설치 + 네트워크 마운트 |
| **주요 용도** | OS 디스크, 개별 서버의 고속 데이터 저장 | 웹 서버 간 정적 파일·로그·공유 데이터 저장 |
