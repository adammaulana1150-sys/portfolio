<div align="center">
  <h1>Adam Maulana Hakim · Portfolio</h1>
  <p><strong>Curiosity, turned into code.</strong></p>
  <p>A collection of web, Android, AI tooling, and game projects by Adam Maulana Hakim.</p>
  <p><code>HTML</code> · <code>CSS</code> · <code>JavaScript</code> · <code>Static site</code></p>
</div>

---

This repository contains the portfolio website and its presentation assets. It is a project showcase, not the source code for every application listed below.

## Selected work

| Project | Overview | Demo / source |
| --- | --- | --- |
| **Tahu Reverse** | Mobile-first Laravel catalog and direct ordering for a tahu walik business. | [Live demo](https://symphonious-phoenix-9007c1.netlify.app) |
| **Magnus Kotlin** | Offline-first Android chess app built with Kotlin and Jetpack Compose. | [Source repository](https://github.com/adammaulana1150-sys/magnus-kotlin) |
| **Uang Kas Management** | Offline-first Kotlin app for class and organization dues. | [Download](https://little-bread-f352.muhammadadam1170.workers.dev/) · [Source repository](https://github.com/adammaulana1150-sys/uang-kas-management) |
| **AI Switchboard** | Multi-model AI workflow with LiteLLM, OpenCode, and a PowerShell command entry point. | [Demo video](public/videos/ai-switchboard-demo.mp4) |
| **Money Tracker** | Native Kotlin app for recording money and organizing personal finances. | — |
| **Password Saver** | Native Kotlin app for saving and organizing passwords. | — |
| **Masquerade** | Godot game developed for Global Game Jam 2025 in Ciomas. | [itch.io](https://panduputran.itch.io/masquerade) |
| **Jejak Api** | GDevelop game-jam entry using event-based scripting. | [itch.io](https://humangokil-studio.itch.io/jejak-api) |
| **Obsidian Requiem** | Independent 2025 game-development project. | [itch.io](https://teambravexpplg1.itch.io/obsidian-requiem) |

Project details and descriptions reflect the portfolio entries; each project has its own scope and source.

## Magnus Kotlin screenshots

The portfolio shows four app screenshots together in the Magnus Kotlin project card.

<p align="center">
  <img src="assets/screenshots/home.jpeg" width="145" alt="Magnus Kotlin home screen">
  <img src="assets/screenshots/game.jpeg" width="145" alt="Magnus Kotlin chess game">
  <img src="assets/screenshots/setup.jpeg" width="145" alt="Magnus Kotlin game setup">
  <img src="assets/screenshots/settings.jpeg" width="145" alt="Magnus Kotlin settings">
</p>

## About this website

- The main page is [`index.html`](index.html), implemented with HTML, CSS, and vanilla JavaScript.
- The project viewer supports previous/next navigation, project selection, and video or image media.
- Styles include responsive layouts, visible keyboard focus, and reduced-motion handling.
- Demo media and project placeholder artwork are stored in `public/videos/`, `video-showcase/`, and `assets/projects/`.
- There is no package manifest or build step. The portfolio loads Google Fonts and Devicon from their CDNs.

## Run locally

From the repository root, start a static server:

```powershell
py -m http.server 8000
```

Open <http://localhost:8000/>. No install or build command is required. There is no automated test suite configured.

## Credits and license

Created by **Adam Maulana Hakim**. The portfolio loads Instrument Serif and Hanken Grotesk from Google Fonts and Devicon from jsDelivr. Their respective owners retain rights to those assets and projects.

No `LICENSE` file is currently present, so this repository does not specify open-source reuse terms. Please contact the author before reusing the site or its media.
