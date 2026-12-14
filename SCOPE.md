# Scope

**Project:** csharp-oss-template (basic)
**Last updated:** 2026-12-14

Forks should replace this file with product scope. See [TEMPLATE.md](TEMPLATE.md).

---

## In Scope - this repository

- Sample `src/Acme.Project` and `tests/Acme.Project.Tests` on `net10.0`.
- Central package management ([Directory.Packages.props](Directory.Packages.props)), pinned SDK ([global.json](global.json)), shared MSBuild props.
- GitHub Actions CI, optional tag-based releases ([plan/RELEASE.md](plan/RELEASE.md)).
- Governance and agent assets: [AGENTS.md](AGENTS.md), [.agents/skills/](.agents/skills/), [.cursor/](.cursor/), [adr/](adr/).
- Dev Container / Codespaces ([.devcontainer/](.devcontainer/)).
- Documentation style check ([scripts/verify-no-em-dash.sh](scripts/verify-no-em-dash.sh)) and optional em-dash CI workflow removal scaffolding ([scripts/README.md](scripts/README.md)).
- Downstream sync manifest ([plan/TEMPLATE_UPSTREAM.md](plan/TEMPLATE_UPSTREAM.md)) sourced from [csharp-oss-template-full](https://github.com/markheydon/csharp-oss-template-full) `main`.

---

## Out of Scope

Do not implement without an explicit scope change.

- Aspire, .NET Aspire App Host, Spec Kit, and stack-specific removal scripts (full template only).
- NuGet pack/publish pipeline (adopters extend [plan/RELEASE.md](plan/RELEASE.md) or use a library template).
- Product-specific `docs/` site content (forks add when needed; see [GOALS.md](GOALS.md) documentation audience).

---

## Revision History

| Date | Change | Reason |
|---|---|---|
| 2026-12-14 | Template-source in/out scope | Full-repo documentation pass |
| (date) | Initial draft from csharp-oss-template | New repository |