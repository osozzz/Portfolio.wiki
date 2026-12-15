<picture>
  <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/wiki/osozzz/Portfolio/images/Glossary-dark.png">
  <img alt="Glossary" src="https://raw.githubusercontent.com/wiki/osozzz/Portfolio/images/Glossary-light.png">
</picture>

| Term | Meaning | Source |
|---|---|---|
| ADR | Architecture Decision Record: a short, numbered decision in `docs/decisions` | [ADR template](https://github.com/osozzz/Portfolio/blob/main/docs/decisions/ADR-TEMPLATE.md) |
| Canonical content | The validated YAML under `content/canonical` that feeds the site and the CV | [DOC-36](https://github.com/osozzz/Portfolio/blob/main/docs/03-visual-design/DOC-36-content-architecture-canonical-professional-data.md) |
| Dock | The bottom navigation bar of the spatial interface | [DOC-22](https://github.com/osozzz/Portfolio/blob/main/docs/02-interface-architecture/DOC-22-navigation-grammar.md) |
| FAST / STANDARD | The two CI quality tiers: quick checks on every PR, then build, budgets, smoke and accessibility | [DOC-51](https://github.com/osozzz/Portfolio/blob/main/docs/04-technical-architecture/DOC-51-repository-cicd-developer-experience-implementation.md) |
| Island | An interactive React component hydrated inside a static Astro page | [DOC-42](https://github.com/osozzz/Portfolio/blob/main/docs/04-technical-architecture/DOC-42-frontend-architecture-rendering-state-boundaries.md) |
| Liquid Glass / material | The four translucent surface materials (MAT-0 to MAT-3) | [DOC-39](https://github.com/osozzz/Portfolio/blob/main/docs/03-visual-design/DOC-39-liquid-glass-material-specification.md) |
| Locale negotiation | How the root `/` picks `/en` or `/es`: cookie, then `Accept-Language`, then English | [DOC-10 §3A](https://github.com/osozzz/Portfolio/blob/main/docs/01-product/DOC-10-localization-i18n.md) |
| RLS | Row Level Security in Postgres | [DOC-44](https://github.com/osozzz/Portfolio/blob/main/docs/04-technical-architecture/DOC-44-data-architecture-postgresql-rls-storage.md) |
| Route budget | The maximum JS and CSS each page may load | [DOC-49](https://github.com/osozzz/Portfolio/blob/main/docs/04-technical-architecture/DOC-49-performance-observability-reliability-architecture.md) |
| Token | A named design value (color, spacing, radius, motion) in `tokens.css` | [DOC-38](https://github.com/osozzz/Portfolio/blob/main/docs/03-visual-design/DOC-38-geometry-spacing-layout-tokens.md) |
| V0 gate | The architecture prototypes that must pass before V1.0 work | [#95](https://github.com/osozzz/Portfolio/issues/95) |
| Widget / Widget Field | A sized card on Home / the personalized grid that holds them | [DOC-25](https://github.com/osozzz/Portfolio/blob/main/docs/02-interface-architecture/DOC-25-widget-system.md), [ADR-001](https://github.com/osozzz/Portfolio/blob/main/docs/decisions/ADR-001-controlled-widget-field-personalization.md) |

<br>

<table><tr>
<td align="left">← <a href="Useful-Links">Useful Links</a></td>
<td align="right"><a href="FAQ">FAQ</a> →</td>
</tr></table>
