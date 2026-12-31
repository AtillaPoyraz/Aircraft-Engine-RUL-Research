# Araştırma günlüğü · Uçak Motoru RUL

[Proje tanıtımı](README.tr.md) · [English](DEVLOG.md)

## 31 Aralık 2026 — Veri görselleştirme ve araştırma dokümantasyonu

Mevcut keşifsel analizden FD001 eğitim motorlarının ömür histogramı ve iki dilli Pearson korelasyon grafiği eklendi. Veri setinin yapısı, motor bazında 80/20 geliştirme ayrımı ve betimleyici korelasyonlarla model performansı arasındaki fark belgelendi. Resmî test seti ve yayımlanmamış model sonuçları ayrı tutuldu.

## 29 Aralık 2026 — Dayanıklılık deneyinin tasarımı

**Araştırma sorusu:** Önemli sensör kanalları kullanılamadığında zaman serisi tahmin modeli nasıl davranır?

Mevcut araştırmada NASA C-MAPSS FD001 simüle turbofan verisi kullanılıyor. Deneysel iş akışında eğitim ve doğrulama motor bazında ayrılıyor, resmî bağımsız test seti korunuyor ve ön işleme yalnızca eğitim verisinden öğreniliyor. Klasik referans modeller, Long Short-Term Memory (LSTM — Uzun Kısa Süreli Bellek) modelleriyle karşılaştırılıyor.

Dayanıklılık deneyinde standart eğitim, Random Sensor Dropout (RSD — Rastgele Sensör Maskeleme) ve Importance-Aware Sensor Dropout (IASD — Önem Duyarlı Sensör Maskeleme) karşılaştırılabilir maskeleme koşullarında inceleniyor. Amaç karmaşık yöntemin mutlaka daha iyi olduğunu varsaymak değil, maskeleme politikasının etkisini izole etmek.

**Mühendislik dersi:** Temiz verideki tek bir başarı ölçütü dayanıklılığı kanıtlamaz. Eksik sensör koşulları, tekrarlanan deneyler ve bağımsız değerlendirme de önemlidir.

**Sonraki araştırma adımları:** Sensör kaybı koşullarındaki hata davranışını incelemek, deneyin sınırlılıklarını belgelemek ve başlangıç veri setinin ötesindeki değerlendirmeyi planlamak.

Bu genel araştırma notu yayımlanmamış sonuçları veya tez materyalini içermez; operasyonel uçak bakımında kullanıma uygunluğu kanıtlamaz.
