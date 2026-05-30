# Architecture Research

**Domain:** Hands-free voice-driven assistant that controls the Claude Code CLI (realtime audio bridged to a PTY-controlled subprocess)
**Researched:** 2026-05-30
**Confidence:** MEDIUM-HIGH (structure + hooks HIGH; Gemini model-id specifics LOW — see Sources)

> **Headline finding that shapes everything below:** Claude Code ships a
> first-class **hooks** system that emits structured JSON over a local callback
> for exactly the lifecycle events this project needs — and there are *dedicated*
> events: **`UserPromptSubmit`** (user submitted), **`PreToolUse`** (about to run
> a tool; can `allow`/`deny`/`ask`/`defer`), **`PermissionRequest`** (a
> permission/confirmation dialog has appeared; the precise "awaiting approval"
> signal), and **`Stop`** (Claude finished its turn → true idle). This gives a
> **reliable control plane** that should be the *primary* state-detection and
> approval mechanism, with ANSI/PTY screen parsing demoted to a fallback for the
> *content* and for states hooks don't cover. This materially changes the design
> versus a naive "parse the terminal" approach. (Source: code.claude.com/docs/en/hooks, HIGH.)

---

## Standard Architecture

This is a **hub-and-spoke realtime bridge with a side control plane**. One
long-lived Orchestrator process on the dev machine owns everything: it terminates
the client WebSocket, holds the single Gemini Live session, spawns `claude` in a
PTY, and receives Claude Code hook callbacks.

### System Overview

```
                              DEV MACHINE (trusted)
┌──────────────────────────────────────────────────────────────────────────────┐
│                          ORCHESTRATOR (single Node process)                    │
│                                                                                │
│  ┌──────────── Realtime audio track (latency-critical) ───────────────────┐   │
│  │  [Transport/WS Server] ⇄ [Audio Bridge + speak-gate] ⇄ [Live Bridge] ──┼───┼─▶ Gemini Live (wss)
│  └────────────────────────────────────────────────────────────────────────┘   │   audio ↔ audio + VAD
│                          ▲                       │  (transcript / turn events)  │
│                          │                       ▼                              │
│                  ┌──────────────────── SESSION / STATE STORE ──────────────┐    │
│                  │   per-session: pty-state, pending-approval, context     │    │
│                  └──────────────────────────────────────────────────────────┘  │
│                          ▲                       ▲                              │
│  ┌──────────── Control track (latency-tolerant) ─┼──────────────────────────┐  │
│  │                       │                        │                          │  │
│  │  [Flash Processor] ───┘     [Hook Receiver] ◀──┼── callback ◀── claude    │  │
│  │   (gemini-3.5-flash:        (UserPromptSubmit /        hooks              │  │
│  │    prompt synth +            PreToolUse / PermissionRequest /             │  │
│  │    summarize)                Stop / Notification)                          │  │
│  │        │                            │                                      │  │
│  │        └──────▶ [PTY Controller] ⇄ [State Detector (fallback)] ⇄ child:   │  │
│  │                  (write keystrokes)   (ANSI screen parse)    `claude` PTY │  │
│  └────────────────────────────────────────────────────────────────────────┘  │
└──────────────────────────────────────────────────────────────────────────────┘
        ▲
        │ WebSocket (audio frames + control/UI events)
        ▼
   ┌──────────────────────┐
   │  WEB CLIENT (phone)   │  mic capture · audio playback · glanceable progress UI
   └──────────────────────┘
```

### Component Responsibilities

| Component | Responsibility | Typical Implementation |
|-----------|----------------|------------------------|
| **Web Client** | Capture mic PCM, play TTS PCM, render glanceable state (working/idle/awaiting-approval) + transcript, expose approve/deny affordance | PWA: `getUserMedia` + AudioWorklet for capture/playback, one WebSocket; no API keys, no parsing |
| **Transport / WS Server** | Terminate + authenticate client WS; multiplex audio frames and control/UI events both directions | Node `ws`/`fastify-websocket`; binary frames for audio, JSON for events |
| **Audio Bridge** | Resample/transcode between client codec and Gemini PCM (commonly 16 kHz in / 24 kHz out); route mic→Live and Live→client; own the **speak-gate** (half/full-duplex, barge-in) | Ring buffers + lightweight resampler; single gate object reading "who's speaking" from VAD events |
| **Live Bridge** | Own the single Gemini Live WebSocket: stream audio in, receive transcripts + audio out + VAD/turn/`interrupted` events; inject assistant text turns to be spoken | `@google/genai` Live client; normalizes Live events into internal events |
| **Flash Processor** | Non-realtime reasoning: synthesize a Claude prompt from intent; summarize raw Claude output into faithful speakable text; phrase confirmation questions; answer "what did Claude decide?" queries | Stateless request/response to `gemini-3.5-flash`; prompt templates + rolling context |
| **Hook Receiver** | Local callback endpoint Claude Code hooks invoke; the **primary** signal for state transitions and approvals | Tiny HTTP server (or hook scripts that POST); maps events → Store; can return `permissionDecision` for `PreToolUse`/`PermissionRequest` |
| **PTY Controller** | Spawn `claude` in a pseudo-terminal; serialize all keystroke writes (prompts, fallback approvals); read raw byte stream for content | `node-pty`; single write queue; owns child PID/lifecycle |
| **State Detector (fallback)** | Capture/clean Claude's output for summarization; classify ANSI screen into `idle/working/awaiting-confirmation` when hooks are insufficient | `@xterm/headless` virtual screen + `strip-ansi`/`util.stripVTControlCharacters`; debounced |
| **Session / State Store** | Authoritative per-session state: pty-state, pending approval, conversation context, attached client, active-audio-session | In-memory map keyed by `session_id` + event emitter; optionally persisted |

---

## Recommended Project Structure

```
src/
├── orchestrator/
│   ├── index.ts            # process entry; wires modules + event bus; lifecycle
│   └── bus.ts              # in-process event emitter (typed events)
├── transport/
│   ├── server.ts           # client WebSocket termination + auth
│   └── protocol.ts         # client<->server message schema (audio + events)
├── audio/
│   ├── bridge.ts           # routing mic<->Live, Live<->client
│   ├── codec.ts            # resample/transcode PCM
│   └── speak-gate.ts       # half/full-duplex + barge-in policy
├── live/
│   ├── bridge.ts           # Gemini Live WS session
│   └── events.ts           # normalize Live VAD/turn/interrupted/transcript
├── flash/
│   ├── prompt-synth.ts     # intent text -> Claude prompt
│   ├── summarize.ts        # Claude output -> faithful spoken summary
│   └── qa.ts               # answer questions about decisions/process
├── claude/
│   ├── pty.ts              # node-pty spawn + write queue (PTY Controller)
│   ├── hooks-receiver.ts   # endpoint for Claude Code hook callbacks
│   ├── hooks-config.ts     # generates the .claude hook config to install
│   └── state-detector.ts   # ANSI screen-diff fallback + output capture
├── session/
│   └── store.ts            # per-session authoritative state + subscribe/fan-out
└── client/                 # phone/tablet PWA (separate build)
    ├── audio-worklet.ts    # mic capture + playback
    └── ui/                 # glanceable progress + approve/deny
```

### Structure Rationale

- **`claude/` groups everything that touches the subprocess** — PTY writes, the
  hooks receiver, the hook-config installer, and the ANSI fallback. State
  detection is the highest-risk area; isolating it makes it independently
  testable and swappable.
- **Audio (`audio/`, `live/`) is separated from reasoning (`flash/`)** to enforce
  the two-track rule: the latency-critical audio path never imports the
  latency-tolerant control path; they communicate only through the event bus/Store.
- **`session/store.ts` is the single source of truth** keyed by Claude's own
  `session_id` (every hook payload carries it). No other module holds canonical state.

---

## Architectural Patterns

### Pattern 1: Hooks-first state detection + approval; PTY parsing as fallback

**What:** Drive the state machine and approvals from Claude Code hook callbacks,
not from scraping the terminal. Confirmed events and their roles:
- **`UserPromptSubmit`** → Claude started working on a turn (→ `working`).
- **`PreToolUse`** → Claude is about to run a tool. The hook returns
  `hookSpecificOutput.permissionDecision` of `allow | deny | ask | defer`. For v1
  (never auto-approve), return **`ask`** to escalate to the user, or hold the
  response open until the user answers by voice and then return `allow`/`deny`.
  Payload includes `tool_name` + `tool_input` (e.g. the exact `command`).
- **`PermissionRequest`** → a permission/confirmation dialog has actually appeared
  — the precise "awaiting-confirmation" signal; can return `decision.behavior`
  `allow`/`deny` and even `updatedInput`.
- **`Stop`** → Claude finished its response → **true idle** (do not infer idle
  from spinner absence). `Notification` → Claude wants the user's attention.

**When to use:** Always, as the primary mechanism. Use the PTY byte stream only to
**capture the content** to summarize and as a fallback classifier.
**Trade-offs:** Hooks are structured and reliable (major win) and carry
`session_id`/`cwd`/`tool_input`, but they signal *agent-level* transitions — they
don't stream reasoning text token-by-token. So pair hooks (state + approval) with
PTY output capture (content).

**Example (conceptual):**
```typescript
onHook('UserPromptSubmit', e => store.update(e.session_id, { pty:'working' }));
onHook('PreToolUse', async e => {
  store.update(e.session_id, { pty:'awaiting-confirmation',
    pendingAction:{ tool:e.tool_name, input:e.tool_input } });
  const decision = await askUserByVoice(e.session_id);      // never auto-approve (v1)
  return { hookSpecificOutput:{ hookEventName:'PreToolUse',
    permissionDecision: decision } };                       // 'allow' | 'deny'
});
onHook('Stop', e => store.update(e.session_id, { pty:'idle' }));
```

### Pattern 2: Two-track "fast ack, slow truth" speaking

**What:** On user-turn-end (from Live VAD), immediately speak a short ack ("on
it…") via the Live Bridge while the slow control track (Flash prompt synth → PTY
→ hooks → Flash summary) runs. Replace/extend with the real summary when ready.
**When to use:** Always — hides 1–3 s of Flash+PTY latency.
**Trade-offs:** Slight over-talking risk; mitigated by the speak-gate and short acks.

### Pattern 3: Speak-gate (barge-in / turn-taking ownership)

**What:** One gate object decides whether assistant audio plays. Gemini Live's
native VAD emits an `interrupted` signal when it detects user speech (barge-in);
on that signal, immediately stop/cancel assistant TTS playback and yield to the
user. Keep the mic open while the assistant speaks so interruption is always
possible.
**When to use:** Always.
**Trade-offs:** Echo — the assistant must not transcribe its own TTS as input.
Rely on Live's native interruption handling and client-side echo cancellation
(`getUserMedia` `echoCancellation: true`).

**Example:**
```typescript
live.on('interrupted', () => speakGate.yieldToUser());      // barge-in
live.on('turnComplete', () => speakGate.allowAssistant());  // user done -> we may speak
```

### Pattern 4: Single Orchestrator process + in-process event bus

**What:** Run all modules in one Node process; communicate via a typed event
emitter, not network calls. The PTY child must be owned by a parent anyway, and
audio latency budgets forbid inter-process hops.
**When to use:** Always for this single-dev-machine topology. Microservices would
be the anti-pattern here.

### Pattern 5: ANSI screen-diff (not substring grep) for the fallback detector

**What:** When falling back to PTY parsing, feed raw bytes through a headless
terminal emulator to get the *rendered current screen*, then classify that screen
with debounce, rather than grepping the raw byte stream.
**Trade-offs:** More work than `includes('proceed?')`, but robust to ANSI escapes,
spinner redraws, partial reads, and reflow — all of which break naive substring
matching (confirmed by real-world ANSI-contamination reports).

---

## Data Flow

### The core voice loop

```
 (1) USER SPEAKS — mic PCM
        │
   [Web Client] ─ws▶ [Transport] ▶ [Audio Bridge] ▶ [Live Bridge] ─wss▶ Gemini Live
                                                                            │
 (2) Live ◀── transcript (intent) + turn-complete / VAD events ─────────────┘
        │
   [Flash] (3) synthesize Claude prompt from intent + session context
        │
   [PTY Controller] (4) write prompt + Enter into `claude`
        │                                   │ raw bytes (content to summarize)
        │ Claude works…                     ▼
        │                            [State Detector] ── captured/cleaned output ─┐
        ▼                                                                         │
   [Hook Receiver] (5) UserPromptSubmit→working / PreToolUse|PermissionRequest /  │
        │              Stop→idle   ──▶ [Session Store] ──┐                        │
        ▼                                                ▼                        ▼
   if PreToolUse/PermissionRequest → APPROVAL SUB-LOOP   [Transport] ▶ [Web Client] (UI)
   else on Stop → [Flash] (6) summarize captured output into faithful speakable text
        │
   [Live Bridge] (7) inject text as assistant turn → Gemini TTS
        │
   [Audio Bridge] ▶ [Transport] ▶ [Web Client] (8) ASSISTANT SPEAKS
```

### Approval sub-loop (the safety-critical path)

```
PreToolUse (or PermissionRequest) hook fires with tool_name + tool_input
  → Store: pty='awaiting-confirmation', pendingAction set
  → Flash phrases a yes/no question ("Claude wants to run rm -rf build — approve?")
  → Live speaks it → user says "yes"/"no"
  → Live transcript → Flash maps to a decision
  → Hook Receiver returns permissionDecision 'allow' | 'deny'   (clean, structured)
       (fallback only if hook return is unavailable: PTY Controller writes "1"/"2"+Enter)
```
Per PROJECT.md, **nothing is auto-approved in v1** — every approval is routed to
the user (return `ask`, or hold and return `deny` on ambiguity). **Fail closed.**

### State management

```
[Session Store] ── subscribe ──▶ Transport (UI), Audio Bridge (speak-gate),
                                  Flash (phrasing), Live Bridge (what to say)
   ▲                                   │
   └── updates from: Hook Receiver (primary) + State Detector (fallback/content)
```

### Latency budgets

| Path | Budget | Implication |
|------|--------|-------------|
| Mic → Live (audio in) | continuous real-time | Stream frames as they arrive; never batch a whole utterance |
| Live TTS → speaker | < ~300 ms | Forward straight through; don't buffer for "completeness" |
| User-turn-end → first ack | < ~1–1.5 s perceived | **Fast ack** while control track runs (Pattern 2) |
| Prompt synth (Flash) | ~1–3 s tolerable | Off the audio thread |
| Claude execution | seconds–minutes | Stream `working` to UI; optional periodic spoken progress |
| Output summarization (Flash) | ~1–3 s | Behind a "done, summarizing…" cue if needed |

**The single most important rule:** the realtime audio track must ack, narrate,
and accept barge-in **without blocking** on the Flash/PTY/hook control track.
Decouple via the event bus/Store, never via synchronous calls.

---

## Scaling Considerations

Intrinsically **single-user, single-dev-machine** (it controls *your* `claude`
and *your* repos). "Scale" = concurrent **sessions/projects on one machine**, not
many users.

| Scale | Architecture Adjustments |
|-------|--------------------------|
| 1 session | One PTY, one Live session, in-memory Store. Monolith is correct. |
| A few projects | N PTYs + hook callbacks routed by `session_id`/`cwd`; Store keyed by `session_id`; keep **one active Live audio session** (you can only talk to one) — background sessions run their PTY and report state to the UI only |
| Many / multi-device | Add persistence for crash recovery; resource caps on PTY spawns; voice command to switch the active session; LAN/tunnel + token auth (multi-tenant is out of scope) |

### Scaling Priorities
1. **First bottleneck:** audio routing when multiple sessions exist → "active-
   session focus" (only one session owns the audio channel at a time).
2. **Second bottleneck:** hook routing across sessions → match each callback to
   the right PTY via the `session_id`/`cwd` carried in every hook payload.

---

## Anti-Patterns

### Anti-Pattern 1: Substring/regex grepping the raw PTY byte stream for state
**What people do:** `if (output.includes('proceed?'))` on undecoded bytes.
**Why it's wrong:** ANSI escapes, spinner redraws, partial reads, and reflow
split/mangle the substring (real-world ANSI contamination breaks exactly this).
**Do this instead:** Use hooks for state/approval (Pattern 1); if you must parse,
render a virtual screen and classify with debounce (Pattern 5).

### Anti-Pattern 2: Letting the audio path block on Flash/PTY results
**What people do:** Synchronously await prompt synth or summary before speaking.
**Why it's wrong:** Multi-second dead air after every utterance; feels broken.
**Do this instead:** Two-track "fast ack, slow truth" (Pattern 2).

### Anti-Pattern 3: Auto-approving confirmations to "keep it smooth"
**What people do:** Return `allow` from `PreToolUse`/`PermissionRequest` automatically.
**Why it's wrong:** Defeats the entire safety purpose; a misclassification could
approve a destructive command. Explicitly out of scope per PROJECT.md.
**Do this instead:** Return `ask` / route to the user by voice; fail closed.

### Anti-Pattern 4: Two WebSockets fighting over the mic
**What people do:** Client streams audio to both the Orchestrator and directly to Gemini.
**Why it's wrong:** Splits turn/gate logic, leaks API keys to the client, makes
barge-in unmanageable.
**Do this instead:** Client talks only to the Transport; the Orchestrator is the
sole Gemini Live client and holds credentials.

### Anti-Pattern 5: Treating "spinner gone / between tools" as "idle"
**What people do:** Speak the summary the first time the spinner disappears.
**Why it's wrong:** Claude pauses between tool calls; premature "idle" interrupts
in-flight work.
**Do this instead:** Treat the **`Stop`** hook (not spinner absence) as true idle;
in the fallback, require state stability for a debounce window.

---

## Integration Points

### External Services

| Service | Integration Pattern | Notes |
|---------|---------------------|-------|
| Gemini Live (`gemini-3.1-flash-live-preview`) | Stateful **WebSocket**, bidi audio; server-side VAD + `interrupted` (barge-in) + turn events; inject assistant text turns | Verify exact model id (past training cutoff — LOW), audio formats (commonly 16k in / 24k out), config field `realtimeInputConfig.automaticActivityDetection` |
| Gemini Flash (`gemini-3.5-flash`) | Stateless request/response for prompt synth + summarization | Verify model id + context window (LOW) |
| Claude Code CLI | **PTY** for content I/O + **hooks** for lifecycle/approval; install hook config into the project's `.claude` settings | Hooks are the key integration: `PreToolUse`/`PermissionRequest` return permission decisions; `UserPromptSubmit`/`Stop`/`Notification` provide state; every payload carries `session_id`/`cwd`/`tool_input`. Known issue: spawning `claude` from Node can hang with `--print` — spawn via PTY interactively, not `--print` |

### Internal Boundaries

| Boundary | Communication | Notes |
|----------|---------------|-------|
| Web Client ↔ Transport | one WebSocket (binary audio + JSON events) | Client is a dumb terminal; no logic/keys |
| Audio Bridge ↔ Live Bridge | in-process events + PCM buffers | Only place touching raw audio |
| Flash ↔ PTY Controller | in-process; prompt text in, captured output back | Control track |
| Hook Receiver ↔ Claude | local callback (Claude → Orchestrator) | Primary state + approval channel |
| Everything ↔ Session Store | subscribe/fan-out via event bus | Single source of truth |

---

## Build Order / Dependency Implications

Components share a hard dependency spine. Recommended order, each step
independently demonstrable:

1. **PTY Controller + hooks integration (no audio).** Spawn `claude` via
   `node-pty`, install hook config, receive `UserPromptSubmit`/`PreToolUse`/
   `PermissionRequest`/`Stop`/`Notification`, and reliably reach `working /
   awaiting-confirmation / idle`. Add the ANSI screen-diff detector + output
   capture as a fallback. **Highest-risk piece — prove it first.** Test by typing
   canned prompts and asserting detected states + that `PreToolUse` can hold →
   return allow/deny.
2. **Session/State Store + event bus.** The subscribe/fan-out backbone the PTY
   layer already needs; keyed by `session_id`.
3. **Flash Processor (text-only).** Prompt synth from a typed intent string;
   summarization from captured output; confirmation phrasing. Pure text in/out.
4. **End-to-end text loop.** Wire 1–3: typed command → Flash prompt → PTY →
   hooks → Flash summary → printed, with the approval sub-loop via typed yes/no.
   Proves the entire control track before any audio.
5. **Live Bridge (audio ↔ text).** Stand up the Gemini Live WS in isolation:
   audio in → transcript, text in → audio out, plus VAD/turn/`interrupted` events.
   Validate with a local audio file before involving the client.
6. **Audio Bridge + speak-gate.** Codec/resample + half-duplex/barge-in policy
   between Live and a local audio source.
7. **Transport Server + Web Client.** Phone/tablet PWA + WS. Last — the full loop
   is exercisable locally first; the client is a dumb terminal.
8. **Latency/UX polish.** Two-track fast-ack, periodic progress narration,
   voice-driven multi-session switching.

**Hard dependencies:**
- Hook Receiver + State Detector depend on PTY Controller (need the child + bytes).
- Flash Processor depends on captured output from the PTY/State layer.
- Live Bridge is **independent** of the PTY/Flash track → can be built in parallel.
- Audio Bridge depends on Live Bridge.
- Transport/Client depend on Audio Bridge + Store.
- Two-track fast-ack depends on both tracks existing.

**Risk ordering for the roadmap:** Steps **1** (state detection/approval) and
**5–6** (audio turn-taking/barge-in) are the two genuinely hard, research-worthy
phases. The control half (1–4) de-risks the system without touching realtime
audio; the audio half (5–6) is validatable without the client. Build the two
risky halves independently, integrate, then add the client. The hooks discovery
significantly **lowers** the risk of step 1 versus a pure-parsing design — but
keep the ANSI fallback because hook coverage of every TUI state is unverified.

---

## Sources

- Claude Code Hooks reference — full event list, JSON payloads, `PreToolUse`
  permission decisions (`allow/deny/ask/defer`), `PermissionRequest`, `Stop`,
  `Notification`, `UserPromptSubmit`; every payload carries `session_id`/`cwd`
  (HIGH): https://code.claude.com/docs/en/hooks
- Gemini Live API overview + capabilities — WebSocket bidi audio, VAD, barge-in/
  `interrupted`, turn detection (MEDIUM): https://ai.google.dev/gemini-api/docs/live-api
  and https://ai.google.dev/gemini-api/docs/live-api/capabilities
- LiveKit — voice agent STT/LLM/TTS pipeline, sequential vs streaming latency,
  turn detection, interruption handling (MEDIUM):
  https://livekit.com/blog/voice-agent-architecture-stt-llm-tts-pipelines-explained
  and https://livekit.com/blog/sequential-pipeline-architecture-voice-agents
- Pipecat — frame-based realtime voice pipeline; `UserStartedSpeakingFrame`
  cancels in-flight LLM/TTS (interruption pattern) (MEDIUM):
  https://docs.pipecat.ai/api-reference/server/services/s2s/gemini-live
- node-pty + Claude Code spawning caveats and ANSI contamination (MEDIUM):
  https://github.com/anthropics/claude-code/issues/5428 ,
  https://github.com/anthropics/claude-code/issues/6295 ,
  https://github.com/martinambrus/claude_timings_wrapper (PTY-wraps Claude for
  idle/working detection — real precedent for this exact technique)
- Real-time (speech-to-speech) vs turn-based architecture trade-offs (MEDIUM):
  https://softcery.com/lab/ai-voice-agents-real-time-vs-turn-based-tts-stt-architecture

### Verification TODOs (LOW confidence, past training cutoff)
- Confirm `gemini-3.1-flash-live-preview` exists and supports bidi audio + VAD +
  text-turn injection; confirm exact audio sample rates and config schema.
- Confirm `gemini-3.5-flash` model id and context window.
- Confirm the exact mechanism for Claude Code hooks to return permission
  decisions asynchronously and whether a hook can hold open long enough for a
  voice approval round-trip (may require returning `ask` and watching for the
  subsequent `PermissionRequest`, or an MCP/elicitation flow).

---
*Architecture research for: voice agent bridging realtime audio to a PTY-controlled `claude` CLI*
*Researched: 2026-05-30*
