# Agent Instructions

Repository-specific operating rules for AI coding agents.

## Core Context

Read before non-trivial changes:

- `GOALS.md`
- `SCOPE.md`
- `CONVENTIONS.md`
- `adr/` - accepted decisions
- `.specify/memory/constitution.md` - when present and you are doing Spec Kit feature work (principles and quality gates)

## Language

UK English in documentation, comments, and user-facing text. Do not use the em dash (U+2014); see `CONVENTIONS.md` (Documentation).

## Tech Stack

- .NET 10.0 (SDK pinned in `global.json`).
- xUnit v3 with Microsoft.Testing.Platform; NSubstitute when mocks are required; built-in asserts only.

## Skills

### Configuration inventory

[`.cursor/settings.json`](.cursor/settings.json) enables Cursor plugin bundles for **dotnet-agent-skills** and **aspire-skills/aspire**. Plugin skills load from the Cursor plugin cache, **not** from `.agents/skills/`. Do not pin `gitRef` in settings unless the user explicitly asks; unpinned entries track current skills from official .NET and Aspire plugin sources.

| Source | In this repo |
| --- | --- |
| Project skills | [`.agents/skills/`](.agents/skills/) (authored in git) |
| .NET plugin bundles | `dotnet`, `dotnet-blazor`, `dotnet-test`, `dotnet-data`, `dotnet-nuget` |
| Aspire workflow bundle | `aspire-skills/aspire` |
| Spec Kit | `.cursor/skills/speckit-*` after `specify init` (not vendored in the template) |
| `dotnet-inspect` companion | Vendored [`.agents/skills/dotnet-inspect/`](.agents/skills/dotnet-inspect/) ([richlander/dotnet-inspect](https://github.com/richlander/dotnet-inspect)); separate from the Microsoft plugin bundles |

### Project skills

| Skill | Use when |
| --- | --- |
| `create-architectural-decision-record` | Creating or major-updating an ADR |
| `project-documentation` | Diátaxis and project-aware docs (README, `docs/`, placement) |
| `code-review` | PR or branch review before merge (see `.cursor/commands/loop-code-review.md`) |
| `implementation-guardrails` | Non-trivial implementation, refactors, analyzer/build fixes, EF migrations, new abstractions - root-cause and proportionality discipline |
| `dotnet-inspect` | Evidence-first .NET package and API investigation |

### Precedence (repository guidance wins)

| Topic | Use first | Plugin skill only when |
| --- | --- | --- |
| Implementation / architecture | `implementation-guardrails` + ADRs | `csharp-refactoring`, `csharp-expert`, `msbuild` for mechanical or build-specific work |
| Pre-merge review | `code-review` | - |
| Tests | `CONVENTIONS.md`, `.cursor/rules/testing.mdc` | `run-tests`, `platform-detection`, `code-testing`, `test-gap-analysis`; not `writing-mstest-tests` |
| NuGet / CPM | Explicit user approval in this file | `convert-to-cpm` when maintaining `Directory.Packages.props` |
| EF Core | ADRs + conventions | `optimizing-ef-core-queries` |
| Aspire / AppHost | `aspire` plugin router + `dotnet-inspect` | - |

### Curated plugin routing

| Skill or bundle | Use when |
| --- | --- |
| `run-tests` | Choosing correct `dotnet test` / MTP flags for this solution |
| `platform-detection` | Uncertain test platform before running or filtering |
| `code-testing` | Writing or repairing xUnit tests (respect repo assert and mock rules) |
| `test-gap-analysis` | Checking whether tests would catch a production change |
| `csharp-refactoring` | Behaviour-preserving refactors (pair with `dotnet-breaking-changes` if public API) |
| `msbuild` | Build failures, targets, binlogs (not routine feature work) |
| `convert-to-cpm` | Central package management changes |
| `optimizing-ef-core-queries` | EF performance review |
| `aspire`, `aspire-init`, `aspireify`, `aspire-orchestration`, `aspire-monitoring`, `aspire-deployment`, `aspire-project-v2-migration`, `aspire-terminals` | AppHost wiring, CLI lifecycle, logs, deploy, terminals |

## Aspire and dependencies

When a distributed app is modelled in a .NET Aspire AppHost, consume every integrated resource through the DI registrations and client types from the matching Aspire integration package. Do **not** construct connections from guessed or hard-coded connection strings when AppHost already models that resource.

Do not unit-test Aspire AppHost resource modelling or orchestration.

### Central package management

Do not add or remove NuGet packages unless the user has explicitly instructed that work. When implementation **does** introduce packages, or when you are explicitly maintaining central versions:

- Add package versions only in `Directory.Packages.props`.
- Pin each newly introduced package at the **latest stable version** available when it is added.
- Before finishing dependency-related work, run `dotnet package list --outdated`, upgrade where appropriate, then run the full test suite after version changes.

## Spec Kit

The Dev Container includes the Specify CLI (`spec-kit` feature). Initialise feature workflow assets with `specify init` in the child repo (creates `.specify/`, `.cursor/skills/speckit-*`, and related files). Do not edit `.specify/` templates or Spec Kit skill sources unless the user explicitly asks.

Typical flow:

```text
/speckit-constitution → /speckit-specify → /speckit-plan → /speckit-tasks
  → (optional) do-analyse-after-tasks → do-implement → (optional) do-converge-after-implement
  → (optional) loop-code-review
```

| Cursor command | Role |
| --- | --- |
| [do-analyse-after-tasks.md](.cursor/commands/do-analyse-after-tasks.md) | Optional pre-implementation audit of spec/plan/tasks |
| [do-implement.md](.cursor/commands/do-implement.md) | Implement `tasks.md` with branch, build/test, and PR conventions |
| [do-converge-after-implement.md](.cursor/commands/do-converge-after-implement.md) | Optional post-implement gap pass |
| [loop-code-review.md](.cursor/commands/loop-code-review.md) | Looped merge-readiness review |

## Task Routing

- **Code** (`src/`, `tests/`): `CONVENTIONS.md` and path-scoped rules in `.cursor/rules/`.
- **New product work:** Spec Kit under `specs/` when initialise; product code still follows `CONVENTIONS.md` and `implementation-guardrails`.
- **Documentation** (`**/*.md` except `adr/`): `project-documentation` skill.
- **ADRs** (`adr/*.md`): ADR skill only.
- **Feature specs** (`specs/**`): Spec Kit skills and constitution when present.

## Not allowed without explicit instruction

- Add or remove NuGet packages (except updating central versions in `Directory.Packages.props` when the user explicitly asks you to maintain dependencies).
- Modify CI/CD behaviour.
- Commit secrets or API keys.

## Pull request workflow

Follow [plan/PULL_REQUEST_POLICY.md](plan/PULL_REQUEST_POLICY.md) and [`.github/PULL_REQUEST_TEMPLATE.md`](.github/PULL_REQUEST_TEMPLATE.md).

Before opening a PR:

```bash
bash scripts/verify-no-em-dash.sh
dotnet format Repo.slnx --verify-no-changes
dotnet build Repo.slnx -c Release -warnaserror
dotnet test Repo.slnx -c Release --no-build
```

Title shape: `[Type] Imperative summary (#NNN)` with labels from [plan/LABEL_STRATEGY.md](plan/LABEL_STRATEGY.md).

All agent-authored pull requests require human review before merge.

## Optional stack removal

When the user says they are **not** using a stack, complete every item on that checklist and do not remove the other stack. The same lists are in [TEMPLATE.md](TEMPLATE.md).

### Not using Aspire

Docker-in-Docker and Azure CLI are included for AppHost containers and Azure deploy; remove them with Aspire.

- [ ] Remove features `aspire-cli`, `docker-in-docker`, and `azure-cli` from [`.devcontainer/devcontainer.json`](.devcontainer/devcontainer.json)
- [ ] Set `postStartCommand` to `dotnet dev-certs https --trust`
- [ ] Remove VS Code extension `microsoft-aspire.aspire-vscode` from devcontainer customizations
- [ ] Lower `hostRequirements` to 2 CPUs, 8 GB RAM, 16 GB storage
- [ ] Remove `aspire-skills/aspire` from [`.cursor/settings.json`](.cursor/settings.json)
- [ ] Delete [`.cursor/rules/apphost.mdc`](.cursor/rules/apphost.mdc)
- [ ] Remove Aspire / AppHost paragraphs, skill routes, and the AppHost non-goal from this file, [`.cursor/rules/skills-location.mdc`](.cursor/rules/skills-location.mdc), [`.cursor/rules/csharp.mdc`](.cursor/rules/csharp.mdc), and [`.cursor/rules/testing.mdc`](.cursor/rules/testing.mdc)
- [ ] Leave `**/aspire.config.json` in `.gitignore` (harmless if unused)

### Not using Spec Kit

- [ ] Remove feature `spec-kit` from [`.devcontainer/devcontainer.json`](.devcontainer/devcontainer.json)
- [ ] Delete [`.cursor/commands/do-analyse-after-tasks.md`](.cursor/commands/do-analyse-after-tasks.md), [`.cursor/commands/do-implement.md`](.cursor/commands/do-implement.md), and [`.cursor/commands/do-converge-after-implement.md`](.cursor/commands/do-converge-after-implement.md)
- [ ] Remove the Spec Kit sections and `specs/**` routing from this file and [`.cursor/rules/skills-location.mdc`](.cursor/rules/skills-location.mdc)
- [ ] If `specify init` already ran, also delete `.specify/`, `.cursor/skills/speckit-*`, and `specs/`

### Not using the em dash CI rule

- [ ] Delete [`.github/workflows/no-em-dash.yml`](.github/workflows/no-em-dash.yml)