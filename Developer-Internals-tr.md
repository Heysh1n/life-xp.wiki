🌐 **Dil:** [English](Developer-Internals) | [Русский](Developer-Internals-ru) | [Türkçe](Developer-Internals-tr) · [← Wiki Ana Sayfa](Home-tr)

# LIFE-XP 1.6.4 Geliştirici İç Mimarisi

> Durum: dahili geliştirici başvuru belgesi  
> Kapsam: çoklu yükleyici mimarisi, Stonecutter hattı, mixin hattı, ağ protokolü, ritim balıkçılığı ve nitelik yaşam döngüsü  
> Çalışma zamanı temeli: Minecraft 1.21.1–26.3, Java 21 / Java 25, Architectury Loom + Stonecutter

Bu belge, **LIFE-XP Challenge** 1.6.4 sürümünü güçlendiren dahili mühendislik mimarisini ve bayt kodu enjeksiyon hatlarını açıklar. Çapraz platform özellikleri, ağ paketleri, ritim balıkçılığı modları veya nitelik hatları üzerinde çalışan katkıda bulunanlar ve bakımcılar için hazırlanmıştır.

---

## 1. Architectury Çoklu Yükleyici Mimarisi

Kod tabanı, **Architectury Loom** ve **Stonecutter** (`1.21.1`, `1.21.4`, `26.1`, `26.2`, `26.3`) tarafından yönetilen modern çoklu proje Gradle yapısına sıkı sıkıya bağlıdır:

```text
LIFE-XP-Challenge-Architectury/
├── common/             # Kod tabanının %95'i: varlıklar, servisler, mixinler, eşyalar, config, balıkçılık, GUI
│   └── src/main/java/com/hs1n/lifeXp_challenge/
│       ├── client/
│       │   ├── config/     # 5 YACL v3 sekmesi: LifeXpConfigScreen (canlı yeniden kurulum),
│       │   │               # ConfigPresetsGeneralTab, ConfigAttributesTab,
│       │   │               # ConfigFishingTab (dinamik 0–100% çapalar), ConfigFishingDuelTab
│       │   ├── fishing/    # ActiveFishingScreen, ClientFishingScreenFactory, FishingDrawCanvas,
│       │   │   │           # FishingMinigameScreen, OsuFishingScreen, DuelFishingScreen
│       │   │   ├── piano/  # PianoBoardRenderer
│       │   │   ├── osu/    # OsuArenaRenderer, OsuSessionController, OsuPalette
│       │   │   └── duel/   # DuelEdgeBandRenderer, DuelEffectsRenderer, DuelHudRenderer, DuelSessionController
│       │   ├── gui/        # SingleplayerPresetScreen ve PresetSelectionScreen
│       │   └── hud/        # LifeXpHudOverlay
│       ├── command/        # Brigadier komutları (/lifexp)
│       ├── config/         # LifeXpConfig, FishingMinigameConfig, LifeXpPresets, AttributeConfigNode
│       │   └── fishing/    # FishingConfigCodec (v1–v5), FishingConfigDefaults, OsuSectionConfig, DuelSectionConfig
│       ├── data/           # LifeXpGlobalData (dünyaya bağlı hazır ayarlar ve Dual-Key Identity Linking)
│       ├── fishing/        # FishingMinigameService, FishingModeRegistry, Piano/Osu/Duel işleyicileri ve üreteçleri
│       │   └── session/    # FishingSession, FishingLootHelper, FishingRewardDistributor, FishingSessionTickValidator
│       ├── item/           # Yaşam Şişesi, Dinamik XP Şişesi, Kalkan Çekirdeği
│       ├── mixin/          # SpongePowered Mixin'leri (FishingHookMixin dahil)
│       ├── network/        # S2C / C2S Paket işleyicileri (LifeXpNetworking ve FishingMinigamePayloads)
│       ├── registry/       # Architectury DeferredRegisters
│       ├── service/        # PresetManager, Attribute, DeathTax, KillStreak, XpShield, XpHarvester vb.
│       └── util/           # O(1) XP seviye/puan hesaplamaları
├── docs/                   # Derleme mimarisi ve Mojang API geçiş referansı
├── fabric/                 # ModMenu giriş noktası ve Fabric yükleyici başlatıcısı
├── neoforge/               # NeoForge IConfigScreenFactory ve yükleyici başlatıcısı
└── versions/               # Stonecutter sürüm bazlı Gradle özellikleri (1.21.1–26.3)
```

### Derleme ve Dönüştürme Hattı
* Kaynak kod `:common` modülünde yalnızca bir kez yazılır.
* `architectury-transformer`, derleme sırasında Mojang eşlemeli bayt kodunu hedef platform ara eşlemelerine dönüştürür.
* `common/src/main/resources/` altındaki kaynaklar (başarımlar, ganimet tabloları, tarifler, dokular, dil dosyaları) her iki platformun üretim JAR'larına otomatik olarak paketlenir.

---

## 2. Hasar ve Deneyim Mixin Hattı

Mod, diğer modlarla çakışmadan saf vanilya uyumluluğu sağlamak için hassas bayt kodu enjeksiyon noktalarına dayanır:

```text
Oyuncu Hasar Hattı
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
   │         ├── Kontroller: enableXpShield, BYPASSES_INVULNERABILITY
   │         ├── Değerlendirme: Kusursuz Blok şansı (%10)
   │         │    └─ Toplam XP'nin %10'unu yakar -> %100 hasar emer -> 0.0f döner
   │         └── Değerlendirme: Kısmi Blok (%50)
   │              └─ XP düşer -> (amount - absorbed) döner
   │
   ▼
player.setHealth(remainingHealth)
```

### Deneyim Enjeksiyon Noktaları

1. **`ExperienceMixin.giveExperiencePoints`**:
   * Hedef: `Player.giveExperiencePoints(I)V`
   * Yöntem: `@ModifyVariable(method = "giveExperiencePoints", at = @At("HEAD"), argsOnly = true)`
   * İşlev: Seviye hesaplamasından önce gelen XP puanlarını `(1.0 + streak * 0.01)` ile çarpar.

2. **`MixinPlayer.getBaseExperienceReward`**:
   * Hedef: `Player.getBaseExperienceReward()I`
   * Yöntem: `@Inject(method = "getBaseExperienceReward", at = @At("HEAD"), cancellable = true)`
   * İşlev: Ölüm XP düşürme hesaplamasını yakalar; vanilyanın 100 XP sabit sınırını değiştirmek için `DeathTaxService.calculateSmartTax(player)` çağırır.

3. **`MixinPlayer.dropEquipment`**:
   * Hedef: `Player.dropEquipment()V`
   * Yöntem: `@Inject(method = "dropEquipment", at = @At("HEAD"), cancellable = true)`
   * İşlev: `LifeBottleService.handleDeathInventory()` kontrolünü yapar. Geçerli bir Yaşam Şişesi varsa 41 envanter yuvasının tamamını kaydeder ve vanilya ekipman düşürmesini iptal eder.

---

## 3. İstemci-Sunucu Ağ Protokolü

Çapraz platform ağ eşitliğini korumak için mod, modern Minecraft'ın `RegistryFriendlyByteBuf` yapısıyla desteklenen Architectury `NetworkManager` katmanını kullanır.

### S2C Seri Senkronizasyonu (`life_xp_challenge:sync_streak`)

* **Kanal Kimliği:** `ResourceLocation.fromNamespaceAndPath("life_xp_challenge", "sync_streak")` (`26.x` üzerinde `Identifier`)
* **Yön:** Sunucudan İstemciye (S2C)
* **Paket Yapısı:**
  ```text
  [ VarInt: streakCount ] (1 ila 5 bayt)
  ```
* **Gönderim Tetikleyicileri:**
  1. `KillStreakService.onMobKilled`: Oyuncu oyuncu dışı bir canlı varlığı öldürdüğünde gönderilir.
  2. `KillStreakService.resetStreak`: Oyuncu öldüğünde veya yeniden doğduğunda gönderilir.

İstemci işleyicisi `Minecraft.getInstance()` ana iş parçacığına bir güncelleme kuyruğa alır ve `LifeXpHudOverlay` tarafından çizilmek üzere `KillStreakService.setClientStreak(streak)` değerini günceller.

### C2S Tek Seferlik ESC Yeniden Senkronizasyonu (`life_xp_challenge:force_sync_attributes`)

* **Kanal Kimliği:** `ResourceLocation.fromNamespaceAndPath("life_xp_challenge", "force_sync_attributes")`
* **Yön:** İstemciden Sunucuya (C2S)
* **İşlev:** Vanilya nitelik senkronizasyon bozulması için kritik bir düzeltme. İstemci, `PauseScreen` açıldığında (ESC tuşu) algılamak için `ClientGuiEvent.SET_SCREEN` olayını yakalar ve bu tek seferlik paketi sunucuya gönderir.
* **Sunucu Yanıtı:** Sunucu, standart tick önbelleğini atlayarak anında `AttributeService.recalculate(player, true)` çağırır ve doğrudan istemciye bir `ClientboundUpdateAttributesPacket` gönderir. Bu, oyun duraklatıldığında `generic.max_health` ve diğer niteliklerin görsel olarak «takılı kalmamasını» garanti eder.

---

## 4. Nitelik Yeniden Hesaplama Yaşam Döngüsü

Nitelikler, `ServerPlayer.getAttributes()` üzerine eklenen geçici (transient) `AttributeModifier` örnekleri kullanılarak uygulanır:

```java
// Nitelik Değiştirici Anahtar Deseni
ResourceLocation modifierId = ResourceLocation.fromNamespaceAndPath(
    LifeXpChallenge.MOD_ID, 
    "attribute." + attributeKey
);
```

### Yeniden Hesaplama Tetikleyicileri
1. **Giriş ve Yeniden Doğuş:** `PlayerEvent.PLAYER_JOIN` ve `PlayerEvent.PLAYER_RESPAWN`.
2. **XP Değişikliği:** Tick ve deneyim değişim kancalarıyla izlenir.
3. **Yönetici İşlemleri:** `/lifexp set`, `/lifexp preset` veya `/lifexp reload`, `server.getPlayerList().getPlayers()` içindeki tüm oyuncular için anında `AttributeService.recalculate(player)` çağırır.

---

## 5. İstemci HUD Çizim Döngüsü

HUD çizimi `ClientGuiEvent.RENDER_HUD` olayına bağlanır:

```java
ClientGuiEvent.RENDER_HUD.register((guiGraphics, deltaTracker) -> {
    LifeXpHudOverlay.render(guiGraphics, deltaTracker);
});
```

* **Eleme Kontrolleri:** `mc.player == null`, `mc.options.hideGui` (`F1`) veya `mc.gui.getDebugOverlay().showDebugScreen()` (`F3`) durumlarında hemen çıkar.
* **Görsel Stil:** Yarı saydam alfa arka planı (`0xAA000000`), seviye çubuğu için akıcı renk enterpolasyonu ve dinamik durum rozetleri kullanır.

---

## 6. Eşya Veri Bileşenleri (26.x)

Modern Minecraft'ta klasik eşya NBT'sinin kaldırılmasıyla birlikte LIFE-XP özel eşyaları için yeni Data Component sistemini kullanır:

* **`Dinamik XP Şişesi` (`stored_xp`)**: Oyuncu tarafından aktarılan tam deneyim miktarını saklamak için özel bir `DataComponentType<Integer>` kullanır.
* **`Yaşam Şişesi` (Dayanıklılık)**: Kırılmadan önceki 3 kullanımını izlemek için vanilya `DataComponents.DAMAGE` bileşenine dayanır.

Bu yaklaşım güvenli serileştirme ve `1.21.x` ile `26.x` ekosistemleriyle tam uyumluluk sağlar.

---

## 7. Ritim Balıkçılığı Mimarisi ve İmleç Sınırlama

### Sunucu Yetkili Mod Seçimi (`ModeWeightPair` ve `FishingModeRegistry`)

* **`FishingMinigameService.tryStartMinigame`**, canlı `LifeXpConfig.INSTANCE.getFishing()` verisini okur (istemci↔entegre sunucu iş parçacığı görünürlüğü için `volatile` örnek/bayraklar/ağırlıklar), `FishingLootHelper` aracılığıyla vanilya balıkçılık ganimetini önceden belirler ve `FishingConfigDefaults.selectModeForCatch` ile modu deterministik olarak seçer.
* **`ModeWeightPair.resolveEffective(osuEnabled, duelEnabled)`**, kalıcı JSON ağırlıklarını (`piano`, `osu_circles`, `duel`) normalleştirilmiş `0–100%` çapa ölçeğine eşler:
  * `!osu && !duel` → `(100, 0, 0)` (0 çapa)
  * `osu && !duel` → `(split1, 100 - split1, 0)` (1 çapa)
  * `!osu && duel` → `(split1, 0, 100 - split1)` (1 çapa)
  * `osu && duel` → `(split1, split2 - split1, 100 - split2)` (2 bağlantılı çapa, `0 <= split1 <= split2 <= 100`)
  * Etkin `piano == 0%` olduğunda `selectModeForCatch` aktif bir ek modu garanti eder ve asla `PIANO`'ya geri düşmez.
* **`FishingModeRegistry`**, her `FishingMinigameMode` (`PIANO`, `OSU_CIRCLES`, `DUEL`) değerini sunucu `FishingModeHandler` sınıfına eşler; **`ClientFishingScreenFactory`**, gelen `StartFishingMinigamePayload.modeId()` kimliğini `FishingMinigameScreen`, `OsuFishingScreen` veya `DuelFishingScreen` ekranlarına eşler (bilinmeyen modlarda güvenle iptal eder).

### İstemci Penceresi İmleç Sınırlama (`OsuFishingScreen`)

Aktif bir `OSU_CIRCLES` oturumu sırasında (`phase == PLAYING && !controller.isFinished()`), `OsuFishingScreen` açılışta imleci ortalar ve pencereli / Wayland / XWayland kurulumlarında çoklu monitöre kaçışı önlemek için her karede imleç koordinatlarını oyun penceresi sınırları (`[2, width - 3]` × `[2, height - 3]`) içinde tutar:

* **Minecraft `< 26.3` (`1.21.1`, `1.21.4`, `26.1`, `26.2`):** `Window.handle()` (`>= 26.1`) veya `Window.getWindow()` (`< 26.1`) ile **LWJGL GLFW** (`GLFW.glfwGetWindowSize`, `GLFW.glfwGetCursorPos`, `GLFW.glfwSetCursorPos`) kullanır.
* **Minecraft `>= 26.3`:** Stonecutter `//? if >= 26.3` korumasıyla `Window.handle()` üzerinden `SDL_Window*` tutamacını alarak **LWJGL SDL3** (`org.lwjgl.sdl.SDLVideo.SDL_GetWindowSize`, `org.lwjgl.sdl.SDLMouse.SDL_GetMouseState`, `org.lwjgl.sdl.SDLMouse.SDL_WarpMouseInWindow`) kullanır.
* Tüm imleç taşıma çağrıları, programlı imleç taşımayı yasaklayan katı Wayland birleştiricileri için güvenli bir `try / catch (Throwable ignored)` yedeği içine sarılıdır.

### Dinamik YACL Ekran Yeniden Kurulumu (`LifeXpConfigScreen`)

* `ConfigFishingDuelTab`, `osu.enabled` ve `duel.enabled` seçeneklerine `OptionEventListener.Event.STATE_CHANGE` dinleyicileri bağlar.
* Her iki bayraktan birini değiştirmek `LifeXpConfigScreen.applyAndRebuild(...)` yöntemini çağırır; bu yöntem aktif `YACLScreen` üzerindeki bekleyen değerleri uygular (`screenInit` ile yakalanır), `LifeXpConfig.save()` ile kaydeder ve `ConfigFishingTab` sekmesinin `0`, `1` veya `2` çapa kaydırıcısını anında fiziksel olarak oluşturması veya gizlemesi için aynı sekmede ekran yeniden kurulumu zamanlar.

