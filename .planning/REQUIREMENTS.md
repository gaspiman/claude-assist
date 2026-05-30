# Requirements: claude-assist

**Defined:** 2026-05-30
**Core Value:** Faithful progress in my ear — at any moment I know what Claude is doing, decided, and why, accurately summarized by voice, without reading the terminal.

## v1 Requirements

Requirements for the initial release. v1 target: the full hands-free loop — speak a task → Claude works → faithful narration → approve risky steps by voice → done — across multiple projects.

### CLI Control

- [ ] **CLI-01**: User can have the assistant drive the real `claude` CLI in a PTY (spawn a session, send input, read live output)
- [ ] **CLI-02**: Assistant detects Claude's state (working / idle / awaiting input) reliably
- [ ] **CLI-03**: Assistant captures Claude's reasoning output and result summaries as ground truth for processing

### Confirmation Safety

- [ ] **CONF-01**: Assistant detects when Claude is awaiting a manual confirmation
- [ ] **CONF-02**: Assistant surfaces the pending confirmation to the user by voice (what Claude wants to do)
- [ ] **CONF-03**: Assistant relays the user's spoken approval/denial back into the Claude session to unblock it
- [ ] **CONF-04**: Assistant never auto-approves — every confirmation requires an explicit user response
- [ ] **CONF-05**: Assistant never silently drops a confirmation — a hang is always announced (watchdog breaks silence)

### Instruction Translation

- [ ] **INST-01**: User can speak an instruction and the assistant turns it into a clear, actionable prompt for Claude
- [ ] **INST-02**: Assistant reads back the synthesized prompt for confirmation when the instruction is ambiguous or destructive, before sending

### Narration

- [ ] **NARR-01**: Assistant speaks faithful, concise summaries of Claude's reasoning and progress (not verbatim)
- [ ] **NARR-02**: Every spoken claim is grounded in real captured output (no hallucinated or invented progress)
- [ ] **NARR-03**: Assistant announces task completion and key milestones by voice

### Q&A

- [ ] **QNA-01**: User can ask questions by voice about the implementation, process, and decisions Claude took, and get grounded answers
- [ ] **QNA-02**: User can ask the assistant to read the exact diff / exact output on demand

### Voice Loop

- [ ] **VOICE-01**: User can talk to the assistant in an always-listening loop with natural turn-taking (Gemini Live)
- [ ] **VOICE-02**: User can interrupt (barge-in) the assistant mid-speech and be heard
- [ ] **VOICE-03**: Assistant does not talk over the user or echo/talk over itself

### Web View

- [ ] **WEB-01**: User can glance at the current action / session status on a phone/tablet web view
- [ ] **WEB-02**: User can see a live transcript of the conversation and Claude's activity
- [ ] **WEB-03**: User can see diffs / file changes Claude made
- [ ] **WEB-04**: User can see task/phase progress
- [ ] **WEB-05**: User is notified/alerted (audibly + visually) when Claude needs input

### Multi-Session

- [ ] **SESS-01**: User can manage multiple projects/Claude sessions
- [ ] **SESS-02**: User can switch the active project/session by voice
- [ ] **SESS-03**: Assistant confirms the active project on switch to avoid acting on the wrong one

### Connectivity & Security

- [ ] **CONN-01**: User can connect from a phone/tablet web client to the dev-machine orchestrator over the network
- [ ] **CONN-02**: Audio flows as low-latency duplex between client and orchestrator
- [ ] **CONN-03**: Access to the orchestrator is authenticated and encrypted (it can trigger shell actions — treat as an RCE endpoint)

## v2 Requirements

Deferred to a future release. Tracked but not in the current roadmap.

### Confirmation Policy

- **POL-01**: Configurable auto-approve policy (auto-approve safe actions, ask on risky)
- **POL-02**: Mapping spoken approval to multi-option confirmation menus ("yes and don't ask again", "edit", etc.)

### Resilience

- **RES-01**: Audio session resumption + context compression for long tasks (Gemini Live ~10–15 min limits)
- **RES-02**: Graceful reconnection that re-surfaces any missed confirmation after a dropped call

## Out of Scope

| Feature | Reason |
|---------|--------|
| Verbatim read-aloud of all code/diffs | Unlistenable; summaries + on-demand exact-diff + web view cover it |
| Auto-approving confirmations | Explicit v1 safety stance (deferred as configurable policy in v2) |
| Claude Agent SDK / reimplementing the CLI | Constraint: drive the real interactive `claude` CLI via PTY |
| Standalone native mobile app | Web client is sufficient for v1 |
| Custom voice/LLM models | Use the specified Gemini models |

## Traceability

Which phases cover which requirements. Updated during roadmap creation.

| Requirement | Phase | Status |
|-------------|-------|--------|
| CLI-01 | Phase 1 | Pending |
| CLI-02 | Phase 1 | Pending |
| CLI-03 | Phase 1 | Pending |
| CONF-01 | Phase 1 | Pending |
| CONF-03 | Phase 1 | Pending |
| CONF-04 | Phase 1 | Pending |
| CONF-05 | Phase 1 | Pending |
| INST-01 | Phase 1 | Pending |
| INST-02 | Phase 1 | Pending |
| NARR-01 | Phase 1 | Pending |
| NARR-02 | Phase 1 | Pending |
| NARR-03 | Phase 1 | Pending |
| QNA-01 | Phase 1 | Pending |
| QNA-02 | Phase 1 | Pending |
| VOICE-01 | Phase 2 | Pending |
| VOICE-02 | Phase 2 | Pending |
| VOICE-03 | Phase 2 | Pending |
| CONF-02 | Phase 2 | Pending |
| CONN-02 | Phase 2 | Pending |
| WEB-01 | Phase 3 | Pending |
| WEB-02 | Phase 3 | Pending |
| WEB-03 | Phase 3 | Pending |
| WEB-04 | Phase 3 | Pending |
| WEB-05 | Phase 3 | Pending |
| CONN-01 | Phase 3 | Pending |
| CONN-03 | Phase 3 | Pending |
| SESS-01 | Phase 4 | Pending |
| SESS-02 | Phase 4 | Pending |
| SESS-03 | Phase 4 | Pending |

**Coverage:**
- v1 requirements: 28 total
- Mapped to phases: 28 ✓
- Unmapped: 0 ✓

---
*Requirements defined: 2026-05-30*
*Last updated: 2026-05-30 after roadmap creation*
