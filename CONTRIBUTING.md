# Contributing

Template maintenance for Aspire/Spec Kit and sync to the basic repo happens on [csharp-oss-template-full](https://github.com/markheydon/csharp-oss-template-full) ([plan/TEMPLATE_SYNC.md](https://github.com/markheydon/csharp-oss-template-full/blob/main/plan/TEMPLATE_SYNC.md)).

Read [GOALS.md](GOALS.md), [SCOPE.md](SCOPE.md), [CONVENTIONS.md](CONVENTIONS.md), and [VERSIONING.md](VERSIONING.md).

**Downstream product repos** aligning with template governance: [plan/TEMPLATE_UPSTREAM.md](plan/TEMPLATE_UPSTREAM.md) and the [sync-from-oss-template](.cursor/commands/sync-from-oss-template.md) command (upstream: [csharp-oss-template-full](https://github.com/markheydon/csharp-oss-template-full) `main`).

## Development

```bash
bash scripts/verify-no-em-dash.sh
dotnet format Repo.slnx --verify-no-changes
dotnet build Repo.slnx -c Release -warnaserror
dotnet test Repo.slnx -c Release --no-build
```

For documentation-only or mixed changes, run `bash scripts/verify-no-em-dash.sh` to guard against em dashes in product-scope markdown.

## Pull requests

Follow [plan/PULL_REQUEST_POLICY.md](plan/PULL_REQUEST_POLICY.md) and [plan/LABEL_STRATEGY.md](plan/LABEL_STRATEGY.md).

By participating, you agree to [CODE_OF_CONDUCT.md](CODE_OF_CONDUCT.md).