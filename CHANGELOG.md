# Changelog

## 2026.06.24 — initial Horst colour repo

### What Changed

Initial standalone repo. The **neo-candy-horst-purple** folder icons are the places-only set extracted from
the Mint-Y source and re-based onto **neo-candy-icons**. Packaged as `neo-candy-horst-purple-icons-git`,
depending on `neo-candy-icons-git`.

### Technical Details

- `places/` folder icons extracted per colour; `index.theme` written for Neo Candy Horst-Purple.
- Shared folder-name alias symlinks added in every size dir (desktop, downloads, gnome-fs-*, etc.).
- `icon-theme.cache` not shipped — rebuilt by the pacman gtk-update-icon-cache hook on install.

### Files Modified

- Initial scaffold + usr/share/icons/neo-candy-horst-purple/
