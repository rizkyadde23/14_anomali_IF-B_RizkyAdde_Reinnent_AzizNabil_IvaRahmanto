# Prediksi Harga Properti di Portugal dengan Regresi

Proyek **Data Science UTS 2026/2027** ini menganalisis pasar properti di Portugal dan membangun model prediksi harga properti penawaran menggunakan pendekatan regresi *machine learning*.

Notebook utama, `UTS_DataScience_EDA_Properti_Portugal.ipynb`, mencakup alur kerja *end-to-end* yang komprehensif mulai dari **Business Understanding**, **Exploratory Data Analysis (EDA)**, **Data Cleaning & Anti-Leakage Preprocessing**, **Pemodelan Regresi (OLS Linear Regression vs Random Forest Regressor)**, hingga **Evaluasi Komparatif & Rekomendasi Bisnis**.

> **Status Proyek:** Pipeline Machine Learning telah selesai diimplementasikan secara penuh dengan pencegahan *data leakage* (split diawal), transformasi log pada variabel target $\ln(1 + \text{Price})$, regularisasi model pohon ensemble, serta evaluasi komprehensif menggunakan metrik absolut ($R^2$, RMSE, MAE) dan relatif (MAPE, MdAPE).

---

## Ringkasan Performa Model (Hasil Evaluasi Terbaru)

Berdasarkan pengujian pada data uji (*test set* 20%) dengan target yang ditransformasikan kembali ke satuan Euro asli (€):

| Model Regresi | $R^2$ Train | $R^2$ Test | RMSE Test (€) | MAE Test (€) | MAPE Test (%) | MdAPE Test (%) | Status |
|---|:---:|:---:|:---:|:---:|:---:|:---:|:---:|
| **OLS Linear Regression (Baseline)** | 0.208 | 0.258 | €418.185 | €186.204 | 52,40% | 33,79% | Baseline Linear |
| **Random Forest Regressor (Alternatif)** | **0.765** | **0.645** | **€289.157** | **€128.364** | **33,10%** | **22,75%** | **Model Terbaik** |

- **Temuan Kunci:** Random Forest Regressor secara konsisten mengungguli OLS Linear Regression pada seluruh metrik. Nilai **MdAPE = 22,75%** menunjukkan bahwa bagi separuh listing properti, model mampu menaksir harga dengan deviasi hanya ~22% dari harga pasar aktual.
- **Pengendalian Overfitting:** Penambahan regularisasi `min_samples_leaf=4` berhasil memangkas selisih antara performa *train* dan *test*, memastikan model stabil untuk generalisasi data baru.

---

## Tujuan Proyek

- Memahami struktur dataset listing properti di Portugal.
- Mengidentifikasi tipe data, nilai kosong, duplikasi, outlier, dan inkonsistensi.
- Mengeksplorasi hubungan harga dengan karakteristik fisik, lokasi geografis, dan sertifikat energi properti.
- Menyiapkan data dengan kaidah *strict anti-data leakage* (pemisahan data latih dan uji sebelum kalkulasi imputasi/kategori).
- Membangun, menguji, dan membandingkan performa model regresi parametrik (OLS) dan non-linear ensemble (Random Forest).
- Menyusun rekomendasi praktis bagi *stakeholder* (pembeli, investor, agen properti) berdasarkan temuan *feature importance*.

---

## Dataset

Notebook membaca dataset CSV bernama `portugal_listinigs.csv`.

- **Unit observasi:** Satu baris mewakili satu listing properti.
- **Target prediksi:** `Price`, yaitu harga penawaran properti dalam Euro (€).
- **Cakupan analisis:** Seluruh listing untuk pemahaman data makro, kemudian subset properti hunian bertipe `Apartment` dan `House` untuk pemodelan regresi.
- **Ukuran acuan dataset:** ~188.797 baris dan 23 kolom.

Beberapa variabel kunci yang dianalisis:

| Kelompok | Contoh Variabel | Kegunaan |
|---|---|---|
| Harga | `Price` | Variabel target penawaran properti |
| Lokasi | `District`, `City`, `Town` | Distribusi geografis dan variasi harga antarwilayah |
| Tipe properti | `Type` | Klasifikasi tipe properti (fokus: *Apartment* & *House*) |
| Luas | `TotalArea`, `LivingArea`, `BuiltArea`, `LotSize` | Penentu utama kapasitas dan valuasi properti |
| Fasilitas | `NumberOfBedrooms`, `NumberOfBathrooms`, `Parking`, `Elevator` | Atribut fisik dan kenyamanan unit |
| Bangunan & Energi | `ConstructionYear`, `EnergyCertificate`, `ConservationStatus` | Usia bangunan, efisiensi energi, dan kondisi fisik |

---

## Tahapan Analisis & Metodologi

1. **Business Understanding:** Perumusan masalah valuasi properti, *business questions*, penentuan metode regresi, dan metrik evaluasi.
2. **Data Gathering & Data Dictionary:** Pemuatan dataset mentah dan penyusunan kamus data lengkap.
3. **Exploratory Data Analysis (EDA) & Kualitas Data:**
   - Pemeriksaan *missing values*, duplikasi data, dan analisis kemiringan distribusi (*skewness*) harga.
   - Filter subset hunian wajar (`Apartment` & `House`) dengan batas harga (€10k - €10M) dan harga per m² wajar.
   - Analisis korelasi Spearman dan hubungan luas properti vs harga.
4. **Data Cleaning & Anti-Leakage Preprocessing:**
   - **Train-Test Split (80:20)** dieksekusi di awal sebelum kalkulasi statistik apa pun.
   - Imputasi median kamar per tipe properti dan pengelompokan `District` dihitung **hanya dari data latih** lalu dipetakan ke data uji.
   - Pembuangan fitur berisiko kebocoran data (`ppm2`) dan *high cardinality* (`City`, `Town`).
   - *One-Hot Encoding* konsisten dengan penyelarasan kolom data uji.
5. **Pemodelan Regresi:**
   - **Target Log-Transformation:** Menggunakan $\ln(1 + \text{Price})$ untuk mengatasi skewness ekstrem.
   - **Baseline:** OLS Linear Regression dengan *standardized numeric features*.
   - **Alternative:** Random Forest Regressor dengan *hyperparameter tuning* (`min_samples_leaf=4`, `max_depth=16`).
6. **Evaluasi & Perbandingan Model:**
   - Transformasi balik prediksi ke satuan Euro (€) via `np.expm1`.
   - Komparasi metrik $R^2$, RMSE, MAE, MAPE, dan MdAPE pada *train* vs *test*.
   - Visualisasi komparatif, plot *Actual vs Predicted*, dan analisis *Feature Importance*.
7. **Konklusi, Rekomendasi Bisnis & Model Persistence:**
   - Sintesis wawasan dominansi fitur (luas area ~50%, diikuti lokasi Lisboa & Porto).
   - Rekomendasi praktis valuasi wajar bagi pembeli dan agen.
   - Ekspor model dan metadata ke `models/rf_portugal_property_pipeline.joblib`.

---

## Teknologi dan Pustaka

- **Python** (versi 3.10+) — Bahasa pemrograman utama.
- **Jupyter Notebook** — Lingkungan analisis interaktif.
- **Pandas** & **NumPy** — Manipulasi data tabular dan komputasi numerik.
- **Matplotlib** & **Seaborn** — Visualisasi data analitis dan performa model.
- **Scikit-Learn** — Prapemrosesan fitur, transformasi data, algoritma regresi, dan metrik evaluasi.
- **Joblib** — Serialisasi dan penyimpanan model terlatih.

---

## Struktur Proyek

```text
data_science/
├── UTS_DataScience_EDA_Properti_Portugal.ipynb   # Notebook utama end-to-end
├── portugal_listinigs.csv                        # Dataset listing properti Portugal
├── README.md                                     # Dokumentasi lengkap proyek
├── requirements.txt                              # Daftar dependensi pustaka Python
├── .gitignore                                    # Aturan pengabaian file Git
├── models/
│   ├── .gitkeep
│   └── rf_portugal_property_pipeline.joblib      # Model Random Forest tersimpan
└── figures/                                      # Direktori visualisasi grafik hasil eksekusi
    ├── fig2_1_missing.png
    ├── fig2_2_price_hist.png
    ├── fig2_3_type.png
    ├── fig2_4_district.png
    ├── fig2_5_energy.png
    ├── fig2_6_corr.png
    ├── fig2_7_scatter.png
    ├── fig3_1_metrics_comparison.png
    ├── fig3_2_actual_vs_predicted.png
    └── fig3_4_feature_importance.png
```

---

## Cara Menjalankan

### 1. Siapkan Python dan Virtual Environment (Disarankan)

Windows:
```powershell
python -m venv .venv
.venv\Scripts\activate
```

macOS/Linux:
```bash
python3 -m venv .venv
source .venv/bin/activate
```

### 2. Instal Dependensi

```bash
pip install -r requirements.txt
```

### 3. Letakkan Dataset

Tempatkan file `portugal_listinigs.csv` di direktori yang sama dengan notebook. Lokasi berkas juga dapat ditentukan melalui *environment variable* `DATA_PATH`:

```powershell
$env:DATA_PATH = "portugal_listinigs.csv"
```

### 4. Eksekusi Notebook

Jalankan Jupyter Notebook atau eksekusi langsung dari terminal:

```bash
jupyter notebook UTS_DataScience_EDA_Properti_Portugal.ipynb
```
Atau eksekusi mandiri tanpa GUI:
```bash
jupyter nbconvert --to notebook --execute --inplace UTS_DataScience_EDA_Properti_Portugal.ipynb
```

---

## Pengembangan Lanjutan yang Direkomendasikan

Pekerjaan dapat diperluas lebih lanjut pada:
1. **Model Gradient Boosting Modern:** Menguji algoritma LightGBM, XGBoost, atau CatBoost yang terkenal unggul dalam kecepatan dan akurasi pada data tabular spasial.
2. **Penambahan Fitur Geospasial Mikro:** Mengintegrasikan koordinat latitude/longitude untuk menghitung jarak ke stasiun metro, pantai, atau pusat kota.
3. **Deployment Aplikasi:** Membangun antarmuka kalkulator estimasi harga berbasis web interaktif menggunakan Streamlit atau FastAPI.

---

## Kontributor

Proyek ini disusun oleh:  
1. **Rizky Adde Rachmad** / 123240150  
2. **Aziz Nabil Putra Darmawan** / 123240239  
3. **Reinnent Rasika Zahrain** / 123240242  
4. **Iva Rohmanto** / 123240252  

*Praktikum Data Science Tahun Akademik 2026/2027 — Program Studi Informatika, Fakultas Teknik Industri, UPN "Veteran" Yogyakarta*
