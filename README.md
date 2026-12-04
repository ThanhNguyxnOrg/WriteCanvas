<div align="center">

# WriteCanvas

**Handwriting, notes and pages on a canvas that reads and writes the Scrble Ink file format.**

[![CI](https://github.com/ThanhNguyxnOrg/WriteCanvas/actions/workflows/ci.yml/badge.svg?branch=master)](https://github.com/ThanhNguyxnOrg/WriteCanvas/actions/workflows/ci.yml)
[![Code scanning](https://img.shields.io/badge/code%20scanning-CodeQL-6C63FF?logo=github)](https://github.com/ThanhNguyxnOrg/WriteCanvas/security/code-scanning)
[![Release](https://img.shields.io/github/v/release/ThanhNguyxnOrg/WriteCanvas?sort=semver&display_name=tag)](https://github.com/ThanhNguyxnOrg/WriteCanvas/releases)
[![License](https://img.shields.io/badge/license-Apache--2.0-blue.svg)](LICENSE)
[![Electron](https://img.shields.io/badge/electron-45-47848F?logo=electron&logoColor=white)](package.json)
[![Node](https://img.shields.io/badge/node-22%20%7C%2024-339933?logo=nodedotjs&logoColor=white)](package.json)
[![Platforms](https://img.shields.io/badge/platform-Windows%20%7C%20macOS%20%7C%20Linux-4B5563)](#platform-support)
[![PRs welcome](https://img.shields.io/badge/PRs-welcome-brightgreen.svg)](CONTRIBUTING.md)
[![Conventional Commits](https://img.shields.io/badge/commits-conventional-fe5196)](https://www.conventionalcommits.org/)

<img src="src/img/writecanvas.png" alt="WriteCanvas logo" width="160">

<p>
  <a href="https://apps.microsoft.com/detail/9NF59Q2L7QP3?hl=en-us&gl=US">
    <img src="https://get.microsoft.com/images/en-us%20dark.svg" width="220" alt="Get it from Microsoft Store">
  </a>
</p>

</div>

## Preview

<p align="center">
  <img src="store/screenshot-1-ink.png" alt="Handwriting directly on the canvas" width="49%">
  <img src="store/screenshot-2-pen.png" alt="Pen and inking controls" width="49%">
</p>
<p align="center">
  <img src="store/screenshot-3-board.png" alt="Canvas board settings" width="49%">
  <img src="store/screenshot-4-pages.png" alt="Multi-page canvas and page thumbnails" width="49%">
</p>

## What it is

WriteCanvas is a desktop note-taking app for handwriting first. It opens an
existing **Scrble Ink** library, keeps every page in the PNG format that app
already uses, and writes them back so both applications can read the same
folder. On top of that format it adds the things a desktop workflow needs: real
pages with thumbnails, a pen and highlighter engine, a ruler, shapes and text,
PDF and `.wcanvas` export, autosave, and keyboard shortcuts that match the
platform you are on.

It runs on Windows, macOS and Linux from one code path. Linux is a first-class
target, not a fallback: the app ships an AppImage and a deb, and the shortcut
sheet names Linux chords explicitly.

## Highlights

| Area | What you get |
|---|---|
| **Notes that stay portable** | Pages are `Scribble/<Name>#NN.png` beside an `index.json`, with ink replay (`sINK`) and paper chunks preserved. Editable strokes live in a `sVec` extension, the raster base in `sRST`, so an imported page is never flattened away. |
| **Ink engine** | Five pen types with the factory 29-colour palette, per-pen width and colour, custom hex and a colour picker. Translucent pens composite once per stroke, so a highlighter does not darken itself where it crosses. |
| **Paper** | Letter, Legal, Tabloid and A0–A6, with blank, pattern and planner templates rendered at the original document scale. |
| **Tools** | Pen, highlighter, eraser (stroke, segment, sheet — its card opens the picker, the pick stays), laser pointer, a ruler or protractor picked from the Ruler card — each takes only strokes that start on its edge or arc (drag the grip to move the stencil, the far handle to rotate) — shapes (drag to size or tap to place), editable text boxes and pasted pictures, and click-or-lasso selection of ink, text *and* pictures with move, corner-handle resize, copy, paste, duplicate, in-place editing and delete. |
| **Clipboard both ways** | Paste a screenshot or a picture copied in another app straight onto the page — scaled to fit, movable with Select, saved with the note — and paste plain text as a text box. A copy of ink, text or a whole page also leaves a real picture on the clipboard, so Word, Paint and chat apps paste what you drew. |
| **Pages** | Add, duplicate, delete, reorder and turn pages with a continuous scroll, page thumbnails and right-click actions. |
| **View** | Zoom with the −/%/+/Fit control beside the page rail, `Ctrl`/`⌘`+wheel, or the View menu and its chords; a note opens fitted to the window width. |
| **Board colour** | Per page by default, or applied to the whole note on request. The interface theme is separate and never changes a board. |
| **Saving** | Debounced autosave, an explicit save for all changed pages, and export to PDF (page or whole note), PNG, or a portable `.wcanvas` container. |
| **Keyboard** | Shortcuts resolved for Windows, macOS and Linux, with an in-app help sheet that advertises only your platform's chords. |

## Getting started

Grab an installer from [Releases](https://github.com/ThanhNguyxnOrg/WriteCanvas/releases)
— NSIS on Windows, DMG on macOS, AppImage or deb on Linux — or run it from source:

```bash
git clone https://github.com/ThanhNguyxnOrg/WriteCanvas.git
cd WriteCanvas
npm ci
npm start
```

The builds are unsigned, so Windows and macOS will warn the first time you run the
installer (`docs/RELEASING.md` explains why). On first launch the app offers a
library folder and defaults to `Documents/WriteCanvas`. Point it at an existing
Scrble Ink library to read the notes you already have; the app never modifies a
page until you draw on it.

| Command | What it does |
|---|---|
| `npm start` | Run the app. |
| `npm run start:debug` | Run with the DevTools protocol on port 9222, for the CDP scripts. |
| `npm test` | Run the unit suite (plain `node:test`, no Electron needed). |
| `npm run pack` | Build an unpacked app for the current OS. |
| `npm run dist` | Build the installers: NSIS, DMG, AppImage and deb. |
| `npm run dist:store` | Build the Windows Store AppX. |

## Documentation

Everything longer than a screen lives in [`docs/`](docs/README.md). The table
below is the whole set; each page is self-contained.

| Document | Read it when you want to |
|---|---|
| [docs/README.md](docs/README.md) | Pick the right document from an index organised by audience. |
| [docs/ARCHITECTURE.md](docs/ARCHITECTURE.md) | Understand the processes, the canvas layers, the module map and the save pipeline. |
| [docs/FORMAT.md](docs/FORMAT.md) | Know exactly what a note file contains: every ancillary chunk, the `sVec` payload, the `.wcanvas` container. |
| [docs/DEVELOPMENT.md](docs/DEVELOPMENT.md) | Set up a working copy, use the dev scripts, and keep your real library out of harm's way. |
| [docs/TESTING.md](docs/TESTING.md) | Run and extend the unit suite, and exercise the app without touching real notes. |
| [docs/PLATFORMS.md](docs/PLATFORMS.md) | Check per-OS behaviour, packaging targets and the full shortcut table. |
| [docs/AUTOMATION.md](docs/AUTOMATION.md) | Trace the central Agent policy, the local workflow adapters, and the changes that always need a person. |
| [docs/RELEASING.md](docs/RELEASING.md) | Prepare a version, and follow it through the central tag, build and published release. |
| [PRIVACY.md](PRIVACY.md) | Read what the app processes, and why nothing leaves the machine. |
| [CHANGELOG.md](CHANGELOG.md) | See what shipped in each version. |
| [CONTRIBUTING.md](CONTRIBUTING.md) | Send a change: branch, commit style, review expectations, test requirements. |
| [SECURITY.md](SECURITY.md) | Report a vulnerability privately, and see what is in scope. |
| [CODE_OF_CONDUCT.md](CODE_OF_CONDUCT.md) | Know the behaviour expected in issues, pull requests and discussions. |

## Compatibility

| Direction | Status |
|---|---|
| Read a Scrble Ink library | Supported. Ink-only pages written by Scrble Ink are imported as a raster base and stay editable on top. |
| Open a note written by WriteCanvas in Scrble Ink | Supported. The flattened image is written to `IDAT` and the private chunks keep their original meaning, so the other app sees an ordinary note. |
| Keep the replay animation | Supported. The drawing GIF is embedded in `sINK`, as the original app does. |
| Fully lossless round trip | Not guaranteed for pages drawn in Scrble Ink itself: vector data does not exist in those files, so WriteCanvas re-rasterises them. |

## Platform support

| | Windows | macOS | Linux |
|---|---|---|---|
| Run from source | yes | macOS 13 or later | yes |
| Installer | NSIS x64 | DMG x64 + arm64 | AppImage x64 + arm64, deb x64 |
| Interface shortcuts | `Ctrl` | `⌘` | `Ctrl` |
| Redo chord | `Ctrl+Y` | `⇧⌘Z` | `Ctrl+Y` |

## Contributing, security, licence

- Contributions are welcome — start with [CONTRIBUTING.md](CONTRIBUTING.md) and
  the [architecture notes](docs/ARCHITECTURE.md).
- Report vulnerabilities privately through
  [SECURITY.md](SECURITY.md), never in a public issue.
- Licensed under the [Apache License 2.0](LICENSE).

<div align="center">
<sub>Built with Electron and a hand-written Canvas 2D inking stack. No framework, no telemetry.</sub>
</div>