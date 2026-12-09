# Özet Analiz Raporu — DNA GC Oranı ve Hamming Benzerliği

- **Ders:** Biyolojide Yapay Zeka (Vize Ödevi)
- **Öğrenci Adı Soyadı:** Sude Birsen SAMANCI
- **Öğrenci Numarası:** 03200321030
- **Deney Parametreleri:** $N = 10$ rastgele DNA dizisi, Uzunluk $L = 50\text{ bp}$, Rastgele Tohum `Seed = 2026`
- **Veri Kaynakları:** [`dna_dizileri_gc.csv`](../data/dna_dizileri_gc.csv) | [`hamming_benzerlik_matrisi.csv`](../data/hamming_benzerlik_matrisi.csv) | [`hamming_uzaklik_matrisi.csv`](../data/hamming_uzaklik_matrisi.csv)

---

## 1. Yönetici Özeti

Bu raporda, dört nükleotidden ($\Sigma = \{A, T, G, C\}$) eşit olasılıkla ($p = 0.25$) üretilen **10 adet 50 baz çiftlik (bp)** rastgele DNA dizisinin bileşim analizi ve ikili benzerlik karşılaştırması özetlenmiştir.

| Gösterge | Elde Edilen Sonuç | Teorik Beklenti / Not |
| :--- | :---: | :--- |
| **Toplam İncelenen Baz** | `500 bp` | $10 \text{ dizi} \times 50 \text{ bp}$ |
| **Ortalama GC Oranı ($\mu_{\text{GC}}$)** | `%47.60` | Teorik: `%50.00` ($238 / 500$ G+C bazı) |
| **GC Oranı Standart Sapması ($\sigma_{\text{GC}}$)** | `±%7.26` | En yüksek: `DNA-02` (`%60.0`), En düşük: `DNA-08` (`%38.0`) |
| **Ortalama Hamming Benzerliği ($\bar{S}_H$)** | `%24.89` | Teorik: `%25.00` (45 benzersiz ikili karşılaştırma) |
| **En Benzer Çift** | `DNA-02` ↔ `DNA-10` | Benzerlik: `%38.0` ($d_H = 31$, $19/50$ baz eşleşmesi) |
| **En Uzak Çiftler** | `DNA-01 & DNA-06`, `DNA-02 & DNA-08`, `DNA-03 & DNA-08` | Benzerlik: `%14.0` ($d_H = 43$, $7/50$ baz eşleşmesi) |

---

## 2. Görsel Çıktılar

### 2.1. DNA Dizilerinin GC (%) Oranları

![GC Oranları Grafiği](gc_oranlari_grafik.png)

- `DNA-02` (`%60.0`), `DNA-05` (`%56.0`), `DNA-06` (`%56.0`), `DNA-07` (`%50.0`) ve `DNA-09` (`%48.0`) dizileri örneklem ortalamasının (`%47.60`) üzerinde GC oranına sahiptir.
- `DNA-08` dizisi `%38.0` GC oranı (`%62.0` AT zenginliği, 23 adet Timin) ile en düşük GC içeriğine sahip dizidir.

### 2.2. Nükleotid Bileşimi (A, T, G, C) Dağılımı

![Nükleotid Dağılımı Grafiği](nukleotid_dagilimi_grafik.png)

### 2.3. 10 × 10 Hamming Benzerlik Isı Haritası

![Hamming Benzerlik Isı Haritası](hamming_benzerlik_heatmap.png)

---

## 3. Sonuç ve Yorum

Üretilen sentetik DNA dizilerinde gözlemlenen ortalama GC oranı (`%47.60`) ve ortalama ikili Hamming benzerlik skoru (`%24.89`), bağımsız ve tekdüze dağılımlı rastgele DNA modeli için beklenen teorik değerlerle (`%50.0` ve `%25.0`) yüksek tutarlılık göstermektedir.
