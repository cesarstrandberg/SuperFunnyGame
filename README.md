# 🪓 Nightmare on West 81st Street

**Wave-based 3D survival horror inspired by *American Psycho*.**

![Unity](https://img.shields.io/badge/Unity-6.3-000000?logo=unity&logoColor=white)
![C#](https://img.shields.io/badge/C%23-239120?logo=csharp&logoColor=white)
![Platform](https://img.shields.io/badge/platform-Windows-0078D6)
[![itch.io](https://img.shields.io/badge/itch.io-play-FA5C5C?logo=itchdotio&logoColor=white)](https://cesarstrandberg.itch.io/nightmare-on-west-81st-street)

<!-- ![Gameplay](docs/gameplay.gif) -->

▶ **[Play it on itch.io](https://cesarstrandberg.itch.io/nightmare-on-west-81st-street)**

## 📖 Table of Contents

- [About](#-about)
- [Features](#-features)
- [Technical Highlights](#-technical-highlights)
- [Tech Stack](#-tech-stack)
- [Getting Started](#-getting-started)
- [Credits](#-credits)

## 🎬 About

A game adaptation of the scene in *American Psycho* where Patrick Bateman kills Paul Allen in his apartment.

You're Bateman, you've got an axe, and every round more Paul Allens spawn. Survive every wave, keep your sanity, and get out of the apartment before it gets the better of you.

## ✨ Features

- 🌊 **Wave-based survival.** Enemy count scales up every round.
- 🪓 **Melee combat.** Axe attacks with layered hit feedback.
- 💀 **Persistent corpses.** Bodies stay on the map with working physics.
- 🧠 **Unreliable map.** The apartment starts playing tricks on you as the game goes on.

## 🔧 Technical Highlights

### Wave spawner

A custom spawner scales enemy count per wave and places spawns cleanly in the apartment, with no clipping into walls, furniture or other enemies.

### Corpse physics

Killed enemies stay on the floor with tuned colliders. Bodies settle naturally, with no jitter or floating, and don't block player movement.

### Combat feedback pipeline

Every hit triggers a synced chain of effects:

```
Player attack anim ──► X-ray beam to target ──► Hit SFX
                                            ├─► Blood splatter VFX
                                            └─► Enemy hit / death anim
```

Timing these so that every hit feels heavy was the most polished part of the project.

## 🛠 Tech Stack

| | |
|---|---|
| Engine | Unity 6.3 |
| Language | C# |
| AI tooling | Claude Code |
| Animations | Mixamo |

> **Note:** The gameplay code was written with Claude Code. I owned the game design and directed the implementation, then integrated, tested and tuned every system in the editor.

## 🚀 Getting Started

### Play the build

1. Download `NightmareOnWest81stStreet.zip` from [itch.io](https://cesarstrandberg.itch.io/nightmare-on-west-81st-street).
2. Extract it to a new folder.
3. Run `SuperFunnyGame.exe`.

### Open the project

**Prerequisites:** Unity Hub with Unity 6.3 installed.

```bash
git clone https://github.com/cesarstrandberg/SuperFunnyGame.git
```

Then open the cloned folder in Unity Hub using **Add → Add project from disk**.

## 🙏 Credits

| Asset type | Source |
|---|---|
| 3D models | Sketchfab (free community assets) + Unity built-in assets |
| Animations | Mixamo |
| Sound effects | Pixabay |

### Third-party assets

- **American Psycho Apartment** (3D model) by mkelly589370, [source](https://youtu.be/ilQQ8U8Tfds), licensed under [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/). Changes: modified scale, adjusted materials for Unity URP, added mesh colliders for gameplay.
- **Main character** (3D model) by LasquetiSpice, Sketchfab.
- **Paul Allen**: [Suit Character Pack - Generic](https://assetstore.unity.com/packages/3d/characters/humanoids/suit-character-pack-generic-16772) by BlocBros Studio.
- **Axe**: [Beginner Axe](https://assetstore.unity.com/packages/3d/props/weapons/beginner-axe-305278) by santutu.
- **Whisky**: [Whisky](https://sketchfab.com/3d-models/whisky-32f15b0f62eb4deb8e5ba7d1c960f86a) by Jiaxing.
- **Font**: [Cinzel](https://www.dafont.com/cinzel.font) by Ndiscover.
- **Music**: "80s Always With Me (Retrowave & Synth Pop)" by wbmstudio, Pixabay.
- **Voice lines**: Movie-Sounds.
- **Animations**: Mixamo (Adobe).

Inspired by *American Psycho* (2000). This is a non-commercial fan project with no affiliation with the film or its rights holders.

---

Made by Cesar Strandberg · Information Systems @ Lund University
