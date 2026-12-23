# Proyek Akhir Pembelajaran Mesin — Kelompok 2

## Klasifikasi Multikelas Jenis Kacang Kering (Dry Bean) Berdasarkan Fitur Morfologi Biji Menggunakan Decision Tree, K-Nearest Neighbors, dan Multilayer Perceptron

**Mata kuliah:** KEB1315 Pembelajaran Mesin (Kelas P1)  
**Program studi:** Sarjana Kecerdasan Buatan, Sekolah Sains Data, Matematika dan Informatika, IPB University  
**Dosen pengampu:** Prof. Dr. Yeni Herdiyeni  
**Topik:** Topik 2 — Klasifikasi Multikelas Jenis Kacang (UCI Dry Bean, ID 602)

---

## Anggota Kelompok

| Nama | NIM | Peran |
|---|---|---|
| Danish Hafid Wibisono | M0405241055 | Domain dan EDA |
| Malika Azkia Kindah | M0405241066 | Prapemrosesan dan validasi |
| Athaya Nasywa | M0405241011 | Implementasi model |
| Muhammad Firman Fadhlurrahman | M0405241054 | Evaluasi dan integrasi |
| M Gilbran Firdiansyah | M0405241043 | Evaluasi dan integrasi |

---

## Ringkasan Proyek

Proyek ini mengklasifikasikan tujuh jenis kacang kering (BARBUNYA, BOMBAY, CALI, DERMASON, HOROZ, SEKER, SIRA) dari 16 fitur morfologi biji pada dataset Dry Bean (UCI ID 602). Data berisi 13.611 observasi tanpa missing value, dengan distribusi kelas tidak seimbang (rasio kelas terbesar terhadap terkecil 6,79:1).

- Pembagian data: stratified train–test split 80:20 (10.888 latih / 2.723 uji).
- Prapemrosesan (standardisasi) berada di dalam `Pipeline` dan dipelajari hanya dari data latih.
- Validasi: stratified 5-fold cross-validation pada data latih dengan macro-F1 sebagai metrik utama.
- Model: baseline kelas mayoritas, Decision Tree, K-Nearest Neighbors (KNN), dan Multilayer Perceptron (MLP).
- Tuning hyperparameter dilakukan hanya dengan data latih; data uji dievaluasi sekali di akhir.

### Hasil utama

| Model | Macro-F1 validasi silang | Catatan |
|---|---|---|
| Baseline mayoritas | 0,0591 | Pembanding |
| Decision Tree | 0,9187 | — |
| KNN | 0,9382 | — |
| MLP | **0,9451 ± 0,0042** | Model terpilih |

Pada data uji, MLP mencapai **accuracy 0,9251** dan **macro-F1 0,9374**. Pasangan kelas yang paling sering tertukar adalah DERMASON–SIRA, sedangkan BOMBAY terklasifikasi sempurna. Keunggulan MLP atas KNN relatif kecil, sehingga model yang lebih kompleks tidak selalu memberikan peningkatan yang berarti.

---

## Dataset

- **Nama:** Dry Bean Dataset (UCI Machine Learning Repository, ID 602)
- **Sumber:** https://archive.ics.uci.edu/dataset/602/dry+bean+dataset
- **DOI:** https://doi.org/10.24432/C50S4B
- **Lisensi:** CC BY 4.0
- **Referensi:** Koklu, M., & Ozkan, I. A. (2020). Multiclass classification of dry beans using computer vision and machine learning techniques. *Computers and Electronics in Agriculture*, 174, 105507. https://doi.org/10.1016/j.compag.2020.105507
- **Berkas lokal:** `dataset/DryBeanDataset/` (`Dry_Bean_Dataset.xlsx`, `.arff`, `.txt`)

Notebook memuat dataset dari folder lokal `dataset/DryBeanDataset/`; bila file lokal tidak tersedia, notebook mengambil dataset langsung dari UCI melalui `ucimlrepo` atau mengunduh arsip resmi UCI.

---

## Struktur Repositori

```text
.
├── dry_bean_classification.ipynb          # Notebook utama (EDA, pemodelan, tuning, evaluasi)
├── dataset/
│   └── DryBeanDataset/                    # Dataset resmi UCI ID 602
├── outputs/
│   ├── figures/                           # Gambar hasil eksperimen
│   └── *.csv                              # Tabel metrik, CV, tuning, analisis kesalahan
├── LaporanAkhir_DryBean_Kelompok 2.docx   # Laporan akhir (Word)
├── LaporanAkhir_DryBean_Kelompok 2.pdf    # Laporan akhir (PDF)
├── DryBean_Kelompok 2_P1.pptx             # Slide presentasi
├── Naskah Presentasi Dry Bean - Kelompok 2.pdf
├── data_dictionary.md                     # Kamus data
├── requirements.txt                       # Daftar dependensi Python
└── README.md
```

---

## Cara Menjalankan Notebook

1. Buka `dry_bean_classification.ipynb` di Jupyter Notebook atau Google Colab.
2. Pasang dependensi dengan `pip install -r requirements.txt`, atau di Google Colab jalankan `%pip install -q ucimlrepo openpyxl requests` (lihat sel Dependensi di awal notebook). Pustaka utama: `numpy`, `pandas`, `scikit-learn`, `matplotlib`, `openpyxl`, `requests`, `ucimlrepo`.
3. Jalankan seluruh sel dari atas ke bawah. Notebook menggunakan `RANDOM_STATE = 42` dan menulis hasil ke folder `outputs/`.
4. Hasil yang sudah dijalankan tersedia di folder `outputs/`, sehingga tabel dan gambar dapat diperiksa tanpa menjalankan ulang pelatihan.

---

## Dokumen dan Tautan

- **Laporan akhir:** `LaporanAkhir_DryBean_Kelompok 2.pdf` (`LaporanAkhir_DryBean_Kelompok 2.docx`)
- **Slide presentasi:** `DryBean_Kelompok 2_P1.pptx`
- **Naskah presentasi:** `Naskah Presentasi Dry Bean - Kelompok 2.pdf`
- **Video presentasi (10 menit):** https://drive.google.com/file/d/1zhs-OQy99MGpVCcfrbIQr-C6GAgwDjS0/view?usp=sharing
- **Repositori GitHub:** https://github.com/DanishXD/PROJECT-AKHIR-ML-KELOMPOK-2
