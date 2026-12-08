David's Dot Files
=================

These are config files to set up a system the way I like it. I am storing my emacs configuration
separately (for now); just search for davemacs if you want to look at them.

Installation
-----------

## Requirements

Most dev tools (node, python, neovim, ripgrep, fd, etc.) are managed by
[mise](https://mise.jdx.dev/) via [config/mise/config.toml](config/mise/config.toml),
so each OS only needs a small bootstrap: a shell, git, tmux, vim, and mise itself.

See the [mise installation docs](https://mise.jdx.dev/installing-mise.html) for other
ways to install mise.

### Fedora/RHEL/CentOS

```sh
sudo dnf install -y zsh git tmux vim gcc make unzip
chsh -s /bin/zsh
```

Install mise from the COPR repo:

```sh
sudo dnf copr enable -y jdxcode/mise
sudo dnf install -y mise
```

### Debian/Ubuntu

```sh
sudo apt update
sudo apt install -y zsh git tmux vim curl build-essential unzip
chsh -s /usr/bin/zsh
```

Install mise from the PPA:

```sh
sudo add-apt-repository -y ppa:jdxcode/mise
sudo apt update
sudo apt install -y mise
```

### macOS

Install [Homebrew](https://brew.sh/), then from the repo root:

```sh
brew bundle --file=Brewfile
chsh -s /bin/zsh
```

The Brewfile includes mise, so no extra step is needed.

To update the Brewfile with currently installed packages:

```sh
brew bundle dump --file=Brewfile --force
```

## Install

Clone oh-my-zsh and the dotfiles, then link them into place with
[mise dotfiles](https://mise.jdx.dev/dotfiles.html):

```sh
git clone https://github.com/ohmyzsh/ohmyzsh.git ~/.oh-my-zsh
git clone --recursive https://github.com/daviddavis/dotfiles.git ~/.dotfiles
cd ~/.dotfiles && mise trust && mise dot apply
```

The links are declared under `[dotfiles]` in [mise.toml](mise.toml). Use `mise dot status`
to check them and `mise dot apply --dry-run` to preview changes. mise won't replace an
existing real file (e.g. a default `~/.zshrc`); move it aside or use `--force`, which
does not keep a backup.

AI agent skills live in [skills/](skills/README.md) and are linked into `~/.claude/skills` and
`~/.agents/skills` by the same command.
Pi extensions live in [pi/](pi/README.md) and are linked into `~/.pi/agent/extensions`.

For an offline, AI-free standup prompt, run `~/.dotfiles/bin/standup`. It asks
four questions and prints copyable Markdown, with prompts on stderr so you can
redirect the result to a file. Answers are kept verbatim except explicit
"no"/"none" needs and blockers become "None". A blank status defaults to
"On track", and blank needs or blockers default to "None". A blank focus is retried.
Jira linking defaults to `SAT`, `RHEL`, and `OCPBUGS`; set
`STANDUP_JIRA_PROJECTS='SAT RHEL OCPBUGS MYPROJECT'` to extend the list.
Unknown projects, URLs, Markdown links, and paths are left unchanged. No AI or
network calls are used; the script does not interpret or correct your prose.

To pull and apply later changes, run `~/.dotfiles/bin/update-dotfiles`.

### After bootstrap (all platforms)

Once dotfiles are linked, mise will pick up `~/.config/mise/config.toml` 
and install the rest of the tools:

```sh
mise install
```

#### Local customizations

You can set env vars, etc in `~/.localrc`.

For tools specific to this machine, use the gitignored `config/mise/config.local.toml`:

```sh
mise use --path ~/.config/mise/config.local.toml jq@latest
```

The `use-local` task wraps `mise use --path ~/.config/mise/config.local.toml` and passes
any flags through:

```sh
mise use-local jq@latest
mise use-local --remove jq
```
