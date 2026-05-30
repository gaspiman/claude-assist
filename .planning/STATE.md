# Project State: claude-assist

**Last updated:** 2026-05-30
**Current focus:** Roadmap complete — ready to plan Phase 1 (Grounded Text Control Loop)

## Project Reference

**Core value:** Faithful progress in my ear — at any moment I know what Claude is doing, decided, and why, accurately summarized by voice, without reading the terminal.
**Current milestone:** v1 — full hands-free loop (speak → work → narrate → approve → done) across multiple projects

## Current Position

**Phase:** 1 - Grounded Text Control Loop
**Plan:** Not started
**Status:** Not started

## Progress

```
Phase 1: Grounded Text Control Loop          [░░░░░░░░░░] 0%
Phase 2: Hands-Free Voice Loop               [░░░░░░░░░░] 0%
Phase 3: Remote Web Client & Secured Transport [░░░░░░░░░░] 0%
Phase 4: Multi-Session Switching & Hardening [░░░░░░░░░░] 0%
```

**Overall:** 0/4 phases complete

## Performance Metrics

- Phases defined: 4
- v1 requirements: 28 (28 mapped, 0 orphaned)
- Granularity: coarse
- Mode: mvp (vertical slices) / yolo

## Accumulated Context

### Key Decisions

- Build as vertical MVP slices, not horizontal layers — each phase ships a working capability.
- Front-load risk: Phase 1 de-risks the control track (PTY + hooks state/confirmation detection + grounded narration) entirely in text, with zero audio.
- Hooks-first state/approval (UserPromptSubmit / PreToolUse / PermissionRequest / Stop); ANSI screen-diff is a content/fallback path, never the source of truth.
- Never auto-approve and never silently drop — every confirmation is routed to the user; a watchdog breaks silence on hangs.
- Orchestrator is treated as an RCE endpoint: auth + TLS are Phase 3 exit criteria, not later hardening.

### Active Todos

- [ ] Phase 1: Resolve the structured-channel-vs-PTY decision (hooks vs `--output-format stream-json` vs session JSONL transcript) before writing narration/confirmation logic.
- [ ] Phase 1: Confirm whether a hook can hold its response open for a voice/typed approval round-trip, or whether it is `ask` → observe next `PermissionRequest`.
- [ ] Phase 1: Build a narration fidelity replay-diff harness as a phase exit criterion.
- [ ] Phase 2: Verify `gemini-3.1-flash-live-preview` Live config (audio sample rates, VAD/turn schema) and `gemini-3.5-flash` model id; abstract behind an interface with a fallback.
- [ ] Phase 2: Test echo/barge-in on a real phone-on-speaker, not desktop+headphones.

### Blockers

None.

## Session Continuity

Roadmap, requirements, and research are written to `.planning/`. Next action: `/gsd-plan-phase 1` to decompose Phase 1 (Grounded Text Control Loop) into executable plans. Phase 1 is the highest-risk, load-bearing phase — the structured-channel decision and confirmation state machine must be settled here.

---
*Last updated: 2026-05-30*
