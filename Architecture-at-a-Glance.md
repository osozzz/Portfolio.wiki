<picture>
  <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/wiki/osozzz/Portfolio/images/Architecture-at-a-Glance-dark.png">
  <img alt="Architecture at a Glance" src="https://raw.githubusercontent.com/wiki/osozzz/Portfolio/images/Architecture-at-a-Glance-light.png">
</picture>

A summary of [DOC-41, the technical blueprint](https://github.com/osozzz/Portfolio/blob/main/docs/04-technical-architecture/DOC-41-technical-architecture-master-blueprint.md). Details live in DOC-42 to DOC-51.

| Layer | Choice | Source |
|---|---|---|
| Framework | Astro with React islands, nanostores and View Transitions | [ADR-004](https://github.com/osozzz/Portfolio/blob/main/docs/decisions/ADR-004-astro-application-framework.md), [DOC-42](https://github.com/osozzz/Portfolio/blob/main/docs/04-technical-architecture/DOC-42-frontend-architecture-rendering-state-boundaries.md) |
| Rendering | Static HTML by default; on-demand only where a route needs the request (today: the root `/` locale redirect) | [DOC-42 §6](https://github.com/osozzz/Portfolio/blob/main/docs/04-technical-architecture/DOC-42-frontend-architecture-rendering-state-boundaries.md) |
| Languages | `/en` and `/es`; root negotiates with a 307; unsupported locales are 404 | [DOC-10](https://github.com/osozzz/Portfolio/blob/main/docs/01-product/DOC-10-localization-i18n.md) |
| Content | Canonical YAML in `content/canonical`, validated at build time | [DOC-36](https://github.com/osozzz/Portfolio/blob/main/docs/03-visual-design/DOC-36-content-architecture-canonical-professional-data.md) |
| CV | Generated from canonical content with RenderCV | [DOC-37](https://github.com/osozzz/Portfolio/blob/main/docs/03-visual-design/DOC-37-rendercv-pipeline.md) |
| Data | Supabase Postgres 17 with RLS and deny-by-default privileges | [DOC-44](https://github.com/osozzz/Portfolio/blob/main/docs/04-technical-architecture/DOC-44-data-architecture-postgresql-rls-storage.md), [ADR-010](https://github.com/osozzz/Portfolio/blob/main/docs/decisions/ADR-010-postgres-baseline.md) |
| 3D | three.js signature layer within a budget | [ADR-006](https://github.com/osozzz/Portfolio/blob/main/docs/decisions/ADR-006-three-js-signature-3d-layer.md) |
| Hosting | Vercel | [DOC-48](https://github.com/osozzz/Portfolio/blob/main/docs/04-technical-architecture/DOC-48-infrastructure-environments-dns-deployment-architecture.md) |
| Security | Threat model and controls | [DOC-47](https://github.com/osozzz/Portfolio/blob/main/docs/04-technical-architecture/DOC-47-security-architecture-threat-model.md) |
| Performance | Per-route JS/CSS budgets, enforced in CI | [DOC-49](https://github.com/osozzz/Portfolio/blob/main/docs/04-technical-architecture/DOC-49-performance-observability-reliability-architecture.md) |
| Testing | Vitest, Testing Library, Playwright, axe, pgTAP | [DOC-50](https://github.com/osozzz/Portfolio/blob/main/docs/04-technical-architecture/DOC-50-testing-quality-engineering-strategy.md) |
| Browsers | Chrome/Edge 111, Firefox 114, Safari/iOS 16.4 | [DOC-50 §31](https://github.com/osozzz/Portfolio/blob/main/docs/04-technical-architecture/DOC-50-testing-quality-engineering-strategy.md) |

Server-only code lives under `src/lib/server/`; lint and the build fail if it reaches the browser ([DOC-42 §13](https://github.com/osozzz/Portfolio/blob/main/docs/04-technical-architecture/DOC-42-frontend-architecture-rendering-state-boundaries.md)).

<br>

<table><tr>
<td align="left">← <a href="Roadmap">Roadmap</a></td>
<td align="right"><a href="Design-System-at-a-Glance">Design System at a Glance</a> →</td>
</tr></table>
