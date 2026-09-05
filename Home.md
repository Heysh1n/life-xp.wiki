# 🌟 LIFE-XP Challenge — Wiki

> **Version:** 1.4.1  
> **Minecraft:** 1.21.1  
> **Platforms:** Fabric & NeoForge (Architectury)  
> **Java:** 21+  
> **Dependencies:** Architectury API, YetAnotherConfigLib (YACL) v3  
> **Repository:** [Heysh1n/life-xp](https://github.com/Heysh1n/life-xp)  
>
> **Developer reference:** [Developer Internals](Developer-Internals)

---

## Table of Contents

- [Overview](#overview)
  - [The Concept](#the-concept)
  - [Key Features](#key-features)
- [Installation](#installation)
  - [Client Requirements](#client-requirements)
  - [Fabric Setup](#fabric-setup)
  - [NeoForge Setup](#neoforge-setup)
  - [Dedicated Server Setup](#dedicated-server-setup)
- [Progression & Attributes](#progression--attributes)
  - [Mathematical Scaling Model](#mathematical-scaling-model)
  - [Supported Attributes Table](#supported-attributes-table)
  - [Dynamic Atmospheric Fog](#dynamic-atmospheric-fog)
- [Combat & Survival Mechanics](#combat--survival-mechanics)
  - [XP Shield (Energy Shield)](#xp-shield-energy-shield)
  - [Kill Streak XP](#kill-streak-xp)
  - [Smart Death Tax](#smart-death-tax)
- [HUD Overlay](#hud-overlay)
- [Items & Recipes](#items--recipes)
  - [Life Bottle](#1-life-bottle-life_bottle)
  - [Dynamic XP Bottle](#2-dynamic-xp-bottle-dynamic_xp_bottle)
- [Commands Reference](#commands-reference)
  - [Configuration Commands](#configuration-commands)
  - [Attribute Tuning Commands](#attribute-tuning-commands)
  - [Exporting Presets](#exporting-presets)
  - [Online Leaderboard](#online-leaderboard)
  - [Service Commands](#service-commands)
- [Presets](#presets)
  - [Preset Comparison Table](#preset-comparison-table)
  - [Applying Presets](#applying-presets)
- [Milestones & Rewards](#milestones--rewards)
  - [Advancement Tree](#advancement-tree)
  - [Milestone Rewards Table](#milestone-rewards-table)
- [Configuration Reference](#configuration-reference)
  - [JSON Schema](#json-schema)
  - [In-Game GUI (YACL)](#in-game-gui-yacl)
  - [Localization Support](#localization-support)
- [FAQ](#faq)
- [Contributing](#contributing)

---

## Overview

### The Concept

**LIFE-XP Challenge** is a modern hardcore progression mod built with the **Architectury** multi-loader framework for Minecraft **1.21.1**. It binds your character's physiological attributes, combat prowess, survival limits, and visual field of view directly to your current experience level (`experienceLevel`).

In vanilla Minecraft, experience levels are primarily spent on enchanting and anvil repairs, while death simply drops a flat cap of 100 XP points regardless of whether you had 30 or 300 levels. 

**LIFE-XP transforms experience into your vital lifeforce:**
* You begin fragile and handicapped (0.5 hearts in hardcore, slowed movement, claustrophobic fog).
* Every level earned expands your maximum health, damage, attack speed, reach distance, and environmental resistance.
* High-level players become demigods, but carrying high levels carries extreme danger.
* Your experience functions as an active **Energy Shield**, absorbing incoming damage before it strikes your health bar.
* Dying imposes a calculated **Smart Death Tax** based on the nature of your demise.

---

### Key Features

| Feature | Description |
|---------|-------------|
| **Multi-Platform Parity** | 100% unified feature set across both **Fabric** and **NeoForge** 1.21.1 via Architectury. |
| **Dynamic Attribute Scaling** | 15 vanilla player attributes continuously recalculate across 3 piecewise linear progression nodes. |
| **Energy XP Shield** | Damage drains XP points prior to impacting health. Includes a 10% Perfect Block mechanic. |
| **Kill Streak XP** | Consecutive mob kills grant up to +100% (x2) XP multiplier, resetting upon death. |
| **Smart Death Tax** | Loss penalty scales by damage type: clumsy deaths lose up to 100% XP; boss kills lose only 10%. |
| **Atmospheric Level Fog** | Dense black fog blinds beginners and clears outward as levels increase. |
| **Life Bottle Item** | Stores the player's full 41-slot inventory upon death, with built-in Void retrieval protection. |
| **Dynamic XP Bottle** | Siphons and stores player XP with fluid color shifting from emerald green to deep teal. |
| **On-Screen HUD** | Clean top-left UI showing level cap progression, level progress %, and kill streak status. |
| **Milestone Advancements** | Custom advancements, sound effects, and server-wide rewards at levels 100, 250, and 500. |
| **In-Game YACL GUI** | Rich configuration screen with preset buttons, sliders, and tooltips in Mod Menu / Mods list. |
| **Tri-Lingual Localization** | Complete translation files for English (`en_us`), Russian (`ru_ru`), and Turkish (`tr_tr`). |

---

## Installation

### Client Requirements

* **Minecraft:** `1.21.1`
* **Java:** `21` or newer

### Fabric Setup

1. Install [Fabric Loader](https://fabricmc.net/) for Minecraft `1.21.1`.
2. Install required dependencies into your `.minecraft/mods/` folder:
   * [Architectury API (Fabric)](https://curseforge.com/minecraft/mc-mods/architectury-api) `13.0.8+`
   * [Fabric API](https://curseforge.com/minecraft/mc-mods/fabric-api)
   * [YetAnotherConfigLib (YACL) v3](https://curseforge.com/minecraft/mc-mods/yacl) `3.6.1+`
   * *(Recommended)* [Mod Menu](https://curseforge.com/minecraft/mc-mods/modmenu)
3. Download `life_xp_challenge-1.4.1-fabric.jar` and place it in `.minecraft/mods/`.

### NeoForge Setup

1. Install [NeoForge](https://neoforged.net/) for Minecraft `1.21.1` (tested on `21.1.77+`).
2. Install required dependencies into your `.minecraft/mods/` folder:
   * [Architectury API (NeoForge)](https://curseforge.com/minecraft/mc-mods/architectury-api) `13.0.8+`
   * [YetAnotherConfigLib (YACL) v3 (NeoForge)](https://curseforge.com/minecraft/mc-mods/yacl) `3.6.1+`
3. Download `life_xp_challenge-1.4.1-neoforge.jar` and place it in `.minecraft/mods/`.

### Dedicated Server Setup

* The mod is fully compatible with dedicated multiplayer servers.
* Install the mod and dependencies onto the server's `mods/` directory.
* Client-side HUD and color tinting features are automatically synchronized from the server over lightweight Architectury network payloads.

---

## Progression & Attributes

### Mathematical Scaling Model

Attributes are recalculated dynamically whenever player experience changes, items are equipped, or presets are loaded. Rather than simple linear growth, the mod uses **piecewise linear interpolation** across three discrete anchor points:

```
Attribute Value
      ^
endVal|                              * (at maxLevel)
      |                             /
      |                            /
midVal|              * (at maxLevel / 2)
      |             /
      |            /
strtVal* (at Lvl 0)
      +--------------+---------------+--------> Experience Level
      0         maxLevel / 2     maxLevel
```

#### Exact Formula

For any target level $L$:

1. **Lower Half** ($0 \le L \le \frac{\text{maxLevel}}{2}$):
   $$\text{Value}(L) = \text{startValue} + (\text{midValue} - \text{startValue}) \times \left( \frac{L}{\text{maxLevel} / 2} \right)$$

2. **Upper Half** ($\frac{\text{maxLevel}}{2} < L \le \text{maxLevel}$):
   $$\text{Value}(L) = \text{midValue} + (\text{endValue} - \text{midValue}) \times \left( \frac{L - \frac{\text{maxLevel}}{2}}{\frac{\text{maxLevel}}{2}} \right)$$

3. **Level Cap** ($L > \text{maxLevel}$):
   $$\text{Value}(L) = \text{endValue}$$

---

### Supported Attributes Table

All 15 attributes are fully customizable in `life_xp_challenge.json` or via `/lifexp set`:

| Attribute Key | Direction | Default (Core Preset) | Description |
|---|:---:|:---:|---|
| `max_health` | `DIRECT` | `1.0 -> 20.0 -> 40.0` | Maximum health points (20.0 HP = 10 hearts). |
| `movement_speed` | `DIRECT` | `0.05 -> 0.1 -> 0.15` | Movement speed modifier (Vanilla base: 0.1). |
| `attack_damage` | `DIRECT` | `0.5 -> 1.0 -> 3.0` | Unarmed base damage and weapon scaling bonus. |
| `attack_speed` | `DIRECT` | `2.5 -> 4.0 -> 6.0` | Weapon recovery cooldown rate. |
| `armor_toughness` | `DIRECT` | `0.0 -> 4.0 -> 12.0` | Inherent armor toughness to reduce armor-piercing damage. |
| `knockback_resistance` | `DIRECT` | `0.0 -> 0.3 -> 0.8` | Resistance to physical enemy knockback. |
| `block_interaction_range` | `DIRECT` | `3.0 -> 4.5 -> 7.0` | Distance at which blocks can be placed or opened. |
| `entity_interaction_range` | `DIRECT` | `2.0 -> 3.0 -> 5.5` | Reach distance for melee combat and entity interaction. |
| `block_break_speed` | `DIRECT` | `0.5 -> 1.0 -> 2.5` | Mining and block breaking speed modifier. |
| `sneaking_speed` | `DIRECT` | `0.3 -> 0.5 -> 0.9` | Movement speed while holding Shift. |
| `submerged_mining_speed` | `DIRECT` | `0.2 -> 0.6 -> 1.0` | Underwater block harvesting penalty negation. |
| `sweeping_damage_ratio` | `DIRECT` | `0.2 -> 0.5 -> 1.0` | Multiplier for sword sweeping area-of-effect damage. |
| `safe_fall_distance` | `DIRECT` | `2.0 -> 3.0 -> 10.0` | Free-fall distance before fall damage triggers. |
| `oxygen_bonus` | `DIRECT` | `0.0 -> 10.0 -> 50.0` | Underwater breath capacity before drowning begins. |
| `burning_time` | `INVERSE` | `3.0 -> 1.0 -> 0.2` | Multiplier for duration spent burning in fire or lava. |

---

### Dynamic Atmospheric Fog

To reinforce the sense of vulnerability, the client visual fog distance scales with level:

* **Level 0:** Fog distance clamps to `fogStartDistance` (default: 20 blocks). Below 15 blocks, fog tint is forced to pitch black.
* **Mid Level:** Fog expands to `fogMidDistance` (default: 128 blocks).
* **Max Level:** Fog recedes to `fogEndDistance` (default: 256 blocks), providing clear visibility.
* Can be toggled at any time:
  ```bash
  /lifexp set enableCustomFog false
  ```

---

## Combat & Survival Mechanics

### XP Shield (Energy Shield)

Introduced in version 1.4.0 and rebalanced in 1.4.1, the **Energy Shield** mechanic intercepts damage directly within `Player.actuallyHurt` (after armor, toughness, and enchantment reductions are applied).

```
Incoming Attack
      │
      ▼
Armor & Enchantment Reductions
      │
      ▼
[ Energy XP Shield Interception ]
      ├─ Roll: Perfect Block? (10% chance)
      │    ├─ YES: 100% damage absorbed. Consumes 10% of total player XP.
      │    │       Plays AMETHYST_BLOCK_CHIME.
      │    │
      │    └─ NO:  Partial Absorption (50% of damage absorbed).
      │            Consumes 10 XP points per absorbed damage point.
      │            Plays AMETHYST_BLOCK_HIT.
      ▼
Remaining Unabsorbed Damage Hits Health Bar
```

#### Mechanics Details:
1. **Partial Absorption (`xpShieldAbsorptionPercent = 0.5`):** By default, 50% of incoming damage is deflected into the shield. If the player takes 6 damage (3 hearts), 3 damage is absorbed by spending 30 XP points, and 3 damage passes to health.
2. **Perfect Block (`xpShieldPerfectBlockChance = 0.1`):** A 10% chance triggers an absolute block, completely negating 100% of damage regardless of how severe the blow was.
3. **Perfect Block Cost (`xpShieldPerfectBlockCost = 0.1`):** A perfect block immediately burns **10% of the player's total accumulated XP pool**. The higher your level, the heavier the cost of total immunity.
4. **Depletion:** If the player has insufficient XP to cover the absorption, all remaining XP is consumed, and the leftover unabsorbed damage hits the health bar.

---

### Kill Streak XP

Continuous combat without dying empowers the player with increasing experience yields:

* Every mob slain increments the player's streak count by **+1**.
* Each streak point grants **+1% bonus experience** to all collected XP.
* Capped at **100 kills (+100% bonus, equivalent to 2x XP multiplier)**.
* Every 10 consecutive kills displays an actionbar toast:
  `🔥 Kill Streak: 10 (XP +10%)`
* Active streak count is synced to the client and displayed in the HUD.
* **Dying immediately resets the streak to 0.**

---

### Smart Death Tax

Unlike vanilla's arbitrary 100 XP drop limit, LIFE-XP calculates death penalties from total accumulated experience, dynamically adjusting the tax based on the `DamageSource`:

#### 1. Clumsy & Environmental Deaths (5x Penalty)
* **Triggers:** Falling (`IS_FALL`), Lava (`lava`), Fire (`IS_FIRE`), Drowning (`IS_DROWNING`), Suffocation (`inWall`), Starvation (`starve`).
* **Multiplier:** Base tax multiplied by **5.0x** (capped at 100%).
* *Example:* With a 10% base tax, dying in lava burns **50%** of total XP.

#### 2. Heroic Boss Battles (0.1x Penalty)
* **Triggers:** Slain by the **Wither**, **Warden**, or **Ender Dragon**.
* **Multiplier:** Base tax multiplied by **0.1x** (reduction by a factor of 10).
* *Example:* Even on a 100% hardcore tax, falling to the Warden only penalizes **10%** of total XP.

#### 3. Standard Deaths (1.0x Base Tax)
* **Triggers:** Common mob encounters (Zombies, Skeletons, Creepers) or PvP duels.
* **Multiplier:** Standard `deathXpTax` from configuration (default: 1.0 = 100%).

---

## HUD Overlay

The client HUD overlay renders in the top-left screen corner, providing immediate feedback on survival parameters:

```text
+------------------------------------------+
| Lvl 85 / 1000                            |
| [===================-------------------] |  <-- Progress bar to maxLevel
| XP: 64%                                  |  <-- Progress to next level
| * Streak: 30 (+30%)                      |  <-- Active kill streak
+------------------------------------------+
```

* **Level Progress Bar:** Renders green during progression and transitions to radiant **Gold** upon reaching `maxLevel`.
* **Clean Rendering:** Automatically suppresses when `F1` (hide GUI) is toggled or when `F3` debug screen is active.
* **Network Synchronized:** Kill streak count is transmitted over custom S2C packets (`life_xp_challenge:sync_streak`).

---

## Items & Recipes

### 1. Life Bottle (`life_xp_challenge:life_bottle`)

An enchanted glass phial containing concentrated soul essence.

```text
Crafting Recipe:
+-------------------+-------------------+-------------------+
| Gold Ingot        | Amethyst Shard    | Gold Ingot        |
+-------------------+-------------------+-------------------+
| Glass Block       | Totem of Undying  | Glass Block       |
+-------------------+-------------------+-------------------+
| Obsidian          | Glass Bottle      | Obsidian          |
+-------------------+-------------------+-------------------+
```

#### Capabilities:
* **Death Inventory Retention:** If present in the player's inventory during death, it intercepts the drops of all **41 inventory slots** (main inventory, armor slots, off-hand) and seals them inside the bottle.
* **Immunity:** The dropped bottle entity is immune to fire, lava, and explosions.
* **Death Coordinates:** Automatically prints death coordinates to the chat:  
  `[LIFE-XP Challenge] You died at coordinates: X: 124, Y: 68, Z: -542`
* **Void Protection:** If you plummet into the Void (Y < -64), the bottle automatically recovers your inventory and restores it upon respawn.
* **Restoration:** Hold the filled bottle and press **Shift + Right-Click** to unpack all saved items directly back into their original equipment slots.
* **Durability:** Has 3 maximum uses. Costs 1 durability per saved death.
* **Visual States:** Tint turns **Red** when empty/ready, and **Amber Gold** when containing stored inventory.

---

### 2. Dynamic XP Bottle (`dynamic_xp_bottle`)

A rechargeable personal experience repository.

```text
Crafting Recipe:
+-------------------+-------------------+-------------------+
| Amethyst Shard    | Lapis Lazuli      | Amethyst Shard    |
+-------------------+-------------------+-------------------+
| Lapis Lazuli      | Bottle o' Enchant | Lapis Lazuli      |
+-------------------+-------------------+-------------------+
| Redstone Dust     | Glass Bottle      | Redstone Dust     |
+-------------------+-------------------+-------------------+
```

#### Capabilities:
* **Channeling XP:** Hold **Shift + Right-Click** to continuously siphon player XP into the bottle (10% storage tax).
* **Instant Extraction:** Press **Right-Click** (without Shift) to instantly consume all stored XP.
* **Dynamic Color Interpolation:** Liquid tint dynamically shifts based on fill ratio (from bright lime green `0xA0FF3C` to deep teal as stored XP nears 3,000 points).

---

## Commands Reference

All commands use the `/lifexp` root and require operator permission level 2 (or enabled cheats).

### Configuration Commands

```bash
# Query any configuration key
/lifexp get <parameter>

# Modify any configuration key
/lifexp set <parameter> <value>
```

| Parameter | Type | Allowed Values | Description |
|---|:---:|:---:|---|
| `maxLevel` | Integer | `1` - `100000` | XP level at which all attributes reach `endValue`. |
| `deathXpTax` | Double | `0.0` - `1.0` | Base fraction of XP lost on death. |
| `deathCoords` | Boolean | `true` / `false` | Announce death coordinates in chat. |
| `enableCustomFog` | Boolean | `true` / `false` | Enable XP-scaled atmospheric fog. |
| `fogStartDistance`| Double | `1.0` - `1024.0` | Fog render distance at level 0. |
| `fogMidDistance` | Double | `1.0` - `1024.0` | Fog render distance at maxLevel / 2. |
| `fogEndDistance` | Double | `1.0` - `1024.0` | Fog render distance at maxLevel. |
| `xpShieldEnable` | Boolean | `true` / `false` | Enable Energy XP Shield damage absorption. |
| `xpShieldAbsorb` | Double | `0.0` - `1.0` | Percentage of damage absorbed by XP shield. |
| `xpShieldBlockChance` | Double | `0.0` - `1.0` | Chance of triggering 100% Perfect Block. |
| `xpShieldBlockCost` | Double | `0.0` - `1.0` | Percent of total XP burned on Perfect Block. |
| `xpShieldPoints` | Integer | `1` - `1000` | XP points spent per 1 HP of damage absorbed. |

---

### Attribute Tuning Commands

Tune the interpolation anchors of any specific attribute in real time:

```bash
/lifexp set <attribute> start <value>
/lifexp set <attribute> mid <value>
/lifexp set <attribute> end <value>
```

*Example:*
```bash
/lifexp set max_health start 4.0
/lifexp set max_health mid 20.0
/lifexp set max_health end 60.0
```

---

### Exporting Presets

```bash
/lifexp export
```
Exports your server or world's active configuration into clipboard-ready JSON. Clicking the resulting chat notification copies the complete configuration directly to your system clipboard.

---

### Online Leaderboard

```bash
/lifexp top
```
Displays an in-game scoreboard ranking the top 10 online players by experience level.

---

### Service Commands

* `/lifexp reload` — Reloads `config/life_xp_challenge.json` from disk and triggers immediate attribute recalculation for all connected players.
* `/lifexp status` — Prints a diagnostic report of active settings and attribute nodes.

---

## Presets

The mod includes 4 pre-tuned difficulty profiles accessible via `/lifexp preset <name>` or the YACL GUI:

### Preset Comparison Table

| Feature | ☠ `core` | 💚 `vanilla_plus` | 🍼 `baby_mode` | 🔥 `real_hardcore` |
|---|:---:|:---:|:---:|:---:|
| **Starting HP** | **1.0 (0.5 heart)** | **6.0 (3 hearts)** | **20.0 (10 hearts)** | **1.0 (0.5 heart)** |
| **Max HP** | 40.0 (20 hearts) | 24.0 (12 hearts) | 30.0 (15 hearts) | 40.0 (20 hearts) |
| **maxLevel** | 1,000 | 500 | 200 | 10,000 |
| **Atmospheric Fog** | Enabled (20-256 blocks) | Disabled | Disabled | Enabled (15-180 blocks) |
| **Death XP Tax** | 100% | 50% | 10% | 100% |
| **Starting Speed** | 0.05 (Half speed) | 0.08 | 0.1 (Normal) | 0.04 (Crawl) |
| **Fire Burn Multiplier** | 3.0x -> 0.2x | 1.0x -> 0.5x | 1.0x -> 0.1x | 5.0x -> 0.5x |
| **Intended Audience** | Pure Hardcore Survival | Cooperative SMP | Casual Play | Total Sadists |

### Applying Presets

```bash
/lifexp preset core
/lifexp preset vanilla_plus
/lifexp preset baby_mode
/lifexp preset real_hardcore
```

---

## Milestones & Rewards

Reaching major level milestones triggers server-wide announcements, victory chimes (`ui.toast.challenge_complete`), and automatic reward dispatches.

### Advancement Tree

```text
[ LifeXP Challenge ] (Root: granted on login)
         │
         ├──> [ Live and Learn ] (Level 100)
         │              │
         │              └──> [ Diamond Hardened ] (Level 250)
         │                             │
         │                             └──> [ Absolute Power ] (Level 500)
```

### Milestone Rewards Table

| Milestone | Title | Requirements | Rewards |
|---|---|:---:|---|
| **Tier I** | *Live and Learn* | Reach Level 100 | 1x Totem of Undying, 5x Golden Apples |
| **Tier II** | *Diamond Hardened* | Reach Level 250 | 1x Enchanted Golden Apple, 1x Diamond Block |
| **Tier III** | *Absolute Power* | Reach Level 500 | 1x Nether Star, 3x Totems of Undying |

*All milestone functions are located in `data/life_xp_challenge/function/rewards/` and can be customized via datapacks.*

---

## Configuration Reference

### JSON Schema

The primary configuration file is located at `config/life_xp_challenge.json`:

```json
{
  "maxLevel": 1000,
  "deathXpTax": 1.0,
  "showDeathCoordinates": true,
  "enableCustomFog": true,
  "fogStartDistance": 20.0,
  "fogMidDistance": 128.0,
  "fogEndDistance": 256.0,
  "enableXpShield": true,
  "xpShieldPointsPerDamage": 10,
  "xpShieldAbsorptionPercent": 0.5,
  "xpShieldPerfectBlockChance": 0.1,
  "xpShieldPerfectBlockCost": 0.1,
  "nodes": {
    "max_health": {
      "startValue": 1.0,
      "midValue": 20.0,
      "endValue": 40.0,
      "direction": "DIRECT"
    },
    "movement_speed": {
      "startValue": 0.05,
      "midValue": 0.1,
      "endValue": 0.15,
      "direction": "DIRECT"
    },
    "burning_time": {
      "startValue": 3.0,
      "midValue": 1.0,
      "endValue": 0.2,
      "direction": "INVERSE"
    }
  }
}
```

---

### In-Game GUI (YACL)

Access the configuration GUI directly in-game:
* **Fabric:** Open **Mod Menu** -> Select **LIFE-XP Challenge** -> Click **Settings** (gear icon).
* **NeoForge:** Open **Mods** list -> Select **LIFE-XP Challenge** -> Click **Config**.

The interface organizes options into:
1. **Presets:** One-click application buttons for `core`, `vanilla_plus`, `baby_mode`, and `real_hardcore`.
2. **General:** Level caps, taxes, fog sliders, and Energy Shield controls.
3. **Attributes:** Interactive sliders for all 15 attribute keys with real-time validation.

---

### Localization Support

The mod features complete localization across all UI screens, chat announcements, item tooltips, and advancements:

* 🇬🇧 **English (`en_us`)** — Default
* 🇷🇺 **Russian (`ru_ru`)** — Полная локализация
* 🇹🇷 **Turkish (`tr_tr`)** — Tam Türkçe yerelleştirme

---

## FAQ

#### Q: Why did I spawn with only half a heart?
A: You are using the default `core` or `real_hardcore` preset! As you gather experience, your health will scale up to 20 hearts. If you prefer normal starting health, run `/lifexp preset baby_mode`.

#### Q: Does KeepInventory disable the mod?
A: The mod respects `keepInventory`. If `keepInventory` is set to `true`, the Death XP Tax is disabled and inventory is preserved normally.

#### Q: How does Energy Shield interact with armor?
A: Energy Shield calculates damage *after* armor and resistance reductions have taken effect. Your armor protects your XP pool by reducing the incoming damage value that the shield needs to absorb.

#### Q: Can I run this on a server where players use vanilla clients?
A: No, players must have the mod installed to properly register custom items, HUD rendering, fog effects, and sound events.

---

## Contributing

Contributions, bug reports, and balance suggestions are welcome on GitHub:
* **Issue Tracker:** [GitHub Issues](https://github.com/Heysh1n/life-xp/issues)
* **Pull Requests:** [GitHub Pull Requests](https://github.com/Heysh1n/life-xp/pulls)
