---
name: investigate
description: Debug an issue read-only and report the root cause without fixing it
argument-hint: "issue description, error, or URL"
user-invocable: true
disable-model-invocation: true
---

> **Scope:** these instructions apply only when the user explicitly invokes
> `/investigate`. They are not general repository conventions.

Find out why something is broken and report it. Do not fix it. If the user has
not described an issue, ask for one before doing anything else.

## Read-only rules

- Do not change the system under investigation: no edits to project files,
  config, dependencies, branches, commits, services, databases, or remote
  state, including issue or PR comments.
- Running code is fine when its effects are local and disposable, such as a
  focused test or a reproduction. Check what a command does before running it.
- Put scratch scripts, logs, and patched copies in a temporary directory
  outside the repository. To test a change to the code, use a copy there.
- If the next useful step would break these rules, such as restarting a service
  or adding logging to a deployed app, describe it and ask first.
- Do not apply a fix, however small or obvious. Approval to fix must come from
  the user after the report.

## Steps

1. **Define the problem.** Establish the expected behavior, the actual
   behavior, and when it happens. Ask only for details you cannot find
   yourself.
2. **Gather evidence.** Read the full error, the relevant code, logs, config,
   and recent history. Read applicable repository guidance such as `AGENTS.md`.
3. **Reproduce it** with the smallest case you can, if the rules allow. If you
   cannot, say why and continue from the available evidence.
4. **Test hypotheses.** List the plausible causes, then look for evidence that
   would rule each one out, starting with the likeliest or cheapest to check.
   Do not settle on the first explanation that fits.
5. **Trace to the root cause.** Continue past the line that fails to the reason
   it fails. Confirm that the cause accounts for every symptom.
6. **Clean up.** Remove temporary files you do not cite in the report, stop
   processes you started, and check that `git status` matches where you began.

Stop when the cause is confirmed, or when further progress needs access,
information, or an action you do not have.

## Report

```markdown
## Cause

What is wrong and why, citing `path/to/file.ext:line`.
Confidence: confirmed, likely, or unknown.

## Evidence

- What you observed and how, including reproduction steps if you have them.
- Alternatives you ruled out, and what ruled them out.

## Suggested fix

The direction of the fix and any risks, without a full patch.

## Open questions

- What is still unverified, and what would settle it.
```

Use `confirmed` only if you reproduced the issue or observed the cause
directly. If the cause is unknown, say so and give the leading hypotheses
instead of presenting a guess as the answer. Omit open questions if there are
none. Never include secrets or sensitive data found along the way.

End after the report and wait for the user.
