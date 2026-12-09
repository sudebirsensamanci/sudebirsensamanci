# Rastgele DNA Dizisi Üretimi, GC Oranı ve Hamming Benzerlik Analizi

> **Ders:** Biyolojide Yapay Zeka — Vize Ödevi  
> **Öğrenci Adı Soyadı:** Sude Birsen SAMANCI  
> **Öğrenci Numarası:** 03200321030  
> **Çalışma Ortamı:** Saf HTML5, CSS3 ve Vanilla JavaScript (Python veya harici kurulum gerektirmez)

---

## 1. Projenin Amacı

Bu proje, **Biyolojide Yapay Zeka** dersi vize ödevi kapsamında temel biyoinformatik dizi analiz yöntemlerini etkileşimli, taşınabilir ve görsel bir web uygulaması olarak sunmak amacıyla geliştirilmiştir. Herhangi bir derleyici, paket yöneticisi veya sunucu kurulumu gerektirmeden [`index.html`](index.html) dosyasının doğrudan bir web tarayıcısında açılmasıyla:

1. $\Sigma = \{A, T, G, C\}$ alfabesinden eşit olasılıkla ($p = 0.25$) **10 adet** rastgele DNA dizisi üretilir (varsayılan $L = 50\text{ bp}$, `Seed = 2026`).
2. Her dizinin **Adenin ($A$), Timin ($T$), Guanin ($G$), Sitozin ($C$)** sayıları ile **GC oranı (%)** ve **AT oranı (%)** hesaplanır.
3. Tüm dizi çiftleri ($10 \times 10$ matris, $45$ benzersiz çift) için **Hamming uzaklığı ($d_H$)** ve **Hamming benzerlik skoru ($S_H$)** hesaplanır.
4. Sonuçlar etkileşimli renkli grafikler (PNG dışa aktarılabilir), renk kodlu tablolar (CSV dışa aktarılabilir) ve ikili baz-baz hizalama görünümü ile sunulur.

---

## 2. Depo (Klasör) Yapısı

```text
├── index.html                           # Tarayıcıda doğrudan açılan ana web uygulaması
├── README.md                            # Proje dokümantasyonu, formüller, tablolar ve görseller
├── .gitignore                           # GitHub teslimi için gereksiz sistem dosyası filtreleri
├── src/
│   ├── styles.css                       # Uygulama arayüzü ve tema stilleri
│   └── app.js                           # DNA üretimi, GC/Hamming hesaplamaları ve Canvas grafikleri
├── data/
│   ├── dna_dizileri_gc.csv              # 10 DNA dizisinin nükleotid sayımları ve GC/AT oranları
│   ├── hamming_benzerlik_matrisi.csv    # 10x10 Hamming benzerlik skoru (%) matrisi
│   └── hamming_uzaklik_matrisi.csv      # 10x10 Hamming uzaklığı (d_H) matrisi
└── reports/
    ├── gc_oranlari_grafik.png           # GC (%) oranları renkli sütun grafiği
    ├── nukleotid_dagilimi_grafik.png    # A, T, G, C nükleotid bileşimi yığılmış grafiği
    ├── hamming_benzerlik_heatmap.png    # 10x10 Hamming benzerlik ısı haritası (Heatmap)
    └── ozet_rapor.md                    # Deney sonuçlarını özetleyen analiz raporu
```

---

## 3. Sistem Mimarisi ve Algoritma Akışı

```mermaid
flowchart TD
    A["Parametre Girişi<br/>(Dizi Uzunluğu L, Seed)"] --> B["src/app.js • Mulberry32 PRNG<br/>10 Rastgele DNA Dizisi Üretimi"]
    B --> C["Tekil Dizi Analizi<br/>N_A, N_T, N_G, N_C, GC% ve AT%"]
    B --> D["İkili Dizi Karşılaştırması<br/>10x10 Hamming Uzaklığı ve Benzerlik"]
    C --> E["data/dna_dizileri_gc.csv<br/>& Etkileşimli Tablo"]
    D --> F["data/hamming_*.csv<br/>& Baz-Baz Hizalama"]
    C --> G["reports/gc_oranlari_grafik.png<br/>reports/nukleotid_dagilimi_grafik.png"]
    D --> H["reports/hamming_benzerlik_heatmap.png"]
```

---

## 4. Matematiksel Model ve Formüller

### 4.1. Rastgele DNA Dizisi Üretimi

Uzunluğu $L$ olan her bir $S_i$ DNA dizisi, dört nükleotid bazından oluşan $\Sigma = \{A, T, G, C\}$ alfabesi üzerinde bağımsız ve eşit olasılıklı seçimle tanımlanır:

$$S_i = (S_{i,1}, S_{i,2}, \dots, S_{i,L}), \quad S_{i,k} \in \{A, T, G, C\}, \quad P(S_{i,k} = b) = \frac{1}{4}$$

### 4.2. GC Oranı ve AT Oranı

Bir $S_i$ dizisindeki her bazın görülme sayısı $N_A, N_T, N_G, N_C$ olmak üzere ($N_A + N_T + N_G + N_C = L$):

$$\text{GC Oranı (\%)} = \frac{N_G + N_C}{L} \times 100$$

$$\text{AT Oranı (\%)} = \frac{N_A + N_T}{L} \times 100 = 100 - \text{GC Oranı (\%)}$$

- **Teorik Beklenti:** $P(G \text{ veya } C) = \frac{2}{4} = 0.50$ olduğundan rastgele diziler için beklenen GC oranı $E[\text{GC}] = \%50.0$'dır.

### 4.3. Hamming Uzaklığı ($d_H$)

Eşit uzunluktaki ($L$) iki DNA dizisi $S_i$ ve $S_j$ arasındaki Hamming uzaklığı, karşılıklı indekslerde birbirinden farklı olan bazların toplam sayısıdır:

$$d_H(S_i, S_j) = \sum_{k=1}^{L} \mathbb{I}(S_{i,k} \neq S_{j,k})$$

$$\mathbb{I}(S_{i,k} \neq S_{j,k}) = \begin{cases} 1, & \text{eğer } S_{i,k} \neq S_{j,k} \\ 0, & \text{eğer } S_{i,k} = S_{j,k} \end{cases}$$

### 4.4. Hamming Benzerlik Skoru ($S_H$)

Hamming uzaklığının dizi uzunluğuna göre normalize edilip yüzdelik eşleşme skoruna dönüştürülmüş halidir:

$$S_H(S_i, S_j) = \left(1 - \frac{d_H(S_i, S_j)}{L}\right) \times 100 = \frac{\sum_{k=1}^{L} \mathbb{I}(S_{i,k} = S_{j,k})}{L} \times 100$$

- **Teorik Beklenti:** İki bağımsız rastgele DNA dizisinde aynı pozisyondaki bazların eşleşme olasılığı $\sum_{b \in \{A,T,G,C\}} (1/4)^2 = \frac{1}{4} = \%25.0$'dır.

### 4.5. Örneklem Ortalaması ve Standart Sapma

$N = 10$ dizinin GC oranları $\{g_1, g_2, \dots, g_N\}$ için:

$$\mu_{\text{GC}} = \frac{1}{N} \sum_{i=1}^{N} g_i, \qquad \sigma_{\text{GC}} = \sqrt{\frac{1}{N} \sum_{i=1}^{N} (g_i - \mu_{\text{GC}})^2}$$

---

## 5. Görsel Analiz Çıktıları

### 5.1. DNA Dizilerinin GC (%) Oranları

![DNA Dizileri GC Oranı Grafiği](reports/gc_oranlari_grafik.png)

### 5.2. Nükleotid Bileşimi Dağılımı (A, T, G, C)

![Nükleotid Bileşimi Grafiği](reports/nukleotid_dagilimi_grafik.png)

### 5.3. 10 × 10 Hamming Benzerlik Skoru Isı Haritası (Heatmap)

![Hamming Benzerlik Isı Haritası](reports/hamming_benzerlik_heatmap.png)

---

## 6. Deney Sonuçları ve Veri Tabloları (`Seed = 2026`, `L = 50 bp`)

> Ham CSV dosyaları [`data/`](data/) klasöründe, özet değerlendirme raporu ise [`reports/ozet_rapor.md`](reports/ozet_rapor.md) dosyasında yer almaktadır.

### 6.1. Özet İstatistikler

| Metrik | Hesaplanan Değer | Açıklama |
| :--- | :---: | :--- |
| **Üretilen Dizi Sayısı ($N$)** | `10 Adet` | Her biri `50 bp` uzunluğunda (toplam `500 bp`) |
| **Ortalama GC Oranı ($\mu_{\text{GC}}$)** | `%47.60` | 500 bazın 238'i G veya C (Teorik: `%50.00`) |
| **GC Standart Sapması ($\sigma_{\text{GC}}$)** | `±%7.26` | Diziler arası dağılım |
| **En Yüksek / En Düşük GC** | `%60.0` / `%38.0` | Maks: `DNA-02` (`30/50`) • Min: `DNA-08` (`19/50`) |
| **Ortalama Hamming Benzerliği** | `%24.89` | 45 benzersiz çiftin ortalaması (Teorik: `%25.00`) |
| **En Benzer Dizi Çifti** | `DNA-02` & `DNA-10` | `%38.0` benzerlik ($19/50$ eşleşme, $d_H = 31$) |
| **En Uzak Dizi Çiftleri** | `DNA-01 & DNA-06`, `DNA-02 & DNA-08`, `DNA-03 & DNA-08` | `%14.0` benzerlik ($7/50$ eşleşme, $d_H = 43$) |

### 6.2. Üretilen 10 DNA Dizisi ve GC/AT Oranı Tablosu ([`data/dna_dizileri_gc.csv`](data/dna_dizileri_gc.csv))

| Dizi ID | DNA Dizisi (5' → 3') | Uzunluk | A | T | G | C | G+C | GC Oranı (%) | AT Oranı (%) |
| :--- | :--- | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: |
| **DNA-01** | `TTGGAAGCTAAGTAATTCGAATCCCCTTTTGCTCAATCGTCGGTACACCT` | 50 bp | 12 | 16 | 9 | 13 | 22 | **%44.0** | %56.0 |
| **DNA-02** | `TACGCCGTGCCGGCTAAACCAATGTCCACGCAGGACCCCACCTTAACCGA` | 50 bp | 13 | 7 | 10 | 20 | 30 | **%60.0** | %40.0 |
| **DNA-03** | `ATCCATGCAGCAGAGGAATACTATTCCGGTATAAACACCAAATCATAGGC` | 50 bp | 19 | 10 | 9 | 12 | 21 | **%42.0** | %58.0 |
| **DNA-04** | `TGGGCGTGGATTTAATATTAATGGTAACCCGATTCGTCTTGCCACAATAA` | 50 bp | 14 | 16 | 11 | 9 | 20 | **%40.0** | %60.0 |
| **DNA-05** | `ATAGTAGATATTTGGCTTAGCCGTGGAGGGACGGGGGCTTGCACGATCGC` | 50 bp | 10 | 12 | 19 | 9 | 28 | **%56.0** | %44.0 |
| **DNA-06** | `CCCTTGATGTCTAGCCAGAGACGGGCTTCCCGCCCAAGAATAGACGTGAA` | 50 bp | 13 | 9 | 13 | 15 | 28 | **%56.0** | %44.0 |
| **DNA-07** | `GGCCTTCTTTTAGTAAGGTTCGCAGGAATCGTACGCGCGAAAAGCTGGTA` | 50 bp | 12 | 13 | 15 | 10 | 25 | **%50.0** | %50.0 |
| **DNA-08** | `CTTTTAGTGATCCTACCTGTATGCGTCTTTAGTCCGTATTTGCATTCTTA` | 50 bp | 8 | 23 | 8 | 11 | 19 | **%38.0** | %62.0 |
| **DNA-09** | `AAAGCACCATAAGGGACTATCCGTCTCTCGTAGCTGCTACTAATAGACCC` | 50 bp | 15 | 11 | 9 | 15 | 24 | **%48.0** | %52.0 |
| **DNA-10** | `GTTGGCTCCATTCCTTACCTTATTTTTACGTTAGGGCCGAGAACATACAA` | 50 bp | 12 | 17 | 9 | 12 | 21 | **%42.0** | %58.0 |

### 6.3. 10 × 10 Hamming Benzerlik Skoru Matrisi ([`data/hamming_benzerlik_matrisi.csv`](data/hamming_benzerlik_matrisi.csv))

| Dizi | DNA-01 | DNA-02 | DNA-03 | DNA-04 | DNA-05 | DNA-06 | DNA-07 | DNA-08 | DNA-09 | DNA-10 |
| :--- | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: |
| **DNA-01** | 100.0% | 24.0% | 26.0% | 34.0% | 24.0% | 14.0% | 16.0% | 34.0% | 24.0% | 24.0% |
| **DNA-02** | 24.0% | 100.0% | 34.0% | 28.0% | 20.0% | 24.0% | 18.0% | 14.0% | 28.0% | **38.0%** |
| **DNA-03** | 26.0% | 34.0% | 100.0% | 16.0% | 26.0% | 16.0% | 32.0% | 14.0% | 26.0% | 28.0% |
| **DNA-04** | 34.0% | 28.0% | 16.0% | 100.0% | 30.0% | 28.0% | 20.0% | 36.0% | 16.0% | 30.0% |
| **DNA-05** | 24.0% | 20.0% | 26.0% | 30.0% | 100.0% | 20.0% | 22.0% | 28.0% | 36.0% | 30.0% |
| **DNA-06** | 14.0% | 24.0% | 16.0% | 28.0% | 20.0% | 100.0% | 26.0% | 32.0% | 24.0% | 16.0% |
| **DNA-07** | 16.0% | 18.0% | 32.0% | 20.0% | 22.0% | 26.0% | 100.0% | 24.0% | 20.0% | 28.0% |
| **DNA-08** | 34.0% | 14.0% | 14.0% | 36.0% | 28.0% | 32.0% | 24.0% | 100.0% | 22.0% | 20.0% |
| **DNA-09** | 24.0% | 28.0% | 26.0% | 16.0% | 36.0% | 24.0% | 20.0% | 22.0% | 100.0% | 30.0% |
| **DNA-10** | 24.0% | **38.0%** | 28.0% | 30.0% | 30.0% | 16.0% | 28.0% | 20.0% | 30.0% | 100.0% |

### 6.4. En Benzer Çiftin Baz-Baz Hizalaması (`DNA-02` vs `DNA-10`)

```text
DNA-02 : TACGCCGTGCCGGCTAAACCAATGTCCACGCAGGACCCCACCTTAACCGA
Eşleşme: ×××|×|×××××××||×|×|××||×|××|||×××|××||×|××××|××|×|
DNA-10 : GTTGGCTCCATTCCTTACCTTATTTTTACGTTAGGGCCGAGAACATACAA
```

- **Eşleşen Pozisyonlar:** `19 / 50` • **Hamming Uzaklığı ($d_H$):** `31` • **Hamming Benzerlik Skoru ($S_H$):** `%38.00`

---

## 7. Kullanım Kılavuzu

1. Projeyi indirin veya klonlayın:
   ```bash
   git clone <repo-url>
   ```
2. Ana dizindeki [`index.html`](index.html) dosyasına **çift tıklayın** (Microsoft Edge, Google Chrome, Firefox veya Safari ile doğrudan çalışır; ayrıca GitHub Pages üzerinde de doğrudan yayınlanabilir).
3. Etkileşimli arayüz üzerinden:
   - **Yeni Rastgele Diziler Üret** butonuyla farklı seed'ler üzerinden yeni 10 DNA dizisi oluşturabilirsiniz.
   - **Dizi Uzunluğu (10–200 bp)** ve **Seed** değerlerini özelleştirebilirsiniz.
   - Matris görünümünü `Benzerlik (%)`, `Uzaklık (d_H)` veya `Her İkisi` modları arasında değiştirebilir, hücrelere tıklayarak iki diziyi baz-baz karşılaştırabilirsiniz.
   - **PNG İndir** ve **Sonuçları CSV İndir** butonlarıyla grafik ve tabloları yerel olarak kaydedebilirsiniz.
