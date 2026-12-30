# Ruins of Aethel

A hand-painted 2D fantasy action platformer built as a zero-dependency **Progressive Web App (PWA)** using pure HTML5 Canvas, CSS, and JavaScript. Play seamlessly in the browser or install it on Android and iOS for fullscreen, offline gameplay.

**[▶ Play Live on GitHub Pages](https://sathish333-git.github.io/ruins-of-aethel/)**

![Platform](https://img.shields.io/badge/Platform-Mobile%20%26%20Desktop-2dd4bf?style=flat-square)
![Tech](https://img.shields.io/badge/Built%20With-HTML5%20Canvas%20%26%20Vanilla%20JS-f59e0b?style=flat-square)
![PWA](https://img.shields.io/badge/PWA-Offline%20Ready-38bdf8?style=flat-square)
![License](https://img.shields.io/badge/License-MIT-a3e635?style=flat-square)

---

## Features

### Game Modes & Worlds
- **Adventure Mode (8 Handcrafted Biomes):** Explore interconnected terraces, cottages, flush two-sided suspension drawbridges, mechanical levers, ladders, breakable crates, secret mossy walls, and checkpoint lanterns, culminating in a boss battle against the **Elemental Titan**.
- **Survival Mode (Endless Arena):** Fight escalating enemy waves on a symmetrical multi-tier arena featuring **60-second expiring treasure chests** with radial countdown timers and periodic Elemental Titan boss waves.

| # | Biome | Weather / Ambiance |
|---|---|---|
| 1 | **Mossy Outpost** | Fireflies |
| 2 | **Twilight Archway** | Drifting petals & cavern arches |
| 3 | **Whispering Canopy** | Glowing pollen |
| 4 | **Amber Ruin Sanctum** | Golden dust motes |
| 5 | **Fungal Deepglow** | Luminous spores |
| 6 | **Glacial Crystal Spire** | Snowfall |
| 7 | **Stormpeak Citadel** | Rain & lightning flashes |
| 8 | **Sunken Magma Citadel** | Rising embers & Elemental Titan Boss |

### Heroes, Enemies & Combat
- **8 Playable Heroes:** *Sir Aethel* (Knight), *Lumen* (Torch Explorer), *Sylva* (Ranger), *Kael* (Shadow Rogue), *Pyra* (Flame Witch), *Aurelius* (Elder Wizard), *Bram* (Iron Dwarf), and *Thalos* (Ancient Sage)—each with unique stats, idle breathing/blinking animations, billowing capes, and starting gear.
- **10 Enemy Types & Boss:** Grounded ledge-aware foes (*Moss Goblin*, *Skeleton Knight*, *Armored Stag Beetle*, *Iron-Tusk Bruiser*, *Obsidian Rock Golem*, *Sandstone Wraith Golem*), 3 flying foes (*Bat*, *Flame Elemental*, *Frost Elemental*), and the colossal **Elemental Titan** boss.
- **18 Heirloom Weapons (4 Rarities):** 9 melee and 9 ranged weapons across **Common**, **Rare**, **Legendary**, and **Mythic** tiers with status effects (*burn*, *poison*, *chill*, *lifesteal*, *chain lightning*, *piercing*, *homing*, *explosions*).
- **Soul-Style Combat:** Regenerating shield/armor, energy pool, 3-hit melee combo with **bullet deflection/parry**, auto-aim option, **ranged weapons visible only while firing**, and the **Aethel Nova Ultimate** (clears enemy bullets and unleashes 8 homing spirit blades).
- **Run-Scoped Backpack Loadout:** Swap weapons found in chests mid-run via the Backpack. Returning to the Lobby, restarting, or switching heroes resets your run loadout cleanly.
- **Collectible Powerups:** *Swift* (haste), *Might* (damage & crit), *Aegis* (block shield), *Surge* (0 energy cost), *Magnet*, and *Heal* (+3 HP & full shield).

### Art, Audio & Customization
- **Procedural Hand-Painted Vector Graphics:** Multi-layer parallax mountains, ancient towers, glowing circular cottage windows, chimney smoke, swaying interactive grass, dynamic lighting, and silhouette-masked hurt flashes.
- **Living Background Wildlife:** Drifting clouds, bird flocks, soaring mythical creatures (dragons, phoenixes, pegasi, griffins, lantern mantas), and wandering mist animals (spirit stags & nine-tail foxes).
- **Offline Web Audio API Synthesizer:** 9 energetic multi-voice chiptune/fantasy soundtracks (lead, arpeggio, bass, and drums) plus synthesized SFX—zero audio file downloads required.
- **Optional Sprite Sheet Importer:** Available inside Settings to load custom local sprite sheets (3×3 Heroes+Goblin or 2×2 Elementals) with automatic edge flood-fill background/border cutout.
- **Live Settings:** Music/SFX volume, controls opacity, **Camera Zoom** (`78%–135%`), Auto-Aim, Dynamic Lighting, Screen Shake, and Art Mode toggle.

---

## Controls

### Mobile Touch (Landscape Recommended)
- **Left Half:** Floating draggable virtual joystick (movement + ladder climbing + drop-through)
- **Right Side:** Multi-touch action buttons — **Jump** (double-jump flip), **Sword**, **Shoot** (hold to fire), **Ultimate**, and contextual **Act** (levers, chests, portals)
- **Top Bar:** Backpack, Audio Mute, and Pause / Settings

### Desktop Keyboard
| Action | Key(s) |
|---|---|
| Move / Climb / Drop | `A` / `D` / `W` / `S` or Arrow Keys |
| Jump / Double Jump | `Space` |
| Sword Combo / Parry | `J` or `Z` |
| Shoot (Hold) | `K` or `X` |
| Ultimate (*Aethel Nova*) | `U` or `Q` |
| Interact (Lever / Chest / Portal) | `E` or `F` |
| Open Backpack | `B`, `I`, or `Tab` |
| Pause / Settings | `P` or `Escape` |

---

## Install as a Mobile App (PWA)

1. Open **[https://sathish333-git.github.io/ruins-of-aethel/](https://sathish333-git.github.io/ruins-of-aethel/)** on your phone.
2. **Android (Chrome / Edge):** Tap **⬇ Install App** inside the game, or open the browser menu (**⋮**) → **Install app** / **Add to Home screen**.
3. **iPhone / iPad (Safari):** Tap the **Share** button → **Add to Home Screen**.
4. Launch **Ruins of Aethel** from your home screen for fullscreen landscape play with offline caching.

---

## Repository Structure

```text
ruins-of-aethel/
├── index.html             # Complete self-contained game (HTML, CSS, Canvas 2D, Web Audio)
├── manifest.webmanifest   # PWA manifest (fullscreen, landscape, app metadata)
├── sw.js                  # Service worker for offline caching
├── icon-192.png           # App icon (192x192)
├── icon-512.png           # App icon (512x512)
├── README.md              # Project documentation
└── LICENSE                # MIT License
```

---

## Running Locally

Because service workers require `http://` or `https://`, you can either open `index.html` directly to play without offline installation, or serve the folder locally:

```bash
# Using Python 3
python -m http.server 8000
```

Then visit `http://localhost:8000` in your browser.

---

## Updating Cached Versions

When you deploy updates to `index.html`, bump the cache key inside `sw.js` (for example, changing `ruins-of-aethel-v1` to `ruins-of-aethel-v2`) so installed devices automatically clear the old cache and load the latest build.

---

## License

This project is licensed under the [MIT License](./LICENSE).
