<p align="center">
  <img src="./assets/logo.svg" width="96" height="96" alt="Pixel Barista Logo" />
</p>

<h1 align="center">☕ Pixel Barista</h1>

<p align="center">
  <strong>A curated compilation of studio-grade AI Agent Skills, open-source pipelines & tools for 2D / 2.5D pixel-art game development.</strong><br/>
  <strong>精选 2D / 2.5D 像素游戏 AI Agent 技能与开源工具合集 —— 每一个 Skill 均为独立仓库，按需取用，一站直达。</strong>
</p>

<p align="center">
  <a href="https://github.com/cayden970207/pixel-barista"><img src="https://img.shields.io/badge/Awesome-Pixel%20Game%20Craft-F6C87A?style=flat-square&logo=coffeescript&logoColor=2A1B24" alt="Awesome Pixel Game Craft"/></a>
  <a href="#-house-specials--original-skills"><img src="https://img.shields.io/badge/Original%20Skills-3%20Repos-2F8F8B?style=flat-square" alt="Original Skills"/></a>
  <a href="./LICENSE"><img src="https://img.shields.io/badge/License-CC0%20%2B%20MIT-4BB2AC?style=flat-square" alt="License"/></a>
  <a href="#-contributing--submit-a-skill"><img src="https://img.shields.io/badge/PRs-Welcome-E8A252?style=flat-square" alt="PRs Welcome"/></a>
</p>

---

## 📖 Contents / 目录

- [☕ House Specials — Original Pixel-Craft Skills](#-house-specials--original-pixel-craft-skills)
  - [1. `nb3-pixel-character-craft` — Characters, Spritesheets & NPC Actions](#1-nb3-pixel-character-craft--characters-spritesheets--npc-actions)
  - [2. `nb3-pixel-scene-craft` — `5.25×` Isometric Pixel Scenes (3D Greybox & Pure-2D)](#2-nb3-pixel-scene-craft--525-isometric-pixel-scenes-3d-greybox--pure-2d)
  - [3. `pixel-water-and-25d-layers` — Stepped Pixel Water & 2.5D Playable Layers](#3-pixel-water-and-25d-layers--stepped-pixel-water--25d-playable-layers)
- [🗺️ End-to-End Game Production Flow](#️-end-to-end-game-production-flow)
- [🌍 Community Picks — Awesome Pixel Game Dev Resources](#-community-picks--awesome-pixel-game-dev-resources)
- [🤝 Contributing / Submit a Skill](#-contributing--submit-a-skill)

---

## ☕ House Specials — Original Pixel-Craft Skills

Every skill below lives in its **own standalone GitHub repository** — click any repo to explore its full docs, assets, and source code, or install individually with a single command (`Antigravity` · `Claude Code` · `Cursor` · `Codex`):

| Skill Repository | Stars | Focus | One-Line Install |
| :--- | :---: | :--- | :--- |
| **🎭 [`nb3-pixel-character-craft`](https://github.com/cayden970207/nb3-pixel-character-craft)** | [![Stars](https://img.shields.io/github/stars/cayden970207/nb3-pixel-character-craft?style=flat-square&logo=github)](https://github.com/cayden970207/nb3-pixel-character-craft) | `iso8` / `topdown4` / `side2` (MapleStory) spritesheets + 12 CC0 Starters + 28 CC0 IK Mannequins + 14 NPC Actions | `npx skills add cayden970207/nb3-pixel-character-craft` |
| **🏛️ [`nb3-pixel-scene-craft`](https://github.com/cayden970207/nb3-pixel-scene-craft)** | [![Stars](https://img.shields.io/github/stars/cayden970207/nb3-pixel-scene-craft?style=flat-square&logo=github)](https://github.com/cayden970207/nb3-pixel-scene-craft) | `2:1` Isometric scenes via `5.25×` Domino Reforge (3D Greybox → Pixel Art, Pure-2D Reskin, Lossless Prop Patching) | `npx skills add cayden970207/nb3-pixel-scene-craft` |
| **🌊 [`pixel-water-and-25d-layers`](https://github.com/cayden970207/pixel-water-and-25d-layers)** | [![Stars](https://img.shields.io/github/stars/cayden970207/pixel-water-and-25d-layers?style=flat-square&logo=github)](https://github.com/cayden970207/pixel-water-and-25d-layers) | Stepped `7/9 FPS` pixel water shaders (Ocean, Waterfall, Creek, Pond) + SDF Walk/Elevation + `2.5D` Depth Occlusion for Godot 4 & Web | `npx skills add cayden970207/pixel-water-and-25d-layers` |

---

### 1. [`nb3-pixel-character-craft`](https://github.com/cayden970207/nb3-pixel-character-craft) — Characters, Spritesheets & NPC Actions

[![GitHub Repo stars](https://img.shields.io/github/stars/cayden970207/nb3-pixel-character-craft?style=social)](https://github.com/cayden970207/nb3-pixel-character-craft)

> **3 Camera Perspectives (`iso8` · `topdown4` · `side2`) · 5 Body Archetypes (`32 / 48 / 64 / 128 / Side-64`) · 12 CC0 Style Starters · 28 CC0 2-Bone IK Mannequins (`1,184` frames) · 14 Universal NPC Actions · Interactive WASD Viewer.**  
> Only **1 NB3 call** for complete Left + Right 2D Side-Scroller cycles (`side2`), **3 calls** for Top-Down 4-Dir, and **5 calls** for Isometric 8-Dir — with `0.00px` horizontal head wobble and `--auto-pitch` native-grid lossless extraction.

| V2 `side2` 2D Side-Scroller Chibi (`2 calls/char`) | `iso8` 8-Dir CC0 2-Bone IK Compass (`5 calls`) |
| :---: | :---: |
| ![V2 Side2 Trio Showcase](https://raw.githubusercontent.com/cayden970207/nb3-pixel-character-craft/main/samples/gifs/demo_side2_trio_showcase.gif) | ![Isometric 8-Dir IK Compass](https://raw.githubusercontent.com/cayden970207/nb3-pixel-character-craft/main/samples/gifs/demo_iso8_compass_walk.gif) |

👉 **Repo & Full Docs**: https://github.com/cayden970207/nb3-pixel-character-craft

---

### 2. [`nb3-pixel-scene-craft`](https://github.com/cayden970207/nb3-pixel-scene-craft) — `5.25×` Isometric Pixel Scenes (3D Greybox & Pure-2D)

[![GitHub Repo stars](https://img.shields.io/github/stars/cayden970207/nb3-pixel-scene-craft?style=social)](https://github.com/cayden970207/nb3-pixel-scene-craft)

> **3 Clean Modes: Mode A (3D Greybox → `5.25×` Hand-Pixeled Art) · Mode B (Pure-2D Worldview Reskin) · Mode C (Zero-Re-Feed Non-Destructive Prop Replacement).**  
> Eliminates `2.1×` pixel soup, enforces pixel-exact `(+0, +0)` architectural alignment while unbinding rigid 3D foliage into lush hand-pixeled canopies, and matches unified `1px` espresso-plum structural ink (`#2a1b24`) with `1:1` RPG characters.

![3D Greybox to 5.25x Hand-Pixeled Isometric Street Wipe](https://raw.githubusercontent.com/cayden970207/nb3-pixel-scene-craft/main/samples/demo_scene_greybox_to_pixel.gif)

👉 **Repo & Full Docs**: https://github.com/cayden970207/nb3-pixel-scene-craft

---

### 3. [`pixel-water-and-25d-layers`](https://github.com/cayden970207/pixel-water-and-25d-layers) — Stepped Pixel Water & 2.5D Playable Layers

[![GitHub Repo stars](https://img.shields.io/github/stars/cayden970207/pixel-water-and-25d-layers?style=social)](https://github.com/cayden970207/pixel-water-and-25d-layers)

> **Turn Static `640×360` Isometric Pixel Maps into Living, Playable Godot 4 & Web Canvas2D Worlds.**  
> Ships production `.gdshader` pixel water (ocean surf + wet-sand swash, multi-chute cliff waterfall, plunge pool, flowing creek, serene mirror pond), continuous walkability SDF + bridge/stair elevation, `2.5D` depth occlusion with overhead canopy Bayer X-ray, and offline QA validators.

| Multi-Chute Waterfall & Creek (`9 / 7 FPS`) | Coastal Ocean Surf & Wet-Sand Swash (`7 FPS`) |
| :---: | :---: |
| ![Stepped Pixel Waterfall Demo](https://raw.githubusercontent.com/cayden970207/pixel-water-and-25d-layers/main/samples/demo_water_waterfall.gif) | ![Stepped Coastal Ocean Surf Demo](https://raw.githubusercontent.com/cayden970207/pixel-water-and-25d-layers/main/samples/demo_water_ocean.gif) |

👉 **Repo & Full Docs**: https://github.com/cayden970207/pixel-water-and-25d-layers

---

## 🗺️ End-to-End Game Production Flow

```text
  [1] Character Design & Animation        [2] Isometric World Building          [3] Playable Engine Layers
  ─────────────────────────────────       ────────────────────────────          ──────────────────────────
  nb3-pixel-character-craft               nb3-pixel-scene-craft                 pixel-water-and-25d-layers
   • Style Starters (CC0)                  • 3D Greybox or 2D Layout             • Stepped 7/9 FPS Water Shader
   • 2-Bone IK Mannequins (CC0)    ───▶    • 5.25x Domino Reforge        ───▶    • Walk SDF + Bridge Elevation
   • iso8 / topdown4 / side2               • Zero-Re-Feed Prop Patches           • 2.5D Depth + Canopy X-Ray
   • 14 Universal NPC Actions              • (+0, +0) Lock & 300% Audit          • Godot 4 & Web Canvas2D Ready
```

> **Claude Code Marketplace Users**: You can also register this hub directly as a marketplace pointing to all standalone repos without duplicating any files:
> ```text
> /plugin marketplace add cayden970207/pixel-barista
> ```

---

## 🌍 Community Picks — Awesome Pixel Game Dev Resources

Curated open-source & indie-friendly tools that pair brilliantly with Pixel Barista skills:

### Engines & Editors
- **[Godot Engine](https://github.com/godotengine/godot)** — Free, open-source 2D/3D game engine with rock-solid integer pixel viewport scaling and `.gdshader` support.
- **[Aseprite](https://github.com/aseprite/aseprite)** / **[LibreSprite](https://github.com/LibreSprite/LibreSprite)** — Dedicated animated sprite editor & pixel-art tool.
- **[Tiled](https://github.com/mapeditor/tiled)** — Flexible 2D & isometric tilemap editor with native Godot/Unity/Phaser exporters.
- **[LDtk](https://github.com/deepnight/ldtk)** — Modern 2D level editor built by the creator of *Dead Cells*.

### Color Palettes, Shaders & CC0 Art
- **[Lospec Palette List](https://lospec.com/palette-list)** — Community-curated pixel-art color palettes for grounded hue-shifting.
- **[Kenney Assets](https://kenney.nl/assets)** — Massive library of CC0 public-domain 2D/isometric/UI game assets.
- **[OpenGameArt](https://opengameart.org/)** — Free & open-source pixel sprites, tilesets, chiptune music, and SFX.
- **[PixelArtVFX](https://pixelartvfx.com/)** — Free browser-local pixel-art VFX generator, 8-direction sprite sheet studio, pixel water shader playground, and CC0/MIT game SFX & looping BGM.

### Agent Skill Ecosystems
- **[Agent Skills CLI (`skills`)](https://github.com/vercel-labs/skills)** — Universal `npx skills add <owner>/<repo>` installer across Antigravity, Claude Code, Cursor, Codex, and 30+ AI coding agents.

---

## 🤝 Contributing / Submit a Skill

Built an awesome open-source **pixel-art AI Agent skill, Godot pixel shader, tileset generator, or indie pixel-dev tool**?

1. Fork this repository (`cayden970207/pixel-barista`).
2. Add your standalone repository link with a crisp 1-line description under the matching section in `README.md`.
3. Open a Pull Request — if it's genuinely useful for pixel-art game creators, we'll happily brew it onto the menu! ☕

---

## 📜 License

This compilation index and logo are licensed under [CC0-1.0 / MIT](./LICENSE). Each linked repository carries its own license.
