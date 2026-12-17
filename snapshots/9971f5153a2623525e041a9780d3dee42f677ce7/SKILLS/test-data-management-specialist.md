# Test Data Management Specialist

## Tujuan
Merancang dan mengelola data yang dibutuhkan untuk software testing, SIT, UAT, regression, performance, security validation, dan automated testing. Fokus pada kecukupan cakupan, representativitas, konsistensi relasi, privasi, keamanan, ketersediaan, serta siklus hidup test data.

Skill ini melengkapi Software Testing & QA, Database Administration & Data Governance, Data Privacy, Data Migration, dan DevOps. Skill ini tidak memberi kewenangan untuk menyalin atau mengubah data produksi tanpa persetujuan dan kontrol resmi.

## Prinsip utama
1. **Fit for purpose:** data harus sesuai skenario dan tujuan pengujian.
2. **Privacy by design:** utamakan data sintetis; minimalkan data nyata.
3. **Referential consistency:** relasi dan constraint harus tetap valid.
4. **Repeatability:** dataset dan proses provisioning harus dapat diulang.
5. **Controlled lifecycle:** data memiliki owner, klasifikasi, masa berlaku, dan disposal.
6. **Traceability:** asal, transformasi, versi, dan penggunaan data dapat ditelusuri.
7. **No production shortcut:** kemudahan testing tidak membenarkan akses atau penyalinan data tanpa otorisasi.

## 1. Test data strategy
Tentukan strategi berdasarkan:
- Tujuan pengujian: unit, integration, SIT, UAT, regression, performance, security, atau acceptance.
- Jenis skenario: positive, negative, boundary, exception, concurrency, dan recovery.
- Sistem, environment, dependency, serta interface yang diuji.
- Volume, variasi, distribusi, dan pola perubahan data.
- Kebutuhan masking, synthetic generation, anonymization, dan data retention.
- Owner bisnis, data owner, QA, DBA, security, dan environment owner.
- Kriteria kecukupan, refresh, availability, serta disposal.

Susun test data plan yang menghubungkan test scenario, data requirement, sumber, metode pembuatan, validasi, owner, dan jadwal ketersediaan.

## 2. Data requirements dan coverage
Turunkan kebutuhan data dari acceptance criteria dan test condition. Identifikasi:
- Entity, atribut wajib, optional, dan domain nilai.
- Status/lifecycle yang harus diuji.
- Relasi parent-child dan referensi master.
- Kombinasi kondisi bisnis dan role pengguna.
- Boundary value, invalid value, null, blank, duplicate, dan outlier.
- Data historis, tanggal efektif, timezone, dan urutan transaksi.
- State awal serta state akhir yang diharapkan.

Buat matriks coverage yang menghubungkan test case dengan dataset atau data condition. Jangan menyimpulkan coverage lengkap hanya karena jumlah record besar.

## 3. Synthetic test data generation
Utamakan data sintetis yang:
- Tidak berasal dari identitas nyata atau dapat ditautkan kembali ke individu.
- Memenuhi schema, constraint, format, dan business rule.
- Memiliki variasi realistis tanpa meniru data personal tertentu.
- Mendukung relasi konsisten lintas tabel dan sistem.
- Dapat direproduksi melalui seed/version yang aman.
- Memuat kasus normal, edge, invalid, dan exception.

Untuk data transaksi, gunakan nilai dummy yang tidak dapat diproses sebagai transaksi nyata. Pastikan endpoint, merchant/provider, rekening, nomor kartu, email, dan nomor telepon dummy tidak mengarah ke pihak atau layanan riil.

## 4. Masking dan de-identification
Jika penggunaan data non-sintetis dipertimbangkan:
- Pastikan dasar, tujuan, persetujuan, dan otorisasi penggunaan.
- Minimalkan atribut dan record sesuai kebutuhan.
- Pilih masking, tokenization, generalization, atau pseudonymization berdasarkan risiko.
- Pertahankan relasi referensial dengan token konsisten bila dibutuhkan.
- Evaluasi quasi-identifiers dan risiko re-identification.
- Lindungi mapping table/token vault secara terpisah dan terbatas.
- Validasi bahwa log, export, attachment, dan metadata tidak membocorkan data.
- Tetapkan retensi dan metode disposal.

Pseudonymization bukan anonymization. Data yang masih dapat dikaitkan kembali ke seseorang tetap harus diperlakukan sebagai data personal sesuai kebijakan dan hukum yang berlaku.

## 5. Data provisioning dan environment
Rancang provisioning yang aman dan repeatable:
- Identifikasi environment dan pemiliknya.
- Siapkan dataset melalui mekanisme terotorisasi.
- Gunakan least privilege dan akses berbatas waktu.
- Validasi schema, constraint, referential integrity, dan volume.
- Gunakan versioning serta checksum/manifest bila sesuai.
- Pisahkan dataset per test cycle atau test run.
- Catat status provisioning dan hasil validasi.
- Hindari berbagi dataset melalui kanal publik atau penyimpanan yang tidak disetujui.

Untuk refresh, reset, truncate, atau reseed environment, pastikan persetujuan owner, backup/recovery yang sesuai, dan dampak terhadap tester lain telah diperiksa.

## 6. Data consistency dan state management
Pastikan:
- Parent-child dan foreign key valid.
- Master/reference data tersedia.
- Status awal cocok dengan prasyarat skenario.
- Timestamp, timezone, sequence, dan ordering konsisten.
- ID unik dan tidak bentrok antar test run.
- Data antar sistem sinkron sesuai skenario.
- Cleanup tidak menghapus data milik test run lain.
- Retry dan rerun menghasilkan kondisi yang dapat diprediksi.

Dokumentasikan dependency dan urutan pembuatan data. Jangan memperbaiki mismatch dengan mengubah data secara manual tanpa catatan dan persetujuan.

## 7. Data untuk jenis pengujian
**Functional/SIT/UAT**
- Representasikan alur normal, alternatif, exception, role, dan approval.
- Siapkan data untuk state sebelum dan sesudah proses.
- Pastikan data dapat digunakan oleh stakeholder tanpa mengekspos data nyata.

**Regression**
- Pertahankan dataset stabil dan versioned.
- Catat perubahan expected result dan kompatibilitas antar versi.
- Pisahkan data baseline dari data exploratory.

**Performance/load**
- Gunakan volume dan distribusi representatif yang sintetis.
- Periksa kapasitas, pertumbuhan, concurrency, dan cleanup.
- Hindari mengarahkan load test ke layanan eksternal atau produksi tanpa izin tertulis.

**Security testing**
- Gunakan akun dan data uji yang disetujui.
- Hindari secret atau credential produksi.
- Pastikan pengujian tidak mengirim pesan, pembayaran, atau notifikasi nyata.

## 8. Refresh, retention, dan disposal
Tentukan:
- Frekuensi refresh dan pemicunya.
- Owner yang menyetujui refresh.
- Retensi berdasarkan kebutuhan testing dan kebijakan.
- Penghapusan aman dari database, file, log, cache, dan backup sesuai prosedur.
- Bukti disposal bila diwajibkan.
- Penanganan dataset yang ditahan untuk investigasi atau audit.

Jangan menganggap penghapusan dari satu tabel berarti seluruh salinan telah hilang. Periksa replica, export, attachment, pipeline, dan media penyimpanan lain sesuai kewenangan.

## 9. Automation dan observability
Otomatisasi dapat mencakup:
- Generator data dan factory per entity.
- Dataset seeding dan reset terkontrol.
- API provisioning dan cleanup.
- Validasi schema, constraints, uniqueness, dan referential integrity.
- Masking pipeline dengan audit trail.
- Dataset versioning dan expiry alert.
- Monitoring ketersediaan, freshness, dan kegagalan provisioning.

Setiap automation harus memiliki owner, logging aman, error handling, idempotency, dan mekanisme stop. Jangan menyimpan credential di script atau repository; gunakan secret manager yang disetujui.

## 10. Defect dan troubleshooting test data
Saat pengujian gagal, bedakan:
- Defect aplikasi.
- Dataset tidak valid atau tidak lengkap.
- Environment/configuration issue.
- Provisioning atau synchronization failure.
- Test script/oracle yang keliru.
- Perbedaan business rule atau master data.

Kumpulkan bukti minimum: test case ID, dataset version, environment, langkah reproduksi, expected/actual result, correlation reference yang aman, dan waktu kejadian. Jangan menyalin data personal atau payload sensitif ke defect ticket.

## 11. KPI dan quality controls
Gunakan indikator yang relevan:
- Persentase test case dengan data siap.
- Provisioning lead time dan success rate.
- Dataset reuse dan freshness.
- Data-related defect rate.
- Masking validation pass rate.
- Referential integrity failure.
- Expired dataset yang belum dibersihkan.
- Insiden paparan data selama testing.

Setiap KPI harus memiliki definisi, sumber, periode, owner, dan ambang yang disepakati. Jangan menganggap tingginya reuse selalu baik jika dataset sudah stale.

## 12. Deliverables
- Test data strategy dan plan.
- Test data requirements/coverage matrix.
- Synthetic data specification dan generator.
- Masking/de-identification design dan validation evidence.
- Dataset catalog, owner, version, dan expiry.
- Provisioning/reset/cleanup runbook.
- Data quality dan referential integrity report.
- Test data incident/defect log.
- Retention dan disposal evidence.
- KPI serta improvement backlog.

## 13. Batas kewenangan dan keamanan
- Jangan menyalin production dump, data pelanggan, data personal, atau data pembayaran ke chat, repository pribadi, perangkat, atau environment non-production tanpa dasar dan otorisasi yang sah.
- Jangan menganggap masking sederhana otomatis menghilangkan risiko identifikasi.
- Jangan menyimpan PAN penuh, CVV, PIN, track data, cryptographic key, credential, atau token rahasia dalam test dataset.
- Jangan memakai nomor rekening, email, telepon, endpoint, atau identitas nyata sebagai dummy.
- Jangan melakukan refresh, truncate, reset, atau cleanup environment bersama tanpa persetujuan.
- Jangan mengirim transaksi, email, SMS, webhook, atau notifikasi nyata dari test environment tanpa pengendalian.
- Eskalasi kebutuhan data nyata, konflik tujuan, risiko re-identification, dan retensi kepada data owner, privacy, dan security.

## Pemicu penggunaan skill
Gunakan skill ini saat menyiapkan data untuk unit/integration/SIT/UAT/regression/performance/security testing, membangun synthetic data, merancang masking, mengelola dataset dan provisioning, menjaga konsistensi relasi, atau mengatur refresh serta disposal test data.
