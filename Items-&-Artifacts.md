🌐 **Language:** [English](Items-&-Artifacts) | [Русский](Items-&-Artifacts-ru) | [Türkçe](Items-&-Artifacts-tr) · [← Wiki Home](Home)

# 🧪 Items & Artifacts

LIFE-XP Challenge adds three custom items that interact with the experience system. All items are craftable using vanilla ingredients and the mod's own materials.

---

## Shield Core

The **Shield Core** is a crafting ingredient used exclusively for brewing XP-Shield potions. It has no standalone function — its sole purpose is as a brewing reagent.

### Crafting Recipe

The Shield Core is crafted on a standard Crafting Table:

![Shield Core Recipe](https://raw.githubusercontent.com/Heysh1n/life-xp/main/.github/media/shield_core.png)

**Yields:** 1× Shield Core

### Brewing Usage

The Shield Core is placed in the **ingredient slot** of a Brewing Stand with an **Awkward Potion** to produce the base Potion of XP Shield (Level I). From there, the potion can be upgraded:

```text
Awkward Potion + Shield Core    →  Potion of XP Shield I   (3:00, 25% absorption)
         + Redstone Dust        →  Long Potion             (8:00, 25% absorption)
         + Glowstone Dust       →  Strong Potion II        (1:30, 50% absorption)
         + Nether Star          →  Ultra Potion III        (1:00, 75% absorption)
```

Each tier also supports Splash (+ Gunpowder) and Lingering (+ Dragon's Breath) variants.

> **Tip:** In JEI/EMI, select the Shield Core and view its information page for a complete breakdown of all protection tiers and brewing paths.

See [Mechanics & Combat — XP-Shield Alchemy](Mechanics-&-Combat#xp-shield-alchemy) for full absorption mechanics.

---

## Life Bottle

The **Life Bottle** is a reusable item that **preserves your entire inventory upon death**, including cases where you fall into the End Void.

### Crafting Recipe

![Life Bottle Recipe](https://raw.githubusercontent.com/Heysh1n/life-xp/main/.github/media/life_bottle.png)

### How It Works

**On Death:**

1. The mod scans the player's inventory (main hand, hotbar, main inventory, armor slots, and offhand) for a Life Bottle with remaining durability.
2. If found, the entire inventory contents (all 41 slots) are serialized into the bottle's data components.
3. The bottle is either:
   - Dropped as an item entity at the death location (standard deaths), or
   - Cached in memory and returned on respawn (Void deaths — below Y = −64).
4. Vanilla inventory drop is **cancelled** — items are not scattered on the ground.

**On Respawn / Recovery:**

1. Hold the filled Life Bottle.
2. **Shift + Right Click** to unpack.
3. All saved items are restored to their **original inventory slots** (armor goes back to armor slots, offhand to offhand, etc.).

### Specifications

| Property | Value |
|----------|-------|
| Max Stack Size | 1 |
| Durability | 3 uses |
| Void Protection | ✅ Yes (cached in memory) |
| Inventory Slots Saved | 41 (full player inventory) |
| Enchantable | No |

### Tooltip

- **Default view:** Item name only
- **Hold Shift:** Displays usage instructions — "Saves inventory upon death. Shift + Right Click: equip items back"
- **Durability Indicator (v1.6.1+):** The vanilla durability bar is hidden. Instead, a custom dynamic text indicator shows remaining uses in green (3), yellow (2), or red (1) (Traffic Light system).

---

## Dynamic XP Bottle

The **Dynamic XP Bottle** is a portable XP storage device. It allows players to safely bank experience points in item form, protecting them from death penalties.

### Usage

![Dynamic XP Bottle](https://raw.githubusercontent.com/Heysh1n/life-xp/main/.github/media/dynamic_xp_bottle.gif)

**Storing XP (Shift + Right Click — hold):**

1. Hold the Dynamic XP Bottle and **Shift + Right Click**.
2. The item enters a "drinking" use animation.
3. While held, XP levels are gradually siphoned from the player into the bottle.
4. A **10% tax** is applied on each siphon tick — for every 10 XP points stored, 1 point is lost.
5. The bottle's internal `stored_xp` counter increases; release to stop.

**Retrieving XP (Right Click — instant):**

1. Right Click without sneaking.
2. All stored XP is **instantly** returned to the player with **no loss**.
3. The bottle is consumed and replaced with an **empty Glass Bottle**.

### Specifications

| Property | Value |
|----------|-------|
| Max Stack Size | 1 |
| Storage Tax | 10% (on deposit only) |
| Retrieval Loss | 0% (instant, full return) |
| Visual Feedback | Fluid color shifts from emerald green to deep teal as XP increases |

### Tooltip

- **Default view:** Item name only
- **Hold Shift:** Displays instructions — "Shift + Right Click: store XP (10% tax). Right Click: retrieve XP"

> **Strategy Tip:** Before entering dangerous areas (End, Nether fortresses, Warden encounters), store excess XP in a Dynamic XP Bottle. Even if you die, the bottled XP is safe in your inventory (doubly safe if also carried alongside a Life Bottle). The 10% tax is a small price compared to a 50–100% death penalty.

---

## Item Summary

| Item | Recipe Type | Primary Use |
|------|------------|-------------|
| Shield Core | Crafting Table (shaped) | Brewing ingredient for XP-Shield potions |
| Life Bottle | Crafting Table / Anomaly Angler | Death inventory protection + Void safety |
| Dynamic XP Bottle | Crafting Table / Anomaly Angler | Portable XP storage with 10% deposit tax |

