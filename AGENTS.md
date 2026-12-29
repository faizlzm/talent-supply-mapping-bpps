
# Talent Supply Mapping BPPS

## Project Objective

Melakukan pemetaan ketersediaan talenta pegawai dari masing-masing Balai Kementerian PU untuk mendukung pemenuhan kebutuhan BPPS.

Analisis hanya berfokus pada talent supply mapping, bukan perhitungan GAP, kuota, alokasi, atau keputusan mutasi pegawai.

## Data Sources

- data/raw/pegawai-terpilih-2026-12-29.xlsx
- data/raw/KAMUS.xlsx
- references/Potensi.zip
- references/Proposal_Implementasi_Talent_Supply_Mapping_BPPS.docx

Prioritaskan dataset pegawai-terpilih-2026-12-29.xlsx sebagai sumber kebenaran utama informasi pegawai.

Gunakan sheet JF dan BALAI pada KAMUS.xlsx sebagai referensi formasi dan wilayah.

Potensi.zip hanya digunakan sebagai referensi historis.

## Business Rules

### Employee Criteria

- PNS.
- Berasal dari Balai Ditjen SDA, Bina Marga, Cipta Karya, dan Bina Konstruksi.
- Jabatan Fungsional.
- SKP Sangat Baik.
- Golongan III/a, III/b, III/c, atau III/d.
- Pegawai pelaksana tidak termasuk.
- Golongan kosong dikeluarkan sementara dan dicatat untuk konfirmasi.
- Kelengkapan SKP dan status pengiriman ke BKN bukan kriteria penyaringan.

### Classification

Urutan kategori yang wajib digunakan:

1. JF PU Formasi.
2. JF Non PU Formasi.
3. JF PU Non Formasi.

JF Non PU Non Formasi tidak dimasukkan ke hasil akhir.

Penentuan Formasi dan Non Formasi wajib mengacu pada sheet JF di KAMUS.xlsx, menggunakan nomenklatur jabatan lengkap beserta jenjangnya.

Jangan melakukan fuzzy matching secara otomatis. Laporkan ketidaksesuaian nomenklatur untuk konfirmasi manual.

### Regional Mapping

- Ikuti pemetaan wilayah pada sheet BALAI.
- Gabungkan Sulawesi Utara dan Gorontalo sesuai KAMUS.xlsx.
- Pertahankan informasi Balai asal setiap pegawai.
- Dua formasi khusus DKI Jakarta:
  - ANALIS PEMBIAYAAN INFRASTRUKTUR PEKERJAAN UMUM DAN PERUMAHAN AHLI MUDA
  - ANALIS PEMBIAYAAN INFRASTRUKTUR PEKERJAAN UMUM DAN PERUMAHAN AHLI PERTAMA
- Jangan memperlakukan keduanya sebagai formasi yang berlaku untuk seluruh wilayah.
- Jangan menyamakan wilayah asal dengan wilayah penempatan definitif.

### Candidate Ranking

Urutkan kandidat pada setiap Balai berdasarkan:

1. Prioritas kategori JF.
2. Usia termuda ke tertua.
3. Nama berdasarkan abjad A-Z jika usia sama.

Usia bukan ukuran kompetensi atau dasar keputusan mutasi otomatis.

Pegawai dengan jabatan rangkap perbendaharaan sementara tetap dimasukkan dengan penanda khusus berdasarkan informasi eksplisit pada dataset terbaru.

## Technical Requirements

- Gunakan Python, Pandas, Openpyxl, Matplotlib, Seaborn, dan Jupyter Notebook.
- Gunakan kode sederhana dan mudah dipahami.
- Gunakan relative path dalam kode.
- Gunakan bahasa Indonesia untuk dokumentasi dan penjelasan Markdown.
- Pertahankan NIP sebagai string.
- Jangan mengubah atau menimpa dataset asli.
- Jangan mengisi missing values berdasarkan asumsi.
- Dokumentasikan alasan setiap eksklusi.
- Hindari metode statistika kompleks yang tidak diperlukan.
- Pastikan seluruh proses reproducible.
- Jangan mengirimkan data mentah atau informasi identitas pegawai ke layanan eksternal tanpa izin.
- Utamakan laporan agregat dalam percakapan.

## Analysis Workflow

1. Data Understanding.
2. Data Cleaning.
3. Data Filtering.
4. Talent Mapping.
5. Talent Ranking.
6. Exploratory Data Analysis.
7. Reporting and Validation.

Kerjakan satu tahap dalam satu waktu.

Pada akhir setiap tahap, lakukan validasi, laporkan jumlah data, temuan, kendala, dan file yang dihasilkan.

Tunggu persetujuan pengguna sebelum melanjutkan.

## Validation

- Periksa duplikasi NIP.
- Rekonsiliasi jumlah pegawai pada setiap tahap.
- Pastikan kategori kandidat tidak tumpang tindih.
- Validasi aturan khusus wilayah.
- Validasi ketentuan pengurutan kandidat.
- Catat seluruh ketidaksesuaian data.
- Jangan memaksakan hasil agar sama dengan angka eksplorasi awal.

## Output Directories

- data/processed/: hasil pengolahan data.
- notebooks/: Jupyter Notebook.
- outputs/excel/: hasil analisis Excel.
- outputs/visualizations/: visualisasi.
- outputs/reports/: dokumentasi dan laporan.

## Main Principle

Prioritaskan akurasi, transparansi, konsistensi, dan keterlacakan data daripada kecepatan pengerjaan.
