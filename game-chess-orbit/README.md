# ♟️ Game Chess Orbit (3D Spaceship Chess)
<div align="center">

<!-- Project Status & Tech Stack Badges -->
![Status](https://img.shields.io/badge/Status-Active%20Development-00F0FF?style=for-the-badge&logo=rocket&logoColor=black)
![Game](https://img.shields.io/badge/Game-3D%20Spaceship%20Chess-8B5CF6?style=for-the-badge&logo=chessdotcom&logoColor=white)
![Three.js](https://img.shields.io/badge/Three.js-Black?style=for-the-badge&logo=three.js&logoColor=white)
![React](https://img.shields.io/badge/React-20232A?style=for-the-badge&logo=react&logoColor=61DAFB)
![Next.js](https://img.shields.io/badge/Next.js-000000?style=for-the-badge&logo=nextdotjs&logoColor=white)
![TypeScript](https://img.shields.io/badge/TypeScript-007ACC?style=for-the-badge&logo=typescript&logoColor=white)
![TailwindCSS](https://img.shields.io/badge/Tailwind_CSS-38B2AC?style=for-the-badge&logo=tailwind-css&logoColor=white)
![Firebase](https://img.shields.io/badge/Firebase-FFCA28?style=for-the-badge&logo=firebase&logoColor=black)

<br />

<!-- Community & Open Source Badges (Replace REPO_NAME with your actual repo name) -->
[![GitHub stars](https://img.shields.io/github/stars/webctrlspace-org/REPO_NAME?style=flat-square&color=FFB800)](https://github.com/webctrlspace-org/REPO_NAME/stargazers)
[![GitHub forks](https://img.shields.io/github/forks/webctrlspace-org/REPO_NAME?style=flat-square&color=00F0FF)](https://github.com/webctrlspace-org/REPO_NAME/network)
[![GitHub issues](https://img.shields.io/github/issues/webctrlspace-org/REPO_NAME?style=flat-square&color=8B5CF6)](https://github.com/webctrlspace-org/REPO_NAME/issues)
[![PRs Welcome](https://img.shields.io/badge/PRs-welcome-brightgreen.svg?style=flat-square)](https://github.com/webctrlspace-org/REPO_NAME/pulls)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg?style=flat-square)](https://opensource.org/licenses/MIT)
[![Live Portal](https://img.shields.io/badge/Play%20Live-games.webctrl.space-EC4899?style=flat-square&logo=vercel&logoColor=white)](https://games.webctrl.space/chess)

</div>

A sci-fi, story-driven **3D Spaceship Chess** game built for **`games.webctrl.space/chess`** under the **CTRL GAME SPACE** (`WEB CTRL SPACE TECHNOLOGY`) open-source gaming community.

Set aboard the command bridge of the starship *CTRL-Vanguard*, players face off in an **Orbital Command Duel** against either the Ship AI or a live opponent rendered as a seated 3D astronaut avatar.

---

## ✨ Features

- **3D Starship Bridge Environment:** Deep-space cockpit viewport with a rotating Jupiter-like gas giant, twinkling starfield, and swirling nebula.
- **Seated Opponent Astronaut Avatar:** Real-time idle, thinking, and capture-reaction animations across the holographic chess table.
- **Sci-Fi Chess Pieces & FX:** Metallic/holographic Team Cyan vs. Team Purple/Gold pieces with plasma disintegration capture effects.
- **Single-Player & Live 2-Player Ready:** Includes Practice vs. Ship AI and a 6-digit Room Code lobby architecture for live multiplayer sync.
- **Monetization & Rewards Ready:** Hooks for Firebase Auth login gate, Space Coins counter, and match scores.

---

## 🛠️ Tech Stack

- **Frontend / UI:** React / Next.js + TypeScript + Tailwind CSS
- **3D Engine:** Three.js (`@react-three/fiber` & `@react-three/drei`)
- **Chess Rules & Validation:** `chess.js`
- **Auth & Live Multiplayer Sync:** Firebase Auth & Firebase Realtime Database (or Supabase Realtime)

---

## 📂 Folder Structure

```text
game-chess-orbit/
├── README.md
├── src/
│   ├── components/
│   │   ├── ChessBoard3D.tsx       # 3D holographic board, pieces & move highlights
│   │   ├── AstronautAvatar.tsx    # Opponent spacesuit avatar & reaction states
│   │   └── SpaceBridgeScene.tsx   # Starship interior, viewport & Jupiter backdrop
│   ├── hooks/
│   │   └── useMultiplayerChess.ts # Room code & live move sync hook
│   └── data/
│       └── gameConfig.ts          # Theme colors, ranks & coin reward constants
└── assets/                        # Optional GLB/GLTF models, textures & SFX

```
## 🚀 Getting Started
 1. Install dependencies in your workspace:
   ```bash
   npm install three @react-three/fiber @react-three/drei chess.js
   
   ```
 2. Import SpaceBridgeScene and ChessBoard3D into your route (/chess).
 3. Configure your Firebase / Supabase keys in .env.local to enable login and live 2-player rooms.
## 🤝 Contributing
We welcome open-source contributors!
 1. Fork this repository (https://github.com/webctrlspace-org).
 2. Create a feature branch (git checkout -b feat/chess-orbit-update).
 3. Commit your changes clearly and open a Pull Request targeting the develop branch.
 4. Keep 3D assets lightweight so the game loads fast on low-RAM devices.
## 📄 License
Part of **CTRL GAME SPACE** — © 2026 **WEB CTRL SPACE TECHNOLOGY** (https://webctrl.space).



