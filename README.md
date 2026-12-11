# BrainRot — The Ultimate Gotcha Quiz

[![HTML5](https://img.shields.io/badge/HTML5-Canvas_%26_DOM-E34F26?style=for-the-badge&logo=html5&logoColor=white)](https://developer.mozilla.org/en-US/docs/Web/HTML)
[![CSS3](https://img.shields.io/badge/CSS3-Comic_Brutalism-1572B6?style=for-the-badge&logo=css3&logoColor=white)](https://developer.mozilla.org/en-US/docs/Web/CSS)
[![JavaScript](https://img.shields.io/badge/JavaScript-100_Trap_Levels-F7DF1E?style=for-the-badge&logo=javascript&logoColor=black)](https://developer.mozilla.org/en-US/docs/Web/JavaScript)
[![CrazyGames SDK](https://img.shields.io/badge/CrazyGames-SDK_v3-7B2CBF?style=for-the-badge)](https://docs.crazygames.com/)
[![License: MIT](https://img.shields.io/badge/License-MIT-green?style=for-the-badge)](LICENSE)

> A 100-level interactive trick & "gotcha" browser quiz game styled with playful comic brutalism — packed with deceptive questions, reflex traps, keyboard puzzles, a prize wheel, cosmetic shop, achievements, and a dynamic completion certificate.

---

## Project Description

**BrainRot** challenges players across 100 creative trick levels where the obvious answer is usually wrong. Players must think laterally — spotting UI tricks, reversed layouts, keyboard challenges, patience traps, and visual illusions — while earning coins, unlocking themes and avatars, spinning the reward wheel, and graduating with a rendered canvas certificate upon clearing all 100 levels.

---

## Technology Stack

| Layer | Technologies |
|---|---|
| **Frontend Game Engine** | HTML5, CSS3 (Comic Brutalism theme + responsive mobile layout), Vanilla JavaScript |
| **Graphics & Fonts** | HTML5 Canvas (dynamic graduation diploma generator & visual puzzles), Google Fonts (`Fredoka`, `Outfit`) |
| **Web Gaming Integration** | CrazyGames SDK v3 (with automatic `file://` local fallback) |
| **Media & Assets** | Custom covers (`cover_*.png`), vector/PNG branding, landscape & portrait gameplay preview videos (`.mp4`) |

---

## Key Features

- **100 Handcrafted Trap & Trick Levels**: Combines multiple-choice misdirection, keyboard challenges, drag/click traps, math wordplay, and UI-breaking puzzles (plus a reference answer sheet in [`BrainRot_All_100_Answers.docx`](BrainRot_All_100_Answers.docx)).
- **Progression & Economy**: 3 lives per run, coin rewards, **Skip Tokens**, an **Achievement Trophy** system, a **Spin Wheel**, and an in-game **Shop** for themes and avatars.
- **Canvas Graduation Diploma**: Generates a personalized certificate on HTML5 Canvas when a player conquers all 100 questions.
- **Desktop & Mobile Ready**: Includes virtual on-screen keyboard fallbacks for mobile devices on keyboard-trap levels.
- **CrazyGames SDK v3 Ready**: Safely initializes `CrazyGames.SDK.init()` on HTTP/HTTPS hosts while skipping gracefully when opened locally via `file://`.

---

## Screenshots & Demo

### Title Screen & Active Quiz Level
| Home Screen | Level 1 Gameplay |
|---|---|
| ![BrainRot Home](screenshots/gameplay.png) | ![BrainRot Quiz](screenshots/quiz.png) |

### Cover Artwork & Video Previews
![BrainRot Cover](cover_1920_1080.png)

- [Landscape Preview Video (`preview_landscape.mp4`)](preview_landscape.mp4)
- [Portrait Preview Video (`preview_portrait.mp4`)](preview_portrait.mp4)
- [Portrait Gameplay Recording (`Screen_Recording_Portrait.mp4`)](Screen_Recording_Portrait.mp4)

---

## Keyboard Shortcuts

| Key | Action |
|---|---|
| `Enter` | Submit typed answers in text-input trap levels |
| `A` – `Z` / `Any Key` | Used in dedicated keyboard-trap levels (e.g., Level 34 & Level 74, with on-screen buttons on mobile) |

---

## Development Process

1. **Level Engine Design**: Built a modular level definition system (`levels.push(...)`) supporting standard multiple choice, custom interactive DOM hooks (`onLoad` / `cleanup`), timers, and state-aware trap questions.
2. **Comic Brutalism Aesthetic**: Styled crisp high-contrast panels, offset black drop shadows, and bouncy animations designed for both desktop and portrait mobile screens.
3. **Safe SDK Integration**: Wrapped CrazyGames SDK v3 initialization in protocol detection so local testing (`file://`) works cleanly without CORS crashes.
4. **Storefront Packaging**: Created multiple cover aspect ratios (`1920×1080`, `800×1200`, `800×800`) and gameplay video previews for web game portal submission.

---

## What I Learned

- Designing clean event listener cleanup (`this.cleanup`) across 100 dynamic interactive DOM/keyboard mini-games to prevent listener leaks between levels.
- Rendering downloadable/dynamic completion diplomas using the HTML5 2D Canvas API.
- Handling third-party game portal SDKs gracefully across local development and production hosting environments.

---

## Future Improvements

- Split `index.html` into modular ES files (`levels/`, `shop.js`, `audio.js`) for easier level pack contributions.
- Add CrazyGames cloud save sync and daily challenge speedrun mode.
- Add a level-select practice mode after unlocking level milestones.

---

## Installation & Setup

```bash
git clone https://github.com/sarangmane4999/brainrot-quiz.git
cd brainrot-quiz
python -m http.server 8000
```

Open **http://localhost:8000** in your browser (or double-click [`index.html`](index.html) directly).

---

## Live Demo

Playable locally in any desktop or mobile browser (ready for static hosting on GitHub Pages or CrazyGames web portals).

---

## License

Licensed under the [MIT License](LICENSE).
