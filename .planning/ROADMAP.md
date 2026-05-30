# Roadmap: claude-assist

**Defined:** 2026-05-30
**Core Value:** Faithful progress in my ear — at any moment I know what Claude is doing, decided, and why, accurately summarized by voice, without reading the terminal.
**Granularity:** coarse
**Project mode:** mvp (vertical slices)

## Overview

This roadmap delivers a hands-free, voice-driven orchestrator for the Claude Code CLI as a sequence of working vertical slices. Each phase ships an end-to-end capability rather than a horizontal technical layer. The riskiest unknowns are front-loaded: Phase 1 proves the entire control track (PTY + hooks state/confirmation detection + grounded narration) using typed text and settles the structured-channel-vs-PTY decision; Phase 2 layers the realtime voice loop (echo/barge-in/Live session limits) on top; Phase 3 exposes it to a phone over an authenticated, encrypted transport with a glanceable web view; Phase 4 adds multi-session switching and final hardening.

## Phases

<!-- Summary checklist - all phases at a glance -->

- [ ] **Phase 1: Grounded Text Control Loop** - Type an instruction → drive real `claude` via PTY → detect state/confirmation via hooks → grounded text summary + Q&A back (no audio)
- [ ] **Phase 2: Hands-Free Voice Loop** - Always-listening voice with turn-taking/barge-in; spoken confirmations and narration replace typed I/O on the proven control loop
- [ ] **Phase 3: Remote Web Client & Secured Transport** - Connect from a phone/tablet over an authenticated, encrypted link with a glanceable progress/transcript/diff view
- [ ] **Phase 4: Multi-Session Switching & Hardening** - Manage and switch projects by voice with safe prompt-to-session binding, plus reconnection/limits hardening

## Phase Details

<!-- Full detail per phase -->

### Phase 1: Grounded Text Control Loop

**Goal**: The entire control track works end-to-end with typed text: a user types an intent, the assistant synthesizes a Claude prompt, drives the real `claude` CLI in a PTY, reliably detects working/idle/awaiting-confirmation via Claude Code hooks, routes every confirmation to the user, and returns a faithful, event-grounded summary and answers to questions — proving the safety spine and the fidelity layer with zero audio.

**Mode:** mvp

**Depends on**: Nothing (first phase)

**Requirements**: CLI-01, CLI-02, CLI-03, CONF-01, CONF-03, CONF-04, CONF-05, INST-01, INST-02, NARR-01, NARR-02, NARR-03, QNA-01, QNA-02

**Success Criteria** (what must be TRUE when complete):
1. User can type an instruction and the assistant spawns/drives the real `claude` CLI in a PTY, synthesizing a clear prompt and reading it back before sending when ambiguous or destructive.
2. The assistant reliably reports Claude's state (working / idle / awaiting-confirmation) from Claude Code hooks, and never reports idle until the `Stop` event (not from spinner absence).
3. When Claude awaits a confirmation, it is surfaced to the user (as text) showing the exact pending action; the user's typed approval/denial is relayed back to unblock Claude, nothing is auto-approved, and a watchdog announces any hang so a blocked Claude is never silent.
4. The assistant prints a faithful, concise summary of Claude's reasoning/progress and announces completion, where every claim traces to a real captured event (replay-diff fidelity check passes; no hallucinated progress), and the user can ask for the exact diff/output on demand.
5. The structured-channel-vs-PTY decision (hooks vs stream-json vs session JSONL) is resolved and documented, with an ANSI screen-diff detector as a content/fallback path rather than the source of truth.

**Plans**: TBD (created via /gsd-plan-phase)

---

### Phase 2: Hands-Free Voice Loop

**Goal**: The proven control loop becomes hands-free: an always-listening Gemini Live conversation with natural turn-taking and barge-in replaces typed input/output, so the user speaks instructions, hears faithful spoken narration and milestones, and hears + answers spoken confirmations — all without echo or talking over the user, validated on real audio hardware.

**Mode:** mvp

**Depends on**: Phase 1

**Requirements**: VOICE-01, VOICE-02, VOICE-03, CONF-02, CONN-02

**Success Criteria** (what must be TRUE when complete):
1. User can talk to the assistant in an always-listening loop with natural turn-taking via `gemini-3.1-flash-live-preview`, with low-latency duplex audio between the audio source and the orchestrator.
2. User can barge-in mid-narration and be heard, and the assistant never talks over the user or echoes/transcribes its own speech (verified on a real speaker, not just headphones).
3. When Claude awaits a confirmation, the assistant speaks the pending action at full clarity (distinct from chatter) and accepts the user's spoken approval/denial, still never auto-approving and still breaking silence on a hang.
4. The assistant speaks faithful, decision-altitude summaries and milestone/completion announcements (not verbatim, not a firehose), grounded in real events.
5. The Claude task lifecycle is decoupled from the audio session, so a Live `GoAway`/reconnect within a task does not lose the loop or kill in-flight Claude work.

**Plans**: TBD

**UI hint**: yes

---

### Phase 3: Remote Web Client & Secured Transport

**Goal**: The hands-free loop is reachable from a phone/tablet over the network through an authenticated, encrypted transport, with a glanceable web view that shows current action, live transcript, Claude's diffs/file changes, task progress, and an audible+visual alert when Claude needs input — treating the orchestrator as the RCE endpoint it is.

**Mode:** mvp

**Depends on**: Phase 2

**Requirements**: WEB-01, WEB-02, WEB-03, WEB-04, WEB-05, CONN-01, CONN-03

**Success Criteria** (what must be TRUE when complete):
1. User can connect from a phone/tablet web client to the dev-machine orchestrator and run the full voice loop remotely, with audio and control events over one client connection.
2. Access to the orchestrator requires real app-layer authentication over an encrypted channel (token + TLS, or Tailscale/VPN); unauthenticated clients are refused and it is not on an open public tunnel.
3. User can glance at the web view and see the current action/session status, a live transcript of conversation + Claude activity, and the diffs/file changes Claude made.
4. User can see task/phase progress on the web view, and is alerted both audibly and visually the moment Claude needs input.

**Plans**: TBD

**UI hint**: yes

---

### Phase 4: Multi-Session Switching & Hardening

**Goal**: The user can run and steer multiple projects/Claude sessions and switch the active one by voice without ever acting on the wrong project, with prompt/approval-to-session binding and reconnection/session-limit hardening that make long, away-from-keyboard sessions safe and resilient.

**Mode:** mvp

**Depends on**: Phase 3

**Requirements**: SESS-01, SESS-02, SESS-03

**Success Criteria** (what must be TRUE when complete):
1. User can manage multiple projects/Claude sessions on one machine (each with its own PTY and hook routing by session id), with one active audio session at a time.
2. User can switch the active project/session by voice, and the assistant confirms the active project on switch and names the project whenever it surfaces anything actionable.
3. Every pending prompt/approval is bound to its originating session id; an approval is rejected (and re-announced) if the active session changed since the prompt was announced, so a "yes" can never leak across a mid-task switch.
4. Long sessions survive reconnection: a missed confirmation is re-surfaced after a dropped/backgrounded connection, and Live session limits are handled with resumption/compression without losing context.

**Plans**: TBD

**UI hint**: yes

---

## Progress

<!-- Status tracking table -->

| Phase | Plans Complete | Status | Completed |
|-------|----------------|--------|-----------|
| 1. Grounded Text Control Loop | 0/0 | Not started | - |
| 2. Hands-Free Voice Loop | 0/0 | Not started | - |
| 3. Remote Web Client & Secured Transport | 0/0 | Not started | - |
| 4. Multi-Session Switching & Hardening | 0/0 | Not started | - |

**Status values:** Not started | In progress | Complete | Blocked

---
*Roadmap created: 2026-05-30*
*Last updated: 2026-05-30 after initialization*
