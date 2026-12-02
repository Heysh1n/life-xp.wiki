🌐 **Language:** [English](Home) | [Русский](Home-ru) | [Türkçe](Home-tr) · [← Repository](https://github.com/Heysh1n/life-xp/blob/main/README.md)

# 🌟 LIFE-XP Challenge — Wiki

> **Version:** 1.6.4  
> **Minecraft:** 1.21.1, 1.21.4, 26.1, 26.2, 26.3  
> **Platforms:** Fabric & NeoForge (Architectury + Stonecutter)  
> **Java:** 21+ (`1.21.x`) / 25+ (`26.x`)  
> **Dependencies:** Architectury API, YetAnotherConfigLib (YACL) v3  
> **Optional:** Mod Menu (Fabric), JEI / EMI (for in-game recipe browsing)  
> **Repository:** [Heysh1n/life-xp](https://github.com/Heysh1n/life-xp)

---

## Overview

**LIFE-XP Challenge** is a hardcore progression mod where your experience level directly controls your character's physical capabilities. Health, damage, attack speed, reach, mining speed, and 10 other vanilla attributes scale continuously with your XP level — starting weak and building toward demigod status.

In vanilla Minecraft, experience is a disposable currency for enchanting. LIFE-XP transforms it into your **vital lifeforce**: lose your levels, lose your power. The mod features a configurable level cap (default 1000), dynamic atmospheric peril, intelligent death penalties, and a full alchemy system for protective potions.

### What's New in 1.6.4

Version 1.6.4 introduces multi-mode **Rhythm Fishing Minigames** with dynamic `0–100%` anchor distribution, **World-Bound Presets**, **Dual-Key Identity Linking**, and full **Minecraft 1.21.1–26.3** (including SDL3 cursor support on `26.3`) compatibility.

| Area | Change |
|------|--------|
| 🎣 **Rhythm Fishing Minigames** | Three server-authoritative rhythm modes (**Piano**, **osu! Circles**, and optional **Dance Duel**). Mode selection chances are configured in the **Rhythm Fishing** tab via dynamic `0–100%` split anchors (`0`, `1`, or `2` linked anchors depending on enabled modes; default `65% Piano / 35% osu!`, Duel disabled by default). |
| 🎚️ **World-Bound Presets & Singleplayer UI** | Presets are saved per world in `LifeXpGlobalData` and re-applied automatically on server start. Singleplayer/LAN hosts get a streamlined `SingleplayerPresetScreen` recommending `Vanilla+`; dedicated servers restrict selection to OP level 2 via `PresetManager`. |
| 🔗 **Dual-Key Identity Linking** | Player progression is indexed simultaneously by **UUID** and lowercased **username** so hybrid/offline servers (e.g., Ely.by) and official name changes never lose progress. |
| 🖥️ **Minecraft 26.3 & SDL3 Support** | Full Stonecutter support across `1.21.1`, `1.21.4`, `26.1`, `26.2`, and `26.3`, including `OsuFishingScreen` cursor window containment via GLFW (`< 26.3`) and SDL3 (`org.lwjgl.sdl`, `>= 26.3`). |

### What's New in 1.6.1

Version 1.6.1 brings full Minecraft 26.2 compatibility, UI polish, and beautiful new server-wide progression announcements.

| Area | Change |
|------|--------|
| ✨ **Minecraft 26.2 Support** | Full compatibility with snapshot 26.2 and the latest Java 25 ecosystem. Data-driven item definitions are now fully utilized. |
| 🎮 **Interactive Status Command** | `/lifexp status` is now fully paginated and interactive! Navigate pages with clickable arrows, view clean localized attribute names, and hover over them for detailed scaling info. |
| 🏆 **Redesigned Milestones** | Achieving 10%, 50%, and 100% of the level cap now broadcasts beautiful gradient-colored announcements to the whole server and plays custom triumph sounds on the client. |
| 🔮 **Data-Driven Enchantments** | Added two custom enchantments: **XP Harvester** (bonus XP from crops/ores) and **Anomaly Angler** (fish up Life Bottles and Dynamic XP Bottles). |
| 🪟 **UI Polish** | The vanilla durability bar has been removed from the Life Bottle, replaced with a textual Traffic Light (Green/Yellow/Red) indicator on shift-hover. |
| 🏅 **Top Leaderboard Colors** | `/lifexp top` now visually distinguishes the top 3 players (Gold / Silver / Bronze or Red) for better competitive clarity. |

### Key Features (1.5.0+)

| Area | Change |
|------|--------|
| ⚡ **O(1) Math Engine** | All attribute calculations now use closed-form piecewise-linear interpolation. No loops, no lag — even at 50,000+ levels. |
| 🧪 **XP-Shield Alchemy** | The passive energy shield has been replaced with a **brewable potion** system. Three tiers of damage absorption (25% / 50% / 75%) crafted through a new Shield Core ingredient. |
| 🟢 **Clumps XP Optimization** | Mob XP drops are consolidated into a single orb. Nearby orbs merge automatically within a 2-block radius every 5 ticks, dramatically reducing entity count on mob farms. |
| 🎴 **Origins-Style Preset Selection** | First-join players must choose a difficulty preset through a graphical card carousel. The choice is permanently locked into the world/player data. |
| 🔮 **Graphical HUD** | The text overlay has been replaced with 10 experience orb icons above the hunger bar, with dynamic color-coded level numbers. |
| 📖 **JEI / EMI Integration** | Full recipe browser support for all custom brewing recipes and item info pages. |

---

## Installation

### Requirements

* **Minecraft:** `1.21.1`, `1.21.4`, `26.1`, `26.2`, `26.3`
* **Java:** `21+` (`1.21.1` / `1.21.4`) · `25+` (`26.1`–`26.3`)
* **Release Layout & Naming:** `releases/<minecraft_version>/<platform>/` → `LifeXPChallenge-<mod_version>-<platform>-<minecraft_version>.jar`

### Fabric

1. Install [Fabric Loader](https://fabricmc.net/use/installer/) matching your target Minecraft version.
2. Download [Fabric API](https://modrinth.com/mod/fabric-api), [Architectury API (Fabric)](https://modrinth.com/mod/architectury-api), and [YACL v3 (Fabric)](https://modrinth.com/mod/yacl).
3. Drop all JARs plus the LIFE-XP Fabric JAR into `.minecraft/mods/`.
4. *(Optional)* Install [Mod Menu](https://modrinth.com/mod/modmenu), [JEI](https://modrinth.com/mod/jei), or [EMI](https://modrinth.com/mod/emi).

### NeoForge

1. Install [NeoForge](https://neoforged.net/) matching your target Minecraft version.
2. Download [Architectury API (NeoForge)](https://modrinth.com/mod/architectury-api) and [YACL v3 (NeoForge)](https://modrinth.com/mod/yacl).
3. Drop all JARs plus the LIFE-XP NeoForge JAR into `.minecraft/mods/`.
4. *(Optional)* Install [JEI](https://modrinth.com/mod/jei) or [EMI](https://modrinth.com/mod/emi) for in-game recipe browsing.

### Dedicated Servers

LIFE-XP is fully server-authoritative. All attribute scaling, death tax, and shield calculations run server-side. Clients only need the mod for HUD rendering and the preset selection screen. The mod is **required on both sides** for networking to function.

---

## Wiki Navigation

| Page | Description |
|------|-------------|
| **[Showcase & Gallery](Showcase-&-Gallery)** | Full gallery of gameplay GIFs and UI screenshots (Rhythm Fishing, XP Harvester, Combat Scaling, Presets & YACL). |
| **[Mechanics & Combat](Mechanics-&-Combat)** | Attribute scaling math, Rhythm Fishing, XP-Shield alchemy, Kill Streaks, Smart Death Tax, HUD system. |
| **[Items & Artifacts](Items-&-Artifacts)** | Shield Core, Life Bottle, Dynamic XP Bottle — crafting, usage, and mechanics. |
| **[Configuration & Presets](Configuration-&-Presets)** | Preset system, first-join GUI, YACL settings, and the full preset comparison table. |
| **[Developer Internals](Developer-Internals)** | Architectury multi-loader architecture, mixin pipeline, network protocol, and attribute lifecycle. |

---

## Quick Reference

### Supported Attributes (15 total)

All attributes scale via 3-node piecewise-linear interpolation between `startValue` → `midValue` → `endValue`, mapped across `0` → `maxLevel / 2` → `maxLevel`.

| Attribute | Vanilla Default | Core Preset (Lv 0 → Max) |
|-----------|----------------|--------------------------|
| Max Health | 20.0 | 1.0 → 12.0 → 32.0 HP |
| Movement Speed | 0.1 | 0.08 → 0.10 → 0.12 |
| Attack Damage | 1.0 | 1.0 → 2.5 → 5.0 |
| Attack Speed | 4.0 | 3.5 → 4.0 → 5.5 |
| Armor Toughness | 0.0 | 0.0 → 3.0 → 6.0 |
| Knockback Resist. | 0.0 | 0.0 → 0.2 → 0.5 |
| Block Reach | 4.5 | 4.5 → 5.0 → 6.0 |
| Entity Reach | 3.0 | 3.0 → 3.5 → 4.5 |
| Block Break Speed | 1.0 | 0.9 → 1.1 → 1.4 |
| Sneaking Speed | 0.3 | 0.3 → 0.35 → 0.45 |
| Submerged Mining | 0.2 | 0.2 → 0.7 → 2.2 |
| Sweeping Ratio | 0.0 | 0.0 → 0.15 → 0.4 |
| Safe Fall Dist. | 3.0 | 3.0 → 4.0 → 6.0 |
| Oxygen Bonus | 0.0 | 2.0 → 0.0 → −1.0 |
| Burning Time | 1.0 | 0.5 → 1.0 → 2.5 |

### Milestone Advancements

Milestones are awarded based on percentage progress toward the configured level cap:

| Milestone | Trigger | Advancement ID |
|-----------|---------|----------------|
| 🥉 Initiate | 10% of max level | `life_xp_challenge:main/milestone_10` |
| 🥈 Veteran | 50% of max level | `life_xp_challenge:main/milestone_50` |
| 🥇 Ascended | 100% of max level | `life_xp_challenge:main/milestone_100` |

---

## Localization

LIFE-XP ships with complete translations for three languages:

| Language | File |
|----------|------|
| English | `en_us.json` |
| Russian (Русский) | `ru_ru.json` |
| Turkish (Türkçe) | `tr_tr.json` |

---

## FAQ

**Q: Is this mod client-side or server-side?**  
A: Both. The mod must be installed on the server (for all game logic) and on the client (for HUD, preset screen, and YACL settings GUI).

**Q: Does it work with other mods?**  
A: Yes. LIFE-XP uses standard vanilla attribute modifiers and Mixin injections. It is compatible with most content mods. JEI and EMI are natively supported.

**Q: Can I change presets after the initial selection?**  
A: Only if the server operator has `lockPresetAfterSelection` set to `false` in the config. By default, preset choice is locked per world/player.

**Q: Will extremely high levels cause lag?**  
A: No. As of 1.6.1, all XP math uses O(1) closed-form formulas (inverse quadratic roots for level-from-XP, piecewise polynomials for XP-from-level). The attribute cache only recalculates when `experienceLevel` actually changes, ignoring `experienceProgress` updates entirely.

---

## Contributing

1. Fork the [repository](https://github.com/Heysh1n/life-xp).
2. Create a feature branch from `main`.
3. Ensure your changes compile across supported targets: `./gradlew build` (or `./gradlew -PsingleBuild=true build` for the active version).
4. Open a Pull Request with a clear description of your changes.

