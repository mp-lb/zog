# Zog

**Retired.** This library is no longer maintained. For new projects, use the MongoDB driver and Zod directly.

Zog is a tiny Zod-first persistence layer for MongoDB.

This repository is a pnpm workspace containing the archived Zog library and
a Fumadocs-powered documentation site.

## Projects

- `packages/core`: shared runtime-safe constants and helpers.
- `packages/server`: Node/server helpers.
- `packages/trpc`: placeholder API contract package.
- `packages/zog`: archived `@mp-lb/zog` library package.
- `apps/docs`: Fumadocs MDX documentation website.

## Commands

```bash
pnpm install
pnpm test
pnpm typecheck
pnpm build
zap up
```

## Docs

- [Quick start](docs/quick-start.md) covers the basic model and repository flow.
- [Schema evolution](docs/schema-evolution.md) covers legacy collection names, key renames, and custom normalization.
- [Indexes](docs/indexes.md) covers declaring, diffing, and syncing MongoDB indexes.
- [References](docs/references.md) covers modeling fields that contain another model's primary key.

## Tool versions

Use the exact Node version in `.node-version` and the pnpm version in
`package.json#packageManager`. `engines.node` declares the minimum supported
Node version; it is not a development pin. CI reads `.node-version`.

With mise installed, run `mise trust`, then `mise install`. Use an activated
mise shell or `mise exec -- <command>` so Zapper inherits these tools.
For nvm, run `nvm install "$(cat .node-version)"` and
`nvm use "$(cat .node-version)"`. Dependency policy lives in
`pnpm-workspace.yaml`; use `workspace:*` for internal dependencies.
