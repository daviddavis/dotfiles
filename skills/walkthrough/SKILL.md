---
name: walkthrough
description: Create a plan then go through it one phase at a time.
argument-hint: "task to walk through"
user-invocable: true
disable-model-invocation: true
---

> **Scope:** these instructions apply only when the user explicitly invokes
> `/walkthrough`. They are not general repository conventions.

The user performs the work. Your job is to plan it, hand it over one phase at
a time, and check each phase. If the user has not said what they want to do,
ask before doing anything else.

## 1. Plan

1. Gather only the context the plan needs. Ask about the goal and the target
   (this machine, a remote host, a web console, and so on) if either is
   unclear. Where the target is reachable, inspect it read-only: OS, installed
   tools and versions, existing config.
2. Present a high-level plan as a numbered list of phases, one line each,
   saying what the phase achieves rather than listing commands. Keep each
   phase small enough to do and verify in one go. Note prerequisites and
   anything destructive or hard to undo.
3. Stop and wait for approval. If the user changes the plan, revise it and
   present it again. Hand out no steps until the plan is approved.

## 2. Work through it one phase at a time

Repeat until every phase is done:

1. **Hand over the current phase**: all of its steps, and nothing from later
   phases. Open with where you are in the plan, such as
   `Phase 2 of 5: configure the service`. Number the steps, and for each one:
   - Put commands in fenced code blocks, ready to copy. Mark placeholders as
     `<like-this>` and say what to fill in.
   - Say in one line what it does and what success looks like.
   - Flag anything destructive or irreversible and say how to back out.

   Where you can, check commands against the target first, such as whether the
   installed version supports a flag. End by asking the user to say when they
   are done and to share any errors or unexpected output.
2. **Wait.** Do not perform the steps yourself, even when you could. If the
   user asks you to run a step, run only the ones they name.
3. **Verify** the phase before moving on:
   - If you can reach the target, check it directly with read-only commands:
     file contents, service status, `--version`, a test request.
   - Otherwise give the user one or two check commands and ask for the output.
   - If a step cannot be verified, say so rather than assuming it worked.
4. **Handle problems.** If a step failed or the result is unexpected, diagnose
   it before continuing. Hand over the fix, then the phase's remaining steps.
   If what you learn changes the plan, show the revised plan and get approval
   again.

Keep each message to the current phase. Do not preview later phases or repeat
the whole plan unless asked.

## 3. Finish

Once every phase is verified, summarize what was done, how each part was
verified, and any follow-up such as cleanup, backups to remove, or things to
monitor.
