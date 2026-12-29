# Laporan Tahap 1 · Data Understanding

**Snapshot sumber** 29 Desember 2026  
**Ruang lingkup** Audit struktur data, pemeriksaan kualitas, dan validasi eksplorasi awal. Seluruh perhitungan dilakukan lokal. Penyaringan berurutan dan perbandingan nama hanya digunakan sebagai pemeriksaan dalam memori.

[Notebook Tahap 1](../../notebooks/01_data_understanding.ipynb) memuat kode, profil 24 kolom, distribusi lengkap per Balai dan berbagai atribut, daftar nomenklatur kamus, serta tabel pemeriksaan agregat.

Kesembilan sel kode dijalankan melalui Jupyter di environment Conda `bpps-talent` tanpa error. Pemeriksaan checksum sebelum dan sesudah analisis mengonfirmasi keempat berkas sumber tetap identik.

## 1. Struktur proyek dan sumber

| Sumber | Struktur dan peran |
|---|---|
| `data/raw/pegawai-terpilih-2026-12-29.xlsx` | Satu lembar `Terpilih`, 11.842 baris Excel termasuk header dan 24 kolom. Memuat 11.841 pegawai dari empat Unor, 197 label unit kerja, dan 34 provinsi. |
| `data/raw/KAMUS.xlsx` · `JF` | 21 baris termasuk header, 4 kolom. Kolom A berisi 13 nomenklatur JF PU, termasuk 2 khusus DKI yang ditandai pada kolom B. Kolom C merupakan pemisah. Kolom D berisi 20 nomenklatur JF Non PU. |
| `data/raw/KAMUS.xlsx` · `BALAI` | 35 baris termasuk dua header, 5 kolom. Kolom A mencatat 33 wilayah BPPS. Empat kolom lain berisi kebutuhan dan eksisting menurut jenis JF PU dan Non JF PU. Pemeriksaan ini menggunakan nama wilayah pada kolom A. |
| `references/Proposal_Implementasi_Talent_Supply_Mapping_BPPS.docx` | Proposal 29 Desember 2026 memuat tujuan, cakupan, aturan, baseline, dan tahapan persetujuan. Baseline mengidentifikasi Balai dari awalan nama unit kerja. |
| `references/Potensi.zip` | 18 berkas berekstensi Excel dan satu presentasi 9 slide, di luar metadata macOS. Materi mencakup data pegawai historis, sertifikasi, kelompok jabatan, dan penugasan. Metadata 17 workbook Excel dapat dibaca, termasuk contoh sheet historis `Bidang PU Formasi` dan `PVT PJBT PERBEN`. `JF Muda.xlsx` memakai kontainer OLE yang tidak dapat dibaca dengan Openpyxl. |

Folder `data/raw/` dan `references/` menyimpan sumber. `notebooks/` dan `outputs/reports/` memuat hasil Tahap 1. `data/processed/`, `outputs/excel/` dan `outputs/visualizations/` kosong saat pemeriksaan. Folder utama juga berisi pedoman proyek, README, daftar dependensi, konfigurasi VS Code, dan aturan Git ignore.

Dataset terkini menjadi rujukan pegawai. Daftar formasi dan wilayah mengacu pada kamus. Arsip historis memberikan konteks metodologi dan tidak digabung dengan dataset terkini.

## 2. Profil dataset pegawai

Semua sel Excel yang terisi pada 24 kolom disimpan sebagai teks. Notebook mempertahankan tipe string saat impor, lalu membaca `USIA` sebagai angka dalam pemeriksaan sementara. Seluruh NIP berisi 18 digit dan tersimpan sebagai teks dengan format Excel `General`. Terdapat 11.841 NIP unik, 0 NIP kosong, 0 NIP duplikat, dan 0 sel NIP numerik. Pengubahan NIP menjadi angka pada ekspor berikutnya berisiko menghilangkan digit karena presisi numerik Excel terbatas pada 15 digit.

### Organisasi dan jabatan

| Unor | Seluruh pegawai | Unit berawalan Balai | Nama Balai |
|---|---:|---:|---:|
| Ditjen Sumber Daya Air | 4.407 | 3.851 | 47 |
| Ditjen Bina Marga | 4.435 | 3.815 | 37 |
| Ditjen Cipta Karya | 1.808 | 1.180 | 39 |
| Ditjen Bina Konstruksi | 1.191 | 901 | 41 |
| **Total** | **11.841** | **9.747** | **164** |

Seluruh pegawai berstatus PNS. Dataset memuat 6.637 Jabatan Fungsional yang terdiri dari 4.814 JF bidang PU dan 1.823 JF bidang Non PU. Kategori Bukan JF mencakup 5.192 Jabatan Pelaksana dan 12 Jabatan Perbendaharaan. Seluruh 164 label Balai memiliki satu label provinsi per Balai dalam snapshot ini.

### Golongan, SKP, usia, dan kolom kosong

- Golongan III/a berjumlah 3.300, III/b 2.406, III/c 1.279, dan III/d 2.237 pada seluruh dataset. Tiga baris tanpa golongan seluruhnya berasal dari unit berawalan Balai.
- Semua nilai `SKP TAHUN LALU` berisi tiga komponen yang dipisahkan oleh `||`. Predikat terdiri atas Baik 6.760, Sangat Baik 4.965, Butuh Perbaikan 59, Tidak Ada 22, Sangat Kurang 21, dan Kurang 14. Label `Tidak Ada` tercatat eksplisit sebagai komponen predikat. Pada checkpoint Sangat Baik setelah golongan, 461 baris berstatus Tidak Lengkap dan 46 Tidak Terkirim BKN. Seluruhnya tetap dihitung pada checkpoint tersebut sesuai aturan.
- Usia lengkap dan terbaca sebagai angka pada 11.841 baris. Rentang usia 22–69 tahun dengan median 44. Kelompok 20–29 berjumlah 1.833, 30–39 berjumlah 2.921, 40–49 berjumlah 2.629, 50–59 berjumlah 4.417, dan 60–69 berjumlah 41.
- Kelompok JF kosong pada 5.204 baris dan jabatan rangkap kosong pada 10.641 baris. Riwayat pendidikan kosong pada 367 baris dan tingkat pendidikan pada 8 baris. Jumlah kosong untuk sertifikat PNT, SNT, BNT, PBJ, dan PPK masing-masing 11.283, 11.584, 11.185, 8.579, dan 11.786. Kolom lain lengkap secara isian. Spasi tepi ditemukan pada 7 nilai nama lengkap, 485 nilai kelompok JF, dan 13 nilai jabatan rangkap.

### Jabatan rangkap dan perbendaharaan

Kolom `JABATAN RANGKAP` berisi 1.200 isian dengan 1.023 teks berbeda. Sebanyak 1.173 isian memuat koma dan 18 memuat baris baru. Dalam checkpoint JF ada 324 isian. Frasa Kuasa Pengguna Anggaran muncul di awal 9 teks, termasuk 2 dalam checkpoint JF. Token PPK muncul di luar awal pada 454 teks, termasuk 91 dalam checkpoint JF. Teks dapat memuat rantai organisasi dan nama unit. Penanda rangkap perbendaharaan memerlukan bukti peran eksplisit beserta konteks status jabatan.

Jenis jabatan utama `JABATAN PERBENDAHARAAN` muncul pada 12 baris kategori Bukan JF. Tiga di antaranya mencapai checkpoint SKP Sangat Baik dan keluar ketika jenis jabatan dibatasi ke JF. JF dengan informasi rangkap tetap dihitung dalam checkpoint JF.

## 3. Hubungan dengan kamus

### Nomenklatur JF

Kapitalisasi berbeda antara nama jabatan sumber dan kamus. Pemeriksaan menyamakan kapitalisasi dan spasi pada nama lengkap beserta jenjang. Kemiripan kata tidak digunakan. Angka di bawah hanya mengukur kecocokan teks dengan daftar pada bidang yang sama.

| Cakupan | Bidang | Baris | Cocok apa adanya | Cocok setelah penyamaan label | Tanpa padanan |
|---|---|---:|---:|---:|---:|
| Seluruh JF | PU | 4.814 | 0 | 1.047 | 3.767 |
| Seluruh JF | Non PU | 1.823 | 0 | 735 | 1.088 |
| Checkpoint JF | PU | 1.907 | 0 | 300 | 1.607 |
| Checkpoint JF | Non PU | 447 | 0 | 99 | 348 |

Di checkpoint terdapat 12 nomenklatur PU dan 18 nomenklatur Non PU tanpa padanan pada daftar bidangnya. Contohnya, `Penata Kelola Jalan dan Jembatan Ahli Muda` belum tercantum pada daftar PU, sedangkan `Pranata Keuangan APBN Penyelia` berbeda jenjang dari entri kamus `Pranata Keuangan APBN Terampil`. Daftar lengkap per nama jabatan yang muncul di checkpoint tersedia di notebook. Pada seluruh data, semua 13 nama PU dan 18 dari 20 nama Non PU memiliki kemunculan di bidang masing-masing. Dua nama Non PU yang belum muncul adalah `ARSIPARIS MAHIR` dan `PRANATA HUBUNGAN MASYARAKAT PENYELIA`.

### Wilayah dan dua formasi khusus DKI Jakarta

Sulawesi Utara berjumlah 253 pegawai dan Gorontalo 122 pada data sumber. Pengujian penggabungan ke `SULAWESI UTARA - GORONTALO` mencakup 375 pegawai dan menghasilkan kecocokan penuh antara 33 label hasil uji dan 33 wilayah kamus. Balai asal tetap merupakan atribut sumber.

Dua nomenklatur berikut bertanda `HANYA DKI JAKARTA` di sheet `JF`. Hitungan menurut provinsi asal menunjukkan kemunculan nama yang sama di luar DKI. Penerapan cakupan formasi memerlukan keputusan pada tahap mapping.

| Nomenklatur | Asal DKI pada sumber | Asal luar DKI pada sumber | Checkpoint JF asal DKI | Checkpoint JF asal luar DKI |
|---|---:|---:|---:|---:|
| ANALIS PEMBIAYAAN INFRASTRUKTUR PEKERJAAN UMUM DAN PERUMAHAN AHLI MUDA | 15 | 2 | 0 | 1 |
| ANALIS PEMBIAYAAN INFRASTRUKTUR PEKERJAAN UMUM DAN PERUMAHAN AHLI PERTAMA | 9 | 1 | 0 | 1 |

## 4. Validasi baseline

Status PNS dan cakupan empat Unor diperiksa sebelum penyaringan Balai. Keduanya mencakup seluruh baris snapshot.

| Checkpoint | Baseline | Hasil | Selisih |
|---|---:|---:|---:|
| Seluruh dataset | 11.841 | 11.841 | 0 |
| Unit kerja berawalan BALAI | 9.747 | 9.747 | 0 |
| Golongan III/a–III/d | 7.531 | 7.531 | 0 |
| SKP Sangat Baik | 3.399 | 3.399 | 0 |
| Jabatan Fungsional | 2.354 | 2.354 | 0 |
| JF bidang PU sebelum klasifikasi formasi | 1.907 | 1.907 | 0 |
| JF bidang Non PU sebelum klasifikasi formasi | 447 | 447 | 0 |

Keputusan sementara pertama per baris dapat direkonsiliasi. Sebanyak 2.094 baris berada di unit tanpa awalan BALAI, 2.213 berada di golongan di luar rentang pada checkpoint Balai, 3 bergolongan kosong, 4.132 berada di luar predikat Sangat Baik setelah golongan, dan 1.045 berjenis jabatan selain JF setelah SKP. Setelah eksklusi sementara, terdapat 2.354 JF dengan dua kategori sumber yang saling lepas dan lengkap. Angka ini merupakan checkpoint verifikasi.

## 5. Konfirmasi sebelum tahap lanjutan

| Perlu konfirmasi | Bahan peninjauan |
|---|---|
| Golongan kosong | Verifikasi tiga isian kepada pemilik data. |
| Cakupan Balai | Sahkan pendekatan awalan BALAI atau sediakan daftar unit kerja resmi untuk 164 label yang teridentifikasi. |
| Formasi DKI | Konfirmasi cara mencatat dua kemunculan di luar DKI pada checkpoint JF, dengan tetap membatasi aturan formasi pada DKI dan mempertahankan Balai asal. |
| Nomenklatur | Tinjau nama lengkap dan jenjang tanpa padanan. Tetapkan alias hanya untuk padanan yang memiliki bukti. |
| Rangkap perbendaharaan | Konfirmasi peran yang memenuhi penanda serta makna status aktif dan sementara, khususnya untuk frasa Kuasa Pengguna Anggaran dan token PPK dalam teks bebas. |
| Acuan usia | Konfirmasi tanggal acuan usia dan kewajaran nilai pada rentang atas sebelum digunakan untuk pengurutan. |

## 6. Rekomendasi Data Cleaning setelah persetujuan

1. Pertahankan NIP sebagai teks dan ulangi pemeriksaan format 18 digit, keunikan, serta rekonsiliasi baris.
2. Buat kolom turunan untuk label standar, usia numerik, dan tiga komponen SKP. Simpan label asli agar hasil dapat ditelusuri. Catat golongan kosong dengan alasan validasi dan tanpa imputasi.
3. Buat catatan tinjauan manual untuk nomenklatur lengkap, aturan wilayah khusus, dan bukti rangkap. Simpan provinsi dan Balai asal sebagai atribut tersendiri.
4. Pisahkan status kosong, predikat `Tidak Ada`, dan label metadata SKP agar setiap kondisi dapat ditinjau sesuai aturan.
