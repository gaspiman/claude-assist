# Pitfalls Research

**Domain:** Hands-free voice assistant orchestrating the Claude Code CLI via PTY, with realtime audio over network to a mobile web client
**Researched:** 2026-05-30
**Confidence:** HIGH on CLI-control and Gemini Live mechanics (official docs); MEDIUM on voice-UX tuning specifics (synthesized from voice-AI engineering sources)

> **Cross-cutting finding that reframes several pitfalls below — and a real constraint tension to resolve early:** Claude Code's machine-readable channel (`--output-format stream-json` newline-delimited JSON events, `--input-format stream-json` for multi-turn input, `--permission-prompt-tool` for structured permission requests) is delivered through `claude -p` / the **Agent SDK** — the official docs now explicitly brand `claude -p` as "the Agent SDK via the CLI." **The PROJECT constraint forbids the Agent SDK and mandates driving the real interactive `claude` CLI through a PTY.** That puts the most reliable structured channel and the stated constraint in direct conflict.
>
> This tension must be surfaced and resolved at roadmap time, not silently. Options: (a) treat `claude -p --output-format stream-json` as "still the real CLI binary, just non-interactive" and seek a constraint clarification — it avoids every TUI-parsing pitfall; (b) honor the interactive-PTY constraint strictly and accept that you are screen-scraping a TUI, which is **the single most dangerous architectural choice in this project** (see Pitfalls 1–4); or (c) hybrid: run the interactive PTY for fidelity but derive ground truth from the **session JSONL transcript** Claude Code writes to disk, not from the rendered screen. **Do not start building narration/confirmation logic before this is decided** — several critical pitfalls collapse to "minor" under (a)/(c) and stay "critical" under (b). See Pitfall 1.

## Critical Pitfalls

### Pitfall 1: Scraping the interactive TUI instead of consuming a structured event stream

**What goes wrong:**
You spawn `claude` in a PTY, capture the raw byte stream, and try to reconstruct "what Claude is doing / deciding / asking" by pattern-matching ANSI-rendered TUI output (boxes, spinners, colored text, cursor moves). Every narration, every idle/working detection, and every confirmation detection depends on regexes against a stream that was designed for human eyeballs, not machines. It works in the demo and silently rots the moment Claude Code ships a new release that re-themes a box, changes a spinner glyph, reflows on a different terminal width, or rewords "Do you want to proceed?"

**Why it happens:**
The PROJECT constraint literally says "drive the real `claude` CLI through a PTY — not the Agent SDK, not a reimplementation," and the obvious reading is "therefore parse the terminal." But "drive via PTY" and "parse the TUI screen buffer" are not the same requirement. A PTY gives you a stream of bytes, not a screen; you'd have to render it yourself with a terminal-emulator library (pyte / headless xterm.js) to even reconstruct the visible grid, and even then you're parsing presentation, not semantics.

**How to avoid:**
- **First, resolve the constraint tension above** (Agent-SDK-forbidden vs. structured-channel-needed). The cheapest fix to this entire class of pitfalls is to get `--output-format stream-json` (+ `--input-format stream-json`, `--permission-prompt-tool`) sanctioned as "still the real CLI." If allowed, the structured event stream becomes the source of truth and Pitfalls 2–4 drop to minor.
- If the interactive PTY is truly mandatory, **derive ground truth from Claude Code's session JSONL transcript** (the on-disk per-session event log) rather than from the rendered screen. The PTY drives the interactive experience; the transcript provides machine-readable events. Never let narration depend on regex over rendered frames.
- If you must parse the TUI itself, render it through a real terminal emulator (vt100/xterm headless parser) into a stable screen model, strip ANSI deterministically, and match on a *semantic state machine*, never on raw substrings spread across redraws or spinner frames.
- Pin the Claude Code version you integrate against and add a startup version check that warns when the installed CLI differs from the tested version; track release notes for output-format changes.

**Warning signs:**
- Narration/detection code contains regexes against box-drawing characters, spinner frames, or color codes.
- Updating Claude Code breaks detection.
- Detection differs between terminal widths or between tmux/no-tmux.
- "It works on my machine" with a specific `$TERM`.

**Phase to address:**
Earliest CLI-integration phase (the foundational "drive Claude via PTY" phase). This is the load-bearing architecture decision; get it wrong and every later phase inherits brittleness.

---

### Pitfall 2: Narration that hallucinates or omits what Claude actually did (fidelity failure)

**What goes wrong:**
The summarization model (`gemini-3.5-flash`) tells the user "I updated the auth middleware and ran the tests, all green" when Claude actually edited a *different* file, or skipped the tests, or the tests failed. Because the user is hands-free and *cannot see the terminal*, they have no way to catch the lie. They approve follow-on actions, or walk away believing work is done, on the strength of a fabricated narration. This is the most dangerous failure in the entire product because the core value proposition — "faithful progress in my ear" — is exactly what breaks, and it breaks invisibly.

**Why it happens:**
Abstractive summarization (LLMs rewriting in their own words) is known to produce both *intrinsic* hallucinations (misstating facts present in the source) and *extrinsic* hallucinations (inventing facts not in the source), plus silent *omission* of important events. A fast/cheap model under a latency budget, summarizing a long noisy transcript, is exactly the regime where this is worst. Research consistently finds abstractive summarization more prone to hallucination than extractive, with a documented quality-vs-faithfulness tradeoff. Compounding factor: if narration summarizes the *already-lossy* TUI rather than ground-truth events, errors stack.

**How to avoid:**
- **Ground every narrated claim in a structured event.** Summarize from the event log (tool_use with file paths, command strings, exit codes, tool_result), not from prose. Facts like "which file," "which command," "passed/failed," "diff size" should be lifted verbatim from events, not generated.
- Use a **hybrid extractive-then-abstractive** approach: extract the concrete facts deterministically (files touched, commands run, results), then let the model phrase them naturally — the model must not be the source of the facts.
- Constrain the summarizer with a schema/template: "I {action} {target}; result: {result}." Reject/repair outputs that introduce entities not present in the events.
- Add a cheap **post-hoc consistency check**: verify every file path / command mentioned in narration appears in the event stream before speaking it.
- Bias toward **under-claiming**: never narrate success of an action whose result event has not arrived. "Claude is running the tests" not "tests passed" until the result event exists.
- Distinguish, in voice, between *Claude's stated intent* ("Claude says it will…") and *observed completion* ("done — exit 0"). Never collapse intent into fact.

**Warning signs:**
- Narration references a file or command that doesn't appear in the raw event log.
- Summaries read fluent but you can't trace each claim to an event.
- The summarizer is fed rendered terminal text rather than structured events.
- "Tests passed" spoken before any test-result event exists.

**Phase to address:**
The summarization/narration phase. Build the extractive grounding layer *before* the abstractive phrasing layer; treat a fidelity test harness (replay real sessions, diff narration vs ground-truth events) as a phase exit criterion.

---

### Pitfall 3: Dropping or misrouting a confirmation prompt (Claude hangs, or wrong prompt gets the answer)

**What goes wrong:**
Two opposite failures, both critical:
1. **Silent drop:** A confirmation appears, the assistant fails to detect it (TUI changed, prompt rendered mid-redraw), never surfaces it, and Claude sits blocked forever. The user hears nothing and assumes work is progressing.
2. **Misrouting:** Multiple prompts queue (or one resolves while another appears), the user says "yes," and the "yes" is injected into the wrong pending prompt — approving a destructive action the user never heard about.

**Why it happens:**
Confirmation detection via TUI scraping is racy (the prompt is a transient render). Mapping a spoken "yes/no" to a specific pending request requires tracking prompt identity and lifecycle, which is easy to skip when there's "usually only one prompt." Voice answers are also ambiguous ("yeah do the first one") and arrive after a network/voice round-trip delay during which state may have changed.

**How to avoid:**
- Use `--permission-prompt-tool` so each permission request arrives as a **structured request with an identity** (tool name, input, request id) — not a screen state to detect. This makes "drop" nearly impossible and "misroute" addressable. (Subject to the constraint resolution in Pitfall 1.)
- Model confirmations as an explicit **state machine with a single in-flight prompt at a time**: when a confirmation is pending, *pause sending new prompts* and require the current one to resolve before surfacing the next.
- Echo back what's being approved before accepting: "Claude wants to run `rm -rf build`. Say yes to allow." Require the spoken answer to match the *currently announced* prompt id; reject stale answers.
- Add a **watchdog/heartbeat**: if Claude has produced no events for N seconds and no prompt is surfaced, raise "Claude may be waiting — I can't tell why" rather than staying silent. Never let a hang be indistinguishable from progress.
- Never auto-approve (per constraint) — but also never silently *deny/drop*. Timeout behavior must be "ask again / tell the user," not "assume no."

**Warning signs:**
- A confirmation in testing produces no voice prompt.
- Long stretches of silence with no "still working" signal.
- More than one prompt can be pending simultaneously in your model.
- The code maps "yes" to "the last thing" rather than to a tracked prompt id.

**Phase to address:**
The confirmation-safety phase (should immediately follow CLI-integration and precede any "let it run unattended" capability). Watchdog + single-in-flight invariant are exit criteria.

---

### Pitfall 4: Injecting input at the wrong moment / wrong session

**What goes wrong:**
The assistant writes a prompt (or a "yes") into the PTY while Claude is mid-render, mid-tool-call, or not actually at an input prompt. The bytes land in the wrong place: half a command, a stray newline that submits something premature, or input delivered to a session that isn't ready. With multiple projects/sessions, a prompt meant for project A is injected into project B's PTY.

**Why it happens:**
PTY input is fire-and-forget bytes; there's no built-in "is it safe to type now?" Timing-based heuristics ("wait 200ms then type") are fragile. Multi-session routing adds a target-selection step that's easy to get wrong, especially when the user switches projects by voice mid-task.

**How to avoid:**
- Prefer `--input-format stream-json` (structured, turn-based) over typing raw bytes into a TUI; it removes the "is the prompt ready" guessing game (subject to Pitfall 1 resolution).
- Maintain an explicit **per-session readiness state** (idle/awaiting-input vs working) derived from events, and only inject when state == awaiting-input.
- Make session targeting **explicit and confirmed** ("on project payments — sending: …") and bind every injected input to a session id, never to "the active one" implicitly.
- Debounce/queue user input; never interleave a new prompt with an in-flight confirmation.

**Warning signs:**
- Garbled commands appear in Claude's input.
- Input sometimes "doesn't register" (landed during a redraw).
- After a project switch, actions land on the previous project.

**Phase to address:**
CLI-integration phase for single-session timing; the multi-session phase for routing safety.

---

### Pitfall 5: Voice loop talking over the user or over itself (barge-in / echo failure)

**What goes wrong:**
The assistant's own narrated audio leaks into the microphone (speakerphone on a phone/tablet), the Live model's VAD interprets it as user speech, and the assistant either interrupts itself, enters a feedback loop, or "hears" a command the user never spoke. Conversely, real barge-in fails: the user tries to interrupt a long narration to redirect Claude, but the assistant keeps talking and the user can't steer. Voice-AI engineering consensus: "echo cancellation is non-optional — without it the agent will talk to itself and burn through token budget in seconds," and getting the barge-in threshold wrong yields either an agent that ignores users or one that interrupts itself.

**Why it happens:**
Without acoustic echo cancellation (AEC), an always-listening loop on a single speaker+mic device hears its own output. Gemini Live's automatic VAD detects "voice input" and issues an interruption (`interrupted` field) — possibly triggered by the assistant's own voice. Mobile browsers' built-in AEC is inconsistent, especially across `<audio>`/WebAudio playback paths vs. the WebRTC path.

**How to avoid:**
- Route mic capture through the browser's **WebRTC audio pipeline with `echoCancellation: true`** (getUserMedia constraints) so the platform AEC engages; don't bypass it with a raw WebAudio capture.
- Tune Gemini Live VAD sensitivity (`start_of_speech_sensitivity`, `end_of_speech_sensitivity`, `silence_duration_ms` ≥ ~500ms) and on the `interrupted` event **immediately clear the client playback buffer**.
- Consider "duck/lower narration on detected speech" rather than always full-duplex; on devices with poor AEC, fall back to half-duplex (pause listening while speaking) as a documented safety net — most production voice agents are half-duplex-with-barge-in, not true full-duplex.
- Verify the loop on a real phone on speaker, not just desktop with headphones — desktop+headphones hides every echo bug.

**Warning signs:**
- The assistant interrupts itself or restarts narration for no reason.
- Phantom user "commands" appear that nobody spoke.
- Works on headphones, breaks on speaker.
- Barge-in works in testing only when narration is short.

**Phase to address:**
The voice-loop phase. "Test on real mobile speaker" must be an explicit exit criterion, not assumed from desktop testing.

---

### Pitfall 6: Mishearing an instruction and sending a wrong/destructive prompt to Claude

**What goes wrong:**
ASR mistranscribes ("delete the test file" → "delete the rest of the files"), or the instruction-to-prompt synthesis over-interprets a vague spoken request into an aggressive concrete action, and that prompt goes to Claude. Even though confirmations gate Claude's *tool execution*, a badly synthesized *prompt* can steer Claude toward destructive intent the user never meant.

**Why it happens:**
Hands-free means no visual review of the synthesized prompt before it's sent. The synthesis model fills ambiguity with assumptions. Voice is noisy, especially outdoors/away-from-desk (the explicit use case).

**How to avoid:**
- **Read back the synthesized prompt before sending** for anything non-trivial: "I'll tell Claude: 'refactor the auth module to use JWT.' Go ahead?" Cheap insurance given the user is already in a voice loop.
- Keep prompt synthesis **conservative/literal**; prefer asking a clarifying question over guessing when confidence is low.
- The confirmation gate (Pitfall 3) is the real safety net for *execution* — lean on it; never weaken it to compensate for synthesis quality.
- Surface ASR confidence; when low, confirm rather than send.

**Warning signs:**
- Claude starts doing something clearly not requested.
- Synthesized prompts add specifics the user didn't say.
- No read-back step exists for destructive-sounding instructions.

**Phase to address:**
The instruction-to-prompt phase; read-back is an exit criterion. Reinforced by the confirmation-safety phase.

---

### Pitfall 7: Exposing a dev-machine control server to the network (RCE surface)

**What goes wrong:**
The orchestrator runs on the dev machine and can drive a CLI that runs arbitrary shell commands. To reach it from a phone "over the network," it's exposed via a tunnel (ngrok/cloudflared) or LAN bind with weak/no auth. Anyone who reaches that endpoint can issue prompts → Claude → shell → full machine compromise. This is a remote-code-execution server by design. Note: an ngrok auth token authenticates the *tunnel client to ngrok*, it does **not** authenticate end users to your server, and ngrok's edge can see request bodies/headers.

**Why it happens:**
"Just get it working from my phone" leads to `0.0.0.0` binds, public tunnels, and skipped auth during development — which then ship. The danger is non-obvious because it *feels* like a personal tool.

**How to avoid:**
- Strong auth on the control channel from day one (token + TLS); never rely on "secret URL."
- Prefer not to expose to the public internet at all: VPN / Tailscale / WireGuard to the dev machine, or a tunnel with built-in end-user auth, rather than an open ngrok URL.
- Bind to localhost + authenticated tunnel rather than `0.0.0.0` on the LAN.
- Treat the orchestrator as an RCE endpoint in threat-modeling: rate-limit, log every prompt/approval, and keep destructive actions always gated (Pitfall 3) regardless of who's connected.
- Constrain Claude's own permissions (allowed tools / working directory) so even an authenticated session has a blast-radius limit.

**Warning signs:**
- Server binds to `0.0.0.0` or a public tunnel with no end-user auth.
- No auth token / TLS on the client↔server link.
- "It's fine, the URL is random."

**Phase to address:**
The networking/client-server phase — auth and transport security are exit criteria, not later hardening. Revisit in any "run unattended" milestone.

---

### Pitfall 8: Acting on the wrong project / session

**What goes wrong:**
The user has multiple Claude sessions across projects. A spoken instruction or an approval is applied to the wrong project — e.g., "yes, delete those" approved against `prod-infra` when the user thought they were in `scratch`. Hands-free makes the active-project context invisible.

**Why it happens:**
"Active session" is implicit state the user can't see. Voice switching ("switch to the API project") plus delayed approvals means the in-flight target can change between hearing a prompt and answering it.

**How to avoid:**
- Always **name the project in voice** when surfacing anything actionable: "On payments-api, Claude wants to run migrations — yes?"
- Bind each pending prompt/approval to its originating session id; reject an approval if the active session changed since the prompt was announced (re-announce instead).
- Make project switches explicit and confirmed; never silently switch.
- Glanceable web view should make the active project unmistakable (large, persistent).

**Warning signs:**
- Approvals don't say which project they're for.
- Switching projects mid-task changes which session an approval hits.
- User asks "wait, which project?"

**Phase to address:**
The multi-session/project-switching phase; reinforced by confirmation-safety (prompt-to-session binding).

---

### Pitfall 9: Gemini Live session limits, preview instability, and always-on cost

**What goes wrong:**
Long Claude tasks outlive the Live session. Audio-only Live sessions are capped (~15 min) and individual connections ~10 min (context window ~128k tokens); a 40-minute refactor will hit `GoAway`/disconnect mid-task and, without resumption, lose conversational context. Separately, a *preview* model (`gemini-3.1-flash-live-preview`) can change behavior or get deprecated, and always-on streaming bills continuously and consumes TPM / concurrent-session rate limits.

**Why it happens:**
The use case (steer Claude while away) implies long, possibly idle-heavy sessions, but the Live API is built around short interactive sessions with explicit extension mechanisms that are easy to skip in a prototype. Preview models carry no stability guarantee. "Always listening" + continuous audio is a continuous cost most prototypes don't budget for.

**How to avoid:**
- Implement **session resumption** (resumption handle/token, valid ~2h after last termination) and **context-window compression** from the start so long tasks survive reconnects; handle `GoAway` proactively (reconnect before the cap).
- Decouple the Claude task lifecycle from the Live audio session lifecycle — the task continues even when the audio session reconnects; never tie Claude's progress to the audio socket being up.
- Don't stream audio when there's nothing to listen for: gate the always-on mic during long fully-autonomous stretches, or lower fidelity, to control cost/rate limits.
- Abstract the Live model behind an interface and pin/monitor the preview model; have a tested fallback model. Handle 429s with backoff.
- Budget/alert on streaming minutes; surface cost in testing.

**Warning signs:**
- Tasks longer than ~10–15 min drop the voice loop and lose context.
- No `GoAway`/resumption handling in the client.
- Unexpected 429s or surprising bills after a long session.
- Behavior shifts after a preview-model update.

**Phase to address:**
The voice-transport / Live-integration phase (resumption, GoAway, compression) and a cost/limits checkpoint before any "long-running unattended task" milestone.

---

### Pitfall 10: Mobile browser kills the mic on background/lock (loop dies silently)

**What goes wrong:**
The user pockets the phone or it auto-locks; iOS Safari / mobile browsers suspend the tab, tear down `getUserMedia`, and pause WebSocket/WebRTC. The voice loop dies. The user keeps talking to a dead mic — or misses a confirmation entirely and Claude hangs.

**Why it happens:**
Mobile browsers aggressively suspend background tabs; the mic stream requires an active tab and is not guaranteed to survive lock. There is no reliable web API to keep an always-on mic alive under lock on iOS. In-app browsers (LinkedIn, etc.) often can't do `getUserMedia` audio at all. HTTPS is mandatory for getUserMedia.

**How to avoid:**
- Detect tab-visibility / stream-ended events and **explicitly tell the user audibly "voice connection lost — reconnecting."** Never fail silently.
- Use session resumption (Pitfall 9) so a reconnect restores context rather than starting over.
- Use a `wake lock` / keep-screen-on hint, and document that the screen likely must stay on for v1 (web-app limitation, per the "no native app" scope).
- Serve over HTTPS always; warn if opened in an unsupported in-app browser.
- Don't depend on background audio playback continuing — queue narration and replay/resume on reconnect; ensure a missed confirmation is **re-surfaced** on reconnect, not lost.

**Warning signs:**
- Mic stops after the screen locks and never recovers.
- No user-facing signal when the connection drops.
- Confirmations missed during a background period are never re-asked.
- Fails inside an in-app browser.

**Phase to address:**
The mobile-client phase; reconnect-and-resume + audible disconnect signaling are exit criteria. Tie to confirmation re-surfacing (Pitfall 3).

---

### Pitfall 11: Narrating too much or too little

**What goes wrong:**
Either the assistant reads a firehose (every token, every tool call) so the user can't keep up and tunes it out, or it's so terse that the user loses the thread and can't tell whether Claude is stuck, working, or done. Both kill the "I always know what's happening" value.

**Why it happens:**
Claude emits a lot of intermediate reasoning and many tool calls; naive narration either relays all of it or collapses it to "working…". Getting the right altitude is a tuning problem usually deferred.

**How to avoid:**
- Narrate at the level of **decisions and milestones**, not steps: "starting on the auth refactor," "edited 3 files," "running tests," "tests passed," "waiting for your OK to delete X."
- Provide a low-frequency "still working" heartbeat during long silent stretches so silence never reads as a hang (ties to Pitfall 3 watchdog).
- Let the user adjust verbosity by voice ("more detail" / "just tell me when you need me").
- Always narrate the things that *require the user* — confirmations and questions — at full clarity, never summarized away.

**Warning signs:**
- Users say "too much" / "I have no idea what it's doing."
- Confirmations get buried under chatter.
- Long silences with no heartbeat.

**Phase to address:**
The narration phase (altitude/verbosity policy); heartbeat shared with confirmation-safety phase.

---

## Technical Debt Patterns

| Shortcut | Immediate Benefit | Long-term Cost | When Acceptable |
|----------|-------------------|----------------|-----------------|
| Regex-scrape the TUI for state/confirmations | Fast to demo without resolving the structured-channel question | Breaks on every Claude release; root cause of fidelity + dropped-confirmation bugs | Only as a *fallback* signal alongside a structured source; never as the source of truth |
| Summarize from rendered terminal text, not events | One pipeline | Stacks hallucination on top of presentation parsing; un-debuggable narration | Never for spoken claims |
| Single global "active session," implicit targeting | Simpler routing | Wrong-project actions (Pitfall 8) | Only true single-project v0 with no switching |
| Open ngrok URL, no end-user auth, during dev | "Works from my phone today" | Ships an RCE endpoint | Never reachable from untrusted network; localhost+VPN only |
| Tie Claude task to the audio socket lifecycle | Less state to manage | Task dies / loses context on every reconnect (Pitfalls 9,10) | Never |
| Half-duplex (pause mic while speaking) | Avoids echo without AEC work | Loses barge-in; user can't interrupt | Acceptable v1 fallback on poor-AEC devices, documented |
| No read-back of synthesized prompt | Faster turns | Wrong/destructive prompts sent unseen | Acceptable only for clearly read-only instructions |

## Integration Gotchas

| Integration | Common Mistake | Correct Approach |
|-------------|----------------|------------------|
| Claude Code CLI | Parse human TUI via PTY screen-scraping | Prefer the structured channel (`--output-format stream-json` events, `--input-format stream-json`, `--permission-prompt-tool`) — but note it ships via `claude -p` / Agent SDK, which PROJECT forbids; resolve that tension first (Pitfall 1), or derive events from the session JSONL transcript while a PTY drives the interactive UX |
| Claude Code CLI | Hardcode prompt strings / box layouts | Match on structured event types + request ids; pin & version-check the CLI |
| Claude Code permissions | Reach for `--dangerously-skip-permissions` / `--allowedTools` / `acceptEdits` to avoid prompt handling | Forbidden — violates the never-auto-approve constraint; route every permission through the surfaced voice gate |
| Gemini Live API | Assume sessions run indefinitely | Handle `GoAway`, session resumption tokens (valid ~2h), context-window compression; cap ~15min audio / ~10min connection, ~128k context |
| Gemini Live API | Treat preview model as stable | Pin, monitor, abstract behind interface, keep a fallback; expect behavior/availability changes |
| Gemini Live VAD | Let the model's own audio trigger VAD | WebRTC AEC on capture; clear playback buffer on `interrupted` event; tune VAD sensitivity / ≥500ms silence threshold |
| Mobile getUserMedia | Test only on desktop | HTTPS required; test real iOS/Android on speaker; handle stream-ended on lock/background; warn in in-app browsers |

## Performance Traps

| Trap | Symptoms | Prevention | When It Breaks |
|------|----------|------------|----------------|
| Cumulative voice latency (ASR→synth→Claude→summarize→TTS) | Conversation feels sluggish; users repeat themselves above ~1s | Stream partials; keep summarizer fast; overlap stages; target sub-~800ms perceived turn (humans notice >500ms) | Any time; worse on cellular |
| Summarizing the full transcript every turn | Latency + cost grow with session length | Summarize incremental events, not the whole log; checkpoint | Long sessions / long tasks |
| Always-on audio streaming cost & TPM/concurrent limits | Surprise bills, 429s | Gate mic during autonomous stretches; backoff on 429; budget alerts | Long or multiple concurrent sessions |
| Buffering all PTY/event output in memory for replay | Memory growth on long tasks | Bound buffers; persist to disk; summarize-and-evict | Multi-hour sessions |

## Security Mistakes

| Mistake | Risk | Prevention |
|---------|------|------------|
| Exposing the orchestrator without end-user auth/TLS | Remote code execution on the dev machine | Token auth + TLS; VPN/Tailscale over public tunnel; localhost bind |
| Relying on ngrok auth token as access control | Token authenticates tunnel-to-ngrok, not user-to-server; anyone with the URL gets in | Add real end-user auth at the app layer |
| Treating it as "just a personal tool" | Skipped threat-modeling on an RCE endpoint | Threat-model as RCE; log all prompts/approvals; rate-limit |
| Unbounded Claude tool permissions | One bad/mistranscribed prompt → wide blast radius | Constrain allowed tools + working dir; keep confirmation gate mandatory |
| Auto-approving to "make it smoother" | Destructive action with no human in loop | Never auto-approve in v1 (hard constraint); never silently deny either |
| Mistranscription → destructive prompt | Wrong action sent hands-free | Read-back + clarify on low ASR confidence; rely on execution-time confirmation gate |
| Logging full transcripts/prompts insecurely | Leak of code, secrets, machine state | Secure, access-controlled logs; redact secrets |

## UX Pitfalls

| Pitfall | User Impact | Better Approach |
|---------|-------------|-----------------|
| Silence indistinguishable from hang | User doesn't know if Claude is working, stuck, or waiting | "Still working" heartbeat + watchdog that speaks up when truly stalled |
| Confirmation buried in chatter | User misses an approval; Claude hangs | Confirmations spoken at full clarity, distinct prosody, never summarized away |
| No project named in actionable prompts | Approval applied to wrong project | Always name the project in voice for anything actionable |
| Over-narration | User tunes out, misses what matters | Decision/milestone altitude; user-adjustable verbosity |
| Silent connection loss on mobile lock | User talks to a dead mic | Audible "connection lost / reconnecting"; resume context |

## "Looks Done But Isn't" Checklist

- [ ] **CLI integration:** Often missing version-resilience — verify it still detects confirmations and narrates correctly against a *newer* Claude Code build, not just the one you wrote it against.
- [ ] **Narration:** Often missing grounding — verify every spoken file/command/result traces to a real structured event (replay test).
- [ ] **Confirmations:** Often missing the hang case — verify Claude blocked-and-waiting always produces a voice prompt or a watchdog alert; verify a stale "yes" cannot hit a different prompt.
- [ ] **Voice loop:** Often missing real-device echo testing — verify on a phone on speaker, not desktop+headphones; verify barge-in actually interrupts.
- [ ] **Mobile client:** Often missing lock/background recovery — verify mic loss on lock is announced and reconnect restores context and re-surfaces any missed confirmation.
- [ ] **Long tasks:** Often missing session resumption — verify a >15-min task survives Live `GoAway`/reconnect without losing the loop or context.
- [ ] **Security:** Often missing auth before exposure — verify the control endpoint refuses unauthenticated clients and isn't on an open public tunnel.
- [ ] **Multi-project:** Often missing prompt-to-session binding — verify approvals can't leak across a mid-task project switch.

## Recovery Strategies

| Pitfall | Recovery Cost | Recovery Steps |
|---------|---------------|----------------|
| TUI-scraping brittleness | HIGH | Re-architect onto structured events (stream-json / JSONL transcript / permission-prompt-tool); the longer it ships, the more narration/confirmation logic is coupled to it |
| Narration hallucination | MEDIUM | Insert extractive grounding layer; gate spoken claims on event presence; add replay-diff test harness |
| Dropped confirmation / hang | LOW–MEDIUM | Add watchdog + single-in-flight invariant; switch detection to structured permission requests |
| Echo / barge-in failure | MEDIUM | Enable WebRTC AEC; tune VAD; fall back to half-duplex on bad devices |
| Exposed RCE endpoint | HIGH (if exploited) | Immediately add auth/TLS, move behind VPN, rotate any leaked tunnel URL, audit logs |
| Live session drop mid-task | LOW | Add `GoAway`/resumption/compression handling; decouple task from audio socket |
| Mobile mic death on lock | LOW–MEDIUM | Detect+announce disconnect; reconnect-and-resume; keep-screen-on guidance |
| Wrong-project action | MEDIUM | Bind prompts to session ids; re-announce on session change; name project in voice |

## Pitfall-to-Phase Mapping

| Pitfall | Prevention Phase | Verification |
|---------|------------------|--------------|
| 1. TUI scraping vs structured events | CLI-integration (foundational) | Detection survives a newer Claude Code build; no regex over box-drawing chars |
| 2. Narration hallucination/omission | Summarization/narration | Replay-diff: every spoken claim traces to an event |
| 3. Dropped/misrouted confirmation | Confirmation-safety | Blocked Claude always surfaces a prompt or watchdog alert; stale "yes" rejected |
| 4. Wrong-moment/wrong-session injection | CLI-integration + multi-session | Input only injected when session is awaiting-input; bound to session id |
| 5. Barge-in / echo failure | Voice-loop | Real phone-on-speaker test; self-interruption absent; barge-in works |
| 6. Misheard → wrong/destructive prompt | Instruction-to-prompt | Read-back present; low-confidence triggers clarify |
| 7. Exposed control server | Networking/client-server | Unauthenticated client refused; not on open public tunnel |
| 8. Wrong project/session | Multi-session/project-switch | Approvals name project; can't leak across switch |
| 9. Live limits/preview/cost | Live-transport integration | >15-min task survives reconnect; model abstracted; 429 backoff; cost budgeted |
| 10. Mobile mic death on lock | Mobile-client | Lock/background loss announced + recovered; missed confirmation re-surfaced |
| 11. Over/under narration | Narration | Decision-altitude narration; heartbeat present; verbosity adjustable by voice |

## Sources

- Claude Code headless / programmatic docs — `--output-format stream-json`, `--input-format stream-json`, `--permission-prompt-tool`, `--allowedTools`, `acceptEdits`, `--dangerously-skip-permissions`; note `claude -p` is branded as the Agent SDK (https://code.claude.com/docs/en/headless) [HIGH]
- Claude Code stream-json input usage discussion (https://github.com/anthropics/claude-code/issues/24594) [MEDIUM]
- `--dangerously-skip-permissions` analysis (https://www.truefoundry.com/blog/claude-code-dangerously-skip-permissions) [MEDIUM]
- Gemini Live API capabilities — VAD, `interrupted` field, manual/auto VAD, ≥500ms silence threshold (https://ai.google.dev/gemini-api/docs/live-api/capabilities) [HIGH]
- Gemini Live API limits/specs — ~15min audio session, ~10min connection, 128k context (https://firebase.google.com/docs/ai-logic/live-api/limits-and-specs) [HIGH]
- Gemini Live session management — resumption tokens (~2h), context-window compression, GoAway (https://ai.google.dev/gemini-api/docs/live-session) [HIGH]
- Gemini API rate limits (https://ai.google.dev/gemini-api/docs/rate-limits) [HIGH]
- Gemini Live troubleshooting (https://docs.cloud.google.com/gemini-enterprise-agent-platform/models/live-api/troubleshooting) [MEDIUM]
- PTY/TUI parsing brittleness — bytes-not-screen, terminal emulation, SIGWINCH/resize, redraw flicker (https://blog.waleedkhan.name/testing-tui-apps/, https://ahmadawais.com/the-full-stack-of-terminals-explained-terminal-shell-tty-console-posix-ansi-escapes-ptys/) [HIGH]
- interminai — PTY proxy for AI driving interactive CLIs via screen capture (https://github.com/mstsirkin/interminai) [MEDIUM]
- Barge-in / echo cancellation / turn-taking / latency thresholds (https://ittariv.ai/voice-ai-is-not-about-speech-it-is-about-latency-and-turn-taking/, https://vocal.com/echo-cancellation/aec-barge-in/, https://rnikhil.com/2025/05/18/how-to-reduce-latency-voice-agents, https://softcery.com/lab/ai-voice-agents-real-time-vs-turn-based-tts-stt-architecture) [MEDIUM]
- Summarization faithfulness / hallucination / extractive-vs-abstractive tradeoff (https://galileo.ai/blog/llm-summarization-strategies, https://www.nature.com/articles/s41598-025-31075-1, https://arxiv.org/pdf/2510.09915) [MEDIUM]
- iOS Safari WebRTC/getUserMedia — HTTPS-only, background/lock/in-app-browser limitations (https://webrtchacks.com/guide-to-safari-webrtc/, https://github.com/webrtc/samples/issues/1512, https://bugs.webkit.org/show_bug.cgi?id=208667) [MEDIUM]
- ngrok security — auth token authenticates tunnel not end users; edge sees traffic (https://ngrok.com/docs/guides/security-dev-productivity/securing-your-tunnels, https://www.huntress.com/blog/abusing-ngrok-hackers-at-the-end-of-the-tunnel) [MEDIUM]

---
*Pitfalls research for: voice-driven Claude Code CLI orchestrator over mobile web*
*Researched: 2026-05-30*
