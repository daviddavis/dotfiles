# Agent instructions

## Git workflow

- Do not commit or push unless explicitly instructed. Permission to commit
  does not imply permission to push.
- Make commits on `main` unless the user requests a different branch.
- If another branch is checked out, ask before switching or committing.
- Never discard unrelated changes, amend commits, or rewrite history
  without explicit permission.
- Stage only files relevant to the requested change.

## Security review

Before every commit, review the full staged diff for:
- Secrets: tokens, passwords, private keys, and credentials.
- Sensitive personal or infrastructure details accidentally added to configs.
- Unsafe shell commands, quoting issues, overly broad permissions, and
  untrusted downloads or code execution.

If a concern is found, stop and resolve it with the user before committing.
Do not reproduce secrets in logs, comments, or responses.

## Repository conventions

- Consider both Linux and macOS compatibility when changing shared config.
- Keep machine-specific settings and secrets in local, untracked files.
- Keep text concise and avoid unnecessary comments.

## Validation

- Run relevant syntax checks and tests when available.
- Run `git diff --check` and inspect the final diff.
- Report what changed, what was checked, and any remaining concerns.
