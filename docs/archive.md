# Archive 노트 동기화와 배포 구조

```mermaid
flowchart LR
    V[Obsidian Vault] -->|copy.sh| C[content/]
    C -->|Git에 반영| R[v4 브랜치]
    R --> A[GitHub Actions]
    A -->|Quartz 빌드| P[public/]
    P --> G[GitHub Pages]
```

1. [동기화 스크립트](../copy.sh)는 기존 `content/`에서 `.gitkeep`을 제외한 내용을 먼저 삭제한다. [동기화 전](../README.md#노트-동기화)에 원본 경로와 백업을 확인한다.
2. 스크립트는 폴더 이름과 관계없이 `draft: false`인 Markdown 파일을 복사한다. 커밋 전에 공개할 노트와 별도로 추가한 첨부 파일을 확인한다.
3. [배포 워크플로](../.github/workflows/deploy.yml)는 `v4` 푸시 또는 수동 실행 시 [Quartz 설정](../quartz.config.ts)에 따라 사이트를 빌드하고 `public/`을 게시한다. [Quartz 내부 구조](advanced/architecture.md)에서 변환과 페이지 생성 과정을 확인할 수 있다.
