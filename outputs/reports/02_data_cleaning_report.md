# Laporan Tahap 2 · Data Cleaning

**Snapshot sumber** 29 Desember 2026  
**Hasil** [pegawai_cleaned.xlsx](../../data/processed/pegawai_cleaned.xlsx)  
**Proses** [Notebook Tahap 2](../../notebooks/02_data_cleaning.ipynb)

## 1. Hasil utama

Sheet `DATA_CLEANED` memuat **11.841 baris dan 39 kolom**. Sebanyak 24 kolom asli tersimpan dalam urutan dan dengan nilai yang sama seperti sumber. Sebanyak 15 kolom turunan menyiapkan label konsisten, komponen SKP, usia numerik, dan penanda konfirmasi golongan. Seluruh pegawai dipertahankan, termasuk tiga pegawai Balai dengan golongan kosong.

Empat sheet pendamping berisi agregat. `KUALITAS_DATA` memuat hitungan dan catatan temuan. `REVIEW_JF` memuat rekap nomenklatur untuk tinjauan pada tahap mapping. `VALIDASI_BASELINE` merekam hasil checkpoint. `KOLOM_TURUNAN` mendokumentasikan sumber kolom, transformasi, kelengkapan, dan perubahan label.

## 2. Kolom turunan

Kapitalisasi dan spasi diseragamkan hanya pada kolom turunan. Tabel ini menghitung jumlah baris yang teks turunannya berbeda dari teks sumber. Tanda pisah menandai hasil ekstraksi, konversi, atau penanda yang tidak dibandingkan sebagai teks.

| Kolom turunan | Sumber dan transformasi | Teks berubah |
|---|---|---:|
| `STATUS_PEGAWAI_STD` | `STATUS PEGAWAI`, label standar | 0 |
| `UNOR_STD` | `UNIT ORGANISASI`, label standar | 11.841 |
| `UNIT_KERJA_STD` | `UNIT KERJA / SATUAN KERJA`, label asal standar | 11.841 |
| `PROVINSI_STD` | `PROPINSI`, label asal standar | 0 |
| `GOLONGAN_STD` | `GOLONGAN`, format angka Romawi kapital dan subgolongan huruf kecil seperti `III/a` | 0 |
| `JENIS_JABATAN_STD` | `JENIS JABATAN2`, label standar | 0 |
| `KATEGORI_JABATAN_STD` | `KATEGORI`, label bidang pada data sumber | 0 |
| `NAMA_JABATAN_STD` | `NAMA JABATAN`, kapitalisasi dan spasi pada nama lengkap beserta jenjang | 11.654 |
| `SKP_STD` | `SKP TAHUN LALU`, label dan spasi sekeliling pemisah `\|\|` seragam | 11.841 |
| `JABATAN_RANGKAP_STD` | `JABATAN RANGKAP`, kapitalisasi dan spasi pada teks bebas | 1.200 |
| `GOLONGAN_PERLU_KONFIRMASI` | Penanda boolean untuk golongan kosong | — |
| `SKP_PREDIKAT` | Komponen pertama SKP | — |
| `SKP_KELENGKAPAN` | Komponen kedua SKP | — |
| `SKP_PENGIRIMAN_BKN` | Komponen ketiga SKP | — |
| `USIA_NUMERIK` | Bilangan bulat dari teks `USIA` | — |

Jumlah nama jabatan berbeda berubah dari 154 ke 151 dan jumlah teks rangkap berbeda dari 1.023 ke 1.004 setelah kapitalisasi dan spasi diseragamkan. Nama jabatan lengkap dan teks rangkap asli tersedia kembali di kolom sumber.

## 3. Temuan kualitas data

- **Golongan.** Tiga nilai kosong tetap kosong dan berpenanda `GOLONGAN_PERLU_KONFIRMASI = TRUE`. Ketiganya berada di unit berawalan BALAI. Eksklusi sementara berlaku pada Tahap 3 sampai golongan terkonfirmasi.
- **SKP.** Ketiga komponen berhasil dipisahkan untuk semua baris. Predikat `TIDAK ADA` pada 22 baris dipertahankan sebagai label eksplisit. Pada checkpoint Sangat Baik setelah golongan, 461 baris berstatus Tidak Lengkap dan 46 berstatus Tidak Terkirim BKN. Kedua status digunakan sebagai metadata.
- **Usia.** Semua nilai terbaca sebagai angka bulat positif, tanpa isian kosong atau gagal konversi. Rentang usia **22–69 tahun** dengan median **44 tahun**. Sebanyak **41 baris** berusia 60 tahun ke atas. Nilai tersebut dipertahankan dan dicatat untuk verifikasi acuan usia serta rentang atas sebelum pengurutan.
- **Nomenklatur JF.** Pada checkpoint JF, 12 nomenklatur PU (1.607 baris) dan 18 nomenklatur Non PU (348 baris) belum memiliki padanan teks pada daftar bidang yang sesuai. `REVIEW_JF` mencatat frekuensinya untuk tinjauan manual. Kapitalisasi dan spasi merupakan satu-satunya penyesuaian nomenklatur pada tahap ini.
- **Wilayah asal.** Seluruh 34 label provinsi dipertahankan. Sulawesi Utara dan Gorontalo tetap terpisah sebagai asal pegawai. Penggabungan wilayah BPPS dan penerapan dua formasi khusus DKI dijadwalkan pada tahap Talent Mapping.
- **Jabatan rangkap.** Ada 1.200 isian, termasuk 324 pada checkpoint JF. Frasa Kuasa Pengguna Anggaran muncul di awal 9 teks, termasuk 2 pada checkpoint tersebut. Token PPK muncul di luar awal 454 teks, termasuk 91 pada checkpoint. Hitungan ini menjadi bahan verifikasi peran dan status jabatan. Seluruh informasi rangkap dipertahankan.

## 4. Validasi

Notebook dijalankan dari awal hingga akhir di Conda `bpps-talent` tanpa error. Workbook dibaca ulang melalui Pandas dan Openpyxl. Seluruh nilai pada 24 kolom sumber dan 15 kolom turunan cocok dengan data sebelum ekspor. Terdapat **11.841 NIP teks 18 digit**, **11.841 NIP unik**, dan **0 duplikasi NIP**. Pemeriksaan SHA-256 sebelum dan sesudah proses menunjukkan keempat berkas sumber identik.

| Checkpoint | Baseline proposal | Hasil dari workbook | Selisih |
|---|---:|---:|---:|
| Seluruh dataset | 11.841 | 11.841 | 0 |
| Unit berawalan BALAI | 9.747 | 9.747 | 0 |
| Golongan III/a–III/d | 7.531 | 7.531 | 0 |
| SKP Sangat Baik | 3.399 | 3.399 | 0 |
| Jabatan Fungsional | 2.354 | 2.354 | 0 |
| JF bidang PU sebelum klasifikasi formasi | 1.907 | 1.907 | 0 |
| JF bidang Non PU sebelum klasifikasi formasi | 447 | 447 | 0 |

Checkpoint menggunakan awalan BALAI seperti pada proposal. Penyaringan hanya digunakan untuk rekap validasi, dan worksheet utama berisi seluruh populasi sumber.

## 5. Konfirmasi untuk tahap berikutnya

Konfirmasi tiga golongan kosong dan cakupan unit Balai sebelum penyaringan resmi. Pada Talent Mapping, tinjau nomenklatur tanpa padanan, penerapan formasi khusus DKI, dan bukti eksplisit rangkap perbendaharaan. Konfirmasi tanggal acuan dan kewajaran usia pada rentang atas sebelum Talent Ranking. Tahap 3 dimulai setelah persetujuan Tahap 2.
