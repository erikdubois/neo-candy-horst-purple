# CLAUDE.md — neo-candy-horst-purple

## Project overview

Standalone repo for the **neo-candy-horst-purple** folder-icon theme — the places-only folder set extracted
from Mint-Y, re-based onto the neo-candy-icons fallback. Part of the Horst collection.

## Current state

Ships one theme: `usr/share/icons/neo-candy-horst-purple/` — folders only. Packaged as `neo-candy-horst-purple-icons-git`
(recipe in `~/KIRO-PKG-BUILD-ICONS/neo-candy-horst-purple/`), `depends=('neo-candy-icons-git')`.

## Patterns & decisions

- Folders only; everything else inherits neo-candy-icons. `icon-theme.cache` gitignored
  (rebuilt by the pacman hook on install). Theme/repo casing follows the family convention.
