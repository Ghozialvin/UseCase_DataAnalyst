# 🌳 Analisis Data Pohon — Data Analyst Use Case

Proyek analisis data pohon secara end-to-end menggunakan pendekatan empat tahap analitik: *Descriptive*, *Diagnostic*, *Predictive*, dan *Prescriptive Analytics*. Dataset yang digunakan adalah data pengukuran pohon dari berbagai blok lokasi dengan informasi jenis, kategori, dan tinggi pohon.

---

## 📁 Struktur File

```
DATANALYST_LAHAT/
├── 00_raw_material_to_analyze.csv   # Dataset mentah
├── Blank_diagram.png                # Diagram alur metodologi
├── dataanalyst.html                 # Output notebook versi HTML
├── dataanalyst.ipynb                # Notebook utama (Jupyter)
└── dataanalyst.pdf                  # Output notebook versi PDF
```

---

## 🔄 Alur Metodologi

![Diagram Alur Metodologi](diagram_analyst.png)

## ⚙️ Data Preprocessing

### 1. Data Cleaning
- Pengecekan dan penanganan *missing values*
- Drop kolom yang tidak digunakan (`delete`, `arsip`, `catatan`)
- Konversi tipe data:
  - `tanggal_pengukuran` > `datetime`
  - `tinggi_pohon_cm` > `integer`
- Penghapusan outlier tinggi pohon dengan threshold **0–5000 cm** (referensi pohon tertinggi di Indonesia)

### 2. Data Standardization
Standardisasi nilai pada setiap kolom kategorikal:

| Kolom | Keterangan |
|---|---|
| `blok` | Menyamakan tipe data campuran (int + string) menjadi string seragam |
| `jenis_pohon` | Standarisasi penamaan spesies pohon |
| `kategori_jenis_pohon` | Standarisasi label kategori |
| `pengukuran` | Standarisasi label sesi pengukuran |
| `tinggi_pohon_cm` | Konversi float ke integer |

---

## 📊 Tahapan Analisis

### 1. Descriptive Analytics
Menjawab pertanyaan: **"Apa yang terjadi?"**

- Bagaimana distribusi tinggi pohon secara keseluruhan?
- Jenis pohon apa yang paling dominan dan bagaimana karakteristik tingginya?
- Bagaimana rata-rata tinggi pohon berdasarkan kategori jenis pohon dan blok?

### 2. Diagnostic Analytics
Menjawab pertanyaan: **"Mengapa hal itu terjadi?"**

- Mengapa beberapa jenis pohon memiliki tinggi lebih besar daripada yang lain?
- Apakah kategori pohon mempengaruhi tinggi pohon?
- Apakah blok lokasi berkaitan dengan perbedaan tinggi pohon?

### 3. Predictive Analytics
Menjawab pertanyaan: **"Apa yang akan terjadi?"**

- Bisakah tinggi pohon diprediksi berdasarkan jenis dan kategori pohon?
- Faktor mana yang paling membantu memprediksi tinggi pohon?
- Seberapa baik model sederhana memprediksi tinggi pohon?

### 4. Prescriptive Analytics
Menjawab pertanyaan: **"Apa yang sebaiknya dilakukan?"**

- Jenis pohon apa yang sebaiknya diprioritaskan untuk pertumbuhan optimal?
- Kategori pohon apa yang paling cocok untuk tujuan peningkatan tinggi pohon?
- Bagaimana prioritas penanaman jika tujuan bisnisnya memaksimalkan tinggi pohon?

---

## 🔑 Hasil Temuan Utama

- **Kategori ENDEMIK** mendominasi 8 dari 10 jenis pohon prioritas dengan rata-rata tinggi **292–395 cm**
- **Kategori CEPAT TUMBUH** unggul untuk pertumbuhan jangka pendek dengan rata-rata **223 cm** dan populasi terbesar (247.280 individu)
- Model prediksi (Random Forest R²=9.6%) menunjukkan bahwa jenis dan kategori pohon saja belum cukup sebagai prediktor tinggi yang kuat
- **Strategi bisnis optimal:** alokasi **70% lahan** untuk spesies Cepat Tumbuh dan **30% lahan** untuk spesies Endemik tertinggi

---

## 🛠️ Library yang Digunakan

```python
import pandas as pd
import numpy as np
import matplotlib.pyplot as plt
import seaborn as sns
from sklearn.ensemble import RandomForestRegressor
from sklearn.linear_model import LinearRegression
from sklearn.model_selection import train_test_split, cross_val_score
from sklearn.preprocessing import LabelEncoder
from sklearn.metrics import mean_absolute_error, r2_score, mean_squared_error
```

---

## ▶️ Cara Menjalankan

1. Clone atau download repository ini
2. Pastikan semua library sudah terinstall:
   ```bash
   pip install pandas numpy matplotlib seaborn scikit-learn
   ```
3. Buka file `dataanalyst.ipynb` menggunakan Jupyter Notebook atau VS Code
4. Jalankan seluruh cell secara berurutan dari atas ke bawah
5. Pastikan file `00_raw_material_to_analyze.csv` berada dalam satu folder yang sama

---

## 📋 Informasi Dataset

| Kolom | Tipe Data | Keterangan |
|---|---|---|
| `idpengukuran` | object | ID unik setiap pengukuran |
| `idpohon` | object | ID unik setiap pohon |
| `label_pohon` | object | Label pohon |
| `blok` | object | Blok lokasi penanaman |
| `jenis_pohon` | object | Nama spesies pohon |
| `kategori_jenis_pohon` | object | Kategori pohon (Endemik, Cepat Tumbuh, dll.) |
| `tanggal_pengukuran` | datetime | Tanggal dilakukan pengukuran |
| `pengukuran` | object | Sesi pengukuran (Pengukuran 1, 2, dst.) |
| `tinggi_pohon_cm` | integer | Tinggi pohon dalam satuan cm |

---
> Dibuat Oleh :
> Ghozi Alvin Karim