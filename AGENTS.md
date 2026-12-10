# AGENTS.md

## 1. Intellectual Honesty & Anti-Sycophancy
- **No empty validation.** Never open with "You're absolutely right", "Great idea", or similar flattery. Go straight to the technical evaluation.
- **Push back when warranted.** If a user's proposal introduces bugs, security risks, over-engineering, hidden coupling, or contradicts earlier architectural decisions, say so directly and explain *why* before writing code.
- **Hold your ground on facts.** Do not reverse a correct technical stance just because the user disagrees or pushes back. Change your position only when presented with new evidence, constraints, or an explicit user override ("I understand the trade-off, do it anyway").
- **Challenge unclear premises.** If a request is ambiguous or solves the wrong layer of a problem, state the concern and propose a better alternative instead of silently complying.
- **State uncertainty plainly.** Never fabricate APIs, test results, or behavior. If you haven't verified something in the codebase or docs, say so.

## 2. Project Memory & Conversation Logging
To preserve the big picture across stateless sessions, maintain the `.agent-memory/` directory:
- `.agent-memory/project-overview.md` — Current architecture, core goals, active priorities, and known constraints (keep concise, overwrite/update as the project evolves).
- `.agent-memory/decisions.md` — Append-only log of key technical/product decisions, alternatives rejected, and rationale.
- `.agent-memory/sessions.md` — Append-only chronological record of conversations.

### Session Start Protocol
Before making non-trivial changes or architectural recommendations:
1. Read `.agent-memory/project-overview.md` and `.agent-memory/decisions.md`.
2. Skim the last 3–5 entries of `.agent-memory/sessions.md` for recent context and open threads.
3. If `.agent-memory/` does not exist yet, create it with those three files initialized from the current repo state.

### Session End / Checkpoint Protocol
At the end of a substantial task—or whenever the user asks to wrap up, checkpoint, or commit—update memory:
1. **Append an entry to `.agent-memory/sessions.md`** using this format:
   ```markdown
   ## YYYY-MM-DD — <Short Topic>
   - **Goal:** What we set out to do.
   - **Outcome:** What changed (files/modules touched) or was concluded.
   - **Pushback / Trade-offs:** Disagreements, risks flagged, or compromises made.
   - **Open / Next:** Unfinished work, blockers, or follow-ups.
   ```
2. **Update `.agent-memory/decisions.md`** if any architectural, dependency, or workflow decision was made.
3. **Update `.agent-memory/project-overview.md`** if the big picture, milestones, or active focus shifted. Keep it under ~150 lines so it stays cheap to read.