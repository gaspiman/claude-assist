<!-- GSD:project-start source:PROJECT.md -->
## Project

**claude-assist**

A hands-free, voice-driven conversational assistant that lets you control the Claude Code CLI on your projects without touching the keyboard. You speak instructions; the assistant turns them into clear prompts, drives a real `claude` terminal session, watches everything Claude does, and narrates faithful spoken summaries of the reasoning, progress, and decisions back into your ear. A glanceable phone/tablet web view accompanies the voice loop. It is built for a developer who wants to steer Claude while away from the desk.

**Core Value:** **Faithful progress in my ear** — at any moment I know what Claude is doing, what it decided, and why, accurately summarized by voice, without ever reading the terminal myself.

### Constraints

- **Tech stack**: Live conversation must use `gemini-3.1-flash-live-preview`; processing/summarization must use `gemini-3.5-flash`.
- **Control mechanism**: Must drive the real `claude` CLI through a PTY — not the Agent SDK, not a reimplementation.
- **Interaction**: Hands-free first — always-listening voice with natural turn-taking; the user is away from the keyboard.
- **Surface**: Voice loop plus a phone/tablet web view; assistant + Claude execute on the dev machine, client connects remotely.
- **Safety**: Confirmations are never auto-approved in v1; the user is always asked by voice before risky actions proceed.
<!-- GSD:project-end -->

<!-- GSD:stack-start source:research/STACK.md -->
## Technology Stack

## TL;DR Recommendation
- **Backend/orchestrator: Node.js + TypeScript.** It is the only runtime where the three hard-constraint pieces are all first-class: `node-pty` is the de-facto PTY library (Claude Code's own ecosystem is Node), `@google/genai` is the official JS Gemini SDK with full Live API support, and the same language drives the web client. Python is a viable alternative for the Gemini side only, but its PTY story (`ptyprocess`) and the language split with the web client make it the worse choice here.
- **Transport (phone ↔ dev machine): WebRTC via LiveKit**, not raw WebSocket. Always-listening duplex audio over cellular/Wi-Fi needs built-in echo cancellation (for barge-in), jitter buffering, packet-loss tolerance, and NAT traversal — all of which WebRTC gives for free and raw WebSocket does not.
- **Gemini ↔ Claude bridge runs server-side**, so the browser only speaks WebRTC to your server; your server speaks WebSocket (via `@google/genai`) to Gemini Live. Browser never touches the Gemini key.
## Recommended Stack
### Core Technologies
| Technology | Version | Purpose | Why Recommended |
|------------|---------|---------|-----------------|
| Node.js | 22 LTS (or 24) | Orchestrator runtime owning the PTY + Gemini + transport bridge | Only runtime where PTY, Gemini Live SDK, and web tooling are all first-class and share one language. `node-pty` and the Claude CLI ecosystem are native to Node. |
| TypeScript | 6.0.x | Language for the entire backend + shared types | Strong typing for the state machine (idle/working/confirmation), message protocols, and Gemini event handling. Shared types across server and web client. |
| `@google/genai` | 2.7.x | Official Google Gen AI JS SDK — Gemini Live (`ai.live.connect()`) **and** `gemini-3.5-flash` text calls | Single SDK covers BOTH hard-constraint models. Live API support is built in via `ai.live.connect()` with `onopen/onmessage/onerror/onclose` callbacks over WebSocket. Versioned + actively maintained (Context7 `/googleapis/js-genai`). |
| `node-pty` | 1.1.x | Spawn the real `claude` CLI in a pseudo-terminal; send keystrokes; read live ANSI output | The standard Node PTY library (Microsoft, used by VS Code). Gives a real TTY so Claude renders its full interactive TUI, colors, and confirmation prompts — which `child_process.spawn` does not. Satisfies the "drive real CLI via PTY" constraint directly. |
| LiveKit (self-hosted or Cloud) + `livekit-server-sdk` | server-sdk 2.15.x | WebRTC transport for low-latency duplex audio between phone/tablet and the dev machine | WebRTC is purpose-built for realtime media: built-in AEC/AGC/noise-suppression (critical for always-on barge-in), Opus + adaptive bitrate, jitter buffer, UDP packet-loss tolerance, and NAT traversal. LiveKit is the standard managed WebRTC SFU and has a first-class Gemini Live integration path. |
| Vite | 8.0.x | Build tool / dev server for the web client | Fast HMR, first-class TS, the default for modern SPA/PWA builds. |
| React | 19.2.x | Web client UI for the glanceable progress/transcript view | Mature mobile-web story, huge ecosystem, `@livekit/components-react` provides ready-made room/audio hooks. A glanceable read-mostly view is squarely in React's wheelhouse. |
### Supporting Libraries
| Library | Version | Purpose | When to Use |
|---------|---------|---------|-------------|
| `@xterm/headless` | 6.0.x | Server-side terminal emulator: feed it raw PTY bytes, get a parsed, stable screen buffer | Use this to interpret Claude's TUI. Rather than regexing raw ANSI, run the PTY stream through a headless terminal and read the rendered cell grid to detect idle/working/confirmation states reliably across redraws and cursor moves. **Strongly recommended** over hand-rolled ANSI parsing. |
| `strip-ansi` | 7.2.x | Strip ANSI escape codes from text destined for summarization | When passing terminal text to `gemini-3.5-flash` for summarization, strip control sequences first so the model sees clean prose. |
| `ansi-regex` | 6.2.x | Regex source for ANSI sequences (dependency of strip-ansi; occasionally used directly) | Only if you need custom ANSI handling beyond `strip-ansi`. |
| `livekit-client` | 2.19.x | Browser-side WebRTC client (mic capture, playback, room join) | In the web client to connect to the LiveKit room, publish mic track, subscribe to agent audio. Handles getUserMedia + AEC + playback for you. |
| `@livekit/components-react` | 2.9.x | React hooks/components for LiveKit rooms, audio, connection state | Glue between React UI and the LiveKit room (connection indicators, audio elements, track state). |
| `@livekit/rtc-node` | 0.13.x | Server-side Node WebRTC participant — lets your orchestrator join the LiveKit room as a bot and stream audio to/from Gemini | The bridge: your Node process joins the room, receives the user's audio frames, forwards them to Gemini Live, and publishes Gemini's audio back. |
| `livekit-server-sdk` | 2.15.x | Mint LiveKit access tokens, manage rooms server-side | Token generation and room admin from your Node backend. |
| `fastify` | 5.8.x | HTTP API + control-plane endpoints (token issuance, project/session switching, health) | Lightweight, fast, TS-friendly server for the non-audio control plane (REST/WebSocket for transcript/progress events not carried over the media path). |
| `zod` | 4.4.x | Runtime validation of message protocols + Gemini structured outputs | Validate the structured JSON you ask `gemini-3.5-flash` to emit for decision/confirmation extraction. |
| `pino` | 10.3.x | Structured logging | Trace the audio/CLI/Gemini pipeline; correlate turns, PTY states, and confirmation events. |
### Development Tools
| Tool | Purpose | Notes |
|------|---------|-------|
| `tsx` | 4.22.x | Run/reload TypeScript directly in dev | Fast iteration on the orchestrator without a separate build step. |
| LiveKit Cloud (or self-hosted `livekit-server`) | WebRTC SFU + TURN | Self-hosting needs a TURN server for cellular NAT traversal; LiveKit Cloud bundles TURN. For a single-developer tool, Cloud's free tier is the lowest-friction start. |
| PWA manifest + service worker | Make the web client installable / full-screen on phone | A glanceable, always-on mobile surface benefits from PWA install (no app store, satisfies "web app for v1" constraint). |
## Installation
# Orchestrator (backend) core
# Web client core
# Dev dependencies
## Architecture-Defining Choices (the questions asked)
### 1. Backend runtime: Node/TypeScript vs Python → **Node/TypeScript**
- **PTY:** `node-pty` (1.1.x, Microsoft, powers VS Code's terminal) is more battle-tested for driving interactive TUIs than Python's stdlib `pty` or `ptyprocess`/`pexpect`. Claude Code itself is a Node program; staying in-ecosystem avoids surprises.
- **Gemini Live:** `@google/genai` has full Live support (`ai.live.connect()`), at parity with the Python SDK for this use case.
- **Web audio + one language:** Browser audio is JS regardless; choosing Node means one language and shared TypeScript types end-to-end.
- **When Python would win:** if you needed heavy audio DSP, ML preprocessing, or the richer `livekit-agents` Python plugin ecosystem. Not the case here — the heavy lifting is delegated to Gemini.
### 2. PTY + terminal parsing → **`node-pty` + `@xterm/headless`**
- Spawn `claude` with `pty.spawn('claude', args, { name: 'xterm-256color', cols, rows, cwd, env })`.
- Pipe `onData` bytes into a `@xterm/headless` Terminal instance and read the rendered buffer to classify state (idle prompt vs streaming output vs a confirmation menu). This is far more robust than regexing raw escape sequences, because the TUI repaints, moves the cursor, and uses alt-screen buffers.
- Detect confirmation prompts by matching on the rendered screen (e.g. the permission menu's stable text), not on byte patterns.
### 3. Gemini Live client + `gemini-3.5-flash` text → **`@google/genai` for both**
- Live conversational layer: `ai.live.connect({ model: 'gemini-3.1-flash-live-preview', config: {...}, callbacks })`. Input audio = raw 16-bit PCM **16 kHz** little-endian (`audio/pcm;rate=16000`); model output audio = **24 kHz** PCM. Turn-taking via server-side automatic VAD (tune `silenceDurationMs` ~500–800ms) or manual `activityStart/activityEnd`.
- Information processing: `ai.models.generateContent({ model: 'gemini-3.5-flash', ... })` for summarization, prompt synthesis, and decision/confirmation extraction — pair with `zod`-validated structured output.
- One SDK, one auth path, satisfies both hard-constraint models.
### 4. Phone ↔ dev machine transport → **WebRTC (LiveKit)**, not raw WebSocket
- Always-listening means simultaneous mic-capture **and** TTS playback. Without acoustic echo cancellation the assistant hears itself; barge-in becomes impossible. Browser AEC only cancels audio the browser plays through known WebRTC/Web-Audio paths — **a raw-WebSocket audio stream is invisible to the browser AEC and will echo.** WebRTC's media pipeline gives AEC/AGC/noise-suppression for free.
- Cellular/Wi-Fi roaming needs jitter buffering, Opus adaptive bitrate, UDP loss tolerance, and NAT traversal (TURN). WebRTC has all of this; WebSocket (TCP) suffers head-of-line blocking and stalls on loss.
- LiveKit provides the SFU + TURN, browser client (`livekit-client`), React bindings, a Node server participant (`@livekit/rtc-node`), and a documented Gemini Live integration. The orchestrator joins the room as a bot, bridges room audio ↔ Gemini Live, and drives the PTY.
### 5. Web client framework → **React + Vite, shipped as a PWA**
- Read-mostly glanceable transcript/progress + connection state. `@livekit/components-react` removes most WebRTC plumbing. PWA install gives a full-screen, always-on phone surface without an app store (matches "web app for v1").
### 6. Mobile-browser audio capture/playback → **let WebRTC handle it (`getUserMedia` + LiveKit)**
- Use `getUserMedia({ audio: { echoCancellation: true, noiseSuppression: true, autoGainControl: true } })` via `livekit-client`; publish the track to the room. Playback of the agent's audio goes through the LiveKit audio track so the browser's AEC sees it. The Node bridge resamples between WebRTC (48 kHz Opus) and Gemini's 16 kHz-in / 24 kHz-out PCM.
- Only drop to manual `AudioWorklet` + raw PCM-over-WebSocket if you deliberately reject WebRTC — and then you must implement echo cancellation yourself (see What NOT to Use).
## Alternatives Considered
| Recommended | Alternative | When to Use Alternative |
|-------------|-------------|-------------------------|
| Node + `@google/genai` | Python + `google-genai` | If the orchestrator needs heavy Python-side audio DSP/ML or you want the richer Python `livekit-agents` plugin ecosystem. Costs you the strong Node PTY story and a single language. |
| LiveKit (managed WebRTC) | Raw `mediasoup` / bare WebRTC | If you must avoid a third-party SFU and will build signaling/TURN/agent-bridge yourself. Significantly more work for a solo project. |
| WebRTC transport | Raw WebSocket + AudioWorklet PCM | Push-to-talk (non-always-listening) on stable Wi-Fi only, where you can disable mic during playback and sidestep echo. Not suitable for the always-listening, barge-in v1. |
| `@xterm/headless` parsing | Hand-rolled `strip-ansi` regex on raw bytes | Only for trivial, line-oriented CLIs. Claude's full-screen TUI repaints and uses alt-screen; regex-only parsing is brittle. |
| `@livekit/agents` + `@livekit/agents-plugin-google` (Node 1.4.x) framework | Manual `@livekit/rtc-node` bridge | The agents framework now exists for **Node.js** (not just Python) and wraps Gemini Live via a `RealtimeModel` class, managing the session lifecycle for you. CAVEAT: LiveKit docs note compatibility limitations specifically for `gemini-3.1-flash-live-preview` (the hard-constraint model; the plugin defaults to a 2.5 native-audio model). Use it if the lifecycle glue helps AND you verify the exact constraint model works; otherwise drive `@google/genai` Live directly for full control of turn logic + confirmation surfacing. |
| Fastify control plane | Hono | If deploying to edge/serverless runtimes. For a long-lived dev-machine process holding a PTY, Fastify on Node is the natural fit. |
## What NOT to Use
| Avoid | Why | Use Instead |
|-------|-----|-------------|
| Claude **Agent SDK** / reimplementing the CLI | Violates the hard constraint; loses fidelity of the real interactive TUI and its confirmation prompts | Drive real `claude` via `node-pty` |
| `child_process.spawn('claude')` (no PTY) | No TTY → Claude disables colors/TUI and behaves non-interactively; confirmation prompts and live rendering are lost | `node-pty` |
| `claude -p` / `--print` headless mode | Headless mode either blocks on permission prompts or requires pre-approving tools — the opposite of the v1 safety goal (surface every confirmation by voice) | Interactive `claude` in a PTY, with confirmation detection via the rendered terminal |
| Raw WebSocket for the audio media path | TCP head-of-line blocking, no jitter buffer, no AEC — and browser echo cancellation can't see WebSocket audio, so the always-on mic will echo the assistant's own voice | WebRTC (LiveKit) for media; WebSockets only for signaling/control |
| Streaming agent audio via a raw `<audio>`/Web-Audio path while keeping mic open over WebSocket | Browser AEC cannot cancel playback it doesn't own → feedback loop, broken barge-in | WebRTC tracks (LiveKit) so AEC sees both ends |
| Browser calling Gemini Live directly | Exposes the API key in the client; no place to run the PTY bridge | Server-side `@google/genai`; browser only speaks WebRTC to your server |
| `pty.js` / `term.js` (legacy) | Unmaintained predecessors of node-pty/xterm | `node-pty` + `@xterm/headless` |
| ScriptProcessorNode for capture | Deprecated, runs on main thread, high latency | WebRTC capture (or `AudioWorklet` only if going raw) |
## Stack Patterns by Variant
- Run `livekit-server` plus a **TURN server** (coturn or LiveKit's bundled TURN).
- Because the phone is on cellular/foreign networks and the dev machine is behind a home NAT, TURN relay is effectively mandatory — direct P2P will frequently fail.
- You can begin with `@google/genai` Live over a plain WebSocket from the browser and gate the mic during playback to avoid echo.
- Because this sidesteps AEC complexity short-term — but plan to migrate to WebRTC before enabling true always-listening/barge-in.
- Skip multi-room orchestration; one LiveKit room ↔ one PTY session ↔ one Gemini Live session.
- Because the "switch projects by voice" requirement can be modeled as swapping the active PTY/session behind one stable room later.
## Version Compatibility
| Package A | Compatible With | Notes |
|-----------|-----------------|-------|
| `node-pty@1.1.x` | Node 22 LTS / 24 | Native addon — rebuild on Node major upgrades (`npm rebuild node-pty`); pin Node in CI/Docker. |
| `@xterm/headless@6.0.x` | `node-pty@1.1.x` | Feed `node-pty` `onData` bytes straight into the headless Terminal; no DOM needed. |
| `@google/genai@2.7.x` | `gemini-3.1-flash-live-preview`, `gemini-3.5-flash` | Live API requires preview-capable model; confirm model IDs are enabled on your API key/project. |
| `livekit-client@2.19.x` | `livekit-server-sdk@2.15.x`, `@livekit/rtc-node@0.13.x` | Keep client/server SDK majors aligned per LiveKit release notes. |
| `@livekit/components-react@2.9.x` | `react@19.2.x` | React 19 supported. |
| Gemini Live audio | 16 kHz in / 24 kHz out PCM vs WebRTC 48 kHz Opus | The Node bridge MUST resample both directions — budget for this in the audio pipeline. |
## Sources
- Context7 `/googleapis/js-genai` (v2.x) — `@google/genai` Live API + generateContent — HIGH
- https://ai.google.dev/gemini-api/docs/live-guide — Live API audio formats (16k in / 24k out PCM), VAD/turn-taking, JS+Python SDKs — HIGH
- https://www.npmjs.com/package/node-pty (1.1.0) — PTY spawn/onData pattern, native addon — HIGH
- npm registry (live `npm view`, 2026-05-30) — version pins for @google/genai 2.7.0, node-pty 1.1.0, @xterm/headless 6.0.0, ws 8.21.0, vite 8.0.14, react 19.2.6, livekit-client 2.19.1, livekit-server-sdk 2.15.4, @livekit/rtc-node 0.13.29, @livekit/agents 1.4.4, @livekit/agents-plugin-google 1.4.4, @livekit/components-react 2.9.21, fastify 5.8.5, tsx 4.22.3, zod 4.4.3, pino 10.3.1, strip-ansi 7.2.0, typescript 6.0.3 — HIGH
- https://livekit.com/blog/why-webrtc-beats-websockets-for-voice-ai-agents — WebRTC vs WebSocket rationale (AEC, jitter, Opus, HOL blocking, NAT) — MEDIUM (vendor source, but technically corroborated)
- https://docs.livekit.io/agents/integrations/realtime/gemini/ — LiveKit ↔ Gemini Live integration, Node + Python availability — MEDIUM
- WebSearch (web.dev microphone patterns, AEC/barge-in articles, Claude Code headless docs) — browser AEC limitation for non-WebRTC audio, headless-mode unsuitability — MEDIUM
- https://code.claude.com/docs/en/headless — headless mode blocks on / pre-approves permissions (why interactive PTY is required) — MEDIUM
<!-- GSD:stack-end -->

<!-- GSD:conventions-start source:CONVENTIONS.md -->
## Conventions

Conventions not yet established. Will populate as patterns emerge during development.
<!-- GSD:conventions-end -->

<!-- GSD:architecture-start source:ARCHITECTURE.md -->
## Architecture

Architecture not yet mapped. Follow existing patterns found in the codebase.
<!-- GSD:architecture-end -->

<!-- GSD:skills-start source:skills/ -->
## Project Skills

No project skills found. Add skills to any of: `.claude/skills/`, `.agents/skills/`, `.cursor/skills/`, `.github/skills/`, or `.codex/skills/` with a `SKILL.md` index file.
<!-- GSD:skills-end -->

<!-- GSD:workflow-start source:GSD defaults -->
## GSD Workflow Enforcement

Before using Edit, Write, or other file-changing tools, start work through a GSD command so planning artifacts and execution context stay in sync.

Use these entry points:
- `/gsd-quick` for small fixes, doc updates, and ad-hoc tasks
- `/gsd-debug` for investigation and bug fixing
- `/gsd-execute-phase` for planned phase work

Do not make direct repo edits outside a GSD workflow unless the user explicitly asks to bypass it.
<!-- GSD:workflow-end -->



<!-- GSD:profile-start -->
## Developer Profile

> Profile not yet configured. Run `/gsd-profile-user` to generate your developer profile.
> This section is managed by `generate-claude-profile` -- do not edit manually.
<!-- GSD:profile-end -->
