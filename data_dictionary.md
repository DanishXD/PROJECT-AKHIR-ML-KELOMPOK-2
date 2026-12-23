# Data Dictionary: Dry Bean Dataset (UCI ID 602)

Sumber: UCI Machine Learning Repository, Dry Bean, https://archive.ics.uci.edu/dataset/602/dry+bean+dataset
Lisensi: CC BY 4.0. Sitasi: Dry Bean [Dataset]. (2020). UCI Machine Learning Repository. https://doi.org/10.24432/C50S4B
Ukuran: 13.611 baris, 16 fitur, 1 target. Tidak ada missing value. Terdapat 68 baris duplikat yang dipertahankan untuk menjaga fidelitas data sumber; dampaknya terhadap skor uji diukur di notebook bagian 11.

## Fitur

| Nama Fitur | Tipe | Satuan/Skala | Deskripsi | Catatan |
|---|---|---|---|---|
| `Area` | Integer | piksel | Luas area biji dan jumlah piksel di dalam batasnya | Rentang 20.420-254.616; berkorelasi sangat kuat dengan `ConvexArea` (r = 0,9999) dan `EquivDiameter` |
| `Perimeter` | Real | piksel | Keliling biji, yaitu panjang batasnya | Rentang 524,736-1.985,370 |
| `MajorAxisLength` | Real | piksel | Jarak antara ujung-ujung garis terpanjang yang dapat ditarik dari biji | Rentang 183,601-738,860 |
| `MinorAxisLength` | Real | piksel | Garis terpanjang yang dapat ditarik dari biji tegak lurus sumbu utama | Rentang 122,513-460,198 |
| `AspectRatio` | Real | rasio (tanpa satuan) | Rasio MajorAxisLength terhadap MinorAxisLength | Nama kanonik di notebook (dipakai `ucimlrepo`); file xlsx asli memakai ejaan `AspectRation` |
| `Eccentricity` | Real | rasio (tanpa satuan) | Eksentrisitas elips yang memiliki momen sama dengan region biji | Rentang 0,219-0,911 |
| `ConvexArea` | Integer | piksel | Jumlah piksel pada poligon konveks terkecil yang memuat area biji | Rentang 20.684-263.261; sangat berkorelasi dengan `Area` |
| `EquivDiameter` | Real | piksel | Diameter lingkaran yang luasnya sama dengan area biji | Rentang 161,244-569,374 |
| `Extent` | Real | rasio (tanpa satuan) | Rasio luas biji terhadap luas bounding box (selalu <= 1) | Rentang 0,555-0,866 |
| `Solidity` | Real | rasio (tanpa satuan) | Rasio luas biji terhadap luas convex hull: Area/ConvexArea (selalu <= 1) | Rentang 0,919-0,995; variasi kecil |
| `Roundness` | Real | rasio (tanpa satuan) | Roundness, dihitung dengan (4πA)/(P²) | Nama kanonik di notebook (dipakai `ucimlrepo`); file xlsx asli memakai `roundness` |
| `Compactness` | Real | rasio (tanpa satuan) | Ukuran kebulatan objek: `EquivDiameter`/`MajorAxisLength` | Rentang 0,641-0,987; berkorelasi sangat kuat dengan `ShapeFactor3` (r = 0,9987) |
| `ShapeFactor1` | Real | rasio (tanpa satuan) | Faktor bentuk 1 | Rentang sangat kecil (0,003-0,010); [VERIFIKASI] rumus lihat paper |
| `ShapeFactor2` | Real | rasio (tanpa satuan) | Faktor bentuk 2 | Rentang sangat kecil (sekitar 0,0006-0,0037); [VERIFIKASI] rumus lihat paper |
| `ShapeFactor3` | Real | rasio (tanpa satuan) | Faktor bentuk 3 | Rentang 0,410-0,975; [VERIFIKASI] rumus lihat paper |
| `ShapeFactor4` | Real | rasio (tanpa satuan) | Faktor bentuk 4 | Rentang 0,948-1,000; hampir konstan; [VERIFIKASI] rumus lihat paper |

Catatan skala: satuan "piksel" mengacu pada citra asli biji. Rentang antarfitur sangat berbeda (ratusan ribu untuk `Area` vs seperseribu untuk `ShapeFactor2`), sehingga standardisasi diperlukan untuk model berbasis jarak (KNN) dan neural network (MLP), tetapi tidak untuk Decision Tree.

## Target

| Nama Target | Tipe | Nilai | Deskripsi |
|---|---|---|---|
| `Class` | Kategorikal (nominal) | 7 kelas | Jenis/varietas kacang kering |

## Distribusi Kelas (hasil audit data)

| Label | Jumlah | Persentase |
|---|---|---|
| DERMASON | 3.546 | 26,05% |
| SIRA | 2.636 | 19,37% |
| SEKER | 2.027 | 14,89% |
| HOROZ | 1.928 | 14,17% |
| CALI | 1.630 | 11,98% |
| BARBUNYA | 1.322 | 9,71% |
| BOMBAY | 522 | 3,84% |
| **Total** | **13.611** | **100%** |

Rasio kelas terbesar : terkecil = 6,79 : 1. Kelas BOMBAY paling sedikit, sehingga macro-F1 lebih informatif daripada accuracy saja.
