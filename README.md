# Archive

## 소개

[개인 학습·기술 노트](https://ken-jeong.github.io/wiki/)를 Markdown으로 작성하고 웹에 게시합니다.

[시작하기](#시작하기) · [사용 방법](#사용-방법) · [테스트](#테스트) · [관련 문서](#관련-문서)

### 핵심 기능

- Obsidian에서 `draft: false`로 표시한 Markdown 노트를 폴더 구조 그대로 가져옵니다.
- 폴더와 태그를 탐색하거나 검색으로 필요한 노트를 찾습니다.
- 그래프와 백링크로 연결된 노트를 따라가며 링크 미리보기로 내용을 확인합니다.

### 주요 화면

![노트 그래프 뷰](assets/graph-view.png)

## 기술 스택

Quartz 4를 사용합니다. 로컬과 CI에서는 [Node.js 24.24.0](mise.toml)과 [pnpm 12.29.0](package.json)을 사용합니다.

### 아키텍처

Quartz가 Markdown 노트를 정적 사이트로 빌드하고 GitHub Actions가 GitHub Pages에 게시합니다. [노트 동기화와 배포 구조](docs/archive.md)

## 시작하기

저장소 루트에서 `mise install`과 `mise run setup`을 순서대로 실행합니다. [작업 목록](mise.toml)은 `mise tasks`로 확인하고 기본 검사는 `mise run check`로 실행합니다.

### 로컬 실행

`content/`에 노트와 홈 페이지(`index.md`)를 추가하고 저장소 루트에서 실행합니다.

```bash
pnpm install --frozen-lockfile
pnpm run quartz build --serve
```

## 사용 방법

### 노트 동기화

> 기존 `content/` 내용은 `.gitkeep`을 제외하고 삭제됩니다. 이미지 등 첨부 파일은 별도로 복사해야 합니다.

`copy.sh`의 `SRC`를 Obsidian vault 경로로 설정하고 실행하면 `draft: false`인 Markdown 문서를 가져옵니다.

```bash
./copy.sh
```

### 주요 파일

- `content/`: 공개할 Markdown 노트
- `quartz.config.ts`: 사이트 정보, 테마, 플러그인 설정
- `quartz.layout.ts`: 화면 레이아웃
- `quartz/styles/custom.scss`: 사용자 정의 스타일

### 배포

배포용 파일은 `pnpm run quartz build`로 `public/`에 생성합니다.
`v4` 브랜치에 푸시하거나 Actions에서 `Deploy to GitHub Pages`를 직접 실행하면 배포됩니다.
Settings → Pages → Source는 `GitHub Actions`로, `quartz.config.ts`의 `baseUrl`은 `ken-jeong.github.io/wiki`로 설정합니다.

## 테스트

저장소 루트에서 타입과 서식을 검사하고 테스트를 실행합니다.

```bash
pnpm run check
pnpm test
```

## 관련 문서

[Quartz 설정](docs/configuration.md) · [빌드](docs/build.md) · [호스팅](docs/hosting.md)

### 라이선스

Quartz 소스 코드는 [MIT License](LICENSE.txt)를 따릅니다. 노트 재배포에는 별도 허가가 필요합니다.
