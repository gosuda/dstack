# DStack

> Vibes are too shallow. Specs are too complex. Let there be the outline.

[![GitHub Stars](https://img.shields.io/github/stars/gosuda/dstack?style=flat-square)](https://github.com/gosuda/dstack)
[![Last commit](https://img.shields.io/github/last-commit/gosuda/dstack?style=flat-square)](https://github.com/gosuda/dstack/commits/main)

DStack (formerly Outline-Driven Development) is a coding methodology for LLM code agents. It sits
between two failure modes: vibes, which are shallow and cannot be reproduced, and specs, which are
rigid and costly to maintain. A versioned outline is the contract for every agentic act, balanced
with the sweeter taste (dalcom). The methodology lives here as prompt files that any agent can read,
and [The Dalcom Skills](https://github.com/gosuda/The-Dalcom-Skills) implements it as installable
skills.

- **330 skills, 20 plugins**: The Dalcom Skills release 2.2.12, authored once in one tree.
- **Nine agents, one source**: Claude Code, Codex, Cursor, Grok, Kimi Code, Hermes Agent,
  Antigravity, omp, and Devin read the same plugin tree, so no per-agent repository exists to track.
- **Native Devin plugins**: each plugin subdirectory carries a `.devin-plugin/plugin.json` manifest.
- **Three prompt sizes**: `MINIMAL_PROMPT.md` (177 lines), `COMPACT_PROMPT.md` (247 lines), and
  `GENERIC_PROMPT.md` (442 lines).

```text
/plugin marketplace add gosuda/The-Dalcom-Skills
/plugin install dstack-core@dstack
/dstack-core:dstack-guide I want to add a feature to this repository. Where do I start?
# dstack-guide answers with one route: which skills, in which order, what each step does,
# and what must exist first. It recommends and runs none of it.
```

## Contents

- [Install](#install)
- [Quick start](#quick-start)
- [Features](#features)
- [Usage](#usage)
- [Comparison](#comparison)
- [Development](#development)
- [License](#license)

## Install

Install the base plugin `dstack-core` in the agent you use. Marketplace agents use `dstack`; Devin installs the plugin subdirectory directly.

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

Then install the plugin inside Cursor:

```text
/plugin install dstack-core
```

### omp

```shell
omp plugin marketplace add gosuda/The-Dalcom-Skills
omp plugin install dstack-core@dstack
```

### Devin

Devin has no marketplace step. Install each native plugin straight from its subdirectory in The
Dalcom Skills:

```shell
devin plugins install gosuda/The-Dalcom-Skills#plugins/dstack-core --yes
```

Repeat the command with another `plugins/<plugin>` path for each module you want. The install is
recorded in your personal Devin plugin manifest by default, so cloud sessions load it too.

### Other agents

Grok, Kimi Code, Hermes Agent, and Antigravity each have their own install command. The
[installation section of The Dalcom Skills](https://github.com/gosuda/The-Dalcom-Skills#installation)
lists them.

### CLI tools

The prompts name command-line tools such as `ast-grep`, `ripgrep`, `fd`, and `just`. See
[INSTALL.md](INSTALL.md) for the full list, the recommended Git configuration, and MCP extensions.

## Quick start

1. Install the base plugins in every supported agent on your machine. On Linux and macOS:

   ```shell
   curl -fsSL https://raw.githubusercontent.com/gosuda/The-Dalcom-Skills/main/install.sh | bash
   ```

   On Windows, in PowerShell:

   ```powershell
   irm https://raw.githubusercontent.com/gosuda/The-Dalcom-Skills/main/install.ps1 | iex
   ```

2. Open your agent in a repository and ask the router where to start:

   ```text
   /dstack-core:dstack-guide I want to add a feature to this repository. Where do I start?
   ```

`dstack-guide` answers with one route through the skills. Follow the first skill it names.

## Features

- Route a situation to the right skill with `dstack-guide` when you do not know the skill name.
- Install only the domains you work in. `dstack-core` is the base; the other 19 plugins are optional.
- Give an agent the methodology without any plugin by loading one prompt file.
- Use the same skills in Devin through the native plugin manifests in The Dalcom Skills.
- Read the design rationale and the traceability model in [PHILOSOPHY.md](PHILOSOPHY.md).

Three common plugin additions:

| Working on | Add |
|---|---|
| Everyday code changes | `dstack-code`, `dstack-run` |
| Planning and task breakdown | `dstack-planning` |
| Knowledge and context retention | `dstack-knowledge` |

Marketplace plugins install the same way, for example `/plugin install dstack-planning@dstack`; Devin
uses the direct `devin plugins install` form shown above. The full
domain-to-plugin table, with the skill count per plugin, is in the
[plugins section of The Dalcom Skills](https://github.com/gosuda/The-Dalcom-Skills#plugins).

## Usage

### Invoke a skill

Skill names are exact; a near miss loads nothing.

| Agent | Invocation shape | Example |
|---|---|---|
| Claude Code | `/<plugin>:<slug>` | `/dstack-core:dstack-guide` |
| Codex | `$<slug>` | `$dstack-guide` |
| Cursor | `/` then pick the skill by name | `/dstack-guide` |
| Hermes Agent | `<plugin>:<slug>` | `dstack-core:dstack-guide` |
| omp | `/skill:<slug>` | `/skill:dstack-guide` |
| Devin | `/<plugin>:<slug>` | `/dstack-core:dstack-guide` |
| Antigravity | `/` then pick the skill by name | `/dstack-guide` |

### Load a prompt file

Each prompt file holds the methodology at one size. Put one in the instruction file your agent
reads. [manifest.json](manifest.json) records these paths:

| Agent | User scope | Project scope |
|---|---|---|
| Claude Code | `~/.claude/CLAUDE.md` | `./CLAUDE.md` |
| Codex | `~/.codex/AGENTS.md` | `./AGENTS.md` |
| Gemini | `~/.gemini/GEMINI.md` | `./GEMINI.md` |
| opencode | `~/.config/opencode/AGENTS.md` | `./AGENTS.md` |

For example, append the compact prompt to the Codex instructions of the current project:

```shell
curl -fsSL https://raw.githubusercontent.com/gosuda/dstack/main/COMPACT_PROMPT.md >> AGENTS.md
```

## Comparison

| Aspect | Vibe coding | Spec-driven (Spec Kit) | BMad | DStack (Outline-Driven) |
|---|---|---|---|---|
| Source of truth | LLM intuition | Spec doc | Behavioral specs | Versioned outline (hash-anchored) |
| Iteration unit | "Try again" | Spec -> re-prompt | BDD scenarios | Outline node x diff |
| Validation | Eyeball | Spec compliance | Acceptance tests | Diagram-first invariants + AST |
| Tooling | Plain chat | GitHub Spec Kit | BMad CLI | One plugin tree for nine agents |
| Reuse unit | Conversation | Spec template | Story | Skill / agent / outline |
| LLM creativity | Unbounded | Bounded by spec | Bounded by story | Bounded by outline; preserved within envelope |
| Best for | Throwaway scripts | Greenfield features | User-facing flows | Long-lived methodologies + agentic work |

## Development

This repository has no build step. The prompt files, `PHILOSOPHY.md`, and `INSTALL.md` are authored
here. Skills are not mirrored here: edit them under `plugins/<plugin>/skills/<slug>/` in
[The Dalcom Skills](https://github.com/gosuda/The-Dalcom-Skills), whose plugin directories install
into every supported agent, including Devin.

A pushed tag of the form `v1.2.3` starts the release workflow in
[.github/workflows/release.yml](.github/workflows/release.yml).

### Contributing

Open an issue to discuss an idea or report a bug. Pull requests that improve the methodology, the
prompts, or the tooling documentation are welcome: branch, make the change, and open the pull
request against `main`.

## License

Apache License 2.0: see [LICENSE](LICENSE).
