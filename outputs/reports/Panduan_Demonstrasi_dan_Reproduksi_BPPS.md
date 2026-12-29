# Panduan Demonstrasi dan Reproduksi Talent Supply Mapping BPPS

**Status hasil** Draf tervalidasi secara teknis. Catatan konfirmasi masih perlu ditindaklanjuti sebelum hasil dipakai untuk keputusan kepegawaian.

## Materi yang dikirim langsung kepada pimpinan

Kirim tiga file agregat berikut melalui kanal organisasi yang disetujui.

1. `outputs/reports/03_Laporan_Analisis_Talent_Supply_BPPS.docx` untuk ringkasan eksekutif, tiga problem statement, rekomendasi, dan keterbatasan.
2. `outputs/excel/01_Rekap_Talent_Supply_BPPS.xlsx` untuk tabel rekap dan grafik agregat.
3. `outputs/visualizations/ps1_talent_distribution_by_unor.png`, `ps2_talent_composition_by_unor.png`, dan `ps3_age_distribution_by_category.png` sebagai gambar untuk presentasi.

Notebook `notebooks/06_talent_analysis.ipynb` dan workbook `outputs/excel/talent_analysis_summary.xlsx` dapat disertakan jika pimpinan ingin memeriksa metode atau tabel agregat yang membentuk grafik. README dan laporan tahapan tersedia di repository GitHub. Semua hasil tetap berstatus sementara sampai catatan konfirmasi ditangani.

## Ringkasan yang dapat disampaikan

Pool sementara berisi **2.006 kandidat unik** dengan komposisi 300 JF PU Formasi, 99 JF Non PU Formasi, dan 1.607 JF PU Non Formasi. Kandidat berasal dari 149 pasangan Unor dan Balai. Lima belas pasangan tidak memiliki kandidat akhir. Rasio 20,58% memakai denominator 9.747 pegawai PNS pada empat Ditjen dan unit berawalan BALAI dalam snapshot dataset.

Rasio itu menggambarkan cakupan data yang dianalisis. Angka tersebut tidak mewakili seluruh pegawai aktual di Kementerian PU. Kategori formasi mengukur kecocokan nomenklatur pada kamus. Ranking adalah urutan administratif sesuai kategori, usia, lalu nama. Hasil ini tidak menetapkan kompetensi, kelayakan mutasi, alokasi, maupun penempatan.

## Jika pimpinan ingin menjalankan ulang EDA dari agregat publik

Clone repository dan masuk ke direktori proyek.

```bash
git clone https://github.com/faizlzm/talent-supply-mapping-bpps.git
cd talent-supply-mapping-bpps
```

Jalankan notebook dari environment Conda `bpps-talent` yang sudah tersedia. Perintah ini membaca hasil antara teragregasi dan sumber kamus yang tersedia pada komputer, kemudian membangun ulang grafik dan workbook EDA.

```bash
conda run -n bpps-talent jupyter nbconvert --to notebook --execute --inplace --ExecutePreprocessor.timeout=180 notebooks/06_talent_analysis.ipynb
```

Repository GitHub memuat laporan, grafik, workbook agregat, dan notebook. Repository tidak memuat file sumber pegawai, KAMUS, workbook pemetaan atau ranking internal, maupun referensi historis. Karena itu, perintah Tahap 6 memerlukan file lokal berikut.

- `data/raw/KAMUS.xlsx`
- `data/raw/pegawai-terpilih-2026-12-29.xlsx`
- `data/processed/pegawai_cleaned.xlsx`
- `data/processed/pegawai_filtered.xlsx`
- `data/processed/pegawai_mapped.xlsx`
- `data/processed/pegawai_ranked.xlsx`
- `references/Proposal_Implementasi_Talent_Supply_Mapping_BPPS.docx`
- `references/Potensi.zip`
- `outputs/reports/01_data_understanding_report.md` sampai `05_talent_ranking_report.md`

Notebook memakai jalur relatif dari direktori proyek dan memverifikasi integritas sumber dengan checksum. Jangan mengganti versi file input tanpa membuat snapshot dan validasi yang sesuai.

## Jika pimpinan berwenang mereproduksi alur dari awal

Sediakan file sumber melalui kanal internal berakses terbatas. Setiap orang yang menjalankan alur penuh perlu memiliki dataset pegawai terbaru, KAMUS, proposal, dan referensi historis sesuai daftar di atas. Setelah file berada di struktur folder yang sama, notebook dijalankan berurutan.

```bash
conda run -n bpps-talent jupyter nbconvert --to notebook --execute --inplace --ExecutePreprocessor.timeout=180 notebooks/01_data_understanding.ipynb
conda run -n bpps-talent jupyter nbconvert --to notebook --execute --inplace --ExecutePreprocessor.timeout=180 notebooks/02_data_cleaning.ipynb
conda run -n bpps-talent jupyter nbconvert --to notebook --execute --inplace --ExecutePreprocessor.timeout=180 notebooks/03_data_filtering.ipynb
conda run -n bpps-talent jupyter nbconvert --to notebook --execute --inplace --ExecutePreprocessor.timeout=180 notebooks/04_talent_mapping.ipynb
conda run -n bpps-talent jupyter nbconvert --to notebook --execute --inplace --ExecutePreprocessor.timeout=180 notebooks/05_talent_ranking.ipynb
conda run -n bpps-talent jupyter nbconvert --to notebook --execute --inplace --ExecutePreprocessor.timeout=180 notebooks/06_talent_analysis.ipynb
```

Notebook Tahap 7 membangun dokumen akhir dari workbook ranking internal dan hasil EDA. Notebook itu tidak dapat dijalankan penuh dari clone publik selama workbook ranking belum tersedia secara internal.

## File internal yang tidak dikirim melalui repository publik

File berikut dapat mengandung identitas pribadi dan hanya dibagikan jika penerima berwenang serta kanal internal telah disetujui.

- Dataset sumber dan semua workbook pegawai di `data/`.
- `outputs/excel/02_Talent_Pool_BPPS_Internal.xlsx`.
- Proposal dan arsip referensi internal di `references/`.

Gunakan workbook Talent Pool internal hanya bila penerima memang memerlukan daftar tingkat pegawai. Untuk rapat pimpinan yang membahas temuan umum, kirim laporan dan rekap agregat.

## Konfirmasi yang masih terbuka

Hasil masih menunggu tinjauan nomenklatur tanpa padanan, cakupan sejumlah unit, penerapan dua formasi khusus DKI untuk asal luar DKI, tanggal acuan usia, status dua indikasi rangkap KPA, dan tiga golongan kosong yang dicatat pada tahap Filtering.
