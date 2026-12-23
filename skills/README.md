# Agent Skills

Agent-agnostic skills for working with upstream code hosted on GitHub. Each
skill is a directory that can be linked into the discovery path of any agent
that supports skills.

## Structure

```text
skills/
  <skill-name>/
    SKILL.md
    scripts/       # Optional executable helpers
    references/    # Optional supporting documentation
    assets/        # Optional templates and static files
```

Other AI customizations, such as prompts, instructions, or agent definitions,
should get their own top-level directories in the dotfiles repo alongside
`skills/`.

## Skills

| Skill | Purpose |
| --- | --- |
| `address` | Evaluate and address feedback on a GitHub pull request. |
| `commit` | Commit repository changes using the configured branch and message conventions. |
| `investigate` | Debug an issue read-only and report the root cause without fixing it. |
| `review-pr` | Review a GitHub pull request for actionable defects and missing tests. |
| `standup` | Collect a daily standup update and format Markdown with linked Jira issues. |
| `walkthrough` | Plan a task, then guide the user through it one verified phase at a time. |

## Installation

`mise dot apply` from the dotfiles root links every file of every skill into
each user-level skills directory that has a `symlink-each` entry in
[`mise.toml`](../mise.toml):

- `~/.agents/skills/`, the shared location read by Pi, Codex, and other
  harnesses.
- `~/.claude/skills/`, because Claude Code reads only its own directory.

For a harness with its own directory, add another entry. Anything else in these
directories, such as project skills, is left alone.

Edits to existing files show up next session. Rerun `mise dot apply` after
adding, removing, or renaming a skill or a file inside one. Avoid tools that
copy skills into place, such as Claude Code's `/import`: copies go stale.

## Project Skills

Keep a project's skills in the project, in a directory its harnesses read:
`.agents/skills/<name>/` (Pi, Codex, and others) or `.claude/skills/<name>/`
(Claude Code). To also use one everywhere:

1. Link it into each user-level skills directory from
   `~/.config/mise/config.local.toml`, which is untracked because checkout paths
   vary by machine:

   ```toml
   [dotfiles]
   "~/.agents/skills/deploy" = "~/code/myapp/.agents/skills/deploy"
   "~/.claude/skills/deploy" = "~/code/myapp/.agents/skills/deploy"
   ```

2. Run `mise dot apply` from the dotfiles root.

To remove one, unapply it before deleting its entries, which would otherwise
leave the links behind:

```sh
mise dot unapply ~/.agents/skills/deploy ~/.claude/skills/deploy
```

Give project skills unique names, because harnesses disagree on which skill wins
a clash.

## Adding A Skill

1. Create `skills/<skill-name>/SKILL.md`.
2. Set the frontmatter `name` to the directory name.
3. Give the skill a specific description that makes its intended use clear.
4. Keep supporting scripts, references, and assets inside the skill directory.
5. Avoid tool-specific behavior unless the skill explicitly targets that tool.
6. Run `mise dot apply` and add a row to the [Skills](#skills) table.

### Frontmatter

Only `name` and `description` are required. Unrecognized keys are ignored by
agents that do not support them.

| Key | Effect |
| --- | --- |
| `name` | Must match the directory name. |
| `description` | All the agent sees before loading the body — name concrete triggers, not abstractions. |
| `argument-hint` | Placeholder shown next to the slash command. |
| `user-invocable` | Exposes the skill as `/<name>`. Defaults to true. |
| `disable-model-invocation` | Hides it from the agent's skill list so it only runs when invoked explicitly. |
| `allowed-tools` | Restricts the skill to specific tools. |
| `model` | Pins the skill to a particular model. |

Use `disable-model-invocation: true` for skills that take an argument or
perform a write, as `address`, `commit`, `investigate`, `review-pr`, and
`walkthrough` do; the cost is that the agent will never reach for them on its
own. Omit it for skills like `standup` that should be offered automatically.
