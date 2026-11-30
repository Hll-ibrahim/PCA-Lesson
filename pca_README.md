# Temel Bileşen Analizi (PCA): Tablodan Sinyale, Sinyalden Modele

Konya Teknik Üniversitesi · Yazılım Mühendisliği Bölümü

Bu klasör, PCA'yı önce basit bir tabloyla, sonra sinyal verisiyle anlatan ve en sonda küçük bir makine öğrenmesi modeliyle biten bir dersin materyallerini içerir.

## Dosyalar

| Dosya | Açıklama |
|---|---|
| `PCA_Ders_Icerigi.docx` | Ders içeriği ve anlatım notları (90 dakikalık akış) |
| `PCA_Sunum.pptx` | Ders sunumu (konuşmacı notları dahil) |
| `korelasyon_pca_giris.ipynb` | Korelasyon ve tekrar eden bilgi: 12 kişilik tabloyla PCA'ya giriş |
| `pca_temel.ipynb` | Gerçek veri setleriyle adım adım PCA |
| `dsp_ozellik_pca_karsilastirmali.ipynb` | Sinyal → özellik çıkarımı → PCA → k-NN sınıflandırma |
| `requirements.txt` | Gerekli Python kütüphaneleri |
| `ames.csv`, `abalone.csv`, `accidents.csv` | `pca_temel.ipynb` için veri dosyaları |

## Kurulum

```bash
pip install -r requirements.txt
jupyter notebook
```

Notebook'lar ve CSV dosyaları **aynı klasörde** olmalıdır.

## Ders sırası

1. **`korelasyon_pca_giris.ipynb`**: Korelasyon nedir? Yaş ve doğum yılı gibi tekrar eden sütunlar. PCA, 6 sütunun aslında 3 bilgi taşıdığını buluyor. Veri notebook'un içinde.
2. **`pca_temel.ipynb`**: Aynı adımlar gerçek bir CSV dosyasıyla. Veri setini 2. adımdaki satırla seçin:
   ```python
   DOSYA = "abalone.csv"   # "ames.csv" veya "accidents.csv"
   ```
3. **`dsp_ozellik_pca_karsilastirmali.ipynb`**, bölüm 1–10: 4 türde 200 sinyal üretilir, zaman ve frekans düzleminde çizilir, 6 özellik çıkarılır ve PCA uygulanır. Veri notebook'un içinde üretilir.
4. **`dsp_ozellik_pca_karsilastirmali.ipynb`**, bölüm 11: k-NN sınıflandırıcı, PCA öncesi (6 özellik) ve sonrası (2 bileşen) karşılaştırılır.

## Beklenen sonuçlar

| Notebook | Sonuç |
|---|---|
| `korelasyon_pca_giris` | İlk 3 bileşen varyansın yaklaşık %99'u |
| `pca_temel` (abalone) | PC1 tek başına varyansın yaklaşık %91'i |
| `dsp_ozellik_pca_karsilastirmali` | k-NN doğruluğu: PCA öncesi %98,3 · 2 bileşenle %96,7 |

Sinyal notebook'u sabit rastgele tohum (`np.random.seed(0)`) kullandığı için her çalıştırmada aynı sonuçları verir.

## Kaggle veya Colab'da çalıştırma

- **Kaggle:** `pca_temel.ipynb` içinde 3. adımdaki okuma satırını `df = pd.read_csv("../input/fe-course-data/" + DOSYA)` olarak değiştirin. `DOSYA` satırı aynı kalmalı.
- **Colab:** CSV dosyalarını sol paneldeki dosyalar bölümüne yükleyin. Kütüphaneler Colab'da zaten yüklüdür.
