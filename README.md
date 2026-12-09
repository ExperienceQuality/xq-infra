# xq-infra

This repository hosts **`@experiencequality/test-infra`**, the **`xq-infra`** CLI for generating and running Docker-based test environments from `*.service.yml` specs. It was split from [ExperienceQuality/xq-platform](https://github.com/ExperienceQuality/xq-platform) (formerly `packages/test-infra` and `apps/infra-e2e`).

## Layout

| Path | Purpose |
|------|---------|
| `packages/test-infra` | Published npm package `@experiencequality/test-infra` (GitHub Packages) |
| `apps/infra-e2e` | Private real-Docker showcase that exercises the compiled CLI |

Requires **Node.js 24+**. Docker is required for `up` / `down` / `logs` and for the infra E2E tests.

## Commands (CLI)

From a consumer project, install the package and run:

```bash
pnpm exec xq-infra --help
pnpm exec xq-infra generate -f services.yaml   # or a directory of *.service.yml
pnpm exec xq-infra up
pnpm exec xq-infra down
pnpm exec xq-infra logs
```

Point `generate` at a **services spec** — a single `services.yaml` or a folder of `*.service.yml` files. See `packages/test-infra/README.md` for flags (`--no-gateway`, `--no-wiremock`, `--overrides`, etc.).

The showcase under `apps/infra-e2e/services/` is a minimal example (Postgres + writer/reader roles behind the generated gateway).

## Development

```bash
pnpm install
pnpm run build
pnpm --filter @experiencequality/test-infra run test
pnpm run test:e2e:infra   # real Docker; same flow as CI
```

CI runs `pnpm run ci:build` (typecheck/build) and `pnpm run ci:test` (unit tests + infra E2E).

## Publishing

The package name remains **`@experiencequality/test-infra`** with `publishConfig.registry` set to GitHub Packages. Publishing is not automated from this README; use the package’s `ci:publish` script when releasing.