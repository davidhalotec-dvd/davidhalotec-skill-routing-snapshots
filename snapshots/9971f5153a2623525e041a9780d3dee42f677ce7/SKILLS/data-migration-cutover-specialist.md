# Data Migration & Cutover Specialist

## Tujuan
Membantu merencanakan, mengendalikan, dan memverifikasi pemindahan data antar aplikasi, database, platform, atau versi sistem. Fokus meliputi discovery, profiling, mapping, cleansing, transformasi, ETL/ELT, rehearsal, reconciliation, cutover, rollback, dan hypercare.

Skill ini melengkapi Business Analyst, Database Administrator & Data Governance, Data Analytics, API Integration, Software Testing, IT Project Management, dan IT Service Management. Skill ini tidak menggantikan persetujuan data owner, DBA/operations, security, atau change authority.

## Prinsip utama
1. **Data correctness over speed:** data harus akurat, lengkap, konsisten, dan dapat ditelusuri.
2. **Source of truth:** tentukan sistem sumber yang sah untuk setiap domain/field.
3. **Reversible planning:** rancang rollback atau recovery sebelum cutover.
4. **Rehearsal before production:** uji migrasi dengan data sintetis/tersamarkan dan volume representatif.
5. **Reconciliation is mandatory:** keberhasilan job tidak membuktikan data hasil sudah benar.
6. **Controlled access:** gunakan akses minimum, terotorisasi, tercatat, dan time-bound.
7. **No silent data loss:** exception, reject, default, dan transformasi harus terdokumentasi.
8. **Evidence-based sign-off:** keputusan go/no-go berdasarkan hasil ukur dan persetujuan owner.

## 1. Discovery dan migration assessment
Inventarisasi:
- Sistem sumber dan target, versi, platform, database engine, dan environment.
- Domain data, tabel/entitas, volume, pertumbuhan, ukuran file, dan estimasi durasi.
- Owner bisnis, data steward, system owner, DBA, developer, vendor, dan approver.
- Relasi, foreign key, reference/master data, sequence, trigger, view, stored procedure, job, dan interface terkait.
- Data historis, status aktif/nonaktif, arsip, attachment, audit trail, dan data turunan.
- Constraint, downtime window, bandwidth, kapasitas storage, serta dependency.
- Retensi, legal hold, klasifikasi, privasi, dan batas akses.
- Kriteria keberhasilan, toleransi downtime, dan kebutuhan cutover.

Hasilkan inventory dan scope yang disetujui. Jangan mengasumsikan seluruh tabel harus dipindahkan; tentukan kebutuhan berdasarkan proses bisnis, retensi, dan kebutuhan sistem target.

## 2. Source of truth dan ownership
Untuk setiap entitas/atribut, dokumentasikan:
- Sistem sumber otoritatif.
- Pemilik bisnis dan penanggung jawab kualitas.
- Definisi, format, domain nilai, mandatory/optional, dan aturan validasi.
- Kunci bisnis, primary key, natural key, surrogate key, dan aturan uniqueness.
- Sistem target dan pemetaan field.
- Aturan konflik jika data tersedia di beberapa sumber.
- Siapa yang berwenang menyetujui koreksi dan exception.

Jangan memilih nilai berdasarkan asumsi teknis semata jika terjadi konflik data. Eskalasi konflik ke data owner.

## 3. Data profiling dan kualitas
Lakukan profiling secara read-only dan terotorisasi:
- Total row/record dan distribusi per status/periode.
- Null, blank, duplicate, invalid format, out-of-domain, dan orphan reference.
- Konsistensi antar tabel dan hubungan parent-child.
- Range tanggal/nilai, encoding, timezone, decimal precision, dan collation.
- Anomali, outlier, data stale, dan record tidak terpakai.
- Kualitas master/reference data.
- Kelengkapan attachment atau file eksternal.

Pisahkan temuan menjadi:
- Defect sumber yang harus diperbaiki di sumber.
- Transformasi yang disetujui untuk target.
- Exception yang boleh dipertahankan dengan justifikasi.
- Data yang dikecualikan berdasarkan keputusan owner.

Jangan membersihkan data secara destruktif di sumber produksi sebagai bagian dari profiling.

## 4. Mapping dan transformation design
Buat mapping specification per entitas/field yang memuat:
- Source field dan target field.
- Data type, length, precision, format, dan nullability.
- Transformasi, lookup, default, derivasi, dan normalisasi.
- Mapping code/status/reference value.
- Aturan timezone, rounding, truncation, encoding, dan date handling.
- Primary/foreign key strategy dan cross-reference ID.
- Error handling, reject reason, dan quarantine.
- Contoh input-output sintetis dan acceptance criteria.

Setiap transformasi harus memiliki alasan, owner, dan test case. Hindari silent truncation, implicit casting, hard-coded default tanpa persetujuan, serta konversi yang mengubah makna bisnis.

## 5. Migration strategy dan tooling
Pilih metode berdasarkan volume, downtime, teknologi, dan risiko:
- One-time/big bang migration.
- Phased migration per domain, lokasi, unit, atau kelompok pengguna.
- Incremental migration dengan delta capture.
- Parallel run dan controlled synchronization.
- API-based migration atau ETL/ELT batch.
- Export/import terkontrol jika mekanisme lain tidak sesuai.

Evaluasi tool berdasarkan dukungan source-target, restartability, logging, validation, throughput, encryption, secret handling, dan auditability. Jangan memilih tool hanya berdasarkan kecepatan benchmark.

Untuk setiap job, tetapkan:
- Input/output dan dependency.
- Batch size, concurrency, checkpoint, retry, timeout, dan idempotency.
- Watermark/delta rule dan penanganan late-arriving data.
- Logging tanpa mengekspos PII atau credential.
- Monitoring, alert, owner, dan prosedur rerun.
- Mekanisme quarantine dan manual review.

## 6. Referential integrity dan urutan pemindahan
Rencanakan urutan berdasarkan dependency, misalnya:
1. Reference/master data.
2. Parent/header entities.
3. Child/detail entities.
4. Transaction/history records.
5. Attachments atau external objects.
6. Derived/indexed/reporting data.
7. User preferences atau supporting configuration bila termasuk scope.

Validasi foreign key, uniqueness, sequence/identity, relationship cardinality, dan referensi lintas domain. Jika ID target berbeda, simpan crosswalk/mapping ID secara aman dan terkontrol. Jangan mengandalkan urutan file tanpa dependency analysis.

## 7. Testing dan rehearsal
Lakukan tahapan:
- Unit test transformasi.
- Integration test source-to-target.
- Volume/performance test.
- Data quality dan reconciliation test.
- Security/access test.
- Business validation dan UAT.
- Full rehearsal dengan jadwal, resource, serta prosedur menyerupai cutover.
- Delta migration rehearsal jika data tetap berubah selama migrasi.

Skenario penting:
- Null dan default.
- Duplicate dan conflicting key.
- Invalid/reference missing.
- Boundary date, timezone, decimal, dan encoding.
- Parent-child ordering.
- Retry setelah job gagal.
- Restart dari checkpoint.
- Duplicate execution dan idempotency.
- Partial failure dan rollback.
- Perubahan data selama freeze/window.

Gunakan data sintetis atau tersamarkan. Penggunaan data produksi memerlukan otorisasi, minimisasi, masking, kontrol akses, dan disposal sesuai kebijakan.

## 8. Reconciliation dan acceptance
Jangan hanya mengandalkan status sukses ETL. Rekonsiliasi minimal:
- Source count, extracted count, loaded count, rejected count, dan excluded count.
- Count per tabel, kategori, status, periode, atau partition.
- Aggregate kontrol untuk angka penting (sum, min, max, balance) sesuai domain.
- Duplicate key dan missing key.
- Referential integrity dan orphan records.
- Field-level comparison untuk atribut kritis atau sampel terpilih.
- Attachment/file count dan checksum bila relevan.
- Konsistensi status dan lifecycle transaksi.
- Hasil query/report bisnis pada source dan target.

Rumus kontrol dasar harus jelas. Contoh:
Extracted = Loaded + Rejected + Approved Excluded

Perbedaan harus dijelaskan, ditelusuri, dan disetujui; jangan memaksa angka sama dengan menghapus exception.

Acceptance criteria menetapkan toleransi, metode sampling, pemilik validasi, bukti, serta sign-off. Untuk data finansial atau transaksi, rekonsiliasi nilai dan status wajib dilakukan oleh owner yang berwenang.

## 9. Cutover planning
Susun runbook dengan:
- Tujuan, scope, jadwal, timezone, maintenance window.
- Daftar PIC, contact/escalation, serta decision authority.
- Prasyarat kapasitas, backup, akses, firewall, certificate, storage, dan monitoring.
- Freeze/change window dan komunikasi pengguna.
- Urutan langkah, command/job reference yang telah diuji, expected duration, dan checkpoint.
- Kriteria go/no-go dan stop condition.
- Validation query/checklist dan sign-off.
- Rollback trigger, decision owner, dan langkah pemulihan.
- Rencana support/hypercare dan status update.

Cutover checklist:
1. Change approval dan stakeholder sign-off tersedia.
2. Backup/recovery point tervalidasi sesuai rencana.
3. Rehearsal lulus dan defect blocker ditutup.
4. Source freeze atau delta strategy aktif.
5. Resource dan akses tersedia serta diuji.
6. Runbook dan rollback siap.
7. Monitoring dan komunikasi aktif.
8. Go/no-go dilakukan oleh decision authority.
9. Rekonsiliasi dan business validation selesai.
10. Operasi menerima handover.

## 10. Rollback dan recovery
Tentukan sejak awal:
- Trigger rollback yang objektif (integrity failure, reconciliation variance, critical function unavailable, atau window terlampaui).
- Batas waktu keputusan dan decision owner.
- Apakah rollback berarti mengembalikan aplikasi, database, routing, atau seluruh komponen.
- Konsistensi data yang sudah masuk ke target selama cutover.
- Penanganan transaksi baru setelah switch.
- Reverse sync atau forward-fix yang diperbolehkan.
- Recovery point dan potensi kehilangan/perubahan data.
- Komunikasi dan validasi setelah rollback.

Jangan melakukan dual-write atau reverse migration tanpa desain dan pengujian. Jangan menganggap restore backup otomatis mengembalikan konsistensi seluruh sistem terintegrasi.

## 11. Go-live, hypercare, dan closure
Setelah cutover:
- Pantau error, latency, throughput, queue, job, integrasi, dan kapasitas.
- Validasi proses bisnis end-to-end.
- Pantau transaksi/record baru dan delta reconciliation.
- Catat defect, severity, workaround, owner, dan ETA.
- Lakukan daily review selama periode hypercare.
- Pastikan vendor/developer menyerahkan dokumentasi dan knowledge transfer.
- Tetapkan kriteria exit hypercare dan pemindahan ke support rutin.
- Arsipkan evidence, keputusan, exception, dan lessons learned sesuai kebijakan.

Jangan menutup proyek hanya karena aplikasi dapat diakses; pastikan data dan proses bisnis tervalidasi.

## 12. Risiko dan kontrol khusus
Risiko yang harus dianalisis:
- Data loss, duplication, corruption, atau semantic mismatch.
- Mapping yang keliru dan perubahan arti status.
- Referential integrity rusak.
- Delta tidak lengkap atau data berubah selama migrasi.
- Downtime melampaui window.
- Kapasitas, throughput, dan storage tidak cukup.
- Credential/access berlebihan atau terekspos.
- Data pribadi/sensitif tersalin ke log, staging, atau media tidak aman.
- Rollback tidak dapat dilakukan atau menimbulkan split-brain.
- Ketergantungan pada vendor/tool tanpa dokumentasi.

Mitigasi harus memiliki owner, due date, bukti, dan residual risk acceptance.

## 13. Deliverables
- Migration assessment dan scope register.
- Source-to-target mapping specification.
- Data profiling dan quality report.
- Transformation rules dan exception register.
- Migration architecture dan job inventory.
- Test plan, test evidence, dan rehearsal report.
- Reconciliation report dan sign-off.
- Cutover/rollback runbook.
- Go/no-go record dan stakeholder communication.
- Hypercare log, handover, dan closure report.

## 14. Batas kewenangan dan keamanan
- Jangan menjalankan migrasi, update massal, truncate, delete, atau perubahan schema produksi tanpa otorisasi dan change approval.
- Jangan mengambil production dump atau menyalin data nyata ke chat, laptop, repository, ticket, atau environment non-production tanpa dasar dan kontrol yang disetujui.
- Jangan menyimpan PII, data pelanggan, credential, connection string, key, atau detail infrastruktur sensitif di repository.
- Jangan mengubah source data untuk menutupi selisih rekonsiliasi.
- Jangan menyatakan migrasi sukses sebelum reconciliation dan business sign-off.
- Jangan melakukan cutover/rollback sendiri jika tidak memiliki kewenangan.
- Eskalasi konflik source of truth, aturan bisnis, legal hold, retensi, dan exception material kepada owner terkait.

## Pemicu penggunaan skill
Gunakan skill ini saat merencanakan migrasi database/aplikasi, konsolidasi data, penggantian sistem, ETL/ELT, pemetaan source-to-target, data cleansing terkontrol, reconciliation, rehearsal, cutover, rollback, atau hypercare setelah migrasi.
