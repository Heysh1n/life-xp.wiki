🌐 **Dil:** [English](Mechanics-&-Combat) | [Русский](Mechanics-&-Combat-ru) | [Türkçe](Mechanics-&-Combat-tr) · [← Wiki Ana Sayfa](Home-tr)

# ⚔ Mekanikler ve Savaş

Bu sayfa LIFE-XP Challenge'ın temel oynanış sistemlerini ele alır: deneyiminin niteliklerini nasıl yönlendirdiğini, XP Kalkanı iksirinin seni nasıl koruduğunu, Seri Cinayetlerin ödülleri nasıl katladığını, Ritim Balıkçılığının nasıl çalıştığını ve HUD'un tüm bunları nasıl gösterdiğini inceler.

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

## Ritim Balıkçılığı Mini Oyunları

Vuran şamandırayı çekerken (veya `autoStartOnBite` etkinse balık vurduğunda otomatik olarak) oyun dünyasını duraklatmadan doğrudan ekran üzerinde canlı ve **sunucu yetkili bir ritim mini oyunu** başlar.

### Oyun Modları

| Mod | ID | Varsayılan Pay | Kontroller | Öne Çıkanlar |
|-----|----|:--------------:|------------|--------------|
| **Piyano (Piano)** | `piano` | **%65** *(Aktif)* | `D`, `F`, `J`, `K` *(değiştirilebilir, 2–6 şerit)* | Parlayan vuruş çizgisine doğru inen klasik düşen nota küreleri. |
| **osu! Circles** | `osu_circles` | **%35** *(Aktif)* | İmleç üzerine getirme + `Sol`/`Sağ Tık`, `Z`/`X` veya isteğe bağlı `D`/`F` | Daralan yaklaşma halkaları, kombo numaralandırması, takip noktaları ve pencere içi imleç sınırlamasına sahip deterministik Vuruş Çemberleri. |
| **Düello Dansı (Dance Duel)** | `duel` | **%0** *(Varsayılan kapalı)* | Yön tuşları *(değiştirilebilir)* | Yarı saydam kenar parıltı bantları, klasik merkez halkaları (`legacyRings = true`), renk körü modu ve görsel gecikme kalibrasyonu içeren isteğe bağlı 4 yönlü savuşturma ve aldatmaca modu. |

### Dinamik Mod Dağılım Çapaları (0–100%)

Mod seçilme olasılıkları, doğrudan **Ritim Balıkçılığı** sekmesinde **tek bir `0–100%` ölçeğindeki dinamik bölünme çapaları** kullanılarak yapılandırılır (hem küresel ayarlar hem de **Çöp**, **Normal Balık**, **Hazine** ve **Nadir Av** kademeleri için isteğe bağlı geçersiz kılmalar):

- **Ek mod etkin değil (`!osu && !duel`):** Çapa kaydırıcısı gösterilmez (`%100 Piyano`).
- **1 ek mod etkin (`osu! Circles` veya `Düello Dansı`):** **1 bölünme çapası** gösterilir (`0–100%`, adım `5`; varsayılan `%65 Piyano / %35 osu!`). Çapayı `%0` yapmak Piyano'ya düşmeden ek modu garanti eder.
- **Her iki ek mod etkin (`osu && duel`):** **2 bağlantılı çapa** gösterilir (`0 <= split1 <= split2 <= 100`):
  - `Piyano = split1`
  - `osu! Circles = split2 - split1`
  - `Düello Dansı = 100 - split2`
  - `split1`'i `split2`'nin ötesine sürüklemek `split2`'yi otomatik yukarı iter; `split2`, `split1`'in altına düşemez.

**Modlar: osu! ve Düello** sekmesinde `osu.enabled` veya `duel.enabled` açılıp kapatıldığında ayarlar anında kaydedilir ve YACL ekranı yerinde yeniden kurulur; böylece çapalar menüyü kapatmadan fiziksel olarak belirir veya kaybolur.

### Av Kademeleri, Pencereler ve Ödüller

- **Başlangıç Geri Sayımı ve Otomatik Başlatma:** Yapılandırılabilir geri sayım (`3 → 2 → 1 → BAŞLA!`, varsayılan `3s`) çekiş anındaki kazara ıskaları önler; `autoStartOnBite` isteğe bağlı olarak balık vurduğu anda mini oyunu tetikler.
- **Çöp Varsayılan Olarak Atlanır:** **Çöp** kademesinde mini oyun varsayılan olarak kapalıdır — önceden belirlenen çöp ganimeti, tablolar yeniden döndürülmeden vanilya gibi anında verilir.
- **XP Ölçekli İsabet Pencereleri ve Bahisler:** İsabet pencereleri oyuncu XP seviyesine göre enterpole edilir (varsayılan Seviye 0: **±50 ms Mükemmel** / **±110 ms İyi**). Kombolar av XP'sini **2.0×**'e kadar ölçekler, kaçırılan notalar XP düşer (asla 0'ın altına inmez) ve **Mükemmel** bitirişler bonus XP ile yükseltilmiş hazine düşme şansı kazandırır.
- **Ortam Tınıları ve Hile Koruması:** Nota Bloğu tınıları balıkçılık ortamına uyar (`ocean` → `bell`, `river` → `harp`, `swamp` → `bass`, `warm_water` → `flute`, `cave` → `chime`). Sunucu vanilya ganimetini önceden belirler, şamandırayı yumuşak su toleransıyla sabitler, toplu girdileri oturum tohumuna göre deterministik olarak doğrular, hasar alındığında temiz biçimde iptal eder (`abortOnDamage`) ve modu olmayan istemciler için vanilya balıkçılığa geri döner.

---

## Görsel Tehlike (Dinamik Tehdit Sistemi)

Düşük deneyim seviyelerinin tehlikesini vurgulamak için mod, hazır ayarının seviye sınırına göre mevcut XP'ne tepki veren dinamik bir görsel tehdit sistemi içerir.

- **Dinamik HUD Vinyeti:** Deneyimin seviye sınırının %50'sinin altına düştüğünde ekran kenarlarından koyu bir vinyet yavaşça yaklaşır ve XP kaybettikçe yoğunlaşır.
- **Kül Parçacıkları:** Deneyimin kritik seviyelere (sınırın %10'unun altına) indiğinde etrafında her tick'te %30 olasılıkla `ParticleTypes.ASH` parçacıkları dönmeye başlar ve baskıcı bir atmosfer oluşturur.
- **Ölüm Ekranı Koruması:** Karakterin aktif olarak ölüyorsa (`isDeadOrDying()`), ölüm ekranının ve yeniden doğuş arayüzünün kapanmaması için hem vinyet hem de kül parçacıkları otomatik olarak duraklatılır.

