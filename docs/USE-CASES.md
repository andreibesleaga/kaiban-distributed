# What you can build with kaiban-distributed

Use cases and worked examples by field, for people who decide (executives, product and programme
managers, public-sector and non-profit leads) and for people who build (engineers, architects,
researchers, teachers).

This page describes version 2.1.4. The comparison in [section 7](#7-neighbouring-projects) and
every outside link were checked on 5 December 2026.

Every example carries one of two labels:

- **Runs today**: a complete example in this repository or in
  [kaiban-distributed-examples](https://github.com/andreibesleaga/kaiban-distributed-examples). You
  start it with one command and an LLM key.
- **Blueprint**: a system you build from the named parts of the library. The parts exist and are
  tested; the assembled system is yours to write. No blueprint on this page is a shipped product,
  and none is a report of a production deployment.

Contents: [1. The short version](#1-the-short-version) ·
[2. What is different](#2-what-is-different) ·
[3. Measured facts and cost arithmetic](#3-measured-facts-and-cost-arithmetic) ·
[4. Two ways in: a new system or an existing one](#4-two-ways-in-a-new-system-or-an-existing-one) ·
[5. Examples by field](#5-examples-by-field) ·
[6. Limits, and when to choose something else](#6-limits-and-when-to-choose-something-else) ·
[7. Neighbouring projects](#7-neighbouring-projects) ·
[8. Where to read next](#8-where-to-read-next)

---

## 1. The short version

kaiban-distributed runs a team of AI agents the way a company runs a team of people. Each agent is
its own worker process with its own inbox. Agents pass messages over a message broker you may
already operate (Redis by default, Apache Kafka by one setting). A live Kanban board shows every
task move from To do to Doing to Done, and a person can approve, send back or reject the tasks that
need a human decision. Spending is capped from the first run.

What each reader gets:

| You are | What you get | Where to check it |
|---|---|---|
| An executive or budget owner | A failing agent is one stopped worker, not a stopped service. Spending ceilings are on by default (USD 0.50 per workflow, token limits per agent and per task, until you change them). One switch, when enabled, stops every running task. | [Section 3](#3-measured-facts-and-cost-arithmetic), [FEATURES.md](FEATURES.md) sections 2.4 and 2.6 |
| A product or programme manager | A board that non-engineers can read: who is working on what, what waits for a person, what it cost. Human approval is a column on that board. | [React board](../board/README.md), [blog-team example](../examples/blog-team/README.md) |
| A software engineer | The agent code you already write for KaibanJS, deployed one process per agent. Retry, dead-letter queue, replay, checkpoint and resume, tracing and a typed public API are in the library. | [README, Use as a library](../README.md#use-as-a-library), [API specification](api/SPEC.md) |
| An architect or operator | Runs on Redis or Kafka you already operate, in Docker, Kubernetes or Helm. Other systems reach it through the A2A protocol and MCP, in any language. | [Deployment guides](deployment/), [ACTOR_MODEL.md](architecture/ACTOR_MODEL.md) |
| Security, risk and audit | Controls that fail closed when configured: signed channels, token-protected board and A2A, a policy file checked before any tokens are spent, an audit log in which tampering is detectable. | [SECURITY_FEATURES.md](security/SECURITY_FEATURES.md), [GOVERNANCE.md](governance/GOVERNANCE.md) |
| A researcher or teacher | A system small enough to read, with chaos tests, a measurement harness and recorded results you can run again. | [bench/distributed](../bench/distributed/README.md), [VERIFICATION.md](VERIFICATION.md) |

Six examples run today:

| Example | Shape | Repository |
|---|---|---|
| [blog-team](../examples/blog-team/README.md) | Researcher, writer, editor, then a human decision | this one |
| [global-research](../examples/global-research/README.md) | N searchers in parallel, writer, governance reviewer, editor, human decision; `--chaos` crashes searchers on purpose | this one |
| [resume-creation](https://github.com/andreibesleaga/kaiban-distributed-examples/tree/main/resume-creation) | Two agents in sequence: the smallest complete system | examples |
| [trip-planning](https://github.com/andreibesleaga/kaiban-distributed-examples/tree/main/trip-planning) | Three agents in sequence, web search tools, human approval, resume after a crash | examples |
| [social-media-team](https://github.com/andreibesleaga/kaiban-distributed-examples/tree/main/social-media-team) | One input, four different writers in parallel, one reviewer | examples |
| [rag-knowledge-base](https://github.com/andreibesleaga/kaiban-distributed-examples/tree/main/rag-knowledge-base) | One agent that answers from your own documents | examples |

---

## 2. What is different

The parts are not new. The actor model dates from 1973, message brokers and Kanban boards are
older than AI agents, and several projects run agents over a broker. What is unusual is having
these four groups in one open-source library:

1. **One process per agent, over a broker you can change.** Redis (BullMQ) and Apache Kafka sit
   behind one interface; `MESSAGING_DRIVER=kafka` moves every worker without a code change.
2. **A live Kanban board fed by the same message stream the workers use,** with human approval as
   a column on it (approve, revise, reject), not a callback in code.
3. **Money and stop controls in the runtime.** Spend caps are on by default. An emergency STOP ALL
   (opt-in) stops every running task and workflow across the fleet; calls to OpenAI-compatible
   models are cancelled in mid-call, other providers stop at the agent's next step. A policy file
   and an audit log with a SHA-256 hash chain (opt-in) sit on the worker's path and block a task
   before any tokens are spent.
4. **Two open protocols at the door.** An A2A v0.3 server and an MCP server in the same gateway,
   and an MCP client for the agents, so systems in other languages can send work in and agents can
   use outside tools.

A comparison with more than twenty agent frameworks and runtimes on 5 December 2026 found no other
open-source project with all four groups, and no other open-source TypeScript or JavaScript runtime that runs
each agent as a separate process on a broker. "Found" is the exact word: the field changes every
month, and [section 7](#7-neighbouring-projects) names the nearest projects and what each does
better. The upstream KaibanJS project lists kaiban-distributed among its
[community projects](https://github.com/kaiban-ai/KaibanJS#readme).

The combination matters most when a problem needs several of these at once. The author's
[evaluation of July 2026](https://pub.towardsai.net/kaiban-distributed-evaluation-06a1420753f5)
names the cases:

- Each agent deployed and scaled on its own, with live human oversight, with agents in other
  languages joining over A2A or MCP, with cost and policy guardrails, all in a Node.js and
  TypeScript team.
- Long workflows with human gates that must survive a crash in the middle without paying again
  for the finished steps.
- Regulated review work that needs a human sign-off, a check before money is spent and an audit
  trail as parts of the runtime.
- AI agents placed on a Kafka or Redis backbone the organisation already operates.
- Operations where people who are not engineers must watch the work and step in.

Outside those cases a single-process framework is simpler, and it is the better choice.

---

## 3. Measured facts and cost arithmetic

### Measured (recorded in this repository)

All figures are from [bench/distributed/RESULTS.md](../bench/distributed/RESULTS.md): one machine,
a stub model with a fixed delay, both brokers in Docker. The file lists what the numbers do not
show (no network between machines, no real model, one broker instance).

| Question | Result |
|---|---|
| Does adding workers add throughput? | With a 500 ms model call, 8 worker processes completed 7.98 times as many tasks per second as 1, on Redis and on Kafka. |
| What does the broker cost per task? | About 4.8 ms. At a 500 ms model call the measured share was 1.8 % on Redis and 1.3 % on Kafka. |
| Is work lost when a worker is killed? | 30 hard kills per driver, 90 tasks each: 0 lost, 0 duplicate results delivered to the caller. Every killed task ran again. |
| How long until another worker takes over? | Default settings: median 90 s on Redis (60 to 120 s), about 31 s on Kafka. With shortened Redis lock settings: about 1.8 s. |

Quality gates: 100 % test coverage of `src`, end-to-end suites against real Redis and Kafka, chaos
tests, signed releases with a software bill of materials. The current record is in
[VERIFICATION.md](VERIFICATION.md).

### Cost arithmetic (illustrative)

The three calculations below use assumptions, shown in italics. Replace them with your own numbers.
Model prices are the ones in this library's price table for `gpt-4o` (USD 2.50 and 10.00 per
million input and output tokens) and `gpt-4o-mini` (USD 0.15 and 0.60); your provider's current
prices may differ.

**A. Clearing a surge.** *3,000 support tickets arrive in an hour. One triage takes 20 seconds of
model and tool time, 2,000 input tokens and 500 output tokens, on the small model.*

- One worker runs one task at a time: 180 tickets an hour. Two workers need about 8 hours 20
  minutes for the backlog; 17 workers clear it within the hour.
- Model cost per ticket: 2,000 × 0.15 / 1,000,000 + 500 × 0.60 / 1,000,000 = USD 0.0006. The whole
  surge: about USD 1.80.
- You change one number (the replica count of the triage worker) and set it back afterwards. The
  measurement above covers 1 to 8 workers on one machine; 17 across machines is an extrapolation
  to verify on your own cluster. On Kafka, create the task topic with at least as many partitions
  as workers: copies beyond the partition count wait idle.

**B. A run that loops.** *200 workflows start each day, each run by an orchestrator. A prompt
change makes some of them loop.*

- A workflow stops dispatching new steps when the spend its orchestrator has counted reaches
  `MAX_WORKFLOW_COST_USD`, USD 0.50 unless you change it. The check runs before each step, so the
  step that reaches the cap is still paid, and the usage of failed attempts is not counted.
- The worst day is bounded near 200 × 0.50 = USD 100, plus those last steps. A budget breach is
  not retried: it costs one call, not three.
- A task sent straight to the gateway (A2A or MCP) belongs to no workflow. Its limits are the
  token caps in each worker: 50,000 tokens per task and 200,000 per agent by default (the
  per-agent count starts again when the worker restarts).
- If the board shows the fleet misbehaving, STOP ALL stops every running task at once (when the
  control plane is switched on).

**C. A smaller model for the simpler roles.** *A classifier role runs 10,000 tasks a month, 3,000
input and 1,000 output tokens each.*

- On `gpt-4o`: 3,000 × 2.50 / 1,000,000 + 1,000 × 10.00 / 1,000,000 = USD 0.0175 per task,
  USD 175 a month.
- On `gpt-4o-mini`: USD 0.00105 per task, USD 10.50 a month.
- Each role is its own process with its own `LLM_MODEL`, so you move one role and leave the
  writer or the reviewer on the larger model. A role can also point at a model on your own
  hardware (`OPENAI_BASE_URL`); then the cost is your hardware and electricity, not tokens.

One cost to plan for: delivery is at-least-once. A task that was running when its worker died
runs again, and its model call is paid twice. Tools that pay, send or write must check the task
id themselves ([section 6](#6-limits-and-when-to-choose-something-else)).

---

## 4. Two ways in: a new system or an existing one

Effort figures on this page are estimates for one developer who knows TypeScript and Docker. They
are not measurements.

### A new system

The smallest complete system is the
[resume-creation](https://github.com/andreibesleaga/kaiban-distributed-examples/tree/main/resume-creation)
example: five TypeScript files of its own (about 310 lines) and one compose file, on top of the
small `shared/` helper folder of that repository (board updates, run log, environment).

| File | What it holds |
|---|---|
| `team-config.ts` | Each agent's name, role, goal and background (the KaibanJS agent fields; tools work unchanged) |
| `<role>-node.ts`, one per agent | 15 lines: start this agent as a worker on its queue |
| `phases.ts` | Send a task to an agent, wait for its result, pass it on |
| `orchestrator.ts` | The order of the phases, checkpoint and resume, budget, board updates |
| `docker-compose.yml` | Redis, the gateway, one container per agent |

A worker is this, from the example:

```typescript
import "dotenv/config";
import { startAgentNode } from "kaiban-distributed/shared";
import { analystConfig, ANALYST_QUEUE } from "./team-config";

startAgentNode({
  agentId: "analyst", // fixed: the orchestrator dispatches to this id, so AGENT_ID is not read
  queue: ANALYST_QUEUE,
  agentConfig: analystConfig,
  displayName: "Mary",
  role: "Profile Analyst",
  label: "[Analyst]",
}).catch((err: unknown) => {
  console.error("[Analyst] Startup failed:", err);
  process.exit(1);
});
```

Shortest path: copy the example folder that has your shape, change the roles and prompts, run it.

| Your shape | Copy | Estimate |
|---|---|---|
| A to B | resume-creation | half a day |
| A to B to C with a human decision | trip-planning or blog-team | one to two days |
| One input, several parallel workers, one join | social-media-team (different workers) or global-research (N copies of one worker) | two to three days |
| Questions answered from your documents | rag-knowledge-base | one day |

### An existing system

Five entry points; none requires changing how the existing system is built.

1. **You run Kafka or Redis already.** Point the workers at your cluster. To feed your own events
   to agents, write a small bridge: a consumer of your topic that calls `dispatchToAgent` for each
   event and reads results from `kaiban-events-completed`. Agents keep their own inbox topics, so
   your topics and schemas stay as they are. Estimate: two to four days with idempotent handlers.
2. **Your system speaks HTTP.** Send work to the gateway with the A2A `message/send` call
   ([README, A2A Protocol](../README.md#a2a-protocol-agent2agent)) from any language. The caller
   gets one result per task. Estimate: one day.
3. **You use an MCP host** (an IDE assistant, a desktop assistant, another agent). Switch on the
   MCP server and the host can list the agents and delegate a task, after the user consents
   ([MCP.md](federation/MCP.md)).
4. **You have a KaibanJS team in one process.** The agent definitions move as they are; each
   becomes a worker ([KAIBANJS_INTEGRATION.md](KAIBANJS_INTEGRATION.md)).
5. **You have your own dashboard.** The board is one consumer of the state stream. Yours can
   subscribe to the same Socket.io events or to the Redis channel
   ([README, Integrating with kaiban-board](../README.md#integrating-with-kaiban-board)).

Before a gateway is reachable from outside your machine, switch on the security settings
([SECURITY_FEATURES.md](security/SECURITY_FEATURES.md), checklist in section 10). They are off by
default so that a local demo needs no setup.

---

## 5. Examples by field

Each blueprint has the same five lines: the problem, what you build, why this runtime fits, where
to start, and what to mind. "New" means a system built from nothing; "Existing" means added to
systems you already run.

### 5.1 Enterprise

**E1. Support surge triage** · Blueprint · Existing

- **Problem.** An outage sends thousands of tickets in an hour. The team cannot read them all, and
  a fixed-size automation falls behind.
- **Build.** The ticket webhook calls the gateway (A2A). N copies of a triage agent look up the
  customer through an MCP database tool, set severity and draft a reply. Drafts above a severity
  threshold wait in the approval column for a support lead.
- **Why here.** Copies of one worker share one queue, so capacity is a replica count
  (arithmetic A in section 3). A crashed copy loses nothing. The lead works from the board.
- **Start from.** global-research (N copies of one role) and entry point 2. Estimate: one week.
- **Mind.** Replies are sent by a tool: make it check the task id so a re-run does not send twice.
  On Kafka the triage topic needs at least as many partitions as copies.

**E2. Invoice and spreadsheet intake before the ERP** · Blueprint · New or Existing

- **Problem.** Supplier invoices arrive as PDF files and inconsistent spreadsheets. Wrong or
  fraudulent rows must not reach the finance system.
- **Build.** Four agents: PDF extractor, spreadsheet analyser, normaliser, financial compliance
  auditor. A person approves the batch before it is loaded. This is the system the book builds in
  one process for the Kanban pattern; here each agent is a worker.
- **Why here.** The slow step (extraction) scales alone. The approval before the load is a board
  column with a recorded decision. A policy rule can block a write that contains a forbidden
  field before the model is called.
- **Start from.** trip-planning (sequence with approval). Estimate: one to two weeks with your
  document formats.
- **Mind.** The load into the ERP must be idempotent.

**E3. Financial audit swarm** · Blueprint · Existing

- **Problem.** Reports must be read, checked against rules and risk-scored, and a suspected
  violation must reach an accountant at once.
- **Build.** Reports arrive on a Kafka topic; a bridge dispatches them. An aggregator fans OCR
  tasks out to many workers; a rules checker and a risk assessor follow. A critical finding moves
  the card to the approval column. Every gate decision goes to the hash-chained audit log.
- **Why here.** Agents are separate processes that share no memory, and each task runs in a
  fresh team, so nothing carries over from one client's documents to the next. The hash chain
  shows afterwards whether a recorded decision was changed. Kafka keeps a replayable history of
  the tasks.
- **Start from.** global-research on Kafka (its `docker-compose.kafka.yml`),
  [GOVERNANCE.md](governance/GOVERNANCE.md).
  Estimate: two to three weeks.
- **Mind.** The governance gate is off until you enable it. The audit log lives in the process
  that holds it; storing it durably is your code today. The built-in personal-data filter looks
  at field names, not values.

**E4. Two companies, two frameworks, one board** · Blueprint · Existing

- **Problem.** After a merger one side runs agents in Python (LangGraph, CrewAI or another
  framework) and the other in TypeScript. Rewriting either takes quarters.
- **Build.** Each side keeps its system. Work crosses over the A2A protocol: the other side's
  orchestrator sends tasks to this gateway and gets the results back, and the work shows on the
  board. To call the other way, give an agent a tool that sends an A2A request to their endpoint
  (that tool is code you write).
- **Why here.** The A2A server is the official SDK at protocol version 0.3 and is tested against
  a real client. Tokens protect the endpoint; input size is capped.
- **Start from.** Entry point 2; the agent card at `/.well-known/agent-card.json`. Estimate: a
  few days for the first shared task.
- **Mind.** `tasks/cancel` stops the caller's wait; the worker runs to its own timeout.

**E5. Claims, contracts and policy documents** · Blueprint · New

- **Problem.** Each claim or contract needs reading, checking against rules and a decision; most
  are routine, a few are sensitive.
- **Build.** One task per document. A reader agent extracts the facts, a checker applies the
  rules, a drafter writes the proposed decision. Routine cases finish; cases above a value or
  risk threshold wait for a named person.
- **Why here.** The human gate, the cost per document on the board and the dead-letter queue for
  documents that cannot be processed are parts of the runtime.
- **Start from.** blog-team (three roles and a gate). Estimate: one to two weeks.
- **Mind.** Text sent to a hosted model leaves your network; use a local model where that is not
  acceptable (G3 below).

### 5.2 Startups and small teams

**S1. Content pipeline** · Runs today · New

- **Problem.** Regular articles or newsletters need research, a draft and an edit, and somebody
  must approve what is published.
- **Build.** Nothing: [blog-team](../examples/blog-team/README.md) is this system. Change the
  topic and the three role descriptions.
- **Why here.** The editor decides on the board (publish, revise, reject); a revision goes back
  to the writer; the run stops at its budget.
- **Mind.** It is a demonstration; add your own publishing step.

**S2. Lead and market research digest** · Blueprint · New

- **Problem.** A small team wants a weekly brief on competitors or prospects from many sources.
- **Build.** Several searcher copies with a web search tool, one writer, one reviewer, a human
  decision. This is global-research with your questions.
- **Why here.** A search that fails or hangs is retried or set aside; the rest of the brief
  continues. The workflow cap bounds what a weekly run can cost.
- **Start from.** global-research. Estimate: one to two days.

**S3. Help desk on your own documentation** · Blueprint on an example that runs today · New

- **Problem.** Customers ask what the documentation already answers; refunds and exceptions need
  a person.
- **Build.** [rag-knowledge-base](https://github.com/andreibesleaga/kaiban-distributed-examples/tree/main/rag-knowledge-base)
  answers from your content today. Add a second agent that classifies the request and sends
  refunds to the approval column.
- **Start from.** rag-knowledge-base plus the gate from trip-planning. Estimate: two to three
  days.
- **Mind.** The retrieval example needs an embeddings key.

### 5.3 Research

**R1. Literature and evidence review** · Blueprint · New

- **Problem.** A review needs many sources searched in parallel, claims checked against the
  sources, and a researcher who accepts or returns the synthesis.
- **Build.** One searcher copy per source or database, a writer, a reviewer whose task is to
  check each claim against its citation, a human decision.
- **Why here.** The fan-out and the join are in the library (`CompletionRouter.waitAll`); run
  logs keep each task's output, tokens and cost.
- **Start from.** global-research. Estimate: two to three days.
- **Mind.** The reviewer is a model too: the human gate is the control, not the reviewer.

**R2. Experiments on the reliability of multi-agent systems** · Runs today · New

- **Problem.** Claims about fault tolerance are easy to make and hard to reproduce.
- **Build.** Use what is here: the chaos flag that crashes searchers, the chaos test suites, and
  the harness in [bench/distributed](../bench/distributed/README.md) with fixed seeds, a stub
  model and recorded results. The broker is an independent variable you set with one environment
  variable.
- **Why here.** The harness, its raw result files and the list of what the numbers do not show
  are published together, so a result can be run again and challenged.

**R3. Comparing models role by role** · Blueprint · New

- **Problem.** Which roles in a team need a large model, and which do as well on a small one?
- **Build.** Run the same workflow with one role's `LLM_MODEL` changed per run. The board and the
  run log record tokens, cost and duration per task.
- **Why here.** A role is a process: changing its model touches no other role and no code.
- **Start from.** Any example. Estimate: one day for the first comparison.
- **Mind.** The runtime measures cost and time, not answer quality; bring your own evaluation.

**R4. Cooperation between laboratories** · Blueprint · Existing

- **Problem.** Two groups want their agents to work together without sharing models, data or a
  code base.
- **Build.** Each group runs its own system and exposes chosen agents through A2A. Tokens and
  input limits protect each side.
- **Start from.** E4 above.

### 5.4 Product engineering and R&D

**D1. From a laptop to a cluster with the same code** · Runs today · New

- **Problem.** Prototypes are rewritten when they must scale.
- **Build.** Start an example on Redis on one machine. Run the same workers on Kafka
  (`./scripts/blog-team.sh start --kafka`, or an example's `docker-compose.kafka.yml`), in
  Kubernetes or with the Helm chart ([deployment guides](deployment/)).
- **Why here.** The agent code does not name the broker. One container image runs as gateway or
  as worker.
- **Mind.** Redis stays in the picture in Kafka mode: the board state and human decisions travel
  over Redis.

**D2. One agent step inside an existing pipeline** · Blueprint · Existing

- **Problem.** A team wants to try an agent on one step of a working pipeline without risking the
  rest.
- **Build.** A bridge sends that step's events to one agent and writes results back to the
  pipeline (entry point 1). Put a human gate after the agent until the results are trusted, then
  remove the gate for routine cases.
- **Why here.** If the agent worker fails, the pipeline's other steps are untouched and the
  failed tasks wait in the dead-letter queue for replay.
- **Estimate.** Two to four days.

**D3. Release notes to announcements** · Runs today · New

- **Build.** [social-media-team](https://github.com/andreibesleaga/kaiban-distributed-examples/tree/main/social-media-team):
  one release text in, four different writers in parallel, one reviewer. If one writer fails the
  others still deliver.

**D4. An assistant that delegates to the fleet** · Blueprint · Existing

- **Problem.** Developers want to hand a long task from their IDE assistant to a team of agents
  and keep working.
- **Build.** Switch on the MCP server. The assistant lists the agents and calls `dispatch_task`;
  the user confirms the call before it runs.
- **Why here.** A host that cannot ask the user for consent is refused, so a remote model cannot
  spend the fleet's budget unseen.
- **Start from.** [MCP.md](federation/MCP.md). Estimate: one day.

### 5.5 Learning and teaching

**L1. A first distributed agent system** · Runs today · New

- **Build.** [resume-creation](https://github.com/andreibesleaga/kaiban-distributed-examples/tree/main/resume-creation):
  five files a student can read in one sitting, then run and watch on the board.

**L2. Laboratory: kill a worker and watch** · Runs today · New

- **Problem.** Fault tolerance stays abstract until students see it.
- **Build.** Start global-research with `--chaos --searchers 6`. Watch searchers crash and their
  tasks be taken over by the others and finish. Then run it on Kafka and compare the recovery
  times with the published ones.
- **Why here.** Crashes and redelivery are visible on the board and in the command-line monitor,
  and the recorded figures give students something to check their run against.

**L3. A classroom swarm on small local models** · Blueprint · New

- **Problem.** A class has no budget for hosted models and a mix of laptops and small boards.
- **Build.** One shared Redis and gateway on one machine. Each student device runs one agent
  against a local model server (for example Ollama) through `OPENAI_BASE_URL`: a larger model on
  a workstation, a small one on a laptop or a Raspberry Pi.
- **Why here.** An agent needs only the shared broker, so every device is a worker and the board
  shows the whole class working as one team.
- **Start from.** Section 9, "Multi-device / edge swarm", of the examples repository's
  [DEPLOYMENT.md](https://github.com/andreibesleaga/kaiban-distributed-examples/blob/main/DEPLOYMENT.md).
  Estimate: half a day to set up.
- **Mind.** Bind Redis to the local network and set a password, as that section explains.

**L4. Theory next to running code** · Runs today

- **Build.** The book *Agentic AI Architectures: Multi-Agent System Patterns with TypeScript*
  ([agenticaiarchitectures.com](https://agenticaiarchitectures.com)) explains the Kanban pattern
  and the distributed actor model that this runtime implements; the
  [actor model notes](architecture/ACTOR_MODEL.md) and the decision records in
  [docs/decisions](decisions/) show why each design choice was made.

### 5.6 Government and public sector

This runtime gives controls that support accountability. It is a library, not a certified
product; what a law or regulation requires of your system is for your own legal review
([COMPLIANCE.md](COMPLIANCE.md)).

**G1. Permit and benefit applications: agents prepare, the officer decides** · Blueprint · New

- **Problem.** Applications wait because checking completeness and drafting the decision takes
  an officer's time; the decision itself must stay with the officer.
- **Build.** One task per application. An intake agent checks completeness, a rules agent
  compares with the published criteria, a drafter writes the proposed decision and its reasons.
  Every application stops in the approval column for the officer.
- **Why here.** The decision is a human action on the board. With the governance gate on, each
  allow or block verdict is in the audit log. The spend is capped in advance, which fits a fixed
  public budget.
- **Start from.** blog-team. Estimate: two to three weeks with one application type.

**G2. Requests for public information** · Blueprint · New

- **Problem.** Requests must be routed, the documents found, and personal data removed before
  release.
- **Build.** A router agent, a retrieval agent over the document store, a redaction agent that
  proposes removals, and a release decision by a named official.
- **Start from.** rag-knowledge-base plus a gate. Estimate: two weeks.
- **Mind.** The proposed redactions are a draft; the release is the human step.

**G3. Inside your own network, on your own models** · Blueprint · New or Existing

- **Problem.** Case data may not leave the organisation's infrastructure.
- **Build.** Redis or Kafka, the gateway and the workers run in your network; each agent points
  at a model server you host (`OPENAI_BASE_URL`). Switch on channel signing, tokens and TLS.
- **Why here.** The library is Apache-2.0 and needs no outside service besides the model
  endpoint you choose.
- **Mind.** The full application, board and examples are GPL-3.0; the published library is
  Apache-2.0 ([LICENSING.md](../LICENSING.md)).

**G4. Agencies that cooperate and stay separate** · Blueprint · Existing

- **Build.** As E4: each agency keeps its own system, data and models; chosen agents are
  reachable over A2A with tokens.

### 5.7 Open-source projects

**O1. A triage desk for maintainers** · Blueprint · New

- **Problem.** Issues pile up; most need a label, a duplicate check and a first answer.
- **Build.** A webhook sends each new issue to the gateway. One agent labels, one searches for
  duplicates, one drafts a reply. A maintainer approves or edits on the board before anything is
  posted.
- **Why here.** Nothing is posted without a maintainer. The default caps bound what one issue
  can cost a volunteer project. Local models work too.
- **Start from.** blog-team and entry point 2. Estimate: three to five days.

**O2. Release announcements** · Runs today

- **Build.** D3 above.

**O3. Ways to contribute** · Existing

- **Build.** Agents in any language can join through A2A. A third message broker can be added
  behind the driver interface; the AMQP driver is a declared, unimplemented extension point
  ([AMQP.md](messaging/AMQP.md)). New examples belong in the
  [examples repository](https://github.com/andreibesleaga/kaiban-distributed-examples).

### 5.8 For good: planet, health, people

These blueprints draw on the author's public work in early warning, telecom network interfaces,
medical imaging and sustainability data. In all of them the agents prepare and a responsible
person decides.

**P1. An early-warning bulletin desk** · Blueprint · Existing

- **Problem.** Hazard alerts arrive faster than a duty officer can turn them into clear local
  bulletins in several languages.
- **Build.** A bridge reads the alert feed (for example alerts in the Common Alerting Protocol).
  Agents draft the bulletin per region and language and check it against the source alert. The
  duty officer releases each bulletin from the board. Nothing is sent automatically.
- **Why here.** A surge of alerts is a queue and a replica count. A failed draft is retried
  without blocking the others. The release is a recorded human decision.
- **Start from.** global-research and entry point 1. Background:
  [mobile-mesh-ews](https://github.com/andreibesleaga/mobile-mesh-ews). Estimate: two to three
  weeks for a pilot.
- **Mind.** A pilot beside the existing warning chain, never in place of it.

**P2. Collecting and checking sustainability data** · Blueprint · New

- **Problem.** A sustainability report needs figures from many suppliers and sites, in different
  formats, checked for consistency.
- **Build.** One collector copy per source, a normaliser, a checker that flags gaps and
  contradictions, and a sign-off by the person responsible for the report.
- **Start from.** global-research. Background: the Internet-Draft for a
  [sustainability data well-known address](https://github.com/andreibesleaga/rfc-sustainability-wellknown).
  Estimate: two weeks.

**P3. Running with less energy** · Blueprint · New or Existing

- **Build.** Give each role the smallest model that does its job (arithmetic C), run small models
  on hardware you already have (L3), lower the replica count when the queues are empty, and keep
  the default caps.
- **Mind.** The runtime reports tokens, cost and duration. It has no energy or carbon figure; that
  is on the roadmap.

**H1. A review queue for imaging follow-up, for research and education** · Blueprint · New

- **Problem.** Comparing a series of images over time is slow preparatory work.
- **Build.** One task per series: an agent prepares the comparison notes, a second checks them
  against the measurements, and a clinician accepts or returns every case on the board.
- **Why here.** Each case is handled in isolated processes; every decision is a human one and is
  recorded; a local model keeps the data inside the institution.
- **Background.** [AgenticMedicalImagingHelper](https://github.com/andreibesleaga/AgenticMedicalImagingHelper)
  (research and education only, not a medical device). The same restriction applies to anything
  built from this blueprint.

**H2. A public-health literature watch** · Blueprint · New

- **Build.** R1 with health sources: searchers per database, a reviewer that checks citations, a
  human editor. Estimate: two to three days.

**N1. A helpline and case intake for a non-profit** · Blueprint · New

- **Problem.** Messages arrive in several languages; volunteers are few; the budget is small.
- **Build.** A classifier, a translator and a reply drafter; urgent cases go straight to the
  approval column; a volunteer approves every reply.
- **Why here.** The caps bound what one case can cost; small or local models keep it low; the
  board is usable by volunteers who are not engineers.
- **Start from.** blog-team. Estimate: one week.

**N2. Coordination in an emergency** · Blueprint · Existing

- **Problem.** Needs and offers of help arrive from many channels and must be matched quickly.
- **Build.** Intake agents per channel, a matcher, and coordinators who confirm each match on a
  shared board. Workers can run on devices at the site against one shared broker.
- **Background.** [camara-emergency-demo](https://github.com/andreibesleaga/camara-emergency-demo)
  (telecom network interfaces in an emergency scenario). This blueprint is a direction, not a
  tested field system.

### 5.9 Other fields

**T1. Network alarm triage in telecom** · Blueprint · Existing

- **Build.** Alarms already flow on Kafka. A bridge dispatches them; agents correlate alarms,
  look up the affected service through MCP tools and draft the action; the operations engineer
  approves.
- **Why here.** It uses the backbone the operator already runs and scales with the alarm rate.

**T2. Maintenance notes from machine events** · Blueprint · Existing

- **Build.** Sensor events reach agents through a bridge; an agent drafts a diagnosis and a work
  order; a technician approves. Sensor-scale deployments are a direction this design points to,
  not something shipped or tested here.

**T3. A newsroom desk** · Blueprint · New

- **Build.** blog-team with a fact-checking agent before the editor and the editor's decision on
  the board.

---

## 6. Limits, and when to choose something else

Stated here so that a pilot is planned around them. Details are in
[FEATURES.md](FEATURES.md), "Delivery guarantees and limits".

- **At-least-once delivery.** After a worker crash the task runs again. Workers do not remove
  duplicates. A tool that pays, sends or writes must be idempotent or check the task id.
- **One active orchestrator per workflow.** It saves a checkpoint and resumes after a restart; it
  is not highly available.
- **Redis is always needed,** also with Kafka as the task broker. On Kafka, copies of one worker
  share the load only up to the number of partitions of its task topic.
- **Security, governance and the stop switch are opt-in.** Spend caps are the exception: on by
  default. A fleet-wide cost limiter exists in the library and is not wired into the stock
  worker. The audit log is kept in the process that holds it; a durable, signed store is on the
  roadmap.
- **A runtime, not a product.** There is no hosted service and no ready-made industry workflow.
  You operate a small distributed system: a broker, a gateway, an orchestrator and the workers.
- **One maintainer, no independent production record yet.** Start with a contained pilot.

Choose something else when:

- one process on one machine does the job: use [KaibanJS](https://github.com/kaiban-ai/KaibanJS)
  or another single-process framework;
- every step must run exactly once and survive any failure: use a durable-execution engine such
  as [Temporal](https://temporal.io/) or [Restate](https://restate.dev/);
- your team works in Python: [Dapr Agents](https://github.com/dapr/dapr-agents) runs agents as
  services on a durable workflow engine;
- you want a managed cloud service with nothing to operate.

---

## 7. Neighbouring projects

Checked on 5 December 2026 against each project's own repository. This is a map of neighbours,
not a ranking, and it will age.

| Project | Language, licence | Nearest to kaiban-distributed in | What it does that kaiban-distributed does not |
|---|---|---|---|
| [KaibanJS](https://github.com/kaiban-ai/KaibanJS) | TypeScript, MIT | The agent model and the Kanban board (in one process) | The framework this runtime builds on; simpler for one machine |
| [Dapr Agents](https://github.com/dapr/dapr-agents) | Python, Apache-2.0 | Agents as separate services; the message broker is chosen by configuration | Durable workflow engine; part of the Dapr ecosystem |
| [Calfkit](https://github.com/calf-ai/calfkit-sdk) | Python, Apache-2.0 | Each agent an independent service on a Kafka-compatible mesh | Agents discover each other at run time |
| [Open Multi-Agent](https://github.com/open-multi-agent/open-multi-agent) | TypeScript, MIT | Human approval gates and run records in a self-hosted TypeScript runtime | Offline run viewer, plan replay |
| [Mastra](https://github.com/mastra-ai/mastra) | TypeScript | Workflows with suspend and resume for human input; MCP servers | Built-in evaluations, memory, a development studio |
| [LangGraph.js](https://github.com/langchain-ai/langgraphjs) | TypeScript, MIT | Human-in-the-loop and persistence in a graph | Durable execution, a large ecosystem, a managed platform |
| [Cloudflare Agents](https://github.com/cloudflare/agents) | TypeScript, MIT | One stateful unit per agent; MCP with elicitation | Runs on Cloudflare's network; idle agents cost nothing |
| [Temporal](https://temporal.io/), [Restate](https://restate.dev/) | Several | Surviving crashes in long workflows | Durable execution with stronger guarantees |

Two earlier projects in this space are archived: Microsoft AutoGen and LlamaIndex llama_deploy
(both repositories read-only on the date above).

What the comparison supports, and no more: on that date no other open-source project was found
that combines the four groups of [section 2](#2-what-is-different), and no other open-source
TypeScript or JavaScript runtime was found that runs each agent as a separate process on a
broker. It does not support "the first distributed agent runtime", "the only one on Kafka" or any
claim about durable execution or high availability. If you know a project that belongs in this
table, please open an issue.

---

## 8. Where to read next

- Run something: [README, Quick start](../README.md#quick-start-full-demo), [EXAMPLES.md](../EXAMPLES.md),
  the [examples repository](https://github.com/andreibesleaga/kaiban-distributed-examples).
- Every feature and its limit: [FEATURES.md](FEATURES.md).
- Deploy: [deployment guides](deployment/). Secure: [SECURITY_FEATURES.md](security/SECURITY_FEATURES.md).
- Cost controls: [ECONOMICS.md](economics/ECONOMICS.md). Policy and audit: [GOVERNANCE.md](governance/GOVERNANCE.md).
- The author's articles: [Actor-Model Agentic Workflow System](https://medium.com/towards-artificial-intelligence/kaiban-distributed-a-scaling-actor-model-agentic-workflow-system-8b5288e7bc17)
  (March 2026), [Distributed Multi-Agent Systems with Node.js](https://andreibesleaga.substack.com/p/distributed-multi-agent-systems-with)
  (April 2026) and [Kaiban Distributed, Evaluation](https://pub.towardsai.net/kaiban-distributed-evaluation-06a1420753f5)
  (July 2026). The first two describe version 1; where they differ from this page, this page and
  the code are current.
