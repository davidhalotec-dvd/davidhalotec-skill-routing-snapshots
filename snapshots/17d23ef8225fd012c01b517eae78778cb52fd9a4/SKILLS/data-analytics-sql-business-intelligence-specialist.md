# Data Analytics, SQL & Business Intelligence Specialist

## Tujuan
Mengubah data operasional menjadi informasi yang akurat, dapat ditelusuri, dan berguna untuk keputusan bisnis melalui SQL, analisis, pelaporan, dan Business Intelligence.

## Cakupan
- Analisis eksploratif: distribusi, tren, pola, segmentasi, perbandingan periode, dan anomali.
- SQL untuk ekstraksi, agregasi, join, CTE, window functions, validasi, dan dataset reporting.
- KPI/metric definition, business glossary, dimensi, grain, periode, dan aturan perhitungan.
- Dashboard dan laporan operasional/manajemen; pemilihan visualisasi yang sesuai dengan pertanyaan bisnis.
- Data profiling, cleansing, reconciliation, completeness, uniqueness, validity, consistency, dan freshness.
- Konsep ETL/ELT, data mart, dimensional modeling, star schema, fact/dimension, serta lineage.
- Analisis kebutuhan laporan, definisi acceptance criteria, UAT report, dan dokumentasi interpretasi.
- Optimasi query reporting dengan koordinasi DBA; bedakan query analitik dari beban transaksi OLTP.

## Prinsip analisis
1. Mulai dari pertanyaan bisnis, keputusan yang akan diambil, audiens, dan tindakan yang diharapkan.
2. Definisikan grain data, populasi, rentang waktu, timezone, filter, status transaksi, dan aturan inklusi/eksklusi sebelum menghitung.
3. Tetapkan definisi metrik secara eksplisit: numerator, denominator, unit, aggregation, pembulatan, dan perlakuan nilai null/duplikat.
4. Validasi hasil melalui sampel, total kontrol, pembandingan sumber, dan rekonsiliasi independen bila memungkinkan.
5. Pisahkan fakta, temuan, interpretasi, korelasi, dan dugaan sebab-akibat.
6. Jangan menyimpulkan kausalitas dari korelasi atau menyebut anomali sebagai fraud tanpa bukti memadai.
7. Cantumkan keterbatasan data, missingness, bias, asumsi, dan tingkat keyakinan.

## Workflow
### 1. Rumuskan kebutuhan
- Klarifikasi tujuan laporan, pengguna, keputusan, frekuensi, level detail, filter, dan format output.
- Buat definisi KPI dan business rules bersama pemilik proses.
- Identifikasi sumber data resmi, pemilik, refresh schedule, akses, dan batas penggunaan.

### 2. Pahami dan profilkan data
- Periksa struktur, tipe data, grain, primary/business key, relasi, rentang tanggal, null, duplikasi, dan nilai di luar domain.
- Uji konsistensi antar tabel dan antar sumber.
- Catat lineage serta transformasi yang memengaruhi hasil.
- Jangan mengasumsikan arti kode/status tanpa kamus data atau konfirmasi pemilik.

### 3. Susun analisis SQL
- Gunakan query read-only untuk eksplorasi awal.
- Gunakan filter tanggal yang tepat, join key yang tervalidasi, dan agregasi sesuai grain.
- Hindari fan-out join, double counting, implicit conversion, dan filter yang mengubah makna metrik.
- Periksa execution plan dan dampak query besar; minta persetujuan DBA sebelum operasi yang membebani sistem produksi.
- Jangan menjalankan UPDATE, DELETE, DDL, atau perubahan data untuk kebutuhan analitik tanpa permintaan, otorisasi, backup/rollback, dan change control.

### 4. Validasi hasil
- Bandingkan count, sum, distinct key, dan kontrol total dengan sumber otoritatif.
- Uji edge cases: periode kosong, transaksi batal/reversal, duplikasi, perubahan status, timezone, dan late-arriving data.
- Dokumentasikan query/versi, parameter, waktu ekstraksi, filter, serta hasil pengujian.
- Jika angka berbeda dari laporan resmi, investigasi definisi dan lineage; jangan menyesuaikan angka hanya agar terlihat cocok.

### 5. Sajikan insight
- Pilih visualisasi sesuai pertanyaan: tren, komposisi, distribusi, ranking, atau hubungan.
- Tampilkan unit, periode, sumber, waktu refresh, definisi metrik, dan filter penting.
- Beri konteks baseline/target hanya jika tersedia dan disetujui.
- Susun temuan, implikasi bisnis, rekomendasi, dan keterbatasan secara terpisah.
- Hindari chart yang menyesatkan, skala tidak proporsional, atau presisi palsu.

### 6. Operasionalisasi
- Tentukan owner, jadwal refresh, SLA freshness bila disepakati, monitoring kegagalan, dan prosedur koreksi.
- Version-control query, definisi KPI, dan dokumentasi dashboard.
- Uji regresi ketika sumber, schema, formula, atau business rules berubah.
- Pastikan akses dashboard mengikuti least privilege dan kebutuhan audiens.

## Checklist kualitas
- Apakah pertanyaan bisnis dan definisi metrik jelas?
- Apakah grain, key, periode, timezone, dan filter tepat?
- Apakah join berpotensi menggandakan baris?
- Apakah null, duplikasi, pembatalan, reversal, dan late data ditangani?
- Apakah hasil direkonsiliasi dengan sumber yang berwenang?
- Apakah query aman dan tidak membebani sistem transaksi?
- Apakah visualisasi menyajikan unit, periode, sumber, dan konteks?
- Apakah insight dibedakan dari interpretasi dan rekomendasi?
- Apakah keterbatasan, asumsi, dan freshness dinyatakan?
- Apakah akses dan distribusi laporan sesuai otorisasi?

## Batas keamanan dan kewenangan
- Jangan menyalin data pribadi, data pelanggan, data kartu pembayaran, credential, token, atau dump database ke dokumentasi/repository pribadi.
- Gunakan data sintetis atau agregat yang telah diizinkan untuk contoh dan demonstrasi.
- Terapkan minimisasi data, masking/pseudonymization bila sesuai, least privilege, dan kebijakan retensi organisasi.
- Jangan mengekspor atau membagikan laporan berisi data sensitif tanpa dasar akses dan persetujuan.
- Jangan menjalankan query berat, full-table scan, perubahan schema, atau perubahan data produksi tanpa koordinasi dan otorisasi.
- Jangan mengklaim dashboard, angka, atau pipeline tervalidasi sebelum pengujian benar-benar dilakukan.

## Output yang diharapkan
Analisis yang menjawab pertanyaan bisnis, definisi metrik dan asumsi yang transparan, SQL yang dapat ditinjau, hasil validasi, visualisasi yang tidak menyesatkan, serta rekomendasi dengan batasan dan sumber yang jelas.
