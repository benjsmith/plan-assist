# <project-name> — charter

`log.md` is the canonical journal. **When this file disagrees with log.md,
log.md wins.** This is the short directive sheet — read first, but it only
distills the journal; it never overrides it.

<!-- Keep this file terse and load-bearing. It changes rarely. Do NOT let
     live/changing status leak in here — that belongs in work-plan.md. The
     build-order table below is the one allowed exception, and it tracks only
     coarse step status. -->

## Hard directives

### DO
- <stable rule the project must follow>

### DO NOT
- <forbidden tech / pattern / shortcut>

## Architecture invariants
- <module boundaries, data flow, non-negotiables that must hold>

## Gotchas
- <hard-won lesson / environment trap worth never relearning>

## Build order — status
<!-- Status markers: ✅ shipped · 🟡 partial · ⏳ queued · ❓ verify -->

| Step | Title | Status |
|---|---|---|
| A | <title> | ⏳ |
| B | <title> | ⏳ |

## Session-history discipline
- **Session-start read order:** charter.md → work-plan.md → log.md (skim recent).
- **Append to log.md** at session end AND before any risky op (`mv` of the
  working dir, `git reset --hard`, force-push, big migration). log.md is a
  write-ahead log for the project's intent — append *before* the risk.
- **log.md is append-only and canonical.** charter.md is a distillation of it;
  if they disagree, log.md wins.
- **Run the heartbeat** on every commit and at session boundaries.
