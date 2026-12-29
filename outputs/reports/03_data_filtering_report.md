# Laporan Tahap 3 · Data Filtering

**Snapshot sumber** 29 Desember 2026  
**Input** [pegawai_cleaned.xlsx](../../data/processed/pegawai_cleaned.xlsx), sheet DATA_CLEANED  
**Hasil** [pegawai_filtered.xlsx](../../data/processed/pegawai_filtered.xlsx)  
**Proses** [Notebook Tahap 3](../../notebooks/03_data_filtering.ipynb)

## 1. Kriteria dan hasil penyaringan

Penyaringan mengikuti proposal, AGENTS.md, dan hasil kedua tahap sebelumnya. Status PNS diperiksa dari kolom eksplisit STATUS_PEGAWAI_STD, lalu diikuti cakupan empat Ditjen dan awalan literal BALAI pada unit kerja. Tahap berikutnya memeriksa golongan III/a–III/d, predikat SKP Sangat Baik, lalu jenis Jabatan Fungsional. Kelompok awal JF PU dan JF Non PU memakai kategori jabatan sumber. Kolom usia, jabatan rangkap, kelengkapan SKP, dan pengiriman BKN tetap tersedia sebagai informasi pegawai.

Sebanyak **2.354 pegawai** masuk pool JF awal, setara dengan **19,88%** dari 11.841 pegawai pada DATA_CLEANED. Sebanyak **9.487 pegawai** tercatat dalam audit eksklusi.

Persentase bertahan dihitung dari jumlah sesudah dibagi jumlah sebelum pada tahap yang sama.

| Tahap | Sebelum | Sesudah | Dikeluarkan | Bertahan | Alasan eksklusi yang muncul |
|---|---:|---:|---:|---:|---|
| 1 · Cakupan organisasi | 11.841 | 9.747 | 2.094 | 82,32% | Unit kerja tanpa awalan BALAI |
| 2 · Golongan | 9.747 | 7.531 | 2.216 | 77,26% | 2.213 di luar rentang dan 3 kosong |
| 3 · Predikat SKP | 7.531 | 3.399 | 4.132 | 45,13% | Predikat selain Sangat Baik |
| 4 · Jenis jabatan | 3.399 | 2.354 | 1.045 | 69,26% | 1.042 Pelaksana dan 3 Jabatan Perbendaharaan |
| 5 · Pengelompokan JF awal | 2.354 | 2.354 | 0 | 100,00% | Seluruh JF tetap tercakup |

### Alasan eksklusi pertama

| Alasan utama | Jumlah |
|---|---:|
| Unit kerja tanpa awalan BALAI | 2.094 |
| Golongan di luar III/a–III/d | 2.213 |
| Golongan kosong, perlu konfirmasi | 3 |
| Predikat SKP selain Sangat Baik | 4.132 |
| Jabatan Pelaksana | 1.042 |
| Jenis jabatan non-JF lainnya | 3 |
| **Total** | **9.487** |

Semua pegawai berstatus PNS dan tercatat di salah satu dari empat Unor. Rincian eksklusi SKP terdiri dari Baik 4.081, Butuh Perbaikan 25, Tidak Ada 11, Kurang 8, dan Sangat Kurang 7. Ketiga baris non-JF lainnya berkategori jenis Jabatan Perbendaharaan pada kolom jabatan utama. Pada pool JF, 324 baris berisi informasi jabatan rangkap, 349 memiliki SKP berstatus Tidak Lengkap, dan 39 berstatus Tidak Terkirim BKN. Ketiga hitungan tersebut dapat tumpang tindih dan merupakan atribut pegawai.

### Distribusi awal per Unor

| Unor | JF PU | JF Non PU | Total |
|---|---:|---:|---:|
| Ditjen SDA | 638 | 109 | 747 |
| Ditjen Bina Marga | 903 | 78 | 981 |
| Ditjen Cipta Karya | 297 | 31 | 328 |
| Ditjen Bina Konstruksi | 69 | 229 | 298 |
| **Total** | **1.907** | **447** | **2.354** |

## 2. Tinjauan cakupan unit kerja

Terdapat **197 label unit kerja**, terdiri dari **164 label berawalan BALAI** dan **33 label tanpa awalan BALAI**. Seluruhnya tersedia pada UNIT_REVIEW. Pemeriksaan menemukan nol label kosong, nol kemunculan kata BALAI di luar awal label, dan nol awalan BALAI yang bukan kata utuh. Semua label berawalan BALAI terkait dengan satu Unor dan satu provinsi sumber per label. Delapan label berikut perlu ditinjau berdasarkan struktur organisasi atau konteks nama wilayah.

| Label unit standar | Pegawai pada input | Hasil Filter 1 | Catatan konfirmasi |
|---|---:|---|---|
| DIREKTORAT KEPATUHAN INTERN | 150 | Di luar cakupan | Label yang sama dipakai di keempat Unor. Konfirmasi struktur atau kode unit jika diperlukan. |
| PUSAT PENGENDALIAN LUMPUR SIDOARJO | 30 | Di luar cakupan | Konfirmasi status unit pada daftar resmi cakupan Balai. |
| BALAI BESAR PELAKSANAAN JALAN NASIONAL DKI JAKARTA - JAWA BARAT | 271 | Dalam cakupan | Nama unit mencakup dua wilayah. |
| BALAI BESAR PELAKSANAAN JALAN NASIONAL JAWA TENGAH - DI YOGYAKARTA | 211 | Dalam cakupan | Nama unit mencakup dua wilayah. |
| BALAI BESAR PELAKSANAAN JALAN NASIONAL JAWA TIMUR - BALI | 212 | Dalam cakupan | Nama unit mencakup dua wilayah. |
| BALAI BESAR PELAKSANAAN JALAN NASIONAL PAPUA - PAPUA PEGUNUNGAN | 50 | Dalam cakupan | Nama unit mencakup dua wilayah. |
| BALAI BESAR PELAKSANAAN JALAN NASIONAL PAPUA BARAT - PAPUA BARAT DAYA | 43 | Dalam cakupan | Nama unit mencakup dua wilayah. |
| BALAI PENATAAN BANGUNAN, PRASARANA DAN KAWASAN JAKARTA METROPOLITAN | 27 | Dalam cakupan | Konfirmasi arti cakupan geografis label pada Talent Mapping. |

Keputusan Filter 1 mengikuti awalan BALAI sesuai metode baseline untuk delapan label tersebut dan seluruh label lain. Konfirmasi daftar resmi unit membantu menilai cakupan pada tahap berikutnya. Konteks wilayah pada nama unit perlu dibaca bersama atribut provinsi dan Balai asal ketika mapping. Tiga golongan kosong memerlukan konfirmasi manual dan tercatat pada KONFIRMASI_GOLONGAN.

## 3. Baseline dan integritas

| Checkpoint | Baseline | Hasil | Selisih |
|---|---:|---:|---:|
| Total DATA_CLEANED | 11.841 | 11.841 | 0 |
| Pegawai Balai | 9.747 | 9.747 | 0 |
| Golongan III/a–III/d | 7.531 | 7.531 | 0 |
| SKP Sangat Baik | 3.399 | 3.399 | 0 |
| Jabatan Fungsional | 2.354 | 2.354 | 0 |
| JF PU | 1.907 | 1.907 | 0 |
| JF Non PU | 447 | 447 | 0 |

Notebook dijalankan dari awal hingga akhir di Conda bpps-talent tanpa error. Pemeriksaan baca ulang Excel mengonfirmasi NIP disimpan sebagai teks 18 digit dan tidak terdapat duplikasi. Kandidat memenuhi semua kriteria dasar, tanpa Pelaksana atau golongan kosong. **1.907 + 447 = 2.354** dan **2.354 + 9.487 = 11.841**. Kandidat dan eksklusi saling lepas, dan setiap eksklusi memiliki satu alasan utama. Pembacaan ulang mempertahankan seluruh nilai 39 kolom input serta urutan baris dalam kedua himpunan. SHA-256 hasil cleaning dan empat berkas sumber identik sebelum serta sesudah proses.

## 4. Isi workbook

| Sheet | Isi |
|---|---|
| CANDIDATE_POOL | Pool JF awal, 39 kolom input, nomor baris pada DATA_CLEANED, dan KELOMPOK_JF_AWAL. |
| FILTER_SUMMARY | Hitungan sebelum, sesudah, eksklusi, persentase bertahan, dan alasan per tahap. |
| EXCLUDED_DATA | Baris eksklusi, 39 kolom input, nomor baris sumber, tahap, dan alasan utama. |
| EXCLUSION_SUMMARY | Rekap alasan pertama. |
| VALIDATION | Pemeriksaan integritas dan tujuh checkpoint baseline. |
| UNOR_SUMMARY | Distribusi JF PU dan JF Non PU menurut Unor. |
| UNIT_REVIEW | Inventaris penuh label unit dan catatan konfirmasi. |
| KONFIRMASI_GOLONGAN | Tiga pengecualian sementara akibat golongan kosong beserta rujukan baris. |

Pelaksanaan berhenti pada Tahap 3. Talent Mapping dimulai setelah persetujuan.
