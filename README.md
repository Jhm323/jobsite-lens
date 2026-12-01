# Jobsite Lens

Translate construction plans and jobsite text into a worker's chosen language.
Phone first, then camera glasses, then safety-rated glasses with lens displays.

See [docs/BUILD_PLAN.md](docs/BUILD_PLAN.md) for the roadmap.

## Requirements

- Node.js 24 (see `.nvmrc`; `nvm use` picks it up)
- pnpm 12 (`npm install -g pnpm`, or `corepack enable` on Node versions that ship Corepack)

## Getting started

```sh
pnpm install
pnpm build
```

## Workspace

| Path | Purpose |
| --- | --- |
| `apps/` | Deployable apps (mobile, server) |
| `packages/` | Shared code and config |
| `docs/` | Build plan, architecture decisions |

## Scripts

| Command | What it does |
| --- | --- |
| `pnpm build` | Build every package |
| `pnpm dev` | Run apps in watch mode |
| `pnpm lint` | Lint every package |
| `pnpm typecheck` | Type-check every package |
| `pnpm test` | Run every test suite |
