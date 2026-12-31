<div align="center">

# Aircraft Engine RUL Research

### Kestirimci bakım için makine öğrenmesi

![Status](https://img.shields.io/badge/Status-Proje%20Tan%C4%B1t%C4%B1m%C4%B1-345995?style=for-the-badge)

[English](README.md) · [Türkçe](README.tr.md) · [Geliştirme günlüğü](DEVLOG.tr.md)

</div>

## Mühendislik problemi

Uçak motorlarının çalışma koşulları ve sağlık durumları değiştikçe çok değişkenli sensör zaman serileri oluşur. **Remaining Useful Life (RUL — Kalan Faydalı Ömür)**, tanımlanan ömür sonu koşuluna kadar kalan çalışma çevrimi sayısının tahminidir. Kestirimci bakım araştırmalarında bir modelin yalnızca temiz veride değil, sensör bilgilerinin eksik olduğu durumlarda da değerlendirilmesi önemlidir.

Bu bilgisayar mühendisliği yüksek lisans araştırması, simüle edilmiş turbofan bozulma verileri üzerinde **sensör kaybına dayanıklı zaman serisi regresyonuna** odaklanır.

## Araştırma sorusu

> Aynı model mimarisi ve karşılaştırılabilir maskeleme şiddeti altında, önem duyarlı sensör maskelemesi kritik sensörler kaybolduğunda rastgele maskelemeye kıyasla nasıl davranır?

Amaç yeni bir ağ mimarisi iddia etmek veya karmaşık yöntemin mutlaka daha iyi olduğunu varsaymak değil, maskeleme politikasının etkisini kontrollü biçimde incelemektir.

## Araştırma veri seti

[Veri seti dokümantasyonu · NASA Open Data](https://data.nasa.gov/dataset/cmapss-jet-engine-simulated-data)


| Başlık | Açıklama |
| --- | --- |
| Veri seti | NASA C-MAPSS (Commercial Modular Aero-Propulsion System Simulation), FD001 |
| Gözlemler | Çok değişkenli simüle turbofan çalışma çevrimleri |
| FD001 veri seti | 100 geliştirme, 100 bağımsız test motoru; bir çalışma koşulu ve bir arıza modu |
| Ölçümler | Çevrim başına 21 sensör kanalı ve 3 çalışma ayarı |
| Geliştirme ayrımı | 80 eğitim / 20 doğrulama motoru (motor bazında ayrım, seed 42) |
| Girdiler | Yalnızca eğitim verisinde seçilen ve standartlaştırılan sensörler |
| Hedef | Çalışma çevrimi cinsinden kalan faydalı ömür |
| Değerlendirme | Motor bazında eğitim/doğrulama ayrımı ve bağımsız resmî test seti |

## Keşifsel veri analizi

Bu grafikler FD001 veri setindeki 80 eğitim motoru üzerinde yürütülen keşifsel analizden alınmıştır; bağımsız test setini veya model performansını göstermez.

### 1. Motor ömrü dağılımı

<div align="center">
  <img src="assets/fd001-engine-lifetimes.png" alt="80 FD001 eğitim motorunun son çalışma çevrimlerinin histogramı" width="740" />
</div>

Her sütun, toplam çalışma ömrü belirli bir çevrim aralığına düşen motor sayısını gösterir. Motorların ömürleri farklı olduğu için tek bir sabit ömür varsaymak yerine bozulma davranışını incelemek önemlidir.

### 2. Sensörlerin kalan faydalı ömürle ilişkisi

<div align="center">
  <img src="assets/fd001-sensor-correlations-tr.svg" alt="FD001 eğitim verisindeki sabit olmayan 15 sensör kanalının RUL ile Pearson korelasyonu" width="880" />
</div>

- **S11** (r ≈ −0,68) ve **S4** (r ≈ −0,67) RUL ile negatif doğrusal ilişki gösterirken **S12** (r ≈ +0,66) ve **S7** (r ≈ +0,64) pozitif ilişki gösterir.
- Altı sabit kanal (S1, S5, S10, S16, S18, S19), Pearson korelasyonu sabit değişkenlerde tanımsız olduğundan grafiğe dahil edilmemiştir.
- Korelasyonlar eğitim gözlemlerinin tamamı üzerinden hesaplanmıştır. Nedensellik, bağımsız sensör önemi veya modelin arızayı tahmin etme başarısı anlamına gelmez.

Arızaya kadar izlenen eğitim motorlarında üst sınır uygulanmamış RUL hedefi, motorun son gözlenen çevriminden mevcut çevrimin çıkarılmasıyla hesaplanır.

## Araştırma metodolojisi

```mermaid
flowchart TD
    A["NASA C-MAPSS FD001"] --> B["Motor bazında veri ayrımı"]
    B --> C["Eğitim verisinde sensör seçimi ve ölçekleme"]
    C --> D["Zaman serisi pencerelerinin oluşturulması"]
    D --> E["Ortalama, Ridge ve Random Forest"]
    D --> F["LSTM regresyonu"]
    F --> G["Standart eğitim"]
    F --> H["Rastgele sensör maskeleme"]
    F --> I["Önem duyarlı sensör maskeleme"]
    E --> J["Bağımsız performans değerlendirmesi"]
    G --> J
    H --> J
    I --> J
    J --> K["Hata ve sensör kaybına dayanıklılık analizi"]
```

Diyagram deneysel araştırma akışını özetler; bir uçak bakım prosedürü değildir.

### Deneysel tasarım

- **Klasik referans modeller:** Ortalama tahmin, Ridge regresyon ve Random Forest (rastgele orman), zamansal modellerin performansını yorumlamak için referans sağlar.
- **Long Short-Term Memory (LSTM — Uzun Kısa Süreli Bellek):** Tekil ölçümler yerine ardışık sensör verilerinden RUL tahmini yapan tekrarlayan sinir ağı.
- **Random Sensor Dropout (RSD — Rastgele Sensör Maskeleme):** Eksik gözlemlere dayanıklılığı araştırmak için eğitim sırasında sensör kanallarının tamamı rastgele maskelenir.
- **Importance-Aware Sensor Dropout (IASD — Önem Duyarlı Sensör Maskeleme):** Eğitim sırasında kanal seçimi model tabanlı sensör öneminden yararlanır; aynı mimari ve karşılaştırılabilir maskeleme şiddetiyle rastgele yöntemle karşılaştırılır.
- **Kontrollü değerlendirme:** Temiz girdiler, rastgele kanal kaybı ve kritik kanal kaybı tekrarlanan deneylerle değerlendirilir. Ön işleme yalnızca eğitim motorlarında öğrenilir; resmî test model seçiminden bağımsız tutulur.

## Değerlendirme ve tekrarlanabilirlik

| Ölçüt | İncelediği özellik |
| --- | --- |
| MAE — Mean Absolute Error (Ortalama Mutlak Hata) | Ortalama mutlak tahmin hatası |
| RMSE — Root Mean Squared Error (Karekök Ortalama Karesel Hata) | Büyük hatalara duyarlılık |
| R² — Belirlilik katsayısı | Hedefte açıklanan değişkenlik |
| PHM — Prognostics and Health Management (Prognostik ve Sağlık Yönetimi) skoru | Erken ve geç tahminler için asimetrik hata cezası |
| Dayanıklılık analizi | Sensör kanalı kaybı altında tahmin hatasındaki değişim |

Tekrarlanabilir deney başlangıç değerleri, tutarlı ön işleme, karşılaştırılabilir deney koşulları, veri sızıntısının önlenmesi ve hata analizi araştırmanın temel ilkeleridir. PyTorch iş akışı AMD ROCm destekli Ubuntu araştırma iş istasyonunda yürütülür.

## Araştırma ortamı

![Python](https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white) ![PyTorch](https://img.shields.io/badge/PyTorch-EE4C2C?style=flat-square&logo=pytorch&logoColor=white) ![Ubuntu](https://img.shields.io/badge/Ubuntu-E95420?style=flat-square&logo=ubuntu&logoColor=white) ![AMD ROCm](https://img.shields.io/badge/AMD-ROCm-ED1C24?style=flat-square&logo=amd&logoColor=white)

## Durum ve sınırlılıklar

Akademik araştırma devam etmektedir. Yukarıdaki metodoloji araştırma deneylerini özetler; yalnızca veri setine ilişkin betimleyici grafikler paylaşılır. Nihai sayısal model sonuçları, model sıralamaları, yayımlanmamış tez materyalleri ve deney çıktıları burada yayımlanmaz. Simülasyon veri setindeki performans gerçek uçaklarda veya sertifikalı bakım kararlarında kullanıma uygunluğu kanıtlamaz.

## Repository hakkında

Bu açık tanıtım sayfası araştırma problemini, iş akışını ve mühendislik yaklaşımını belgeler. Özel kaynak kodlar, deney dosyaları ve yayımlanmamış araştırma ayrı tutulur.

Geliştirici: [Atilla Poyraz](https://github.com/AtillaPoyraz) · [LinkedIn](https://linkedin.com/in/atilla-poyraz-864406145/)
