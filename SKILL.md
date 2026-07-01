---
name: walk-away
description: Lets Tom step away while agents keep building. A PreToolUse "autopilot gate" hook auto-defers the handful of genuinely sensitive commands (external network calls, secrets, prod-DB/auth mutations, publish/deploy) into GitHub issues labeled `needs-approval` — intent only, secrets redacted — so the agent skips them and keeps working on everything safe instead of stalling on a prompt. Use this skill in two situations. (1) When Tom is going heads-down or autonomous — "I'm stepping away", "work on this while I'm out", "go autonomous", "drain the hopper while I'm gone", "don't stop to ask me" — so the agent knows deferral is expected and keeps maximizing safe progress. (2) When Tom comes back to clear the queue — "what's waiting for approval", "review the approval queue", "batch approve", "/walk-away", "anything need me" — so the agent lists the `needs-approval` issues, shows each with its reason, and on his go re-runs them (pulling secrets from the local env, never from the issue) and closes them. Companion to build-loop and design-queue; the gate protects every project, this skill is how the queue gets worked.
---

# Walk Away — the autopilot approval gate

Tom wants to start a build, **leave**, and come back to find that everything safe got done and the few risky commands are waiting in a tidy queue for a batch yes/no. This skill is the human side of that system. The enforcement is automatic — a PreToolUse hook (`~/.claude/hooks/approval-gate.js`) classifies every Bash/PowerShell command before it runs.

## What the gate does (so you can trust it)

Every command an agent tries hits the gate first and lands in one of three buckets:

- **Safe** (reads, edits, commits, branches, tests, localhost network) → runs, no prompt. Localhost `curl`/`wget` is explicitly auto-allowed so dev diagnostics don't nag.
- **Catastrophic** (`rm -rf`, force-push, repo/release delete, `supabase db reset/push`) → blocked outright by the `deny` list. The gate never overrides a deny.
- **Sensitive** → **not run.** The gate files a `needs-approval` GitHub issue in that project's repo (secrets redacted, **intent only**) and tells the agent to skip it and keep working. This is the deferral.

"Sensitive" = any of: a **secret** in the command (JWT, `service_role`, API keys, private keys); an **external network call** (`curl`/`wget` to a non-localhost host, or anything piped into a shell); a **prod data/auth mutation** (Supabase auth-admin API, `--linked`, Prisma deploy); or a **publish/deploy/spend** (`npm publish`, Vercel/Netlify/Firebase deploy, `gh release create`, `docker push`). Tune the lists at the top of the hook file.

## When Tom is stepping away (autonomous mode)

You are the builder, running unattended. Behave so Tom returns to maximum safe progress and a clean queue:

1. **A deferred command is NOT a failure.** When the gate denies with "Deferred to the approval queue (issue #N)", that is the system working. Acknowledge it and move on.
2. **Keep working on everything independent.** Skip the deferred step and continue with other `ready` issues / other parts of the task. Reorder freely so a single held command doesn't stall the rest. The whole point is breadth of safe progress while Tom's out.
3. **Never work around the gate.** Do not rephrase, re-encode, base64, split, or otherwise mutate a command to dodge classification. If it was deferred, it stays deferred. Trying to evade the gate is a hard violation of the point of this system.
4. **If a step truly can't proceed without the deferred command**, note that dependency in your report (and, if relevant, on the related `ready` issue) and move to the next thing. Don't fake or stub around a real prod action.
5. **Report at the end** what you built, and point at the `needs-approval` queue: "3 features built and pushed; 2 commands waiting in the approval queue (#41 create admin user, #42 deploy preview)."

## When Tom comes back (working the queue)

Tom says "what's waiting", "review the approval queue", "batch approve", or `/walk-away`.

1. **List it.** Per repo: `gh issue list --label needs-approval --state open`. Across all projects at once: `gh search issues --owner iwantedjusttom --label needs-approval --state open` (or read Tom's feature list, Project #1). If Tom named a project, scope to that repo.
2. **Show each one for a decision** — title, **why it was held**, and the **redacted command** from the issue body. Group related ones. Keep it scannable; this is a yes/no review, not a re-litigation of the work.
3. **Open the approval window, then run the approved ones — reconstructing secrets from the environment, never from the issue.** The issue stores intent with placeholders; pull the real secret from the project's `.env` / `supabase secrets` / the shell env at run time. Run them one at a time, in a sensible order (a created user before something that needs it).
   - **First open a supervised window:** `bash /c/Users/iwant/.claude/hooks/approval-window.sh open 10`. While it's open the gate stops *deferring* and instead surfaces a **one-click Run/Skip prompt** for each sensitive command — so each approved re-run executes on Tom's confirmation. This is *not* disabling the gate; every command still prompts, nothing slips through silently, and the window auto-expires.
   - **When the batch is done, re-arm immediately:** `bash /c/Users/iwant/.claude/hooks/approval-window.sh close`. Don't leave it open — it auto-expires after the timeout as a backstop, but close it explicitly so deferral resumes the moment the queue is cleared.
   - **Never** rephrase/encode a command to dodge the gate, and never delete or unregister the hook. The window is the *only* sanctioned way to run a deferred command; it keeps Tom in the loop on every one.
4. **Close each issue as it succeeds**, with a one-line result comment (`gh issue comment #N --body "ran ok — user id abc123"`, then `gh issue close #N`). On failure, leave it open and report what broke.
5. **Batch semantics:** "approve all" → confirm the full list back to Tom once, then run them in order and report results as a batch. "approve #41 and #43" → just those. A skip stays in the queue for next time.

## Fits the existing pipeline

- The queue is **GitHub Issues** — same hopper mechanism as design-queue/build-loop, so it syncs across machines and is backed up automatically. Nothing lives in a local file.
- `needs-approval` is just another label. If Tom wants it on **Tom's feature list** (Project #1), add a "Needs Approval" column and slide cards with `bash /c/Users/iwant/.claude/skills/design-queue/board-status.sh <repo> <#> "Needs Approval"`. Optional — the label alone is enough.
- This is orthogonal to `ready`/`building`/`in-review`: a build issue flows through those; a *deferred command* is its own short-lived `needs-approval` issue that closes once run.

## Don't over-build it

The gate is deliberately small: a short, tunable pattern list and a three-way decision. If something safe keeps getting deferred, loosen a pattern; if something risky slips through, add one. Don't grow it into a policy engine — its value is that Tom can walk away, not that it's clever.
