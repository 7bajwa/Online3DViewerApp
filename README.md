# 3D Viewer Desktop

> A native Windows desktop app to visualize and inspect 3D models - like VLC,Irfan View but for 3D files.

Built on the excellent [Online 3D Viewer](https://github.com/kovacsv/Online3DViewer) by [@kovacsv](https://github.com/kovacsv), wrapped in Electron to run fully offline on your PC. No browser, no upload, no internet required.
![Start Page](3DViewerDesktop.jpg?raw=true)
---

## Author

**Amanpreet Bajwa** — 3D Environment Artist & Game Developer

[![ArtStation](https://img.shields.io/badge/ArtStation-13AFF0?style=flat&logo=artstation&logoColor=white)](https://www.artstation.com/bajwa)
[![GitHub](https://img.shields.io/badge/GitHub-24292e?style=flat&logo=github&logoColor=white)](https://github.com/7bajwa)
[![LinkedIn](https://img.shields.io/badge/LinkedIn-0077B5?style=flat&logo=linkedin&logoColor=white)](https://linkedin.com/in/7bajwa)
[![YouTube](https://img.shields.io/badge/YouTube-FF0000?style=flat&logo=youtube&logoColor=white)](https://youtube.com/@7bajwa)
[![Buy Me a Coffee](https://img.shields.io/badge/Buy%20Me%20a%20Coffee-ffdd00?style=flat&logo=buy-me-a-coffee&logoColor=black)]([https://topmate.io/bajwa/1111529])

---

## Why

Windows has a built-in 3D model viewer but is limiting. As an Environment artist and mentor working daily with multiple OBJ, FBX, GLB and other files, I needed something fast, double-click a file and it opens, done. The same way you open an image or play a video.

I tried some other options like 3D world but that was again limiting for me. Online viewer is great but need to open the browser and upload the files. I didnt find any desktop build on main page (if there is already and I missed then send it my way) 
So I came up with the idea and used Anthropic's Claude to guide the implementation, writing the Electron wrapper, debugging build errors, wiring file associations, and building the automated build script. Every error I hit, I pasted into the conversation. Every feature I wanted, I described it and it gave me nice responses, Even this readme (Which I surely edited).

---

## Features

- **18+ formats** — OBJ, FBX, GLB, GLTF, STL, DAE, 3DS, PLY, STEP, IGES, IFC, 3MF, WRL, OFF, BIM, BREP, AMF, 3DM
- **Drag & drop** — drop any model directly onto the viewer window
- **File associations** — register formats with Windows so double-clicking opens the app
- **Installer + portable** — NSIS installer with directory chooser, or a portable `.exe` that needs no installation
- **Dark viewport by default** — no blinding white canvas on launch
- **Single instance** — opening a second file focuses the existing window instead of spawning a new one
- **Coming Soon - Auto-build script** — one `build.bat` pulls the latest upstream source and rebuilds everything

---

## Download

Head to [Releases](../../releases) and grab the latest:

| File | Description |
|---|---|
| `3D Viewer Setup x.x.x.exe` | Installer — registers file associations, adds to Start Menu |
| `3D Viewer x.x.x.exe` | Portable — no installation, run from anywhere |
> **Note:** Windows SmartScreen may show a warning on first run since the app is unsigned. Click **More info → Run anyway**.

---

## Build It Yourself **Uploading Soon after cleanup**

If you want to build from source then everything is automated in a single script or Run simple commands manually. 

---

## Credits

- **[Online 3D Viewer](https://github.com/kovacsv/Online3DViewer)** by [@kovacsv](https://github.com/kovacsv) — the viewer engine that powers everything
- **[Electron](https://www.electronjs.org)** — desktop app framework
- **[Creative Brain](artstation.com/bajwa)** who thought of the idea from pain to remove pain.
- **[Claude](https://claude.ai)** by Anthropic — guided the entire implementation

---

## License

This project is built on top of Online 3D Viewer which is licensed under the [MIT License](https://github.com/kovacsv/Online3DViewer/blob/master/LICENSE.md). The Electron wrapper and build scripts in this repo are also MIT.
