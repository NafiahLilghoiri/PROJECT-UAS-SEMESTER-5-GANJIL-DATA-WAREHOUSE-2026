# PROJECT-UAS-SEMESTER-5-GANJIL-DATA-WAREHOUSE-2026
Project mata kuliah **Data Warehouse** (Prodi Bisnis Digital). Project ini menganalisis harga, diskon, dan rating 273 produk kecantikan dari Zalora Indonesia. Data diambil dengan web scraping, dibersihkan, lalu dianalisis dan divisualisasikan dalam dashboard menggunakan Power Pivot dan PivotChart di Excel (bergaya Power BI).

## Identitas
- Nama: Marah Nafiah Lilghoiri
- NIM: E42240962
- Kelas: Golongan B
- Mata Kuliah: Data Warehouse
- Dosen Pengampu: Eka Yuniar, S.Kom., MMSI

## Rumusan Masalah
1. Bagaimana sebaran jumlah produk di setiap subkategori?
2. Bagaimana perbandingan harga normal dan harga jual?
3. Subkategori dan produk mana yang diskonnya tertinggi?
4. Bagaimana rating produk, dan apakah harga memengaruhinya?
5. Berapa banyak produk yang belum memiliki rating?

## Tujuan
1. Mengetahui jumlah produk per subkategori
2. Membandingkan rata-rata harga normal dan harga jual per subkategori
3. Mengidentifikasi diskon tertinggi per subkategori dan produk
4. Menganalisis rata-rata rating dan hubungannya dengan harga
5. Mengetahui proporsi produk yang belum memiliki rating

## Dataset
- File: `scraping_zalora_1.xlsx`
- Sumber: situs Zalora Indonesia, kategori kecantikan
- Metode: web scraping menggunakan [nama alat/bahasa, mis. Python Selenium + BeautifulSoup]
- Tanggal scraping: [tanggal]
- Jumlah data: 273 produk dari 7 subkategori (Parfum Wanita, Body, Make-up, Hair Care, Skin Care Treatments, Nail Care, Sunscreen)

| Kolom | Keterangan |
|---|---|
| ID | Kode produk |
| Subkategori | Subkategori produk |
| Nama Produk | Brand dan nama produk |
| Harga (Rp) | Harga jual |
| Harga Normal (Rp) | Harga sebelum diskon |
| Diskon | Potongan harga |
| Lokasi / Pengiriman | Lokasi pengiriman |
| Rating | Rating produk (1–5) |
| Link | Tautan halaman produk |

## Alur Pengerjaan
1. **Scraping:** mengambil data produk kecantikan dari Zalora (minimal 250 data).
2. **Data Cleaning:** menghapus data duplikat dan tidak lengkap, mengecek sel kosong, menandai rating "Belum ada Rating" (86 produk), menyeragamkan diskon, dan tidak memakai kolom Lokasi/Pengiriman karena isinya sama semua.
3. **Data Processing:** membuat tabel dimensi `DIM_SUBKATEGORI`, menambah `ID_Subkategori` dengan XLOOKUP, memuat ke Data Model, dan membuat relasi satu-ke-banyak dengan `FACT_PRODUK` (star schema).
4. **Analisis:** calculated column `Status_Rating` dan 5 DAX measure (Total Produk, Rata-rata Harga, Rata-rata Harga Normal, Rata-rata Diskon, Rata-rata Rating).
5. **Visualisasi:** dashboard dengan 4 KPI, 2 slicer (Status_Rating dan Nama_Subkategori), dan 8 visualisasi dari 11 pivot table.

## Hasil Utama
- Total 273 produk, rata-rata harga jual Rp503.964, rata-rata diskon 29%, rata-rata rating 4,88.
- Parfum Wanita paling banyak (61 produk) dan memiliki diskon rata-rata tertinggi (39%).
- Skincare Treatments memiliki harga jual rata-rata tertinggi (Rp1.039.184); Nail Care paling terjangkau.
- Rating tinggi dan merata (4,72–4,94) serta tidak dipengaruhi harga.
- 31,5% produk (86 produk) belum memiliki rating.

## Rekomendasi
1. Optimalisasi ulasan lewat program review pascapembelian
2. Evaluasi margin dan promo ekstrem (Parfum Wanita, diskon hingga 91%)
3. Penyeimbangan stok dan katalog, termasuk Sunscreen yang masih sedikit
4. Ekspansi data: tambah cakupan scraping dan data jumlah terjual

## Keterbatasan
Data hanya satu waktu (belum ada tren), tidak ada data jumlah ulasan dan penjualan, dan sampel Sunscreen hanya 11 produk.

## Struktur File
```
├── scraping_zalora_1.xlsx     # dataset + dashboard analisis (Power Pivot)
├── Dashboard_Zalora.pdf       # tampilan dashboard
├── Presentasi_Zalora.pptx     # slide presentasi
├── [kode_scraping.py]         # kode scraping (jika ada)
└── README.md
```

## Cara Membuka
Buka `scraping_zalora_1.xlsx` dengan Microsoft Excel (versi yang mendukung Power Pivot dan Data Model). Dashboard ada di sheet dashboard, pivot table ada di Sheet2.

## Video Presentasi
(https://youtu.be/QG5k3iZg4io?si=niPJr5n0htJQ2NTt)
