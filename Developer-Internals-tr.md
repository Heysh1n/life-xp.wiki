🌐 **Dil:** [English](Developer-Internals) | [Русский](Developer-Internals-ru) | [Türkçe](Developer-Internals-tr) · [← Wiki Ana Sayfa](Home-tr)

# LIFE-XP 1.6.5 Geliştirici İç Mimarisi

> Durum: dahili geliştirici başvuru belgesi  
> Kapsam: çoklu yükleyici mimarisi, Stonecutter hattı, mixin hattı, ağ protokolü, balıkçılık mini oyunu ve nitelik yaşam döngüsü  
> Çalışma zamanı temeli: Minecraft 1.21.1–26.3, Java 21 / Java 25, Architectury Loom + Stonecutter

Bu belge, **LIFE-XP Challenge** 1.6.5 sürümünü güçlendiren dahili mühendislik mimarisini ve bayt kodu enjeksiyon hatlarını açıklar. Çapraz platform özellikleri, ağ paketleri, balıkçılık mekanikleri veya nitelik hatları üzerinde çalışan katkıda bulunanlar ve bakımcılar için hazırlanmıştır.

---

## 1. Architectury Çoklu Yükleyici Mimarisi

Kod tabanı, **Architectury Loom** ve **Stonecutter** (`1.21.1`, `1.21.4`, `26.1`, `26.2`, `26.3`) tarafından yönetilen modern çoklu proje Gradle yapısına sıkı sıkıya bağlıdır:

```text
LIFE-XP-Challenge-Architectury/
├── common/             # Kod tabanının %95'i: varlıklar, servisler, mixinler, eşyalar, config, balıkçılık, GUI
│   └── src/main/java/com/hs1n/lifeXp_challenge/
│       ├── client/
│       │   ├── config/     # 4 YACL v3 sekmesi: LifeXpConfigScreen, ConfigPresetsGeneralTab,
│       │   │               # ConfigAttributesTab, ConfigFishingTab
│       │   ├── fishing/    # FishingScreen, ReelController, FishingDrawCanvas
│       │   ├── gui/        # SingleplayerPresetScreen ve PresetSelectionScreen
│       │   └── hud/        # LifeXpHudOverlay
│       ├── command/        # Brigadier komutları (/lifexp)
│       ├── config/         # LifeXpConfig, FishingConfig, LifeXpPresets, AttributeConfigNode
│       ├── data/           # LifeXpGlobalData (dünyaya bağlı hazır ayarlar ve Dual-Key Identity Linking)
│       ├── fishing/        # FishingManager, FishingSession, FishingLoot, FishingCatchTier
│       ├── item/           # Yaşam Şişesi, Dinamik XP Şişesi, Kalkan Çekirdeği
│       ├── mixin/          # SpongePowered Mixin'leri (FishingHookMixin dahil)
│       ├── network/        # S2C / C2S Paket işleyicileri (LifeXpNetworking ve FishingPayloads)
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

## 7. Balıkçılık Mini Oyunu Mimarisi

### Sunucu Oturum Yaşam Döngüsü (`FishingManager`, `FishingSession`, `FishingLoot`)

* **`FishingHookMixin`**, `FishingHook.retrieve` (ve `autoStartOnBite` açıksa `catchingFish`) yöntemlerini yakalayarak `FishingManager.tryStart(...)` çağırır. Oturum aktifken `FishingHookMixin.tick` şamandırayı `FishingSession.hookAnchor` konumunda sabitler ve akıntının oturumu bozmaması için hızını sıfırlar.
* **`FishingLoot.rollLoot`**, vanilya `BuiltInLootTables.FISHING` tablosunu önceden döndürür (*Deniz Şansı*, *Ayartma*, Açık Su ve `AnomalyAnglerCondition` korunur) ve `FishingLoot.classifyTier` avı `FishingCatchTier` (`JUNK`, `COMMON_FISH`, `TREASURE`, `RARE`) olarak sınıflandırır. `tier == JUNK && cfg.isSkipJunk()` ise `FishingLoot.deliverVanillaCatch` mini oyun açmadan avı anında verir.
* **`FishingManager.tickServer`**, her sunucu tick'inde (`TickEvent.SERVER_POST`) oyuncunun durumunu/oyun modunu, şamandıra mesafesini (`<= 32` blok), yumuşak su toleransını (`waterLostGraceTicks`, varsayılan `20`), olta el/hotbar yuvasını ve oturum zaman aşımını (`maxDurationMs + 8000ms`) denetler.
* **`FishingManager.handleFinish`**, geçen süreyi doğrular (`1500ms .. maxDurationMs + 5000ms`), `FAIL` / `SUCCESS` / `PERFECT` sonucunu uygular, `PERFECT` için isteğe bağlı ekstra `FISHING_TREASURE` ganimeti döndürür, `AdvancementService.addFishingXp` için `ExperienceSourceHelper.IS_FISHING_XP` ile XP verir, oltadan 1 dayanıklılık düşer ve `FishingPayloads.ResultPayload` gönderir.

### İstemci Simülasyonu ve Çok Sürümlü Çizim (`ReelController`, `FishingScreen`, `FishingDrawCanvas`)

* **`ReelController`**, `System.nanoTime()` delta süresine dayalı saf istemci fiziğini yürütür: sunucu `seed` değerine bağlı dikey balık hareketi, `Space` kontrollü yakalama bölgesi ataleti, gerginlik artışı/soğuması, dairesel makarada altın tasma yaylı periyodik balık hamleleri ve taze `Space` basışı tasma algılama (`onSpaceTap()`).
* **`FishingScreen`**, duraklatmasız arayüzü (`isPauseScreen() == false`) Stonecutter `GuiGraphicsExtractor` (`>= 26.1`) ile `GuiGraphics` (`< 26.1`) farkını yalıtan ve daire/halka/yay/çizgi ilkellerini sağlayan `FishingDrawCanvas` üzerinden çizer.

### Balıkçılık Ağ Paketleri (`FishingPayloads`)

| Paket | Yön | Amaç |
|-------|:---:|------|
| `fishing_start` (`StartPayload`) | S2C | `sessionId`, `seed`, `tierOrdinal`, XP ölçekli `catchZone`, `fishSpeed`, `tensionRate` ve `maxDurationMs` gönderir. |
| `fishing_finish` (`FinishPayload`) | C2S | `sessionId`, `caught`, `perfect`, `elapsedMs`, `strikesLanded` ve `strikesMissed` bildirir. |
| `fishing_result` (`ResultPayload`) | S2C | Sonuç kartı için yetkili sonuç, başarılı tasma sayısı, kazanılan/kaybedilen XP, av özeti ve `bonusDrop` bayrağını gönderir. |
| `fishing_abort_c2s` / `fishing_abort_s2c` | C2S / S2C | `ESC`, hasar (`abortOnDamage`), olta değişimi, su kaybı veya zaman aşımında temiz iptal sağlar. |

