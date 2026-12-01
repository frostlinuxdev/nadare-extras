# nadare-extras

Optional add-ons that [Nadare](https://github.com/frostlinuxdev/nadare) downloads on demand.
You never need to download anything from here by hand.

## webview

A small web window that Nadare uses to sign in to a game account, on systems that have no
WebKitGTK of their own (Steam Deck / SteamOS, Nadare's Flatpak). On other desktops Nadare uses
the system's web engine and downloads nothing.

- Nadare asks before it downloads, and checks the file against the SHA-256 written into
  Nadare's own signed release. A file that does not match is not used.
- Source: `src/nadare/signin` in the Nadare repository, from
  [0.1.0b29](https://github.com/frostlinuxdev/nadare/tree/v0.1.0b29/src/nadare/signin) on, packaged
  with PyInstaller on Ubuntu 22.04 (`scripts/build_signin_helper.sh`).
- Releases: `webview-N`, pinned by Nadare releases (`webview-1`: Nadare 0.1.0b29 and later).
- Licences: Nadare's code is GPL-3.0-or-later (see `LICENSE`). The bundled Qt and Python
  licences are in the archive's `licences` folder.
