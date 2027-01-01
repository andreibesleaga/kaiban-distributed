# Security Policy

## Supported versions

| Version | Supported |
| ------- | --------- |
| 2.x | ✅ |
| < 2.0 | ❌ |

Security changes in 2.0.1 (the full list for every release is in [CHANGELOG.md](CHANGELOG.md)): production boot refuses missing, short (< 32 bytes) or repeated signing
secrets (`ALLOW_INSECURE_PRODUCTION=true` lets a missing one through, with a warning); HITL decisions
validate the task id and are rate-limited per connection; probe routes have their own, higher limit.
Not in 2.0.1: an operator stop command (shipped in 2.1.0, below), role checks on HITL decisions and on
control routes, and per-run tokens for the board (the last two are planned for a later version).

Security changes in 2.0.2: a board token is rejected on the A2A and MCP routes and an A2A token is
rejected on the board socket, by the `role` claim the token helpers already issue (this matters when
both secrets are equal; hand-signed tokens must carry `board-viewer` or `a2a-client`); each probe
route (`/health`, `/ready`, `/startup`) has its own 120 per minute bucket per client.

Security changes in 2.1.0: the emergency STOP ALL (`POST /control/stop-all` and the `control:stop-all`
socket event, only with `CONTROL_PLANE_ENABLED=true`). It always needs a board token and is refused
when `BOARD_JWT_SECRET` is unset. Every valid board token can stop everything: there are no roles
yet. Limit: 5 commands per 10 s per token holder. See
[SECURITY_FEATURES.md](docs/security/SECURITY_FEATURES.md#31-http-gateway-hardening).
Role checks on HITL decisions and per-run board tokens are not part of 2.1.

Security changes in 2.1.2: refused STOP ALL attempts are counted separately, 30 per 10 s per client
address, so anonymous traffic cannot use up an operator's budget. The saved stop marker
(`kaiban-control:stopped-at`) and the control channel are signed when `CHANNEL_SIGNING_SECRET` is
set; with `NODE_ENV=production` the control plane refuses to start without it. The full lists are in
[CHANGELOG.md](CHANGELOG.md) and [MIGRATION.md](MIGRATION.md#211--212-audit-fixes).

Operator guidance for STOP ALL (who may stop, how to mint and keep a board token, the clock caveat):
see the README, [Emergency STOP ALL](README.md#emergency-stop-all-210).

One gateway with its Redis serves one tenant: every valid A2A token can read or cancel any A2A task whose id it knows.
A team that must not see the others' tasks needs its own gateway and its own Redis (and Kafka, if used),
because task records and queues have fixed names in the broker. Outside `NODE_ENV=production` the gateway
starts without `BOARD_JWT_SECRET` and `A2A_JWT_SECRET`, accepts unauthenticated clients, and logs one
warning that names the unset secrets.

## Reporting a vulnerability

Please report security issues **privately** — do not open a public issue.

- Preferred: open a [GitHub private security advisory](https://github.com/andreibesleaga/kaiban-distributed/security/advisories/new).

We aim to acknowledge within **5 working days** and to provide a remediation
timeline within **15 working days**. Please allow a **90-day coordinated
disclosure embargo**. Include: affected version/commit, reproduction steps,
impact, and any suggested mitigation.

## API key handling (OpenAI / OpenRouter / compatible)

- **Never commit a real key.** Only `.env.example` (placeholders) is tracked.
- **Never log the key.** Keys are read from the environment only.
- **Use a project-scoped key**; rotate at least every 90 days.
- **Spend caps are on by default** (`MAX_WORKFLOW_COST_USD=0.50`,
  `MAX_TOKEN_BUDGET=200000`, `MAX_TASK_TOKEN_BUDGET=50000` when unset; only the
  literal `unlimited` removes one). Keep them, and set a hard provider-side
  billing ceiling so a misconfigured fan-out loop cannot run up unbounded cost.

## Supply-chain posture

CI enforces a dependency audit that **fails on HIGH or CRITICAL** advisories
(`scripts/audit-gate.js` on the root and the board lockfiles — `npm audit` with the dated exceptions of
`.trivyignore`), plus OSV-Scanner, gitleaks secret scanning,
CodeQL, a CycloneDX 1.6 SBOM, and OpenSSF Scorecard. Releases carry SLSA build
provenance and a Sigstore (cosign keyless) signature.

### Dependency `overrides` (transitive CVE mitigation)

Several transitive advisories reach the tree via `@langchain/*` (used by
`kaibanjs`) and the OpenTelemetry/gRPC stack. `package.json` `overrides` pin
patched versions: `langsmith` (>=0.7.4), `expr-eval` (>=2.0.2), `form-data` (>=4.0.6),
`vite` (>=8.1.6), `file-type` (>=16.5.4), `@langchain/core` (>=1.2.20 <2, required by
`@langchain/openai` 1.6), `@langchain/community` (>=0.3.59), `langchain` (>=0.3.37),
`axios` (>=1.16.1), `protobufjs` (>=8.6.6), `@grpc/grpc-js` (>=1.14.5), `fast-uri`
(>=4.1.5 <5), `fast-xml-parser` (>=5.7.0), `hono` (>=4.13.13), `brace-expansion`
(>=5.0.12 <6), `js-yaml` (>=4.3.3 <5), `ws` (>=8.23.4 <9), `qs` (>=6.16.0), `uuid` (>=11.1.1),
`ip-address` (>=10.7.4 <11), `browserslist` (>=4.28.9 <5), `nanoid` (>=3.3.18 <4),
`socket.io-parser` (>=4.2.7 <5), `glob` (>=10.5.0 <14), `@opentelemetry/exporter-prometheus`
(>=0.217.0), `postcss` (>=8.5.25), `handlebars` (>=4.7.10 <5), `proxy-addr` (>=2.0.8 <3),
`follow-redirects` (>=1.16.2 <2), `source-map-js` (>=1.2.2 <2), `fast-copy` (>=4.1.0 <5) and
`body-parser` (>=2.4.0 <3). The `madge` entry is not a security floor: it points madge at the
project's own TypeScript.

An override is a **security floor, not a version bump** — each one is the lowest
patched release for the advisory, so the pinned tree stays semver-compatible with
what the dependents declare. `js-yaml` is deliberately capped below `5` because
`@langchain/classic` targets the 4.x API.

### Residual advisories

**As of 2026-11-07**, after the dependency branch `deps/security-2026-10-24`
(`body-parser` >=2.4.0, board `undici` >=7.30.1 and `happy-dom` 21) and pull request #167
(`@opentelemetry/auto-instrumentations-node` 0.79), `npm audit` reports
**0 critical** and one **high** advisory (reported as 9 package entries, below) with no fix in the version line that uses it (accepted
until 2027-12-31, below); the board lockfile has none. **Added 2026-11-18:** a second high advisory, in the development
tool `picomatch`, appears in the root and the board lockfiles (row below). **2026-11-27:** GitHub withdrew that advisory, `npm audit` no longer reports it, and its
exception was removed; the `zod` exception was renewed for one year (no patched zod 3.x, no newer `kaibanjs`). Accepted HIGH advisories are listed, with an
`exp:` date, in `.trivyignore`, which both the Trivy image scan and `scripts/audit-gate.js` read; an
expired entry fails CI again.

| Severity | Count | Packages | Why it stays |
| -------- | ----- | -------- | ------------ |
| High | 9 | `zod` 3.25.76 (GHSA-mrhx-c7xc-m3w5 / CVE-2023-54404: memory exhaustion validating oversized constrained collections), reached only through `kaibanjs` 0.24.2 (the latest release) via `@kaibanjs/workflow`, `@langchain/openai` 0.5, `openai` 4–5 and `@browserbasehq/stagehand`; npm lists each of those packages as a separate entry | No patched zod 3.x exists and these packages declare zod ^3, so the fix needs a `kaibanjs` release on zod 4. Kaiban's own code uses zod 4.6.7 (patched). Exception expires 2027-12-31 (renewed 2026-11-27); re-checked on every `kaibanjs` release. |

The root lockfile also has one **low** entry:

| Severity | Count | Packages | Why it stays |
| -------- | ----- | -------- | ------------ |
| Low | 1 | `deepmerge` 4.3.1, via `kaibanjs` → `@langchain/community` → `@browserbasehq/stagehand` (GHSA-gcqx-w48m-w2h4: prototype poisoning in `mergeObject()`) | npm's only fix is a semver-major change of `kaibanjs`. |

The 9 moderate `@opentelemetry/instrumentation-*` entries this section listed before
(GHSA-qqmp-wf37-98f9) are fixed by `@opentelemetry/auto-instrumentations-node` 0.79, and the
moderate `@hono/node-server` 2.0.12 entry (GHSA-rmxm-3fg6-px4f) by 2.1.5.

Policy: open advisories are addressed on a **dependency branch** (the Dependabot
pull requests or a consolidated `deps/*` branch), merged after CI and review —
never mixed into feature or documentation changes. CI fails the build on HIGH+
(`scripts/audit-gate.js` on the root and on the board) and
intentionally does not block on moderates,
since moderate findings fluctuate as the npm advisory database is updated against
existing dependency versions and are predominantly **dev/build tooling and
transitive** packages that **do not ship in the deployed worker/gateway image or
the published `dist/src` library**. This section is re-dated whenever the list
changes.

Note that the Trivy image scan reads `/app/package-lock.json` inside the runtime
image, so it reports **dev-only** locked packages too even though the runner stage
installs with `npm ci --omit=dev`. A dev-tooling HIGH therefore still fails the
image gate, and the fix is to raise the floor in the lockfile rather than to
exclude the finding.

## Sensitive-data handling (operator responsibility)

`kaiban-distributed` is a **library/runtime, not a certified product**. It
provides controls (PII hashing/`sanitizeDelta`, mTLS, JWT/HMAC auth, audit
logging) that can **support** an operator's GDPR / SOC 2 / ISO 27001 program,
but compliance and certification are the responsibility of the deploying
organization, which must de-identify inputs and configure controls appropriately.
