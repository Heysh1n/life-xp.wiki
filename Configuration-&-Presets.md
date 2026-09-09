# ⚙ Configuration & Presets

LIFE-XP Challenge is designed around presets — curated difficulty profiles that define how aggressively experience affects your character. This page covers the first-join selection system, all available presets, and the in-game settings GUI.

---

## First-Join Preset Selection

### How It Works

When a player joins a server (or a singleplayer world) **for the first time**, the mod intercepts the login event and opens a full-screen **Preset Selection Screen** — an Origins-style card carousel that the player must interact with before they can play.

The screen cannot be closed with `Escape` or dismissed. A preset **must** be selected.

### Selection Flow

1. **Server detects first join:** The player's entity tags are checked for `lifexp_preset_chosen`. If absent, the server sends a `S2C` network packet instructing the client to open the preset screen.
2. **Client displays carousel:** The player sees a full-screen UI with preset cards. Each card shows:
   - Preset title and colored badge (e.g., "⚔ Hardcore", "🌿 Balanced")
   - Description of gameplay changes
   - Key stat modifiers
3. **Player selects a preset:** Arrow buttons (`◄` / `►`) navigate between cards. The `Select` button sends a `C2S` packet with the chosen preset ID.
4. **Server applies preset:** The config values are overwritten, attributes are recalculated, and the player's entity receives the `lifexp_preset_chosen` tag.
5. **Lock is permanent:** The tag is stored in the player's **NBT data** (entity tags), which persists across sessions, server restarts, and world reloads.

### Why the Lock?

The preset lock exists to prevent players from gaming the difficulty system — for example, starting on "Baby Mode" to accumulate easy levels, then switching to "Core" to benefit from aggressive scaling with a large level pool. Competitive or hardcore servers rely on this lock to ensure fair progression.

> **Server Operators:** The lock behavior is controlled by the `lockPresetAfterSelection` config option (default: `true`). Setting it to `false` allows players to change presets via `/lifexp preset <name>` at any time, but the first-join GUI screen will not appear again.

---

## Preset Comparison Table

LIFE-XP ships with 6 built-in presets. Each preset configures the level cap, death tax, fog behavior, Kill Streak availability, and all 15 attribute scaling curves.

| Preset | Level Cap | Death Tax | Fog | Kill Streaks | Playstyle |
|--------|:---------:|:---------:|:---:|:------------:|-----------|
| **`core`** | 1,000 | 50% | ✅ Dense → Clear | ✅ Enabled | The definitive LIFE-XP experience. Start at 1 HP with heavy fog, build toward 32 HP and expanded reach. Balanced risk and reward. |
| **`core_no_streaks`** | 1,000 | 50% | ✅ Dense → Clear | ❌ Disabled | Identical to `core` but without Kill Streak XP bonuses. Pure level grinding without combat multipliers. |
| **`purist`** | 1,000 | 100% | ❌ Off | ❌ Disabled | Clean vanilla visibility with no fog, no streak bonuses, and **full XP wipe on death**. Maximum stakes, no gimmicks. |
| **`vanilla_plus`** | 500 | 50% | ❌ Off | ✅ Enabled | A gentler curve with halved level cap and no fog. Attribute bonuses are roughly 60% of `core` values. Good for modpacks. |
| **`real_hardcore`** | 10,000 | 20% | ✅ Extreme | ✅ Enabled | Extreme long-term grind. Start at 1 HP with near-zero visibility. Even max level only restores vanilla-level stats. For masochists. |
| **`baby_mode`** | 200 | 80% | ❌ Off | ✅ Enabled | Positive-only scaling. You start at vanilla stats and grow stronger. No debuffs at low levels. High death tax to compensate. |

### Preset Details

#### `core` — LIFE-XP Core

The flagship preset. Designed for hardcore survival servers.

- **Health:** 1.0 HP at level 0 → 12.0 HP at mid → 32.0 HP at max
- **Movement:** Slightly slowed at start, slightly faster at max
- **Fog:** Starts at 4-block visibility, clears to 200 blocks at max level
- **Death Tax:** 50% base (reduced to 5% for boss kills, up to 100% for clumsy deaths)

#### `core_no_streaks` — Core Without Kill Streaks

Identical to `core` in every way, except `enableKillStreak` is set to `false`. Mob XP rewards are always 1× with no streak bonuses.

#### `purist` — Clean Hardcore

Inherits `core` attribute curves but removes all "extra" mechanics:
- **Fog:** Completely disabled
- **Kill Streaks:** Disabled
- **Death Tax:** 100% (full wipe on any death)

This preset is for players who want pure attribute scaling without visual effects or bonus systems.

#### `vanilla_plus` — Gentle Progression

A softer introduction to LIFE-XP:
- **Level Cap:** 500 (reachable in a standard playthrough)
- **Health:** 6.0 HP at level 0 → 24.0 HP at max (never drops below 3 hearts)
- **Fog:** Disabled
- **All debuffs:** Minimal or zero at level 0

#### `real_hardcore` — Extreme Grind

For servers that want a multi-month progression arc:
- **Level Cap:** 10,000
- **Health:** Starts at 1.0 HP, reaches only 20.0 HP at max (vanilla baseline)
- **Fog:** 3-block start visibility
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

```
/lifexp preset <name>
```

Where `<name>` is one of: `core`, `core_no_streaks`, `purist`, `vanilla_plus`, `real_hardcore`, `baby_mode`.

Tab-completion is supported. If preset lock is enabled and the player has already chosen a preset, the command will be rejected with an error message.

---

## Client Settings (YACL)

LIFE-XP includes an in-game configuration GUI powered by **YetAnotherConfigLib (YACL) v3**. The screen is accessible through:
- **Fabric:** Mod Menu → LIFE-XP Challenge → Configure
- **NeoForge:** Mods list → LIFE-XP Challenge → Config

### Available Client Toggles

| Setting | Config Key | Default | Description |
|---------|-----------|:-------:|-------------|
| Disable Fog | `disableFog` | `false` | Completely disables the custom atmospheric fog effect. Useful for shader pack compatibility (Iris, OptiFine, etc.) where dual fog sources cause visual artifacts. |
| Show HUD Bubbles | `showHudBubbles` | `true` | Toggles the 10-orb progress indicator above the hunger bar. The vanilla level number color change is always active regardless of this setting. |
| Lock Preset After Selection | `lockPresetAfterSelection` | `true` | When enabled, prevents changing the difficulty preset once one has been chosen (via GUI or command). |
| Enable Kill Streaks | `enableKillStreak` | `true` | Globally enables or disables the Kill Streak XP multiplier system. |

### Server-Side Configuration

The full config file is auto-generated at first launch and stored as `config/life_xp_challenge.json`. It contains:

- **Level Cap** (`maxLevel`): The maximum progression level. Attribute scaling normalizes to this value.
- **Death XP Tax** (`deathXpTax`): Base percentage of XP lost on death (before Smart Death Tax modifiers).
- **Fog Parameters** (`enableCustomFog`, `fogStartDistance`, `fogMidDistance`, `fogEndDistance`): Controls dynamic fog density from level 0 to max level.
- **Attribute Nodes**: Each of the 15 supported attributes has `startValue`, `midValue`, and `endValue` fields, plus an optional `formulaMode` for power-curve scaling.

> **Tip:** You can export a snapshot of all current config values to a preset JSON file using `/lifexp export-preset`. This is useful for sharing custom configurations between servers.

---

## Configuration Reference

### JSON Schema Overview

```jsonc
{
  "maxLevel": 1000,
  "deathXpTax": 0.5,
  "enableCustomFog": true,
  "fogStartDistance": 4.0,
  "fogMidDistance": 40.0,
  "fogEndDistance": 200.0,
  "lockPresetAfterSelection": true,
  "enableKillStreak": true,
  "showHudBubbles": true,
  "disableFog": false,
  "attributes": {
    "max_health": {
      "startValue": -19.0,
      "midValue": -8.0,
      "endValue": 12.0,
      "formulaMode": "LINEAR"
    }
    // ... 14 more attributes
  }
}
```

Attribute values are **modifiers** applied on top of vanilla defaults using `AttributeModifier.Operation.ADDITION`. For example, `max_health.startValue = -19.0` means the player's max health at level 0 is `20.0 + (-19.0) = 1.0 HP` (half a heart).
