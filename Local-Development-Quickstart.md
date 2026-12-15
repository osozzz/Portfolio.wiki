<picture>
  <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/wiki/osozzz/Portfolio/images/Local-Development-Quickstart-dark.png">
  <img alt="Local Development Quickstart" src="https://raw.githubusercontent.com/wiki/osozzz/Portfolio/images/Local-Development-Quickstart-light.png">
</picture>

The full reference is the [Local development section of the README](https://github.com/osozzz/Portfolio/blob/main/README.md#local-development). This is the short version.

## You need

- Node 26 (pinned in `.nvmrc`; fnm with `--use-on-cd` switches to it) and pnpm 12.23.0 (pinned in `package.json`).
- Docker Desktop running, for the local database.

## First run

```bash
pnpm setup   # checks versions, installs, Playwright Chromium, .env.local, local Supabase, synthetic seed
pnpm dev     # http://localhost:4321/en or /es
```

`pnpm setup` can be run again; it recreates the local database, so local rows are lost.

## Before you open a PR

```bash
pnpm verify:fast       # what the quality / fast check runs
pnpm verify:standard   # FAST plus build, Storybook, budgets, smoke and accessibility
```

## Other useful commands

| Command | Use |
|---|---|
| `pnpm storybook` | Preview components by theme, motion and transparency |
| `pnpm build && pnpm start` | Serve the static build; open `/en` or `/es` (the root `/` redirect only runs on Vercel) |
| `pnpm db:reset` / `pnpm test:db` | Recreate the local database / run pgTAP tests |
| `pnpm cv:build` | Generate the CV PDFs (needs `uv`; see [cv/README.md](https://github.com/osozzz/Portfolio/blob/main/cv/README.md)) |

Something failing? See [Troubleshooting](Troubleshooting).

<br>

<table><tr>
<td align="left">← <a href="Design-System-at-a-Glance">Design System at a Glance</a></td>
<td align="right"><a href="Release-and-Deployment-Guide">Release & Deployment Guide</a> →</td>
</tr></table>
