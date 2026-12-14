# Template setup checklist

**Full template** ([csharp-oss-template-full](https://github.com/markheydon/csharp-oss-template-full)): Aspire, Spec Kit, and stack removal scripts. **Basic template** ([csharp-oss-template](https://github.com/markheydon/csharp-oss-template)): lighter Dev Container for quick experiments (`postStartCommand`: `dotnet dev-certs https --trust`).

Complete after **Use this template** (or cloning).

## 1. Rename placeholders

Search the repository for **`Acme.Project`** and replace with your project name (for example `MyCompany.Widgets` or `MyApp`).

| Item | Action |
|------|--------|
| `Repo.slnx` | Rename to your product solution (for example `MyApp.slnx`) and update paths inside |
| `.github/workflows/*.yml` | Replace `Repo.slnx` with your solution file name |
| `.vscode/settings.json` | Set `dotnet.defaultSolution` to your solution file |
| `.cursor/commands/` | Replace `Repo.slnx` in command text if you use Cursor |
| `src/Acme.Project/` | Rename folder and `.csproj` |
| `tests/Acme.Project.Tests/` | Rename folder, `.csproj`, and project reference |
| `RootNamespace` | Set in `.csproj` if different from assembly name |
| `README.md` | Product title, badges, links |
| `GOALS.md`, `SCOPE.md` | Replace template-maintainer content with product goals and scope |
| `.github/ISSUE_TEMPLATE/config.yml` | Contact links to your repo (`SUPPORT.md`, discussions, security policy) |
| `SUPPORT.md`, `SECURITY.md` | Your support routing and disclosure contact |
| `plan/PULL_REQUEST_POLICY.md` | Assignee and examples if they should not point at `markheydon` |

For packable **libraries** or HTTP client SDKs, use a dedicated template ([dotnet-api-client-template](https://github.com/markheydon/dotnet-api-client-template)) instead of extending this one for NuGet publishing.

## 2. GitHub repository settings

- **About:** description, website, topics (`csharp`, `dotnet`, `open-source`, …).
- **Branch protection:** require CI on `main` if desired.
- **Secrets:** only when you add integrations (deployment, live smoke tests, and similar).

## Optional: Documentation strategy

Define this when you grow beyond the README. The template does not prescribe a public doc site.

- In **`GOALS.md`** or **`SCOPE.md`**, state who each channel is for (contributors, library integrators, app users, operators).
- **`README.md`** remains the repository front door (evaluate, clone, build).
- **Extended docs** can live in `docs/` (for example GitHub Pages from `/docs`), a separate folder such as `website/` (Hugo or another static site), or an external host; record the choice in project context so agents place new markdown correctly.
- In-repo writing follows the [`project-documentation`](.agents/skills/project-documentation/) skill (Diátaxis types and [placement guide](.agents/skills/project-documentation/references/document-placement.md)). A product site in `website/` is a downstream concern; wire publishing in CI when needed.

## 3. Agents and tooling

| Path | Purpose |
|------|---------|
| `AGENTS.md` | Operating rules for coding agents |
| `.agents/skills/` | [Agent Skills](https://agentskills.io/specification)-format skills (`SKILL.md` per folder) |
| `.cursor/settings.json` | Enables official **dotnet-agent-skills** Cursor plugins (unpinned) |
| `.cursor/rules/`, `.cursor/commands/` | Cursor-only conventions |

Keep `AGENTS.md` aligned with how you actually work. Add skills under `.agents/skills/` when you repeat a workflow.

## 4. Dev Container and Codespaces

The default Dev Container targets .NET 10 and agent-oriented tooling pre-installed.
Open the repo in **GitHub Codespaces** or **Dev Containers**, then run build/test from [AGENTS.md](AGENTS.md).

| Feature | Purpose |
|---------|---------|
| `dev-agent-tools` | `rg`, `fd`, `jq`, and similar CLI defaults for agents ([replaces legacy `copilot-likes`](https://github.com/markheydon/devcontainer-features)) |
| `github-cli`, `cursor-cli` | GitHub and Cursor CLI |

Extensions: `ms-dotnettools.csdevkit`. `postStartCommand`: `dotnet dev-certs https --trust`.

**Feature lock file:** the first successful Dev Container build may create `.devcontainer/devcontainer-lock.json`. Commit it if you want pinned features and Dependabot `devcontainers` updates; otherwise add it to `.gitignore`.

**HTTPS from a Dev Container on WSL:** certs are set up via `.devcontainer/setup-dotnet-dev-cert.sh`. For the Windows host, run `scripts/export-dev-cert-for-windows-host.sh` and import the cert. Output goes under `.local/` (gitignored).

### Optional workflow removal

#### Em dash CI rule

See [scripts/README.md](scripts/README.md). In a product repo, delete the script after use and trim doc references.

```bash
bash scripts/remove-no-em-dash-ci.sh
```

## 5. Using as a private repository

The same scaffold works for private repos; you do not need a separate template.

| Item | Notes |
|------|--------|
| Visibility | CI, Dev Container, and agent assets can stay as-is |
| `LICENSE` | Replace MIT when the code is not open source |
| Community files | `CODE_OF_CONDUCT.md`, `FUNDING.yml`, and public-facing `SUPPORT.md` are optional for internal-only repos |
| Issue templates | Point [`.github/ISSUE_TEMPLATE/config.yml`](.github/ISSUE_TEMPLATE/config.yml) at your private repo URLs |
| Releases | Tag-based GitHub Releases in [plan/RELEASE.md](plan/RELEASE.md) still work for internal versioning if you want them |