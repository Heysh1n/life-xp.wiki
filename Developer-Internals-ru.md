🌐 **Язык:** [English](Developer-Internals) | [Русский](Developer-Internals-ru) | [Türkçe](Developer-Internals-tr) · [← Главная Вики](Home-ru)

# Внутреннее устройство LIFE-XP 1.6.4 (для разработчиков)

> Статус: внутренний технический справочник разработчика  
> Область охвата: мультизагрузчиковая архитектура, конвейер Stonecutter, миксины, сетевой протокол, ритм-рыбалка и жизненный цикл атрибутов  
> Базовая среда: Minecraft 1.21.1–26.3, Java 21 / Java 25, Architectury Loom + Stonecutter

Этот документ описывает внутреннюю инженерную архитектуру и конвейеры инъекций байткода, лежащие в основе **LIFE-XP Challenge** версии 1.6.4. Он предназначен для контрибьюторов и мейнтейнеров, работающих над кроссплатформенными функциями, сетевыми пакетами, режимами ритм-рыбалки или расчётом атрибутов.

---

## 1. Мультизагрузчиковая архитектура Architectury

Кодовая база строго следует современной многомодульной структуре Gradle под управлением **Architectury Loom** и **Stonecutter** (`1.21.1`, `1.21.4`, `26.1`, `26.2`, `26.3`):

```text
LIFE-XP-Challenge-Architectury/
├── common/             # 95% кодовой базы: сущности, сервисы, миксины, предметы, конфиг, рыбалка, GUI
│   └── src/main/java/com/hs1n/lifeXp_challenge/
│       ├── client/
│       │   ├── config/     # 5 вкладок YACL v3: LifeXpConfigScreen (живая перестройка),
│       │   │               # ConfigPresetsGeneralTab, ConfigAttributesTab,
│       │   │               # ConfigFishingTab (динамические якоря 0–100%), ConfigFishingDuelTab
│       │   ├── fishing/    # ActiveFishingScreen, ClientFishingScreenFactory, FishingDrawCanvas,
│       │   │   │           # FishingMinigameScreen, OsuFishingScreen, DuelFishingScreen
│       │   │   ├── piano/  # PianoBoardRenderer
│       │   │   ├── osu/    # OsuArenaRenderer, OsuSessionController, OsuPalette
│       │   │   └── duel/   # DuelEdgeBandRenderer, DuelEffectsRenderer, DuelHudRenderer, DuelSessionController
│       │   ├── gui/        # SingleplayerPresetScreen и PresetSelectionScreen
│       │   └── hud/        # LifeXpHudOverlay
│       ├── command/        # Команды Brigadier (/lifexp)
│       ├── config/         # LifeXpConfig, FishingMinigameConfig, LifeXpPresets, AttributeConfigNode
│       │   └── fishing/    # FishingConfigCodec (v1–v5), FishingConfigDefaults, OsuSectionConfig, DuelSectionConfig
│       ├── data/           # LifeXpGlobalData (пресеты мира и Dual-Key Identity Linking)
│       ├── fishing/        # FishingMinigameService, FishingModeRegistry, обработчики и генераторы Piano/Osu/Duel
│       │   └── session/    # FishingSession, FishingLootHelper, FishingRewardDistributor, FishingSessionTickValidator
│       ├── item/           # Пузырёк Жизни, Динамический пузырёк опыта, Ядро Щита
│       ├── mixin/          # SpongePowered Mixins (включая FishingHookMixin)
│       ├── network/        # Обработчики пакетов S2C / C2S (LifeXpNetworking и FishingMinigamePayloads)
│       ├── registry/       # Architectury DeferredRegisters
│       ├── service/        # PresetManager, Attribute, DeathTax, KillStreak, XpShield, XpHarvester и др.
│       └── util/           # O(1) вычисления уровней и очков XP
├── docs/                   # Архитектура сборки и справочник миграции Mojang API
├── fabric/                 # Точка входа ModMenu и инициализация загрузчика Fabric
├── neoforge/               # NeoForge IConfigScreenFactory и инициализация загрузчика
└── versions/               # Поверсионные свойства Gradle для Stonecutter (1.21.1–26.3)
```

### Конвейер сборки и трансформации
* Исходный код пишется один раз внутри модуля `:common`.
* Во время сборки `architectury-transformer` перемаппливает байткод с Mojang-маппингов в промежуточные представления целевых платформ.
* Ресурсы из `common/src/main/resources/` (достижения, таблицы лута, рецепты, текстуры, файлы локализации) автоматически упаковываются в итоговые JAR-файлы обеих платформ.

---

## 2. Конвейер миксинов урона и опыта

Мод опирается на точечные инъекции байткода, чтобы сохранять полную совместимость с ванильным кодом и сторонними модами:

```text
Конвейер урона игрока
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
   │         ├── Проверки: enableXpShield, BYPASSES_INVULNERABILITY
   │         ├── Проверка идеального блока (10%)
   │         │    └─ Сжигает 10% общего XP -> Поглощает 100% урона -> Возвращает 0.0f
   │         └── Частичное поглощение (50%)
   │              └─ Списывает XP -> Возвращает (amount - absorbed)
   │
   ▼
player.setHealth(remainingHealth)
```

### Точки инъекции опыта

1. **`ExperienceMixin.giveExperiencePoints`**:
   * Цель: `Player.giveExperiencePoints(I)V`
   * Метод: `@ModifyVariable(method = "giveExperiencePoints", at = @At("HEAD"), argsOnly = true)`
   * Функция: умножает входящие очки XP на `(1.0 + streak * 0.01)` до расчёта уровней.

2. **`MixinPlayer.getBaseExperienceReward`**:
   * Цель: `Player.getBaseExperienceReward()I`
   * Метод: `@Inject(method = "getBaseExperienceReward", at = @At("HEAD"), cancellable = true)`
   * Функция: перехватывает расчёт выпадаемого при смерти опыта, обращаясь к `DeathTaxService.calculateSmartTax(player)` вместо ванильного жёсткого лимита в 100 XP.

3. **`MixinPlayer.dropEquipment`**:
   * Цель: `Player.dropEquipment()V`
   * Метод: `@Inject(method = "dropEquipment", at = @At("HEAD"), cancellable = true)`
   * Функция: вызывает `LifeBottleService.handleDeathInventory()`. При наличии действительного Пузырька Жизни захватывает все 41 слот инвентаря и отменяет ванильное выпадение вещей.

---

## 3. Клиент-серверный сетевой протокол

Для сохранения кроссплатформенного сетевого паритета мод использует `NetworkManager` из Architectury поверх современного `RegistryFriendlyByteBuf`.

### S2C синхронизация серии убийств (`life_xp_challenge:sync_streak`)

* **ID канала:** `ResourceLocation.fromNamespaceAndPath("life_xp_challenge", "sync_streak")` (или `Identifier` в `26.x`)
* **Направление:** Сервер → Клиент (S2C)
* **Структура пакета:**
  ```text
  [ VarInt: streakCount ] (от 1 до 5 байт)
  ```
* **Триггеры отправки:**
  1. `KillStreakService.onMobKilled`: отправляется при убийстве игроком любой живой сущности (не игрока).
  2. `KillStreakService.resetStreak`: отправляется при смерти или возрождении игрока.

Клиентский обработчик ставит обновление в главный поток `Minecraft.getInstance()`, обновляя `KillStreakService.setClientStreak(streak)` для отрисовки в `LifeXpHudOverlay`.

### C2S разовая пересинхронизация по ESC (`life_xp_challenge:force_sync_attributes`)

* **ID канала:** `ResourceLocation.fromNamespaceAndPath("life_xp_challenge", "force_sync_attributes")`
* **Направление:** Клиент → Сервер (C2S)
* **Назначение:** Критическое исправление рассинхронизации ванильных атрибутов. Клиент перехватывает `ClientGuiEvent.SET_SCREEN`, чтобы отследить открытие `PauseScreen` (клавиша ESC), и отправляет этот разовый пакет на сервер.
* **Ответ сервера:** Сервер мгновенно вызывает `AttributeService.recalculate(player, true)` в обход обычного кэша тиков и отправляет клиенту напрямую `ClientboundUpdateAttributesPacket`. Это гарантирует, что `generic.max_health` и остальные атрибуты не «залипают» визуально при паузе игры.

---

## 4. Жизненный цикл пересчёта атрибутов

Атрибуты применяются с помощью временных (transient) экземпляров `AttributeModifier`, прикрепляемых к `ServerPlayer.getAttributes()`:

```java
// Шаблон ключа модификатора атрибута
ResourceLocation modifierId = ResourceLocation.fromNamespaceAndPath(
    LifeXpChallenge.MOD_ID, 
    "attribute." + attributeKey
);
```

### Триггеры пересчёта
1. **Вход и возрождение:** `PlayerEvent.PLAYER_JOIN` и `PlayerEvent.PLAYER_RESPAWN`.
2. **Изменение XP:** отслеживается через тики и хуки изменения опыта.
3. **Действия администратора:** `/lifexp set`, `/lifexp preset` или `/lifexp reload` немедленно вызывают `AttributeService.recalculate(player)` для всех игроков в `server.getPlayerList().getPlayers()`.

---

## 5. Цикл отрисовки клиентского HUD

Отрисовка HUD подключается к событию `ClientGuiEvent.RENDER_HUD`:

```java
ClientGuiEvent.RENDER_HUD.register((guiGraphics, deltaTracker) -> {
    LifeXpHudOverlay.render(guiGraphics, deltaTracker);
});
```

* **Проверки отсечения:** мгновенно прерывает рендер, если `mc.player == null`, включён `mc.options.hideGui` (`F1`) или открыт экран отладки `mc.gui.getDebugOverlay().showDebugScreen()` (`F3`).
* **Визуальный стиль:** полупрозрачный фон (`0xAA000000`), плавная цветовая интерполяция полосы уровня и динамические индикаторы статуса.

---

## 6. Компоненты данных предметов (26.x)

После отказа от классического NBT предметов в современном Minecraft LIFE-XP использует новую систему Data Components для своих предметов:

* **`Динамический пузырёк опыта` (`stored_xp`)**: использует кастомный `DataComponentType<Integer>` для хранения точного объёма сохранённого игроком опыта.
* **`Пузырёк Жизни` (прочность)**: опирается на ванильный компонент `DataComponents.DAMAGE` для учёта 3 использований до разрушения.

Такой подход гарантирует безопасную сериализацию и совместимость с экосистемами `1.21.x` и `26.x`.

---

## 7. Архитектура ритм-рыбалки и удержание курсора

### Серверно-авторитарный выбор режима (`ModeWeightPair` и `FishingModeRegistry`)

* **`FishingMinigameService.tryStartMinigame`** считывает живой `LifeXpConfig.INSTANCE.getFishing()` (`volatile` экземпляр/флаги/веса для видимости между потоками клиента и интегрированного сервера), заранее разыгрывает ванильный лут через `FishingLootHelper` и детерминированно выбирает режим с помощью `FishingConfigDefaults.selectModeForCatch`.
* **`ModeWeightPair.resolveEffective(osuEnabled, duelEnabled)`** отображает сохранённые в JSON веса (`piano`, `osu_circles`, `duel`) на нормализованную шкалу якорей `0–100%`:
  * `!osu && !duel` → `(100, 0, 0)` (0 якорей)
  * `osu && !duel` → `(split1, 100 - split1, 0)` (1 якорь)
  * `!osu && duel` → `(split1, 0, 100 - split1)` (1 якорь)
  * `osu && duel` → `(split1, split2 - split1, 100 - split2)` (2 связанных якоря, `0 <= split1 <= split2 <= 100`)
  * Когда эффективный `piano == 0%`, `selectModeForCatch` гарантирует активный дополнительный режим и никогда не откатывается к `PIANO`.
* **`FishingModeRegistry`** сопоставляет каждый `FishingMinigameMode` (`PIANO`, `OSU_CIRCLES`, `DUEL`) с серверным `FishingModeHandler`; **`ClientFishingScreenFactory`** сопоставляет входящий `StartFishingMinigamePayload.modeId()` с `FishingMinigameScreen`, `OsuFishingScreen` или `DuelFishingScreen` (безопасно прерывая сессию при неизвестном режиме).

### Удержание курсора в окне клиента (`OsuFishingScreen`)

Во время активной сессии `OSU_CIRCLES` (`phase == PLAYING && !controller.isFinished()`) экран `OsuFishingScreen` центрирует курсор при открытии и каждый кадр ограничивает координаты курсора внутри границ игрового окна (`[2, width - 3]` × `[2, height - 3]`), предотвращая вылет курсора на второй монитор в оконном режиме / Wayland / XWayland:

* **Minecraft `< 26.3` (`1.21.1`, `1.21.4`, `26.1`, `26.2`):** использует **LWJGL GLFW** (`GLFW.glfwGetWindowSize`, `GLFW.glfwGetCursorPos`, `GLFW.glfwSetCursorPos`) с `Window.handle()` (`>= 26.1`) или `Window.getWindow()` (`< 26.1`).
* **Minecraft `>= 26.3`:** использует **LWJGL SDL3** (`org.lwjgl.sdl.SDLVideo.SDL_GetWindowSize`, `org.lwjgl.sdl.SDLMouse.SDL_GetMouseState`, `org.lwjgl.sdl.SDLMouse.SDL_WarpMouseInWindow`) с дескриптором `SDL_Window*` из `Window.handle()`, защищено директивой Stonecutter `//? if >= 26.3`.
* Все вызовы перемещения курсора обёрнуты в безопасный `try / catch (Throwable ignored)` для строгих композиторов Wayland, запрещающих программное перемещение курсора.

### Динамическая перестройка экрана YACL (`LifeXpConfigScreen`)

* `ConfigFishingDuelTab` привязывает слушатели `OptionEventListener.Event.STATE_CHANGE` к флагам `osu.enabled` и `duel.enabled`.
* Переключение любого из флагов вызывает `LifeXpConfigScreen.applyAndRebuild(...)`, который применяет ожидающие значения в активном `YACLScreen` (перехваченном через `screenInit`), сохраняет `LifeXpConfig.save()` и планирует перестройку экрана на той же вкладке, чтобы `ConfigFishingTab` немедленно физически добавил или убрал `0`, `1` или `2` ползунка якорей.

