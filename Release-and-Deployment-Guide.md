<picture>
  <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/wiki/osozzz/Portfolio/images/Release-and-Deployment-Guide-dark.png">
  <img alt="Release & Deployment Guide" src="https://raw.githubusercontent.com/wiki/osozzz/Portfolio/images/Release-and-Deployment-Guide-light.png">
</picture>

How a change reaches `main` today, and what is planned for deployment. Canonical sources: [DOC-51](https://github.com/osozzz/Portfolio/blob/main/docs/04-technical-architecture/DOC-51-repository-cicd-developer-experience-implementation.md) and [DOC-48](https://github.com/osozzz/Portfolio/blob/main/docs/04-technical-architecture/DOC-48-infrastructure-environments-dns-deployment-architecture.md).

## Working today

1. Open or pick an issue; branch from `main` with a short name.
2. Open a PR. Six checks are required: `fast`, `standard`, `database`, `cv`, `dependency-review` and `codeql`. `main` is protected by a ruleset with no bypass.
3. Squash merge; the branch is deleted.
4. Notable changes go to [CHANGELOG.md](https://github.com/osozzz/Portfolio/blob/main/CHANGELOG.md) under Unreleased.

The CV PDFs of every PR are downloadable from the `quality / cv` run artifacts.

## Planned, not yet working

These steps are designed in the docs but not connected yet. Do not rely on them until this page says otherwise.

| Step | Design |
|---|---|
| Vercel preview deployment per PR | [DOC-48 §7.1](https://github.com/osozzz/Portfolio/blob/main/docs/04-technical-architecture/DOC-48-infrastructure-environments-dns-deployment-architecture.md) |
| Production deploy on merge to `main` | [DOC-48 §7](https://github.com/osozzz/Portfolio/blob/main/docs/04-technical-architecture/DOC-48-infrastructure-environments-dns-deployment-architecture.md) |
| Domain `alejosorno.space`, DNS and TLS | [DOC-48 §10–§14](https://github.com/osozzz/Portfolio/blob/main/docs/04-technical-architecture/DOC-48-infrastructure-environments-dns-deployment-architecture.md) |
| Supabase production and preview branches | [DOC-48 §8](https://github.com/osozzz/Portfolio/blob/main/docs/04-technical-architecture/DOC-48-infrastructure-environments-dns-deployment-architecture.md) |
| First release tag `v0.1.0` after the V0 gate | [#127](https://github.com/osozzz/Portfolio/issues/127) |

<br>

<table><tr>
<td align="left">← <a href="Local-Development-Quickstart">Local Development Quickstart</a></td>
<td align="right"><a href="Troubleshooting">Troubleshooting</a> →</td>
</tr></table>
