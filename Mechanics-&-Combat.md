🌐 **Language:** [English](Mechanics-&-Combat) | [Русский](Mechanics-&-Combat-ru) | [Türkçe](Mechanics-&-Combat-tr) · [← Wiki Home](Home)

# ⚔ Mechanics & Combat

This page covers the core gameplay systems of LIFE-XP Challenge: how your experience drives your attributes, how the XP-Shield potion protects you, how Kill Streaks amplify your rewards, how Reel & Tension Fishing works, and how the HUD communicates it all.

---

## Dynamic Attribute Scaling

### How It Works

LIFE-XP continuously modifies 15 vanilla player attributes based on your current experience level. The scaling uses **piecewise-linear interpolation** across three configurable nodes:

```text
Level 0           →  startValue
Level maxLevel/2  →  midValue
Level maxLevel    →  endValue
```

For any level `L` between two nodes, the attribute value is calculated by simple linear interpolation — a single multiplication and addition. **There are no loops or iterative calculations.** The entire computation runs in O(1) constant time, regardless of whether your level is 5 or 50,000.

### Recalculation Triggers

Attribute modifiers are **not** recalculated on every XP orb pickup. The system maintains a per-player level cache and only triggers a recalculation when `experienceLevel` actually changes:

| Event | Recalculates? |
|-------|:------------:|
| Collecting XP orbs (no level-up) | ❌ |
| Gaining a level | ✅ |
| Losing levels (death tax) | ✅ |
| Preset change / config reload | ✅ (forced) |
| Player respawn | ✅ (forced) |

This design eliminates the Watchdog Crash that occurred in earlier versions when players rapidly collected large quantities of XP orbs (e.g., from mob farms or grinders).

### XP Math — O(1) Formulas

All experience-to-level and level-to-experience conversions use Minecraft's vanilla quadratic formulas, implemented without any loops:

| Level Range | Total XP for Level `L` |
|-------------|----------------------|
| `L < 16` | `L² + 6L` |
| `16 ≤ L < 32` | `2.5L² − 40.5L + 360` |
| `L ≥ 32` | `4.5L² − 162.5L + 2220` |

The reverse calculation (level from total XP) uses the **inverse quadratic formula** — solving for `L` via the quadratic root of each segment. The entire operation executes in constant time using `Math.sqrt()`, completely eliminating the `while` loops present in vanilla Minecraft's XP handling.

All intermediate calculations use `long` arithmetic to prevent integer overflow at extreme levels (the previous `int`-based approach overflowed at approximately level 21,863).

---

## Clumps — Experience Orb Merging

Inspired by the Clumps mod, LIFE-XP 1.5.0+ consolidates experience orb entities to reduce server-side lag.

### Spawn Consolidation

When a mob is killed, the vanilla behavior of spawning 5–15 separate `ExperienceOrb` entities is completely bypassed. Instead, LIFE-XP:

1. Calculates the total XP reward (including Kill Streak bonus, if applicable).
2. Searches a **2-block radius** for any existing `ExperienceOrb`.
3. If one is found, its `value` is increased by the new amount — no new entity is spawned.
4. If none is found, exactly **one** orb is spawned with the full reward value.

### Tick-Based Merging

Every **5 ticks** (0.25 seconds), each `ExperienceOrb` scans a 2-block radius for nearby orbs. Any discovered orbs are absorbed:

- Their `value × count` is added to the scanning orb's value.
- Source tags (`life_xp_ore`, `life_xp_fishing`) are preserved for advancement tracking.
- The absorbed orbs are discarded.

This means mob farms that previously generated hundreds of orb entities now produce a single consolidated entity that steadily absorbs all nearby drops.

---

## XP-Shield Alchemy

### Overview

The XP-Shield is a **potion effect** (`life_xp_challenge:xp_shield`) that causes incoming damage to be partially absorbed by burning the player's experience points. The old passive/always-on shield mechanic from versions prior to 1.5.0 has been completely removed.

### Absorption Mechanics

When a player with the XP-Shield effect takes damage:

1. The **absorption percentage** is determined by the potion's amplifier level.
2. The target absorption amount is calculated: `targetAbsorb = damage × absorbPercent`.
3. The player's total XP pool is checked. If the pool is insufficient, absorption is capped to the remaining XP.
4. XP is deducted at a **1:1 ratio** (1 XP point absorbs 1 point of damage).
5. The remaining damage (if any) is applied to the player's health bar.

| Potion Level | Amplifier | Absorption | Duration |
|:------------:|:---------:|:----------:|:--------:|
| I | 0 | 25% | 3:00 |
| I (Extended) | 0 | 25% | 8:00 |
| II (Strong) | 1 | 50% | 1:30 |
| III (Ultra) | 2 | 75% | 1:00 |

> **⚠ Critical Edge Case:** If the player has 0 XP remaining, the shield provides **no protection** — all damage passes through to health. A hit that would kill the player is not absorbed if there isn't enough XP to cover the absorbed portion.

> **Note:** Damage tagged as `BYPASSES_INVULNERABILITY` (e.g., `/kill`, void damage) always bypasses the shield regardless of effect level.

### Brewing Recipes

The Shield Core is the base ingredient for all XP-Shield potions. See [Items & Artifacts](Items-&-Artifacts#shield-core) for crafting details.

```text
Awkward Potion + Shield Core           →  Potion of XP Shield I      (3:00, 25%)
Potion of XP Shield I + Redstone Dust  →  Long Potion of XP Shield   (8:00, 25%)
Potion of XP Shield I + Glowstone Dust →  Strong Potion of XP Shield (1:30, 50%)
Strong Potion + Nether Star            →  Ultra Potion of XP Shield  (1:00, 75%)
```

All four tiers support **Splash** (+ Gunpowder) and **Lingering** (+ Dragon's Breath) variants, for a total of 12 brewable combinations.

All brewing recipes are visible in **JEI** and **EMI** as a complete dependency tree.

---

## Kill Streak XP

### Mechanic

Each consecutive mob kill increments the player's Kill Streak counter by 1. Each kill in the streak adds **+1% bonus XP** to all mob XP drops, stacking up to a maximum of **+100% (×2 multiplier)** at 100 consecutive kills.

| Streak | XP Multiplier |
|:------:|:------------:|
| 0 | ×1.00 |
| 10 | ×1.10 |
| 25 | ×1.25 |
| 50 | ×1.50 |
| 100 | ×2.00 (cap) |

The bonus is applied **before** the orb is spawned (at the `LivingEntity.dropExperience` level), meaning the single clumped orb already contains the boosted reward. The multiplier is not applied to ore mining, furnace extraction, fishing, or any non-mob XP source.

Every 10 kills, the player receives an action bar notification with the current streak count and bonus percentage.

### Reset Conditions

The Kill Streak resets to 0 upon:
- Player death (of any cause).

The streak counter is synced to the client via a custom network packet for HUD display.

> **Note:** Kill Streaks can be globally disabled via the `enableKillStreak` config option or by selecting the `purist` or `core_no_streaks` presets.

---

## Smart Death Tax

Death in LIFE-XP doesn't use vanilla's flat 100-point cap. Instead, the penalty scales based on the **cause of death**:

| Death Type | Tax Modifier | Example (base tax 50%) |
|------------|:------------:|:---------------------:|
| **Boss kills** (Wither, Warden, Ender Dragon) | base × 0.1 | 5% loss |
| **Standard combat** (mobs, PvP, projectiles) | base × 1.0 | 50% loss |
| **Clumsy deaths** (fall, fire, lava, drowning, starvation, suffocation) | base × 5.0 (capped at 100%) | 100% loss |

The base tax rate is configurable (default: 50% in `core` preset). Dying to a boss is rewarded with minimal penalty, while careless environmental deaths are punished harshly.

---

## Dynamic HUD

### XP Progress Orbs

The text-based top-left overlay from previous versions has been replaced with a **graphical orb indicator** rendered above the hunger bar (right side of the screen).

- **10 icons** are displayed in a row, each representing 10% of progress toward the configured level cap.
- Icons are drawn as 8×8 pixel experience orb sprites using `GuiGraphics.fill()`.
- **Filled orbs** are colored dynamically based on the player's overall progress tier.
- **Empty orbs** render as dark semi-transparent outlines.

The indicator properly handles vertical offsets for:
- Mounted entities (horse health rows)
- Underwater air bubbles

### Level Number Color Coding

The vanilla experience level number (displayed above the XP bar) changes color based on progression:

| Progress | Color | Hex |
|----------|-------|-----|
| < 50% of cap | 🟢 Vanilla Green | `#80FF20` |
| ≥ 50% of cap | 🔵 Aquamarine | `#55E2E9` |
| 100% of cap | 🟡 Gold | `#FFD700` |

This provides an at-a-glance indication of the player's progression tier without any additional UI elements.

### Kill Streak Display

When the player has an active Kill Streak (≥ 1 kill), a fire emoji with the current streak count and bonus percentage is rendered above the orb row:

```text
🔥 25 (+25%)
```

The text is right-aligned to the hunger bar area and displayed in orange (`#FF6600`).

---

## JEI / EMI Integration

LIFE-XP 1.5.0+ includes a native JEI/EMI plugin (`LifeXpJeiPlugin`) that registers:

- **Information pages** for Life Bottle, Dynamic XP Bottle, and Shield Core items (accessible by selecting the item and pressing `I`).
- **Brewing recipes** for the complete XP-Shield potion tree — all 4 base tiers plus Splash and Lingering variants (12 recipes total), displayed as a navigable dependency chain.

No additional configuration is required. The plugin activates automatically when JEI or EMI is present.

---

## Data-Driven Enchantments

Version 1.6.1 introduces two custom enchantments, built using the new Minecraft 1.21+ data-driven enchantment system, to help you acquire XP and artifacts faster.

### XP Harvester

**Max Level:** III  
**Applicable Items:** Pickaxes, Hoes (enchanting table compatible)

The XP Harvester enchantment acts as a multiplier for non-mob experience sources:
- **Crops:** Breaking fully mature crops drops 1–2 Experience Orbs.
- **Vanilla Ores:** Mining Iron, Copper, Gold, Lapis, Redstone, or Diamond ores yields scaled bonus experience based on the enchantment level (`level * 2` to `level * 5` XP).
- **Ancient Debris:** Yields a massive reward equal to 1% of your current total experience pool, hard-capped at 500 XP (`Math.min(floor(totalXp * 0.01), 500)`).

### Anomaly Angler

**Max Level:** I  
**Applicable Items:** Fishing Rods (available in the standard enchanting table)

The Anomaly Angler enchantment taps into the fabric of reality while fishing, giving you a chance to fish up mod-specific artifacts instead of standard treasure:
- **Life Bottles:** Found damaged, with only 1–2 points of durability remaining (via `DataComponents.DAMAGE`).
- **Dynamic XP Bottles:** Pre-charged with a random amount of experience from 5 to 40 points (via the `stored_xp` component).
- **Shield Cores**

This provides a late-game renewable source for these critical survival items without having to risk combat or exploration.

---

## Reel & Tension Fishing

![Fishing Minigame: Circular Reel & Line Tension](https://raw.githubusercontent.com/Heysh1n/life-xp/main/.github/media/fishing_minigame.gif)

Reeling in a biting bobber (or automatically on bite when `autoStartOnBite` is enabled) opens the live, non-pausing **`FishingScreen`** directly over the game world. Pressing **`ESC`** cancels the catch and lets the fish go.

### Core Controls & Mechanics

1. **Vertical Depth & Catch Zone Bar (Left):**
   - The fish marker moves vertically at a speed determined by catch tier and `difficultyScale`.
   - **Hold `Space`** to raise the catch zone; **release `Space`** to let it sink.
   - Keeping the fish inside the catch zone fills the catch progress arc around the reel (`0%` → `100%`). Letting the fish escape the zone slowly drains progress.
   - Your catch zone height scales linearly with your XP level (`catchZoneStart` `0.24` at Lvl 0 → `catchZoneMid` `0.30` at 50% → `catchZoneEnd` `0.38` at `maxLevel`).
2. **Line Tension Gauge (Center-Left):**
   - Holding **`Space`** builds line tension (shifts from green → amber → red); releasing **`Space`** cools it down.
   - Reaching **`100%`** tension snaps the line (`FAIL`). Reaching **`90%+`** forfeits the **Perfect** bonus.
3. **Circular Reel & `Space` Strikes (Right):**
   - A spinning reel dial displays your overall catch progress along its outer rim.
   - Periodically the fish **surges** — tension climbs faster, the reel needle accelerates, and a glowing golden sweet-spot arc appears on the dial.
   - **Tap `Space`** cleanly as the needle crosses the gold arc to land a **Strike**: grants **`+14%` progress**, vents **`-30%` tension**, calms the surge, and awards **`+2` bonus XP** per strike (up to 5 strikes).
   - Tapping `Space` outside the gold arc during a surge adds **`+15%` tension** and forfeits **Perfect**.

### Catch Tiers

Loot is pre-rolled from vanilla fishing loot tables (preserving *Luck of the Sea*, *Lure*, Open Water, and ***Anomaly Angler***) and classified into four tiers (`FishingCatchTier`):

| Tier | Config Key | Fish Speed | Tension Rate | Time Limit |
|------|------------|:----------:|:------------:|:----------:|
| **Junk** | `junk` | `0.55×` | `0.70×` | `18s` |
| **Common Fish** | `common_fish` | `0.85×` | `0.90×` | `22s` |
| **Treasure** | `treasure` | `1.15×` | `1.15×` | `26s` |
| **Rare Catch** | `rare` | `1.45×` | `1.35×` | `30s` |

> **Tip:** Enable `skipJunk` in the Fishing config tab to award Junk catches immediately like vanilla without opening `FishingScreen`.

### Outcomes, XP Stakes & Anomaly Angler

- **Success:** Awards the pre-rolled catch + `baseCatchXp` (default `6`) + `+2` XP per landed strike (up to `+10` XP).
- **Perfect** *(caught with zero missed strikes and tension below `90%`)*: Adds `perfectBonusXp` (default `+20` XP) and rolls `perfectBonusDropChance` (default `85%`) for an extra `FISHING_TREASURE` loot roll. When fishing with ***Anomaly Angler***, this extra treasure roll can also yield **Life Bottles**, **Dynamic XP Bottles**, and **Shield Cores**.
- **Fail** *(line snaps at `100%` tension or timer expires)*: Fish escapes and deducts `xpLossOnFail` XP (default `10`, never below `0`).
- **Server Protection:** While `FishingScreen` is active, `FishingHookMixin` freezes the bobber in place so water currents don't break the session. The server verifies session duration, water proximity (`waterLostGraceTicks`, default `20`), rod/hotbar state, aborts safely on damage (`abortOnDamage`) without extra XP penalty, and falls back to vanilla fishing for clients without the mod.

---

## Visual Peril (Dynamic Threat System)

To emphasize the danger of having low experience levels, the mod features a dynamic visual threat system that reacts to your current XP relative to your preset's level cap.

- **Dynamic HUD Vignette:** When your experience falls below 50% of the level cap, a dark vignette slowly begins to creep in around the edges of the screen, intensifying as you lose more XP.
- **Ash Particles:** When your experience reaches critical levels (below 10% of the cap), `ParticleTypes.ASH` particles begin swirling around you with a 30% chance per tick, creating a visually oppressive atmosphere.
- **Death Screen Protection:** Both the vignette and ash particles are automatically suspended if your character is actively dying (`isDeadOrDying()`), ensuring the death screen and respawn UI remain unobstructed.

