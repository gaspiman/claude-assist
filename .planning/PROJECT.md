# claude-assist

## What This Is

A hands-free, voice-driven conversational assistant that lets you control the Claude Code CLI on your projects without touching the keyboard. You speak instructions; the assistant turns them into clear prompts, drives a real `claude` terminal session, watches everything Claude does, and narrates faithful spoken summaries of the reasoning, progress, and decisions back into your ear. A glanceable phone/tablet web view accompanies the voice loop. It is built for a developer who wants to steer Claude while away from the desk.

## Core Value

**Faithful progress in my ear** — at any moment I know what Claude is doing, what it decided, and why, accurately summarized by voice, without ever reading the terminal myself.

## Requirements

### Validated

<!-- Shipped and confirmed valuable. -->

(None yet — ship to validate)

### Active

<!-- Current scope. Building toward these. -->

- [ ] Translate spoken instructions into clear, actionable prompts for Claude to execute
- [ ] Drive a real Claude Code CLI session via PTY (spawn, send input, read live output)
- [ ] Detect when Claude is awaiting a confirmation and surface it to the user by voice
- [ ] Relay the user's spoken approval/denial back into the Claude session to unblock it
- [ ] Read Claude's reasoning output and summaries, understand the important parts, and speak concise faithful summaries back (not verbatim)
- [ ] Answer user questions about the implementation, process, and decisions Claude has taken
- [ ] Always-listening natural voice conversation with turn-taking handled by the Live model
- [ ] Glanceable phone/tablet web view showing session progress/transcript
- [ ] Switch between multiple projects / Claude sessions by voice
- [ ] Use `gemini-3.1-flash-live-preview` for the live conversational layer
- [ ] Use `gemini-3.5-flash` for information processing (summarization, prompt synthesis, decision extraction)

### Out of Scope

<!-- Explicit boundaries. Includes reasoning to prevent re-adding. -->

- Auto-approving Claude confirmations — for v1 every confirmation is surfaced to the user by voice; nothing is auto-approved (safety; may be revisited as a configurable policy later)
- Replacing the Claude Code CLI or using the Agent SDK instead — the assistant drives the real interactive CLI, it does not reimplement it
- Building/training custom voice or LLM models — relies on the specified Gemini models
- Standalone native mobile app — the mobile surface is a web app for v1

## Context

- The assistant sits *between* the developer and Claude Code; Claude remains the executor, the assistant is the conductor/translator/narrator.
- The assistant and the Claude CLI run on the developer's dev machine; the user connects from a phone/tablet web client over the network.
- Driving the real CLI via PTY means parsing interactive terminal output (ANSI sequences), detecting prompt/confirmation states, and knowing when Claude is idle vs. working.
- Two-model split: a low-latency live audio model for conversation, a faster text model for the heavier understanding/summarization work.
- Primary (and initial) user is the developer themselves, used while away from the keyboard.

## Constraints

- **Tech stack**: Live conversation must use `gemini-3.1-flash-live-preview`; processing/summarization must use `gemini-3.5-flash`.
- **Control mechanism**: Must drive the real `claude` CLI through a PTY — not the Agent SDK, not a reimplementation.
- **Interaction**: Hands-free first — always-listening voice with natural turn-taking; the user is away from the keyboard.
- **Surface**: Voice loop plus a phone/tablet web view; assistant + Claude execute on the dev machine, client connects remotely.
- **Safety**: Confirmations are never auto-approved in v1; the user is always asked by voice before risky actions proceed.

## Key Decisions

<!-- Decisions that constrain future work. Add throughout project lifecycle. -->

| Decision | Rationale | Outcome |
|----------|-----------|---------|
| Drive the real Claude CLI via PTY (not Agent SDK) | Preserves full fidelity of the interactive CLI experience and its confirmation prompts | — Pending |
| Always ask the user before any confirmation (no auto-approve) | Safety while hands-free; user stays in control of risky actions | — Pending |
| Phone/tablet web client; assistant + Claude run on dev machine | Enables hands-free, away-from-keyboard use without porting Claude to mobile | — Pending |
| Always-listening with Live-model turn-taking | Truly hands-free; no button or wake word needed | — Pending |
| Two-model split (Live for talk, Flash for processing) | Low latency where it matters, cheaper/faster reasoning for the heavy lifting | — Pending |
| v1 target = full hands-free loop (speak → work → narrate → approve → done) | This is the experience that proves the concept | — Pending |

## Evolution

This document evolves at phase transitions and milestone boundaries.

**After each phase transition** (via `/gsd-transition`):
1. Requirements invalidated? → Move to Out of Scope with reason
2. Requirements validated? → Move to Validated with phase reference
3. New requirements emerged? → Add to Active
4. Decisions to log? → Add to Key Decisions
5. "What This Is" still accurate? → Update if drifted

**After each milestone** (via `/gsd-complete-milestone`):
1. Full review of all sections
2. Core Value check — still the right priority?
3. Audit Out of Scope — reasons still valid?
4. Update Context with current state

---
*Last updated: 2026-05-30 after initialization*
