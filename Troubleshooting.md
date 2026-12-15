<picture>
  <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/wiki/osozzz/Portfolio/images/Troubleshooting-dark.png">
  <img alt="Troubleshooting" src="https://raw.githubusercontent.com/wiki/osozzz/Portfolio/images/Troubleshooting-light.png">
</picture>

Common problems and their fixes. If a fix here contradicts the README or `/docs`, those win.

| Symptom | Cause | Fix |
|---|---|---|
| `pnpm setup` fails before printing the version check | Node older than 22.18 cannot run the TypeScript scripts | Switch to Node 26 (`fnm use`) |
| `pnpm setup` says Docker is not responding | Docker Desktop is closed or still starting | Open Docker Desktop, wait until it is running, run `pnpm setup` again |
| `astro preview` fails with "does not support the preview command" | The Vercel adapter cannot preview once a route is on-demand | Use `pnpm start` and open `/en` or `/es` |
| `pnpm start` shows a 404 at `/` | The root redirect is on-demand and only runs on Vercel | Open `/en` or `/es` |
| `pnpm docs:validate` fails on `docs/STATUS.md` | It is more than 30 days old | Update the page and its `last_updated` |
| `pnpm docs:validate` fails on `MANIFEST.json` | A doc changed without regenerating the manifest | `pnpm docs:manifest` |
| `pnpm content:validate` reports a missing key | A key exists in one interface catalog but not the other | Add it to both `src/i18n/en.json` and `src/i18n/es.json` |
| The build fails with "El target del cliente es …" | The client build target drifted from the DOC-50 browser floor | See [DOC-50 §31](https://github.com/osozzz/Portfolio/blob/main/docs/04-technical-architecture/DOC-50-testing-quality-engineering-strategy.md) and `browser-floor.mjs` |
| The local stack behaves oddly after switching worktrees | Worktrees share one Supabase stack | `pnpm db:stop` before switching |
| `pnpm cv:build` cannot find RenderCV | `uv` is not installed | Install `uv` (see [cv/README.md](https://github.com/osozzz/Portfolio/blob/main/cv/README.md)) |

<br>

<table><tr>
<td align="left">← <a href="Release-and-Deployment-Guide">Release & Deployment Guide</a></td>
<td align="right"><a href="Useful-Links">Useful Links</a> →</td>
</tr></table>
