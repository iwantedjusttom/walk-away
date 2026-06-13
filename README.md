# walk-away

Lets you **step away while agents keep building**.

A `PreToolUse` "autopilot gate" hook auto-defers the handful of genuinely sensitive commands — external network calls, secrets, prod-DB/auth mutations, publish/deploy — into GitHub issues labeled `needs-approval` (intent only, secrets redacted). The agent skips them and keeps working on everything safe instead of stalling on a prompt.

## Two modes

1. **Going heads-down / autonomous** — "I'm stepping away", "work on this while I'm out", "go autonomous", "drain the hopper while I'm gone", "don't stop to ask me". The agent knows deferral is expected and maximizes safe progress.
2. **Clearing the queue on return** — "what's waiting for approval", "review the approval queue", "batch approve", `/walk-away`, "anything need me". It lists the `needs-approval` issues with each reason, and on your go re-runs them (pulling secrets from the local env, **never** from the issue) and closes them.

## Companions

**build-loop** and **design-queue**. The gate protects every project; this skill is how the queue gets worked.

## Install

```powershell
git clone https://github.com/iwantedjusttom/walk-away.git
New-Item -ItemType Junction -Path "$HOME\.claude\skills\walk-away" -Target "<path>\walk-away"
```

> Note: this skill installs a hook. Review `SKILL.md` and the hook config before relying on it to gate sensitive commands.
