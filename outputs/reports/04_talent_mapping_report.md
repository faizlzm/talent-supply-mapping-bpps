# Laporan Tahap 4 · Talent Mapping

**Snapshot sumber** 29 Desember 2026  
**Input** [Pool awal Tahap 3](../../data/processed/pegawai_filtered.xlsx), sheet CANDIDATE_POOL, dan [KAMUS.xlsx](../../data/raw/KAMUS.xlsx), sheet JF dan BALAI  
**Hasil** [pegawai_mapped.xlsx](../../data/processed/pegawai_mapped.xlsx) dan [notebook](../../notebooks/04_talent_mapping.ipynb)

## 1. Hasil klasifikasi

Sebanyak **2.006 dari 2.354 kandidat awal** masuk pool sementara. Sebanyak **348 JF Non PU Non Formasi** dikeluarkan dari pool dan tetap tercatat pada MAPPING_ALL serta EXCLUDED_NON_FORMASI. Seluruh 1.907 JF PU masuk pool sementara. Dari 447 JF Non PU, 99 masuk pool dan 348 tercatat dalam eksklusi.

| Kategori hasil | Jumlah | Status |
|---|---:|---|
| JF PU Formasi | 300 | Masuk pool sementara |
| JF Non PU Formasi | 99 | Masuk pool sementara |
| JF PU Non Formasi | 1.607 | Masuk pool sementara |
| JF Non PU Non Formasi | 348 | Eksklusi dengan audit |
| Ditahan untuk review klasifikasi | 0 | Tidak ada |
| **Total kandidat awal** | **2.354** | **Seluruhnya tercatat** |

Kamus memuat 13 nomenklatur JF PU dan 20 JF Non PU. Pencocokan menggunakan nama lengkap dan jenjang setelah penyamaan kapitalisasi dan spasi. Seluruh nama jabatan sumber dan kategori awal tetap tersimpan. Keputusan memakai daftar pada bidang asal, dengan 0 kecocokan lintas bidang, 0 kecocokan pada kedua bidang, dan 0 nomenklatur kosong.

## 2. Formasi khusus DKI Jakarta

Dua nomenklatur bertanda HANYA DKI JAKARTA pada sheet JF masing-masing muncul sekali di pool awal. Keduanya dihitung dalam **300 JF PU Formasi** untuk ketersediaan nasional, dengan FORMASI_KHUSUS_DKI dan catatan cakupan kamus. Provinsi dan Balai asal dipertahankan dalam data dan rekap.

| Nomenklatur khusus | Provinsi asal | Balai asal | Wilayah rekap | Jumlah |
|---|---|---|---|---:|
| ANALIS PEMBIAYAAN INFRASTRUKTUR PEKERJAAN UMUM DAN PERUMAHAN AHLI MUDA | Maluku | Balai Pelaksanaan Jalan Nasional Maluku | Maluku | 1 |
| ANALIS PEMBIAYAAN INFRASTRUKTUR PEKERJAAN UMUM DAN PERUMAHAN AHLI PERTAMA | Sumatera Utara | Balai Besar Pelaksanaan Jalan Nasional Sumatera Utara | Sumatera Utara | 1 |

Kedua baris mendapat penanda REVIEW_DKI_ASAL_LUAR. Penanda mencatat kasus asal luar DKI untuk peninjauan pengguna dan mempertahankan cakupan formasi pada DKI.

## 3. Distribusi pool sementara

### Unor

| Unor | JF PU Formasi | JF Non PU Formasi | JF PU Non Formasi | Total kandidat |
|---|---:|---:|---:|---:|
| Ditjen SDA | 2 | 42 | 636 | 680 |
| Ditjen Bina Marga | 2 | 27 | 901 | 930 |
| Ditjen Cipta Karya | 296 | 14 | 1 | 311 |
| Ditjen Bina Konstruksi | 0 | 16 | 69 | 85 |
| **Total** | **300** | **99** | **1.607** | **2.006** |

### Balai asal dan nomenklatur

REKAP_BALAI mencakup **164 pasangan Unor dan Balai** yang lolos cakupan organisasi Tahap 3. Sebanyak 149 pasangan mempunyai kandidat akhir sementara dan **15 pasangan** tercantum dengan nol kandidat. REKAP_JABATAN memuat **33 nomenklatur** pada pool sementara. Keduanya menggunakan urutan kategori yang sama seperti rekap Unor.

### Wilayah BPPS

Seluruh 2.354 kandidat awal berhasil dipetakan ke 33 wilayah kamus. Sebanyak 70 kandidat awal dengan provinsi asal Sulawesi Utara atau Gorontalo direkap pada SULAWESI UTARA - GORONTALO, dan 54 di antaranya masuk pool sementara. Angka wilayah di bawah mengukur ketersediaan menurut asal pegawai.

| Wilayah BPPS | JF PU Formasi | JF Non PU Formasi | JF PU Non Formasi | Total kandidat |
|---|---:|---:|---:|---:|
| Aceh | 5 | 3 | 82 | 90 |
| Sumatera Utara | 13 | 6 | 64 | 83 |
| Sumatera Barat | 4 | 2 | 34 | 40 |
| Riau | 7 | 0 | 30 | 37 |
| Kepulauan Riau | 7 | 0 | 36 | 43 |
| Jambi | 1 | 2 | 33 | 36 |
| Bengkulu | 7 | 3 | 28 | 38 |
| Sumatera Selatan | 6 | 5 | 59 | 70 |
| Kepulauan Bangka Belitung | 10 | 2 | 25 | 37 |
| Lampung | 4 | 7 | 55 | 66 |
| DKI Jakarta | 14 | 2 | 50 | 66 |
| Jawa Barat | 51 | 12 | 217 | 280 |
| Banten | 2 | 3 | 62 | 67 |
| Jawa Tengah | 20 | 9 | 135 | 164 |
| DI Yogyakarta | 11 | 5 | 37 | 53 |
| Jawa Timur | 25 | 8 | 92 | 125 |
| Bali | 6 | 1 | 11 | 18 |
| Nusa Tenggara Barat | 6 | 0 | 29 | 35 |
| Nusa Tenggara Timur | 4 | 3 | 35 | 42 |
| Kalimantan Barat | 6 | 0 | 29 | 35 |
| Kalimantan Tengah | 5 | 1 | 25 | 31 |
| Kalimantan Selatan | 4 | 0 | 38 | 42 |
| Kalimantan Timur | 15 | 2 | 51 | 68 |
| Kalimantan Utara | 8 | 0 | 17 | 25 |
| Sulawesi Utara - Gorontalo | 11 | 10 | 33 | 54 |
| Sulawesi Tengah | 2 | 0 | 32 | 34 |
| Sulawesi Selatan | 16 | 2 | 88 | 106 |
| Sulawesi Tenggara | 4 | 1 | 30 | 35 |
| Sulawesi Barat | 11 | 1 | 23 | 35 |
| Maluku | 3 | 3 | 25 | 31 |
| Maluku Utara | 8 | 1 | 25 | 34 |
| Papua | 3 | 2 | 50 | 55 |
| Papua Barat | 1 | 3 | 27 | 31 |
| **Total** | **300** | **99** | **1.607** | **2.006** |

## 4. Temuan untuk konfirmasi

- **Nomenklatur:** 12 nama JF PU (1.607 pegawai) dan 18 nama JF Non PU (348 pegawai) tanpa padanan persis di daftar bidangnya tercatat pada MAPPING_REVIEW. Nama tersebut diklasifikasikan menurut aturan Non Formasi pada snapshot kamus saat ini. Contohnya, Penata Kelola Jalan dan Jembatan Ahli Muda belum tercantum pada daftar PU, dan Pranata Keuangan APBN Penyelia memiliki jenjang berbeda dari entri Terampil pada daftar Non PU. Konfirmasi cakupan referensi dan jenjang diperlukan jika hasil ini akan diperbarui.
- **DKI:** Tinjau dua kasus asal Maluku dan Sumatera Utara dengan penanda formasi khusus DKI.
- **Cakupan organisasi:** Delapan catatan unit dari audit Tahap 3 diteruskan. Dua menyangkut struktur atau lingkup unit, lima menyangkut nama Balai dengan dua wilayah, dan satu menyangkut label Jakarta Metropolitan. Cakupan penyaringan tetap sama.
- **Rangkap perbendaharaan:** 303 kandidat akhir sementara memiliki teks jabatan rangkap. Dua entri memuat indikasi eksplisit Kuasa Pengguna Anggaran pada awal uraian dan ditandai. Keduanya tetap dalam pool. Status aktif dan sementara perlu dikonfirmasi sebelum penanda dipakai untuk keputusan kepegawaian.

## 5. Validasi dan keluaran

| Checkpoint | Hasil |
|---|---|
| Kandidat awal dan kategori sumber | 2.354, terdiri dari 1.907 JF PU dan 447 JF Non PU |
| Referensi kamus | 13 JF PU, 20 JF Non PU, 2 PU khusus DKI, 33 wilayah BPPS |
| Rekonsiliasi hasil | 2.006 masuk pool, 348 eksklusi, 0 ditahan untuk keputusan klasifikasi |
| Kategori final | Satu kategori per kandidat terklasifikasi. Total 300 + 99 + 1.607 = 2.006 |
| Kekhususan DKI | 2 klasifikasi nasional dengan tanda khusus. Keduanya dicatat menurut provinsi dan Balai asal |
| Wilayah gabungan | Sulawesi Utara dan Gorontalo digabung sesuai label kamus. Tidak ada kandidat awal gagal dipetakan |
| Rekap Unor, Balai, wilayah, dan jabatan | Masing-masing merekonsiliasi 2.006 kandidat dan jumlah tiap kategori |
| Integritas NIP dan data | 2.354 NIP unik pada MAPPING_ALL, tersimpan sebagai teks 18 digit. Kolom input dan hasil per baris cocok saat dibaca ulang |
| Integritas berkas | Checksum keenam berkas input dan referensi tetap sama |
| Reproduksibilitas | Seluruh sel notebook berjalan tanpa error di Conda bpps-talent |

Jalankan notebook dari direktori proyek dengan environment bpps-talent yang sudah tersedia.

    conda run -n bpps-talent jupyter nbconvert --to notebook --execute --inplace --ExecutePreprocessor.timeout=180 notebooks/04_talent_mapping.ipynb

Workbook memuat MAPPING_ALL, TALENT_POOL, tiga sheet kategori final, EXCLUDED_NON_FORMASI, empat rekap, MAPPING_REVIEW, VALIDATION, dan REFERENSI_JF. Sheet individu diperuntukkan bagi penggunaan internal.

Tahap 4 selesai. Talent Ranking menunggu persetujuan.
