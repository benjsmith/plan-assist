# Heartbeat — periodic drift check

A cheap recurring check that flags when the planning docs have drifted from
reality, so corrections stay small and continuous. From the agent-framework
"heartbeat" pattern (MemGPT/Letta-style self-triggering). **Keep it cheap** —
it's normally a one-line no-op ("in sync, on-phase"). The value is *frequency*,
not depth. If it becomes a chore it gets skipped, and then the docs rot.

## Cadence (activity-based, not wall-clock)

- **Every commit** (or every K commits) — the primary checkpoint.
- **Session start and end.**
- **Before any risky op** (`mv` of working dir, `git reset --hard`, force-push,
  big migration) — already required by the discipline.
- *(Optional)* a wall-clock tick for long autonomous runs (cron / `/loop`).

## The checklist

1. **Drift** — does `work-plan.md`'s active phase match what you're doing?
2. **Status honesty** — any `charter.md` build-order marker stale (⏳ but
   shipped, ✅ but broken)? The exact failure this system prevents.
3. **Journal debt** — any decision/gotcha unrecorded? Append to `log.md` now.
4. **Prune** — is `work-plan.md` over ~250 lines? Fold landed phases into
   `log.md` and trim.
5. **Verify** — periodically run build / tests / smoke.
6. **Open questions** — any in `log.md` gone stale?

Output a single line unless a check fires; then stop and fix that one thing.

---

## Implementation options

**1. Skill-baked (default, zero config).** The skill runs the checklist at the
cadences above. Nothing to install — sufficient for most interactive work.

**2. Hook-enforced.** Add to `.claude/settings.json` so the reminder is injected
automatically, not reliant on memory.

A `Stop` hook fires at every session boundary:

```json
{
  "hooks": {
    "Stop": [
      {
        "matcher": "*",
        "hooks": [
          {
            "type": "command",
            "command": "printf 'HEARTBEAT: run the plan-assist checklist before stopping — drift · status honesty · journal debt · prune · verify · open questions. Append a dated log.md entry if there is journal debt.\\n'"
          }
        ]
      }
    ]
  }
}
```

A `PostToolUse` hook fires on commits (greps the Bash command on stdin):

```json
{
  "hooks": {
    "PostToolUse": [
      {
        "matcher": "Bash",
        "hooks": [
          {
            "type": "command",
            "command": "jq -e '.tool_input.command | test(\"git +commit\")' >/dev/null 2>&1 && printf 'HEARTBEAT (commit): plan-assist checklist — work-plan.md active phase still right? stale build-order markers in charter.md? journal debt for log.md? work-plan.md over ~250 lines?\\n' || true"
          }
        ]
      }
    ]
  }
}
```

**3. Scheduled.** For long unattended runs, schedule a wall-clock wakeup (cron /
`/loop`) to re-run the checklist. Only when no human is present to hit the
natural triggers.
