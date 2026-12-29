# Lumen

**English** | [简体中文](README.zh-CN.md)

A modern, feature-rich **Minecraft: Java Edition** launcher for Windows, built with **Tauri 2 + Rust + React + TypeScript**. Lumen focuses on a clean light UI, fast parallel downloads, and workflows inspired by PCL CE.

## Features

- **Game & loader installation** — Vanilla (release / snapshot / old versions), Fabric, Quilt, Forge, and NeoForge.
- **Fast downloads** — Built-in speed test between the official source and BMCLAPI mirror, automatic fastest-source selection with fallback, multi-threaded downloads, HTTP range chunking for large files, SHA1 verification, and retries.
- **Parallel tasks** — Download multiple versions, loaders, mods, modpacks, resource packs, and shaders at once. The top-right task dock shows stage, file count, and byte progress for each job, and every job can be cancelled individually.
- **Modpacks** — Search and install Modrinth and CurseForge modpacks online, import local files, or drag an archive straight into the window. Dependencies, loader installation, and overrides are handled automatically.
- **Resource management** — Manage mods, modpacks, resource packs, shader packs, and worlds per version. Installed files live in collapsible sections (enable/disable, import, open folder), while online results combine Modrinth and CurseForge with platform badges and version/loader-aware grouping.
- **Version management** — Multiple versions side by side, switch the active version, rename, copy, verify/repair files, delete, and toggle per-version isolation. Play time and launch count are tracked.
- **Per-version settings** — Each version follows the global configuration until you save a version-specific override. Once customized, it keeps its own memory, JVM, window, and isolation settings; you can restore global defaults at any time.
- **Accounts** — Offline accounts, Microsoft accounts (optional custom Azure Client ID), and third-party authlib-injector / Yggdrasil authentication. Microsoft tokens refresh automatically.
- **Java runtime** — Scans all drives and the registry for installed Java, allows manual Java selection, and can download Eclipse Temurin JRE 8 / 17 / 21 / 25 in one click.
- **Launching** — Automatic or manual memory allocation with separate `-Xms` and `-Xmx`, extra JVM/game arguments, G1GC presets, window resolution and fullscreen, process priority, and a red **Stop Game** button while the game is running.
- **Appearance** — Light minimalist theme, custom accent color picker, UI font and console font selectors, staggered page/card animations, 60 fps or 24 fps UI animation, and modern custom dropdowns.
- **Logs** — Real-time game stdout/stderr and installer logs, with a persistent dark log card on the home page and a full filterable Logs page.
- **Desktop shortcut** — Created automatically on first launch, and re-creatable anytime from **Settings → About**.

## Screenshots

> Add screenshots here after publishing the repository, for example:
> `![Lumen home](shots/r27-home.png)`

## Tech Stack

- **Desktop shell:** Tauri 2
- **Backend:** Rust
- **Frontend:** React 18 + TypeScript + Vite
- **Platform:** Windows 10/11 x64

## Getting Started

### Runtime Requirements

- Windows 10/11 x64 with WebView2 Runtime

### Build Prerequisites

- Windows 10/11 x64 with WebView2 Runtime
- [Node.js](https://nodejs.org/) 20+
- Rust stable with the MSVC toolchain
- Visual Studio C++ Build Tools

### Development

```powershell
npm install
npm run dev        # Frontend only
npm run build      # Type-check and build the frontend into dist/
npx tauri dev      # Run the full desktop app in development
```

### Production Build

```powershell
npm run build
cd src-tauri
cargo test
cargo build --release --features custom-protocol
cd ..
npx tauri bundle --bundles nsis
```

Build outputs:

- `src-tauri/target/release/lumen.exe` — portable executable
- `src-tauri/target/release/bundle/nsis/Lumen_<version>_x64-setup.exe` — NSIS installer

## Downloads

Current release: **1.3.5**

| File | Description |
| --- | --- |
| `release/Lumen_1.3.5_x64-setup.exe` | NSIS installer for the current user |
| `release/Lumen-1.3.5-portable.exe` | Standalone portable executable — just run it |

## Data Directory

Lumen is portable by design. All launcher data is stored in a `Lumen` folder next to the executable (`<exe folder>\Lumen`), not in `%APPDATA%`.

| Path | Purpose |
| --- | --- |
| `Lumen\config.json` | Launcher configuration and accounts |
| `Lumen\webview\` | WebView2 user data |
| `Lumen\cache\` | Version manifests, search results, and other UI caches |
| `Lumen\java\` | JREs downloaded by the launcher |
| `Lumen\authlib\` | Third-party authlib-injector jar |
| `Lumen\.minecraft\` | Default game directory (configurable in Settings) |

## Project Structure

```text
lumen-launcher/
├─ src/                      React + TypeScript frontend
│  ├─ pages/                 Home, Download, Versions, Resources, Accounts,
│  │                         JavaPage, Logs, Settings, VersionEditor, Welcome
│  ├─ components/            Sidebar, TitleBar, TaskDock, UI primitives
│  ├─ store.tsx              Global state (config, tasks, logs, launch state)
│  └─ api.ts                 Tauri command wrappers
├─ src-tauri/                Rust backend (Tauri 2)
│  ├─ src/commands.rs        Tauri commands
│  ├─ src/config.rs          Config load/save and version settings
│  ├─ src/state.rs           Runtime state (config, jobs, logs, running process)
│  └─ src/core/              auth, curseforge, install, java, launch, loaders,
│                            manifest, mods, net, paths, shortcut, util, versions
└─ release/                  Packaged Windows builds
```

## Known Limitations

- **Microsoft login app name:** The built-in public OAuth client displays “Prism Launcher” on Microsoft's authorization page because that is how the OAuth app is registered. To show Lumen's own name and icon, register a Lumen app in Microsoft Azure, upload the icon, pass Mojang app review (`aka.ms/mcreviewappid`), and paste its Client ID in **Settings → Accounts & Login**.
- **OptiFine:** Detection only; installation is not provided.
- **CurseForge modpacks:** CurseForge worlds/modpacks search support depends on the public API; local `.zip` import is supported.
- **Platform:** Windows x64 only. Launch arguments and paths are Windows-specific.
- **UI language:** The launcher interface is currently Simplified Chinese.

## Notes

Lumen is a native Windows executable (`lumen.exe`). Its interface is rendered by the system **WebView2** runtime embedded through Tauri 2 — no browser tab is opened and your regular browser is not used. This project is not affiliated with Mojang Studios or Microsoft.