🌐 **Dil:** [English](Home) | [Русский](Home-ru) | [Türkçe](Home-tr) · [← Depo](https://github.com/Heysh1n/life-xp/blob/main/README.tr.md)

# 🌟 LIFE-XP Challenge — Wiki

> **Sürüm:** 1.6.5  
> **Minecraft:** 1.21.1, 1.21.4, 26.1, 26.2, 26.3  
> **Platformlar:** Fabric ve NeoForge (Architectury + Stonecutter)  
> **Java:** 21+ (`1.21.x`) / 25+ (`26.x`)  
> **Bağımlılıklar:** Architectury API, YetAnotherConfigLib (YACL) v3  
> **İsteğe Bağlı:** Mod Menu (Fabric), JEI (oyun içi tarif görüntüleyici)  
> **Depo:** [Heysh1n/life-xp](https://github.com/Heysh1n/life-xp)

---

## Genel Bakış

**LIFE-XP Challenge**, deneyim seviyenin karakterinin fiziksel yeteneklerini doğrudan belirlediği zorlu bir ilerleme modudur. Sağlık, saldırı hasarı, saldırı hızı, etkileşim mesafesi, kazma hızı ve diğer 10 vanilya niteliği XP seviyenle sürekli olarak ölçeklenir — zayıf başlayıp yarı-tanrı seviyesine ulaşırsın.

Standart Minecraft'ta deneyim yalnızca büyü basmak için harcanan geçici bir para birimidir. LIFE-XP onu **yaşam gücüne** dönüştürür: seviyelerini kaybedersen gücünü de kaybedersin. Mod, yapılandırılabilir bir seviye sınırı (varsayılan 1000), dinamik tehlike atmosferi, akıllı ölüm cezaları ve koruyucu iksirler için eksiksiz bir simya sistemi sunar.

### 1.6.5 Sürümündeki Yenilikler

1.6.5 sürümü, eski balıkçılık modlarının yerine sadeleştirilmiş **Makara ve Gerginlik Balıkçılığı** mini oyununu getirir, balıkçılık ayarlarını tek bir YACL **Balıkçılık** sekmesinde toplar ve **Dünyaya Bağlı Hazır Ayarlar**, **Çift Anahtarlı Kimlik Eşleme (Dual-Key)** ile tam **Minecraft 1.21.1–26.3** uyumluluğunu korur.

| Alan | Değişiklik |
|------|------------|
| 🎣 **Makara ve Gerginlik Balıkçılığı** | Dikey derinlik/yakalama bölgesi çubuğu, misina gerginlik göstergesi (`%100`'de kopar) ve balık hamlelerinde `Space` tasma çemberli dairesel makara içeren duraklatmasız `FishingScreen`. Yakalama bölgesi XP seviyesiyle genişler; **Mükemmel** avlar bonus XP ve `%85` olasılıkla ekstra `FISHING_TREASURE` drobu kazandırır. |
| ⚙️ **Sadeleştirilmiş Balıkçılık Ayarları** | Tüm balıkçılık seçenekleri tek bir YACL v3 **Balıkçılık** sekmesinde (`ConfigFishingTab` / `FishingConfig`): açma/kapama, `autoStartOnBite`, `skipJunk`, `difficultyScale`, XP ölçekli yakalama bölgesi ve XP/ganimet ödülleri. |
| 🎚️ **Dünyaya Bağlı Hazır Ayarlar ve Tek Oyunculu Arayüzü** | Hazır ayarlar dünya bazında `LifeXpGlobalData` içinde saklanır ve sunucu başlangıcında otomatik olarak yeniden uygulanır. Tek oyunculu/LAN ev sahipleri `Vanilla+` öneren sade `SingleplayerPresetScreen` ekranını görür; adanmış sunucularda seçim `PresetManager` üzerinden OP seviye 2 ile sınırlıdır. |
| 🔗 **Çift Anahtarlı Kimlik Eşleme** | Oyuncu ilerlemesi aynı anda **UUID** ve küçük harfli **kullanıcı adı** ile indekslenir; böylece hibrit/çevrimdışı sunucularda (örn. Ely.by) ve resmi kullanıcı adı değişikliklerinde ilerleme asla kaybolmaz. |

### 1.6.1 Sürümündeki Yenilikler

1.6.1 sürümü tam Minecraft 26.2 uyumluluğu, arayüz iyileştirmeleri ve sunucu geneli ilerleme duyurularını getirdi.

| Alan | Değişiklik |
|------|------------|
| ✨ **Minecraft 26.2 Desteği** | 26.2 sürümü ve en yeni Java 25 ekosistemiyle tam uyumluluk; veri odaklı eşya tanımlamalarının tam kullanımı. |
| 🎮 **Etkileşimli Durum Komutu** | `/lifexp status` artık tamamen sayfalı ve etkileşimli! Tıklanabilir oklarla sayfalar arasında gezin, yerelleştirilmiş nitelik adlarını görün ve ayrıntılı ölçekleme bilgisi için üzerine gelin. |
| 🏆 **Yenilenen Dönüm Noktaları** | Seviye sınırının %10, %50 ve %100'üne ulaşmak tüm sunucuya renk geçişli duyurular yayınlar ve istemcide özel zafer sesleri çalar. |
| 🔮 **Veri Odaklı Büyüler** | İki özel büyü eklendi: **XP Hasatçısı** (ekinlerden/madenlerden bonus XP) ve **Anomali Balıkçısı** (Yaşam Şişesi ve Dinamik XP Şişesi avlama). |
| 🪟 **Arayüz İyileştirmeleri** | Yaşam Şişesindeki vanilya dayanıklılık çubuğu kaldırıldı; yerine Shift ile üzerine gelindiğinde görünen metin tabanlı Trafik Işığı (Yeşil/Sarı/Kırmızı) göstergesi eklendi. |
| 🏅 **Liderlik Tablosu Renkleri** | `/lifexp top` rekabetçi okunabilirlik için ilk 3 oyuncuyu (Altın / Gümüş / Bronz veya Kırmızı) görsel olarak ayırır. |

### Temel Özellikler (1.5.0+)

| Alan | Değişiklik |
|------|------------|
| ⚡ **O(1) Matematik Motoru** | Tüm nitelik hesaplamaları kapalı form parçalı doğrusal enterpolasyon kullanır. Döngü yok, gecikme yok — 50.000+ seviyede bile. |
| 🧪 **XP Kalkanı Simyası** | Pasif enerji kalkanı yerini **demlenebilir iksir** sistemine bıraktı. Yeni Kalkan Çekirdeği malzemesiyle üç kademe hasar emilimi (%25 / %50 / %75). |
| 🟢 **Clumps XP Optimizasyonu** | Canavar XP dropları tek bir kürede toplanır. Yakındaki küreler her 5 tick'te bir 2 blok yarıçap içinde birleşerek canavar çiftliklerindeki varlık sayısını büyük ölçüde azaltır. |
| 🎴 **Origins Tarzı Hazır Ayar Seçimi** | İlk girişte grafik kart karuseli üzerinden bir zorluk hazır ayarı seçilmelidir. Seçim dünya/oyuncu verilerine kilitlenir. |
| 🔮 **Grafiksel HUD** | Metin kaplaması yerini açlık çubuğunun üzerinde 10 deneyim küresi simgesine ve dinamik renk kodlu seviye numarasına bıraktı. |
| 📖 **JEI / EMI Entegrasyonu** | Tüm özel iksir demleme tarifleri ve eşya bilgi sayfaları için tam tarif tarayıcı desteği. |

---

## Kurulum

### Gereksinimler

* **Minecraft:** `1.21.1`, `1.21.4`, `26.1`, `26.2`, `26.3`
* **Java:** `21+` (`1.21.1` / `1.21.4`) · `25+` (`26.1`–`26.3`)
* **Sürüm Düzeni ve Adlandırma:** `releases/<minecraft_version>/<platform>/` → `LifeXPChallenge-<mod_version>-<platform>-<minecraft_version>.jar`

### Fabric

1. Hedef Minecraft sürümünüzle eşleşen [Fabric Loader](https://fabricmc.net/use/installer/)'ı kurun.
2. [Fabric API](https://modrinth.com/mod/fabric-api), [Architectury API (Fabric)](https://modrinth.com/mod/architectury-api) ve [YACL v3 (Fabric)](https://modrinth.com/mod/yacl) modlarını indirin.
3. Tüm bağımlılık JAR'larını ve LIFE-XP Fabric JAR dosyasını `.minecraft/mods/` klasörüne bırakın.
4. *(İsteğe bağlı)* [Mod Menu](https://modrinth.com/mod/modmenu), [JEI](https://modrinth.com/mod/jei) veya [EMI](https://modrinth.com/mod/emi) kurun.

### NeoForge

1. Hedef Minecraft sürümünüzle eşleşen [NeoForge](https://neoforged.net/)'u kurun.
2. [Architectury API (NeoForge)](https://modrinth.com/mod/architectury-api) ve [YACL v3 (NeoForge)](https://modrinth.com/mod/yacl) modlarını indirin.
3. Tüm bağımlılık JAR'larını ve LIFE-XP NeoForge JAR dosyasını `.minecraft/mods/` klasörüne bırakın.
4. *(İsteğe bağlı)* Oyun içi tarifleri görmek için [JEI](https://modrinth.com/mod/jei) veya [EMI](https://modrinth.com/mod/emi) kurun.

### Adanmış Sunucular

LIFE-XP tamamen sunucu yetkilidir. Tüm nitelik ölçekleme, ölüm vergisi ve kalkan hesaplamaları sunucu tarafında çalışır. İstemciler moda HUD çizimi, hazır ayar seçim ekranı ve balıkçılık mini oyunu arayüzü için ihtiyaç duyar. Ağ protokolünün çalışması için mod **her iki tarafta da gereklidir**.

---

## Wiki Gezintisi

| Sayfa | Açıklama |
|-------|----------|
| **[Vitrin ve Galeri](Showcase-&-Gallery-tr)** | Oynanış GIF'leri ve arayüz ekran görüntülerinin tam galerisi (Makara ve Gerginlik Balıkçılığı, XP Hasatçısı, Savaş Ölçeklemesi, Hazır Ayarlar ve YACL). |
| **[Mekanikler ve Savaş](Mechanics-&-Combat-tr)** | Nitelik ölçekleme matematiği, Makara ve Gerginlik Balıkçılığı, XP Kalkanı simyası, Seri Cinayet, Akıllı Ölüm Vergisi ve HUD sistemi. |
| **[Eşyalar ve Eserler](Items-&-Artifacts-tr)** | Kalkan Çekirdeği, Yaşam Şişesi, Dinamik XP Şişesi — tarifler, kullanım ve mekanikler. |
| **[Yapılandırma ve Hazır Ayarlar](Configuration-&-Presets-tr)** | Hazır ayar sistemi, ilk giriş arayüzü, YACL ayarları ve tam hazır ayar karşılaştırma tablosu. |
| **[Geliştirici İç Mimarisi](Developer-Internals-tr)** | Architectury çoklu yükleyici mimarisi, mixin hattı, ağ protokolü ve nitelik yaşam döngüsü. |

---

## Hızlı Başvuru

### Desteklenen Nitelikler (toplam 15)

Tüm nitelikler `0` → `maxLevel / 2` → `maxLevel` aralığında `startValue` → `midValue` → `endValue` arasında 3 düğümlü parçalı doğrusal enterpolasyonla ölçeklenir.

| Nitelik | Vanilya Varsayılanı | Core Hazır Ayarı (Svy 0 → Maks) |
|---------|---------------------|---------------------------------|
| Maksimum Sağlık | 20.0 | 1.0 → 12.0 → 32.0 HP |
| Hareket Hızı | 0.1 | 0.08 → 0.10 → 0.12 |
| Saldırı Hasarı | 1.0 | 1.0 → 2.5 → 5.0 |
| Saldırı Hızı | 4.0 | 3.5 → 4.0 → 5.5 |
| Zırh Dayanıklılığı | 0.0 | 0.0 → 3.0 → 6.0 |
| Geri İtme Direnci | 0.0 | 0.0 → 0.2 → 0.5 |
| Blok Etkileşim Mesafesi | 4.5 | 4.5 → 5.0 → 6.0 |
| Varlık Etkileşim Mesafesi | 3.0 | 3.0 → 3.5 → 4.5 |
| Blok Kırma Hızı | 1.0 | 0.9 → 1.1 → 1.4 |
| Gizlenme Hızı | 0.3 | 0.3 → 0.35 → 0.45 |
| Su Altı Kazma Hızı | 0.2 | 0.2 → 0.7 → 2.2 |
| Alan Hasarı Oranı | 0.0 | 0.0 → 0.15 → 0.4 |
| Güvenli Düşme Mesafesi | 3.0 | 3.0 → 4.0 → 6.0 |
| Oksijen Bonusu | 0.0 | 2.0 → 0.0 → −1.0 |
| Yanma Süresi | 1.0 | 0.5 → 1.0 → 2.5 |

### Dönüm Noktası Başarımları

Dönüm noktaları yapılandırılan seviye sınırına göre yüzdelik ilerlemeye göre verilir:

| Dönüm Noktası | Tetikleyici | Başarım Kimliği |
|---------------|-------------|-----------------|
| 🥉 Büyüklüğe İlk Adımlar | Maks. seviyenin %10'u | `life_xp_challenge:main/milestone_10` |
| 🥈 Kusursuzluğun Yarısı | Maks. seviyenin %50'si | `life_xp_challenge:main/milestone_50` |
| 🥇 Mutlak Güç | Maks. seviyenin %100'ü | `life_xp_challenge:main/milestone_100` |

---

## Yerelleştirme

LIFE-XP üç dil için tam çeviriyle gelir:

| Dil | Dosya |
|-----|-------|
| English | `en_us.json` |
| Russian (Русский) | `ru_ru.json` |
| Turkish (Türkçe) | `tr_tr.json` |

---

## SSS

**S: Bu mod istemci taraflı mı yoksa sunucu taraflı mı?**  
C: Her ikisi de. Modun sunucuda (tüm oyun mantığı için) ve istemcide (HUD, hazır ayar ekranı ve YACL ayar arayüzü için) kurulu olması gerekir.

**S: Diğer modlarla uyumlu mu?**  
C: Evet. LIFE-XP standart vanilya nitelik değiştiricileri ve Mixin enjeksiyonları kullanır. Çoğu içerik moduyla uyumludur; JEI ve EMI yerleşik olarak desteklenir.

**S: İlk seçimden sonra hazır ayarları değiştirebilir miyim?**  
C: Yalnızca sunucu operatörü yapılandırmada `lockPresetAfterSelection` değerini `false` yaptıysa. Varsayılan olarak hazır ayar seçimi dünya/oyuncu başına kilitlenir.

**S: Aşırı yüksek seviyeler gecikmeye (lag) yol açar mı?**  
C: Hayır. 1.6.1 itibarıyla tüm XP matematiği $O(1)$ kapalı form formülleri kullanır (XP'den seviye için ters kuadratik kökler, seviyeden XP için parçalı polinomlar). Nitelik önbelleği yalnızca `experienceLevel` gerçekten değiştiğinde yeniden hesaplanır; `experienceProgress` güncellemeleri tamamen yok sayılır.

---

## Katkıda Bulunma

1. [Depoyu](https://github.com/Heysh1n/life-xp) çatallayın (fork).
2. `main` dalından bir özellik dalı (feature branch) oluşturun.
3. Değişikliklerinizin desteklenen hedeflerde derlendiğinden emin olun: `./gradlew build` (veya aktif sürüm için `./gradlew -PsingleBuild=true build`).
4. Değişikliklerinizi açıkça anlatan bir Pull Request açın.

