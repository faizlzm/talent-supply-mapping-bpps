# Laporan Tahap 5 · Talent Ranking

**Snapshot sumber** 29 Desember 2026  
**Input** [Talent Pool Tahap 4](../../data/processed/pegawai_mapped.xlsx) dan [KAMUS.xlsx](../../data/raw/KAMUS.xlsx)  
**Hasil** [pegawai_ranked.xlsx](../../data/processed/pegawai_ranked.xlsx) dan [notebook Tahap 5](../../notebooks/05_talent_ranking.ipynb)  
**Status** Urutan administratif sementara sampai catatan konfirmasi diselesaikan.

## 1. Hasil pengurutan

Seluruh **2.006 kandidat** diberi urutan administratif pada **149 pasangan Unor dan Balai**. REKAP_BALAI mencakup seluruh **164 pasangan**, termasuk **15 Balai tanpa kandidat**. Kategori, penanda, asal pegawai, dan nilai sumber tetap sama dengan Tahap 4.

| Unor | JF PU Formasi | JF Non PU Formasi | JF PU Non Formasi | Total kandidat |
|---|---:|---:|---:|---:|
| Ditjen SDA | 2 | 42 | 636 | 680 |
| Ditjen Bina Marga | 2 | 27 | 901 | 930 |
| Ditjen Cipta Karya | 296 | 14 | 1 | 311 |
| Ditjen Bina Konstruksi | 0 | 16 | 69 | 85 |
| **Total** | **300** | **99** | **1.607** | **2.006** |

## 2. Verifikasi sebelum ranking

Sheet JF pada KAMUS.xlsx dibaca ulang. Pemeriksaan menggunakan pencocokan persis atas nama jabatan lengkap beserta jenjang, setelah penyamaan kapitalisasi dan spasi. Terdapat 13 nomenklatur JF PU, termasuk 2 khusus DKI, dan 20 nomenklatur JF Non PU. Pada 2.006 kandidat, hasil pencocokan, kelompok awal, status formasi, kategori mapping, dan penanda DKI konsisten dengan Tahap 4. Terdapat **0 perbedaan kategori atau status** pada pemeriksaan ulang.

Seluruh **296 JF PU Formasi di Ditjen Cipta Karya** cocok persis pada tingkat nomenklatur dan jenjang. Jumlah tersebut berasal dari tujuh nomenklatur berikut.

| Nomenklatur | Kandidat | Cocok persis pada daftar PU |
|---|---:|---:|
| PENATA KELOLA BANGUNAN GEDUNG DAN KAWASAN PERMUKIMAN AHLI PERTAMA | 91 | 91 |
| PENATA KELOLA PENYEHATAN LINGKUNGAN AHLI PERTAMA | 82 | 82 |
| PENATA KELOLA BANGUNAN GEDUNG DAN KAWASAN PERMUKIMAN AHLI MUDA | 54 | 54 |
| PENATA KELOLA PENYEHATAN LINGKUNGAN AHLI MUDA | 54 | 54 |
| PENATA LAKSANA BANGUNAN GEDUNG DAN KAWASAN PERMUKIMAN MAHIR | 10 | 10 |
| PENATA LAKSANA PENYEHATAN LINGKUNGAN MAHIR | 4 | 4 |
| PENATA KELOLA BANGUNAN GEDUNG DAN KAWASAN PERMUKIMAN AHLI MADYA | 1 | 1 |
| **Total** | **296** | **296** |

## 3. Aturan urutan, seri, dan usia

Pengurutan menaik memakai prioritas kategori 1 untuk JF PU Formasi, 2 untuk JF Non PU Formasi, dan 3 untuk JF PU Non Formasi. Di dalam kategori yang sama, usia numerik diurutkan dari termuda, lalu nama standar diurutkan A–Z ketika usia sama. Nama standar memakai kapitalisasi dan spasi seragam. Urutan ini menggunakan tiga kunci administratif yang disepakati.

RANK_BALAI dimulai dari 1 pada tiap Balai, sedangkan RANK_KATEGORI_BALAI dimulai dari 1 pada tiap kategori dan Balai. Jika kategori, usia, dan nama sama dalam satu Balai, kandidat mendapat peringkat yang sama dengan RANKING_TIE_FLAG. Peringkat berikutnya mengikuti posisi berikutnya dalam daftar. Bila seri terjadi, urutan asli TALENT_POOL hanya mengatur tampilan. Jika usia atau nama yang dipakai untuk pengurutan kosong atau tidak sah, kolom peringkat kandidat tersebut dibiarkan kosong sampai konfirmasi.

| Pemeriksaan | Hasil |
|---|---:|
| Kandidat pada kelompok dengan usia sama di dalam kategori dan Balai | 1.154 |
| Kelompok usia sama di dalam kategori dan Balai | 442 |
| Kandidat seri setelah nama diperiksa | 0 |
| Kandidat dengan usia kosong atau tidak valid | 0 |
| Kandidat berusia 60 tahun ke atas | 0 |
| Rentang usia numerik kandidat | 23–58 tahun |

Usia mengikuti hasil Data Cleaning. Konfirmasi tanggal acuan usia tetap merupakan catatan proyek. Urutan usia merupakan preferensi administratif. Kompetensi, mutasi, alokasi, dan penempatan memerlukan proses tersendiri oleh pihak berwenang.

## 4. Catatan konfirmasi

Sebanyak **1.633 kandidat unik** memiliki sedikitnya satu catatan pada RANKING_REVIEW_FLAG. Hitungan berikut bisa tumpang tindih. RANKING_REVIEW_ALASAN merinci penanda pada setiap baris. Sheet MAPPING_REVIEW membawa seluruh catatan dari Tahap 4, termasuk catatan yang berada di luar pool ranking ini.

| Catatan | Kandidat | Penanganan |
|---|---:|---|
| Nomenklatur JF PU Non Formasi tanpa padanan pada daftar bidang | 1.607 | Kategori Tahap 4 dipertahankan sambil menunggu peninjauan acuan nomenklatur. |
| Unit kerja dengan catatan cakupan atau konteks wilayah | 277 | Meliputi enam label pada pool ranking. Unor, Balai, provinsi asal, dan cakupan Tahap 4 dipertahankan. |
| Formasi khusus DKI dengan asal luar DKI | 2 | Penanda khusus dan catatan review dipertahankan. Wilayah tetap mengikuti asal Maluku dan Sumatera Utara. |
| Indikasi rangkap Kuasa Pengguna Anggaran | 2 | Kandidat tetap terurut dan penanda verifikasi status aktif dan sementara dipertahankan. |

## 5. Validasi dan isi workbook

Pemeriksaan memastikan prioritas kategori selalu mendahului usia, usia menaik di dalam kategori, dan nama A–Z memecahkan kesamaan usia. Kedua peringkat dimulai dari 1 pada kelompoknya. Uji contoh terpisah memverifikasi peringkat bersama, kestabilan tampilan seri, dan penanganan usia kosong atau tidak valid. Rekap Unor, Balai, wilayah, dan jabatan dihitung ulang dan cocok dengan hasil Talent Mapping. Kelima belas Balai tanpa kandidat tetap tercantum.

Kelima sel kode notebook berjalan tanpa error di Conda bpps-talent. Pembacaan ulang Excel mengonfirmasi 2.006 NIP unik yang tersimpan sebagai teks 18 digit, seluruh nilai input, dan tipe sel pada kolom penanda mapping. Checksum SHA-256 ketujuh berkas input dan referensi tetap identik.

| Sheet | Isi |
|---|---|
| RANKED_TALENT_POOL | Semua atribut sumber dan mapping, nama standar untuk ranking, prioritas kategori, dua peringkat, flag seri, dan flag serta alasan review. |
| JF_PU_FORMASI, JF_NON_PU_FORMASI, JF_PU_NON_FORMASI | Tampilan per kategori dengan peringkat yang sama seperti pool utama. |
| REKAP_UNOR dan REKAP_BALAI | Rekap hasil ranking yang identik dengan rekap mapping, termasuk Balai tanpa kandidat. |
| RANKING_REVIEW | Rekap alasan yang memerlukan konfirmasi, usia, dan seri. |
| VALIDATION | Cek integritas workbook, pemeringkatan, rekap, dan checksum. |
| MAPPING_REVIEW | Catatan agregat Tahap 4 yang dipertahankan. |
| CEK_FORMASI_CIPTA_KARYA | Pemeriksaan 296 kecocokan persis menurut nomenklatur dan jenjang. |

Tahap 5 selesai. Exploratory Data Analysis menunggu persetujuan.
