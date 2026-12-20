# TypeScript API workspace

An Express API starter that shares its contract across server validation and a generated React client.

## Trace a health check

1. Review the [OpenAPI specification](lib/api-spec/openapi.yaml).
2. Inspect the [health route](artifacts/api-server/src/routes/health.ts). It validates `{ "status": "ok" }` with `HealthCheckResponse` before sending the response.
3. Compare the [generated Zod schemas](lib/api-zod/src/generated/api.ts) with the [React client](lib/api-client-react/src/generated/api.ts).

## Build locally

Use Node.js 24, pnpm and a POSIX-compatible shell. Run these commands from the workspace root.

```sh
pnpm install
pnpm run typecheck
pnpm run build
```

The [workspace notes](replit.md) describe the package layout and code generation tools.
