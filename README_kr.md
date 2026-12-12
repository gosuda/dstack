# DStack

> 바이브는 너무 얕습니다. 스펙은 너무 복잡합니다. 아웃라인이 있으라.

[![GitHub Stars](https://img.shields.io/github/stars/gosuda/dstack?style=flat-square)](https://github.com/gosuda/dstack)
[![Last commit](https://img.shields.io/github/last-commit/gosuda/dstack?style=flat-square)](https://github.com/gosuda/dstack/commits/main)

DStack(이전 이름 Outline-Driven Development)은 LLM 코드 에이전트를 위한 코딩 방법론입니다. 두 가지
실패 사이에 자리합니다. 바이브는 얕아서 재현할 수 없고, 스펙은 경직되어 유지 비용이 큽니다. 버전
관리된 아웃라인이 에이전트가 하는 모든 일의 계약이 되고, 여기에 달콤한(dalcom) 맛을 더합니다.
방법론은 어떤 에이전트든 읽을 수 있는 프롬프트 파일로 이 저장소에 있고,
[The Dalcom Skills](https://github.com/gosuda/The-Dalcom-Skills)가 이를 설치할 수 있는 스킬로
구현합니다.

- **스킬 330개, 플러그인 20개**: The Dalcom Skills 2.2.11 릴리스 기준이며, 한 트리에서 한 번만
  작성합니다.
- **에이전트 8종, 소스 하나**: Claude Code, Codex, Cursor, Grok, Kimi Code, Hermes Agent,
  Antigravity, omp가 같은 플러그인 트리를 읽으므로 에이전트별 저장소를 따로 관리하지 않습니다.
- **Devin 미러**: 이 저장소는 그 트리에서 생성한 모든 스킬을 `.devin/skills/`에 담고 있습니다.
- **프롬프트 크기 세 가지**: `MINIMAL_PROMPT.md`(177줄), `COMPACT_PROMPT.md`(247줄),
  `GENERIC_PROMPT.md`(442줄).

```text
/plugin marketplace add gosuda/The-Dalcom-Skills
/plugin install dstack-core@dstack
/dstack-core:dstack-guide 이 저장소에 기능을 추가하려고 합니다. 어디서 시작해야 하나요?
# dstack-guide는 경로 하나를 답합니다. 어떤 스킬을 어떤 순서로 쓰는지, 각 단계가 무엇을 하는지,
# 먼저 무엇이 있어야 하는지 알려 줍니다. 추천만 하고 직접 실행하지는 않습니다.
```

## 목차

- [설치](#설치)
- [빠른 시작](#빠른-시작)
- [기능](#기능)
- [사용법](#사용법)
- [비교](#비교)
- [개발](#개발)
- [라이선스](#라이선스)

## 설치

사용하는 에이전트에서 `dstack` 마켓플레이스의 기본 플러그인 `dstack-core`를 설치합니다.

### Claude Code

```text
/plugin marketplace add gosuda/The-Dalcom-Skills
/plugin install dstack-core@dstack
```

### Codex

```shell
codex plugin marketplace add gosuda/The-Dalcom-Skills
codex plugin add dstack-core@dstack
```

### Cursor

```shell
cursor-agent plugin marketplace add github.com/gosuda/The-Dalcom-Skills
```

그다음 Cursor 안에서 플러그인을 설치합니다.

```text
/plugin install dstack-core
```

### omp

```shell
omp plugin marketplace add gosuda/The-Dalcom-Skills
omp plugin install dstack-core@dstack
```

### Devin

Devin에는 마켓플레이스 단계가 없습니다. Devin은 `.devin/skills/<skill>/SKILL.md`에서 프로젝트 스킬을
읽고, 이 저장소는 플러그인 트리를 평탄화해 생성한 미러로 모든 스킬을 그 경로에 담고 있습니다. 이
저장소를 복제하면 됩니다.

```shell
git clone https://github.com/gosuda/dstack
```

`.devin/skills/index.json`은 각 스킬이 속한 플러그인과 미러링한 릴리스를 기록합니다.
[.devin/skills/README.md](.devin/skills/README.md)를 참고하십시오.

### 그 밖의 에이전트

Grok, Kimi Code, Hermes Agent, Antigravity는 설치 명령이 각각 다릅니다.
[The Dalcom Skills의 설치 절](https://github.com/gosuda/The-Dalcom-Skills#installation)에 모두
있습니다.

### CLI 도구

프롬프트는 `ast-grep`, `ripgrep`, `fd`, `just` 같은 명령줄 도구를 사용합니다. 전체 목록과 권장 Git
설정, MCP 확장은 [INSTALL.md](INSTALL.md)에 있습니다.

## 빠른 시작

1. 컴퓨터에 있는 모든 지원 에이전트에 기본 플러그인을 설치합니다. Linux와 macOS:

   ```shell
   curl -fsSL https://raw.githubusercontent.com/gosuda/The-Dalcom-Skills/main/install.sh | bash
   ```

   Windows PowerShell:

   ```powershell
   irm https://raw.githubusercontent.com/gosuda/The-Dalcom-Skills/main/install.ps1 | iex
   ```

2. 저장소에서 에이전트를 열고 라우터에게 어디서 시작할지 묻습니다.

   ```text
   /dstack-core:dstack-guide 이 저장소에 기능을 추가하려고 합니다. 어디서 시작해야 하나요?
   ```

`dstack-guide`는 스킬을 잇는 경로 하나를 답합니다. 첫 번째로 이름이 나온 스킬부터 따라가십시오.

## 기능

- 스킬 이름을 모를 때 `dstack-guide`로 상황에 맞는 스킬을 찾습니다.
- 작업하는 영역만 설치합니다. `dstack-core`가 기본이고 나머지 플러그인 19개는 선택입니다.
- 플러그인 없이도 프롬프트 파일 하나로 에이전트에 방법론을 적용합니다.
- `.devin/skills/`의 생성 미러로 Devin에서도 같은 스킬을 씁니다.
- 설계 근거와 추적 모델은 [PHILOSOPHY.md](PHILOSOPHY.md)에서 읽습니다.

자주 추가하는 플러그인:

| 작업 영역 | 추가 |
|---|---|
| 일상적인 코드 변경 | `dstack-code`, `dstack-run` |
| 계획 수립과 작업 분해 | `dstack-planning` |
| 지식 관리와 컨텍스트 유지 | `dstack-knowledge` |

플러그인은 모두 같은 방식으로 설치합니다. 예: `/plugin install dstack-planning@dstack`. 플러그인별
스킬 수가 있는 전체 표는
[The Dalcom Skills의 플러그인 절](https://github.com/gosuda/The-Dalcom-Skills#plugins)에 있습니다.

## 사용법

### 스킬 호출

스킬 이름은 정확해야 합니다. 비슷한 이름으로는 아무것도 불러오지 않습니다.

| 에이전트 | 호출 형태 | 예 |
|---|---|---|
| Claude Code | `/<plugin>:<slug>` | `/dstack-core:dstack-guide` |
| Codex | `$<slug>` | `$dstack-guide` |
| Cursor | `/` 입력 후 이름으로 선택 | `/dstack-guide` |
| Hermes Agent | `<plugin>:<slug>` | `dstack-core:dstack-guide` |
| omp | `/skill:<slug>` | `/skill:dstack-guide` |
| Antigravity | `/` 입력 후 이름으로 선택 | `/dstack-guide` |

### 프롬프트 파일 적용

프롬프트 파일마다 방법론을 한 가지 크기로 담고 있습니다. 에이전트가 읽는 지침 파일에 하나를
넣으십시오. [manifest.json](manifest.json)에 다음 경로가 있습니다.

| 에이전트 | 사용자 범위 | 프로젝트 범위 |
|---|---|---|
| Claude Code | `~/.claude/CLAUDE.md` | `./CLAUDE.md` |
| Codex | `~/.codex/AGENTS.md` | `./AGENTS.md` |
| Gemini | `~/.gemini/GEMINI.md` | `./GEMINI.md` |
| opencode | `~/.config/opencode/AGENTS.md` | `./AGENTS.md` |

예를 들어 현재 프로젝트의 Codex 지침 끝에 compact 프롬프트를 붙입니다.

```shell
curl -fsSL https://raw.githubusercontent.com/gosuda/dstack/main/COMPACT_PROMPT.md >> AGENTS.md
```

## 비교

| 측면 | 바이브 코딩 | 스펙 주도 (Spec Kit) | BMad | DStack (아웃라인 주도) |
|---|---|---|---|---|
| 진실의 원천 | LLM 직관 | 스펙 문서 | 행동 스펙 | 버전 관리된 아웃라인 (해시 고정) |
| 반복 단위 | "다시 시도" | 스펙 -> 재프롬프트 | BDD 시나리오 | 아웃라인 노드 x 디프 |
| 검증 | 육안 검사 | 스펙 준수 | 인수 테스트 | 다이어그램 우선 불변량 + AST |
| 도구 | 일반 채팅 | GitHub Spec Kit | BMad CLI | 에이전트 8종이 쓰는 플러그인 트리 하나와 Devin 미러 |
| 재사용 단위 | 대화 | 스펙 템플릿 | 스토리 | 스킬 / 에이전트 / 아웃라인 |
| LLM 창의성 | 제한 없음 | 스펙으로 제한 | 스토리로 제한 | 아웃라인으로 제한하고 그 안에서는 보존 |
| 적합한 일 | 일회성 스크립트 | 그린필드 기능 | 사용자 대면 흐름 | 오래 유지하는 방법론과 에이전트 작업 |

## 개발

이 저장소에는 빌드 단계가 없습니다. 프롬프트 파일과 `PHILOSOPHY.md`, `INSTALL.md`는 여기서 작성합니다.
`.devin/skills/` 아래는 모두 생성물입니다.

> 이 저장소에서 `.devin/skills/`를 고치지 마십시오. 다음 동기화가 그 수정을 되돌립니다.

스킬을 바꾸려면 [The Dalcom Skills](https://github.com/gosuda/The-Dalcom-Skills)의
`plugins/<plugin>/skills/<slug>/`에서 고친 뒤 그 체크아웃에서 미러를 다시 생성합니다.

```shell
just sync-outline
```

스크립트는 기본으로 형제 체크아웃 `../dstack`에 쓰고, 플러그인 트리에서 사라진 파일을 지웁니다. 다른
곳에 쓰거나, 쓰지 않고 차이만 확인하려면 다음을 실행합니다.

```shell
node scripts/sync-outline-skills.mjs --target <path>
node scripts/sync-outline-skills.mjs --check
```

`v1.2.3` 형태의 태그를 푸시하면
[.github/workflows/release.yml](.github/workflows/release.yml)의 릴리스 워크플로가 시작됩니다.

### 기여

아이디어를 논의하거나 버그를 알리려면 이슈를 여십시오. 방법론, 프롬프트, 도구 문서를 개선하는 풀
리퀘스트를 환영합니다. 브랜치를 만들어 변경하고 `main`을 대상으로 풀 리퀘스트를 여십시오.

## 라이선스

Apache License 2.0: [LICENSE](LICENSE) 참고.
