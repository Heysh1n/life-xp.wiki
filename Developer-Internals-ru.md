🌐 **Язык:** [English](Developer-Internals) | [Русский](Developer-Internals-ru) | [Türkçe](Developer-Internals-tr) · [← Главная Вики](Home-ru)

# Внутреннее устройство LIFE-XP 1.6.5 (для разработчиков)

> Статус: внутренний технический справочник разработчика  
> Область охвата: мультизагрузчиковая архитектура, конвейер Stonecutter, миксины, сетевой протокол, мини-игра рыбалки и жизненный цикл атрибутов  
> Базовая среда: Minecraft 1.21.1–26.3, Java 21 / Java 25, Architectury Loom + Stonecutter

Этот документ описывает внутреннюю инженерную архитектуру и конвейеры инъекций байткода, лежащие в основе **LIFE-XP Challenge** версии 1.6.5. Он предназначен для контрибьюторов и мейнтейнеров, работающих над кроссплатформенными функциями, сетевыми пакетами, механикой рыбалки или расчётом атрибутов.

---

## 1. Мультизагрузчиковая архитектура Architectury

Кодовая база строго следует современной многомодульной структуре Gradle под управлением **Architectury Loom** и **Stonecutter** (`1.21.1`, `1.21.4`, `26.1`, `26.2`, `26.3`):

```text
LIFE-XP-Challenge-Architectury/
├── common/             # 95% кодовой базы: сущности, сервисы, миксины, предметы, конфиг, рыбалка, GUI
│   └── src/main/java/com/hs1n/lifeXp_challenge/
│       ├── client/
│       │   ├── config/     # 4 вкладки YACL v3: LifeXpConfigScreen, ConfigPresetsGeneralTab,
│       │   │               # ConfigAttributesTab, ConfigFishingTab
│       │   ├── fishing/    # FishingScreen, ReelController, FishingDrawCanvas
│       │   ├── gui/        # SingleplayerPresetScreen и PresetSelectionScreen
│       │   └── hud/        # LifeXpHudOverlay
│       ├── command/        # Команды Brigadier (/lifexp)
│       ├── config/         # LifeXpConfig, FishingConfig, LifeXpPresets, AttributeConfigNode
│       ├── data/           # LifeXpGlobalData (пресеты мира и Dual-Key Identity Linking)
│       ├── fishing/        # FishingManager, FishingSession, FishingLoot, FishingCatchTier
│       ├── item/           # Пузырёк Жизни, Динамический пузырёк опыта, Ядро Щита
│       ├── mixin/          # SpongePowered Mixins (включая FishingHookMixin)
│       ├── network/        # Обработчики пакетов S2C / C2S (LifeXpNetworking и FishingPayloads)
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

## 7. Архитектура мини-игры рыбалки

### Серверный цикл сессии (`FishingManager`, `FishingSession`, `FishingLoot`)

* **`FishingHookMixin`** перехватывает `FishingHook.retrieve` (и `catchingFish` при включённом `autoStartOnBite`), вызывая `FishingManager.tryStart(...)`. Пока сессия активна, `FishingHookMixin.tick` фиксирует поплавок в точке `FishingSession.hookAnchor` и обнуляет скорость, чтобы течение не обрывало ловлю.
* **`FishingLoot.rollLoot`** заранее разыгрывает ванильную таблицу `BuiltInLootTables.FISHING` (сохраняя *Везучего рыбака*, *Приманку*, открытую воду и `AnomalyAnglerCondition`), а `FishingLoot.classifyTier` относит улов к тиру `FishingCatchTier` (`JUNK`, `COMMON_FISH`, `TREASURE`, `RARE`). Если `tier == JUNK && cfg.isSkipJunk()`, вызывается `FishingLoot.deliverVanillaCatch` без открытия мини-игры.
* **`FishingManager.tickServer`** выполняется каждый тик сервера (`TickEvent.SERVER_POST`) и контролирует состояние игрока/режима игры, дистанцию до поплавка (`<= 32` блоков), мягкий допуск воды (`waterLostGraceTicks`, по умолчанию `20`), наличие удочки в исходной руке/слоте хотбара и таймаут сессии (`maxDurationMs + 8000ms`).
* **`FishingManager.handleFinish`** проверяет реальное прошедшее время (`1500ms .. maxDurationMs + 5000ms`), применяет исход `FAIL` / `SUCCESS` / `PERFECT`, разыгрывает бонусный `FISHING_TREASURE` при `PERFECT`, начисляет опыт с флагом `ExperienceSourceHelper.IS_FISHING_XP` для `AdvancementService.addFishingXp`, тратит 1 прочность удочки и отправляет `FishingPayloads.ResultPayload`.

### Клиентская симуляция и кросс-версионный рендер (`ReelController`, `FishingScreen`, `FishingDrawCanvas`)

* **`ReelController`** содержит чистую физику на `System.nanoTime()`: вертикальное движение рыбы по серверному `seed`, инерцию зоны ловли от `Space`, накопление/охлаждение натяжения, периодические рывки с золотой дугой на круговой катушке и проверку подсечки при свежем нажатии `Space` (`onSpaceTap()`).
* **`FishingScreen`** отрисовывает оверлей без паузы мира (`isPauseScreen() == false`) через `FishingDrawCanvas`, изолирующий различия `GuiGraphicsExtractor` (`>= 26.1`) и `GuiGraphics` (`< 26.1`) и предоставляющий примитивы круга, кольца, дуги и линии.

### Сетевые пакеты рыбалки (`FishingPayloads`)

| Пакет | Направление | Назначение |
|-------|:-----------:|------------|
| `fishing_start` (`StartPayload`) | S2C | Передаёт `sessionId`, `seed`, `tierOrdinal`, масштабированный от XP `catchZone`, `fishSpeed`, `tensionRate` и `maxDurationMs`. |
| `fishing_finish` (`FinishPayload`) | C2S | Отправляет `sessionId`, `caught`, `perfect`, `elapsedMs`, `strikesLanded` и `strikesMissed`. |
| `fishing_result` (`ResultPayload`) | S2C | Авторитетный исход, число подсечек, полученный/потерянный XP, список улова и флаг `bonusDrop` для карточки итогов. |
| `fishing_abort_c2s` / `fishing_abort_s2c` | C2S / S2C | Корректное прерывание при `ESC`, уроне (`abortOnDamage`), смене удочки, потере воды или таймауте. |

