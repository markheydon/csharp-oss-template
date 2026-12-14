# Scripts

## Keep (product and template)

| Script | Purpose |
| --- | --- |
| [`verify-no-em-dash.sh`](verify-no-em-dash.sh) | CI and local check for em dashes in scoped markdown |
| [`export-dev-cert-for-windows-host.sh`](export-dev-cert-for-windows-host.sh) | Export Dev Container HTTPS cert for the Windows host |

## Template scaffolding (delete after use in downstream repos)

This **basic** template includes only:

| Script | When to run |
| --- | --- |
| [`remove-no-em-dash-ci.sh`](remove-no-em-dash-ci.sh) | You do not want the em-dash CI workflow |

Aspire and Spec Kit remove scripts ship on the [full template](https://github.com/markheydon/csharp-oss-template-full) only.

**In a product repository**, after you run the script (if needed), delete `scripts/remove-no-em-dash-ci.sh` and trim doc references. Do not document it in `GOALS.md` or `SCOPE.md`.
