# Feature Research

**Domain:** Hands-free, voice-driven conductor for an interactive coding-agent CLI (voice-agent + agentic-coding hybrid)
**Researched:** 2026-05-30
**Confidence:** MEDIUM–HIGH — The voice-agent primitives (barge-in, turn-taking, VAD) are platform-documented (HIGH). The *visual* remote-monitoring/approve-from-phone pattern now has a direct reference implementation in **Claude Code Remote Control** (Anthropic, research preview) plus third-party tools (Tactic Remote, CodeAgent Mobile), so the surrounding feature set is well-observed (HIGH). The specific twist — *faithful voice narration* of the session and *voice* confirmation relay (vs. tap-to-approve) — has no direct competitor, so that categorization is reasoned from adjacent products (Aider voice, Serenade, Narrator TTS plugin) (MEDIUM). State-detection difficulty is corroborated by multiple open Claude Code issues (HIGH).

## Domain Framing

This product is a hybrid of two ecosystems with different feature norms:

1. **Voice agents** (Gemini Live, LiveKit, Vapi-style): table stakes are barge-in, low-latency turn-taking, VAD, interruption handling. These are mostly *delivered by the platform* (Gemini Live) rather than built.
2. **Agentic-coding remote monitoring** (Claude Code Remote Control, Tactic Remote, CodeAgent Mobile, background-agent dashboards): table stakes are session control, action visibility, permission/approval relay, and "the agent needs you" notifications. This category now has a strong official reference (Remote Control) that sets the visual/notification bar.

The product's Core Value — "faithful progress in my ear" — sits at the intersection. The *narration fidelity* and *voice confirmation relay* are where this product lives or dies; everything else is plumbing, platform-provided, or already proven by Remote Control. The two highest-risk features are therefore the two most central differentiators, not peripheral ones. The competitive bet: Remote Control is **visual + tap-to-approve**; this product is **voice + faithful-narration + voice-approve** — useful precisely when the user's eyes/hands are unavailable (walking, driving, away from any screen).

---

## Feature Landscape

### Table Stakes (Users Expect These)

Missing any of these and the hands-free loop simply does not function or feels broken.

| Feature | Why Expected | Complexity | Notes |
|---------|--------------|------------|-------|
| Drive real `claude` CLI via PTY (spawn, write stdin, read stdout) | Without this there is nothing to control or narrate. Foundation of everything. | MEDIUM | Node `node-pty` / Go `creack/pty` / Python `ptyprocess`. The spawn is easy; the hard part (state detection) is separate rows below. Note: PTY layer can choke on large pastes (>1KB) — sanitize input sent to the session. |
| Spoken-instruction → prompt translation | The entire input side of the loop. User speaks intent, assistant produces a clean prompt for Claude. | MEDIUM | `gemini-3.5-flash` synthesis. Must disambiguate, not just transcribe. Quality bar: a vague spoken sentence becomes an actionable, unambiguous prompt. Risk: over-editing changes user intent. Serenade users report recognition struggles with variable names/underscores — programmer speech is hard; budget for read-back/confirm of the synthesized prompt. |
| Always-listening voice loop with turn-taking | Core interaction model; "hands-free" is meaningless without it. | LOW–MEDIUM | Largely **provided by `gemini-3.1-flash-live-preview`** (server-side VAD, turn-taking). Complexity is integration/streaming plumbing, not building VAD. Benchmarks note Live 3.1 has fast latency but lower turn-take accuracy — budget for tuning. |
| Barge-in / interruption handling | User must be able to cut in while the assistant narrates ("stop", "wait", "no, do X instead"). Eyes-free users rely on this heavily. | LOW–MEDIUM | Gemini Live supports server-side interruption (discards planned audio, transitions to listening). Built-in but needs `activity_handling` config so accidental noise doesn't kill narration mid-sentence. |
| Detect Claude is awaiting a confirmation | The no-auto-approve safety stance is impossible without reliably detecting the prompt state. | HIGH | Parsing interactive TUI output (ANSI, box-drawing, "Do you want to proceed? 1. Yes 2. No") from a PTY. Brittle: Claude's TUI changes between versions. **This is a documented unsolved problem** — open Claude Code issues report it "hangs silently when waiting for interactive approval" and that the prompt "looks the same regardless of state." The single highest-risk parsing task. False negatives = user never asked = unsafe. |
| Surface confirmation to user by voice | Half of the safety contract — user must hear what they're approving. | MEDIUM | Must faithfully convey *what* is being confirmed (e.g. "Claude wants to run `rm -rf build/` — approve?"), not just "Claude needs approval." Depends on confirmation detection + faithful summarization. |
| Relay spoken approval/denial back into the session | The other half — without it the loop deadlocks at every confirmation. | MEDIUM | Map spoken yes/no/"only this once"/"deny" to the correct keystroke/selection in the TUI. Must handle the multi-option menus Claude shows (not just binary). Mis-mapping here is a safety incident. |
| Faithful spoken progress narration (summaries, not verbatim) | THE core value. Without faithful narration the product has no reason to exist. | HIGH | `gemini-3.5-flash` summarizes Claude's reasoning/tool output. "Faithful" = no invented progress, no claiming success that didn't happen, no dropping that an error occurred. Research shows LLM summarizers reliably produce "plausible-but-unsupported inferences" — the central engineering risk. This is the make-or-break feature. See PITFALLS. |
| Detect idle vs. working vs. waiting state | Needed to know when to narrate, when to stay quiet, and when to prompt the user. | HIGH | Three-state machine derived from PTY output cadence + prompt detection. Closely coupled to confirmation detection. **Corroborated as hard:** open Claude Code issues explicitly distinguish "Needs Input" (attention-required) vs "Idle" (just sitting) and note the existing idle hook "fires after every response, causing alert fatigue." Wrong state = narrating nonsense, going silent when needed, or notification spam. |
| Q&A about what Claude did / is doing | Users will immediately ask "wait, why did it do that?" — expected of any conversational narrator. | MEDIUM | `gemini-3.5-flash` over a running transcript/context of the session. Requires retaining session history (not just last line). Must answer from actual session state, not hallucinate. |
| Glanceable phone/tablet web view | Stated surface; voice-only with no visual fallback feels untrustworthy for code. Users will want to *glance* at a diff. Remote Control already sets this expectation. | MEDIUM | Web app served from dev machine, client connects remotely. Minimum contents below. Needs realtime push (WebSocket/SSE). |
| Notification when Claude needs the user | If the user is away and Claude blocks on a confirmation, silence = stalled work the user doesn't know about. | MEDIUM | At minimum an audible voice prompt; ideally a web-push notification/sound even when the view isn't foreground. This is exactly the gap Claude Code Remote Control fills with phone push ("long task finished" / "needs a decision") — table stakes by precedent. Solves the "technically async but emotionally synchronous" hovering problem. |

#### Glanceable web view — minimum contents (table stakes within the table-stakes view)

| Element | Why | Complexity |
|---------|-----|------------|
| Current action / status ("Editing auth.ts", "Running tests", "Waiting for approval") | The single most glanceable signal; answers "what now?" in <1s | LOW |
| Live transcript (voice conversation + key Claude events) | Trust + recovery when narration was missed | MEDIUM |
| Diffs / changed files | Code can't be fully trusted by ear; eyes verify | MEDIUM |
| Confirmation prompt detail (when blocked) | User may want to read the exact command before approving | LOW |
| Progress / activity indicator (working vs idle) | Confirms the loop is alive, not hung | LOW |

### Differentiators (Competitive Advantage)

Where this product competes. Most align directly with Core Value. Crucially, the differentiators are the *voice output side* — exactly what Remote Control (visual/tap) does not do.

| Feature | Value Proposition | Complexity | Notes |
|---------|-------------------|------------|-------|
| **Narration *fidelity* as a first-class, measured quality** | This is the whole product. Remote Control makes you read the screen; the Narrator plugin reads responses verbatim. Faithful, concise, trustworthy *spoken summaries* are the moat. | HIGH | Differentiator only if genuinely faithful. Worth investing in eval/grounding (summary checkable against actual tool output). Anti-hallucination is the core engineering problem, not polish. Literature offers Q-S-E-style detect-and-resolve loops. |
| **Voice confirmation relay with faithful "what am I approving"** | Safe *eyes-free* approval of risky actions is rare and hard. Remote Control requires a tap on a screen; this works while walking/driving. The safety story made hands-free. | HIGH | Combines confirmation detection + faithful summarization + denial mapping. The no-auto-approve stance turns this from a feature into the product's trust contract. Apply risk-tiered "hard stop" framing from HITL voice-agent patterns. |
| **Conversational Q&A grounded in the actual session** | "Why did it choose X?" / "What files changed?" answered accurately while away — turns passive narration into active steering. | MEDIUM | Differentiates from one-way TTS narrators (Aider voice is input-side; Narrator is output-only-verbatim; this is bidirectional understanding). |
| **Project/session switching by voice** | "Switch to the API project" — managing multiple Claude sessions hands-free. Remote Control switches by tap; this by voice. | MEDIUM | Requires multi-session management (below). Voice routing must be unambiguous (confirm target before switching). |
| **Pace/verbosity control by voice** ("brief mode", "tell me more", "skip ahead") | Eyes-free users drown in detail; controllable narration depth is what makes long sessions bearable. | LOW–MEDIUM | Cheap to add on top of summarization; high UX payoff. Strong candidate for v1.x. |
| **Smart narration filtering (narrate what matters, stay quiet otherwise)** | Faithful ≠ narrating every token. Knowing when to speak vs. stay silent is the difference between a co-pilot and a chatterbox — and avoids the "idle hook alert fatigue" failure mode seen in Claude Code. | HIGH | Hard to tune; tightly coupled to state detection. Partial version is table stakes; doing it *well* is a differentiator. |

### Anti-Features (Commonly Requested, Often Problematic — Deliberately NOT v1)

| Feature | Why Requested | Why Problematic | Alternative |
|---------|---------------|-----------------|-------------|
| Auto-approve confirmations (even "safe" ones) | Hands-free purists want zero friction; stopping for every prompt is annoying | Breaks the v1 safety contract; mis-classifying a destructive action as "safe" is a catastrophic, irreversible failure while the user is away. HITL guidance: anything that commits state needs a hard stop, "friction on purpose." | Explicitly out of scope for v1 (per PROJECT.md). Revisit later as a *configurable, user-defined* allowlist policy, never a default. |
| Verbatim read-aloud of terminal output / full diffs | "Just read me everything" feels safe/complete | Token-by-token TTS of ANSI/code is unlistenable, slow, and defeats "faithful *summary*"; users tune out and miss the important parts. **Confirmed by adjacent tools:** voice-coding users report they "still read diffs line by line"; TTS-of-code needs a heavy cleanup pipeline (`settings.json` → "settings dot json", spoken operators/arrows) and is still hard to follow by ear. | Faithful concise summaries + "read me the exact diff for X" on demand (with TTS cleanup) + web view for full text. |
| Wake-word / push-to-talk | Familiar from Siri/Alexa; feels controlled | Contradicts the always-listening, hands-free, away-from-keyboard design; adds friction the product exists to remove | Always-listening with Live-model turn-taking (already the chosen model). Add a voice "mute/pause listening" command instead (Serenade users specifically missed a listening toggle). |
| Native mobile app (iOS/Android) | "A real app" feels more legit; better notifications. Remote Control ships official apps. | Large surface area, app-store overhead, distracts from validating the core loop; out of scope per PROJECT.md | Responsive web app + web push for notifications. Revisit only after PMF. |
| Reimplementing Claude / using the Agent SDK | "We'd get structured events instead of parsing a TUI" (and SDK does expose tool/permission events) | Loses fidelity of the real interactive CLI and its confirmation prompts; explicitly out of scope; turns the product into a different product | Drive the real CLI via PTY (the chosen approach). Mine any structured output the CLI *does* emit (e.g. stream-json / hooks) to *reduce* parsing brittleness without abandoning the real CLI. |
| Multi-user / team collaboration on one session | "Let my teammate listen in too" | Auth, presence, conflict, and turn-arbitration complexity for a single-developer-first product | Single-user v1 (primary user is the developer). Revisit post-PMF. |
| Autonomous error recovery (assistant fixes Claude's stuck state itself) | "If it's stuck, just unstick it" | Acting without the user while away violates the no-auto-action stance; can compound the problem silently | v1: *detect* stuck/error and *notify by voice* ("Claude hit an error and stopped — want me to read it?"). User decides. Recovery stays human-driven. |
| Rich GUI dashboard (charts, timelines, file tree, metrics) | Dashboards look impressive | Effort sink that competes with the voice loop; "glanceable" means minimal, not a full IDE on the phone | Keep the web view to the 5 glanceable elements above. |

---

## Feature Dependencies

```
PTY drive of real claude CLI  (foundation)
    ├──requires──> Idle / working / waiting state detection
    │                   └──requires──> Confirmation detection
    │                                       ├──requires──> Surface confirmation by voice
    │                                       │                   └──requires──> Faithful summarization
    │                                       └──requires──> Relay approval/denial to session
    │
    └──feeds──> Faithful progress narration
                    ├──requires──> Faithful summarization (gemini-3.5-flash)
                    ├──requires──> Idle/working/waiting state detection (when to speak)
                    └──enhances──> Smart narration filtering
                                        └──enhances──> Pace/verbosity control

Always-listening voice loop (gemini-3.1-flash-live-preview)
    ├──provides──> Barge-in / interruption handling
    ├──requires──> Spoken-instruction → prompt translation (input side)
    └──enables──> Conversational Q&A
                      └──requires──> Session history/context retention

Glanceable web view
    ├──requires──> Realtime event stream from session (state + transcript + diffs)
    └──enhances──> Faithful narration (visual fallback for what ears miss)

Multi-session management
    ├──requires──> PTY drive (one per session)
    └──enables──> Project/session switching by voice
                      └──requires──> Notification when Claude needs the user (per-session routing)

Notification when Claude needs the user
    └──requires──> Confirmation detection + waiting-state detection

Auto-approve (ANTI) ──conflicts──> No-auto-approve safety contract (v1)
Verbatim read-aloud (ANTI) ──conflicts──> Faithful summary narration
Wake-word (ANTI) ──conflicts──> Always-listening loop
```

### Dependency Notes

- **Everything requires PTY drive + state detection.** State detection (idle/working/waiting) is the spinal cord: narration needs it to know *when* to speak, confirmations need it to know *when to ask*, notifications need it to know *when the user is needed*. It is foundational and high-risk — the Claude Code issue tracker shows even first-party tooling struggles here. Prioritize and de-risk early (likely a spike).
- **Confirmation detection is the safety keystone.** Surface-by-voice, relay-back, and notify-on-block all depend on it. A false negative (missed confirmation) silently breaks the no-auto-approve guarantee. This single feature carries the project's trust contract.
- **Faithful summarization is a shared dependency** of narration, confirmation surfacing, and Q&A. Its quality (anti-hallucination, grounding) determines whether three different features are trustworthy. Invest once, benefit thrice.
- **The Live model provides** turn-taking, VAD, and barge-in — these are integration tasks, not from-scratch builds. Don't over-budget them; do budget tuning of `activity_handling` so narration isn't killed by stray noise, and account for the lower turn-take accuracy reported for Live 3.1.
- **Q&A requires session history retention**, not just the latest output. The summarizer/narrator pipeline should persist a rolling, structured session context.
- **Project/session switching requires multi-session management first**, and switching must be confirmed by voice to avoid sending an instruction to the wrong project.
- **Conflicts** (auto-approve, verbatim read-aloud, wake-word) are not "later phases" — they actively contradict v1 design choices and should stay out.

---

## MVP Definition

### Launch With (v1 — the full hands-free loop)

The stated v1 target: **speak → Claude works → faithful narration → approve risky steps by voice → done.** Every item below is load-bearing for that loop.

- [ ] **PTY drive of real `claude` CLI** — nothing exists without it
- [ ] **Idle / working / waiting state detection** — the spinal cord; gates narration, confirmation, notification
- [ ] **Confirmation detection** — the safety keystone; no-auto-approve is impossible without it
- [ ] **Surface confirmation by voice (faithful "what am I approving")** — half the safety contract
- [ ] **Relay spoken approval/denial to the session** — the other half; unblocks the loop
- [ ] **Spoken-instruction → prompt translation** — the input side of the loop
- [ ] **Faithful progress narration (summaries, not verbatim)** — THE core value
- [ ] **Always-listening voice loop + barge-in** — the interaction model (mostly Live-model-provided)
- [ ] **Conversational Q&A grounded in session** — users will ask "why?" immediately; one-way narration feels broken
- [ ] **Glanceable web view (current action + transcript + diffs + confirmation detail + activity)** — visual trust/fallback; matches the Remote Control baseline; code can't be fully trusted by ear
- [ ] **Notification when Claude needs the user** — required for genuine away-from-desk use; otherwise the loop silently stalls

### Add After Validation (v1.x)

- [ ] **Pace/verbosity control by voice** — trigger: users report narration is too much / too little (almost certain). Cheap, high payoff.
- [ ] **Smart narration filtering (well-tuned)** — trigger: baseline narration is too chatty or too quiet in practice
- [ ] **Project/session switching by voice** — trigger: a single user is genuinely running multiple sessions; needs multi-session management. (Could be late v1 if multi-session is in scope from the start.)
- [ ] **Multi-session management** — trigger: same as above
- [ ] **Stuck/error detection with voice notify (no auto-recovery)** — trigger: real sessions hit hangs/errors; user wants to be told, not surprised by silence

### Future Consideration (v2+)

- [ ] **Configurable approval allowlist policy** — defer: requires a proven trust model + safe-action classification; v1 deliberately forbids any auto-approve
- [ ] **Native mobile app** — defer: out of scope; only after PMF and if web push proves insufficient
- [ ] **Multi-user / team listen-in** — defer: single-developer product first
- [ ] **Autonomous error recovery** — defer: contradicts the human-in-the-loop stance; only after deep trust is established

---

## Feature Prioritization Matrix

| Feature | User Value | Implementation Cost | Priority |
|---------|------------|---------------------|----------|
| PTY drive of real claude CLI | HIGH | MEDIUM | P1 |
| State detection (idle/working/waiting) | HIGH | HIGH | P1 |
| Confirmation detection | HIGH | HIGH | P1 |
| Surface confirmation by voice | HIGH | MEDIUM | P1 |
| Relay approval/denial to session | HIGH | MEDIUM | P1 |
| Spoken instruction → prompt translation | HIGH | MEDIUM | P1 |
| Faithful progress narration | HIGH | HIGH | P1 |
| Always-listening loop + barge-in | HIGH | LOW–MEDIUM | P1 (mostly platform-provided) |
| Conversational Q&A (grounded) | HIGH | MEDIUM | P1 |
| Glanceable web view (5 elements) | HIGH | MEDIUM | P1 |
| Notification when Claude needs user | HIGH | MEDIUM | P1 |
| Pace/verbosity control | MEDIUM | LOW | P2 |
| Smart narration filtering (tuned) | HIGH | HIGH | P2 |
| Project/session switching by voice | MEDIUM | MEDIUM | P2 |
| Multi-session management | MEDIUM | MEDIUM | P2 |
| Stuck/error detect + notify | MEDIUM | MEDIUM | P2 |
| Configurable approval allowlist | MEDIUM | HIGH | P3 |
| Native mobile app | LOW–MEDIUM | HIGH | P3 |
| Autonomous error recovery | LOW (risky) | HIGH | P3 |

**Priority key:** P1 = must have for launch · P2 = add when possible · P3 = future

---

## Competitor / Adjacent Feature Analysis

The closest direct competitor is **Claude Code Remote Control** (Anthropic, research preview) and third-party mobile control layers (Tactic Remote, CodeAgent Mobile) — but these are **visual + tap-to-approve**, not voice-narrated. Aider voice / Serenade are **input-side** (speak to write code). Narrator is a one-way Claude Code TTS plugin (reads responses aloud verbatim, no understanding/relay). No product does *faithful voice narration of a real CLI over a PTY with voice confirmation relay*.

| Feature | Aider (voice) | Serenade | Claude Code Remote Control / Tactic / CodeAgent Mobile | Narrator (TTS plugin) | Generic voice agents (Gemini Live / LiveKit) | Our Approach |
|---------|---------------|----------|--------------------------------------------------------|------------------------|------------------------------------------------|--------------|
| Spoken instruction → action | Yes (voice → code) | Yes (voice → edits) | Type/tap prompts remotely (not voice) | No | Yes (voice → tool calls) | Yes — voice → synthesized prompt to real CLI |
| Faithful *spoken* progress narration | No (input-focused) | No (command-oriented) | No (you read the screen) | Partial — reads responses *verbatim*, not faithful summary | N/A | **Yes — core differentiator** |
| Confirmation detection + **voice** relay | No | No | Detects + surfaces, but **tap-to-approve** | No | N/A | **Yes — core differentiator + safety contract** |
| Always-listening + barge-in | Partial | Partial | No | No | Yes (platform-provided) | Yes (via gemini-3.1-flash-live-preview) |
| Q&A grounded in the session | Limited | No | Read transcript yourself | No | Generic chat, not session-grounded | Yes — grounded in session state |
| Multi-session / project switch by voice | No | No | Switch sessions in UI (tap) | No | N/A | Yes (P2) |
| Glanceable mobile view | No | No | **Yes — strong** (official mobile app) | No | N/A | Yes — minimal 5-element web view |
| Notify when agent needs you | No | No | **Yes — push** (long task done / needs decision) | No | N/A | Yes — voice + web push |
| No-auto-approve safety stance | N/A | N/A | Enforces permission model remotely | N/A | N/A | **Yes — never auto-approve in v1** |

**Takeaway:** Claude Code Remote Control validates the *demand* (monitor + approve a local session from your phone while away) and sets the table-stakes bar for the **visual** surface and notifications — so the web view and push are expected, not novel. The defensible space is the **voice output side**: faithful *spoken* narration + *voice* approval relay + session-grounded Q&A, all hands-free/eyes-free. Those three are the product; the visual surface is supporting infrastructure that must at least match the Remote Control glanceable baseline. Notably, Remote Control's *visual tap-to-approve* directly competes with *voice approval relay* — the bet is that eyes-free voice approval (walking/driving/away from any screen) is worth the added detection+relay risk.

---

## Sources

**Direct / closest competitors (HIGH relevance)**
- Claude Code Remote Control — official docs (continue local session from phone, approve, push notifications): https://code.claude.com/docs/en/remote-control
- Claude Code Remote Control commentary (permission model enforced remotely, push behavior): https://simonwillison.net/2026/Feb/25/claude-code-remote-control/ , https://www.nxcode.io/resources/news/claude-code-remote-control-mobile-terminal-handoff-guide-2026
- claude-remote-approver — approve permission requests from phone via ntfy: https://github.com/yuuichieguchi/claude-remote-approver
- Tactic Remote — mobile control layer for Claude Code / Codex: https://www.clauderc.com/
- CodeAgent Mobile — control AI coding agents from your phone: https://www.codeagent-mobile.com/
- Async coding-agent workflow UX ("technically async but emotionally synchronous"): https://thebutler.tech/2026-05-03-claude-code-mobile-notifications-async-workflows/

**Adjacent voice-coding tools (MEDIUM relevance)**
- Aider voice-to-code (input-side voice): https://aider.chat/docs/usage/voice.html
- Serenade — speech-to-code, reported limitations (variable names, no listening toggle): https://serenade.ai/ , https://www.toksta.com/products/serenade
- Narrator / "I Gave Claude Code a Voice" — one-way TTS, code cleanup pipeline detail: https://ai.plainenglish.io/i-gave-claude-code-a-voice-e4ac0bc43c6a
- Agent Voice (VS Code full-duplex voice for Copilot agents; commute/eyes-free framing): https://github.com/PlagueHO/agent-voice
- Wispr Flow — voice-to-code / vibe coding: https://wisprflow.ai/vibe-coding

**State detection difficulty (HIGH relevance — corroborates HIGH complexity)**
- Claude Code: silent hang waiting for interactive approval: https://github.com/openclaw/openclaw/issues/28261
- Claude Code: distinguish "Needs Input" vs "Idle": https://github.com/manaflow-ai/cmux/issues/2576
- Claude Code: notification matcher for actually-waiting-for-input (alert fatigue from idle hook): https://github.com/anthropics/claude-code/issues/12048
- Claude Code: visual prompt-state indicators (working/waiting/done/error): https://github.com/anthropics/claude-code/issues/21894

**Voice-agent primitives (HIGH relevance — platform-provided)**
- Gemini Live native audio — barge-in, VAD, server-side interruption, turn-taking: https://cloud.google.com/blog/topics/developers-practitioners/how-to-use-gemini-live-api-native-audio-in-vertex-ai
- Gemini Live interruption/turn-taking tuning: https://dev.to/jxlee007/enhancing-natural-flow-in-gemini-live-testing-interruptions-and-a-proposed-context-layer-43ll
- gemini-3.1-flash-live-preview production voice-call issues (latency/turn-take reliability): https://github.com/google-gemini/cookbook/issues/1197
- LiveKit turn-taking + human-in-the-loop voice-agent pattern (risk-tiered confirmation): https://docs.livekit.io/agents/logic/turns/ , https://livekit.com/blog/human-in-the-loop-voice-agents
- Full-Duplex-Bench-v3 (turn-take/latency benchmarks): https://arxiv.org/pdf/2604.04847

**Faithful summarization / hallucination (MEDIUM relevance — informs the core-value engineering)**
- Hallucination detection & mitigation for faithful summarization (Q-S-E framework): https://www.nature.com/articles/s41598-025-31075-1
- Review of faithfulness metrics for hallucination assessment: https://arxiv.org/pdf/2501.00269
- Dialogue-summarization hallucination trends (plausible-but-unsupported inferences): https://arxiv.org/abs/2406.03487

---
*Feature research for: hands-free voice conductor for the Claude Code CLI*
*Researched: 2026-05-30*
*Confidence: MEDIUM–HIGH — voice-agent primitives and the visual remote-control pattern are well-observed; the voice-narration + voice-approval twist is reasoned from adjacent products (no direct competitor). State-detection difficulty corroborated by first-party issue tracker.*
