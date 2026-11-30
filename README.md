# Ratio platform

**AI-native FinOps for AI workloads.** Ratio governs *value ratios* — the return
on every inference dollar — not just raw cost. It pairs every cost with its value
context, forecasts daily and monthly spend, compares model costs, enforces
governance gates before scale, and answers cost questions through a data-grounded
agent.

This repository is **Phase 1**: a runnable, demo-ready app — a **React front-end +
Node.js back-end, unified in Next.js 16 (Pages Router)** — driven by seed data,
implementing the core acceptance criteria of the Ratio design spec. The front-end is
React pages and components; the back-end is Node.js API routes (`pages/api/*`) running
in the same Next.js process.

## Quick start

Requires **Node.js 22.13 or newer** (the simulation uses the built-in SQLite; CI runs Node 22 and 24).

Anonymous seeded demo (no environment variables, no accounts; every number is simulated):

```bash
npm ci
npm run build && npm start     # http://localhost:3000
# or, for development with hot reload:
npm run dev
```

Customer workflow simulation (server-enforced personas, saved workspaces) runs as a
**second process**, in test mode only:

```bash
npm run simulation:start       # dev server on PORT (default 3000); sets RATIO_SIMULATION, RATIO_ENV=test and the origin for you
# production build instead (run build and start with the same variables):
export RATIO_SIMULATION=1 RATIO_ENV=test PORT=3110 \
  RATIO_SIMULATION_ORIGIN=http://127.0.0.1:3110 RATIO_SIMULATION_DB=/tmp/ratio-demo.sqlite
npm run build && npx next start -p 3110 --hostname 127.0.0.1
```

Local Postgres and S3-compatible storage (needs Docker): `npm run local:up`, then
`local:migrate`, `local:seed`, `local:sync`, `local:test`, `local:down`; see
`docs/evidence/slice-2/TEST_PLAN.md`. Not needed for either demo above.

```bash
npm run lint      # ESLint
npm run typecheck # tsc --noEmit (also enforced in CI)
npm test          # vitest (needs python3, see below)
```

No external services, API keys, or auth are required to run the app: the Node.js
back-end runs in-process as Next.js API routes.

**Development dependency: Python 3.10+ (`python3`, standard library only).**
`npm test` and `npm run local:acceptance` run the independent control-total
calculator `scripts/acceptance/focus_control_totals.py`. Without `python3` those
tests **fail**; they never skip. CI pins Python 3.12. The acceptance run on the
public FOCUS 1.0 Sample Data (FinOps Foundation, CC BY 4.0) is described in
`docs/evidence/slice-2b/DESIGN.md`. It also needs Docker, like `local:test`.

## Stack

**React front-end + Node.js back-end, unified in Next.js 16 (Pages Router).** The
front-end is React 18 pages and components (`pages/`, `src/`); the back-end is Node.js
API routes (`pages/api/*`) running in the same Next.js process — no separate server to
deploy.

- **React 18 + TypeScript** — front-end UI (pages + components)
- **Node.js API routes** (`pages/api/*`) — back-end (e.g. `pages/api/hello.ts`)
- **Next.js 16 (Pages Router)** — unifies front-end rendering and back-end routes
- **Tailwind CSS** — design tokens from the spec (§10) wired as theme colors + CSS vars
- **Zustand** — lightweight state (workloads, budgets, alerts, chat)
- **JetBrains Mono** (data/numbers) + **Instrument Sans** (prose) via `@fontsource`
- Deterministic **JSON seed data** — 11 workloads, a 7-model registry, budgets, alerts

## What's implemented (Phase 1)

The eight core acceptance criteria (spec §13) all work against seed data:

1. **Value paired with cost (R4)** — every workload, KPI, and agent answer shows the value ratio next to spend.
2. **Daily budget + live forecast** — today's budget bar with 70/90/100% thresholds, projected close, and monthly forecast with an 80% confidence interval and days-to-breach.
3. **Multi-model comparison** — what the same workload would cost on every registry model at current volume, cheaper in green / pricier in red.
4. **Thresholds** — editable soft/hard/kill percentages that drive the budget status.
5. **Governance gates (R3)** — sequential 4-gate enforcement; a gate can't pass until the prior one does, and Always-On is blocked until all four pass.
6. **Demand shaping (R2)** — six shapes, each with a projected monthly cost.
7. **Agent querying** — ask "why is my spend spiking?", "which model should I switch to?", "what's my riskiest workload?", "show today's budget status" and get specific, data-grounded answers.
8. **Unit economics (R1)** — cost per call / resolved query / active user / deflection, not cost per VM.

### Architecture

**Front-end (React) and back-end (Node.js) live in one Next.js app.** File-based
routing under `pages/` serves the React front-end; `pages/api/*` are the Node.js
back-end routes.

```
pages/
  index.tsx     Front-end: Value review, the findings queue (src/findings/FindingsPage)
  workloads.tsx Front-end: the workload dashboard (list + detail tabs + alert ticker)
  hello.tsx     Front-end: /hello reference slice (src/hello/HelloPage)
  api/
    hello.ts    Back-end: Node.js API route returning a HelloMessage (source: 'live')
src/
  types/        Data model (§2): Workload, ModelEntry, BudgetProfile, Alert, AgentQuery
  data/         Seed data: workloads, models, budgets, alerts
  lib/          Pure logic: forecast math (§6), derive, scales, budgetStatus,
                modelCompare, demandShape, format helpers
  store/        Zustand store — selection, gate sequencing, shape + threshold edits, chat
  ai/           AIClient seam — MockAIClient (default) + LiveAIClient (calls /api/v1/ai/chat)
  components/
    layout/     AppShell (NavBar + the shared ChatPanel) + Footer (alert ticker)
    workload/   Left panel: list, card, value-ratio bar, gate dots, filters
    detail/     Center tabs: Budget, Multi-Model, Governance, Demand, Unit, Alerts + KPI cards
    ai/         ChatPanel: chat + quick prompts
```

### The /hello reference flow

`/hello` is the reference front-end → back-end path. The React page `pages/hello.tsx`
renders `src/hello/HelloPage`, which talks to a typed `HelloClient` seam. The live
client fetches the Node.js back-end route `pages/api/hello.ts` (`source: 'live'`); the
mock client returns an in-memory greeting with no network. Same contract, swappable
implementation — mirroring the AI seam below.

### The AI seam

The agent is behind a clean `AIClient` interface (`src/ai/`). By default the
browser uses the **data-grounded `MockAIClient`**, which computes real answers
from the seed data — every cost cited with its value ratio (spec §7.1).
`NEXT_PUBLIC_AI_MODE=live` (a routing flag, not a credential) swaps in
`LiveAIClient`, which posts the conversation to the server route
`/api/v1/ai/chat`. That route picks the model server-side with `AI_PROVIDER`
(default `mock`) and, for a live provider, builds the system prompt from its own records; API keys
such as `ANTHROPIC_API_KEY` stay on the server (see *AI providers* below).
**The app runs fully without a key.**

### FinIO — the agent-to-agent (A2A) interchange

FinIO is the agent-to-agent FinOps interchange layer: a way for the Ratio agent
to exchange cost-and-value data with another company's agent over plain HTTP/REST.
It is **not a new protocol** — it is FOCUS-shaped JSON moved through a small
handshake, behind the same typed client seam as `/hello` and the agent.

Two front-end routes: **`/finio`** is the public overview (what it is, what
crosses the wire, what v1 deliberately is not), and **`/finio/demo`** is the live
exchange — mock/live toggle, FOCUS version picker, and the returned rows. The
overview is served from the app rather than a marketing site on purpose: FinIO
needs server-side routes, which static site builders cannot run on any plan, so
hosting the explainer here keeps `/finio/demo` a real route instead of an iframe
and keeps the design tokens shared.

The exchange is two synchronous steps:

| Step | Route | Purpose |
|---|---|---|
| 1 | `POST /api/v1/a2a/handshake` | Authenticate the peer, negotiate a FOCUS version, mint a short-lived session. |
| 2 | `GET /api/v1/finio/export` | Return FOCUS rows shaped to the version that session agreed to. |

Both routes are composed with `withGateway` (method guard, payload limit,
per-tenant rate limit, structured logging, `{error:{code,message}}` envelope) and
sit under the `/v1/` prefix the API-First rule requires. The unversioned
`/api/a2a/handshake` and `/api/finio/export` paths remain as deprecated aliases.

**One schema, two transports.** FinIO does not define its own FOCUS types. Rows
are built by the same code as the cost-ingest doors (`src/costsource/`), so a row
that arrives over A2A is structurally identical to one that arrives through
`/ingest/focus` — full FOCUS v1.0 core columns, additive columns up to the
negotiated version, and the `x_Ratio*` value extensions that carry the
denominator FOCUS does not model (R4).

**Version negotiation is real, not decorative.** The responder honours any
version in the canonical v1.0–v1.4 range and emits rows shaped to whichever one
was agreed — the negotiated version is signed into the session token, so the
export cannot quietly ignore it. A version outside that range returns `409`
with the supported range (`supported: ["1.0", …, "1.4"]`); the requested
value is never echoed.

**Trust boundary.** `FINIO_PEER_TOKEN` gates the handshake; when it is unset the
handshake does not enforce a peer token, so the offline demo runs with zero
config. A successful handshake returns a session id signed with
`FINIO_SESSION_SECRET` (random per process when unset) that carries its own
expiry — no server-side session map, so it works across instances. Sessions
travel in `X-FinIO-Session`, peer tokens in `X-FinIO-Peer-Token`; `Authorization`
is left to the gateway's per-tenant credential so two differently-scoped secrets
never collide on one header. The browser never holds the peer token (no
`NEXT_PUBLIC_` copy exists — it would be compiled into the client bundle), so
with `FINIO_PEER_TOKEN` set the `/finio/demo` page's live mode shows "peer
authentication required" and peer agents call the API with `X-FinIO-Peer-Token`.
In a gateway-authenticated deployment — `RATIO_API_TOKEN` set, or a live AI /
CM provider selected — the gateway's own `401` (missing `Authorization:
Bearer`) comes first, so the page shows a generic exchange failure rather than
the peer-auth guidance; call the API with both the Bearer token and
`X-FinIO-Peer-Token`.

**Mock and live differ only in transport.** `MockFinioClient` runs the same
exchange rules as the route — same negotiation, same session expiry, same 400 /
401 / 409 messages — and both build rows from the same function. A test asserts
the two row sets are deep-equal.

**Out of scope for v1:** real auth infrastructure (OAuth, mTLS, key rotation),
persistence, multi-party fan-out, async/webhook push, full FOCUS column coverage,
and a genuinely external counterpart — live mode calls this app's own routes,
proving the transport path rather than a partner integration.

## Deferred to later waves

These need live services or secrets and are out of Phase 1 scope:

- The live LLM path is built but inactive until `AI_PROVIDER` is set (see *AI providers* below)
- The standalone REST API engine + webhooks (spec §14, acceptance items 9–10)
- Slack/email report delivery (§9)
- Auth + team scoping (§11 Sprint 3+)

## Cost connectors — on-prem, private cloud, public cloud

Native cost-source connectors are wired into the cost-ingest seam
(`src/costsource/`) and are **live, credential-driven**: each connector goes live
as soon as its environment variables are set on the server — no feature flag, no
code change. Until then it reads as **available** and makes no network calls. Its
`COSTSOURCE_*_LIVE` flag is a kill-switch: set it to `false` to keep a configured
connector off (`true` makes a missing variable show as *incomplete* rather than
*available*). Only the transport (auth + fetch) is source-specific; every
connector reuses the FOCUS v1.0–v1.4 → v1.4 normalization shim and Ratio's value
denominator.

| Connector | Source id | Coverage | Required env | Optional env |
|---|---|---|---|---|
| Azure Cost Management | `azure-cost-management` | public_cloud | `AZURE_FOCUS_EXPORT_URL`, `AZURE_FOCUS_SAS` | — |
| AWS Data Exports | `aws-data-exports` | public_cloud | `AWS_FOCUS_EXPORT_BUCKET`, `AWS_REGION`, `AWS_ACCESS_KEY_ID`, `AWS_SECRET_ACCESS_KEY` | `AWS_SESSION_TOKEN`, `AWS_FOCUS_EXPORT_PREFIX`, `AWS_S3_ENDPOINT` |
| GCP BigQuery FOCUS export | `gcp-bigquery-focus` | public_cloud | `GCP_FOCUS_BQ_DATASET`, `GCP_PROJECT_ID`, `GOOGLE_APPLICATION_CREDENTIALS` | — |
| Kubernetes (OpenCost / Kubecost) | `kubernetes` | private_cloud | `KUBERNETES_FOCUS_ENDPOINT` | `KUBERNETES_FOCUS_TOKEN` |
| Nutanix Cloud Manager | `nutanix` | on_prem | `NUTANIX_ENDPOINT`, `NUTANIX_API_KEY` | — |

How each one reads its data (`src/costsource/transports/`, web-standard APIs only
— no cloud SDKs, runs on Node 20+ and edge runtimes):

- **Azure** — lists the export container with the SAS (needs `r` + `l`), picks
  the latest run for each requested month and reads ONLY the blobs its
  `manifest.json` lists (no manifest, or a listed blob missing → error).
  `AZURE_FOCUS_EXPORT_URL` must name the container (+ optional path); a
  single-blob URL is rejected because one file cannot be verified as complete.
- **AWS** — `ListObjectsV2` + `GetObject` signed with SigV4 (verified against the
  AWS reference vectors); for each billing period in the window it reads ONLY
  the `dataFiles` of the `metadata/BILLING_PERIOD=YYYY-MM/…-Manifest.json`
  manifest (no manifest, or a listed file missing → error). `AWS_S3_ENDPOINT` points the same reader at an **S3-compatible store
  (MinIO, Ceph RGW, StorageGRID)** for on-prem / private-cloud exports.
- **GCP** — service-account JWT → OAuth token → parameterized BigQuery query over
  the window. `GOOGLE_APPLICATION_CREDENTIALS` may be a file path, inline JSON,
  or base64 JSON (for hosts without a filesystem).
- **Kubernetes / Nutanix** — HTTPS GET of the connector's FOCUS export endpoint.

Exports may be CSV, JSON, or NDJSON, optionally gzip-compressed. Parquet is
rejected with a clear message (configure the export as CSV). The endpoint URLs
may embed `{start}` / `{end}` placeholders for server-side window filtering.

**The location variable is the anchor.** Hosts often inject generic cloud
credentials (AWS keys on Lambda, Google ADC on GKE). A connector is only
*incomplete* once its location (export URL, bucket, dataset, endpoint) is set;
before that it is simply *available*.

**Real billing data is never served anonymously (deny by default).**
`GET /api/costsource/rows`, `/findings` and `/health` serve only the two
offline sandbox sources (`pointfive-sandbox`, `focus-file-sandbox`) without a
token. Every other source id — live connectors, PointFive live, and unknown ids —
requires `Authorization: Bearer <RATIO_API_TOKEN>` (compared in constant time)
and is refused outright when no token is configured; unknown ids answer 404 only
after authentication. The token must be at least 32 characters with at least 10
distinct characters: a weaker configured `RATIO_API_TOKEN` refuses live cost data
with 503 (sandbox sources are unaffected; the AI chat / change-management gateway
still accepts it but logs a one-time warning). Failed authentications — on rows, findings,
health, `/api/costsource/sources` and `/api/v1/connectors` alike — share one
count per client IP (an IPv6 client by its /64); after 1,000 in a minute that client's further failed
attempts get 429, while a request with the valid token always passes. The client
IP is the socket address; `X-Forwarded-For` is ignored unless `RATIO_TRUSTED_PROXY_HOPS=N`
(integer ≥ 1) declares N trusted proxies, in which case the Nth entry from the
right is used (a one-time warning is logged when a multi-hop `X-Forwarded-For`
arrives without it). The limiter is **per process** — each serverless instance counts
separately — so a shared store is a deployment-brief item. `GET
/api/costsource/sources` and `GET /api/v1/connectors` show live connector
status only to authenticated callers; anonymous callers see the neutral
registry. The offline demo is unchanged.

**Fail loudly, never partially.** A connector either returns the complete data
for the window or errors: too many export files, a truncated listing, a missing
billing month in a multi-month window, an exhausted BigQuery page cap, or an
invalid row is an explicit error naming the artifact and row. Rows must carry
`BilledCost`, `ChargePeriodStart` and a known ISO-4217 `BillingCurrency`; dates
are strict ISO-8601 (no offset means UTC); numbers are plain decimals. Each row
keeps its own currency — mixed currencies are never summed. Window bounds must
be `YYYY-MM-DD` (00:00Z) or `YYYY-MM-DDTHH:MM[:SS[.fff]]` with optional `Z` /
`±hh:mm` (none = UTC) and start < end; anything else is a 400. A manifest larger
than 1 MiB or an export object larger than 512 MiB (counted while streaming) is
an `export too large` error. Upstream
error bodies are never returned to API callers — only label + HTTP status; the
body is logged server-side, redacted and truncated.

**Automation.** `GET /api/v1/connectors` returns every connector's
server-resolved state and the env names that connect it; add `?probe=true`
(requires `Authorization: Bearer <RATIO_API_TOKEN>`) to health-check every
configured connector in parallel — suitable for a deploy pipeline or uptime
monitor. The `/connectors` page shows the same state; its **Test connection**
button probes sandbox sources only — the browser never holds an API token, so
live connectors are probed through the authenticated API.

PointFive (live) is the one exception: it routes through PointFive's broker (a
controlled-egress path), so it stays explicitly opt-in behind
`COSTSOURCE_POINTFIVE_LIVE`.

## AI providers — any API, any open-weight model

The agent's LLM is chosen server-side by `AI_PROVIDER`; keys never reach the
browser. Claude and OpenAI use their SDKs; every other provider speaks the
OpenAI-compatible chat-completions format through one adapter, so the agent is
not tied to any vendor.

| `AI_PROVIDER` | Reaches | Env |
|---|---|---|
| `mock` (default) | Offline, data-grounded mock | — |
| `claude` | Anthropic | `ANTHROPIC_API_KEY`, `ANTHROPIC_MODEL` |
| `openai` | OpenAI | `OPENAI_API_KEY`, `OPENAI_MODEL` |
| `mistral` | Mistral La Plateforme | `MISTRAL_API_KEY`, optional `MISTRAL_MODEL` (default `mistral-large-latest`), `MISTRAL_BASE_URL` |
| `qwen` | Alibaba Cloud Model Studio (DashScope, compatible mode) | `QWEN_API_KEY` or `DASHSCOPE_API_KEY`, optional `QWEN_MODEL` (default `qwen-plus`), `QWEN_BASE_URL` |
| `openllm` (aliases `ollama`, `vllm`, `tgi`, `lmstudio`, `llama.cpp`, `open-weight`) | Any self-hosted open-weight model — Llama, Mistral/Mixtral, Qwen, DeepSeek, Gemma, Phi… | `OPENLLM_BASE_URL`, `OPENLLM_MODEL`, optional `OPENLLM_API_KEY` |

Any other hosted OpenAI-compatible service works through `openllm` by pointing
`OPENLLM_BASE_URL` at it. Selecting any live provider turns gateway auth on
(`RATIO_API_TOKEN`), so a paid model endpoint is never exposed unauthenticated.
Gateway routes fail closed by default: with no token configured, or if the auth
check itself fails, the answer is 401 or 503. Local fixture-only simulation needs
`RATIO_SIMULATION=1` with `RATIO_ENV=development` or `test`; it never applies
when a token or a live provider is configured (that part covers the gateway gate only; the simulation routes do not look at the token). Two gates use this switch:

- Gateway routes (`src/server/gateway/simulationMode.ts`): refuse when
  `VERCEL_ENV=production`; under `NODE_ENV=production` they also need
  `RATIO_SIMULATION_IMAGE=1`, which only `infrastructure/simulation/Dockerfile` sets.
- Simulation routes (`/api/v1/simulation/*`, `src/simulation/server/enabled.ts`):
  refuse when `VERCEL_ENV=production`. They do NOT look at `NODE_ENV` and do not need
  `RATIO_SIMULATION_IMAGE` (CI acceptance and the local image run `next start`).

Known limitation, security-sprint item: the two gates differ under
`NODE_ENV=production` (the gateway needs the image opt-in, the simulation routes do not).
`VERCEL_ENV` is matched exactly (`Production` or ` production` do not match).

Rule for production deployments: never set `RATIO_SIMULATION_IMAGE`,
`RATIO_SIMULATION`, or a `development` or `test` `RATIO_ENV`. The image opt-in
alone never enables simulation, and `VERCEL_ENV=production` always refuses both gates.

Durable design rules live in `.obvious/obvious.md` (Design Guidance) and the
routine skills under `.obvious/skills/`. The full v1 design specification is
preserved as an ephemeral Obvious artifact (point-in-time snapshot), not checked
into the repo — see the `doc-authoring` skill for this workflow.


## Engagement mode

Ratio 1.0 is being packaged as a single-customer engagement tool: one instance serves exactly one engagement. After R3
an operator will import authorized billing **files**; today (R2) reviewers sign in as named users and read the
engagement report, whose cost, coverage and reconciliation content grows with the later rows. Each statement below is labeled with what works today and which row the rest needs.

- Works today: the image, the compose stack, Postgres and the object store, database migrations, the existing worker
  commands, and the engagement config check (row R1, described under *Engagement config*).
- After R2: named users and sign-in. After R3: file import. After R11: init, backup, restore, reset.

### Engagement config

Works today (R1): `RATIO_MODE=engagement` selects engagement mode and `RATIO_ENGAGEMENT_CONFIG=/absolute/path/engagement.json`
names the config (mount it read-only). Works today: the app server validates the file at startup and, on any invalid
or missing key, logs one `engagement_config_invalid` line naming the keys (for example `budgets[0].monthly`), never
the values, and the app refuses to start today: **the process exits with code 1**. Any other `RATIO_MODE` value is
also an error (startup reports it; it does not exit the process). Outside engagement mode nothing changes. Under the
compose stack below, `restart: unless-stopped` restarts an app that exits, so check `$C logs app`. The worker reads
the config today only for `fetch` (managed retrieval); the migrator does not read it.

The file declares: `engagementId`, `tenantId` (the single tenant the published-costs reader is bound to; in
engagement mode `RATIO_API_TENANT_ID` must not be set), `displayName`, `currency`, `sources[]` (id, FOCUS
`providers`, `layout`, and a typed `metadata` block: provenance, scope and period, delivery, financial control
totals, overlap), `allocation` (workload and owner tag keys, sub-account map, workload owners, shared-cost rules
named after `src/attribution/allocation.ts`), `budgets[]` (monthly decimal string per workload, at least one cent),
`scenarios[]` (current and candidate model from the registry plus assumptions) and an optional `outcomesFile`.
Metadata fields are all required; `unknown` and `not_available` are valid explicit values and a blank is never
defaulted. Each source may carry a `retrieval` block (`file-drop`, the default, or `managed` with a connector name,
`params` and a `secretRef` that is the NAME of a secret, never a value). The schema accepts every documented value,
but `SUPPORTED_IN_THIS_BUILD` in `src/engagement/config.ts` lists what this build accepts today (file-drop, managed
for the approved connector `aws-data-exports` only, CSV or CSV gzip); anything else stops startup with
`<key>: not implemented in this build`. Accepting a managed source starts nothing in the app: only the worker `fetch`
command retrieves, and it is NOT VERIFIED against a real AWS export (`docs/connectors/aws.md`, which also lists the
`bucket`, `prefix` and `exportName` rules).

`loadEngagementConfig(path)` returns the config plus the sha256 of the file bytes so reports can stamp which
configuration produced them. A SYNTHETIC example for the public FOCUS 1.0 sample is
`fixtures/engagement/example/engagement.json`.

### Install

Requires Docker with the Compose plugin. Everything runs from one image (`infrastructure/simulation/Dockerfile`,
target `engagement`: production mode, non-root, read-only root filesystem, all capabilities dropped, `/state` the
only writable volume). Postgres 16 and SeaweedFS are pinned by digest. The app listens on `127.0.0.1` only.
Run the steps in this order; `C` is the compose command.

```bash
cp .env.engagement.example .env.engagement        # fill in URL-safe passwords and the two file paths
export C="docker compose --env-file .env.engagement -f infrastructure/engagement/compose.yaml"
$C up -d postgres s3                              # works today
# Database roles and logins: create them before the first migration (needs R11 init; no command exists yet).
$C --profile jobs run --rm migrator               # works today once the roles exist
# Evidence bucket `ratio-engagement-evidence` (R11 init will create it). Until then create it with any S3 client on the
# internal network; the S3 SDK in the image can do it. This one-liner was not run in the release pipeline.
$C --profile jobs run --rm --entrypoint node worker -e "const s=require('@aws-sdk/client-s3');new s.S3Client({endpoint:'http://s3:8333',region:'us-east-1',forcePathStyle:true,credentials:{accessKeyId:process.env.RATIO_EVIDENCE_S3_ACCESS_KEY_ID,secretAccessKey:process.env.RATIO_EVIDENCE_S3_SECRET_ACCESS_KEY}}).send(new s.CreateBucketCommand({Bucket:'ratio-engagement-evidence'}))"
$C up -d --build app                              # http://127.0.0.1:3100 behind your TLS proxy; config check and sign-in work today
$C --profile jobs run --rm worker doctor          # works today; any worker command runs the same way
```

### Configure

`RATIO_ENGAGEMENT_CONFIG_FILE` (the engagement config, read by the app today) is mounted read-only at
`/config/engagement.json`; the container reads it at start, so after editing run `$C restart app`.
`RATIO_ENGAGEMENT_USERS_DIR` names a host directory that holds only `users.json` (the users directory, today). Create it
owned by uid 1000 (the image's user) with mode 0700, e.g. `mkdir -m 0700 /srv/ratio/users && sudo chown 1000:1000
/srv/ratio/users`. Today it is mounted as a directory at `/config/users`: read-only for the app, writable only for the
`users` job, which replaces `users.json` crash-atomically (temp file, fsync, rename, fsync of the directory) and keeps
its lock `.users.lock` there. The app validates the directory at start and the session API reads it again on each
request, so a role change, suspension or binding change applies to the next request without a restart. Today `users
suspend` also deletes the user's sessions; a session of a user suspended by hand is refused on the next request and
stays stored until it expires. A lock left by a crashed job is reported as stale after 10 minutes: check that no
`users` job runs, then delete `.users.lock` in that directory.

The compose file sets, today, `RATIO_ENGAGEMENT_STATE` (`/state/sessions.sqlite`, on the `state` volume: keep that
volume dedicated to this instance), requires `RATIO_ENGAGEMENT_ORIGIN` (exactly `https://host[:port]`, the origin users
open through your TLS proxy, with no path and no trailing slash; any other form makes the sign-in routes answer 503)
and takes `RATIO_TRUSTED_PROXY_HOPS` (default 1: one TLS proxy appends to `X-Forwarded-For`, so failed sign-ins are
counted per client) and `RATIO_OIDC_CLIENT_SECRET_PRIMARY` from `.env.engagement`; add one line per further identity
connection under the NAME its `clientSecretRef` gives. Compose interpolates the whole file for every command, so even
the `users` job needs every required variable of `.env.engagement` set (database and S3 passwords included).

The worker runs with `RATIO_ENV=staging` (the app and migrator with `production`): the worker's S3 settings refuse
`http` endpoints under `production`, and the bundled object store is `http` on the internal network. `staging`
enables no simulation, synthetic provider or test hook.

### Use

View: today open `<RATIO_ENGAGEMENT_ORIGIN>/engagement` through your TLS proxy and use the "Sign in with <connection>"
link. The existing worker commands (`sync`, `replay`, `quarantine show`, `doctor`) run through
`$C --profile jobs run --rm worker <command>`.

Users (works today): `$C --profile jobs run --rm -T users list`, then `add --id <id> --name <name> --role
<viewer|analyst|connector_manager|tenant_admin> --by <admin id or operator>`, `set-role`, `set-password`, `suspend`,
`unsuspend`, `revoke-sessions`, `bind --id <id> --connection <connection id> --subject <IdP subject>` and `unbind`.
`--by` is an audit label, not authentication: it must be `operator` or an active tenant_admin, nobody may act on
themselves, and the last active tenant_admin can be demoted or suspended only with `--by operator --force`. Whoever can
run this job controls the users directory. Passwords (for `add --password-stdin` and `set-password --password-stdin`)
are read from the first line of stdin: pipe them, never type them at a terminal, and keep `-T` so compose passes the
pipe (e.g. `printf '%s\n' "$PW" | $C --profile jobs run --rm -T users set-password --id alice --password-stdin --by
operator`). There is no password page today: local credentials work only through the `POST /api/auth/login` API (JSON,
same-origin `Origin` header), meant for recovery and automation; today people use the browser through an OIDC
connection, so configure one and bind each person.

Every changing command takes `--by` (works today; `U="$C --profile jobs run --rm -T users"`):

```sh
$U list
$U add --id <id> --name <name> --role <viewer|analyst|connector_manager|tenant_admin> --by <admin id|operator> [--password-stdin]
$U set-role --id <id> --role <role> --by <admin id|operator> [--force]
printf '%s\n' "$PW" | $U set-password --id <id> --password-stdin --by <admin id|operator>
$U suspend --id <id> --by <admin id|operator> [--force]
$U unsuspend --id <id> --by <admin id|operator>
$U revoke-sessions --id <id> --by <admin id|operator>
$U bind --id <id> --connection <connection id> --subject <IdP subject> --by <admin id|operator>
$U unbind --connection <connection id> --subject <IdP subject> --by <admin id|operator>
```

If the users directory is owned by root or another uid than 1000, or its mode lets the job not write it, the app's
sign-in routes answer 503 and the `users` job fails with `users.lock_failed` or `users.read_failed` (`EACCES`): fix it
with `chown 1000:1000 <dir>` and `chmod 0700 <dir>`. In this release pipeline the `users` job has not been run end to end
through `compose run` (Docker was not run); the compiled CLI is exercised today by a compile-and-run smoke test under a
read-only parent directory.

Today the OIDC routes (`/api/auth/oidc/start?connection=<id>` and `/api/auth/oidc/callback`) work for an enabled
`identityConnections` entry: register `<RATIO_ENGAGEMENT_ORIGIN>/api/auth/oidc/callback` exactly at the IdP, put the client
secret in the environment variable named by `clientSecretRef`, and bind each person explicitly (`bindings`); an
unbound account gets "not provisioned" and no session. The app must reach the IdP over https on a public address.

### Known limitations

- File import only for verified data (the import command arrives after R3): there are no live-verified provider
  connectors in this release; the AWS Data Exports managed retrieval is built but NOT VERIFIED against a real export.
- One engagement per instance: run a second instance for a second customer.
- FOCUS parsing is verified on real exports for 1.0 only; FOCUS 1.1 to 1.4 have synthetic fixtures only.
- The base image tag is not pinned by digest (shared with the simulation image); the Postgres and SeaweedFS images are.
- The bundled object store has no access control and is reachable only from the internal compose network.
- Report PDF (`format=pdf`): bundled Noto fonts (SIL OFL 1.1; `assets/fonts/PROVENANCE.md`). It draws Latin, Greek,
  Cyrillic, common symbols, Simplified Chinese, Japanese and Korean (Basic Multilingual Plane only). It answers 422
  `pdf_unsupported_text` (download XLSX or JSON for the full text) for complex or right-to-left scripts, emoji, combining
  marks, letters the font only composes from base + mark (ẹ ị ọ ụ ṣ ṃ ṅ ḿ ǹ: the dot below of Vietnamese and Yoruba),
  characters above U+FFFF (e.g. CJK Extension B), CJK radicals (U+2E80-U+2FDF), code points that normalization replaces
  (CJK compatibility ideographs, U+2329/U+232A), TAB and other control characters, and a PDF that would use both code
  points of one shared glyph (e.g. U+FF5E with U+301C, or U+2460 with U+2780; either alone is fine) or a character
  sequence the font joins (vertical kana repeat marks). Han characters use Simplified Chinese glyph forms; ligatures are
  off. CJK text counts 10 per character (and 10 per font switch) toward the PDF text caps; one PDF render runs at a
  time (503 `pdf_busy`, retry).

### Coming from other rows

To be filled in by those rows; the commands do not exist yet.

- Import a billing file (operator CLI; R3 is pending).
- Init, backup, restore and reset (operator lifecycle command; R11 is pending), including database role and bucket creation.

## Saved customer workflow simulation

Requires Node 22.13+ (built-in SQLite; see Quick start). Run `npm ci`, then `npm run simulation:start`,
and open http://localhost:3000/simulation. Choose one of the six fixture identities
across Acme and Northstar. Technical, procurement and executive permissions come
from the server session; changing the view does not change permission.

Each tenant receives a reconciled June 2026 cost ledger automatically. Import the
AWS, Azure and GCP fixtures, inspect workloads and findings, request a change as
Alex, approve and fund it as Jordan or Morgan, then apply it as Alex. Reload or
restart the service to verify persistence. Reports, PDF/XLSX exports and mock AI
use the saved tenant snapshot. Email/Slack delivery and provider changes are
simulated; no messages or cloud actions are sent.

SQLite state defaults to `.ratio-simulation/customer.sqlite`; override with
`RATIO_SIMULATION_DB`. Back up this file with the service stopped. Remove it to
reset the fixture. `PORT` changes the listening port; set
`RATIO_SIMULATION_ORIGIN` to the exact browser origin when using a different host.
Sessions expire after one hour. The endpoints require `RATIO_SIMULATION=1` and
`RATIO_ENV=test` or `development`; the start script refuses a production environment.
Never enable the mock identity selector on a customer deployment.

For browser acceptance, run `npx playwright install chromium`, then
`npm run simulation:test`. The suite builds and serves the app with simulation
enabled, using isolated build output and a fresh database. `RATIO_TEST_PRODUCTION=0`
selects a development server instead. The suite covers
all three personas, saved imports and approvals, exports, mobile screens, session
revocation, tenant boundaries, CSRF, stale writes and separation from live APIs.
`RATIO_CHROMIUM_PATH` optionally selects an already installed Chromium binary.

Before customer release, dev-mode acceptance must verify real OIDC identity and
tenant/role mapping, real account ingestion and reconciliation, PostgreSQL-backed
production persistence, live provider authorization/rollback, real report delivery
and recovery. This SQLite simulation is a development workflow, not a production
authentication or storage replacement. FinIO, Tokenomics, Prediction and CostSource
remain separate fixture sandboxes; their experiments do not update the saved ledger.

### Initiative outcome accountability

Open **Measure initiative outcomes** from the saved customer workspace, or the
**Outcomes** tab in Workloads. Each initiative stores an accountable owner and
role, one primary performance metric, a pre-AI baseline, an AI observation,
evidence references, a target and benefit/full-cost decision thresholds.

Technical, Executive and Procurement identities can enter the foundation records.
Executive or Procurement verifies measured value submitted by another identity
and records business decisions. These permissions are provisional and can be
refined independently of the calculation model.

Revenue contribution is incremental revenue × contribution margin × AI attribution.
Use contribution margin before the AI costs recorded in the full-cost breakdown.
Cost savings are actual spending reductions × attribution. Quality and risk are
nonfinancial evidence for the performance goal; they are never automatically
converted to cash. Assumed and projected benefits stay separate from reviewed
measured benefits. Reviewers must reconcile overlapping claims. References and
methods are recorded metadata; external evidence is reviewed by the user.

Full cost combines the observation-period model-usage ledger with infrastructure,
implementation allocation, oversight and ongoing labor. Each supplemental category
can be unknown, assumed, projected or measured. Unknown is not zero: confirmed
zero needs an evidence reference. A return requires model-ledger coverage for
every observation day, all cost categories recorded as measured and independently
reviewed financial value. Pre-AI and AI periods must have equal duration.

Net ROI is (reviewed financial benefit − full cost) / full cost. Decision thresholds
use benefit / full cost: default stop below 0.5×, change below 1×, continue at 1×,
and expand at 3× with the performance target met. Continue and expand enforce
those requirements; expand also requires all four governance gates. A business
decision records authorization and rationale; it does not execute a provider change.

Editing value or its performance basis removes its verification. Changing observation
dates clears period-specific supplemental costs. Changing evidence, cost, threshold
or governance marks prior decisions for renewed review. Prior decisions retain
their input snapshots. Existing simulation workspaces upgrade automatically while
preserving imports, spend, budgets and revision numbers.

Reports include the saved outcome summary. PDF adds an accountability appendix;
XLSX adds Outcomes, Value Evidence, Full Costs and Decision History sheets. The
original operating dashboard keeps its seeded value assumptions and labels them
separately from measured full-cost returns. Run `npm run simulation:test` for
customer and outcome persona journeys, including mobile entry and report checks.

### Embedded agent workflow foundation

Open **Customer workflow → Open agent workflows** to queue persisted outcome reviews, simulate processor interruptions, retry under bounded leases, and route proposals to an independent Executive/Procurement reviewer. The deterministic engine reads saved outcome evidence and proposes tasks; acceptance does not execute a financial or cloud change.

`npm run simulation:worker` provides a bounded dedicated worker with explicit simulation environment and tenant configuration. `npm run simulation:storage -- backup|restore SOURCE DESTINATION` creates verified snapshots and restores to a new file with sessions invalidated. Optional local container scaffolding lives under `infrastructure/simulation`.

See [the architecture controls, runbook and release prerequisites](docs/evidence/agent-infrastructure-foundation.md). This foundation remains simulated; production identity, cloud deployment, HA and live-provider validation are pending.

### Frank Coster

Frank Coster is Ratio’s FinOps accountability partner: calm, candid and grounded in evidence. Open **Ask Frank Coster → Work through evidence and approvals with Frank**, or **Customer workflow → Open agent workflows**.

The guided workspace pairs questions with the owner/baseline, value evidence, full cost and decision path. **Review with Frank** creates a persisted proposal with role-specific next steps through a bounded server-side tool. Independent human review and existing financial decision permissions still apply. Operational controls are available below the guided interface.

Simulation answers read the saved tenant workspace and show their source revision. Conversation does not execute approvals or provider actions. Frank has no provider credentials, shell access or external-message authority in this simulation; connecting a live model or provider requires the later dev validation.

### Executable completion loop

`npm run governance:test` runs a focused local governance suite: all six simulated identities, rejected-write atomicity, tenant separation, independent approvals, financial evidence, bounded Frank jobs, connector configuration/auth boundaries and recovery. It records source-fingerprinted results in `.ratio-build/governance.json`. It never starts GitHub Actions or accesses live accounts.

`npm run readiness:check` evaluates `scripts/completion/checklist.json` and writes `.ratio-build/readiness.json`, covering UI, backend, connector adapters, governance, identity and Frank. It distinguishes source presence from passing checks and ignores evidence from a different source fingerprint. All real-identity, live-data, infrastructure and release acceptance requirements remain open; this local checklist cannot certify production readiness. Refresh the focused governance evidence after changing source.

`npm run build:verify` executes lint, types, the full unit suite, build, bundle isolation and all customer/Frank browser workflows. It writes atomic gate results and the next unfinished task under `.ratio-build/`. A nonzero exit means the product is not complete, even when selected checks passed. `-- --gates=lint,types,unit` narrows a diagnosis without passing omitted gates. Evidence belongs to a source fingerprint; changing source invalidates previous passes.

`npm run build:continue` performs up to three implement/verify iterations when `RATIO_BUILD_AGENT_ARGV` contains a configured coding agent's JSON argument array. The task and current evidence are passed on stdin with local-only authority. Without a coding executable it stops with an explicit blocker; a scheduled Codex turn can instead implement `.ratio-build/next-task.json` using native tools and rerun verification. The runner never silently installs or authenticates an agent. No-source-change, unavailable tools, timeouts and external prerequisites stop repetition.

Locks use Linux `flock`, released by the kernel when their owning process exits, including a crash. Lock files remain as owner metadata (token, host, PID namespace, start time and release state); their presence is not evidence of a live owner. Never delete or rename these files: changing the inode can allow overlapping owners. If `flock` is unavailable the runner stops safely. For native coding turns, start `node scripts/completion/lock.mjs hold`, retain its running execution session and returned token throughout edits and verification, then run `node scripts/completion/lock.mjs release TOKEN` in a finally step and wait for the holder to exit. A busy lock means defer; do not edit concurrently. Reacquisition after a terminated holder requires no manual stale-file cleanup.

`scripts/completion/plan.json` retains remaining storage/container, ingestion, real identity, live data, model runtime, production infrastructure and release acceptance work. External gates remain open until their chosen integration and evidence-backed acceptance can be implemented; they cannot be declared complete by simulated tests. CI now includes a dedicated customer/Frank browser-acceptance workflow on PRs, with retained evidence. GitHub execution begins only after the branch is authorized for publication.
