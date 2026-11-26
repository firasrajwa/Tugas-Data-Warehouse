# Data Warehouse & Business Intelligence Dashboard (Retail & Bank)

Repository ini berisi file Excel hasil pengerjaan tugas **Data Warehouse & Business Intelligence** menggunakan Microsoft Excel (Power Query, Data Model / Power Pivot, DAX, PivotTable, PivotChart, dan Slicer) untuk dua studi kasus: **Data Retail** dan **Data Bank**.

## Identitas
* **Nama:** Firas Rajwa Adila
* **NIM:** E42240397
* **Program Studi:** Bisnis Digital

## Isi Repository
* `Tugas Data Warehouse Retail.xlsx` — Pemodelan tabel fakta dan dimensi (`Fakta_Penjualan`, `Dim_Tanggal`, `Dim_Produk`, `Dim_Channel`), perhitungan metrik utama (`Total Omzet`, `Total Kuantitas`, `Rata-Rata Nilai Transaksi`, `Rata-Rata Kuantitas`), serta *sheet* `Dashboard` dengan empat *PivotTable*/*PivotChart* dan *Slicer* interaktif.
* `Tugas Data Warehouse Bank.xlsx` — Pengolahan data nasabah (`Data_Bank` dari sumber `bnk` sebanyak 10.127 baris), penambahan kolom kategori `Kelompok_Umur`, pembuatan *measure* DAX (`Total Nasabah`, `Total Transaksi`, `Total Frekuensi Transaksi`, `Rata-Rata Limit Kredit`), serta *sheet* `Dashboard` interaktif.
* `bank1.xls` — Dataset sumber data bank.

## Ringkasan Analisis
1. **Studi Kasus Retail:** Total omzet mencapai sekitar **Rp152,21 miliar** dengan total kuantitas sekitar **5,66 juta unit**, divisualisasikan berdasarkan hari (`Month`), saluran/wilayah (`Channel`), kategori produk (`Kategori Produk`), dan tipe pembelian (`Pembelian Besar / Grosir` vs `Pembelian Kecil / Eceran`), lengkap dengan *Slicer* yang terhubung via *Report Connections*.
2. **Studi Kasus Bank:** Menganalisis **10.127 nasabah** berdasarkan kelompok umur, tipe kartu (`Card_Category`), status nasabah (`Attrition_Flag`), dan kategori pendapatan, dengan *Slicer* yang terhubung ke seluruh *PivotTable* di *dashboard*.
