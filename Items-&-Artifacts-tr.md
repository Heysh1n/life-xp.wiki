🌐 **Dil:** [English](Items-&-Artifacts) | [Русский](Items-&-Artifacts-ru) | [Türkçe](Items-&-Artifacts-tr) · [← Wiki Ana Sayfa](Home-tr)

# 🧪 Eşyalar ve Eserler

LIFE-XP Challenge, deneyim sistemiyle etkileşime giren üç özel eşya ekler. Tüm eşyalar vanilya malzemeleri ve modun kendi materyalleri kullanılarak üretilebilir.

---

## Kalkan Çekirdeği

**Kalkan Çekirdeği** (`shield_core`), yalnızca XP Kalkanı iksirlerini demlemek için kullanılan bir üretim malzemesidir. Tek başına bir işlevi yoktur — tek amacı simya reaktifi olarak hizmet etmektir.

### Üretim Tarifi

Kalkan Çekirdeği standart bir Çalışma Masasında üretilir:

![Kalkan Çekirdeği Tarifi](https://raw.githubusercontent.com/Heysh1n/life-xp/main/.github/media/shield_core.png)

**Çıktı:** 1× Kalkan Çekirdeği

### İksir Demleme Kullanımı

Kalkan Çekirdeği, bir İksir Standının **malzeme yuvasına** **Tuhaf İksir** (Awkward Potion) ile birlikte yerleştirilerek temel XP Kalkanı İksiri (Seviye I) üretilir. Ardından iksir yükseltilebilir:

```text
Tuhaf İksir + Kalkan Çekirdeği  →  XP Kalkanı İksiri I      (3:00, %25 emilim)
         + Kızıltaş Tozu        →  Uzun İksir I             (8:00, %25 emilim)
         + Işıktaşı Tozu        →  Güçlü İksir II           (1:30, %50 emilim)
         + Nether Yıldızı       →  Ultra İksir III          (1:00, %75 emilim)
```

Her kademe ayrıca Patlayıcı (+ Barut) ve Kalıcı (+ Ejderha Nefesi) varyantlarını destekler.

> **İpucu:** JEI/EMI içinde Kalkan Çekirdeğini seçip bilgi sayfasını açarak tüm koruma kademeleri ve demleme yollarının eksiksiz dökümünü görebilirsiniz.

Tam emilim mekanikleri için [Mekanikler ve Savaş — XP Kalkanı Simyası](Mechanics-&-Combat-tr#xp-kalkanı-simyası) bölümüne bakın.

---

## Yaşam Şişesi

**Yaşam Şişesi** (`life_bottle`), End Boşluğuna düşme durumları dahil **ölüm anında tüm envanterinizi koruyan** tekrar kullanılabilir bir eşyadır.

### Üretim Tarifi

![Yaşam Şişesi Tarifi](https://raw.githubusercontent.com/Heysh1n/life-xp/main/.github/media/life_bottle.png)

### Nasıl Çalışır?

**Ölüm Anında:**

1. Mod, kalan dayanıklılığa sahip bir Yaşam Şişesi bulmak için oyuncunun envanterini (ana el, hızlı çubuk, ana envanter, zırh yuvaları ve sol el) tarar.
2. Bulunursa tüm envanter içeriği (41 yuvanın tamamı) şişenin veri bileşenlerine serileştirilir.
3. Şişe ya:
   - Ölüm konumuna bir eşya varlığı olarak düşürülür (standart ölümler), ya da
   - Bellekte önbelleğe alınır ve yeniden doğuşta iade edilir (Boşluk ölümleri — Y = −64 altı).
4. Vanilya envanter düşürmesi **iptal edilir** — eşyalar yere saçılmaz.

**Yeniden Doğuş / Kurtarma Anında:**

1. Dolu Yaşam Şişesini elinizde tutun.
2. Açmak için **Shift + Sağ Tık** yapın.
3. Kaydedilen tüm eşyalar **orijinal envanter yuvalarına** geri yüklenir (zırh zırh yuvalarına, sol el eşyası sol ele vb.).

### Teknik Özellikler

| Özellik | Değer |
|---------|-------|
| Maks. Yığın Boyutu | 1 |
| Dayanıklılık | 3 kullanım |
| Boşluk Koruması | ✅ Evet (bellekte önbellekli) |
| Kaydedilen Envanter Yuvası | 41 (tüm oyuncu envanteri) |
| Büyülenebilir | Hayır |

### İpucu Metni (Tooltip)

- **Varsayılan görünüm:** Yalnızca eşya adı
- **Shift'e basılı tutulduğunda:** Kullanım talimatlarını gösterir — «Ölümde envanteri kaydeder. Shift + Sağ Tık: eşyaları geri kuşan»
- **Dayanıklılık Göstergesi (v1.6.1+):** Vanilya dayanıklılık çubuğu gizlenmiştir. Bunun yerine kalan kullanımları yeşil (3), sarı (2) veya kırmızı (1) renkte gösteren dinamik bir metin göstergesi (Trafik Işığı sistemi) bulunur.

---

## Dinamik XP Şişesi

**Dinamik XP Şişesi** (`dynamic_xp_bottle`), taşınabilir bir XP depolama aracıdır. Oyuncuların deneyim puanlarını eşya biçiminde güvenle saklayarak ölüm cezalarından korumasına olanak tanır.

### Kullanım

![Dinamik XP Şişesi](https://raw.githubusercontent.com/Heysh1n/life-xp/main/.github/media/dynamic_xp_bottle.gif)

**XP Depolama (Shift + Sağ Tık — basılı tutun):**

1. Dinamik XP Şişesini elinizde tutun ve **Shift + Sağ Tık**'a basılı tutun.
2. Eşya bir «içme» kullanım animasyonuna girer.
3. Basılı tutulduğu sürece XP seviyeleri oyuncudan şişeye kademeli olarak aktarılır.
4. Her aktarım tick'inde **%10 vergi** uygulanır — depolanan her 10 XP puanı için 1 puan kaybedilir.
5. Şişenin dahili `stored_xp` sayacı artar; durmak için tuşu bırakın.

**XP Geri Alma (Sağ Tık — anında):**

1. Eğilmeden Sağ Tık yapın.
2. Depolanan tüm XP **kayıpsız** olarak **anında** oyuncuya geri döner.
3. Şişe tüketilir ve yerine **boş bir Cam Şişe** gelir.

### Teknik Özellikler

| Özellik | Değer |
|---------|-------|
| Maks. Yığın Boyutu | 1 |
| Depolama Vergisi | %10 (yalnızca yatırırken) |
| Geri Alma Kaybı | %0 (anında, tam iade) |
| Görsel Geri Bildirim | XP arttıkça sıvı rengi zümrüt yeşilinden koyu turkuaza döner |

### İpucu Metni (Tooltip)

- **Varsayılan görünüm:** Yalnızca eşya adı
- **Shift'e basılı tutulduğunda:** Talimatları gösterir — «Shift + Sağ Tık: XP depola (%10 vergi). Sağ Tık: XP al»

> **Strateji İpucu:** Tehlikeli bölgelere (End, Nether kaleleri, Warden karşılaşmaları) girmeden önce fazla XP'yi bir Dinamik XP Şişesinde saklayın. Ölseniz bile şişelenmiş XP envanterinizde güvende kalır (bir Yaşam Şişesiyle birlikte taşınırsa çifte koruma sağlar). %10 vergi, %50–100 ölüm cezasına kıyasla çok küçük bir bedeldir.

---

## Eşya Özeti

| Eşya | Elde Etme Türü | Temel Kullanım |
|------|----------------|----------------|
| Kalkan Çekirdeği | Çalışma Masası (şekilli) | XP Kalkanı iksirleri için demleme malzemesi |
| Yaşam Şişesi | Çalışma Masası / Anomali Balıkçısı | Ölümde envanter koruması + Boşluk güvenliği |
| Dinamik XP Şişesi | Çalışma Masası / Anomali Balıkçısı | %10 yatırma vergili taşınabilir XP deposu |

