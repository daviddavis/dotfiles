# Pi Customizations

Pi-specific customizations. Agent-agnostic skills live in [`skills/`](../skills/README.md).

`mise dot apply` links `~/.pi/agent/extensions` to `extensions/`, so Pi loads
everything there in every project. Run `/reload` in Pi to pick up edits.

## Extensions

| Extension | Purpose |
| --- | --- |
| `plan-mode/` | `/plan` or `Ctrl+Alt+P` toggles read-only planning: `edit`/`write` are off and bash is limited to an allowlist. After a `Plan:` with numbered steps, it offers to execute it and tracks progress (`/todos`). |
| `questionnaire.ts` | A `questionnaire` tool the model uses to ask you one or more multiple-choice questions. Plan mode tells the model to use it. |

Both are copied unchanged from Pi 1.8.0's bundled examples. After upgrading Pi,
compare them with upstream:

```sh
diff -ru ~/.local/share/mise/installs/pi/latest/pi/examples/extensions/plan-mode ~/.dotfiles/pi/extensions/plan-mode
diff -u ~/.local/share/mise/installs/pi/latest/pi/examples/extensions/questionnaire.ts ~/.dotfiles/pi/extensions/questionnaire.ts
```
