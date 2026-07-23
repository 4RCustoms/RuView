# OpenClaw presence plugin

[`openclaw-ruview-presence`](https://github.com/DevvGwardo/openclaw-ruview-presence) is a third-party OpenClaw agent-runtime plugin that polls RuView's sensing REST API to gate agent behavior on physical presence: agents run normally while someone is in frame, queue non-urgent messages while the room is empty, and deliver a digest of what queued up once the person returns. It talks to `wifi-densepose-sensing-server`, not to this repo's Rust crates directly, so there is nothing to build here for the integration itself — this page documents the contract and how to try it.

## What it expects from RuView

The plugin's `before_prompt_build` hook polls two endpoints on `config.ruviewUrl` (default `http://localhost:3000`), both served by `wifi-densepose-sensing-server` (see `v2/crates/wifi-densepose-sensing-server/src/main.rs`):

| Endpoint | Used for |
|---|---|
| `GET /health/live` | startup liveness check |
| `GET /api/v1/pose/current` | per-poll presence: `persons[]` with `confidence`/`zone`, filtered against `confidenceThreshold` |
| `GET /api/v1/pose/zones/summary` | optional, only when `enableZoneAwareness: true` |

State machine: `present` → (N consecutive empty polls, `debounceCount`) → `away` → (a person clears the threshold again) → `returned`, which flushes the queued-event digest back into the agent's context via `prependContext`, then settles back to `present`.

## Running it for real

```bash
# 1. RuView sensing server (simulation mode by default — no CSI hardware required)
docker run -d -p 3000:3000 --name ruview ruvnet/wifi-densepose:latest
curl -s http://localhost:3000/health/live   # {"status":"alive",...}

# 2. Install the plugin into an OpenClaw runtime
git clone https://github.com/DevvGwardo/openclaw-ruview-presence.git
openclaw plugins install ./openclaw-ruview-presence
cp -r openclaw-ruview-presence/skills/ruview-presence ~/.openclaw/skills/ruview-presence
```

Then point `ruviewUrl` in `openclaw.json` at the server from step 1. See the plugin's own README for the full config schema (`pollIntervalMs`, `confidenceThreshold`, `debounceCount`, `enableDigest`, `enableZoneAwareness`).

## Try the state machine without OpenClaw or Docker

[`openclaw-ruview-presence-demo.html`](./openclaw-ruview-presence-demo.html) is a self-contained, phone-friendly page that ports the plugin's `index.ts` logic (config resolution, threshold filtering, debounce counter, digest builder) 1:1 into client-side JS. Open the file directly in any browser — toggle simulated presence, queue events while "away," and step or auto-run the heartbeat to watch `present → away → returned` and the generated digest, with no server or OpenClaw install needed. It's a logic simulator for testing the plugin's behavior, not a substitute for the real Docker + OpenClaw setup above.
