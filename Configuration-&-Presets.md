🌐 **Language:** [English](Configuration-&-Presets) | [Русский](Configuration-&-Presets-ru) | [Türkçe](Configuration-&-Presets-tr) · [← Wiki Home](Home)

# ⚙ Configuration & Presets

LIFE-XP Challenge is designed around presets — curated difficulty profiles that define how aggressively experience affects your character. This page covers the first-join selection system, all available presets, and the in-game settings GUI.

---

## First-Join Preset Selection

### How It Works

When a player joins a server (or a singleplayer world) **for the first time**, the mod intercepts the login event and opens a full-screen **Preset Selection Screen** — an Origins-style card carousel (or the streamlined `SingleplayerPresetScreen` recommending `Vanilla+` in singleplayer/LAN) that the host/operator interacts with before playing.

The screen cannot be closed with `Escape` or dismissed. A preset **must** be selected.

### Selection Flow

1. **Server detects first join:** World preset state (`WorldPresetChosen`) and player tags are checked. If no preset has been chosen yet, the server sends an `S2C` network packet instructing the authorized client (singleplayer/LAN host or OP level 2 on dedicated servers) to open the preset screen.
2. **Client displays selection UI:** The player sees either `SingleplayerPresetScreen` (with a quick recommendation for `Vanilla+` and an **Other Presets** button) or the full-screen `PresetSelectionScreen` carousel. Each card shows:
   - Preset title and colored badge (e.g., "⚔ Hardcore", "🌿 Balanced")
   - Description of gameplay changes
   - Key stat modifiers
3. **Player selects a preset:** Arrow buttons (`◄` / `►`) navigate between cards. The `Select` button sends a `C2S` packet with the chosen preset ID.
4. **Server applies preset:** The config values are overwritten, attributes are recalculated, and the world's bound preset is persisted in `LifeXpGlobalData` (`world/data/lifexp_players.dat`).
5. **Enforcement & Lock:** On every server start and `/lifexp reload`, `PresetManager.enforceWorldPreset` re-applies the world's bound preset over balance fields, while GUI changes enforce a 72-hour cooldown lock.

### Why the Lock?

The preset lock exists to prevent players from gaming the difficulty system — for example, starting on "Baby Mode" to accumulate easy levels, then switching to "Core" to benefit from aggressive scaling with a large level pool. Competitive or hardcore servers rely on this lock to ensure fair progression.

> **Server Operators:** The lock behavior is controlled by the `lockPresetAfterSelection` config option (default: `true`). Setting it to `false` allows authorized operators to change presets via `/lifexp preset <name>` at any time, while the first-join GUI screen will not appear again.

---

## Preset Comparison Table

LIFE-XP ships with 6 built-in presets. Each preset configures the level cap, death tax, visual peril behavior, Kill Streak availability, and all 15 attribute scaling curves.

| Preset | Level Cap | Death Tax | Visual Peril (Vignette & Ash) | Kill Streaks | Playstyle |
|--------|:---------:|:---------:|:---:|:------------:|-----------|
| **`core`** | 1,000 | 50% | ✅ Active (<50% XP Vignette, <10% Ash) | ✅ Enabled | The definitive LIFE-XP experience. Start at 1 HP with heavy visual peril at low levels, build toward 32 HP and expanded reach. Balanced risk and reward. |
| **`core_no_streaks`** | 1,000 | 50% | ✅ Active (<50% XP Vignette, <10% Ash) | ❌ Disabled | Identical to `core` but without Kill Streak XP bonuses. Pure level grinding without combat multipliers. |
| **`purist`** | 1,000 | 100% | ❌ Off | ❌ Disabled | Clean vanilla visibility with no visual peril, no streak bonuses, and **full XP wipe on death**. Maximum stakes, no gimmicks. |
| **`vanilla_plus`** | 500 | 50% | ❌ Off | ✅ Enabled | A gentler curve with halved level cap and no visual peril. Attribute bonuses are roughly 60% of `core` values. Good for modpacks. |
| **`real_hardcore`** | 10,000 | 20% | ✅ Active (<50% XP Vignette, <10% Ash) | ✅ Enabled | Extreme long-term grind. Start at 1 HP with near-zero visibility. Even max level only restores vanilla-level stats. For masochists. |
| **`baby_mode`** | 200 | 80% | ❌ Off | ✅ Enabled | Positive-only scaling. You start at vanilla stats and grow stronger. No debuffs at low levels. High death tax to compensate. |

### Preset Details

#### `core` — LIFE-XP Core

The flagship preset. Designed for hardcore survival servers.

- **Health:** 1.0 HP at level 0 → 12.0 HP at mid → 32.0 HP at max
- **Movement:** Slightly slowed at start, slightly faster at max
- **Visual Peril:** Active vignette and ash at low XP.
- **Death Tax:** 50% base (reduced to 5% for boss kills, up to 100% for clumsy deaths)

#### `core_no_streaks` — Core Without Kill Streaks

Identical to `core` in every way, except `enableKillStreak` is set to `false`. Mob XP rewards are always 1× with no streak bonuses.

#### `purist` — Clean Hardcore

Inherits `core` attribute curves but removes all "extra" mechanics:
- **Visual Peril:** Disabled.
- **Kill Streaks:** Disabled
- **Death Tax:** 100% (full wipe on any death)

This preset is for players who want pure attribute scaling without visual effects or bonus systems.

#### `vanilla_plus` — Gentle Progression

A softer introduction to LIFE-XP:
- **Level Cap:** 500 (reachable in a standard playthrough)
- **Health:** 6.0 HP at level 0 → 24.0 HP at max (never drops below 3 hearts)
- **Visual Peril:** Disabled.
- **All debuffs:** Minimal or zero at level 0

#### `real_hardcore` — Extreme Grind

For servers that want a multi-month progression arc:
- **Level Cap:** 10,000
- **Health:** Starts at 1.0 HP, reaches only 20.0 HP at max (vanilla baseline)
- **Visual Peril:** Active vignette and ash at low XP.
- **Death Tax:** Only 20% base — because reaching high levels already takes enormous effort

#### `baby_mode` — Casual Positive Scaling

No penalties at level 0. All attributes start at or above vanilla values and only increase:
- **Health:** 20.0 → 40.0 → 60.0 HP
- **Attack Damage:** +2 → +5 → +10
- **Death Tax:** 80% — generous scaling is balanced by harsh death penalties

---

## Applying Presets

### Via GUI (First Join)

Automatic — the preset screen opens on first join. See [First-Join Preset Selection](#first-join-preset-selection) above.

### Via Command

Server operators and players with permission can apply presets at any time (if lock is disabled):

```text
/lifexp preset <name>
```

Where `<name>` is one of: `core`, `core_no_streaks`, `purist`, `vanilla_plus`, `real_hardcore`, `baby_mode`.

Tab-completion is supported. If preset lock is enabled and the world already has a chosen preset, the command will be rejected with an error message.

---

## Client Settings (YACL)

LIFE-XP includes a 4-tab in-game configuration GUI powered by **YetAnotherConfigLib (YACL) v3** (`Presets`, `General`, `Attributes`, and `Fishing`). The screen is accessible through:
- **Fabric:** Mod Menu → LIFE-XP Challenge → Configure
- **NeoForge:** Mods list → LIFE-XP Challenge → Config

### Fishing Configuration (YACL)

![YACL Config: Fishing Tab](https://raw.githubusercontent.com/Heysh1n/life-xp/main/.github/media/fishing_config.gif)

All fishing minigame settings live in the single **Fishing** tab (`ConfigFishingTab` → `FishingConfig`), organized into three groups:

| Group | Setting | Config Key | Default | Range | Description |
|-------|---------|-----------|:-------:|:-----:|-------------|
| **General Fishing** | Enable Fishing Minigame | `enabled` | `true` | `bool` | Replaces instant retrieval on bite with `FishingScreen`. |
| **General Fishing** | Auto-Start on Bite | `autoStartOnBite` | `false` | `bool` | Opens the minigame immediately when a fish bites without pressing Right Click. |
| **General Fishing** | Skip Junk Catches | `skipJunk` | `false` | `bool` | Awards Junk catches instantly like vanilla without opening the minigame. |
| **General Fishing** | Allow in Creative / Spectator | `allowInCreative` | `false` | `bool` | Permits launching the minigame in Creative or Spectator mode. |
| **General Fishing** | Abort on Damage | `abortOnDamage` | `true` | `bool` | Taking damage cancels the catch safely without extra XP penalty. |
| **General Fishing** | Announce Rare Catches | `announceRareCatch` | `false` | `bool` | Broadcasts a chat message when a player lands a Rare catch (or Perfect Treasure). |
| **Reel & Tension Balance** | Difficulty Multiplier | `difficultyScale` | `1.0` | `0.5–2.0` | Scales fish movement speed and line tension buildup. |
| **Reel & Tension Balance** | Catch Zone at Lvl 0 | `catchZoneStart` | `0.24` | `0.14–0.50` | Catch zone bar height fraction at level 0. |
| **Reel & Tension Balance** | Catch Zone at Mid Lvl | `catchZoneMid` | `0.30` | `0.16–0.55` | Catch zone bar height fraction at `maxLevel / 2`. |
| **Reel & Tension Balance** | Catch Zone at Max Lvl | `catchZoneEnd` | `0.38` | `0.18–0.60` | Catch zone bar height fraction at `maxLevel`. |
| **XP & Bonus Drops** | Base Catch XP | `baseCatchXp` | `6` | `0–200` | Base XP granted on any successful catch (`+2` per landed strike, up to 5). |
| **XP & Bonus Drops** | Perfect Bonus XP | `perfectBonusXp` | `20` | `0–500` | Extra XP awarded on a **Perfect** catch. |
| **XP & Bonus Drops** | XP Lost on Fail | `xpLossOnFail` | `10` | `0–200` | XP deducted when the line snaps or timer expires (never below 0). |
| **XP & Bonus Drops** | Perfect Bonus Drop Chance | `perfectBonusDropChance` | `0.85` | `0.0–1.0` | Chance for an extra `FISHING_TREASURE` loot roll on a **Perfect** catch. |

> **JSON-only setting:** `waterLostGraceTicks` (default `20`, range `1–200`) sets how many consecutive ticks the bobber can be out of water before aborting the session.

### Available Client Toggles

| Setting | Config Key | Default | Description |
|---------|-----------|:-------:|-------------|
| Disable Visual Peril | `disableVisualPeril` | `false` | Completely disables the custom vignette and ash particles at low health/XP. |
| Show HUD Bubbles | `showHudBubbles` | `true` | Toggles the 10-orb progress indicator above the hunger bar. The vanilla level number color change is always active regardless of this setting. |
| Lock Preset After Selection | `lockPresetAfterSelection` | `true` | When enabled, prevents changing the difficulty preset once one has been chosen (via GUI or command). |
| Enable Kill Streaks | `enableKillStreak` | `true` | Globally enables or disables the Kill Streak XP multiplier system. |

### Server-Side Configuration

The full config file is auto-generated at first launch and stored as `config/life_xp_challenge.json`. It contains:

- **Level Cap** (`maxLevel`): The maximum progression level. Attribute scaling normalizes to this value.
- **Death XP Tax** (`deathXpTax`): Base percentage of XP lost on death (before Smart Death Tax modifiers).
- **Visual Peril Parameters** (`disableVisualPeril`): Controls dynamic vignette and ash particles.
- **Attribute Nodes**: Each of the 15 supported attributes has `startValue`, `midValue`, and `endValue` fields, plus an optional `formulaMode` for power-curve scaling.

> **Tip:** You can export a snapshot of all current config values to a preset JSON file using `/lifexp export-preset`. This is useful for sharing custom configurations between servers.

---

## Configuration Reference

### JSON Schema Overview

```jsonc
{
  "maxLevel": 1000,
  "deathXpTax": 0.5,
  "lockPresetAfterSelection": true,
  "enableKillStreak": true,
  "showHudBubbles": true,
  "disableVisualPeril": false,
  "attributes": {
    "max_health": {
      "startValue": -19.0,
      "midValue": -8.0,
      "endValue": 12.0,
      "formulaMode": "LINEAR"
    }
    // ... 14 more attributes
  },
  "fishing": {
    "enabled": true,
    "allowInCreative": false,
    "autoStartOnBite": false,
    "skipJunk": false,
    "abortOnDamage": true,
    "announceRareCatch": false,
    "catchZoneStart": 0.24,
    "catchZoneMid": 0.30,
    "catchZoneEnd": 0.38,
    "difficultyScale": 1.0,
    "perfectBonusDropChance": 0.85,
    "baseCatchXp": 6,
    "perfectBonusXp": 20,
    "xpLossOnFail": 10,
    "waterLostGraceTicks": 20
  }
}
```

Attribute values are **modifiers** applied on top of vanilla defaults using `AttributeModifier.Operation.ADDITION`. For example, `max_health.startValue = -19.0` means the player's max health at level 0 is `20.0 + (-19.0) = 1.0 HP` (half a heart).

