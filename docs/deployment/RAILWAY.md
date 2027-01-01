# Railway Deployment Guide

> Deploy the full kaiban-distributed blog team pipeline to Railway.app — four services (gateway + researcher + writer + editor) + managed Redis.

---

## Overview

Railway.app runs each Node.js service as a separate Docker container. All services share the same GitHub repository but start with different commands. Redis is provided as a Railway plugin.

```
Railway Project
├── Service: gateway     → port 3000 (public, HTTP + Socket.io)
├── Service: researcher  → internal (BullMQ worker)
├── Service: writer      → internal (BullMQ worker)
├── Service: editor      → internal (BullMQ worker)
└── Plugin:  Redis       → internal (shared by all services)
```

---

## Prerequisites

1. [Railway account](https://railway.app) (free tier works for testing)
2. Railway CLI: `npm install -g @railway/cli` and `railway login`
3. GitHub repository with this codebase pushed to `main`
4. OpenAI API key

---

## Step 1 — Create Railway Project

```bash
# In the repo root
railway init

# Or via Railway dashboard:
# 1. Go to https://railway.app/dashboard
# 2. Click "New Project" → "Deploy from GitHub repo"
# 3. Select your kaiban-distributed repository
```

---

## Step 2 — Add Redis Plugin

In the Railway dashboard for your project:

1. Click **"+ New"** → **"Database"** → **"Add Redis"**
2. Railway provisions a managed Redis instance
3. The Redis service exposes a `REDIS_URL` variable. Other services do not get it by themselves: add `REDIS_URL=${{Redis.REDIS_URL}}` to each service (or to the project's shared variables), as the tables below show
   - Format: `redis://default:{password}@{host}:{port}`

Verify via Railway CLI (do not paste the output anywhere: it contains the password):
```bash
railway variables | grep REDIS_URL
```

---

## Step 3 — Deploy the Gateway Service

The gateway is the main public-facing service. It handles HTTP requests and Socket.io connections.

**Via Railway CLI:**
```bash
railway up --service gateway
```

**Via dashboard:**
1. Go to your project → select the GitHub service
2. In **Settings → Start Command**, set:
   ```
   node dist/src/main/index.js
   ```
3. Leave **Build Command** empty: Railway builds the image from the repository's `Dockerfile` (see Step 5) and ignores build commands.
4. Set the **Port** to `3000` in **Settings → Networking**

**Environment variables for gateway service:**
```
AGENT_IDS=researcher,writer,editor
MESSAGING_DRIVER=bullmq
PORT=3000
SERVICE_NAME=kaiban-gateway
SOCKET_CORS_ORIGINS=https://<your-viewer-url>   # Required when NODE_ENV=production (the gateway then refuses wildcard CORS and needs the three signing secrets); without NODE_ENV=production it allows *
REDIS_URL=${{Redis.REDIS_URL}}
TRUST_PROXY=true                                # Railway sits behind a proxy: without it every client shares one address and the 100/min limit
# Emergency STOP ALL (optional, see the README): CONTROL_PLANE_ENABLED=true on EVERY service, BOARD_JWT_SECRET and
# CHANNEL_SIGNING_SECRET (32+ bytes each) on the gateway; the workers need CHANNEL_SIGNING_SECRET too.
# OTEL_EXPORTER_OTLP_ENDPOINT=https://your-otel-endpoint (optional)
```

---

## Step 4 — Deploy Worker Services

Each agent worker runs as a separate Railway service using the **same Docker image** but a different start command.

### 4a. Researcher Service (Ava)

In Railway dashboard → **+ New Service** → **"GitHub Repo"** (same repo):

| Setting | Value |
|---------|-------|
| Name | `researcher` |
| Start Command | `node dist/examples/blog-team/researcher-node.js` |
| Build Command | _(none: the Dockerfile builder builds the image)_ |
| Root Directory | `/` (repo root) |
| Public Networking | Disabled (internal only) |

**Environment variables:**
```
REDIS_URL=${{Redis.REDIS_URL}}    # Auto-filled by Railway
OPENAI_API_KEY=sk-...             # Your API key
```

### 4b. Writer Service (Kai)

| Setting | Value |
|---------|-------|
| Name | `writer` |
| Start Command | `node dist/examples/blog-team/writer-node.js` |
| Environment variables | Same as researcher |

### 4c. Editor Service (Morgan)

| Setting | Value |
|---------|-------|
| Name | `editor` |
| Start Command | `node dist/examples/blog-team/editor-node.js` |
| Environment variables | Same as researcher |

---

## Step 5 — Railway Configuration File

Railway stopped reading `railway.toml` and `railway.json` on 2027-01-01, and new services
could not use them before that date either
([Config as Code](https://docs.railway.com/config-as-code)). Do not create such a file.
Set these in each service's **Settings** in the dashboard:

| Setting | gateway | researcher, writer, editor |
|---------|---------|----------------------------|
| Builder | nothing to set: Railway builds the `Dockerfile` at the repository root | same |
| Custom Start Command | see the table below | see the table below |
| Healthcheck Path | `/health` | blank |
| Healthcheck Timeout | `100` seconds | not used |
| Restart Policy | On Failure, at most 10 restarts | same |
| Watch Paths | none | none |

> **Note:** only the gateway service has an HTTP server, so leave the Healthcheck Path
> **blank** for the worker services.

Railway's replacement for the file is
[Infrastructure as Code](https://docs.railway.com/infrastructure-as-code) (`.railway/railway.ts`),
which describes a whole project. This guide does not need it.

**Per-service overrides** — create one Railway **service per process**, each
pointing at this repo, and set each service's **Custom Start Command** (Settings → Deploy).
Suggested start commands:

| Service | Custom Start Command |
|---------|----------------------|
| gateway | `node dist/src/main/index.js` (set `AGENT_IDS=researcher,writer,editor`, healthcheck `/health`) |
| researcher | `node dist/examples/blog-team/researcher-node.js` |
| writer | `node dist/examples/blog-team/writer-node.js` |
| editor | `node dist/examples/blog-team/editor-node.js` |

All services share the same `REDIS_URL` and LLM key environment variables.

---

## Step 6 — Environment Variables Reference

Set these in Railway **Project → Variables** (shared across all services) or per-service. Production, tuning and STOP ALL variables are listed in the README, Configuration Reference:

### Shared Variables (set at project level)

| Variable | Value | Notes |
|----------|-------|-------|
| `OPENAI_API_KEY` | `sk-...` | Required for real agent execution |
| `OPENROUTER_API_KEY` | `sk-or-v1-...` | Optional: OpenRouter alternative LLM access |
| `OPENAI_BASE_URL` | `https://openrouter.ai/api/v1` | Optional: override base URL for OpenRouter/local LLMs |
| `MESSAGING_DRIVER` | `bullmq` | Use `bullmq` for Railway (Redis available) |
| `LLM_MODEL` | `gpt-4o-mini` | LLM model name (default: `gpt-4o-mini`) |
| `SERVICE_NAME` | `kaiban-distributed` | Used in telemetry |

### Auto-Provisioned (Railway sets these)

| Variable | Source | Notes |
|----------|--------|-------|
| `REDIS_URL` | Redis plugin | Set automatically when Redis plugin is added |
| `RAILWAY_ENVIRONMENT` | Railway | `production`, `staging`, `development` |
| `RAILWAY_PUBLIC_DOMAIN` | Railway | Your app's public URL |

### Gateway-Only Variables

| Variable | Value | Notes |
|----------|-------|-------|
| `AGENT_IDS` | `researcher,writer,editor` | The agent ids the workers run; the gateway runs no agents, but its agent card advertises one skill per id |
| `PORT` | `3000` | Gateway HTTP port |
| `SOCKET_CORS_ORIGINS` | `https://<viewer-url>` | **Required with `NODE_ENV=production`** (set it, together with the three signing secrets); without it the gateway silently allows `*`. Set this to your viewer URL |

### Worker-Only Variables

| Variable | Value | Notes |
|----------|-------|-------|
| `AGENT_IDS` | _(not required for workers using example scripts)_ | Worker scripts use hardcoded agent IDs |
| `REDIS_URL` | `${{Redis.REDIS_URL}}` | **Required** — workers connect to Redis/BullMQ for tasks |
| `OPENAI_API_KEY` / `OPENROUTER_API_KEY` | `sk-...` / `sk-or-v1-...` | **Required** for real agent execution (one LLM key) |

### Optional Observability

| Variable | Value | Notes |
|----------|-------|-------|
| `OTEL_EXPORTER_OTLP_ENDPOINT` | `https://api.honeycomb.io` | Any OTLP/HTTP base URL (traces go to `/v1/traces`, metrics to `/v1/metrics`) |

---

## Step 7 — Expose the Gateway

In Railway dashboard → Gateway service → **Networking → Generate Domain**:

```
https://kaiban-gateway-production-xxxx.up.railway.app
```

This is your public `GATEWAY_URL`. The Socket.io endpoint is the same URL.

---

## Step 8 — Run the Orchestrator Against Railway

```bash
# Set your Railway gateway URL
export GATEWAY_URL=https://kaiban-gateway-production-xxxx.up.railway.app
export TOPIC="The Future of AI Agents"

npx ts-node examples/blog-team/orchestrator.ts
```

---

## Step 9 — View the Live Board

Open the board viewer with the Railway gateway URL:

```
file:///path/to/examples/blog-team/viewer/board.html?gateway=https://kaiban-gateway-production-xxxx.up.railway.app
```

Or host the `board.html` file on any static hosting (Netlify, Vercel, Railway static) and pass `?gateway=YOUR_URL`.

---

## Step 10 — Scale Workers

Railway makes it easy to scale workers horizontally:

In the dashboard: **Writer service → Settings → Instances → 3**.

All writer instances share the same `kaiban-agents-writer` BullMQ queue — BullMQ automatically distributes tasks across available workers.

---

## Dockerfile for Railway

Railway uses our existing multi-stage `Dockerfile` at the repo root — see
[`../../Dockerfile`](../../Dockerfile). Do not duplicate it here; the repo-root Dockerfile
is the single source of truth.

> **Note:** The repo-root Dockerfile already copies `examples/` in the builder stage, so
> `dist/examples/blog-team/researcher-node.js` etc. are available for worker services. The
> build output lands under `dist/src/` (for `src/`) and `dist/examples/` (for `examples/`).
> Its default `CMD` is the gateway (`node dist/src/main/index.js`); worker services override
> the start command (see Step 4).

---

## Complete `railway.toml`

Railway no longer reads this file; use the settings in Step 5. [`examples/blog-team/infra/railway/railway.toml`](../../examples/blog-team/infra/railway/railway.toml) stays as a record of the values.

---

## Deployment Architecture on Railway

```
Railway Project: kaiban-distributed
│
├── 🔴 Redis Plugin (managed)
│   └── REDIS_URL → referenced by every service as ${{Redis.REDIS_URL}}
│
├── 🌐 gateway (public, port 3000)
│   ├── HTTP: /health, /ready, /startup, /.well-known/agent-card.json, /a2a/rpc
│   ├── WebSocket: Socket.io (state:update events)
│   └── CMD: node dist/src/main/index.js
│
├── 🤖 researcher (internal, Ava)
│   ├── Subscribes: kaiban-agents-researcher (BullMQ)
│   └── CMD: node dist/examples/blog-team/researcher-node.js
│
├── ✍️  writer (internal, Kai)
│   ├── Subscribes: kaiban-agents-writer (BullMQ)
│   └── CMD: node dist/examples/blog-team/writer-node.js
│
└── 📝 editor (internal, Morgan)
    ├── Subscribes: kaiban-agents-editor (BullMQ)
    └── CMD: node dist/examples/blog-team/editor-node.js
```

---

## Cost

Railway bills by usage and the plans change, so this guide gives no price. See [railway.com/pricing](https://railway.com/pricing) and estimate from the five services above (gateway, three workers, Redis).

---

## Troubleshooting

### Service keeps restarting

```bash
railway logs --service researcher
```

Common causes:
- `REDIS_URL` not set → add Redis plugin and reference `${{Redis.REDIS_URL}}`
- `OPENAI_API_KEY` missing → add to project variables
- `AGENT_IDS` not set for gateway → add `AGENT_IDS=researcher,writer,editor` (the worker agent ids)

### Socket.io connection fails from browser

Railway domains use HTTPS. Ensure your Socket.io client uses `wss://` (automatic when using `https://` URL):

```javascript
const socket = io('https://kaiban-gateway-production-xxxx.up.railway.app', {
  transports: ['websocket', 'polling'],
});
```

The `board.html` viewer handles this automatically.

### Workers not picking up tasks

1. Verify Redis plugin is running: `railway status`
2. Check that queue names match exactly (`kaiban-agents-researcher`, no colons)
3. Verify `REDIS_URL` is the same for gateway and all workers (each service references `${{Redis.REDIS_URL}}`)

---

## Quick Deploy Checklist

- [ ] Repository pushed to GitHub
- [ ] Railway project created (`railway init`)
- [ ] Redis plugin added
- [ ] Gateway service deployed (port 3000, `/health` returns 200)
- [ ] `OPENAI_API_KEY` set in Railway project variables
- [ ] Researcher service deployed
- [ ] Writer service deployed
- [ ] Editor service deployed
- [ ] Public domain generated for gateway
- [ ] Live board opens with `● LIVE` status
- [ ] Orchestrator run against Railway URL succeeds end-to-end
