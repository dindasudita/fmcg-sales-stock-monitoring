# Monitoring Penjualan, Ketersediaan Stok & Kualitas Data Laporan FMCG (2022–2024)

**Dashboard interaktif (Tableau Public):** (https://public.tableau.com:9443/views/FMCGSalesStockDataQualityMonitoring/MonitoringPenjualanStok?:language=en-US&:sid=&:redirect=auth&:display_count=n&:origin=viz_share_link)

Proyek portofolio yang mensimulasikan pekerjaan staf *data management & analytics* di perusahaan FMCG: menerima laporan penjualan harian dari beberapa area dan kanal, **memvalidasi kualitas datanya lebih dulu**, lalu menyajikannya dalam dashboard untuk memantau penjualan, ketersediaan stok, dan efektivitas promosi.

> Catatan: dataset yang dipakai adalah **data sintetis (simulasi)** dari Kaggle, dengan wilayah di Polandia dan mata uang harga yang tidak disebutkan. Angka-angka di bawah menggambarkan dataset ini, bukan perusahaan nyata.

![Dashboard Monitoring Penjualan & Stok](images/dashboard_monitoring.png)
![Dashboard Kualitas Data Laporan](images/dashboard_kualitas_data.png)

---

## Pertanyaan bisnis

1. Bagaimana tren penjualan bulanan 2022–2024? Apakah kenaikannya karena ada SKU baru, atau karena penjualan per SKU memang naik?
2. Area dan kanal mana yang penjualan dan stockout-nya paling perlu perhatian?
3. Seberapa besar pengaruh promosi terhadap penjualan di tiap kategori?
4. SKU mana yang paling sering mengalami stockout?
5. Seberapa lengkap laporan harian yang masuk untuk setiap SKU, area, dan kanal?

## Data

- **Sumber:** [FMCG Daily Sales Data (2022–2024), Kaggle](https://www.kaggle.com/datasets/beatafaron/fmcg-daily-sales-data-to-2022-2024)
- **Ukuran:** 190.757 baris × 14 kolom, periode 21/01/2022–31/12/2024
- **Isi:** 30 SKU, 5 kategori (Yogurt, Milk, ReadyMeal, SnackBar, Juice), 3 kanal (Retail, Discount, E-commerce), 3 area (PL-Central, PL-North, PL-South), serta harga, promosi, stok, pengiriman, dan unit terjual per hari

File CSV mentah tidak diunggah ke repo ini. Silakan unduh langsung dari Kaggle melalui link di atas.

## Tools

| Tahap | Tools |
|---|---|
| Import, validasi, dan pemeriksaan kualitas data | Microsoft Excel **Power Query**, rumus Excel (COUNTIF, COUNTA, SUM, MIN, MAX, AVERAGE) |
| Dashboard | Tableau Public (calculated field, filter, dashboard interaktif) |

## Proses

### 1. Import data dengan Power Query
- Data diimpor dari CSV. Langkah *Changed Type* otomatis dihapus karena Excel berlokasi Indonesia membaca harga `2.38` sebagai `238`. Tipe kolom `date` dan `price_unit` diatur ulang memakai **locale English (United States)**.
- Kontrol: harga per unit harus berada di kisaran 1,5–9 dan total baris harus 190.757.

### 2. Kolom bantu
| Kolom | Rumus Power Query | Fungsi |
|---|---|---|
| `revenue_est` | `[price_unit] * [units_sold]` | estimasi pendapatan |
| `status_data` | `if [units_sold] < 0 or [stock_available] < 0 or [delivered_qty] < 0 then "Invalid: nilai negatif" else "Valid"` | menandai baris tidak valid **tanpa menghapusnya** |
| `is_stockout` | `if [stock_available] = 0 then 1 else 0` | penanda hari stok kosong |

### 3. Query pemeriksaan
- `cek_duplikat`: mencari laporan ganda untuk kombinasi tanggal–SKU–kanal–area yang sama.
- `cek_master_sku`: memeriksa konsistensi kemasan dan harga per SKU.
- `cek_kelengkapan`: membandingkan jumlah hari yang memiliki laporan dengan jumlah hari seharusnya, untuk setiap SKU–kanal–area.

### 4. Dashboard Tableau
Baris berstatus *Invalid* dikecualikan melalui *data source filter*. Calculated field yang dipakai: `Stockout Rate`, `Avg Unit per Laporan`, `Jumlah SKU Aktif`, `Unit Promo`, `Unit Non-Promo`, dan `Promo Uplift`.

## Hasil pemeriksaan kualitas data

| Pemeriksaan | Hasil | Tindak lanjut |
|---|---|---|
| Total baris | 190.757 | Sama dengan file asli |
| Laporan duplikat | 0 | — |
| Baris bernilai negatif | 3 (SN-028 26/07/2023 Discount PL-South; SN-010 21/09/2023 Retail PL-Central; RE-007 14/03/2024 Discount PL-Central) | Ditandai Invalid, dikecualikan dari analisis, perlu dikonfirmasi ke pengirim laporan |
| Hari stok kosong | 3.860 baris (2,02%) | Dipantau sebagai KPI stockout |
| Konsistensi master data SKU | Setiap SKU tercatat dengan 3 jenis kemasan dan harga 1,5–9 | Harga hanya dipakai untuk estimasi pendapatan; master data perlu dirapikan |
| Kelengkapan laporan harian | Rata-rata 84,98% (81,16%–88,79%) | ±15% laporan tidak masuk, merata di semua area dan kanal |

## Temuan utama

1. **Pertumbuhan sampai Mei 2023 didorong peluncuran SKU baru.** Jumlah SKU aktif naik dari 2 menjadi 30. Setelah jumlah SKU stabil, penjualan mengikuti **pola musiman**: puncak di Juni–Juli (tertinggi Juli 2023: 170.661 unit) dan terendah di Oktober–Desember.
2. **Rata-rata unit per laporan turun ±8,5% pada 2024** (18,9 vs 20,7 pada 2023), padahal jumlah SKU sama. Pertumbuhan tidak lagi datang dari produk baru.
3. **Promosi menaikkan rata-rata unit terjual ±95%** (95,31%). Pengaruhnya serupa di semua kategori (93,5%–97,2%), tertinggi pada SnackBar.
4. **Stockout terjadi ±2% dan merata.** Rentang antar area dan kanal hanya 1,85%–2,17%. Di level SKU, stockout tertinggi ada pada YO-018 (2,54%), SN-030 (2,47%), dan YO-012 (2,28%).
5. **YO-018 adalah SKU dengan stockout tertinggi sekaligus salah satu yang laporannya paling tidak lengkap** (81,65% di Retail PL-Central).

## Rekomendasi

1. **Prioritaskan kelengkapan laporan.** Sekitar 15% laporan harian yang tidak masuk dapat membuat KPI penjualan dan stockout bias. Mulai follow-up dari kombinasi dengan kelengkapan terendah (misalnya SN-027 di E-commerce PL-Central, 81,16%).
2. **Siapkan stok sebelum puncak musiman Juni–Juli**, terutama untuk SKU dengan stockout di atas rata-rata (YO-018, SN-030, YO-012).
3. **Telusuri penurunan rata-rata unit per laporan pada 2024** per kategori dan kanal untuk mencari penyebabnya.
4. **Evaluasi biaya promosi sebelum menambah frekuensinya.** Promo terbukti menaikkan volume, tetapi dataset ini tidak memuat biaya promo maupun margin.
5. **Rapikan master data SKU** agar satu kode SKU mewakili satu jenis kemasan, sehingga analisis harga dan pendapatan bisa dipercaya.

## Keterbatasan

- Data sintetis, sehingga perbedaan antar area, kanal, dan kategori cenderung kecil dan pola tertentu mungkin tidak mencerminkan pasar nyata.
- Harga tidak konsisten di dalam SKU yang sama, sehingga pendapatan hanya berupa estimasi dan mata uangnya tidak diketahui.
- Analisis bersifat deskriptif. Hubungan yang ditemukan (misalnya promo dan penjualan) adalah korelasi, bukan bukti sebab-akibat.

## Struktur repositori

```
fmcg-sales-stock-monitoring/
├── README.md
├── fmcg_data_preparation.xlsx   # Power Query, kolom bantu, query pemeriksaan, sheet data_quality_check
├── fmcg_dashboard.twbx          # workbook Tableau (bisa dibuka dengan Tableau Public)
└── images/
    ├── dashboard_monitoring.png
    └── dashboard_kualitas_data.png
```

## Cara membuka

1. Unduh CSV dari Kaggle, lalu simpan di folder `data/`.
2. Buka `fmcg_data_preparation.xlsx`, klik **Enable Content**, lalu **Data → Refresh All**. Jika lokasi file berbeda, ubah path di **Data → Queries & Connections → fmcg_clean → Edit → Source**.
3. Buka `fmcg_dashboard.twbx` dengan Tableau Public (Desktop) atau lihat langsung versi online melalui link di bagian atas.
