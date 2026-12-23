# Closure as a Service — Project Rules

- **Stack:** npm workspaces monorepo (`Node >= 22`, see `.nvmrc`): `apps/web` (Next.js App Router, Tailwind v4, shadcn/ui), `apps/api` (Fastify 5, Anthropic SDK, pino, `prom-client`), `packages/shared` (`@caas/shared` Zod schemas + TS types), and Redis (rate limiting, caching, anonymous votes).
- **Commands:** `npm run dev` (or `dev:web` / `dev:api`), `npm run lint`, `npm run typecheck`, `npm test` (requires Redis via `REDIS_TEST_URL`, or use `docker-compose.yml`), `npm run build`, `npm run k8s:render`, `npm run release`.
- **Single source of truth for schemas:** Put shared request/response Zod schemas and types in `packages/shared` (`@caas/shared`) so `apps/web` and `apps/api` stay in sync.
- **Privacy & safety invariants:**
  - Never cache or persist submissions containing names/personal details or practice conversations.
  - Feedback votes store category counts only—never raw user text.
  - Preserve the at-risk safety check behavior (short, final messages + safety guidance/helplines).
- **Infra & CI:** Keep Kubernetes manifests valid with `kubectl kustomize k8s` and `k8s/monitoring` (CI checks `kubeconform` for K8s 1.33.0 and `promtool check rules` on `k8s/monitoring/prometheus/rules.yml`). Never commit `.env` secrets (update `.env.example` for new config).
