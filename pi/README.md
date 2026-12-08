# Pi Customizations

Pi-specific customizations. Agent-agnostic skills live in [`skills/`](../skills/README.md).

`mise dot apply` links `~/.pi/agent/extensions` to `extensions/`, so Pi loads
everything there in every project. Run `/reload` in Pi to pick up edits.

## Extensions

| Extension | Purpose |
| --- | --- |
| `plan-mode/` | `/plan` or `Ctrl+Alt+P` toggles read-only planning: `edit`/`write` are off and bash is limited to an allowlist. After a `Plan:` with numbered steps, it offers to execute it and tracks progress (`/todos`). |
| `questionnaire.ts` | A `questionnaire` tool the model uses to ask you one or more multiple-choice questions. Plan mode tells the model to use it. |
| `pi-btw/` | `/btw <question>` opens a side chat in a panel that sees the main conversation but stays out of its history. `/btw:ask` is a read-only version; `/btw:inject` or `/btw:summarize` hand the side thread back to the main agent. See its [README](extensions/pi-btw/README.md). |

### Plan mode and questionnaire

Both are copied unchanged from Pi 1.8.0's bundled examples. After upgrading Pi,
compare them with upstream:

```sh
diff -ru ~/.local/share/mise/installs/pi/latest/pi/examples/extensions/plan-mode ~/.dotfiles/pi/extensions/plan-mode
diff -u ~/.local/share/mise/installs/pi/latest/pi/examples/extensions/questionnaire.ts ~/.dotfiles/pi/extensions/questionnaire.ts
```

### pi-btw

Copied unchanged (without `docs/`) from the [`pi-btw`](https://github.com/dbachelder/pi-btw)
npm package, version 0.9.0, MIT license. Pi loads it through `pi.extensions` in
its `package.json`.

Unlike Claude Code's `/btw`, plain `/btw` gives the side chat pi's `read`,
`bash`, `edit`, and `write` tools, so it can change files. `/btw:ask` limits it
to read-only tools.

To update, download the new version into an empty folder, copy it over, and
review the changes:

```sh
d=$(mktemp -d) && npm pack pi-btw@<version> --pack-destination "$d" --ignore-scripts
tar -xzf "$d"/pi-btw-*.tgz -C "$d"
rsync -a --delete --exclude docs "$d"/package/ ~/.dotfiles/pi/extensions/pi-btw/
git -C ~/.dotfiles diff --stat
```
