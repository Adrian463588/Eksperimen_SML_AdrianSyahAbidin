# Credit Risk Preprocessing & EDA Pipeline 📊🔬
> **Fase Eksperimen & Otomatisasi Preprocessing Data Profil Nasabah (Kriteria 1 Advanced)**

[![Python Version](https://img.shields.io/badge/python-3.12-blue.svg?logo=python&logoColor=white)](https://www.python.org/)
[![Scikit-Learn](https://img.shields.io/badge/scikit--learn-v1.5.2-orange?logo=scikit-learn&logoColor=white)](https://scikit-learn.org/)
[![GitHub Actions](https://img.shields.io/badge/CI%2FCD-GitHub%20Actions-brightgreen?logo=github-actions&logoColor=white)](https://github.com/features/actions)
[![DevSecOps](https://img.shields.io/badge/DevSecOps-Husky%20Hook-red?logo=git&logoColor=white)](https://git-scm.com/)

Repositori ini memuat tahap pertama dari siklus MLOps Proyek Kelayakan Kredit. Repositori ini bertanggung jawab atas analisis data eksploratif (EDA) secara manual, penanganan data hilang (*missing values*), standardisasi skala data numerik, pengodean variabel kategorikal, otomatisasi preprocessing menggunakan skrip modular Python, serta integrasi alur kerja Continuous Integration (CI).

---

## 📁 Struktur Repositori

```text
Eksperimen_SML_AdrianSyahAbidin/
├── .github/
│   └── workflows/
│       └── preprocessing_ci.yml          # GitHub Actions workflow untuk data pipeline
│
├── .husky/
│   └── pre-commit                        # Git hook lokal untuk perlindungan commit
│
├── credit_risk_raw/
│   ├── credit_risk_dataset.csv            # Dataset mentah nasabah (raw)
│   └── generate_dataset.py               # Skrip generate data sintetis nasabah
│
├── preprocessing/
│   ├── Eksperimen_AdrianSyahAbidin.ipynb # Notebook Colab lengkap dengan analisis EDA & preprocessing
│   ├── automate_AdrianSyahAbidin.py      # Modul otomatisasi preprocessing data (DRY)
│   └── credit_risk_preprocessing/        # Output dataset bersih hasil preprocessing
│       ├── credit_risk_train.csv         # Data train bersih siap latih
│       └── credit_risk_test.csv          # Data test bersih siap uji
│
├── detect_secrets.py                     # Skrip pemindai kebocoran kredensial lokal & CI
├── package.json                          # Konfigurasi npm package untuk Husky
└── package-lock.json
```

---

## ⚙️ Logika Pengolahan Data (Preprocessing Pipeline)

Alur kerja otomatisasi pada skrip [**`preprocessing/automate_AdrianSyahAbidin.py`**](file:///d:/Dicoding/MembangunSistemMachineLearning/ProyekAkhir/Eksperimen_SML_AdrianSyahAbidin_Repo/preprocessing/automate_AdrianSyahAbidin.py) mencakup:
1. **Imputasi Missing Values**:
   * Kolom numerik `person_emp_length` diimputasi menggunakan median.
   * Kolom numerik `loan_int_rate` diimputasi menggunakan median.
2. **Standard Scaling**:
   * Melakukan standardisasi skala (`StandardScaler`) pada kolom numerik `person_income` dan `loan_amnt` agar model Machine Learning berbasis pohon/jarak dapat berlatih optimal tanpa bias skala.
3. **Encoding Variabel Kategori**:
   * Melakukan label encoding pada kolom kategorik `person_home_ownership` dan `loan_intent` agar bernilai numerik yang valid untuk dibaca algoritma pemodelan.

---

## 🛡️ Standar DevSecOps

Repositori ini menerapkan standar keamanan **DevSecOps** yang ketat:
* **Husky Git Hook**: Mencegah developer melakukan commit yang tidak sengaja mengandung rahasia/token penugasan asli (seperti API key, password, token DagsHub) dengan mengeksekusi skrip `detect_secrets.py` sebelum proses commit diselesaikan.
* **Double-Gate CI Scan**: Workflow CI (`preprocessing_ci.yml`) secara otomatis memindai seluruh file menggunakan `detect_secrets.py` dalam mode CI untuk memblokir jalannya aksi jika kredensial bocor terdeteksi di repositori online.

---

## 🚀 Panduan Menjalankan Preprocessing Secara Lokal

### Prasyarat
* Python 3.12 terinstal di komputer.
* Git terinstal.

### Langkah-Langkah:
1. **Kloning Repositori**:
   ```bash
   git clone https://github.com/Adrian463588/Eksperimen_SML_AdrianSyahAbidin.git
   cd Eksperimen_SML_AdrianSyahAbidin
   ```
2. **Install Dependensi & Inisialisasi Git Hooks**:
   ```bash
   pip install numpy pandas scikit-learn
   npm install
   ```
3. **Jalankan Skrip Otomatisasi Preprocessing**:
   ```bash
   python preprocessing/automate_AdrianSyahAbidin.py \
     --input credit_risk_raw/credit_risk_dataset.csv \
     --output-dir preprocessing/credit_risk_preprocessing
   ```
   *Skrip ini akan membagi dataset menjadi 80% training set (`credit_risk_train.csv`) dan 20% test set (`credit_risk_test.csv`) secara otomatis setelah memproses data.*
