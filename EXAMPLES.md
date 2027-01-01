# Examples (running the distributed blog team instructions)

> All runnable examples collected in one place. Each is self-contained.
>
> For detailed information on Distributed Global Research Team implementation - see [examples/global-research/README.md](examples/global-research/README.md)
>
> See also the examples repository [kaiban-distributed-examples](https://github.com/andreibesleaga/kaiban-distributed-examples) (KaibanJS examples ported to the distributed runtime).

> **Important:** Run only **one example at a time** on the same Redis instance.
> Both examples share the same Redis pub/sub channels (`kaiban-state-events`,
> `kaiban-events-completed`, `kaiban-hitl-decisions`). Running blog-team and
> global-research simultaneously will cause cross-contaminated state on the board
> and potentially misrouted HITL decisions. Use `docker compose down` between
> switching examples.

---

## Universal Runner

For the default Redis/BullMQ path, you can now start or stop any example with one generic wrapper:

```bash

./scripts/run-example.sh start examples/blog-team
./scripts/run-example.sh stop  examples/blog-team
```

This wrapper uses only `<example>/docker-compose.yml` and `<example>/orchestrator.ts`.

---

## Example 1 — Blog Team Pipeline (Three-Agent Editorial)

Three KaibanJS agents collaborate to research, write, and fact-check a blog post, with a human editorial decision at the end.

```
Ava (researcher) ──> Kai (writer) ──> Morgan (editor) ──> Human (HITL)
    Node #1              Node #2           Node #3
```

### Agents

| Agent | Name | Role | Queue |
|-------|------|------|-------|
| Researcher | Ava | Finds verifiable facts with sources | `kaiban-agents-researcher` |
| Writer | Kai | Drafts Markdown blog post (500–800 words) | `kaiban-agents-writer` |
| Editor | Morgan | Structured review + PUBLISH/REVISE/REJECT | `kaiban-agents-editor` |

### Morgan's editorial review format

```
## EDITORIAL REVIEW
**Topic:** AI Agents in 2025
**Accuracy Score:** 8.5/10

### Factual Assessment
The post is mostly accurate with one unsupported claim.

### Issues Found
- "All agents require GPT-4" is unverified — Severity: HIGH

### Required Changes
- Replace with "LLM-agnostic" language

### Recommendation: REVISE

### Rationale
One HIGH-severity error must be corrected before publication.
```

### HITL decision — terminal or board

**Terminal prompt** (always available when orchestrator is running):

```
╔══════════════════════════════════════════════════════════╗
║  📝 EDITORIAL REVIEW BY MORGAN                          ║
║  Accuracy: 8.5/10  |  Recommendation: REVISE             ║
╚══════════════════════════════════════════════════════════╝

Options:
  [1] PUBLISH — Accept and publish
  [2] REVISE  — Send back to Kai with editor notes
  [3] REJECT  — Discard this post
  [4] VIEW    — View full draft before deciding
```

**React board** (if running — see Example 7): a cyan **Human-in-the-Loop Review Required** banner appears with **Approve / Revise / Reject** buttons. Clicking sends the decision directly to the orchestrator via Socket.io → Redis.

Both inputs are active simultaneously — whichever responds first wins. The other is silently ignored.

Outcomes on board:
- `PUBLISH` → `✅ WORKFLOW COMPLETE` green banner; all tasks DONE; agents IDLE
- `REVISE` → revision task appears as DOING; human confirms revised draft
- `REJECT` → `⏹ WORKFLOW ENDED` grey banner; editorial task BLOCKED

### Orchestrator environment variables

| Variable | Default | Description |
|----------|---------|-------------|
| `GATEWAY_URL` | `http://localhost:3000` | Edge Gateway URL |
| `REDIS_URL` | `redis://localhost:6379` | Redis for completion events |
| `TOPIC` | `Latest developments in AI agents` | Blog topic |
| `MESSAGING_DRIVER` | `bullmq` | `bullmq` or `kafka` — must match worker containers |
| `KAFKA_BROKERS` | `localhost:9092` | Kafka broker(s) when using Kafka |
| `RESEARCH_WAIT_MS` | `120000` | Max wait for Ava (ms) |
| `WRITE_WAIT_MS` | `240000` | Max wait for Kai and revisions (ms) |
| `EDIT_WAIT_MS` | `300000` | Max wait for Morgan (ms) |

---

### 1A — BullMQ + Redis (default)

**Prepare:**
```bash
# Stop any conflicting stacks and clean networks
docker compose -f examples/blog-team/docker-compose.yml down --remove-orphans 2>/dev/null
docker network prune --force 2>/dev/null
```

**Start services:**
```bash
docker compose \
  -f examples/blog-team/docker-compose.yml \
  --env-file .env \
  up --build
```
Services: `redis` · `gateway` (port 3000) · `researcher` · `writer` · `editor`

**Open the board** — in a separate terminal or browser tab (choose one or both):

*Option A — React board app (interactive HITL, modern UI):*
```bash
# Separate terminal, from kaiban-distributed root:
cd board && npm ci && npm run dev
# Open: http://localhost:5173
```

*Option B — Static HTML viewer (zero setup):*
```
Open: examples/blog-team/viewer/board.html in your browser
→ Auto-connects to http://localhost:3000
```

> Both can be open simultaneously alongside the terminal monitor. All views are synchronized from the backend stream at all times — each gets a full snapshot on connect and every delta in real-time.

**Run the orchestrator** — choose one approach:

*Option A — local (requires Node.js + project deps):*
```bash
GATEWAY_URL=http://localhost:3000 \
REDIS_URL=redis://localhost:6379 \
TOPIC="AI Agents in 2025" \
  npx ts-node examples/blog-team/orchestrator.ts
```

*Option B — fully containerised (recommended for clean environments):*
```bash
docker compose -f examples/blog-team/docker-compose.yml run --rm \
  -e TOPIC="AI Agents in 2025" orchestrator
```

Or use the wrapper script with `--docker`:
```bash
./scripts/blog-team.sh start --docker
```

**Monitor** (optional third terminal):
```bash
COMPOSE_FILE=examples/blog-team/docker-compose.yml ./scripts/monitor.sh
```

**What you see on the board:**
1. `RUNNING` — topic appears in header; research task immediately in `TODO` column
2. Agents cycle IDLE → EXECUTING → IDLE; tasks move `TODO` → `DOING` → `DONE`
3. Each task appears in `TODO` the moment it is queued, before the agent picks it up
4. Step 3: editorial task → `AWAITING_VALIDATION` — cyan Human-in-the-Loop banner with Approve / Revise / Reject buttons
5. After decision (board or terminal): `✅ WORKFLOW COMPLETE` or `⏹ WORKFLOW ENDED`

---

### 1B — Kafka (high-throughput)

**Prepare:**
```bash
docker compose -f examples/blog-team/docker-compose.kafka.yml down --remove-orphans 2>/dev/null
docker network prune --force 2>/dev/null
```

**Start services:**
```bash
docker compose \
  -f examples/blog-team/docker-compose.kafka.yml \
  --env-file .env \
  up --build
```
Services: `redis` · `zookeeper` · `kafka` · `gateway` · `researcher` · `writer` · `editor`

> Kafka takes 30–60 seconds for Zookeeper election + topic leader assignment.
> Wait until `curl http://localhost:3000/health` returns `{"data":{"status":"ok",...},...}`.

**Verify consumer groups joined** (all 4 should appear):
```bash
docker exec blog-team-kafka-1 kafka-consumer-groups \
  --bootstrap-server localhost:9092 --list
# kaiban-group
# kaiban-group-researcher
# kaiban-group-writer
# kaiban-group-editor
```

**Run the orchestrator with Kafka** — choose one approach:

*Option A — local:*
```bash
GATEWAY_URL=http://localhost:3000 \
REDIS_URL=redis://localhost:6379 \
MESSAGING_DRIVER=kafka \
KAFKA_BROKERS=localhost:9092 \
TOPIC="AI Agents in 2025" \
  npx ts-node examples/blog-team/orchestrator.ts
```

*Option B — fully containerised:*
```bash
docker compose -f examples/blog-team/docker-compose.kafka.yml run --rm \
  -e TOPIC="AI Agents in 2025" orchestrator
```

Or use the wrapper script:
```bash
./scripts/blog-team.sh start --kafka --docker
```

**Verify a task was consumed** (after first step):
```bash
docker exec blog-team-kafka-1 kafka-consumer-groups \
  --bootstrap-server localhost:9092 \
  --describe --group kaiban-group-researcher
# CURRENT-OFFSET=1  LOG-END-OFFSET=1  LAG=0  ← task consumed

docker exec blog-team-kafka-1 kafka-run-class kafka.tools.GetOffsetShell \
  --broker-list localhost:9092 --topic kaiban-events-completed --time -1
# kaiban-events-completed:0:1  ← 1 completion published
```

---

### 1C — Individual nodes without Docker (BullMQ)

Requires Redis running at `localhost:6379`:

```bash
# Terminal 1 — Ava (researcher)
REDIS_URL=redis://localhost:6379 \
OPENROUTER_API_KEY=sk-or-v1-... \
LLM_MODEL=meta-llama/llama-3.1-8b-instruct:free \
  npx ts-node examples/blog-team/researcher-node.ts

# Terminal 2 — Kai (writer)
REDIS_URL=redis://localhost:6379 \
OPENROUTER_API_KEY=sk-or-v1-... \
LLM_MODEL=meta-llama/llama-3.1-8b-instruct:free \
  npx ts-node examples/blog-team/writer-node.ts

# Terminal 3 — Morgan (editor)
REDIS_URL=redis://localhost:6379 \
OPENROUTER_API_KEY=sk-or-v1-... \
LLM_MODEL=meta-llama/llama-3.1-8b-instruct:free \
  npx ts-node examples/blog-team/editor-node.ts

# Terminal 4 — Gateway (build once first: npm run build)
REDIS_URL=redis://localhost:6379 \
AGENT_IDS=researcher,writer,editor PORT=3000 \
  node dist/src/main/index.js

# Terminal 5 — Orchestrator
GATEWAY_URL=http://localhost:3000 \
REDIS_URL=redis://localhost:6379 \
TOPIC="AI Agents in 2025" \
  npx ts-node examples/blog-team/orchestrator.ts
```

---

### 1D — Individual nodes without Docker (Kafka)

Same as 1C but add `MESSAGING_DRIVER=kafka KAFKA_BROKERS=localhost:9092` to every terminal. Start Kafka first:

```bash
docker compose up -d redis zookeeper kafka
```

```bash
# Example for researcher:
REDIS_URL=redis://localhost:6379 \
MESSAGING_DRIVER=kafka KAFKA_BROKERS=localhost:9092 \
OPENROUTER_API_KEY=sk-or-v1-... \
  npx ts-node examples/blog-team/researcher-node.ts
```

---

### 1E — Kubernetes

A complete set of raw Kubernetes manifests is located in `examples/blog-team/infra/kubernetes/`.

**Deploy:**
```bash
# Apply ConfigMap & Secrets (edit secrets in file first)
kubectl apply -f examples/blog-team/infra/kubernetes/configmap.yaml

# Apply remaining components
kubectl apply -f examples/blog-team/infra/kubernetes/redis.yaml
kubectl apply -f examples/blog-team/infra/kubernetes/gateway.yaml
kubectl apply -f examples/blog-team/infra/kubernetes/agents.yaml
```

**Access the board:**
If running on Docker Desktop / Minikube:
```bash
kubectl port-forward svc/kaiban-gateway 3000:3000
```
Then open `examples/blog-team/viewer/board.html`, or run the React board:
```bash
cd board && npm ci && npm run dev
# Open: http://localhost:5173
```

---

### 1F — Helm

Helm provides a parameterized alternative located in `examples/blog-team/infra/helm/`.

**Deploy:**
```bash
helm install blog-team examples/blog-team/infra/helm \
  --set secrets.OPENAI_API_KEY="sk-..." \
  --set secrets.OPENROUTER_API_KEY="sk-or-v1-..."
```

**Scale agents on the fly:**
```bash
helm upgrade blog-team examples/blog-team/infra/helm \
  --set agents.writer.replicas=3
```

---

### 1G — Railway.app

Deploying `kaiban-distributed` directly using Railway is fully supported. Railway no longer reads `railway.toml`, so set each service's settings in the dashboard, as in [Step 5 of the Railway guide](docs/deployment/RAILWAY.md#step-5--railway-configuration-file). Since Railway utilizes a "one service per repository" by default, deploy the Actor Model incrementally:

1. Create a Railway Project and spin up a **Redis** plugin instance.
2. Link the `kaiban-distributed` repository.
3. Add **4 separate services** all pointing to the same repository.
4. Under the **Deploy -> Custom Start Command** settings, override each service:
   - **Gateway:** `node dist/src/main/index.js`
   - **Researcher:** `node dist/examples/blog-team/researcher-node.js`
   - **Writer:** `node dist/examples/blog-team/writer-node.js`
   - **Editor:** `node dist/examples/blog-team/editor-node.js`
5. Map **Variables** using `${{Redis.REDIS_URL}}` and supply your `OPENAI_API_KEY`.
6. Expose the domain of the **Gateway** service and direct the viewer to it.

---

### Teardown

```bash
# BullMQ stack
docker compose -f examples/blog-team/docker-compose.yml --env-file .env down

# Kafka stack
docker compose -f examples/blog-team/docker-compose.kafka.yml --env-file .env down

# Clean stale networks (when switching between stacks)
docker network prune --force
```

### 1H — Emergency STOP ALL (2.1.0)

Both examples honour the emergency STOP ALL when every service runs with `CONTROL_PLANE_ENABLED=true`
(the compose files pass it through). Add to `.env`:

```bash
CONTROL_PLANE_ENABLED=true
BOARD_JWT_SECRET=<random 32+ bytes>   # board and HTTP stops need a board token
```

Start the stack and a run as above, then stop everything that is running, from any of:

```bash
# the board: the STOP ALL button in the header (start the board with VITE_BOARD_TOKEN=<board token>, local development only)
# a static viewer (2.1.1): the same button; open examples/blog-team/viewer/board.html#token=<board token>
# HTTP (a board token from issueBoardToken):
curl -X POST http://localhost:3000/control/stop-all \
  -H "Authorization: Bearer <board token>" -H "content-type: application/json" \
  -d '{"reason":"runaway loop"}'
# a shell (Redis access only):
npm run build && npm run stop-all -- --reason "runaway loop"
```

A board token is a JWT signed with the gateway's `BOARD_JWT_SECRET`; mint one with the command in [SECURITY_FEATURES §1.1](docs/security/SECURITY_FEATURES.md#11-board-viewer-jwt-socketio). It lasts one hour by default, so keep a fresh one ready; `npm run stop-all` needs no token. On Kubernetes or Helm, enable the control plane as described in [KUBERNETES.md](docs/deployment/KUBERNETES.md) and [HELM.md](docs/deployment/HELM.md).

Every running model call is cancelled, the run's tasks show `STOPPED`, and the orchestrator prints
`Emergency stop: … — workflow stopped.` and exits with code 2. A new run started afterwards works
normally. Global-research behaves the same way during its fan-out (every searcher's call is
cancelled).

---

## Example 2 — Horizontal Scaling

Scale any worker horizontally — BullMQ auto-distributes tasks across all instances:

```bash
# 5 writer nodes competing for jobs from kaiban-agents-writer
docker compose \
  -f examples/blog-team/docker-compose.yml \
  --env-file .env \
  up --build --scale writer=5
```

All 5 instances subscribe to `kaiban-agents-writer`. Each job goes to one worker at a time (BullMQ competing consumers; delivery is at-least-once, so a stalled job can be delivered again).

---

## Example 3 — One Docker Image, Two Containers (minimal)

The image runs one role per container (`ROLE`, ADR-013): the default `gateway` serves HTTP and A2A
but runs no agent, so a task needs a second container with `ROLE=worker`.

```bash
docker build -t kaiban-distributed:latest .

# On Linux, host.docker.internal does not resolve by default and the compose Redis listens on 127.0.0.1 only:
# add --network host to both commands (then use redis://localhost:6379, and drop -p), or start both through compose.

# Gateway (default ROLE=gateway): HTTP + A2A on :3000
docker run -p 3000:3000 \
  -e REDIS_URL=redis://host.docker.internal:6379 \
  -e AGENT_IDS=researcher,writer,editor \
  kaiban-distributed:latest

# Worker: one LLM-backed agent per id in AGENT_IDS (no HTTP)
docker run \
  -e ROLE=worker \
  -e REDIS_URL=redis://host.docker.internal:6379 \
  -e AGENT_IDS=researcher,writer,editor \
  -e OPENROUTER_API_KEY=sk-or-v1-... \
  -e LLM_MODEL=meta-llama/llama-3.1-8b-instruct:free \
  kaiban-distributed:latest
```

The image's `HEALTHCHECK` calls `/health`, which only the gateway serves, so Docker reports the
worker container as `unhealthy`; the compose files turn the healthcheck off for workers.

Submit tasks (A2A v0.3 `message/send`; target agent in `metadata.agentId`):
```bash
curl -X POST http://localhost:3000/a2a/rpc \
  -H 'Content-Type: application/json' \
  -d '{"jsonrpc":"2.0","id":1,"method":"message/send","params":{"message":{"kind":"message","role":"user","messageId":"m1","parts":[{"kind":"text","text":"Research AI agent trends 2025"}],"metadata":{"agentId":"researcher","expectedOutput":"A 200-word summary"}}}}'
```

---

## Example 4 — Test Suites

```bash
# Unit tests (no Docker, all mocked)
npm test
# → 151 unit-test files, 100% coverage of src; the count of the last recorded run is in docs/VERIFICATION.md (board tests run separately via `cd board && npm test`)

# BullMQ E2E (Docker auto-starts Redis)
npm run test:e2e
# → 73 tests: task execution, fault tolerance, state sync, A2A protocol, completion routing

# Kafka E2E (requires Kafka — starts automatically)
npm run test:e2e:kafka
# → 4 tests: publish-subscribe round-trip, unsubscribe, consumer-group scaling, STOP ALL

# Playwright visual baselines of the board + example viewers (needs the board dev server + gateway)
cd board && npm run test:visual   # add :update to regenerate baselines

# All quality gates at once
npm run lint && npm run typecheck && npm run test:coverage
```

> **Runaway-spend guard.** Both example orchestrators enforce a workflow-level
> budget after **every** phase (blog-team: research/write/edit; global-research:
> search/write/governance/editorial) and before each revision, via
> `MAX_WORKFLOW_COST_USD` (default `0.50` when unset) and `MAX_WORKFLOW_TOKENS`
> (unlimited when unset; the literal `unlimited` is the only opt-out, `0` is a
> misconfiguration). The runtime `WorkflowOrchestrator` refuses further dispatch
> once its own recorded spend reaches a ceiling; the examples record none in it
> (their phase values carry no top-level `inputTokens` / `outputTokens` /
> `estimatedCost`), so here the between-phase check
> is the guard. On breach the workflow stops gracefully
> (STOPPED) instead of draining the budget. This is separate from the per-agent
> `MAX_TOKEN_BUDGET` (200 000) and per-task `MAX_TASK_TOKEN_BUDGET` (50 000).

---

## Example 5 — Monitor All Streams

```bash
# Start blog-team BullMQ stack first
docker compose -f examples/blog-team/docker-compose.yml --env-file .env up -d

# Then open the terminal monitor
COMPOSE_FILE=examples/blog-team/docker-compose.yml ./scripts/monitor.sh
```

Shows in real-time (colour-coded):
- Workflow status transitions
- All 3 agent status changes (IDLE/EXECUTING/DONE/ERROR)
- Task Kanban movements
- BullMQ queue depths (every 5s)
- All container logs with error highlighting

---

## Example 6 — Fan-Out / Fan-In: Parallel Agent Workflow

Multiple specialized agents execute **concurrently** (fan-out), their results are
**aggregated automatically** (fan-in), and an **auto-approver** validates the
combined outcome — no human in the loop.

```
Orchestrator
     │  publish N sub-tasks to shared queue (fan-out)
     ▼
[Agent-0] [Agent-1] [Agent-2] [Agent-N]   ← competing consumers / multi-node
     │        │        │        │
     └────────┴────────┴────────┘
              publish to kaiban-events-completed (fan-in)
                           │
                    Aggregator collects
                           │
                   Auto-Approver validates
                           │
               kaiban-fanin-approved → ✅ / ❌
```

### Minimal implementation sketch

```typescript
import { AgentActor } from 'kaiban-distributed';
import { createDriver } from 'kaiban-distributed/shared';

// createDriver() applies REDIS_URL (password, user, db, rediss://) and REDIS_TLS_*; a connection built from host and port would drop them.
const QUEUE  = 'research-fan-out';
const AGENT  = 'researcher';

// 1. Fan-out: spawn N workers — all share the same queue (competing consumers)
for (let i = 0; i < 4; i++) {
  const driver = createDriver(AGENT);
  const actor  = new AgentActor(AGENT, driver, QUEUE, async (payload) => {
    const result = await myLLM.call(payload.data.instruction);
    return result;  // published to kaiban-events-completed automatically
  });
  await actor.start();
}

// 2. Fan-in: collect completions
const completions = new Set<string>();
const collector = createDriver('collector');
await collector.subscribe('kaiban-events-completed', async (p) => {
  completions.add(p.taskId);
});

// 3. Publish tasks (fan-out)
const taskIds = ['task-a', 'task-b', 'task-c', 'task-d'];
for (const taskId of taskIds) {
  await collector.publish(QUEUE, { taskId, agentId: AGENT, timestamp: Date.now(), data: { instruction: `research ${taskId}` } });
}

// 4. Wait for all completions (fan-in gate)
while (completions.size < taskIds.length) {
  await new Promise(r => setTimeout(r, 200));
}

// 5. Auto-approve (no HITL)
const approved = completions.size === taskIds.length;
await collector.publish('kaiban-fanin-approved', {
  taskId: 'workflow-1',
  agentId: 'approver',
  timestamp: Date.now(),
  data: { status: approved ? 'approved' : 'rejected', count: completions.size },
});
```

### Key properties

| Property | Behaviour |
|---|---|
| **Distribution** | BullMQ competing-consumer pattern — each job claimed by exactly one worker |
| **Horizontal scale** | Add more `AgentActor` instances (same queue) for more throughput |
| **Retry / DLQ** | Each actor retries up to 3× before publishing to `kaiban-events-failed` |
| **Exactly-once fan-in** | Aggregator uses a `Set<taskId>` — duplicates are idempotently ignored |
| **No HITL required** | Auto-approver validates success ratio against a configurable threshold |

### Reference E2E tests

See [`tests/e2e/fan-out-fan-in.test.ts`](./tests/e2e/fan-out-fan-in.test.ts) for
full end-to-end scenarios covering:

1. **Golden Path** — 4 agents, all succeed, approver passes
2. **Scaled 8-node** — 8 agents (horizontal fan-out)
3. **Partial Failure + Retry** — 1 flaky agent recovers, workflow approves
4. **Total Failure** — all retries exhausted → DLQ, approver rejects
5. **Late-joining agent** — BullMQ delivers persisted jobs to late consumer
6. **Duplicate task IDs** — aggregator counts each taskId exactly once
7. **Approver threshold** — strict vs lenient ratio comparison

---

## Example 7 — React Board UI (Modern Kanban + Interactive HITL)

The `board/` directory is a standalone React + Vite + TypeScript app that provides
a modern real-time Kanban view of any running kaiban-distributed workflow, with
interactive Human-in-the-Loop Approve / Revise / Reject controls.

### Prerequisites

- Any kaiban-distributed gateway running (e.g. `./scripts/blog-team.sh start`)
- Node.js ≥ 20.19 (board uses Vite 8, which needs Node 20.19+/22.12+; gateway needs ≥ 22)

### Start

```bash
cd board
cp .env.example .env          # optional: set VITE_GATEWAY_URL if gateway is not :3000
npm ci
npm run dev                    # → http://localhost:5173
```

The board connects automatically. Within 15 seconds all running agents appear.

### Runtime gateway override (no rebuild needed)

```
http://localhost:5173?gateway=http://remote-gateway.example.com:3000
```

### HITL workflow

1. Run the blog-team orchestrator as normal (terminal or Docker).
2. When Morgan's editorial review completes, a cyan **Human-in-the-Loop Review Required** banner appears on the board showing the task name.
3. Click **Approve**, **Revise**, or **Reject** on the board.
4. The orchestrator receives the decision via Redis (`kaiban-hitl-decisions`) and continues — no terminal input required.

The terminal prompt (`[1] PUBLISH [2] REVISE [3] REJECT`) remains active simultaneously; whichever responds first wins.

### What you see

| Section | Content |
|---------|---------|
| **Header** | Logo · topic · gateway URL · workflow status pill · connection badge (LIVE / CONNECTING / OFFLINE) |
| **WorkflowBanner** | HITL buttons when `AWAITING_VALIDATION`; FINISHED / STOPPED / ERRORED banners otherwise |
| **AgentGrid** | One card per agent: name, role, status badge with pulse animation, current task chip |
| **KanbanBoard** | 5 columns: To Do · In Progress · Review · Done · Blocked; tasks move in real-time; a task stopped by STOP ALL sits in Blocked with a `Stopped` badge |
| **STOP ALL** | Header button (only when the gateway has the control plane on); confirmation dialog; afterwards a banner with the last stop and its node acknowledgements, and an alert line saying why the last STOP ALL did not go through (refused, not confirmed, not connected) |
| **EconomicsPanel** | Total tokens · estimated cost · start/end time · elapsed duration |
| **EventLog** | Reverse-chronological event stream (WORKFLOW / AGENT / TASK / HITL / CONNECT), capped at 200 |

### Production build (static files)

```bash
cd board && npm run build      # → board/dist/
# Serve with any static host or CDN
npx serve board/dist
```

Set `Content-Security-Policy: frame-ancestors 'none'` and `X-Content-Type-Options: nosniff` as response headers on the host; browsers ignore them in `<meta>` tags (see `board/README.md`, "Production hosting").

Point to a remote gateway at runtime with `?gateway=`:
```
https://your-cdn.example.com/board/?gateway=https://gateway.example.com:3000
```

### Typecheck

```bash
cd board && npm run typecheck  # tsc --noEmit — strict mode
```

---
