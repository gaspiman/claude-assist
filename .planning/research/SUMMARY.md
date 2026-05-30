# Research Summary: claude-assist

**Domain:** Hands-free, voice-driven orchestrator for the Claude Code CLI (PTY-controlled)
**Date:** 2026-05-30
**Research scope:** Greenfield

## TL;DR

Build the whole system in **Node.js + TypeScript** — the only stack where `node-pty`, the official Gemini SDK (`@google/genai`, covering both constraint models), and a shared web-client language are all first-class. Run everything in a **single orchestrator process**, and use **Claude Code's hooks system** (structured JSON: `PreToolUse`/`PermissionRequest`/`Stop`) as the primary state-detection and approval channel — this is far more reliable than screen-scraping and makes the "never auto-approve" safety contract structurally enforceable. The two hardest, highest-risk unknowns are **(a) reliable PTY/hooks state + confirmation detection** and **(b) the realtime audio loop** (echo cancellation, barge-in, Gemini Live session limits) — both deserve early de-risking. The product's existential risk is **summarization infidelity**: narration must be extractive-then-abstractive and grounded in real events, with a fidelity eval harness.

## Recommended Stack

| Layer | Choice | Rationale |
|-------|--------|-----------|
| Runtime / language | Node.js + TypeScript | One language across PTY, Gemini SDK, web client |
| PTY control | `node-pty` 1.1.0 | De-facto PTY lib (powers VS Code) |
| Terminal parsing | `@xterm/headless` 6.0.0 | Read rendered cell grid; robust vs TUI repaints |
| Gemini (Live + text) | `@google/genai` 2.7.0 | One SDK for `gemini-3.1-flash-live-preview` + `gemini-3.5-flash` |
| Transport | WebRTC via LiveKit | AEC (echo), jitter buffer, Opus, NAT traversal for mobile |
| Web client | React 19 + Vite 8 (+ LiveKit React) | Standard mobile-web/PWA |
| Server | Fastify 5 + zod + pino | Lightweight control plane |

## Must-Have Features (Table Stakes)

- **CLI control:** drive real `claude` via PTY; idle/working/awaiting-input detection
- **Confirmation safety:** detect confirmations, surface by voice, relay spoken approval back (never auto-approve)
- **Narration:** faithful spoken summaries of reasoning/progress (not verbatim)
- **Instruction translation:** spoken instruction → clear prompt
- **Voice loop:** always-listening, VAD/turn-taking/barge-in (from Gemini Live)
- **Web view + notifications:** glanceable current-action/transcript/diff/progress; alert when input needed

## Differentiators to Consider

- **Faithful voice narration of decisions** — the core edge vs visual-only competitors (Claude Code Remote Control is visual + tap-to-approve)
- **Session-grounded Q&A** — "why did it do X?", "what changed?" answered from captured output
- **Voice approval relay** — hands-free unblock; no competitor does this
- **Multi-project/session switching by voice**

## Architecture Approach

Single Node orchestrator with an in-process event bus joining: Transport ⇄ Audio Bridge ⇄ Live Bridge ⇄ Flash Processor ⇄ PTY Controller (`claude` child) ⇄ Hook Receiver ⇄ Session Store. Two decoupled latency domains — a latency-critical **audio track** and a latency-tolerant **control track** — connected only via the event bus, using "fast ack, slow truth." Hooks-first state/approval; ANSI parsing as content-capture fallback.

**Build spine:** PTY+hooks state/approval → session store/event bus → Flash processor → end-to-end *text* control loop → Live bridge → audio bridge + speak-gate → transport + web client → polish + multi-session.

## Critical Pitfalls to Avoid

1. **Agent-SDK-vs-PTY tension** — the reliable structured channel ships under `claude -p` (branded "Agent SDK"), forbidden by constraint. Decide early: sanction the CLI flag, use the session JSONL transcript, or rely on hooks. Resolve before writing narration/confirmation code.
2. **Summarization infidelity** — extractive-then-abstractive; gate every spoken claim on a real event; build a fidelity harness.
3. **Confirmation silent-drop & misrouting** — watchdog so a hang is never silent; single-in-flight state machine + prompt-to-id binding.
4. **Echo/barge-in** — only breaks on a real phone-on-speaker; WebRTC-owned audio + AEC + Live `interrupted`; test on real hardware.
5. **Gemini Live session limits (~10–15 min)** — resumption + compression; decouple the Claude task from the audio socket.
6. **Orchestrator is an RCE endpoint** — real app-layer auth + TLS (or Tailscale) as an exit criterion, not later hardening.

## Open Questions

- [ ] Resolve the Agent-SDK-vs-PTY structured-channel decision (hooks vs stream-json vs session JSONL).
- [ ] Confirm `gemini-3.1-flash-live-preview` works directly via `@google/genai` vs the LiveKit Google plugin; confirm both model ids + Live config schema/sample rates.
- [ ] Can a hook hold its response open for a voice-approval round-trip, or is it `ask` → observe next `PermissionRequest`?
- [ ] Resampling approach for 48 kHz ↔ 16/24 kHz in the Node bridge.
- [ ] How to map spoken approval to multi-option confirmation menus.
- [ ] How to measure narration faithfulness in practice.

## Recommendation

Sequence the roadmap around the dependency spine and front-load the two riskiest unknowns. **Phase 1 should de-risk PTY + hooks state/confirmation detection (text-only, no audio)** and settle the structured-channel decision; this is the safety spine everything else hangs on. Build the grounded **summarization/narration capability once, with an eval harness**, since three features depend on it. De-risk the **audio loop** (echo/barge-in/session-limits) as its own phase, testing on a real phone. Treat **network auth/TLS** as an exit criterion the moment the server is exposed. Keep the web view minimal — the voice loop is where the effort belongs.

---
*Research informs roadmap. Not prescriptive for implementation.*
