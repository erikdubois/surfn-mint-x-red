# CLAUDE.md — surfn-mint-x-red

## Project overview

Standalone repo for the **Surfn-Mint-X-Red** icon theme, a colour variant of the base
`erikdubois/surfn` icon set. Folder-colour icons sourced from `linuxmint/mint-x-icons`.
See [README.md](./README.md).

## Current state

Ships one theme: `usr/share/icons/Surfn-Mint-X-Red/`. Packaged as `surfn-mint-x-red-icons-git`
(recipe in `~/KIRO-PKG-BUILD-ICONS/surfn-mint-x-red/`), `depends=('surfn-icons-git')` — the base Surfn theme.

## Patterns & decisions

- Theme dir PascalCase; repo/package lowercase. `icon-theme.cache` gitignored (rebuilt by
  the pacman hook on install). Only the sparse `places/` folder-colour icons are shipped;
  everything else inherits Surfn. Bash scripts follow the canonical Kiro template.
