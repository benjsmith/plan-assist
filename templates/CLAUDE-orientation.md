# Orientation for sessions

This project uses a three-tier planning-docs system. Read in this order at the
start of every session, even if the prompt seems narrow:

1. **charter.md** — hard directives (DO / DO NOT, architecture invariants,
   build-order status). If your approach contradicts charter.md, stop and ask.
2. **work-plan.md** — the current phase, what was just decided, and any
   SESSION HANDOFF block.
3. **log.md** — append-only journal; skim recent entries. **Canonical: if
   charter.md and log.md disagree, log.md wins.**

Append to **log.md** at session end and **before any risky op** (`mv` of the
working dir, `git reset --hard`, force-push, big migration) — it is a
write-ahead log for the project's intent.

Update **work-plan.md** in the same commit as any change. When a phase lands,
fold it into log.md and prune it from work-plan.md.

Run the **heartbeat checklist** on each commit and at session boundaries
(drift · status honesty · journal debt · prune · verify · open questions).
