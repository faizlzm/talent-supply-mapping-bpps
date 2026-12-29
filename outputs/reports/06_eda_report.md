# Laporan Tahap 6 · Exploratory Data Analysis

**Snapshot** 29 Desember 2026  
**Populasi analisis** 2.006 kandidat pada pool sementara Tahap 5  
**Keluaran** [Workbook ringkasan](../excel/talent_analysis_summary.xlsx) · [Notebook EDA](../../notebooks/06_talent_analysis.ipynb)

Analisis menggunakan NIP unik sebagai unit hitung. Denominator rasio dicocokkan dengan data sumber dan audit Filtering. Kategori serta ranking berasal dari tahap sebelumnya dan dipertahankan. Laporan ini hanya menyajikan data agregat.

## 1. Distribusi ketersediaan talenta menurut Unor dan Balai

**Temuan utama.** Ditjen Bina Marga menyumbang **930 kandidat (46,36%)**, jumlah terbesar dalam pool. Ditjen Cipta Karya memiliki rasio ketersediaan tertinggi terhadap pegawai Balai pada snapshot sumber, yaitu **26,36%**.

![Diagram batang horizontal distribusi kandidat per Unor](../visualizations/ps1_talent_distribution_by_unor.png)

| Unor | Kandidat | Kontribusi terhadap 2.006 kandidat | Pegawai Balai dalam sumber | Rasio kandidat terhadap sumber | Balai dengan kandidat | Balai tanpa kandidat |
|---|---:|---:|---:|---:|---:|---:|
| Ditjen Bina Marga | 930 | 46,36% | 3.815 | 24,38% | 37 | 0 |
| Ditjen SDA | 680 | 33,90% | 3.851 | 17,66% | 47 | 0 |
| Ditjen Cipta Karya | 311 | 15,50% | 1.180 | 26,36% | 39 | 0 |
| Ditjen Bina Konstruksi | 85 | 4,24% | 901 | 9,43% | 26 | 15 |
| **Total** | **2.006** | **100,00%** | **9.747** | **20,58%** | **149** | **15** |

Wilayah dengan jumlah terbesar adalah **Jawa Barat (280)**, **Jawa Tengah (164)**, dan **Jawa Timur (125)**. Gabungan Sulawesi Utara–Gorontalo memuat **54** kandidat. Rincian seluruh 33 wilayah ada pada REKAP_WILAYAH. Rekap Balai memakai pasangan Unor dan Balai sebagai kunci dan mencakup seluruh 164 pasangan.

### Lima belas Balai dengan kandidat terbanyak

Nama Balai diringkas pada tabel ini. Label sumber lengkap tersedia pada TOP_15_BALAI dan REKAP_BALAI.

| Unor | Balai asal | Kandidat | Pegawai sumber | Rasio |
|---|---|---:|---:|---:|
| Bina Marga | BBPJN Jawa Tengah–DI Yogyakarta | 77 | 211 | 36,49% |
| Bina Marga | BBPJN DKI Jakarta–Jawa Barat | 76 | 271 | 28,04% |
| Bina Marga | BBPJN Jawa Timur–Bali | 75 | 212 | 35,38% |
| Bina Marga | BBPJN Sumatera Utara | 46 | 140 | 32,86% |
| Bina Marga | BPJN Aceh | 42 | 222 | 18,92% |
| Bina Marga | BBPJN Sulawesi Selatan | 41 | 213 | 19,25% |
| Bina Marga | BBPJN Sumatera Selatan | 37 | 136 | 27,21% |
| SDA | BBWS Pompengan Jeneberang | 37 | 375 | 9,87% |
| Bina Marga | BBPJN Kalimantan Timur | 36 | 113 | 31,86% |
| SDA | BBWS Serayu Opak | 36 | 163 | 22,09% |
| SDA | BWS Sumatera I Banda Aceh | 36 | 224 | 16,07% |
| SDA | BBWS Cidanau, Ciujung, Cidurian | 33 | 110 | 30,00% |
| Bina Marga | BPJN Banten | 31 | 85 | 36,47% |
| Bina Marga | BPJN Lampung | 31 | 107 | 28,97% |
| SDA | BBWS Ciliwung Cisadane | 29 | 73 | 39,73% |

**Interpretasi.** Jumlah kandidat mengukur volume, sedangkan rasio mengukur bagian dari pegawai asal yang tercakup dalam snapshot. Pembaginya adalah pegawai berstatus PNS dari empat Unor dengan unit berawalan BALAI, sebelum penyaringan golongan, SKP, dan jenis jabatan. Rasio nasional **20,58% = 2.006 ÷ 9.747**, dan berlaku untuk cakupan dataset ini. Kelima belas Balai tanpa kandidat seluruhnya berada di Ditjen Bina Konstruksi. Balai tersebut memiliki 270 pegawai dalam sumber dan 70 JF pada pool awal, lalu tercatat nol pada pool sementara setelah mapping.

**Tindak lanjut.** Gunakan volume dan rasio bersama saat membandingkan Balai. Telusuri 70 JF dari Balai tanpa kandidat melalui audit formasi dan konfirmasi daftar unit kerja resmi sebelum membandingkan cakupan antar-Balai.

## 2. Komposisi menurut kesesuaian formasi

**Temuan utama.** **1.607 kandidat (80,11%)** adalah JF PU Non Formasi. Dari 300 JF PU Formasi, **296 (98,67%)** berasal dari Ditjen Cipta Karya dan cocok persis pada tujuh nomenklatur beserta jenjang yang tercantum dalam kamus.

![Diagram batang bertumpuk komposisi kategori per Unor](../visualizations/ps2_talent_composition_by_unor.png)

| Unor | JF PU Formasi | JF Non PU Formasi | JF PU Non Formasi | Total |
|---|---:|---:|---:|---:|
| Ditjen Bina Marga | 2 | 27 | 901 | 930 |
| Ditjen SDA | 2 | 42 | 636 | 680 |
| Ditjen Cipta Karya | 296 | 14 | 1 | 311 |
| Ditjen Bina Konstruksi | 0 | 16 | 69 | 85 |
| **Jumlah** | **300** | **99** | **1.607** | **2.006** |
| **Proporsi pool** | **14,96%** | **4,94%** | **80,11%** | **100% sebelum pembulatan** |

Workbook menyediakan distribusi tiga kategori per Unor, Balai, wilayah dan **33 nomenklatur lengkap**. Dua kandidat dalam JF PU Formasi memiliki nomenklatur khusus DKI Jakarta, yaitu Ahli Muda dengan asal Maluku dan Ahli Pertama dengan asal Sumatera Utara pada jabatan Analis Pembiayaan Infrastruktur Pekerjaan Umum dan Perumahan. Catatan cakupan formasi tetap khusus DKI, sedangkan rekap wilayah mengikuti asal.

**Interpretasi.** Komposisi menunjukkan tingkat kecocokan nomenklatur terhadap daftar formasi pada snapshot kamus. Konsentrasi di Cipta Karya merupakan pola ketersediaan menurut referensi ini. Data kompetensi individu dan keputusan penempatan berada di luar ukuran tersebut.

**Tindak lanjut.** Tinjau cakupan nomenklatur tanpa padanan dan dokumentasikan dua kasus khusus DKI. Gunakan nama lengkap beserta jenjang ketika memeriksa kembali referensi.

## 3. Profil usia, golongan, jenjang, dan urutan administratif

**Temuan utama.** Median usia pool adalah **34 tahun** dan rata-rata **37,29 tahun**. Interval **30–34 tahun** paling banyak pada setiap kategori, dengan **751 kandidat (37,44%)** secara keseluruhan.

![Distribusi usia per kategori dengan interval lima tahun](../visualizations/ps3_age_distribution_by_category.png)

| Kategori | Kandidat | Minimum usia | Maksimum usia | Rata-rata usia | Median usia | Usia 30–34 |
|---|---:|---:|---:|---:|---:|---:|
| JF PU Formasi | 300 | 24 | 57 | 34,11 | 32 | 136 (45,33%) |
| JF Non PU Formasi | 99 | 23 | 57 | 38,13 | 36 | 28 (28,28%) |
| JF PU Non Formasi | 1.607 | 24 | 58 | 37,83 | 35 | 587 (36,53%) |
| **Seluruh pool** | **2.006** | **23** | **58** | **37,29** | **34** | **751 (37,44%)** |

Grafik menggunakan interval lima tahun yang sama dan membagi jumlah pada tiap interval dengan total kandidat pada kategorinya. Tidak ada usia kosong, usia tidak valid, atau kandidat berusia 60 tahun ke atas pada pool ini.

| Golongan | JF PU Formasi | JF Non PU Formasi | JF PU Non Formasi | Total kandidat |
|---|---:|---:|---:|---:|
| III/a | 62 | 33 | 143 | 238 |
| III/b | 132 | 36 | 766 | 934 |
| III/c | 59 | 5 | 251 | 315 |
| III/d | 47 | 25 | 447 | 519 |

Golongan III/b mencakup **46,56%** pool. Jenjang Ahli Pertama paling banyak, **1.119 kandidat**, disusul Ahli Muda, **801 kandidat**. Jenjang lain berjumlah Ahli Madya 17, Mahir 66, Penyelia 2, dan Terampil 1. Jenjang dibaca dari akhiran eksplisit nomenklatur lengkap. REKAP_UNOR dan REKAP_BALAI memuat rata-rata dan median usia, golongan, serta kelengkapan ranking.

**Interpretasi.** Urutan administratif tersedia untuk semua 2.006 kandidat dalam 149 Balai. Peringkat 1 pada 149 Balai terdiri dari 43 JF PU Formasi, 47 JF Non PU Formasi, dan 59 JF PU Non Formasi. REKAP_RANKING menggunakan urutan Tahap 5. Perbedaan distribusi usia menggambarkan komposisi kategori. Penilaian kompetensi dan kinerja memerlukan informasi lain.

**Tindak lanjut.** Konfirmasi tanggal acuan usia dan verifikasi status aktif atau sementara untuk indikasi rangkap KPA. Gunakan daftar ranking pada workbook internal Tahap 5 untuk penelusuran kandidat individual.

## 4. Review flag

| Jenis catatan | Kandidat unik per jenis | Makna dalam analisis |
|---|---:|---|
| Status JF PU Non Formasi sesuai aturan | 1.607 | Nama lengkap belum tercantum pada daftar bidangnya. Kategori tetap mengikuti aturan kamus saat ini. |
| Konflik nomenklatur atau kategori yang memerlukan keputusan | 0 | Pemeriksaan ulang tidak menemukan konflik pencocokan atau klasifikasi pada pool EDA. |
| Catatan unit kerja | 277 | Konfirmasi cakupan atau konteks label unit. |
| Formasi khusus DKI dengan asal di luar DKI | 2 | Cakupan formasi khusus dan asal pegawai tetap dicatat. |
| Indikasi rangkap KPA | 2 | Status memerlukan verifikasi. |
| Kualitas data atau urutan lainnya | 0 | Tidak ada temuan tambahan pada usia, jenjang, wilayah, kelengkapan urutan, atau seri. |
| **Jumlah kemunculan flag** | **1.888** | Penjumlahan antarjenis catatan. |
| **Kandidat unik dengan minimal satu flag** | **1.633** | Termasuk **254** kandidat dengan lebih dari satu jenis catatan. |

Status JF PU Non Formasi mendominasi flag dan merupakan hasil aturan klasifikasi. Daftar 12 nomenklatur PU tanpa padanan dapat dikonfirmasi jika cakupan kamus ditinjau kembali. Review flag menggabungkan status aturan, kebutuhan konfirmasi, dan catatan khusus. Karena satu kandidat dapat memuat beberapa flag, total kemunculan melebihi total kandidat unik.

## 5. Validasi dan reproduksibilitas

- Rekap menggunakan volume NIP unik dan cocok dengan Tahap 4 dan Tahap 5. Jumlah tiga kategori adalah **300 + 99 + 1.607 = 2.006**. Seluruh **164** pasangan Unor dan Balai direkonsiliasi ke **149** dengan kandidat dan **15** tanpa kandidat.
- Audit alur merekonsiliasi **11.841** pegawai sumber, **9.747** dalam cakupan organisasi, **7.531** pada golongan III, **3.399** ber-SKP Sangat Baik, **2.354** JF dasar, dan **2.006** kandidat sementara. Sebanyak 348 eksklusi mapping berasal dari JF Non PU Non Formasi.
- Rasio Balai divalidasi terhadap denominator sumber per pasangan Unor dan Balai. Proporsi tiga kategori dan kontribusi Unor direkonsiliasi terhadap pool. Persentase grafik usia berjumlah 100% di tiap kategori sebelum pembulatan.
- Seluruh grafik diverifikasi terhadap data agregat pembentuknya. DATA_VIS_PS1, DATA_VIS_PS2, dan DATA_VIS_PS3 memungkinkan pembuatan ulang grafik di Excel. Workbook dibaca ulang dan notebook berjalan tanpa error di Conda bpps-talent.
- Checksum SHA-256 seluruh berkas input dan referensi yang diperiksa tetap identik. Workbook dan laporan EDA hanya menyimpan agregat.

Tahap 6 selesai. Final Reporting menunggu persetujuan.
