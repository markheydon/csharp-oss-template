# Goals

**Project:** csharp-oss-template (basic GitHub template)
**Owner:** Mark Heydon
**Last updated:** 2026-12-14

Forks should rename this file and replace the body with product goals. See [TEMPLATE.md](TEMPLATE.md).

---

## Why This Exists

Provide a minimal, repeatable starting point for open source .NET 10 repositories: governance markdown, CI, optional GitHub Releases, agent skills and Cursor rules, and a lightweight Dev Container. The [full template](https://github.com/markheydon/csharp-oss-template-full) adds Aspire, Spec Kit, and stack removal scripts.

---

## Documentation audience

| Reader | Primary entry |
| --- | --- |
| Evaluators and new contributors | [README.md](README.md), [CONTRIBUTING.md](CONTRIBUTING.md) |
| Teams forking the template | [TEMPLATE.md](TEMPLATE.md) |
| Coding agents | [AGENTS.md](AGENTS.md), [CONVENTIONS.md](CONVENTIONS.md) |
| Downstream repos aligning governance | [plan/TEMPLATE_UPSTREAM.md](plan/TEMPLATE_UPSTREAM.md), [sync-from-oss-template](.cursor/commands/sync-from-oss-template.md) |

Extended product or operator documentation belongs in `docs/` when a fork outgrows the README. State the intended Pages or doc-site audience in this file after forking.

---

## Goals for this template

- **G1:** Keep a green sample solution (`Repo.slnx`, `Acme.Project`) on .NET 10 with xUnit v3 and Microsoft Testing Platform.
- **G2:** Maintain agent-operable governance (skills, rules, verification commands in [AGENTS.md](AGENTS.md)).
- **G3:** Stay aligned with [csharp-oss-template-full](https://github.com/markheydon/csharp-oss-template-full) via maintainer sync ([plan/TEMPLATE_SYNC.md on the full repo](https://github.com/markheydon/csharp-oss-template-full/blob/main/plan/TEMPLATE_SYNC.md)); publish the downstream manifest in [plan/TEMPLATE_UPSTREAM.md](plan/TEMPLATE_UPSTREAM.md).

---

## Success Looks Like

- CI passes on `main` for build, test, format, and documentation style checks.
- A new fork can follow [TEMPLATE.md](TEMPLATE.md), rename placeholders, and ship without restructuring the repo.

---

## Kill Criteria

Not applicable for the template source repository.

---

## What This Is NOT For

(See also: [SCOPE.md](SCOPE.md))

- Primary deliverable as a NuGet library or HTTP client SDK ([dotnet-api-client-template](https://github.com/markheydon/dotnet-api-client-template)).
- Aspire, Spec Kit, or large product scaffolds ([csharp-oss-template-full](https://github.com/markheydon/csharp-oss-template-full)).

---

## Revision History

| Date | Change | Reason |
|---|---|---|
| 2026-12-14 | Template-source goals and documentation audience | Full-repo documentation pass |
| (date) | Initial draft from csharp-oss-template | New repository |