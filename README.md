# BMM4111 Makine Öğrenmesi — Dönem Ödevi

**Bir Veri Kümesi, Üç Problem: Sınıflandırma, Regresyon ve Kümeleme**

Balıkesir Üniversitesi · Bilgisayar Mühendisliği Bölümü

Hazırlayan: Aziz Berat Taştan — 202313709564

## Veri kümesi

**Hotel Booking Demand** — Portekiz'deki bir şehir oteli ve bir tatil otelinin 2015–2017 rezervasyonları
(119.390 gözlem, 32 sütun; sayısal ve kategorik değişkenler birlikte).

- Makale: Antonio, N., de Almeida, A., Nunes, L. (2019). *Hotel booking demand datasets*. Data in Brief, 22, 41–49.
  https://doi.org/10.1016/j.dib.2018.11.126
- Kaggle: https://www.kaggle.com/datasets/jessemostipak/hotel-booking-demand
- Bu depodaki `data/hotels.csv`, aynı verinin TidyTuesday (2020-02-11) kopyasıdır:
  https://github.com/rfordatascience/tidytuesday/tree/master/data/2020/2020-02-11

## Üç problem

| Görev | Hedef | Modeller | Birincil ölçüt |
|---|---|---|---|
| Sınıflandırma | `is_canceled` (rezervasyon iptal edildi mi?) | Baseline, Lojistik Regresyon, Random Forest, ANN (MLP) | F1 (iptal sınıfı) |
| Regresyon | `adr` (gecelik ortalama ücret, €) | Baseline, Ridge, Random Forest, ANN (MLP) | RMSE |
| Kümeleme | hedef yok | K-Means (k: dirsek + silhouette) | — |

Bir görevin hedefi diğer görevde özellik olarak kullanılmaz; üç görev de aynı 22 özelliği (13 sayısal, 9 kategorik) kullanır.

## Depo içeriği

| Dosya / klasör | Açıklama |
|---|---|
| `BMM4111_donem_odevi.ipynb` | Tüm çalışma: veri tanıma, temizlik, üç görev, sızıntı denetimi (çıktılarıyla birlikte) |
| `data/hotels.csv` | Ham veri |
| `sonuclar/` | Defterin ürettiği sonuç tabloları (CSV) |
| `sekiller/` | Defterin ürettiği grafikler (PNG) |
| `requirements.txt` | Gerekli Python paketleri |

## Çalıştırma

**Google Colab:** [Defteri Colab'de aç](https://colab.research.google.com/github/azizberattastan/bmm4111-ml-donem-odevi/blob/main/BMM4111_donem_odevi.ipynb)
ve *Çalışma zamanı → Tümünü çalıştır* deyin. Colab'de `data/` klasörü bulunmadığı için veri otomatik olarak
yukarıdaki açık kaynaktan okunur; ek kurulum gerekmez.

**Yerel:**

```bash
pip install -r requirements.txt
jupyter notebook BMM4111_donem_odevi.ipynb
```

Defter yukarıdan aşağıya tek seferde çalışır (yaklaşık 3–10 dakika) ve `sonuclar/` ile `sekiller/` klasörlerini yeniden üretir.

## Yeniden üretilebilirlik ve veri sızıntısı önlemleri

- Tüm rastgele adımlar `SEED = 42` ile sabittir (örneklem, eğitim/test bölmesi, CV katları, modeller, K-Means).
- Önce eğitim/test bölmesi yapılır (%80 / %20, `is_canceled` üzerinden stratified); doldurma, ölçekleme ve
  kodlama `Pipeline` içinde yalnız eğitim verisinden öğrenilir.
- Model ve hiperparametre seçimi yalnız eğitim kümesindeki 5 katlı çapraz doğrulama ile yapılır; test kümesi
  yalnız son değerlendirmede kullanılır.
- Sonucu sızdıran sütunlar (`reservation_status`, `reservation_status_date`, `assigned_room_type`,
  `booking_changes`, `required_car_parking_spaces`) özelliklerden çıkarılmıştır; tekrar eden satırlar bölmeden önce silinmiştir.
- Sonuçlar Google Colab'in Aralık 2026'daki sürümleriyle üretilmiştir: Python 3.12, scikit-learn 1.6.1, pandas 2.2.3,
  numpy 2.4.6, matplotlib 3.10.0. Farklı scikit-learn sürümlerinde Random Forest sayıları üçüncü ondalıkta değişebilir.
