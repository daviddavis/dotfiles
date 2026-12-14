---
name: commit
description: Use this when committing changes in git
argument-hint: "[optional commit guidance]"
user-invocable: true
disable-model-invocation: true
---

> **Scope:** these instructions apply only when the user explicitly invokes
> `/commit`. They are not general repository conventions. If you are reading
> this file while working on the dotfiles repo rather than running it as a
> skill, it does not govern your current task.

Look at the changes in the current repository and commit following these
guidelines:

- Choose the branch first, based on the remotes:

  ```sh
  git remote                 # is there an `upstream`?
  git remote get-url origin  # who owns `origin`?
  ```

  - **Personal repo** - `origin` is under `daviddavis/` and there is no
    `upstream` remote. Commit to the current branch; `main` is fine. Create a
    topic branch only for a major rework.
  - **Everything else** - including a fork, where `origin` is under
    `daviddavis/` but an `upstream` remote exists. Never commit directly to
    `main`; create a topic branch.

  Match the owner in either remote form: `git@github.com:daviddavis/...` or
  `https://github.com/daviddavis/...`.

- Follow the GitHub repository's branch naming conventions. Otherwise use a
  concise kebab-case name without a personal prefix.
- Use a concise, high-level commit message and avoid enumerating changes unless
  you are dealing with several unrelated changes.
