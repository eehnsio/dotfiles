# Dotfiles

![Drivis](https://raw.githubusercontent.com/eehnsio/drivis/main/assets/drivis.png)

Shell, editor and terminal for macOS and Linux, managed with
[GNU Stow](https://www.gnu.org/software/stow/). The theme is
[Drivis](https://github.com/eehnsio/drivis), a repo of its own.

**Every visible top-level directory is a stow package**, and each one documents
itself.

| Package | |
|---|---|
| [ghostty](ghostty/) | Terminal emulator, incl. cursor shader |
| [lsd](lsd/) | `ls` replacement, follows the terminal palette |
| [nvim](nvim/) | Neovim (LazyVim) + keybind cheatsheet |
| [zsh](zsh/) | Shell, prompt, aliases |

## New machine

```bash
curl -fsSL https://raw.githubusercontent.com/eehnsio/dotfiles/main/bootstrap.sh | bash
```

`bootstrap.sh` deliberately offers no choices: it installs git and GNU Stow
(`apt-get` on Linux, Homebrew for Stow on macOS), clones the repo and hands over. Which packages get linked is up to you:

```bash
cd ~/Developer/dotfiles
./install                          # everything
STOW_FOLDERS="nvim,zsh" ./install  # a subset
```

`install` also clones Drivis next to this repo (`../drivis`, or `$DRIVIS`) and
links its Ghostty theme and lsd colours into the packages. The links are
gitignored, so a change in Drivis shows up without reinstalling.

> **Secrets belong in no repo**, not this public one and not a private one.

## Stow notes

Package READMEs are not symlinked into `$HOME`. Stow ignores top-level
`README.*` on its own.

`.DS_Store` is the dangerous case. Finder scatters them through the packages on
macOS; git ignores them but stow does not, and one stray file aborts the
**entire** package. Since `install` unstows before it stows, that abort leaves
the package unlinked: `~/.zshrc` simply disappears. `install` therefore deletes
them before stowing.

## Several machines

Pull, run `./install`, done. The one thing that fights you is lockfiles:
`lazy-lock.json` is rewritten by lazy.nvim at different times on each machine,
so it conflicts without anyone having made a decision. `.gitattributes` marks it
`merge=ours` and `install` registers the driver, so each machine keeps its own
copy and the pull goes through.

## Machine-specific config

Anything that differs per machine lives outside the tracked files:

| File | Seeded from | Loaded by |
|---|---|---|
| `ghostty/.config/ghostty/config.local` | `config.local.example` | `config-file = ?config.local` |
| `~/.zshrc.local` | — | sourced last if present |

Both load **last**, so they override whatever the tracked config set.

## How it works

- Stow creates symlinks from this repo into `$HOME`
- Edit files **here**, not in `~/.config`
- Re-run `./install` after pulling; it unstows before stowing, so it is safe to
  repeat

## License

MIT
