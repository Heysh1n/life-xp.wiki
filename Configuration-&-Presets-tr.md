🌐 **Dil:** [English](Configuration-&-Presets) | [Русский](Configuration-&-Presets-ru) | [Türkçe](Configuration-&-Presets-tr) · [← Wiki Ana Sayfa](Home-tr)

# ⚙ Yapılandırma ve Hazır Ayarlar

LIFE-XP Challenge, hazır ayarlar — deneyimin karakterini ne kadar agresif etkileyeceğini tanımlayan özenle dengelenmiş zorluk profilleri — etrafında tasarlanmıştır. Bu sayfa ilk giriş seçim sistemini, tüm mevcut hazır ayarları ve oyun içi ayarlar arayüzünü kapsar.

---

## İlk Giriş Hazır Ayar Seçimi

### Nasıl Çalışır?

Bir oyuncu bir sunucuya (veya tek oyunculu dünyaya) **ilk kez** katıldığında mod giriş olayını yakalar ve tam ekran bir **Hazır Ayar Seçim Ekranı** — Origins tarzı bir kart karuseli (veya tek oyunculu/LAN'da `Vanilla+` öneren sade `SingleplayerPresetScreen`) — açar.

Bu ekran `Escape` tuşuyla kapatılamaz veya geçilemez. Bir hazır ayar **mutlaka** seçilmelidir.

### Seçim Akışı

1. **Sunucu ilk girişi algılar:** Dünya hazır ayar durumu (`WorldPresetChosen`) ve oyuncu etiketleri kontrol edilir. Henüz hazır ayar seçilmemişse sunucu yetkili istemciye (tek oyunculu/LAN ev sahibi veya adanmış sunucularda OP seviye 2) hazır ayar ekranını açması için bir `S2C` ağ paketi gönderir.
2. **İstemci seçim arayüzünü gösterir:** Oyuncu `SingleplayerPresetScreen` (hızlı `Vanilla+` önerisi ve **Diğer Şablonlar** düğmesiyle) veya tam ekran `PresetSelectionScreen` karuselini görür. Her kart şunları gösterir:
   - Hazır ayar başlığı ve renkli rozeti (örn. «⚔ HARDCORE», «🌿 DENGELİ»)
   - Oynanış değişikliklerinin açıklaması
   - Temel istatistik değiştiricileri
3. **Oyuncu bir hazır ayar seçer:** Ok düğmeleri (`◄` / `►`) kartlar arasında gezinir. Seçim düğmesi seçilen hazır ayar ID'si ile bir `C2S` paketi gönderir.
4. **Sunucu hazır ayarı uygular:** Yapılandırma değerleri güncellenir, nitelikler yeniden hesaplanır ve dünyanın bağlı hazır ayarı `LifeXpGlobalData` (`world/data/lifexp_players.dat`) içinde kalıcı olarak kaydedilir.
5. **Zorlama ve Kilit:** Her sunucu başlangıcında ve `/lifexp reload` çağrısında `PresetManager.enforceWorldPreset` dünyanın bağlı hazır ayarını denge alanlarına yeniden uygular; arayüz değişiklikleri 72 saatlik bekleme kilidine tabidir.

### Neden Kilit Var?

Hazır ayar kilidi, oyuncuların zorluk sistemini suistimal etmesini — örneğin kolay seviye toplamak için «Bebek Modu» ile başlayıp ardından büyük bir seviye havuzuyla agresif ölçeklemeden yararlanmak için «Core» moduna geçmesini — engellemek için vardır. Rekabetçi veya hardcore sunucular adil ilerleme için bu kilide güvenir.

> **Sunucu Operatörleri:** Kilit davranışı `lockPresetAfterSelection` yapılandırma seçeneğiyle kontrol edilir (varsayılan: `true`). Bunu `false` yapmak yetkili operatörlerin `/lifexp preset <name>` komutuyla istedikleri zaman hazır ayar değiştirmesine izin verir, ancak ilk giriş ekranı tekrar görünmez.

---

## Hazır Ayar Karşılaştırma Tablosu

LIFE-XP 6 yerleşik hazır ayarla gelir. Her hazır ayar seviye sınırını, ölüm vergisini, görsel tehlike davranışını, Seri Cinayet erişilebilirliğini ve 15 nitelik ölçekleme eğrisinin tamamını yapılandırır.

| Hazır Ayar | Seviye Sınırı | Ölüm Vergisi | Görsel Tehlike (Vinyet ve Kül) | Seri Cinayet | Oynanış Tarzı |
|------------|:-------------:|:------------:|:------------------------------:|:------------:|---------------|
| **`core`** | 1.000 | %50 | ✅ Aktif (<%50 XP Vinyet, <%10 Kül) | ✅ Açık | Nihai LIFE-XP deneyimi. Düşük seviyelerde yoğun görsel tehlikeyle 1 HP'den başla, 32 HP'ye ve genişletilmiş erişime ulaş. Dengeli risk ve ödül. |
| **`core_no_streaks`** | 1.000 | %50 | ✅ Aktif (<%50 XP Vinyet, <%10 Kül) | ❌ Kapalı | `core` ile birebir aynı, ancak Seri Cinayet XP bonusu yok. Savaş çarpanları olmadan saf seviye kasma. |
| **`purist`** | 1.000 | %100 | ❌ Kapalı | ❌ Kapalı | Görsel tehlike olmadan temiz vanilya görüşü, seri bonusu yok ve **ölümde tam XP silinmesi**. Maksimum risk, sıfır hile. |
| **`vanilla_plus`** | 500 | %50 | ❌ Kapalı | ✅ Açık | Yarıya indirilmiş seviye sınırı ve görsel tehlikesiz daha yumuşak eğri. Nitelik bonusları `core` değerlerinin yaklaşık %60'ı. Mod paketleri için harika. |
| **`real_hardcore`** | 10.000 | %20 | ✅ Aktif (<%50 XP Vinyet, <%10 Kül) | ✅ Açık | Ekstrem uzun vadeli kasma. Neredeyse sıfır görüşle 1 HP'den başla. Maksimum seviye bile yalnızca vanilya istatistiklerini geri kazandırır. En dayanıklılar için. |
| **`baby_mode`** | 200 | %80 | ❌ Kapalı | ✅ Açık | Yalnızca pozitif ölçekleme. Vanilya istatistikleriyle başlayıp güçlenirsin. Düşük seviyede zayıflatma yok; denge için yüksek ölüm vergisi. |

### Hazır Ayar Ayrıntıları

#### `core` — LIFE-XP Core

Amiral gemisi hazır ayarı. Hardcore hayatta kalma sunucuları için tasarlanmıştır.

- **Sağlık:** Seviye 0'da 1.0 HP → ortada 12.0 HP → sınırda 32.0 HP
- **Hareket:** Başlangıçta hafif yavaşlatılmış, sınırda biraz daha hızlı
- **Görsel Tehlike:** Düşük XP'de aktif vinyet ve kül parçacıkları
- **Ölüm Vergisi:** %50 temel (boss ölümlerinde %5'e düşer, dikkatsiz ölümlerde %100'e çıkar)

#### `core_no_streaks` — Serisiz Core

`enableKillStreak` değerinin `false` olması dışında her açıdan `core` ile aynıdır. Canavar XP ödülleri seri bonusu olmadan her zaman 1× kalır.

#### `purist` — Saf Hardcore

`core` nitelik eğrilerini miras alır ancak tüm «ekstra» mekanikleri kaldırır:
- **Görsel Tehlike:** Kapalı
- **Seri Cinayet:** Kapalı
- **Ölüm Vergisi:** %100 (herhangi bir ölümde tam silinme)

Görsel efektler veya bonus sistemler olmadan saf nitelik ölçeklemesi isteyen oyuncular için idealdir.

#### `vanilla_plus` — Yumuşak İlerleme

LIFE-XP'ye daha nazik bir giriş:
- **Seviye Sınırı:** 500 (standart bir oyunda ulaşılabilir)
- **Sağlık:** Seviye 0'da 6.0 HP → sınırda 24.0 HP (asla 3 kalbin altına düşmez)
- **Görsel Tehlike:** Kapalı
- **Tüm zayıflatmalar:** Seviye 0'da minimal veya sıfır

#### `real_hardcore` — Ekstrem Kasma

Aylar süren bir ilerleme eğrisi isteyen sunucular için:
- **Seviye Sınırı:** 10.000
- **Sağlık:** 1.0 HP ile başlar, maksimumda yalnızca 20.0 HP'ye ulaşır (vanilya temel değeri)
- **Görsel Tehlike:** Düşük XP'de aktif vinyet ve kül
- **Ölüm Vergisi:** Yalnızca %20 temel — çünkü yüksek seviyelere ulaşmak başlı başına büyük çaba gerektirir

#### `baby_mode` — Rahat Pozitif Ölçekleme

Seviye 0'da ceza yoktur. Tüm nitelikler vanilya değerlerinde veya üzerinde başlar ve yalnızca artar:
- **Sağlık:** 20.0 → 40.0 → 60.0 HP
- **Saldırı Hasarı:** +2 → +5 → +10
- **Ölüm Vergisi:** %80 — cömert ölçekleme sert ölüm cezalarıyla dengelenir

---

## Hazır Ayar Uygulama

### Arayüz Üzerinden (İlk Giriş)

Otomatiktir — ilk girişte hazır ayar ekranı açılır. Yukarıdaki [İlk Giriş Hazır Ayar Seçimi](#ilk-giriş-hazır-ayar-seçimi) bölümüne bakın.

### Komut Üzerinden

Sunucu operatörleri ve yetkili oyuncular istedikleri zaman hazır ayar uygulayabilir (kilit kapalıysa):

```text
/lifexp preset <name>
```

Burada `<name>` şunlardan biri olabilir: `core`, `core_no_streaks`, `purist`, `vanilla_plus`, `real_hardcore`, `baby_mode`.

Tab ile otomatik tamamlama desteklenir. Hazır ayar kilidi etkinse ve dünya zaten bir hazır ayar seçmişse komut bir hata mesajıyla reddedilir.

---

## İstemci Ayarları (YACL)

LIFE-XP, **YetAnotherConfigLib (YACL) v3** ile güçlendirilmiş 5 sekmeli bir oyun içi yapılandırma arayüzü içerir (`Hazır Ayarlar`, `Genel`, `Nitelikler`, `Ritim Balıkçılığı` ve `Modlar: osu! ve Düello`). Ekrana şu yollardan erişilebilir:
- **Fabric:** Mod Menu → LIFE-XP Challenge → Yapılandır
- **NeoForge:** Modlar listesi → LIFE-XP Challenge → Yapılandırma

### Ritim Balıkçılığı Yapılandırması (YACL)

Ritim balıkçılığı ayarları iki özel YACL sekmesine ayrılmıştır:

1. **Ritim Balıkçılığı (`ConfigFishingTab`):**
   - **Genel Balıkçılık Ayarları:** Ana anahtar, Creative izni, başlangıç geri sayımı (`0–10s`), `autoStartOnBite`, şamandıra su kaybı tolerans tick'leri, şerit sayısı (`2–6`), kaydırma hızı, `abortOnDamage` ve nadir av duyuruları.
   - **Mod Dağılımı (%100):** Genel ayarların hemen altında dinamik bölünme çapası kaydırıcıları (artı `useTierModeWeights` etkinleştirildiğinde açılan kademe bazlı alt grup):
     - **0 ek mod etkin:** Çapa kaydırıcısı çizilmez — `Piano: 100% (diğer modlar kapalı)` görüntülenir.
     - **1 ek mod etkin (`osu! Circles` veya `Düello Dansı`):** **Yalnızca 1 çapa kaydırıcısı** çizilir (`0–100%`, adım `5`, örn. `65% (Piano: 65% | osu!: 35%)`).
     - **Her iki ek mod etkin:** **2 bağlantılı çapa kaydırıcısı** çizilir (`0 <= split1 <= split2 <= 100`, örn. `Piano: X% | osu!: Y% | Duel: Z%`).
   - **İsabet Pencereleri, Ödüller, Ağ, Ortam Tınıları ve Kademe Desen Ayarları** (`Çöp` varsayılan olarak kapalı).
2. **Modlar: osu! ve Düello (`ConfigFishingDuelTab`):**
   - **osu! Circles:** Etkinleştirme anahtarı (`osu.enabled`, varsayılan `true`), yaklaşma halkası süresi, çember yarıçapı, birincil/ikincil tetik tuşları (`Z`/`X`) ve isteğe bağlı `D`/`F` tuş yansıtması.
   - **Düello Dansı:** Etkinleştirme anahtarı (`duel.enabled`, varsayılan `false`), kademe bazlı aldatmaca oranları, görsel kalibrasyon (`approachMs`, `edgeBandWidthPct`, `minGapMs`, `visualOffsetMs`, `colorblindMode`, `showCenterFish`, `legacyRings = true`) ve yedek yön tuşları.
   - `osu.enabled` veya `duel.enabled` değiştirildiğinde değişiklikler anında kaydedilir ve **Ritim Balıkçılığı** sekmesindeki dağılım çapalarının hemen görünmesi veya kaybolması için YACL ekranı yerinde yeniden kurulur.

### Mevcut İstemci Anahtarları

| Ayar | Yapılandırma Anahtarı | Varsayılan | Açıklama |
|------|-----------------------|:----------:|----------|
| Görsel Tehlikeyi Kapat | `disableVisualPeril` | `false` | Düşük sağlık/XP'deki özel vinyet ve kül parçacıklarını tamamen kapatır. |
| HUD Kürelerini Göster | `showHudBubbles` | `true` | Açlık çubuğunun üzerindeki 10 küreli ilerleme göstergesini açar/kapatır. Vanilya seviye numarası renk değişimi bu ayardan bağımsız olarak her zaman etkindir. |
| Seçimden Sonra Hazır Ayarı Kilitle | `lockPresetAfterSelection` | `true` | Etkinleştirildiğinde, bir zorluk hazır ayarı seçildikten sonra (arayüz veya komutla) değiştirilmesini engeller. |
| Seri Cinayeti Etkinleştir | `enableKillStreak` | `true` | Seri Cinayet XP çarpan sistemini küresel olarak açar veya kapatır. |

### Sunucu Taraflı Yapılandırma

Tam yapılandırma dosyası ilk başlatmada otomatik olarak `config/life_xp_challenge.json` konumunda oluşturulur. Şunları içerir:

- **Seviye Sınırı** (`maxLevel`): Maksimum ilerleme seviyesi. Nitelik ölçeklemesi bu değere göre normalleştirilir.
- **Ölüm XP Vergisi** (`deathXpTax`): Ölümde kaybedilen temel XP yüzdesi (Akıllı Ölüm Vergisi değiştiricilerinden önce).
- **Görsel Tehlike Parametreleri** (`disableVisualPeril`): Dinamik vinyeti ve kül parçacıklarını denetler.
- **Nitelik Düğümleri**: Desteklenen 15 niteliğin her biri `startValue`, `midValue` ve `endValue` alanlarının yanı sıra isteğe bağlı güç eğrisi ölçeklemesi için `formulaMode` alanına sahiptir.

> **İpucu:** `/lifexp export-preset` komutunu kullanarak mevcut tüm yapılandırma değerlerinin anlık görüntüsünü JSON hazır ayar dosyası olarak dışa aktarabilirsiniz. Bu, özel yapılandırmaları sunucular arasında paylaşmak için çok kullanışlıdır.

---

## Yapılandırma Referansı

### JSON Şemasına Genel Bakış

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
    // ... 14 nitelik daha
  },
  "fishing": {
    "configVersion": 5,
    "enabled": true,
    "startCountdownSec": 3,
    "autoStartOnBite": false,
    "modeWeights": {
      "piano": 65,
      "osu_circles": 35,
      "duel": 0
    },
    "useTierModeWeights": false,
    "osu": {
      "enabled": true,
      "approachMs": 1000,
      "circleRadiusPx": 22
    },
    "duel": {
      "enabled": false,
      "legacyRings": true
    }
  }
}
```

Nitelik değerleri, `AttributeModifier.Operation.ADDITION` kullanılarak vanilya varsayılanlarının üzerine uygulanan **değiştiricilerdir**. Örneğin `max_health.startValue = -19.0`, oyuncunun Seviye 0'daki maksimum sağlığının `20.0 + (-19.0) = 1.0 HP` (yarım kalp) olduğu anlamına gelir.

