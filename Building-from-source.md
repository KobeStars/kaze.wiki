*[Version française](Compiler-Kaze)*

Kaze is built with Electron (castLabs build, for Widevine), TypeScript, Vite (electron-vite) and React. It's developed and built on **Windows 10 or 11** with **Node.js 22** or newer. The full developer guide is in [docs/DEVELOPPEMENT.md](https://github.com/KobeStars/kaze/blob/main/docs/DEVELOPPEMENT.md) (in French).

## Get started

```bash
git clone https://github.com/KobeStars/kaze.git
cd kaze
npm install          # also installs the Electron binary (postinstall)
npm run dev          # interface with hot reload
```

| Command | What it does |
|---|---|
| `npm run dev` | Kaze with hot reload |
| `npm run build` | Translation check, type check, then build into `out/` |
| `npm run preview` | Run the built version |
| `npm run dist` | Windows installer: `dist/Kaze-Setup-<version>.exe` |
| `npm run typecheck` | Translation check, then types (main process, preloads, interface) |
| `npm run i18n` | Check that every interface text has its English translation |
| `npm run tor` | Download the official Tor Expert Bundle (pinned version and SHA-256) |
| `npm run logo` | Generate every icon from the logo |
| `npm run polices` | Keep only the kanji used in Shippori Mincho (~500 KB instead of 11 MB) |

To test without touching your own profile, set `KAZE_PROFIL=C:\path\test-profile`: bookmarks, history and cookies go into that folder.

If `npm run dist` fails on an NSIS `!include`, move the project to a folder with a short path.

## Netflix, Spotify and VMP signing

Widevine comes with castLabs' Electron, but Netflix and Spotify also require a **VMP signature**. After the build, `scripts/vmp.cjs` signs the app with `castlabs-evs` if it finds it (free castLabs account: `py -m pip install castlabs-evs`, then `py -m castlabs_evs.account signup`). Without it, the installer still builds; only protected content won't play.

## Architecture

```
src/
  main/        main process: tabs, sessions, services (Shield, Brume, Brise, Storm,
               responsive mode, extensions, updates…), Kaze Studio server, typed IPC
  preload/     bridges between pages and Electron (contextBridge)
  shared/      types, IPC contract (zod), settings, themes, templates, translations
  renderer/    the interface (React), internal pages (home, welcome) and Kaze Studio
site/          the website (GitHub Pages)
```

- **The main process is the source of truth**: it broadcasts the whole state, the interface displays it and sends commands.
- Pages live in `WebContentsView`s placed in the areas the interface measures.
- **Security**: `contextIsolation`, `sandbox`, no `nodeIntegration`, strict CSP, a `kaze://` protocol instead of `file://`, and every IPC message is checked (sender + zod arguments).

## Automated tests

`KAZE_AUTOTEST=<folder>` starts Kaze in a hidden window, runs a scenario and writes screenshots and a `rapport.txt` into that folder (development build only). Scenarios: add `KAZE_AUTOTEST_VPN=1`, `_DRM`, `_RESPONSIVE`, `_OUVRIR`, `_TEMPLATES`, `_FONDS`, `_EXT`, `_LANGUE` or `_VITRINE`; `KAZE_AUTOTEST_VISIBLE=1` shows the window.

## Releases

Public versions are published on [GitHub Releases](https://github.com/KobeStars/kaze/releases); installed copies update themselves from there. The workflow [`.github/workflows/publier.yml`](https://github.com/KobeStars/kaze/blob/main/.github/workflows/publier.yml) can also build Kaze on GitHub's Windows machines.

## Contributing

Bug reports and pull requests are welcome. The code is under the MIT license; the name “Kaze” and the logo are reserved, so a published modified version must use another name and logo.
