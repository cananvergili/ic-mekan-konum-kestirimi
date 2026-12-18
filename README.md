# İç Mekân Konum Kestirimi (Optimizasyon Yöntemleri Karşılaştırması)

2 boyutlu (20 m × 20 m) bir iç mekânda sabit çapalardan (anchor) alınan gürültülü mesafe ölçümleri kullanılarak doğrusal olmayan en küçük kareler (Nonlinear Least Squares) problemi üzerinden hedef konum kestirimi ve optimizasyon algoritmalarının karşılaştırmalı analizini içeren Jupyter Notebook çalışması.

## İçerik

Bu projede hazır optimizasyon kütüphanesi kullanılmadan sıfırdan geliştirilen üç farklı optimizasyon algoritması incelenmektedir:

- **Gradyan İnişi (Gradient Descent - GD):** Sabit öğrenme oranı ile birinci mertebe optimizasyon.
- **Adam:** Birinci ve ikinci moment kestirimleriyle adaptif adım boyutlu optimizasyon.
- **Gauss-Newton (GN):** Jakobiyen matrisi üzerinden $(J^T J)\Delta p = -J^T r$ doğrusal sistemini çözerek öğrenme oranı gerektirmeden hızlı yakınsama.

## Notebook Bölümleri

1. **Ortamın Kurulması ve Veri Üretimi:** 20 m × 20 m oda, 4 köşe çapası ve Gauss gürültülü ($\sigma = 0.25\,\text{m}$) mesafe ölçümleri (`SEED = 42`).
2. **Matematiksel Fonksiyonlar ve Türev Kontrolü (Test 1):** Artık vektörü, amaç fonksiyonu, Jakobiyen, gradyan ve sonlu farklar ile analitik türev doğrulaması.
3. **Optimizasyon Yöntemleri:** GD, Adam ve Gauss-Newton çözücülerinin sıfırdan implementasyonu.
4. **Konum Tahmin Yörüngeleri:** Aynı başlangıç noktasından hedefe yakınsama yollarının 2B görselleştirmesi.
5. **Birim Testleri ve SciPy Doğrulaması (Test 2 – Test 6):** Gürültüsüz yakınsama, `scipy.optimize.least_squares` karşılaştırması, çapa üstü tekillik testi, doğrusal çapa dizilimi koşul sayısı testi ve determinizm testi.
6. **Ana Karşılaştırma Deneyi (200 Bağımsız Koşu):** Rastgele hedef ve başlangıç konumlarıyla hata, RMSE, iterasyon sayısı, süre ve yakınsama oranı analizi.
7. **Gürültü Seviyesi ve Çapa Geometrisi (GDOP) Analizi:** Farklı $\sigma$ seviyeleri ile İyi (4 Köşe), Orta (L-Şekli) ve Kötü (Dar Duvar) çapa yerleşimlerinin etkisi.
8. **Öğrenme Oranı Duyarlılığı ve Hareketli Hedef Takibi:** `lr` taraması ve 40 adımlık S-yörüngesi üzerinde sıcak başlangıçlı (warm-start) konum takibi.
9. **2B Kontur Haritası ve Canlı Etkileşimli Demo:** `ipywidgets` ile gürültü, öğrenme oranı, geometri ve başlangıç konumunun anlık olarak incelenebildiği etkileşimli arayüz.

## Öne Çıkan Bulgular

| Yöntem | Ort. Hata (200 Koşu) | RMSE | Ort. İterasyon | Yakınsama |
| :--- | :---: | :---: | :---: | :---: |
| **Gradyan İnişi (GD)** | 0.2286 ± 0.1246 m | 0.2604 m | 74.2 | %100 |
| **Adam** | 0.2286 ± 0.1246 m | 0.2604 m | 252.1 | %100 |
| **Gauss-Newton (GN)** | 0.2286 ± 0.1246 m | 0.2604 m | 4.8 | %100 |

- İyi çapa geometrisinde üç yöntem aynı konum doğruluğuna ulaşırken **Gauss-Newton** belirgin biçimde en az iterasyon ve en kısa çalışma süresiyle öne çıkar.
- Çapalar tek duvara sıkıştığında (kötü GDOP) $J^T J$ koşul sayısı belirgin biçimde artar, ortalama konum hatası 3 kattan fazla yükselir ve GD'nin yakınsama oranı düşer; Gauss-Newton ise kararlı şekilde yakınsamaya devam eder.

## Kurulum ve Çalıştırma

```bash
pip install -r requirements.txt
jupyter notebook IcMekan_Konum_Kestirimi.ipynb
```

Not: 9. bölümdeki etkileşimli arayüzü kullanmak için Jupyter ortamında `ipywidgets` desteğinin etkin olması gerekir (Google Colab'da doğrudan çalışır).

## Dosya Yapısı

- `IcMekan_Konum_Kestirimi.ipynb` — Tüm deneyler, birim testleri, grafikler ve etkileşimli demo
- `requirements.txt` — Gerekli Python kütüphaneleri
- `README.md` — Proje açıklaması
