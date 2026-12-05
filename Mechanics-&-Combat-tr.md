🌐 **Dil:** [English](Mechanics-&-Combat) | [Русский](Mechanics-&-Combat-ru) | [Türkçe](Mechanics-&-Combat-tr) · [← Wiki Ana Sayfa](Home-tr)

# ⚔ Mekanikler ve Savaş

Bu sayfa LIFE-XP Challenge'ın temel oynanış sistemlerini ele alır: deneyiminin niteliklerini nasıl yönlendirdiğini, XP Kalkanı iksirinin seni nasıl koruduğunu, Seri Cinayetlerin ödülleri nasıl katladığını, Makara ve Gerginlik Balıkçılığının nasıl çalıştığını ve HUD'un tüm bunları nasıl gösterdiğini inceler.

---

## Dinamik Nitelik Ölçekleme

### Nasıl Çalışır?

LIFE-XP, mevcut deneyim seviyene bağlı olarak 15 vanilya oyuncu niteliğini sürekli günceller. Ölçekleme, yapılandırılabilir üç düğüm noktası boyunca **parçalı doğrusal enterpolasyon** kullanır:

```text
Seviye 0           →  startValue
Seviye maxLevel/2  →  midValue
Seviye maxLevel    →  endValue
```

İki düğüm arasındaki herhangi bir `L` seviyesi için nitelik değeri basit doğrusal enterpolasyonla — tek bir çarpma ve toplama işlemiyle — hesaplanır. **Hiçbir döngü veya yinelemeli hesaplama yoktur.** Seviyen 5 de olsa 50.000 de olsa tüm hesaplama sabit zamanda ($O(1)$) tamamlanır.

### Yeniden Hesaplama Tetikleyicileri

Nitelik değiştiricileri her XP küresi toplandığında yeniden hesaplanmaz. Sistem oyuncu başına bir seviye önbelleği tutar ve yalnızca `experienceLevel` gerçekten değiştiğinde yeniden hesaplama tetikler:

| Olay | Yeniden Hesaplanır mı? |
|------|:----------------------:|
| XP küresi toplama (seviye atlamadan) | ❌ |
| Seviye kazanma | ✅ |
| Seviye kaybetme (ölüm vergisi) | ✅ |
| Hazır ayar değişikliği / yapılandırma yenileme | ✅ (zorunlu) |
| Oyuncu yeniden doğuşu | ✅ (zorunlu) |

Bu tasarım, oyuncuların çok sayıda XP küresini hızla topladığı durumlarda (örneğin canavar çiftliklerinde) eski sürümlerde görülen Watchdog çökmelerini tamamen ortadan kaldırır.

### XP Matematiği — O(1) Formülleri

Tüm deneyimden seviyeye ve seviyeden deneyime dönüşümler, Minecraft'ın vanilya kuadratik formüllerini döngüsüz olarak uygular:

| Seviye Aralığı | `L` Seviyesi için Toplam XP |
|----------------|-----------------------------|
| `L < 16` | `L² + 6L` |
| `16 ≤ L < 32` | `2.5L² − 40.5L + 360` |
| `L ≥ 32` | `4.5L² − 162.5L + 2220` |

Ters hesaplama (toplam XP'den seviye bulma), her segmentin ikinci derece kökünü çözen **ters kuadratik formülü** kullanır. Tüm işlem `Math.sqrt()` ile sabit zamanda çalışır ve vanilya Minecraft'taki `while` döngülerini tamamen ortadan kaldırır.

Tüm ara hesaplamalar aşırı yüksek seviyelerde taşmayı önlemek için `long` aritmetiği kullanır (önceki `int` tabanlı yaklaşım yaklaşık 21.863 seviyesinde taşıyordu).

---

## Clumps — Deneyim Küresi Birleştirme

Clumps modundan esinlenen LIFE-XP 1.5.0+, sunucu gecikmesini azaltmak için deneyim küresi varlıklarını birleştirir.

### Doğuşta Birleştirme

Bir canavar öldürüldüğünde 5–15 ayrı `ExperienceOrb` varlığı oluşturan vanilya davranışı tamamen atlanır. Bunun yerine LIFE-XP:

1. Toplam XP ödülünü hesaplar (etkinse Seri Cinayet bonusu dahil).
2. **2 blok yarıçapı** içinde mevcut bir `ExperienceOrb` arar.
3. Bir tane bulunursa yeni varlık oluşturmadan onun `value` değerini artırır.
4. Bulunmazsa tam ödül değeriyle yalnızca **bir** küre oluşturur.

### Tick Tabanlı Birleştirme

Her **5 tick'te** (0.25 saniye) her `ExperienceOrb` yakındaki küreler için 2 blokluk bir alanı tarar. Bulunan tüm küreler emilir:

- `value × count` değerleri tarayan kürenin değerine eklenir.
- Başarım takibi için kaynak etiketleri (`life_xp_ore`, `life_xp_fishing`) korunur.
- Emilen küreler silinir.

Böylece eskiden yüzlerce küre varlığı üreten canavar çiftlikleri artık yakındaki tüm dropları düzenli olarak emen tek bir birleştirilmiş varlık üretir.

---

## XP Kalkanı Simyası

### Genel Bakış

XP Kalkanı, gelen hasarın oyuncunun deneyim puanları yakılarak kısmen emilmesini sağlayan bir **iksir etkisidir** (`life_xp_challenge:xp_shield`). 1.5.0 öncesi sürümlerdeki eski pasif/her zaman açık kalkan mekaniği tamamen kaldırılmıştır.

### Emilim Mekanikleri

XP Kalkanı etkisine sahip bir oyuncu hasar aldığında:

1. **Emilim yüzdesi** iksirin güçlendirici (amplifier) seviyesiyle belirlenir.
2. Hedef emilim miktarı hesaplanır: `targetAbsorb = damage × absorbPercent`.
3. Oyuncunun toplam XP havuzu kontrol edilir. Havuz yetersizse emilim kalan XP miktarıyla sınırlandırılır.
4. XP **1:1 oranında** düşülür (1 XP puanı 1 hasar puanını emer).
5. Kalan hasar (varsa) oyuncunun sağlık çubuğuna uygulanır.

| İksir Seviyesi | Güçlendirici | Emilim | Süre |
|:--------------:|:------------:|:------:|:----:|
| I | 0 | %25 | 3:00 |
| I (Uzatılmış) | 0 | %25 | 8:00 |
| II (Güçlü) | 1 | %50 | 1:30 |
| III (Ultra) | 2 | %75 | 1:00 |

> **⚠ Kritik Sınır Durumu:** Oyuncunun 0 XP'si kaldıysa kalkan **hiçbir koruma sağlamaz** — tüm hasar doğrudan sağlığa geçer. Emilecek kısmı karşılayacak kadar XP yoksa ölümcül bir darbe engellenmez.

> **Not:** `BYPASSES_INVULNERABILITY` etiketli hasarlar (örn. `/kill`, boşluk hasarı) etki seviyesinden bağımsız olarak kalkanı her zaman aşar.

### İksir Demleme Tarifleri

Kalkan Çekirdeği tüm XP Kalkanı iksirlerinin temel malzemesidir. Üretim ayrıntıları için [Eşyalar ve Eserler](Items-&-Artifacts-tr#kalkan-çekirdeği) sayfasına bakın.

```text
Tuhaf İksir + Kalkan Çekirdeği      →  XP Kalkanı İksiri I      (3:00, %25)
XP Kalkanı İksiri I + Kızıltaş Tozu →  Uzun XP Kalkanı İksiri   (8:00, %25)
XP Kalkanı İksiri I + Işıktaşı Tozu →  Güçlü XP Kalkanı İksiri  (1:30, %50)
Güçlü İksir + Nether Yıldızı        →  Ultra XP Kalkanı İksiri  (1:00, %75)
```

Dört kademenin tamamı **Patlayıcı** (+ Barut) ve **Kalıcı** (+ Ejderha Nefesi) varyantlarını destekler — toplamda 12 demlenebilir kombinasyon.

Tüm demleme tarifleri **JEI** ve **EMI** içinde eksiksiz bir bağımlılık ağacı olarak görünür.

---

## Seri Cinayet XP

### Mekanik

Peş peşe her canavar öldürmesi oyuncunun Seri Cinayet sayacını 1 artırır. Serideki her öldürme tüm canavar XP droplarına **+%1 bonus XP** ekler ve 100 ardışık öldürmede maksimum **+%100 (×2 çarpan)** seviyesine kadar birikir.

| Seri | XP Çarpanı |
|:----:|:----------:|
| 0 | ×1.00 |
| 10 | ×1.10 |
| 25 | ×1.25 |
| 50 | ×1.50 |
| 100 | ×2.00 (sınır) |

Bonus, küre oluşturulmadan **önce** (`LivingEntity.dropExperience` seviyesinde) uygulanır; yani tek birleştirilmiş küre güçlendirilmiş ödülü doğrudan içerir. Çarpan maden kazma, fırından deneyim alma, balıkçılık veya canavar dışı XP kaynaklarına uygulanmaz.

Her 10 öldürmede oyuncu, mevcut seri sayısını ve bonus yüzdesini gösteren bir aksiyon çubuğu bildirimi alır.

### Sıfırlama Koşulları

Seri Cinayet şu durumda 0'a sıfırlanır:
- Oyuncu ölümü (herhangi bir nedenle).

Seri sayacı HUD'da gösterilmek üzere özel bir ağ paketiyle istemciye senkronize edilir.

> **Not:** Seri Cinayet, `enableKillStreak` yapılandırma seçeneğiyle veya `purist` / `core_no_streaks` hazır ayarları seçilerek küresel olarak kapatılabilir.

---

## Akıllı Ölüm Vergisi

LIFE-XP'deki ölüm cezası vanilyanın sabit 100 puan sınırını kullanmaz. Bunun yerine ceza **ölüm nedenine** göre ölçeklenir:

| Ölüm Türü | Vergi Çarpanı | Örnek (%50 temel vergi) |
|-----------|:-------------:|:-----------------------:|
| **Boss öldürmeleri** (Wither, Warden, Ender Ejderhası) | temel × 0.1 | %5 kayıp |
| **Standart savaş** (canavarlar, PvP, mermiler) | temel × 1.0 | %50 kayıp |
| **Dikkatsiz ölümler** (düşme, ateş, lav, boğulma, açlık, havasızlık) | temel × 5.0 (en fazla %100) | %100 kayıp |

Temel vergi oranı yapılandırılabilir (`core` hazır ayarında varsayılan %50). Bir boss'a karşı ölmek çok hafif cezalandırılırken dikkatsiz çevresel ölümler ağır biçimde cezalandırılır.

---

## Dinamik HUD

### XP İlerleme Küreleri

Önceki sürümlerdeki sol üst metin kaplaması yerini açlık çubuğunun üzerinde (ekranın sağ alt tarafı) çizilen **grafik küre göstergesine** bırakmıştır.

- Yan yana **10 simge** görüntülenir; her biri yapılandırılan seviye sınırına doğru %10 ilerlemeyi temsil eder.
- Simgeler `GuiGraphics.fill()` kullanılarak 8×8 piksel deneyim küresi olarak çizilir.
- **Dolu küreler** oyuncunun genel ilerleme kademesine göre dinamik olarak renklendirilir.
- **Boş küreler** koyu yarı saydam dış çizgiler olarak görünür.

Gösterge şunlar için dikey kaymaları doğru şekilde yönetir:
- Binek varlıklar (at sağlığı satırları)
- Su altı hava kabarcıkları

### Seviye Numarası Renk Kodlaması

Vanilya deneyim seviyesi numarası (XP çubuğunun üzerinde) ilerlemeye göre renk değiştirir:

| İlerleme | Renk | Hex |
|----------|------|-----|
| Sınırın < %50'si | 🟢 Vanilya Yeşili | `#80FF20` |
| Sınırın ≥ %50'si | 🔵 Akuamarin | `#55E2E9` |
| Sınırın %100'ü | 🟡 Altın | `#FFD700` |

Bu, fazladan arayüz kalabalığı olmadan oyuncunun ilerleme aşamasını tek bakışta görmesini sağlar.

### Seri Cinayet Göstergesi

Oyuncunun aktif bir Seri Cinayeti (≥ 1 öldürme) olduğunda küre satırının üzerinde ateş emojisi, mevcut seri sayısı ve bonus yüzdesi gösterilir:

```text
🔥 25 (+25%)
```

Metin açlık çubuğu alanına sağa hizalanır ve turuncu (`#FF6600`) renkte görüntülenir.

---

## JEI / EMI Entegrasyonu

LIFE-XP 1.5.0+, şunları kaydeden yerleşik bir JEI/EMI eklentisi (`LifeXpJeiPlugin`) içerir:

- Yaşam Şişesi, Dinamik XP Şişesi ve Kalkan Çekirdeği eşyaları için **bilgi sayfaları** (eşyayı seçip `I` tuşuna basarak erişilebilir).
- Eksiksiz XP Kalkanı iksir ağacı için **demleme tarifleri** — 4 temel kademe artı Patlayıcı ve Kalıcı varyantlar (toplam 12 tarif), gezilebilir bir bağımlılık zinciri olarak gösterilir.

Ek yapılandırma gerekmez; JEI veya EMI mevcut olduğunda eklenti otomatik olarak etkinleşir.

---

## Veri Odaklı Büyüler

1.6.1 sürümü, daha hızlı XP ve eser edinmenize yardımcı olmak için Minecraft 1.21+ veri odaklı büyü sistemiyle oluşturulmuş iki özel büyü ekledi.

### XP Hasatçısı

**Maks. Seviye:** III  
**Uygulanabilir Eşyalar:** Kazmalar, Çapalar (büyü masasıyla uyumlu)

XP Hasatçısı büyüsü canavar dışı deneyim kaynakları için bir çarpan görevi görür:
- **Ekinler:** Tam olgunlaşmış ekinleri kırmak 1–2 Deneyim Küresi düşürür.
- **Vanilya Madenleri:** Demir, Bakır, Altın, Lapis, Kızıltaş veya Elmas cevherlerini kazmak büyü seviyesine bağlı ölçekli bonus XP verir (`level * 2` ile `level * 5` XP arası).
- **Antik Kalıntı:** Mevcut toplam deneyim havuzunun %1'ine eşit devasa bir ödül verir; 500 XP ile sert sınırlıdır (`Math.min(floor(totalXp * 0.01), 500)`).

### Anomali Balıkçısı

**Maks. Seviye:** I  
**Uygulanabilir Eşyalar:** Oltalar (standart büyü masasında bulunabilir)

Anomali Balıkçısı büyüsü balık tutarken standart hazineler yerine moda özel eserler yakalama şansı verir:
- **Yaşam Şişeleri:** Yalnızca 1–2 dayanıklılık puanı kalmış hasarlı halde bulunur (`DataComponents.DAMAGE` aracılığıyla).
- **Dinamik XP Şişeleri:** 5 ile 40 puan arasında rastgele deneyimle önceden doldurulmuş olarak gelir (`stored_xp` bileşeni aracılığıyla).
- **Kalkan Çekirdekleri**

Bu özellik, geç oyunda savaşa veya keşfe girmeden bu kritik hayatta kalma eşyaları için yenilenebilir bir kaynak sağlar.

---

## Makara ve Gerginlik Balıkçılığı

![Balıkçılık Mini Oyunu: Dairesel Makara ve Misina Gerginliği](https://raw.githubusercontent.com/Heysh1n/life-xp/main/.github/media/fishing_minigame.gif)

Vuran şamandırayı çekerken (veya `autoStartOnBite` etkinse balık vurduğunda otomatik olarak) oyun dünyasını duraklatmadan doğrudan ekran üzerinde canlı **`FishingScreen`** açılır. **`ESC`** tuşuna basmak avı iptal eder ve balığı serbest bırakır.

### Temel Kontroller ve Mekanikler

1. **Dikey Derinlik ve Yakalama Bölgesi Çubuğu (Sol):**
   - Balık işareti, av kademesine ve `difficultyScale` çarpanına bağlı bir hızla yukarı-aşağı hareket eder.
   - Yakalama bölgesini yükseltmek için **`Space` basılı tut**, indirmek için **`Space` bırak**.
   - Balığı yakalama bölgesi içinde tutmak makaranın dış ilerleme yayını (`%0` → `%100`) doldurur; dışarı kaçması ilerlemeyi yavaşça düşürür.
   - Yakalama bölgesinin yüksekliği XP seviyenle doğrusal olarak büyür (`catchZoneStart` Seviye 0'da `0.24` → `catchZoneMid` %50'de `0.30` → `catchZoneEnd` `maxLevel`'da `0.38`).
2. **Misina Gerginlik Göstergesi (Orta-Sol):**
   - **`Space`** basılı tutmak gerginliği artırır (yeşil → sarı → kırmızı); bırakmak gerginliği düşürür.
   - **`%100`** gerginliğe ulaşmak misinayı koparır (`FAIL`). **`%90+`** seviyesine çıkmak **Mükemmel** bonusunu bozar.
3. **Dairesel Makara ve `Space` Tasmaları (Sağ):**
   - Dönen makara kadranı dış çemberinde genel yakalama ilerlemeni gösterir.
   - Balık periyodik olarak **hamle yapar** — gerginlik daha hızlı yükselir, makara ibresi hızlanır ve kadran üzerinde parlayan altın bir yay belirir.
   - İbre altın yayı geçerken **`Space` tuşuna tek dokunuş** yaparak **Tasma** indir: **`+%14` ilerleme** verir, **`-%30` gerginlik** boşaltır, hamleyi durdurur ve tasma başına **`+2` bonus XP** kazandırır (en fazla 5 tasma).
   - Hamle sırasında altın yayın dışında `Space`'e basmak **`+%15` gerginlik** ekler ve **Mükemmel** derecesini bozar.

### Av Kademeleri

Ganimet vanilya balıkçılık tablolarından önceden belirlenir (*Deniz Şansı*, *Ayartma*, Açık Su ve ***Anomali Balıkçısı*** korunur) ve dört kademeye ayrılır (`FishingCatchTier`):

| Kademe | Yapılandırma Anahtarı | Balık Hızı | Gerginlik Hızı | Süre Sınırı |
|--------|-----------------------|:----------:|:--------------:|:-----------:|
| **Çöp** | `junk` | `0.55×` | `0.70×` | `18s` |
| **Normal Balık** | `common_fish` | `0.85×` | `0.90×` | `22s` |
| **Hazine** | `treasure` | `1.15×` | `1.15×` | `26s` |
| **Nadir Av** | `rare` | `1.45×` | `1.35×` | `30s` |

> **İpucu:** Çöp avlarını `FishingScreen` açmadan vanilya gibi anında almak için Balıkçılık ayar sekmesinde `skipJunk` seçeneğini etkinleştirin.

### Sonuçlar, XP Bahisleri ve Anomali Balıkçısı

- **Başarı:** Önceden belirlenen av + `baseCatchXp` (varsayılan `6`) + başarılı her tasma için `+2` XP (en fazla `+10` XP) verir.
- **Mükemmel** *(kaçırılan tasma yok ve gerginlik `%90` altında kaldı)*: `perfectBonusXp` (varsayılan `+20` XP) ekler ve `perfectBonusDropChance` (`%85`) olasılıkla ekstra bir `FISHING_TREASURE` ganimeti döndürür. ***Anomali Balıkçısı*** büyüsüyle bu ekstra hazine zarından **Yaşam Şişesi**, **Dinamik XP Şişesi** ve **Kalkan Çekirdeği** de düşebilir.
- **Başarısız** *(misina `%100` gerginlikte koparsa veya süre dolarsa)*: Balık kaçar ve `xpLossOnFail` XP düşülür (varsayılan `10`, asla `0`'ın altına inmez).
- **Sunucu Koruması:** `FishingScreen` açıkken `FishingHookMixin` şamandırayı yerinde sabitler, böylece su akıntıları oturumu bozmaz. Sunucu oturum süresini, su yakınlığını (`waterLostGraceTicks`, varsayılan `20`), olta/hotbar yuvasını doğrular, hasarda ekstra XP cezası olmadan iptal eder (`abortOnDamage`) ve modu olmayan istemcilerde vanilya balıkçılığa döner.

---

## Görsel Tehlike (Dinamik Tehdit Sistemi)

Düşük deneyim seviyelerinin tehlikesini vurgulamak için mod, hazır ayarının seviye sınırına göre mevcut XP'ne tepki veren dinamik bir görsel tehdit sistemi içerir.

- **Dinamik HUD Vinyeti:** Deneyimin seviye sınırının %50'sinin altına düştüğünde ekran kenarlarından koyu bir vinyet yavaşça yaklaşır ve XP kaybettikçe yoğunlaşır.
- **Kül Parçacıkları:** Deneyimin kritik seviyelere (sınırın %10'unun altına) indiğinde etrafında her tick'te %30 olasılıkla `ParticleTypes.ASH` parçacıkları dönmeye başlar ve baskıcı bir atmosfer oluşturur.
- **Ölüm Ekranı Koruması:** Karakterin aktif olarak ölüyorsa (`isDeadOrDying()`), ölüm ekranının ve yeniden doğuş arayüzünün kapanmaması için hem vinyet hem de kül parçacıkları otomatik olarak duraklatılır.

