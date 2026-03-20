# 3D Viewer Desktop

> A native Windows desktop app to visualize and inspect 3D models — like VLC, but for 3D files.

Built on the excellent [Online 3D Viewer](https://github.com/kovacsv/Online3DViewer) by [@kovacsv](https://github.com/kovacsv), wrapped in Electron to run fully offline on your PC. No browser, no upload, no internet required.

---

## Why

Windows has no built-in 3D model viewer. As a 3D environment artist working daily with OBJ, FBX, GLB and STEP files, I needed something fast — double-click a file, it opens, done. The same way you open an image or play a video.

I came up with the idea and used [Claude](https://claude.ai) (Anthropic's AI) to guide the implementation — writing the Electron wrapper, debugging build errors, wiring file associations, and building the automated build script. Every error I hit, I pasted into the conversation. Every feature I wanted, I described it and we worked through it together.

---

## Features

- **18+ formats** — OBJ, FBX, GLB, GLTF, STL, DAE, 3DS, PLY, STEP, IGES, IFC, 3MF, WRL, OFF, BIM, BREP, AMF, 3DM
- **Drag & drop** — drop any model directly onto the viewer window
- **File associations** — register formats with Windows so double-clicking opens the app
- **Installer + portable** — NSIS installer with directory chooser, or a portable `.exe` that needs no installation
- **Auto-build script** — one `build.bat` pulls the latest upstream source and rebuilds everything
- **Dark viewport by default** — no blinding white canvas on launch
- **No cookie banners** — all web-app consent dialogs permanently suppressed
- **Single instance** — opening a second file focuses the existing window instead of spawning a new one

---

## Download

Head to [Releases](../../releases) and grab the latest:

| File | Description |
|---|---|
| `3D Viewer Setup x.x.x.exe` | Installer — registers file associations, adds to Start Menu |
| `3D Viewer x.x.x.exe` | Portable — no installation, run from anywhere |

> **Note:** Windows SmartScreen may show a warning on first run since the app is unsigned. Click **More info → Run anyway**.

---

## Build It Yourself

If you want to build from source — or stay up to date when Online 3D Viewer releases a new version — everything is automated in a single script.

### Prerequisites

- [Node.js](https://nodejs.org) 18+
- [Python 3](https://python.org)
- [Git](https://git-scm.com)

### Steps

```
1. Clone this repo
2. Place build.bat, main.js, preload.js, package.json in the same folder
3. Run build.bat
```

The script will:
- Clone or pull the latest Online 3D Viewer source
- Read the upstream version number automatically
- Build the viewer website
- Copy your custom Electron files in
- Patch the version number to match upstream
- Install Electron dependencies
- Output both installer and portable `.exe` into `electron-app\dist\`

To update when a new upstream version drops — just run `build.bat` again.

---

## Folder Structure

```
root/
├── build.bat          ← run this to build everything
├── main.js            ← Electron main process
├── preload.js         ← Electron preload
├── package.json       ← app config and build settings
├── o3dv-source/       ← created by build script (upstream source)
└── electron-app/      ← created by build script (output)
    └── dist/          ← your .exe files are here
```

---

## Credits

- **[Online 3D Viewer](https://github.com/kovacsv/Online3DViewer)** by [@kovacsv](https://github.com/kovacsv) — the viewer engine that powers everything
- **[Electron](https://www.electronjs.org)** — desktop app framework
- **[Claude](https://claude.ai)** by Anthropic — guided the entire implementation

---

## Author

**Amanpreet Bajwa** — 3D Environment Artist & Game Developer

[![ArtStation](https://img.shields.io/badge/ArtStation-13AFF0?style=flat&logo=artstation&logoColor=white)](https://www.artstation.com/bajwa)
[![GitHub](https://img.shields.io/badge/GitHub-24292e?style=flat&logo=github&logoColor=white)](https://github.com/7bajwa)
[![LinkedIn](https://img.shields.io/badge/LinkedIn-0077B5?style=flat&logo=linkedin&logoColor=white)](https://linkedin.com/in/bajwa)
[![YouTube](https://img.shields.io/badge/YouTube-FF0000?style=flat&logo=youtube&logoColor=white)](https://youtube.com/@bajwa)
[![Buy Me a Coffee](https://img.shields.io/badge/Buy%20Me%20a%20Coffee-ffdd00?style=flat&logo=buy-me-a-coffee&logoColor=black)](https://buymeacoffee.com/bajwa)

---

## License

This project is built on top of Online 3D Viewer which is licensed under the [MIT License](https://github.com/kovacsv/Online3DViewer/blob/master/LICENSE.md). The Electron wrapper and build scripts in this repo are also MIT.
