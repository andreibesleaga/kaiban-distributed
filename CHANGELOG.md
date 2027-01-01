# Changelog

All notable changes to this project are documented here. The format is based on
[Keep a Changelog](https://keepachangelog.com/en/1.1.0/) and this project adheres
to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [Unreleased]

### Documentation

- README: a status line (stable; maintenance and security updates only, no new features planned), one opening sentence, and a Citation section with the Zenodo DOIs; new `CITATION.cff`. The roadmap carries the same status note.
- New [docs/USE-CASES.md](docs/USE-CASES.md): what can be built with the runtime, by field (enterprise, small teams, research, product engineering, teaching, public sector, open source, planet, health and people), for new and for existing systems; each example is marked as running today or as a blueprint; cost arithmetic from the recorded measurements, limits, and a comparison with neighbouring projects dated 5 December 2026. The README gains a summary section, "What you can build with it"; the documentation index and `llms.txt` link to the new page. No code changed.
- Project page (`site/index.html`, GitHub Pages): new short section "What you can build with it" after the examples, summarising the same guide by field, with the measured figures and limits; one link under Links.
- README: names the book that describes this runtime, *Agentic AI Architectures: Multi-Agent System Patterns with TypeScript* by Andrei N. Besleaga (Wiley, First Edition), and says that the book's companion repository bundles version 1.4.0 while this repository is the current version. The protocol name is written "Agent2Agent".

### Security

- `ws` 8.23.1 → 8.23.4 (GHSA-rx28-c24h-x234, GHSA-w7p6-25gg-jppr, GHSA-8862-65x6-997w, GHSA-25qv-j4h4-x525: denial of service through WebSocket frames) in the root and board lockfiles, and `js-yaml` 4.3.2 → 4.3.3 (GHSA-2xrw-5p2q-h55j, resource consumption) in the root lockfile. Both are indirect dependencies; the `overrides` floors are raised to match, and `ws` is now capped below 9 in the root as it already was in the board. The published 2.1.4 package and Docker image keep the earlier versions until the next release.
- The gateway logs one warning at start-up when `BOARD_JWT_SECRET` or `A2A_JWT_SECRET` is unset. No default changes. SECURITY.md states that one gateway with its Redis serves one tenant.
- The `hono` override is now `^4.13.26` (locked at 4.13.28), so an update cannot move it to version 5.
- Root lockfile: three nested entries that npm 10 needs are present again (`npm run lockfile:check`); no version changes.
- Board lockfile only: `parse5` 8.0.1 → 8.1.1 (GHSA-wp8c-jm64-5g84, denial of service) with `entities` 8.0.0 → 9.0.0. Both come through `jsdom`, which only the board's tests use.
- `ws` 8.21.0 → 8.23.1 (GHSA-37g9-w4hg-h9qr, memory exhaustion through automatic pong responses) and `engine.io` 6.6.12 → 6.6.13 (GHSA-c8pq-854x-25q2, memory exhaustion in the polling transport). Root: lockfile only, two entries, both indirect dependencies (through `socket.io`); `package.json` unchanged. Board: lockfile entry for `ws` and one new line in the `overrides` of `board/package.json` (`"ws": ">=8.23.0 <9"`), because `engine.io-client` still asks for `~8.21.0`; in the board `ws` is used only by the test tooling, not by the browser bundle. The published 2.1.4 package and Docker image keep the earlier versions until the next release.
- Lockfile only: `cross-spawn` 7.0.6 → 7.1.2 (GHSA-ghv9-86vm-4v8m, command injection on Windows when spawning batch files) and `engine.io` 6.6.11 → 6.6.12 (GHSA-v775-f652-7rv6, denial of service through an unhandled upgrade error). Both are indirect dependencies (through `@modelcontextprotocol/sdk` and `socket.io`); `package.json` is unchanged.

### Maintenance

- CI actions (CodeQL 4.39.4, OSV-Scanner 2.7.1, Scorecard 2.6.0) and development-only dependencies updated; Dependabot now groups GitHub Actions updates into one pull request. No direct runtime dependency changed.
- Accepted advisories (`.trivyignore`, SECURITY.md): the `picomatch` exception is removed, because GitHub withdrew advisory GHSA-fc5q-39xc-vjpf and `npm audit` no longer reports it; the `zod` 3.x exception (GHSA-mrhx-c7xc-m3w5, reached only through `kaibanjs` 0.24.2) is renewed to 2027-12-31, because no patched zod 3.x and no newer `kaibanjs` exist.

## [2.1.4] — 2026-11-19

Additive release: a setting for how long human decisions are kept, a chaos test that kills a worker, a measurement harness, and documentation of the delivery guarantee. Defaults and the library API are unchanged; no action is needed to upgrade ([MIGRATION.md](MIGRATION.md#213--214-approval-retention-additive)).

### Added

- `HITL_DECISION_TTL_SECONDS` (whole seconds, 1 to 604800, default 300): how long the gateway keeps a human decision in the Redis list `kaiban-hitl-decisions:<taskId>`, and how old a signed list entry may be when the orchestrator reads it. Unset gives 300, the previous fixed value. An invalid value logs a warning and uses 300. Set the same value on the gateway and the orchestrator; the four example Compose stacks and the root stack pass it. The gateway reads it once at start. A longer value also lengthens the replay window of a signed decision for the same task id.
- global-research orchestrator: when it resumes from a checkpoint at the human gate, it publishes the `AWAITING_VALIDATION` card again (same task id and state) before it waits, so a board that connected during the outage shows it. Nothing changes on a first run or with `AUTO_PUBLISH`.
- Measurement harness `bench/distributed/` (plain Node scripts, a stub model, Redis and Kafka in Docker): throughput and latency for 1, 2, 4 and 8 worker processes, the cost of the broker per task against a direct call, and recovery after a hard kill of a worker. The recorded run is in `bench/distributed/RESULTS.md` with the raw data in `results/`. Not part of the npm package.
- Chaos e2e test `tests/e2e/chaos/worker-kill-redelivery.test.ts`: two worker processes on the Redis driver, one is killed with SIGKILL during a task, the task is redelivered to the other, and each task completes once for the caller. It prints the kill-to-completion time.

### Documentation

- New "Delivery guarantees and limits" passage in `docs/FEATURES.md`: at-least-once delivery, what a hard kill and a graceful stop do (with the measured recovery times: one to two minutes on BullMQ (median 90 s) and about 31 s on Kafka with default settings), and how long an approval is kept.
- Roadmap: status after 2.1.4 (§7.11) and a plan for a decision engine (§8): where typed, confidence-scored decisions would help the runtime (prompt-injection screening, the Action Gate, approval triage, model routing), where they must not go, and how they would be wired. Not built.
- `MIGRATION.md`: section 2.1.3 → 2.1.4 (no action needed).

### Security

- Accepted until 2026-12-31: the high advisory GHSA-fc5q-39xc-vjpf in `picomatch` 4.0.7, a development dependency of `vitest`, `vite` and `tinyglobby`. No fixed version exists; the package is not in the published library or the container image. The entry is in `.trivyignore` with the reason in `SECURITY.md`. The board CI job now uses the same audit gate and exception list as the root job.

## [2.1.3] — 2026-11-07

A documentation and configuration release from a documentation, diagram and screenshot audit (110 findings in 3 areas, plus 7 image findings), with three small runtime fixes found while recapturing the screenshots. No new dependency. No code change on upgrade; check your `.env` once, since the new Compose and Helm settings apply when you set them (see [MIGRATION.md](MIGRATION.md#212--213-documentation-and-configuration)).

### Fixed

- Board: the STOP ALL dialog and the task detail dialog open in the centre of the window. Tailwind 4's reset sets `margin: 0`, which removed the native centring of `<dialog>`, so both opened in the top-left corner. A Playwright test (`board/e2e/board-dialogs.spec.ts`) checks the position in a real browser.
- A task stopped by STOP ALL is reported as STOPPED once. The handler wrapper and the actor both published it, so the board and the log showed it twice. A task sent again with the same id (DLQ replay) reports its own stop.
- An empty `A2A_PUBLIC_URL` (for example `A2A_PUBLIC_URL=` in `.env`) is treated as unset: the agent card URL falls back to `http://localhost:<port>` instead of an empty base URL.
- Docker Compose now passes the production and tuning settings the documentation tells you to put in `.env` to the containers: `NODE_ENV`, `A2A_JWT_SECRET`, `TRUST_PROXY`, `LOG_LEVEL`, `AGENT_TIMEOUT_MS`, `RETRY_ON_TIMEOUT`, `MCP_SERVER_ENABLED`, `MCP_DISPATCH_CONSENT` (and `SOCKET_CORS_ORIGINS`, `A2A_PUBLIC_URL`, `MCP_SERVER_PATH`, `MCP_ALLOWED_*`, `OTEL_EXPORTER_OTLP_ENDPOINT` when set). The root stack also passes the firewall, circuit breaker, JIT token and `VALID_HITL_DECISIONS` settings, and its worker gets the board and A2A secrets. Unset keeps the previous behaviour.
- The global-research Kafka stack now passes the firewall, circuit breaker and JIT token settings to its workers, like the other stacks.
- The global-research Helm chart's gateway now reads the chart Secret, so a board token secret reaches it.
- The blog-team raw Kubernetes gateway now reads the Secret (`BOARD_JWT_SECRET`, `CHANNEL_SIGNING_SECRET`); the raw manifests carry commented keys for STOP ALL and production.
- Documentation snippets no longer build the BullMQ connection from host and port alone (that dropped the Redis password and TLS); they use `createDriver()`.
- Fixed the board-token recipe in the security guide (it signed with a throw-away secret) and the Redis password example for `.env` files (dotenv does not expand `${...}`).
- `scripts/blog-team.sh` prints `npm ci` (not `npm install`) in its board hint.
- A property test of the actor's outbound cap uses a fixed seed and a longer timeout, so it no longer fails under coverage load.

### Changed

- Helm charts (blog-team, global-research): optional `config.*` settings (`NODE_ENV`, `TRUST_PROXY`, `SOCKET_CORS_ORIGINS`, `A2A_PUBLIC_URL`, `AGENT_TIMEOUT_MS`, `RETRY_ON_TIMEOUT`, `LOG_LEVEL`, `MCP_SERVER_ENABLED`, firewall, breaker, JIT), `secrets.A2A_JWT_SECRET`, and `secrets.create=false` to bring your own Secret (External Secrets, Sealed Secrets). Defaults render the same objects as before.
- The static viewers' human-decision hint now says to decide in the orchestrator's terminal or on the React board.
- `board/.env.example` documents `VITE_BOARD_TOKEN` (local development only).

### Documentation

- Screenshots recaptured from the 2.1.x board (running workflow, STOP ALL dialog, stopped workflow) with a local mock model; the old animated board capture is removed; `docs/architecture/system-architecture.png` is redrawn from its drawio source with the control channel, the Pub/Sub channels and AMQP marked as a seam, and is now linked from `docs/architecture/DIAGRAMS.md`.
- New `docs/README.md` (index by reader), `docs/architecture/DIAGRAMS.md` and `docs/decisions/README.md` (ADR index).
- README: one container diagram with the control channel, a "Use as a library" section, the two quick starts relabelled, current test counts, new configuration rows, token minting, Kafka offset rules, current troubleshooting rows.
- Architecture decision records: each ADR whose facts changed has a dated "Update (2.1.2)" note (production secret checks, STOP ALL signing and route limits, Kafka reading from the beginning, MCP and A2A request chain, dependency policy, deprecated team bridge, and more); references to the private planning file are gone.
- Deployment guides: which variables reach the containers (Docker), STOP ALL and production settings (Kubernetes, Helm, AWS, Azure, GCP, Vercel), Helm steps with the LLM key (AWS, Azure, GCP), Cloud Run timeout and VPC, Vercel `config.js`, Railway build path and `REDIS_URL` reference.
- Roadmap: current status banner, shipped items marked, historical banner on the 4 Oct 2026 audit, status tables renumbered 7.8 to 7.10, ES-6 and ES-10 now match the code, STOP ALL scenarios link to their tests.
- Acceptance criteria and the blog-team test guide point to real tests; the untested process-crash scenario is marked as not covered; the guide uses the project's own React board and has pass criteria, STOP ALL, resume and teardown sections.
- Contributor docs: `CONTRIBUTING.md` lists the gates CI enforces; `AGENTS.md` has the full layout and commands; `board/README.md` documents `VITE_GATEWAY_URL` and `VITE_BOARD_TOKEN`; `src/shared/README.md` documents the emergency-stop API and the `waitAll` abort behaviour; new `examples/blog-team/README.md`; the global-research README covers STOP ALL.
- Script usage headers corrected (`run-example.sh`, `blog-team.sh`, `global-research.sh`, `smoke-consumer.sh`).
- Corrections in SECURITY.md, MIGRATION (index), FEATURES, SPEC, ACTOR_MODEL, MCP, economics, governance, RELEASE, VERIFICATION, the KaibanJS guide and the site.

## [2.1.2] — 2026-11-06

A correctness and security release from a full audit of the runtime, gateway, board, viewers, examples, packaging and documentation (157 findings, 7 areas). No new feature and no new dependency. Every code fix has a test that failed before it; documentation, chart, compose and workflow fixes are checked by CI (`deploy-manifests`, lychee, api report). Four changes need a word from operators, listed under **Migration** in [MIGRATION.md](MIGRATION.md#211--212-audit-fixes).

### Fixed

**Redis, Kafka and configuration**

- A password, user, database number or `rediss://` scheme in `REDIS_URL` now reaches the BullMQ task queues (workers, gateway dispatch and completion drivers), not only the state and control clients. Before, a password-protected or TLS Redis ran no tasks while the board looked healthy.
- `REDIS_TLS_*` (client certificate, CA) now reach every Redis client: state publisher, control channel, HITL, A2A task store, status tracker, checkpoint store, `npm run stop-all`, the gateway sockets and the global-research searcher; `KAFKA_SSL_*` reach the worker and completion Kafka drivers. One helper, `src/shared/redis-connection.ts`, builds all of them. The gateway socket clients also honour `TLS_REJECT_UNAUTHORIZED`.
- Kafka: every topic is read from the beginning on a partition where the consumer group has no committed offset. Task mailboxes (`kaiban-agents-<id>`): tasks published before a new agent joined are no longer skipped. Completed/failed channels: a result published before the orchestrator's or gateway's lazily started consumer joined is no longer lost (it was, on a fresh broker or on a partition the group had not consumed yet; `CompletionRouter` ignores results it is not waiting for, so the one-time replay of old events costs only log lines). The compose files set `KAFKA_NUM_PARTITIONS=4` so scaled replicas of one agent share a queue.
- `AGENT_TIMEOUT_MS` is parsed the same way on the gateway and the worker: a whole number from 1 to 2 147 483 647; anything else (`0`, `5m`, `1e6`) logs a warning and uses the 5-minute default. The gateway's wait with `RETRY_ON_TIMEOUT` is capped at the Node timer limit.
- `CIRCUIT_BREAKER_THRESHOLD` and `CIRCUIT_BREAKER_WINDOW_MS` must be whole numbers of at least 1 (otherwise the default applies with a warning); the breaker constructor rejects bad values.
- `MESSAGING_DRIVER=amqp` fails at gateway boot (the driver is an unimplemented seam) instead of dispatching to Redis and failing every request.
- A policy file with a mistyped `matchAny`, `operation` or `agentId` is rejected when it is loaded, not when the first task reaches the rule.

**Emergency STOP ALL and the control channel**

- A signed STOP ALL is no longer dropped when the issuing host's clock differs by more than 30 s: the control channel checks the signature only (a replayed older stop stays a no-op).
- With `NODE_ENV=production`, the control channel refuses to start without `CHANNEL_SIGNING_SECRET` (unless `ALLOW_INSECURE_PRODUCTION=true`); elsewhere it logs a warning that any Redis client could stop the node. `npm run stop-all` warns when the secret is unset.
- The blog-team and global-research orchestrators no longer re-publish killed tasks as BLOCKED (and the agent as ERROR) after the worker published STOPPED: the phases pass the stop signal to their waits, and `CompletionRouter.waitAll` takes an optional `signal`.
- Gateway: anonymous or failed `POST /control/stop-all` / `control:stop-all` requests no longer use up the operators' 5-per-10-s budget. Authentication runs first; the limit is per token subject; refused attempts have their own per-address bucket (30 per 10 s); STOP ALL is outside the shared 100/min bucket. Socket clients behind `TRUST_PROXY` are keyed by `X-Forwarded-For`.
- Gateway: a socket message whose last argument is not a function no longer crashes the process; STOP ALL acks failures instead of leaving an unhandled rejection.
- A task without a numeric `timestamp` is refused after a STOP ALL; a handler that throws synchronously no longer leaks an in-flight entry (STOP ALL reported tasks it had not aborted).

**Worker runtime**

- A handler result that arrives after a task timeout or a node stop is no longer published as `DONE`, and no longer resets the agent to `IDLE` while a newer attempt runs.
- `stop()` (SIGTERM/SIGINT) settles a task whose handler ignores its abort signal; the task is dead-lettered as `actor_stopped`.
- Both drivers skip a consumed message that is not a task payload (for example the JSON `null`) instead of a Kafka partition getting stuck in a retry loop.
- The 64 KB outbound cap is measured on the serialized JSON, a long error no longer drops task inputs from a dead-letter record, and error and reason texts in a record are capped at 4 KB each.
- A failed first subscribe in `CompletionRouter` rejects the waiting callers with the cause, is retried on the next `wait()`, and no longer raises an unhandled rejection that crashed the process.
- The worker heartbeat no longer keeps a failed agent at ERROR on its old task; a worker's DONE delta no longer carries run-level `metadata`, which overwrote the board's run totals with one task's usage.
- `WorkflowOrchestrator.memoize` accepts a producer that returns `undefined` (checkpointed as `null`); a resume no longer throws.
- Signed HITL decisions waiting in the durable list verify for the list's 300 s lifetime (they were dropped after 30 s when the orchestrator started waiting late); a decision rejected for a bad signature or age is logged.

**Gateway, A2A and MCP**

- The fixed 30 s socket timeout no longer kills blocking A2A `message/send`, `message/stream` and MCP calls: `/a2a/rpc` and the MCP route use a long limit (at least 15 minutes, and the longest task wait plus 60 s); `POST /control/stop-all` keeps 30 s.
- A2A and MCP `dispatch_task` refuse an `agentId` not in `AGENT_IDS` (`-32602`), so callers can no longer create unbounded queues and Redis connections.
- Body parsing runs after the rate limit and per route (1 MB on A2A/MCP, 16 kB on STOP ALL); unknown paths are rate-limited; malformed or oversized bodies get a short JSON 400/413 instead of an HTML stack trace.
- MCP sessions: idle sessions (30 min) are closed when a new one opens; above 200 live sessions `initialize` returns 503.
- The Socket.io origin allowlist also applies to WebSocket connections; with no allowlist (development) any origin is accepted. `SlidingWindowRateLimiter` frees keys it will not see again and holds at most 100 000.
- Gateway shutdown no longer waits for connected boards: board sockets are ended first, in-flight HTTP requests get 10 s, then the rest are cut (one open board used to make every shutdown time out and skip the telemetry flush).
- With more than one gateway, boards receive each state update and STOP ALL acknowledgement once. `state:request` is limited to 5 per 10 s per connection. A board token valid for more than 24.8 days no longer disconnects the board after 1 ms.
- The saved state replayed to boards no longer carries the previous run's metadata (tokens, cost, end time) and inputs into a new run. `AgentRegistry` compares expiry as instants and treats an unparsable `expiresAt` as expired.

**KaibanJS bridge, models and telemetry**

- `DistributedStateMiddleware` / `KaibanTeamBridge` now really stream a KaibanJS team to the board: the middleware subscribes to the team's store (the old `setState` patch never saw KaibanJS's own actions) and publishes board deltas, PII-stripped and signed; `listen()` reads them with the signature checked.
- OpenTelemetry traces and metrics go to `<base>/v1/traces` and `<base>/v1/metrics` (both went to the one configured URL, so one signal was lost). `OTEL_EXPORTER_OTLP_ENDPOINT` is the OTLP base URL; a value ending in `/v1/traces` keeps working.
- The owned LLM (actor-run tasks) passes the whole `llmConfig` to the model (temperature, topP, penalties, …), defaults `maxRetries` to 1 like KaibanJS, and a custom `ITokenProvider` reaches the model on the actor path.
- Model pricing no longer prices `gpt-4` as `gpt-4o` or `gpt-4o-mini-search-preview` as `gpt-4o`: only a longer id that extends a known key matches (longest key wins); an unknown model takes the default with a one-time warning. A run with no `llmConfig` is priced as `gpt-4o-mini`.

**Board and viewers**

- A link can no longer send a board token to another server: the board honours `?gateway=` only for the configured gateway's origin when `VITE_BOARD_TOKEN` is set; the viewers ignore `?gateway=` when the token comes from `window.BOARD_TOKEN`.
- Board: a refused, unconfirmed or impossible STOP ALL shows an alert next to the button (announced to screen readers); a rejected or expired token shows ERROR with the gateway's message; a session ended by the gateway says so; a new run no longer shows the previous run's tokens, cost and end time; the STOP ALL dialog and the task modal no longer reopen after a reconnect.
- Board and viewers: the gateway snapshot is applied once per connect; heartbeats are no longer logged as events; the viewers' economics panel and "finished" highlight reset on a new run; the global-research viewer gets the CSP, referrer policy and SRI of the other viewers; text contrast meets WCAG AA; screen readers get each card's status and the task each HITL button decides.

**Examples**

- global-research: the writer receives each searcher's whole answer (bounded at 20 000 characters) instead of the first 500; invented `research://` URLs and random relevance scores are gone; results are labelled by sub-topic; a searcher restarted in place keeps its id; the searcher honours `AGENT_TIMEOUT_MS` / `RETRY_ON_TIMEOUT` and drains like other nodes; `AUTO_PUBLISH` is opt-in only; running totals are published after each phase.
- global-research and blog-team: the review card is closed on the budget-stop and failure paths too; a failed revision wait marks the revision task BLOCKED.
- `scripts/run-example.sh` runs the orchestrator as a waited child with the terminal's stdin, so the human-decision prompt works and a stop signal reaches it at once.

**Packaging, compose, Helm and workflows**

- Helm: both example charts installed an invalid Redis Deployment (the SPDX comment swallowed `apiVersion`); they now default to the published image (`ghcr.io/andreibesleaga/kaiban-distributed`, tag = `appVersion`) and gain `secrets.BOARD_JWT_SECRET`, `secrets.CHANNEL_SIGNING_SECRET` and `config.REDIS_URL`. Secrets are no longer described as double-encoded; the raw manifests ship `OPENROUTER_API_KEY` empty.
- Docker Compose (root): `REDIS_PASSWORD` works end to end (URL and healthcheck); the worker receives the model keys and `LLM_MODEL`; Redis and Kafka are published on `127.0.0.1` only in every stack.
- Release workflows fail unless they run on the tag `v<package.json version>`; a `v*-*` tag creates a prerelease. The packed tarball starts from an empty `dist/` and no longer carries 85 declaration maps; `smoke-consumer.sh` checks the tarball `LICENSE`. A `.dockerignore` keeps `.env`, `node_modules` and `.git` out of the image build.
- Tests that could not fail now assert real behaviour (chaos retry e2e, PII log, telemetry warning, view output, retry back-off); the two scaling e2e tests count completions per task, and the Kafka one asserts load sharing across partitions.

### Changed

- `unwrapVerified(raw, { maxSkewMs })` takes an optional skew limit (new exported type `UnwrapOptions`); the default stays 30 s.
- `validateTaskInput(params, allowedAgentIds?)` takes an optional allow-list; `createMcpHttpHandler(deps, limits?)` takes session limits; `GatewayApp` takes `longRequestTimeoutMs`; `SocketGateway` takes `trustProxy`.
- `IStateMiddleware.attach` / `DistributedStateMiddleware.attach` take a subscribable store (`team.getStore()`), not a `setState` store.
- `CompletionRouter.waitAll(taskIds, timeoutMs, label, signal?)`: with a signal, an abort rejects; without one, behaviour is unchanged.
- New exports `otlpSignalUrls(endpoint)`, the types `UnwrapOptions`, `McpSessionLimits`, `ObservableStore`, `KaibanStoreState`, `KaibanAgentLike`, `KaibanTaskLike`; `TlsConfig` and `loadTlsConfig` live in `src/infrastructure/security/tls-config.ts` (the `TlsConfig` type is still exported from the root).
- `TLS_REJECT_UNAUTHORIZED` turns certificate verification off only for the literals `false` and `0` (case-insensitive); any other value keeps it on. `OTEL_EXPORTER_OTLP_ENDPOINT` may carry a query string (tenant, key); the signal path goes on the URL path. The global-research searcher identity is keyed by host name and pid, so local replicas on one machine get distinct cards. `.dockerignore` keeps `certs/` and key files out of the image build context.
- Socket.io dev default CORS origin is the string `"*"` (the former `["*"]` matched no origin). Task card accessible name: "View details for task: <title>, status <status>".
- All GitHub Actions are pinned to commit SHAs; Dependabot ignores major versions and groups `@opentelemetry/*`; CI gains a `deploy-manifests` job (`docker compose config`, `helm lint`, `helm template` for every stack and chart).

### Documentation

- Corrections across README, SECURITY.md, the security reference, ASVS and COMPLIANCE checklists, HELM/KUBERNETES/GCP/AWS/RAILWAY/VERCEL guides, the KaibanJS guide, FEATURES, ACTOR_MODEL, ADR-007, ADR-017, ADR-025, MCP.md and `.env.example`: Redis password and TLS flow, OTLP base URL, control-channel signing and the production refusal, `sanitizeDelta` scope, `SEMANTIC_FIREWALL_LLM_URL` reserved, MCP dispatch limits, Kafka partitions and offset retention, `VITE_BOARD_TOKEN` as local-development only, board production headers, the gateway-resolution rule with a token, "after 3 attempts".

## [2.1.1] — 2026-11-04

The two static HTML viewers (`examples/blog-team/viewer`, `examples/global-research/viewer`) now have the emergency STOP ALL that 2.1.0 gave only the React board. Additive; no new dependency; with the control plane off, the viewers behave as before.

### Added

- Viewers: a **STOP ALL** button (shown only when the gateway snapshot says the control plane is on), a native confirmation dialog with an optional reason, the `control:stop-all` emit with an 8 s acknowledgement timeout (a visible error names `npm run stop-all`), a banner with the time, issuer, reason and acknowledgement count of the last stop, and `STOPPED` tasks in the Blocked column with a "Stopped" badge.
- Viewers: the board token. Open a viewer with `#token=<board token>` in the address (or set `window.BOARD_TOKEN`); it is sent as `auth: { token }` in the socket handshake, removed from the address bar at once, and never logged or stored. This also lets a viewer connect to a gateway that sets `BOARD_JWT_SECRET`.
- Tests: `board/e2e/viewers-control.spec.ts` (Playwright, against a stub gateway, no network).

## [2.1.0] — 2026-11-03

One new, opt-in control: the emergency STOP ALL ([ADR-025](docs/decisions/ADR-025-emergency-stop-control-channel.md), [roadmap §6.10](docs/roadmap/V2.1-ROADMAP.md)). Off unless `CONTROL_PLANE_ENABLED=true`; with it unset, behaviour is that of 2.0.3.

### Added

- Emergency STOP ALL: one command kills every running model call, task and workflow sent up to that moment. Running tasks are aborted mid-call and settled at once (even when a handler ignores its abort signal; its late result is discarded); tasks still queued are refused when delivered; workflows end `STOPPED`. Anything started after the stop runs normally. Nothing is resumed: stopped tasks are dead-lettered as `emergency_stop` (replayable) with their inputs.
- Triggers: the board's **STOP ALL** button (with a confirmation dialog and an optional reason), `POST /control/stop-all` and the socket event `control:stop-all` (both need a board token and are refused while `BOARD_JWT_SECRET` is unset; 5 commands per 10 s per client), and `npm run stop-all` (`node dist/src/main/stop-all.js` in the image).
- A sixth channel, `kaiban-control` (Redis Pub/Sub for every driver, signed with `CHANNEL_SIGNING_SECRET` when set). The latest stop is kept in the Redis key `kaiban-control:stopped-at` (with a durable signature when the secret is set) and read by every node at start and on reconnect; a node that cannot read it at start does not start, and a failed read after a reconnect is retried.
- Acknowledgements: each node reports `applied` or `noop` and the number of tasks it killed as a `control` delta on the state channel; the gateway snapshot carries `controlPlane: { enabled, lastStop, acks }`, and the board shows the last stop.
- `TaskStatus` gains `STOPPED`; the board shows such tasks in the Blocked column with a "Stopped" badge.
- API (additive): `EmergencyStopError`, `EMERGENCY_STOP_REASON`, `AgentActor.emergencyStop(stoppedAt)` and `AgentActorDeps.onEmergencyStop`, `AgentStatePublisher.publishStopped` and `publishControlAck`, `WorkflowOrchestratorOptions.stopSignal`, `HitlOptions.signal`, `KaibanTeamBridge.start(inputs, signal)`, and from both entry points `controlPlaneEnabled`, `createStopAllCommand`, `attachEmergencyStop`, `createEmergencyStopSignal`, `issueStopAll`, `readLastStop`, `parseStopAllCommand`, `ControlSubscriber`, `StopAllCommandSchema`, `STOP_MOMENT_KEY` and their types. `CompletionRouter` rejects a wait with `EmergencyStopError` for an `emergency_stop` record, or when its signal aborts with one.
- The compose files pass `CONTROL_PLANE_ENABLED` to every service and `BOARD_JWT_SECRET` to the gateway.

### Changed

- `KaibanTeamBridge.start()` stops the team when its new optional signal aborts (the `startTeam` helper moved to `src/infrastructure/kaibanjs/team-start.ts`). The team stops at its next step; a model call already in flight in this deprecated in-process bridge finishes.
- `SlidingWindowRateLimiter` moved to `src/adapters/gateway/rate-limiter.ts`; it is still exported from the same entry point.
- Tests: the Kafka e2e files run one at a time (`fileParallelism: false`), as the BullMQ suite does.
- `unwrapVerified()` returns null instead of throwing for signed-mode input that is valid JSON but not an object (such as `null`).
- `AgentActor` checks for a stop right before every attempt, so a task whose guards (firewall, admission gate) were still deciding when a stop arrived is not run.

## [2.0.3] — 2026-10-31

Documentation, licensing and dependency follow-ups to 2.0.2; one behaviour change: the agent card advertises only the JSON-RPC transport the gateway serves. No new channel, no change to a default.

- Dependencies: `follow-redirects` 1.16.2 (fixes GHSA-mrwp-f3q8-3g9p / CVE-2026-116689, high; transitive through `kaibanjs`); the override floor is now `>=1.16.2 <2`.
- Docs: the circuit breaker's OWASP category is ASI08 (Cascading Failures) in the README and FEATURES, as in the other documents.
- Docs: the KaibanJS guide says that `MCPFederationClient` does not forward environment variables to a spawned MCP server.
- Docs: audit of 29 Oct 2026 — install with `npm ci`, corrected code samples (`KaibanTeamBridge`, single-image example), current test counts, project tree, HTTP routes, release procedure and CI workflow table, licence and advisory status; no code change.
- Dependencies: @opentelemetry/auto-instrumentations-node ^0.79.0 (fixes GHSA-qqmp-wf37-98f9 in 8 instrumentations); the glob override is capped below 14.
- Fixed: the A2A agent card advertises only the JSON-RPC interface (`/a2a/rpc`); it no longer lists HTTP+JSON (`/a2a/rest`) and gRPC (`/a2a/grpc`), which the gateway does not serve.
- Changed: the agent card and the MCP server `Implementation` block read their version from `package.json` instead of a hard-coded `2.0.2`.
- Dependencies: `@hono/node-server` 2.1.5 (via `@modelcontextprotocol/sdk`; fixes the moderate advisory GHSA-rmxm-3fg6-px4f), lockfile only.
- Added: SPDX licence headers (Apache-2.0 in `src/`, GPL-3.0-only in `board/`, `examples/` and `scripts/`), a CI licence check of the production dependencies, the consumer smoke test in `release.yml`, and a public `AGENTS.md` for coding agents.
- Docs: the Helm charts, the AWS, Azure and GCP guides, the README, EXAMPLES and the KaibanJS guide set the gateway's `AGENT_IDS` to the worker agent ids instead of `gateway`.
- CI: `publish-npm.yml` runs the consumer smoke test before publishing; `release.yml` runs in parallel and could not stop the publish.

## [2.0.2] — 2026-10-23

Follow-ups to 2.0.1 that fit a patch: no new channel, no change to a default. One additive public API
field (`AgentActorDeps.retryOnTimeout`).

### Fixed
- **Aborting a task also stops the KaibanJS team.** On a timeout, an actor stop or a shutdown the
  bridge calls `team.stop()` and rejects with the actor's non-retryable abort reason, instead of
  leaving `team.start()` running. The team stops at the agent loop's next step; an LLM call already
  in flight on a provider other than the OpenAI-compatible one is not cancelled mid-call. An
  already-aborted task builds nothing. Tasks run without a signal behave as before.
- **A multi-agent worker drains every agent before it exits.** 2.0.1 drained once per agent node,
  so in a worker running several agents the first node to finish exited the process while the
  others were still draining. Now one SIGTERM or SIGINT drains all nodes of the process together,
  then exits once (non-zero if any node failed to drain cleanly).
- **Telemetry is flushed before exit.** The worker (after its drain) and the gateway (last shutdown
  step) wait for one once-only flush, bounded to 3 s so a hung exporter cannot block exit. Ctrl-C
  now flushes too. The SDK's own SIGTERM listener stays in 2.0.x for processes without their own
  shutdown; in a worker or the gateway it stands down, so it cannot flush before the drain.
- **Kafka workers heartbeat while a task runs** (every 3 s), so a task longer than the ~30 s
  session timeout no longer gets its worker evicted from the group and the task re-run elsewhere.
  Heartbeat errors are logged, not thrown; session and rebalance timeouts are unchanged. A real
  rebalance can still deliver a task twice until consume-side dedup lands in 2.1.
- **Probe routes have one bucket per route:** `/health`, `/ready` and `/startup` each allow 120
  requests a minute per client, so one route's traffic cannot exhaust another's.

### Added
- **`RETRY_ON_TIMEOUT=true`** (default off; `1` also accepted): a timed-out task goes through the
  normal retry and back-off path, 3 attempts in all. A stop or a budget breach is never retried; the
  last timeout still dead-letters as `task_timeout` and counts once on the circuit breaker. The
  gateway's A2A wait grows to 3 × `AGENT_TIMEOUT_MS` plus back-off plus 5 s when it is on (so the
  worker's own `task_timeout` result arrives first), so set it the same
  on the gateway and every worker. A `WorkflowOrchestrator` `timeoutMs` or an example's wait is not
  scaled: raise it by hand. `AgentActorDeps` gains the optional `retryOnTimeout`.

### Security
- **Token role check:** `verifyBoardToken` and `verifyA2AToken` require the `role` claim their
  issue helpers already set (`board-viewer`, `a2a-client`), so a board token is refused on the A2A
  and MCP routes and an A2A token on the board socket, even when both secrets are equal. Tokens from
  `issueBoardToken` / `issueA2AToken` keep working; a hand-signed token must carry the matching
  role. Strict `iss`/`aud` checks remain planned for 2.1.

### Build
- **npm publishing uses npm trusted publishing (OIDC):** `publish-npm.yml` needs no `NPM_TOKEN`,
  runs on every non-prerelease version tag (the release event never fired, because `release.yml`
  creates the release with `GITHUB_TOKEN`) and by hand with `--ref vX.Y.Z`. It typechecks, lints
  and runs the unit suite with coverage thresholds before it publishes.

### Not in 2.0.2 (planned for 2.1)
- Operator stop command, pause and resume; board-operator role and `decidedBy` on HITL decisions with
  a run-time board token; strict `iss`/`aud`; consume-side dedup, completion routing across
  processes, durable DLQ; `team.stop()` for `kaiban-team-bridge`. See
  `docs/roadmap/V2.1-ROADMAP.md` §7.4.

## [2.0.1] — 2026-10-23

Critical fixes before the companion book's launch. Everything under this heading, including the
spend-cap work merged earlier (#155–#157), ships as 2.0.1. No public API change.

### Fixed
- **A stopped or timed-out task is not retried.** Before, stopping a worker aborted the call in
  flight and the retry loop ran it again (paid again during shutdown), and a timeout was retried
  twice with a fresh 5-minute timer. Now a timeout ends the task as `task_timeout` (counts one
  circuit-breaker failure) and a stop as `actor_stopped`; a stop during the back-off cancels the
  next attempt, and a task delivered while the actor drains is not run. Both codes are replayable.
- **`AGENT_TIMEOUT_MS` reaches the worker nodes** (it only bounded the gateway's wait; workers
  always used 5 minutes).
- **Worker nodes drain on SIGINT as on SIGTERM**, once per process even if both arrive.
- **Dead-letter records keep the task inputs**, so `replayDlq` re-runs the same task instead of an
  empty one. Inputs that would exceed the 64 KB cap are left out and the record is marked
  `_inputs_omitted`; replay skips such records, and records written before 2.0.1, as `inputs_missing`.
- **A failed task's error carries the reason** after the code (`Agent failed: <code> — <reason>`).
- **Orchestrator:** a step waiting for the first checkpoint load when `clear()` runs throws instead
  of dispatching after the reset; a saved spend value whose conversion throws counts as zero.
- **Probe routes no longer restart pods:** `/health`, `/ready` and `/startup` allow 120 requests a
  minute per client (was 5, below the Kubernetes probe cadence).

### Security
- **Production secrets:** with `NODE_ENV=production`, boot refuses unless `BOARD_JWT_SECRET`,
  `A2A_JWT_SECRET` and `CHANNEL_SIGNING_SECRET` are set, at least 32 bytes and distinct.
  `ALLOW_INSECURE_PRODUCTION=true` lets a missing secret through with a warning on every start; a
  short or repeated secret is never allowed. The error names the variable, never its value.
- **HITL decisions:** the `taskId` must match `^[A-Za-z0-9._:-]{1,200}$` before it becomes a Redis
  key; 10 decisions per 10 s per connection; the board token's subject is logged with the decision.

### Not in 2.0.1 (planned for 2.1)
- An operator stop command (task, workflow, node, fleet), pause and resume; KaibanJS `team.stop()`
  on abort; role checks on HITL decisions and control routes. See `docs/roadmap/V2.1-ROADMAP.md` §7.3.

### Changed
- **Spend caps are on by default with low ceilings** (roadmap §7.2 item 2 groundwork). When nothing
  is set: `MAX_WORKFLOW_COST_USD=0.50`, `MAX_TOKEN_BUDGET=200000` (per agent, i.e. per
  `AgentStatePublisher` in its worker process) and the new
  `MAX_TASK_TOKEN_BUDGET=50000` (per task, all attempts). One resolver (`resolveSpendCaps` in
  `src/shared/budget.ts`, also used by `loadConfig()` and `startAgentNode`) parses all four caps:
  the literal value `unlimited` (case-insensitive) is the **only** way to remove a cap; `0`,
  negative or non-numeric values now fall back to the default with one warning (previously `0`
  meant unlimited). `MAX_WORKFLOW_TOKENS` stays unlimited when unset. A ceiling binds when the total
  **reaches** it (`>=`).
- `AgentStatePublisher` checks both token caps **before** the handler runs: a task that finds its
  agent's or its own tally already at the cap is refused with zero LLM requests; the tally per
  `taskId` survives redeliveries (bounded to the last 1 000 tasks). New
  `AgentStatePublisherOpts.maxTaskTokenBudget`, `getTotalTokensUsed()`.
- `WorkflowOrchestrator` enforces the workflow ceilings in the runtime, not only in the example
  orchestrators: spend is accounted from every `runStep` result / `memoize` value (the structured
  handler-result shape, or a custom `spendOf`), `recordSpend()` accepts external totals, and once a
  ceiling is reached every further dispatch throws `BudgetExceededError` (`getStop()` returns
  `{ reason: "budget_exceeded", detail, totals }`, `onStopped` fires once). Default budget =
  `workflowBudgetFromEnv()`. Checkpointed steps still replay.
- `WorkflowOrchestrator` keeps the workflow spend across a resume: the running totals and the stop
  record (`reason`, `detail`) are saved with every checkpoint, in one reserved entry
  (`__workflow_spend__`, now refused as a step name) of the same record, and restored once when a
  fresh instance with the same `workflowId` first loads it. Replayed checkpointed steps are not
  charged again; spend fed in through `recordSpend()` is saved in the background too. A resumed run
  that is still at its cap stays stopped (no second `onStopped`); a larger cap lets it continue.
  Spend is now accounted **before** `store.save` in `runStep` and `memoize`, so a failed save can
  neither drop it nor let a retry pass the cap. Previously totals restarted from zero on resume.
  The persisted spend comes only from step results that carry usage (`inputTokens` /
  `outputTokens` / `estimatedCost`, or a custom `spendOf`) and from `recordSpend()`. The example
  orchestrators do neither (their memoized phase values carry no top-level `inputTokens` /
  `outputTokens` / `estimatedCost`; blog-team: `tokens` / `cost`; global-research: a context
  snapshot), so their persisted spend is zero: they enforce the budget with their own totals
  (`assertWithinBudget`; blog-team's reset on resume, global-research's restored from its
  snapshot) and clear the checkpoint on a budget stop — roadmap §7.4. A restored stop record carries the detail computed
  from the restored totals and the current budget. `clear()` now also resets the in-memory totals
  and the stop record, and the instance saves nothing more until a new step completes, so a late
  `recordSpend()` (or a step that was in flight) cannot re-create the deleted record; a
  checkpoint load still in flight is discarded (whether it succeeds or fails: a failure neither
  triggers a reload nor adds the saved spend a second time), and the delete runs in order with the
  saves. The reset happens when the saves queued before `clear()` have finished, so spend recorded
  between calling `clear()` and that point is reset too. A
  throwing `onStopped` callback is logged and ignored, so it cannot keep a paid step from being
  saved. Checkpoints
  written by this version contain the `__workflow_spend__` entry; an older 2.0.x reading one sees
  it as a completed step (`isResuming()` true, an extra row in a custom `CheckpointStore`), so
  clear the checkpoint before downgrading.
- Failed KaibanJS attempts (workflow ended BLOCKED) count against the token caps: the KaibanJS
  bridge throws the new `FailedAttemptError` (still retryable) with the attempt's token usage when
  `team.start()` resolves with a non-success status (KaibanJS 0.24.2 resolves BLOCKED when an
  LLM/provider error blocks the task), and `AgentStatePublisher.wrapHandler` adds that usage (a
  non-finite or negative count as 0, on the success path too) to the agent and task tallies before
  the failure propagates. When that reaches `MAX_TOKEN_BUDGET` or `MAX_TASK_TOKEN_BUDGET` it raises
  `BudgetExceededError` instead, so the actor makes no further paid retry (and, being
  non-retryable, records no circuit-breaker failure). Previously a failed attempt's tokens were not
  counted. Thrown attempts are still not counted: an ERRORED workflow makes `team.start()` reject
  with no usage. A timed-out or aborted attempt still counts when its handler finishes later, with
  a result or a BLOCKED failure, which can be after the retry has started, and a custom
  `TaskHandler` must throw `FailedAttemptError` for its failed paid attempts to count. When failed
  attempts reach a token cap, the `BudgetExceededError` keeps the original failure: its message
  (the DLQ record's `reason`) ends with `(failed attempt: <original message>)` and its `cause` is
  the `FailedAttemptError`; the DLQ `error` code is unchanged.
- One sanitiser (`cleanSpendAmount` in `src/shared/budget.ts`) cleans every spend number before it
  is counted or published: the publisher's token counts and success-path `estimatedCost` (the
  board's `tokens` / `cost`), `WorkflowOrchestrator` spend from `recordSpend()` and from any
  `spendOf` (custom or default `spendOfHandlerResult`), and the restored checkpoint spend. A
  non-finite or negative value counts as 0, so `NaN` can no longer switch the workflow cap off and
  a `-1` (or other negative) value can no longer lower the spend or reach the board.
- `BudgetExceededError` now extends the new `NonRetryableError` (`src/domain/errors`), carries a
  `reasonCode`, and `AgentActor.executeWithRetries` re-throws any `NonRetryableError` on the first
  attempt: one handler call, no breaker failure, one DLQ record with `error` = the reason code
  (`token_budget_exceeded`, `task_token_budget_exceeded`, `budget_exceeded`) and `reason` = the
  message. `replayDlq` skips the workflow (`budget_exceeded`) and per-task
  (`task_token_budget_exceeded`) breaches as poison; the per-agent breach
  (`token_budget_exceeded`) is replayable, because that tally is held in the worker process and
  resets on restart — it is not a property of the task. Previously a budget breach was retried twice more.
- `buildSecurityDeps()` logs a warning when `ECONOMICS_ENABLED=true`, because the deployed worker
  wires no fleet cost limiter (roadmap §2 / ADR-023).
- Example compose files default `MAX_WORKFLOW_TOKENS` to `unlimited` (was `0`).
- Documentation corrected to what the code does today (roadmap §7.2 table): `tasks/cancel` stops
  the gateway wait only; the kill-switch is per-process; no consume-side deduplication exists;
  `ECONOMICS_ENABLED` alone enforces nothing in the worker; the 415 / error-sanitisation rows were
  removed from `SECURITY_FEATURES.md`; global-research does not resume with a random `WORKFLOW_ID`;
  KaibanJS `team.stop()` can abort non-OpenAI providers but the bridge does not call it yet
  (`owned-llm.ts`, ADR-014). `SECURITY.md`: supported versions 2.x; open Dependabot advisories
  as of 2026-10-21 replace the "0 vulnerabilities" sentence.

### Fixed
- Token caps reach every worker: all worker services in the root `docker-compose.yml` and the
  example `docker-compose.yml` / `docker-compose.kafka.yml` files forward
  `MAX_TOKEN_BUDGET: ${MAX_TOKEN_BUDGET:-200000}` and
  `MAX_TASK_TOKEN_BUDGET: ${MAX_TASK_TOKEN_BUDGET:-50000}` (an `--env-file` value, `unlimited`
  included, was not passed into the containers). The orchestrator comments no longer say
  `0 = unlimited`.
- The global-research searcher runs with the token caps: it builds its publisher with the new
  `createAgentStatePublisher()` (exported from `kaiban-distributed/shared`, also used by
  `startAgentNode`) instead of an uncapped `new AgentStatePublisher(...)`. The
  `kaiban-distributed/shared` entry also exports the types `AgentInfo`, `AgentStatePublisher`,
  `AgentStatePublisherOpts`, `TaskHandler` and `MessagePayload` (additive). The root entry still
  exports `AgentStatePublisher`, whose `new AgentStatePublisher(url, info)` without opts applies
  no caps; workers should use `createAgentStatePublisher()`, which the root entry now exports too,
  with the types `AgentInfo` and `AgentStatePublisherOpts` (additive). The README and
  `docs/KAIBANJS_INTEGRATION.md` worker samples now use `startAgentNode` or
  `createAgentStatePublisher()`.
- Downstream note: `kaiban-distributed-examples` has its lockfile at 2.0.0, but its `^2.0.0`
  range accepts the next 2.x on a fresh install or a Dependabot bump; with that bump its worker
  services must forward `MAX_TOKEN_BUDGET` and `MAX_TASK_TOKEN_BUDGET`
  in their compose files (and its `MAX_WORKFLOW_TOKENS` defaults / `0 = unlimited` text change to
  `unlimited`), or its workers run at the 200000 / 50000 defaults.
- CI: `npm ci` failed in the Quality, Security and Docker jobs (and would have in the nightly,
  release and publish lanes) after the Dependabot updates of 2026-10-04: Dependabot writes the
  lockfile with npm 11, which omits optional nested entries (`typescript@5.9.3` under
  `filing-cabinet`, `ignore@7.0.12` under `@kaibanjs/workflow` and `kaibanjs`) that npm 10, bundled
  with Node 22, requires. The lockfile is rewritten with npm 10.9.8 (accepted by npm 10 and 11), and
  every workflow job and both Dockerfile stages now run `npm ci` with npm 11.17.0, the npm Dependabot
  uses, declared as `packageManager` in `package.json` and `board/package.json`. New
  `scripts/fix-lockfile.sh` (`npm run lockfile:check`, `npm run lockfile:fix`) proves or repairs both
  lockfiles for npm 10 and 11.

### Added
- `docs/roadmap/V2.1-ROADMAP.md` §7: the defects and gaps found by a code audit of `main`, each
  checked a second time against the code, ranked into a 2.0.1 patch release (work that cannot be
  stopped or is paid for twice, lost completions, dead-letter records without the task, insecure
  defaults, false documentation) and additions to the §6 control plane (node and fleet stop).
- `publish-github-packages.yml`: mirrors the Apache-2.0 library tarball (built by
  `scripts/pack-staging.sh`, no GPL text) to GitHub Packages as
  `@andreibesleaga/kaiban-distributed` on every version tag or by manual dispatch, so
  the npm package is listed in the repository "Packages" sidebar next to the ghcr.io
  image. npmjs.com stays the canonical registry; the committed `package.json` is
  untouched (the rename happens in the staging dir); already-published versions are
  skipped, never overwritten.

### Security
- Raised the transitive `overrides` security floors to clear every open HIGH advisory
  in the locked tree: `brace-expansion` >=5.0.8 (GHSA-3jxr-9vmj-r5cp,
  GHSA-mh99-v99m-4gvg), `fast-uri` >=4.1.1 (GHSA-v2hh-gcrm-f6hx,
  GHSA-4c8g-83qw-93j6), `js-yaml` >=4.3.0 <5 (GHSA-52cp-r559-cp3m) and `postcss`
  >=8.5.25 (GHSA-r28c-9q8g-f849). Also cleared the remaining moderates:
  `hono` >=4.12.32, `protobufjs` >=8.6.6, and `@modelcontextprotocol/sdk` 1.30.0 with
  `@hono/node-server` 2.0.12 (GHSA-frvp-7c67-39w9). `npm audit` now reports
  **0 vulnerabilities** at the root and in `board/`, and the Trivy image gate passes
  with no fixable CRITICAL/HIGH.

### Changed
- `ossf/scorecard-action` 2.4.3 → 2.4.4.

### Fixed
- CI: the `Upload OSV SARIF` step no longer fails with "Path does not exist:
  osv.sarif" when an earlier gate fails — it is now guarded on the file existing,
  so a failing audit reports one real error instead of two.

## [2.0.0] — 2026-06-22

Major release — breaking changes are documented in `MIGRATION.md`. Authoritative plan:
`KAIBAN-v2.0-MASTER-PLAN.md`.

### Added
- **A2A v0.3 federation** via `@a2a-js/sdk`: the gateway answers `message/send`,
  `message/stream` (SSE), `tasks/get`, `tasks/cancel` on `POST /a2a/rpc`; AgentCard v0.3
  (object `capabilities` + abilities in `skills[]`). (BETA.1, ADR-015)
- **MCP server** — first-party Model Context Protocol surface (Tools / Resources / Prompts /
  Elicitation) over Streamable HTTP. (BETA.2, ADR-017)
- **Resilience** — the single-active orchestrator is promoted to `src/shared` (reusable, published):
  Redis checkpoint/resume, liveness/readiness probes, graceful drain, DLQ replay. (BETA.2, ADR-018)
- **Economics / FinOps** — fleet-wide rate + cost control (token bucket + cost reservation),
  **default-off**. (BETA.3, ADR-019)
- **Governance Action Gate** — **default-off, non-bypassable when enabled**: hash-chained audit,
  policy-as-code, kill-switch; hot-path enforcement wired into `AgentActor`. (BETA.3, ADR-020/021)
- **Universal AMQP driver seam** — declared `amqplib` seam, unimplemented stub (coverage-excluded).
  (BETA.1, ADR-016)
- **`dispatchToAgent`** actor-mailbox primitive in `src/shared` (replaces the removed `tasks.create`
  RPC). _(The examples also gain a local `parseAgentCardSkills` helper to read v0.3 AgentCards — example
  code, not a published library export.)_
- **Workflow budget guard** (`MAX_WORKFLOW_COST_USD` / `MAX_WORKFLOW_TOKENS`) in both example
  orchestrators — checked between phases and before each revision; **graceful STOPPED on breach**
  (default `0.50` in the example compose files; `0` = unlimited; separate from per-agent
  `MAX_TOKEN_BUDGET`).
- **Playwright visual baselines** for the React board + the two static example viewers
  (`cd board && npm run test:visual`).
- **`scripts/smoke-consumer.sh`** — packs the Apache tarball and verifies a fresh consumer can import
  the public surface from both entry points (`.` and `./shared`).
- **Packaging:** `./shared` subpath export + two-entry api-extractor; staging-dir `npm pack`
  (Apache-only artifact, no GPL leak). (BETA.1, ADR-011)
- **COMPLIANCE** cross-walk and the **v2.1 roadmap**.

### Changed
- **License (BREAKING):** the published npm library is now **Apache-2.0** (was GPL-3.0); the full
  application / board / examples remain **GPL-3.0** (dual-license — see `LICENSING.md`, ADR-011).
- **Dependencies:** KaibanJS 0.24.2, TypeScript 6.0, OpenTelemetry 0.219/0.77, bullmq 5.79, dotenv 17
  — all latest stable, **0 vulnerabilities** (ADR-012).
- **gateway / worker ROLE split** — a single image runs as `ROLE=gateway|worker`. (BETA.1, ADR-013)
- **AbortSignal cancellation** — an in-flight LLM call is aborted on task timeout and worker
  shutdown (the bridge owns the LLM instance). A2A `tasks/cancel` stops the gateway wait only; the
  worker runs to its timeout. (BETA.1, ADR-014; sentence corrected 2026-10-21, roadmap §7.2)
- **Examples migrated to A2A v0.3** — removed all `tasks.create` / `tasks.get` / `agent.status`
  usage; both examples dispatch via `dispatchToAgent` and read AgentCard `skills[]`.
- **Gateway HITL delivery** — the durable per-task BRPOP-list write now precedes the pub/sub
  publish, and the board is ACK'd only after **both** succeed (a missed pub/sub message stays
  recoverable via the list fallback).
- **`CompletionRouter` subscribes lazily** (on the first `wait()`) — a router that never waits no
  longer consumes the shared completed queue (fixes a competing-consumer hang between the gateway's
  A2A-executor router and an orchestrator router).
- **Kafka driver** now throws a clear error on a 2nd `subscribe()` (explicit one-topic-per-driver
  contract) instead of silently breaking.
- **BullMQ driver** sets job-retention defaults (`removeOnComplete` / `removeOnFail`, bounding Redis
  growth) and registers a worker `error` listener.
- **A2A executor** logs the underlying error server-side on failure (the wire response stays generic).

### Fixed
- **HITL re-arm loop** — the terminal prompt no longer re-arms after a decision arrives (board OR
  terminal) or after stdin EOF; fixes the **REVISE** infinite re-prompt spin (100% CPU, process
  never exits, Ctrl-C ineffective) and restores the second HITL gate on the revised draft.
- **Board hangs on RUNNING after a hard failure** — both orchestrators now publish a terminal
  STOPPED state on error, so the board reflects the failure instead of hanging.
- **Board store** — malformed state deltas with no `agentId` / `taskId` are skipped (the Zustand map
  is never keyed by `"undefined"`).
- **Fan-out/fan-in result↔index mismatch** (global-research, plan finding C1/HIGH) — search results
  are now mapped to their **dispatch** index by `taskId` (was indexed by `waitAll` completion-order
  position), so searchers that finish out of order get the correct sub-topic, node label and logged
  taskId.
- **Governance Action Gate fails closed** on a throwing validator; MCP-without-auth warning.
- **Byte-accurate data caps** — the 64 KB outbound-message and 20 KB state-event-result caps are now
  measured in **UTF-8 bytes** (`Buffer.byteLength`), truncating on a codepoint boundary (was UTF-16
  `.length`, which let multi-byte payloads exceed the byte cap).
- **Structured agent output** — the KaibanJS bridge now JSON-stringifies a non-string (object) LLM
  result instead of emitting `"[object Object]"`.
- **Model-pricing accuracy** — `estimateCost` normalizes OpenRouter slugs / dated suffixes
  (`openai/gpt-4o-mini`, `gpt-4o-2024-08-06`, `anthropic/claude-3-5-sonnet`) before pricing lookup,
  and warns on a default-pricing fallback (was exact-match only → slugs silently mis-priced).
- **Config robustness** — numeric env vars are parsed NaN-safe (`AGENT_TIMEOUT_MS=abc` no longer
  yields `setTimeout(…, NaN)` / instant timeouts).
- **Actor robustness** — a timed-out task handler's late rejection no longer surfaces as an
  `unhandledRejection`.
- **Global-research budget guard** now runs after **every** phase (search, write, governance,
  editorial), matching blog-team.
- A2A input validation hardened; de-stubbed `IDLE` / `TODO` placeholders. (BETA.1)

### Security
- The published library ships **0 HIGH/CRITICAL advisories**; release flow keeps SBOM + SLSA
  provenance + cosign signing (ADR-012).

## [1.5.0-beta] - 2026-06-16

### Pre-merge hardening pass (audit follow-up)
- **Container image CVEs** (cleared the new Trivy gate to 0 fixable CRITICAL/HIGH):
  `Dockerfile` runs `apk upgrade --no-cache` in both stages (self-heals base-image
  openssl/musl/zlib — incl. a CRITICAL openssl); installs with `npm ci` (lock-faithful,
  no transitive drift above the audited 0-high lock) and pins `glob >= 10.5.0` via
  `overrides`; and **removes the bundled npm CLI from the runtime stage** (the node
  base image's vendored npm shipped HIGH-CVE glob/minimatch/tar that the runtime —
  which only runs `node` — never uses). Also shrinks the image and reduces attack
  surface.
- **Kafka poison-message resilience**: the consumer now skips an unparseable
  (non-JSON) record (logs a warning, advances the offset) instead of throwing and
  crash-looping on it — matching the BullMQ path's tolerance.
- **Trace-header parity**: extracted a shared `sanitizeTraceHeaders` (drops
  non-string entries + rejects malformed `traceparent`); both BullMQ and Kafka
  drivers now use it (previously only BullMQ validated).
- **Timer leaks fixed**: `AgentActor` clears its per-task timeout when the handler
  wins the race; `SocketGateway` clears the token-expiry disconnect timer when a
  client disconnects early.
- **CompletionRouter**: rejects a duplicate `wait()` for an in-flight taskId
  instead of silently overwriting (which hung the first waiter).
- **Token budget wired**: `startAgentNode` now forwards `MAX_TOKEN_BUDGET` to the
  `AgentStatePublisher` (was loaded into config but never reached the worker path;
  0 = unlimited, so default behavior is unchanged).
- **CI**: added a Trivy image scan to the `docker` job (gate on fixable
  CRITICAL/HIGH, SARIF to the Security tab); `engines.node >= 22`; PR trigger now
  also covers `develop`; board job renamed to reflect it typechecks+builds (it has
  no eslint).
- **Docs**: corrected a broken ASVS→SECURITY.md link, stale test counts in
  BLOG_TEAM_TEST/EXAMPLES, the `--chaos/--searchers` example (global-research, not
  blog-team), `createKaibanTaskHandler`/`KaibanTeamBridge` signatures in SPEC,
  security impl paths + `JIT_TOKENS_ENABLED` in ACTOR_MODEL, and the documented
  `overrides` list in SECURITY.md.

### Security
- Cleared **all critical/high dependency advisories** (was 1 critical + 8 high):
  bumped `@opentelemetry/{sdk-node,auto-instrumentations-node,exporter-trace-otlp-http}`
  to the patched 0.217.x line and extended `package.json` `overrides`
  (`protobufjs`, `axios`, `@grpc/grpc-js`, `langsmith`, `ws`, `hono`, `qs`,
  `uuid`, `fast-uri`, `fast-xml-parser`, `ip-address`). Remaining 2 advisories
  are moderate, dev/build-only (see `SECURITY.md`).
- Added `SECURITY.md` (private reporting, key handling, supply-chain posture).

### Added
- CI/CD: `ci.yml` (lint, typecheck, enforced **100%** coverage, real madge gate,
  board tests, `npm audit` blocking on HIGH+, CycloneDX SBOM, gitleaks, OSV,
  CodeQL, Docker build), `nightly.yml` (Redis/Kafka/security e2e), `release.yml`
  (SBOM + SLSA provenance + Sigstore cosign signing), `scorecard.yml`.
- Governance: `CONTRIBUTING.md`, `CODE_OF_CONDUCT.md`, `CHANGELOG.md`,
  `.github/dependabot.yml` (root + board + actions).
- `@opentelemetry/api` added as a direct dependency (was imported but undeclared).
- Unit test for the bootstrap/composition root (`src/main/index.ts`).

### Fixed
- **global-research**: editorial score always rendered `N/A` because the phase
  parsed the governance reviewer's `Compliance Score` label instead of the
  editor's `Accuracy Score` — corrected, with a regression test.
- Coverage gate was a no-op (thresholds mis-keyed for vitest 4 and `coverage.all`
  unset); now `coverage.all` + `include: src/**` + `coverage.thresholds` enforce
  a genuine 100% of `src/**`.
- Architecture gate was a no-op (`madge --circular src/` scanned 0 files); now
  uses `--extensions ts` (scans the TypeScript graph).

### Changed
- Reconciled open Dependabot PRs #17/#18 into a single controlled refresh.
- **Packaging**: added `src/index.ts` public-API barrel; `package.json`
  `main`/`types`/`exports`/`files` for a clean **library publish** (ships `dist/src`
  only — examples/board/tests excluded); `tsconfig.build` emits declarations.
- Removed 4 divergent duplicate `vitest.*.config.ts` (kept `.mts` + wired `test:e2e:live`).
- Docs softened to defensible/accurate wording: CI/Scorecard-backed badges; "one of
  the first" (not "the very first in the world"); compliance → capability language with
  a "library, not a certified product" disclaimer; corrected backoff (linear), result
  cap (20 000), and circuit-breaker threshold (10).
- `release.yml` now also builds, pushes, and **cosign-signs the container image**.

### Security (additional)
- Applied `sanitizeDelta` PII stripping on the worker `AgentStatePublisher` path
  (defense-in-depth; previously only the middleware path).
- Added `LICENSE-EXCEPTIONS.md` (GPL-3.0 SaaS-vs-distribution + commercial licensing).

### Observability & quality (additional)
- **OTel metrics**: `kaiban.message.processed` counter + `kaiban.message.latency`
  histogram via a `PeriodicExportingMetricReader` (OTLP when configured, Console in
  dev); emitted from the actor's success/DLQ paths.
- **Anomaly events**: `recordAnomalyEvent` wired at the actor level
  (`circuit_breaker.rejected`, `firewall.blocked`).
- **Benchmarks**: `bench/throughput.bench.ts` + `npm run bench` (vitest bench) +
  nightly job; **property tests** (fast-check) for channel-signing.
- **Lint**: `--max-warnings 0`; `examples/` now linted (browser-globals override
  for the viewer JS) — `npm run lint` covers src + tests + examples.
- **Deploy docs/manifests**: HELM gateway `secretRef` + accurate image-tag default;
  AWS ECS worker `CMD` note; Railway per-service guidance (no unsupported `railway.json`).
- **Structured logging (pino)**: `src/shared/structured-logger.ts` — JSON logs with
  PII redaction, child loggers, level via `LOG_LEVEL`, and opt-in `LOG_PRETTY=true`
  (pino-pretty) for readable local/demo output. Rolled out across **all production
  modules** (AgentActor, SocketGateway, GatewayApp, SlidingWindowBreaker,
  AgentStatePublisher, DistributedStateMiddleware, MCP client, KaibanAgentBridge,
  Telemetry) **and** the worker bootstrap (`main/index.ts`) + shared orchestration
  (`agent-node`, `orchestrator-state-publisher`) — all operational logging is now
  structured. The demo `createLogger` and HITL interactive prompts stay
  intentionally human-readable (terminal UX, not operational logs).
- **API-surface gate**: `@microsoft/api-extractor` (`api:check`/`api:update`) with a
  committed `etc/kaiban-distributed.api.md` report; CI fails on undocumented public-API
  drift — completing the 6-gate verification protocol.
- **Chaos / broker fault-injection e2e**: `test:e2e:chaos` pauses the Redis broker
  mid-flight and asserts every buffered publish flushes on recovery with **zero dropped
  agent messages**; fully isolated (own config, `afterAll`/`finally` always restore the
  broker) and wired into `nightly.yml`.
- **Mutation testing (Stryker)**: `test:mutation` over the pure `src/domain/**` layer —
  **96.61%** mutation score (break gate 85%), nightly job + HTML report. Remaining
  survivors are provably-equivalent mutants. (Stryker introduced no new HIGH/critical
  advisories.)
- **Accessibility**: board axe-core a11y tests (`vitest-axe`) across 6 components — 0 violations.
- **Container image scanning**: CI now scans the built Docker image with **Trivy**
  (gates on fixable CRITICAL/HIGH OS+library CVEs, `ignore-unfixed`, SARIF to the
  Security tab) — closing the image-layer gap the lockfile scanners can't see.
- **Doc accuracy (final reconciliation)**: corrected the remaining stale claims —
  unit/e2e **test counts** (769 unit / 77 files, 65 BullMQ-e2e) across README/EXAMPLES/
  BLOG_TEAM_TEST; firewall verdict shape (`{ allowed, reason }`); Kafka auto-create
  dev-vs-prod note; blog-team phase wait times (120/240/300 s); ADR-003 cost wording
  (estimated via `MODEL_PRICING`); "linear backoff" in `ACTOR_MODEL.md`. Declared
  `ts-node` as a devDep (the documented `npx ts-node` dev-run path). The in-repo audit
  matrix now shows **zero open items**.
- **Deployment**: verified + hardened Railway/Vercel/AWS/Azure — removed Vercel
  phantom steps; gateway `SOCKET_CORS_ORIGINS` everywhere; worker LLM keys/commands;
  health-check scoping (gateway-only); WEBSITES_PORT for Azure App Service.
