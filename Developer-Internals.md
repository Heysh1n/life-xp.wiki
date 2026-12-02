🌐 **Language:** [English](Developer-Internals) | [Русский](Developer-Internals-ru) | [Türkçe](Developer-Internals-tr) · [← Wiki Home](Home)

# LIFE-XP 1.6.4 Developer Internals

> Status: internal developer reference  
> Scope: multi-loader architecture, Stonecutter pipeline, mixin pipeline, networking, rhythm fishing, and attribute lifecycle  
> Runtime baseline: Minecraft 1.21.1–26.3, Java 21 / Java 25, Architectury Loom + Stonecutter

This document describes the internal engineering architecture and bytecode injection pipelines powering **LIFE-XP Challenge** version 1.6.4. It is intended for contributors and maintainers working on cross-platform features, networking payloads, rhythm fishing modes, or attribute pipelines.

---

## 1. Architectury Multi-Loader Architecture

The codebase adheres strictly to the modern multi-project Gradle structure managed by **Architectury Loom** and **Stonecutter** (`1.21.1`, `1.21.4`, `26.1`, `26.2`, `26.3`):

```text
LIFE-XP-Challenge-Architectury/
├── common/             # 95% of codebase: entities, services, mixins, items, config, fishing, GUI
│   └── src/main/java/com/hs1n/lifeXp_challenge/
│       ├── client/
│       │   ├── config/     # 5 YACL v3 tabs: LifeXpConfigScreen (live rebuild),
│       │   │               # ConfigPresetsGeneralTab, ConfigAttributesTab,
│       │   │               # ConfigFishingTab (dynamic 0–100% anchors), ConfigFishingDuelTab
│       │   ├── fishing/    # ActiveFishingScreen, ClientFishingScreenFactory, FishingDrawCanvas,
│       │   │   │           # FishingMinigameScreen, OsuFishingScreen, DuelFishingScreen
│       │   │   ├── piano/  # PianoBoardRenderer
│       │   │   ├── osu/    # OsuArenaRenderer, OsuSessionController, OsuPalette
│       │   │   └── duel/   # DuelEdgeBandRenderer, DuelEffectsRenderer, DuelHudRenderer, DuelSessionController
│       │   ├── gui/        # SingleplayerPresetScreen & PresetSelectionScreen
│       │   └── hud/        # LifeXpHudOverlay
│       ├── command/        # Brigadier commands (/lifexp)
│       ├── config/         # LifeXpConfig, FishingMinigameConfig, LifeXpPresets, AttributeConfigNode
│       │   └── fishing/    # FishingConfigCodec (v1–v5), FishingConfigDefaults, OsuSectionConfig, DuelSectionConfig
│       ├── data/           # LifeXpGlobalData (world-bound presets & Dual-Key Identity Linking)
│       ├── fishing/        # FishingMinigameService, FishingModeRegistry, Piano/Osu/Duel handlers & generators
│       │   └── session/    # FishingSession, FishingLootHelper, FishingRewardDistributor, FishingSessionTickValidator
│       ├── item/           # Life Bottle, Dynamic XP Bottle, Shield Core
│       ├── mixin/          # SpongePowered Mixins (incl. FishingHookMixin)
│       ├── network/        # S2C / C2S Packet handlers (LifeXpNetworking & FishingMinigamePayloads)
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

## 7. Rhythm Fishing Architecture & Cursor Clamping

### Server-Authoritative Mode Selection (`ModeWeightPair` & `FishingModeRegistry`)

* **`FishingMinigameService.tryStartMinigame`** reads live `LifeXpConfig.INSTANCE.getFishing()` (`volatile` instance/flags/weights for client↔integrated-server thread visibility), pre-rolls vanilla fishing loot via `FishingLootHelper`, and picks the mode deterministically via `FishingConfigDefaults.selectModeForCatch`.
* **`ModeWeightPair.resolveEffective(osuEnabled, duelEnabled)`** maps persisted JSON weights (`piano`, `osu_circles`, `duel`) onto a normalized `0–100%` anchor scale:
  * `!osu && !duel` → `(100, 0, 0)` (0 anchors)
  * `osu && !duel` → `(split1, 100 - split1, 0)` (1 anchor)
  * `!osu && duel` → `(split1, 0, 100 - split1)` (1 anchor)
  * `osu && duel` → `(split1, split2 - split1, 100 - split2)` (2 linked anchors, `0 <= split1 <= split2 <= 100`)
  * When effective `piano == 0%`, `selectModeForCatch` guarantees an active extra mode and never falls back to `PIANO`.
* **`FishingModeRegistry`** maps each `FishingMinigameMode` (`PIANO`, `OSU_CIRCLES`, `DUEL`) to its server `FishingModeHandler`; **`ClientFishingScreenFactory`** maps incoming `StartFishingMinigamePayload.modeId()` to `FishingMinigameScreen`, `OsuFishingScreen`, or `DuelFishingScreen` (aborting safely on unknown modes).

### Client Window Cursor Containment (`OsuFishingScreen`)

During an active `OSU_CIRCLES` session (`phase == PLAYING && !controller.isFinished()`), `OsuFishingScreen` centers the cursor on open and clamps cursor coordinates inside the game window bounds (`[2, width - 3]` × `[2, height - 3]`) every frame to prevent multi-monitor escape in windowed / Wayland / XWayland setups:

* **Minecraft `< 26.3` (`1.21.1`, `1.21.4`, `26.1`, `26.2`):** Uses **LWJGL GLFW** (`GLFW.glfwGetWindowSize`, `GLFW.glfwGetCursorPos`, `GLFW.glfwSetCursorPos`) with `Window.handle()` (`>= 26.1`) or `Window.getWindow()` (`< 26.1`).
* **Minecraft `>= 26.3`:** Uses **LWJGL SDL3** (`org.lwjgl.sdl.SDLVideo.SDL_GetWindowSize`, `org.lwjgl.sdl.SDLMouse.SDL_GetMouseState`, `org.lwjgl.sdl.SDLMouse.SDL_WarpMouseInWindow`) with the `SDL_Window*` handle from `Window.handle()`, guarded by Stonecutter `//? if >= 26.3`.
* All warp calls are wrapped in a safe `try / catch (Throwable ignored)` fallback for strict Wayland compositors that disallow programmatic cursor warping.

### Dynamic YACL Screen Rebuild (`LifeXpConfigScreen`)

* `ConfigFishingDuelTab` attaches `OptionEventListener.Event.STATE_CHANGE` listeners to `osu.enabled` and `duel.enabled`.
* Toggling either flag invokes `LifeXpConfigScreen.applyAndRebuild(...)`, which applies pending values on the active `YACLScreen` (captured via `screenInit`), persists `LifeXpConfig.save()`, and schedules a screen rebuild on the same tab so `ConfigFishingTab` physically constructs or omits the `0`, `1`, or `2` anchor sliders immediately.

