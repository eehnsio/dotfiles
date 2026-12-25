# dotfiles

Shell, editor and terminal config for macOS and Linux, linked into `$HOME` with
GNU Stow. **This repo is public.** No secrets, and nothing that identifies a
particular machine or network.

## Layout

- `ghostty/`, `lsd/`, `nvim/`, `zsh/` are stow packages. Each mirrors paths
  relative to `$HOME` and has its own README.
- `install` (zsh) links the packages. `bootstrap.sh` sets up a new machine.
- The theme is [Drivis](https://github.com/eehnsio/drivis), a repo of its own.
  `install` clones it to `../drivis` (or `$DRIVIS`) and symlinks two files into
  the packages. Those links are gitignored; change colours in Drivis. The nvim
  colourscheme (`lua/plugins/colorschemes.lua`) holds a copy of the values.

## Run and check

```bash
./install                          # all packages
STOW_FOLDERS="nvim,zsh" ./install  # a subset
```

There are no tests or CI. Syntax check without touching `$HOME`:

```bash
zsh -n install && zsh -n zsh/.zshrc && bash -n bootstrap.sh
stow -n -v --target="$HOME" zsh    # dry run for one package
```

## Pitfalls

- Stowed files are symlinks into this repo, so an edit here (or a `git pull` or
  checkout) changes the live config.
- A new package must be added to the `STOW_FOLDERS` default in `install` and to
  the table in `README.md`. The list is explicit on purpose.
- `install` unstows before it stows. If stow aborts on a conflicting file in
  `$HOME`, the package stays unlinked and `~/.zshrc` disappears until `install`
  runs cleanly.
- Machine-specific settings go in `ghostty/.config/ghostty/config.local`
  (gitignored, seeded from the `.example`) or `~/.zshrc.local`.
- `lazy-lock.json` uses `merge=ours`; `install` registers the merge driver.
- `bootstrap.sh` is fetched with `curl` from `main`, so a merge is live for the
  next new machine. It installs git and stow with `apt-get` on Linux and does not
  install zsh, which `install` needs.
