---
name: hunk-review
description: Drive a live Hunk terminal diff review session. Inspects the open review, navigates to files, hunks, and exact lines, reloads session contents, and leaves inline comments and attention marks. Use when the user has Hunk open or asks to walk through a changeset in Hunk.
---

# Hunk Review

[Hunk](https://hunk.dev) is a terminal diff viewer for reviewing agent-authored
changesets. It ships its own agent instructions inside the binary, so they always
match the installed version. Load them before doing anything else:

```sh
hunk skill show hunk-review
```

Follow what that prints. The notes below cover only what it cannot know about
this setup.

- Hunk is installed by mise, pinned in `config/mise/config.toml` in the dotfiles
  repo. If `hunk` is not on `PATH`, ask the user to run `mise install`; do not
  install it another way.
- mise owns updates, so `hunk update` only prints the command that would do it.
  Updates ride along with `mise upgrade` in `bin/update-dotfiles`.
- The TUI belongs to the user. Do not run `hunk diff`, `hunk show`, or any other
  interactive command yourself; drive the open session with `hunk session ...`.
  If `hunk session list` is empty, ask the user to start a review and wait.
- Agent notes are hidden until the user presses `a`. Pass `--focus` on the first
  note you leave so they see it.
- Notes live only in the session. Nothing is written to git or synced to GitHub,
  so never treat a Hunk comment as a durable record. For review that has to
  persist, use the `review-pr` and `address` skills instead.

To build a Hunk extension rather than review with one, run
`hunk skill show hunk-extensions` for the other bundled skill.
