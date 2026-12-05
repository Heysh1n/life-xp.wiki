🌐 **Language:** [English](Developer-Internals) | [Русский](Developer-Internals-ru) | [Türkçe](Developer-Internals-tr) · [← Wiki Home](Home)

# LIFE-XP 1.6.5 Developer Internals

> Status: internal developer reference  
> Scope: multi-loader architecture, Stonecutter pipeline, mixin pipeline, networking, fishing minigame, and attribute lifecycle  
> Runtime baseline: Minecraft 1.21.1–26.3, Java 21 / Java 25, Architectury Loom + Stonecutter

This document describes the internal engineering architecture and bytecode injection pipelines powering **LIFE-XP Challenge** version 1.6.5. It is intended for contributors and maintainers working on cross-platform features, networking payloads, fishing mechanics, or attribute pipelines.

---

## 1. Architectury Multi-Loader Architecture

The codebase adheres strictly to the modern multi-project Gradle structure managed by **Architectury Loom** and **Stonecutter** (`1.21.1`, `1.21.4`, `26.1`, `26.2`, `26.3`):

```text
LIFE-XP-Challenge-Architectury/
├── common/             # 95% of codebase: entities, services, mixins, items, config, fishing, GUI
│   └── src/main/java/com/hs1n/lifeXp_challenge/
│       ├── client/
│       │   ├── config/     # 4 YACL v3 tabs: LifeXpConfigScreen, ConfigPresetsGeneralTab,
│       │   │               # ConfigAttributesTab, ConfigFishingTab
│       │   ├── fishing/    # FishingScreen, ReelController, FishingDrawCanvas
│       │   ├── gui/        # SingleplayerPresetScreen & PresetSelectionScreen
│       │   └── hud/        # LifeXpHudOverlay
│       ├── command/        # Brigadier commands (/lifexp)
│       ├── config/         # LifeXpConfig, FishingConfig, LifeXpPresets, AttributeConfigNode
│       ├── data/           # LifeXpGlobalData (world-bound presets & Dual-Key Identity Linking)
│       ├── fishing/        # FishingManager, FishingSession, FishingLoot, FishingCatchTier
│       ├── item/           # Life Bottle, Dynamic XP Bottle, Shield Core
│       ├── mixin/          # SpongePowered Mixins (incl. FishingHookMixin)
│       ├── network/        # S2C / C2S Packet handlers (LifeXpNetworking & FishingPayloads)
│       ├── registry/       # Architectury DeferredRegisters
│       ├── service/        # PresetManager, Attribute, DeathTax, KillStreak, XpShield, XpHarvester, etc.
│       └── util/           # O(1) XP level/points calculation
├── docs/                   # Build architecture & Mojang API migration reference
├── fabric/                 # ModMenu entrypoint & Fabric loader bootstrap
├── neoforge/               # NeoForge IConfigScreenFactory & loader bootstrap
└── versions/               # Stonecutter per-version Gradle properties (1.21.1–26.3)
```

### Build & Transformation Pipeline
* Source code is authored once inside `:common`.
* The `architectury-transformer` re-maps Mojang-mapped bytecode into target platform intermediates at build time.
* Resources located in `common/src/main/resources/` (advancements, loot tables, recipes, textures, lang files) are automatically bundled into production JARs for both platforms.

---

## 2. Damage & Experience Mixin Pipeline

The mod relies on surgical bytecode injection points to achieve pure vanilla parity without clashing with other mods:

```text
Player Damage Pipeline
─────────────────────────────────────────────────────────────────────────────
[LivingEntity.hurt]
   │
   ▼
[Player.actuallyHurt]
   │
   ├──> @ModifyVariable (ordinal = 0, argsOnly = true)
   │    com.hs1n.lifeXp_challenge.mixin.PlayerDamageMixin
   │    │
   │    └──> XpShieldService.absorbDamage(player, source, amount)
   │         ├── Checks: enableXpShield, BYPASSES_INVULNERABILITY
   │         ├── Evaluates: Perfect Block roll (10%)
   │         │    └─ Burns 10% total XP -> Absorbs 100% damage -> Returns 0.0f
   │         └── Evaluates: Partial Block (50%)
   │              └─ Deducts XP -> Returns (amount - absorbed)
   │
   ▼
player.setHealth(remainingHealth)
```

### Experience Injection Points

1. **`ExperienceMixin.giveExperiencePoints`**:
   * Target: `Player.giveExperiencePoints(I)V`
   * Method: `@ModifyVariable(method = "giveExperiencePoints", at = @At("HEAD"), argsOnly = true)`
   * Function: Multiplies incoming XP points by `(1.0 + streak * 0.01)` prior to level computation.

2. **`MixinPlayer.getBaseExperienceReward`**:
   * Target: `Player.getBaseExperienceReward()I`
   * Method: `@Inject(method = "getBaseExperienceReward", at = @At("HEAD"), cancellable = true)`
   * Function: Intercepts death XP drop calculation, fetching `DeathTaxService.calculateSmartTax(player)` to replace vanilla's 100 XP hard-cap.

3. **`MixinPlayer.dropEquipment`**:
   * Target: `Player.dropEquipment()V`
   * Method: `@Inject(method = "dropEquipment", at = @At("HEAD"), cancellable = true)`
   * Function: Checks `LifeBottleService.handleDeathInventory()`. If a valid Life Bottle is present, captures all 41 inventory slots and cancels vanilla equipment dropping.

---

## 3. Client-Server Networking Protocol

To maintain cross-platform network parity, the mod leverages Architectury's `NetworkManager` backed by modern Minecraft's `RegistryFriendlyByteBuf`.

### S2C Streak Synchronization (`life_xp_challenge:sync_streak`)

* **Channel ID:** `ResourceLocation.fromNamespaceAndPath("life_xp_challenge", "sync_streak")` (or `Identifier` on `26.x`)
* **Direction:** Server to Client (S2C)
* **Payload Structure:**
  ```text
  [ VarInt: streakCount ] (1 to 5 bytes)
  ```
* **Dispatch Triggers:**
  1. `KillStreakService.onMobKilled`: Sent when a player kills any non-player living entity.
  2. `KillStreakService.resetStreak`: Sent when a player dies or respawns.

Client handler queues an update into `Minecraft.getInstance()` main thread, mutating `KillStreakService.setClientStreak(streak)` for rendering by `LifeXpHudOverlay`.

### C2S One-Shot ESC Resync (`life_xp_challenge:force_sync_attributes`)

* **Channel ID:** `ResourceLocation.fromNamespaceAndPath("life_xp_challenge", "force_sync_attributes")`
* **Direction:** Client to Server (C2S)
* **Function:** A crucial fix for vanilla attribute desync. The client intercepts `ClientGuiEvent.SET_SCREEN` to detect when `PauseScreen` is opened (ESC key). It fires this one-shot payload to the server.
* **Server Response:** The server instantly invokes `AttributeService.recalculate(player, true)` bypassing the standard tick-cache, and pushes a `ClientboundUpdateAttributesPacket` directly back to the client. This guarantees `generic.max_health` and other attributes don't visually "stick" when pausing the game.

---

## 4. Attribute Recalculation Lifecycle

Attributes are applied using transient `AttributeModifier` instances attached to `ServerPlayer.getAttributes()`:

```java
// Attribute Modifier Key Pattern
ResourceLocation modifierId = ResourceLocation.fromNamespaceAndPath(
    LifeXpChallenge.MOD_ID, 
    "attribute." + attributeKey
);
```

### Recalculation Triggers
1. **Login & Respawn:** `PlayerEvent.PLAYER_JOIN` & `PlayerEvent.PLAYER_RESPAWN`.
2. **XP Change:** Monitored via tick and experience alteration hooks.
3. **Admin Actions:** `/lifexp set`, `/lifexp preset`, or `/lifexp reload` immediately invokes `AttributeService.recalculate(player)` across `server.getPlayerList().getPlayers()`.

---

## 5. Client HUD Rendering Loop

HUD rendering hooks into `ClientGuiEvent.RENDER_HUD`:

```java
ClientGuiEvent.RENDER_HUD.register((guiGraphics, deltaTracker) -> {
    LifeXpHudOverlay.render(guiGraphics, deltaTracker);
});
```

* **Culling Checks:** Bails out immediately if `mc.player == null`, `mc.options.hideGui` (`F1`), or `mc.gui.getDebugOverlay().showDebugScreen()` (`F3`).
* **Visual Styling:** Uses semi-transparent alpha background (`0xAA000000`), smooth color interpolation for the level bar, and dynamic action status badges.

---

## 6. Item Data Components (26.x)

With the removal of classic item NBT in modern Minecraft, LIFE-XP relies on the new Data Component system for its custom items:

* **`Dynamic XP Bottle` (`stored_xp`)**: Uses a custom `DataComponentType<Integer>` to store the exact amount of experience siphoned by the player.
* **`Life Bottle` (Durability)**: Relies on the vanilla `DataComponents.DAMAGE` component to track its 3 uses before breaking.

This approach guarantees safe serialization and compatibility with the `1.21.x` and `26.x` ecosystems.

---

## 7. Fishing Minigame Architecture

### Server Session Lifecycle (`FishingManager`, `FishingSession`, `FishingLoot`)

* **`FishingHookMixin`** intercepts `FishingHook.retrieve` (and `catchingFish` when `autoStartOnBite` is enabled) to call `FishingManager.tryStart(...)`. While a session is active, `FishingHookMixin.tick` pins the bobber to `FishingSession.hookAnchor` and zeroes velocity so water currents do not abort the catch.
* **`FishingLoot.rollLoot`** pre-rolls vanilla `BuiltInLootTables.FISHING` (preserving *Luck of the Sea*, *Lure*, Open Water, and `AnomalyAnglerCondition`), and `FishingLoot.classifyTier` maps the catch to `FishingCatchTier` (`JUNK`, `COMMON_FISH`, `TREASURE`, `RARE`). If `tier == JUNK && cfg.isSkipJunk()`, `FishingLoot.deliverVanillaCatch` completes immediately like vanilla.
* **`FishingManager.tickServer`** runs every server tick (`TickEvent.SERVER_POST`) to enforce player survival/gamemode, bobber distance (`<= 32` blocks), soft water proximity (`waterLostGraceTicks`, default `20`), rod hand & hotbar slot consistency, and session timeout (`maxDurationMs + 8000ms`).
* **`FishingManager.handleFinish`** validates elapsed wall-clock timing (`1500ms .. maxDurationMs + 5000ms`), applies `FAIL` / `SUCCESS` / `PERFECT` outcomes, rolls optional `FISHING_TREASURE` bonus loot on `PERFECT`, awards XP with `ExperienceSourceHelper.IS_FISHING_XP` tagged for `AdvancementService.addFishingXp`, damages the rod, and sends `FishingPayloads.ResultPayload`.

### Client Simulation & Cross-Version Rendering (`ReelController`, `FishingScreen`, `FishingDrawCanvas`)

* **`ReelController`** encapsulates pure client physics driven by `System.nanoTime()` delta time: vertical fish motion seeded by server `seed`, `Space`-controlled catch zone inertia, tension buildup/cooldown, periodic fish surges with a golden strike arc on the circular reel, and fresh `Space` tap strike detection (`onSpaceTap()`).
* **`FishingScreen`** renders the non-pausing overlay (`isPauseScreen() == false`) via `FishingDrawCanvas`, which isolates the Stonecutter `GuiGraphicsExtractor` (`>= 26.1`) vs. `GuiGraphics` (`< 26.1`) API split and provides scanline circle/ring/arc/line primitives.

### Fishing Payloads (`FishingPayloads`)

| Payload | Direction | Purpose |
|---------|:---------:|---------|
| `fishing_start` (`StartPayload`) | S2C | Sends `sessionId`, `seed`, `tierOrdinal`, XP-scaled `catchZone`, `fishSpeed`, `tensionRate`, and `maxDurationMs`. |
| `fishing_finish` (`FinishPayload`) | C2S | Reports `sessionId`, `caught`, `perfect`, `elapsedMs`, `strikesLanded`, and `strikesMissed`. |
| `fishing_result` (`ResultPayload`) | S2C | Authoritative outcome, strikes landed, XP gained/lost, caught summary, and `bonusDrop` flag for the result card. |
| `fishing_abort_c2s` / `fishing_abort_s2c` | C2S / S2C | Clean cancellation on `ESC`, damage (`abortOnDamage`), rod switch, water loss, or timeout. |

