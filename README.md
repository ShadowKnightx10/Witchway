<div align="center">

<img src="showcase/witchway_crest.png" width="128" alt="Witchway Crest" /><br/>
<img src="showcase/witchway_title_logo.png" width="460" alt="Witchway Title Logo" />

### *Untangle the Starlight Trails. Rekindle 25 Realms.*

<p>
  <a href="https://github.com/ShadowKnightx10/Witchway/releases/latest">
    <img src="https://img.shields.io/github/v/release/ShadowKnightx10/Witchway?style=for-the-badge&color=1f8a5b&label=Release" alt="Latest Release" />
  </a>
  <img src="https://img.shields.io/badge/Stages-600%20Verified-7c4dff?style=for-the-badge" alt="600 Verified Stages" />
  <img src="https://img.shields.io/badge/Chapters-25%20Realms-d97706?style=for-the-badge" alt="25 Realms" />
  <img src="https://img.shields.io/badge/Unity-6000.6.6f1%20URP%202D-2c2730?style=for-the-badge&logo=unity" alt="Unity 6" />
  <img src="https://img.shields.io/badge/Android-ARM64%20IL2CPP-3ddc84?style=for-the-badge&logo=android&logoColor=white" alt="Android ARM64" />
</p>

**[Download Latest APK (`Witchway.apk`)](https://github.com/ShadowKnightx10/Witchway/releases/latest/download/Witchway.apk)** · **[All Releases](https://github.com/ShadowKnightx10/Witchway/releases)** · Built by **ShadowWeaver Games**

</div>

---

## About Witchway

**Witchway** is a cozy fantasy ray-tracing arrow puzzle adventure for **Android** built in **Unity 6 (`6000.6.6f1`)**. Every stage weaves intertwined directional rune trails across handcrafted grids—clear edge-facing arrows cleanly in order, bounce off **Prism Mirrors**, thread **Twin Fae Portals**, melt **Frost Locks** with **Starlight Catalysts**, skim **Cauldron Voids**, and chain blistering speed streaks while **Willow**, **Pip**, and the Coven guide you against **Jinxie's** mischief.

> **Installing on Android:** Download [`Witchway.apk`](https://github.com/ShadowKnightx10/Witchway/releases/latest/download/Witchway.apk) on your device, open it from your notifications or Files app, and allow **Install unknown apps** when prompted.  
> *(This public repository hosts the project showcase and Android test releases; source code and level assets are maintained privately.)*

---

## Meet the Cast & Witchcraft Ranks

<div align="center">

| <img src="showcase/willow_happy.png" width="76" alt="Willow" /> | <img src="showcase/pip_cheer.png" width="76" alt="Pip" /> | <img src="showcase/jinxie_scheme.png" width="76" alt="Jinxie" /> | <img src="showcase/rank_s.png" width="64" alt="Rank S" /> | <img src="showcase/rank_a.png" width="64" alt="Rank A" /> | <img src="showcase/rank_b.png" width="64" alt="Rank B" /> | <img src="showcase/rank_c.png" width="64" alt="Rank C" /> |
| :---: | :---: | :---: | :---: | :---: | :---: | :---: |
| **Willow**<br/>*Apprentice Witch* | **Pip**<br/>*Starlight Owl* | **Jinxie**<br/>*Knot Trickster* | **Rank S**<br/>*Grand Mastery* | **Rank A**<br/>*Sharp Flow* | **Rank B**<br/>*Steady Cast* | **Rank C**<br/>*Kindled Spark* |

</div>

---

## Engineering & Design Highlights

- **600 Solver-Verified Stages Across 25 Unique Realms**  
  Acts I–V span **Chapters 1–5** (20 stages each) and **Chapters 6–25** (25 stages each). Every puzzle board is generated and constructively verified for clean solvability with zero forced void losses.
- **Full Neural Voiceover Narration (600+ Clips)**  
  Every stage features voiced narrative beats, chapter milestones, high-stakes cracked-heart wards (`2♥`), single-heart **Sudden Death** trials (`1♥`), zero-mistake wagers, and stardust caches starring Willow, Jinxie, Lumina, Dewdrop, Cinder, Grand Witch Rowan, and the Narrator.
- **Dynamic Speed × Trick-Chain Scoring Engine**  
  Clearing trails swiftly and executing board tricks rewards genuine player skill:
  - **Speed Tiers:** `GOOD! (1.5×)` · `EXCELLENT! (2.0×)` · `WOW! (3.0×)` · `AMAZING! (4.0×)`
  - **Trick Multipliers:** `Mirror` · `Portal` · `Ice Break` · `Void Skim` · `Catalyst` · `Keystone`
  - **Live Feedback:** Floating per-cast score callouts next to the trophy counter, pitched pentatonic audio tiers, and animated score count-up toward calibrated **S / A / B / C** pixel crests.
- **5-Star Chapter Bosses & Cumulative Star Gates**  
  Milestone Boss stages award up to **5★** (requiring **3★+** cleanly earned to break the boss seal), alongside cumulative Chapter Star Gates across the vertical bird's-eye Saga Map.
- **Responsive Camera & Touch Navigation**  
  Zoom-aware pan clamping, velocity inertia glide, pinch-to-zoom, and smooth elastic re-centering when pinching back out to full stage view.
- **2.5D Wind-Swaying Dioramas & Offline Companion AI**  
  Custom URP 2D GPU foliage wind-sway shader, five static storybook font families (`Cinzel Decorative`, `Cinzel`, `Fredoka`, `Lora`, `Plus Jakarta Sans`), handcrafted pixel-art HUD medallions, and a zero-API reactive companion & audio ducking architecture.

---

## Puzzle Mechanics

| Mechanic | How It Works | Strategy Tip |
| :--- | :--- | :--- |
| <img src="showcase/ui_icon_play.png" width="22" align="absmiddle" /> **Standard Rune Trail** | Fires straight along its arrow direction toward an open board exit. | Peel outer edge arrows first to unlock coiled inner knots. |
| <img src="showcase/ui_icon_stardust.png" width="22" align="absmiddle" /> **Prism Mirrors (`/` `\`)** | Reflects travelling sparks cleanly at 90° angles. | Stacks multi-bounce `Mirror` score multipliers—toggle **Aim** to preview bounces. |
| <img src="showcase/nav_map.png" width="22" align="absmiddle" /> **Twin Fae Portals** | Warps sparks instantly into matching paired runes. | Trace from the exit ring outward so teleported rays don't slam neighbors. |
| <img src="showcase/ui_icon_heart_full.png" width="22" align="absmiddle" /> **Frost Locks & Cauldron Voids** | Iced arrows count down as neighboring trails clear; Voids cost a Potion Heart on impact. | Skimming right beside a Void without falling in awards a `Void Skim` score bonus! |
| <img src="showcase/ui_icon_quest.png" width="22" align="absmiddle" /> **Starlight Catalysts** | Supercharges cleared sparks for **2×** Frost Lock thaw countdowns & extended Flow windows. | Strike golden Catalysts early in dense Chapters to shatter heavy ice waves. |

---

<details>
<summary><b>The 25-Chapter Odyssey (Stages 1–600)</b> — Click to expand all Acts & Realms</summary>

| Act | Chapters | Stages | Highlighted Realms & Themes |
| :--- | :---: | :---: | :--- |
| **Act I — Coven Awakening** | Ch 1–5 | `1 – 100` | Briarwood Cottage, Crystal Conservatory, Moonwell Hollow, Frost & Cauldron Keep, Starlight Coven Spire |
| **Act II — Shattered Meridian** | Ch 6–10 | `101 – 225` | Stormwraith Coast, Obsidian Forge, Dreamweft Loom, Void Atoll, Auric Sanctum |
| **Act III — Deep Wilds** | Ch 11–15 | `226 – 350` | Crimson Mire, Frostpeak Ridge, Umbral Wilds, Ember Crucible, Celestial Archive |
| **Act IV — Veiled Citadels** | Ch 16–20 | `351 – 475` | Wandering Isles, Thornveil Hollow, Deepwell Nexus, Ashen Spire, Prism Cathedral |
| **Act V — Grand Hearthlight** | Ch 21–25 | `476 – 600` | Witchwood Depths, Skyshard Pinnacle, Dreaming Mausoleum, Chaos Spire, Eternal Hearthlight |

</details>

---

## Technical Overview

Built in **Unity 6 (`6000.6.6f1`)** with **URP 2D** and compiled cleanly to **IL2CPP ARM64** for Android (`minSdkVersion 26`, portrait orientation). Core systems include a deterministic ray tracer supporting orthogonal bounds, 90° mirror reflections, portal linking, frost thaw propagation, and near-void adjacency detection; a single-scene procedural UI architecture; priority-queued voiceover playback with dynamic BGM ducking; and automated EditMode verification covering level solvability, progression gating, and scoring balance.

---

<div align="center">

<img src="showcase/shadowweaver_emblem.png" width="56" alt="ShadowWeaver Games" /><br/>
<sub>Crafted with care by <strong>ShadowWeaver Games</strong> · Copyright © 2026 All Rights Reserved</sub>

</div>
