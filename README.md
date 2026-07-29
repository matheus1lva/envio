# envio-indexing

HyperIndex v3 (Envio) scaffold. Data source: **hosted HyperSync** (default when no `rpc` is set).

## Prerequisites

- Node 22+
- pnpm
- Docker (local Hasura + Postgres only)
- Envio API token: https://envio.dev/app/api-tokens

## Setup

```bash
cp .env.example .env   # if you need a fresh token
# ENVIO_API_TOKEN=...  # already copied from yearn-indexing-test if present
pnpm install
pnpm codegen
```

## Run

```bash
pnpm dev        # local Docker stack + indexer + Hasura
# GraphQL: http://localhost:8080  password: testing

pnpm test       # vitest + createTestIndexer (no Docker)
pnpm start      # production-style start
```

## What's wired

| File | Role |
| --- | --- |
| `config.yaml` | ERC20 (UNI) on Ethereum + Gnosis — **no `rpc` → hosted HyperSync** |
| `schema.graphql` | `Account` / `Approval` entities |
| `src/handlers/ERC20.ts` | Transfer + Approval handlers |
| `.env` | `ENVIO_API_TOKEN` (required for HyperSync from v3) |

HyperSync endpoints are auto-selected by chain id (`eth.hypersync.xyz`, `gnosis.hypersync.xyz`, …). Override per chain only if needed:

```yaml
chains:
  - id: 1
    start_block: 0
    hypersync_config:
      url: "https://eth.hypersync.xyz"
```

## Customize

1. Edit `config.yaml` contracts / chains / addresses
2. Edit `schema.graphql`
3. `pnpm codegen`
4. Handlers in `src/handlers/`

Docs: https://docs.envio.dev — skills under `.claude/skills/`.
