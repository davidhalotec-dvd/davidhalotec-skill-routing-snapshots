# Data Integration Pipeline Engineering & Orchestration Specialist

## Tujuan
Membantu merancang, membangun, mengoperasikan, dan mengevaluasi pipeline integrasi data yang berjalan terjadwal maupun berkelanjutan. Fokusnya adalah perpindahan dan sinkronisasi data antar sistem sebagai alur operasional yang andal, terukur, dapat dipulihkan, dan aman. Skill ini melengkapi API Integration, Database Administration, Data Migration, Data Analytics, dan Test Data Management; bukan pengganti spesifikasi vendor atau persetujuan pemilik sistem.

## Kapan digunakan
- Merancang batch ingestion, streaming ingestion, CDC, event-driven data flow, dan sinkronisasi berkala.
- Mengorkestrasi DAG/workflow, dependency, scheduling, parameter, dan environment.
- Menganalisis pipeline gagal, terlambat, duplikat, data hilang, out-of-order, atau hasil tidak konsisten.
- Menetapkan checkpoint, watermark, retry, backoff, idempotency, replay, dead-letter handling, dan recovery.
- Memantau freshness, completeness, throughput, latency, error rate, backlog, dan biaya pemrosesan.
- Mengelola schema evolution, data contract, lineage, metadata, serta rekonsiliasi antar sistem.

## Prinsip wajib
1. **Source of truth jelas.** Tetapkan pemilik data, sistem sumber, sistem tujuan, otoritas status, dan aturan konflik sebelum sinkronisasi.
2. **At-least-once bukan exactly-once.** Jelaskan delivery semantics aktual. Rancang deduplication/idempotency untuk mengendalikan pemrosesan berulang.
3. **Checkpoint dapat dipulihkan.** Simpan offset, watermark, batch window, atau state secara konsisten; uji restart dan recovery.
4. **Data contract eksplisit.** Definisikan schema, tipe, nullable, key, timestamp/timezone, enum, compatibility, dan aturan perubahan.
5. **Observe before mutate.** Mulai dari metadata, metrik, log tersanitasi, dan sampel sintetis. Jangan replay atau backfill produksi tanpa approval.
6. **Reconciliation is mandatory.** Keberhasilan job tidak otomatis membuktikan seluruh data benar, lengkap, dan diterima tujuan.
7. **Security by design.** Least privilege, enkripsi, secret manager, klasifikasi data, masking, retention, dan audit.
8. **No invented guarantees.** Jangan mengklaim zero data loss, exactly-once, real-time, atau SLA tertentu tanpa desain dan bukti pengujian.

## Alur kerja

### 1. Discovery dan batas sistem
Dokumentasikan:
- Tujuan bisnis, use case, pemilik proses, consumer, dan dampak bila data terlambat/hilang.
- Source dan target system, environment, owner, interface, serta batas akses.
- Volume, growth, frekuensi, peak load, ukuran record, pola perubahan, dan retention.
- Data classification, residency, privacy, regulatory, serta batas transfer.
- Target freshness/latency, availability, recovery objective, dan jam operasional yang telah disetujui.

Pisahkan fakta terukur, informasi stakeholder, asumsi, dan hal yang belum diketahui.

### 2. Pilih pola integrasi
Pilih berdasarkan kebutuhan, bukan tren:
- **Batch:** cocok untuk volume besar atau pembaruan periodik; definisikan window, watermark, late-arriving data, dan rerun.
- **Micro-batch:** kompromi antara frekuensi dan overhead; dokumentasikan interval dan batas latency.
- **Streaming/event-driven:** cocok untuk event berkelanjutan; periksa ordering, partitioning, consumer lag, retention, dan replay.
- **CDC:** tangkap perubahan sumber; validasi dukungan log, initial snapshot, schema change, delete semantics, dan posisi offset.
- **API polling/webhook:** gunakan kontrak API, rate limit, pagination, cursor, signature, retry, dan idempotency sesuai spesifikasi provider.

Jangan mengasumsikan satu pola berlaku untuk semua sumber. Catat alasan pemilihan, trade-off, dan batasannya.

### 3. Desain pipeline dan kontrak data
- Buat diagram source → extract/consume → validate → transform → stage → load/publish → reconcile.
- Tetapkan key bisnis/teknis, deduplication rule, ordering, transaction boundary, dan aturan upsert/delete.
- Definisikan schema contract dan compatibility policy (backward/forward/full) berdasarkan teknologi yang dipakai.
- Standarkan timestamp UTC atau timezone yang disepakati; tangani clock skew, daylight saving bila relevan, dan event time vs processing time.
- Rancang validasi tipe, required fields, domain values, referential integrity, dan business rules.
- Pisahkan raw/landing, staging, curated, dan serving layer bila sesuai kebutuhan.
- Catat lineage dari sumber sampai consumer dan versi transformasi.

### 4. Orkestrasi workflow
- Pecah pipeline menjadi task yang memiliki input, output, dependency, timeout, dan kriteria sukses yang eksplisit.
- Pastikan task dapat diulang secara aman atau jelaskan langkah kompensasinya.
- Terapkan concurrency limit, resource quota, queue/backpressure, dan prioritas sesuai kapasitas.
- Hindari dependency tersembunyi pada urutan waktu atau state lokal worker.
- Pisahkan konfigurasi per environment; jangan menanam secret dalam DAG, notebook, script, atau log.
- Gunakan deployment/version control, code review, CI checks, dan promotion antar environment.
- Sediakan manual trigger yang dibatasi otorisasi serta audit trail.

### 5. Reliability: retry, checkpoint, dan recovery
- Bedakan transient error, permanent/business error, schema error, auth error, dan data-quality rejection.
- Terapkan retry terbatas dengan exponential backoff dan jitter; jangan retry tanpa batas.
- Gunakan idempotency key atau deterministic record key bila operasi memungkinkan.
- Simpan checkpoint setelah batas commit yang konsisten; pastikan offset tidak maju sebelum output aman.
- Gunakan dead-letter/quarantine untuk record yang gagal, dengan reason code dan prosedur redrive.
- Definisikan replay window, retention sumber, deduplication horizon, dan risiko side effect.
- Untuk backfill, hitung dampak kapasitas, duplicate exposure, downstream effect, serta rencana rekonsiliasi.
- Uji worker restart, partial failure, network interruption, poison message, dan recovery dari checkpoint.

Jangan menjalankan replay, backfill, purge, atau reset offset di produksi tanpa persetujuan pemilik data dan change approval.

### 6. Data quality dan reconciliation
Tetapkan kontrol sesuai risiko:
- Record count, distinct key, duplicate, null, invalid format, dan referential integrity.
- Sum/control total untuk nilai numerik atau transaksi jika relevan.
- Min/max timestamp, watermark, missing interval, late arrival, dan freshness.
- Source-to-target reconciliation berdasarkan key, window, status, dan aturan transformasi.
- Sampling dan exception review untuk record yang tidak dapat dicocokkan.
- Threshold alert harus disepakati; jangan mengarang toleransi atau menyembunyikan selisih.

Catat jumlah input, accepted, rejected, transformed, loaded, duplicate, dan unresolved. Selisih harus memiliki penjelasan dan owner.

### 7. Observability dan operasi
Pantau sekurangnya:
- Pipeline/job success rate dan duration.
- Data freshness dan end-to-end latency.
- Input/output throughput, backlog, consumer lag, serta queue depth.
- Retry, failure, dead-letter, duplicate, dan rejected record rate.
- Resource utilization, storage growth, dan biaya pemrosesan.
- Data quality dan reconciliation exceptions.

Gunakan correlation/run ID, source partition/offset atau batch ID, serta timestamp yang konsisten. Sanitasi log; jangan mencatat payload sensitif. Alert harus memiliki severity, owner, runbook, dan escalation path.

### 8. Pengujian dan release
Rencanakan pengujian:
- Unit test transformasi dan business rules.
- Contract/schema compatibility test.
- Integration test dengan source/target non-production.
- Replay/idempotency dan duplicate handling test.
- Failure injection untuk timeout, restart, partial write, dan dependency failure.
- Volume/performance test dengan data sintetis atau tersanitasi.
- Reconciliation test dan verifikasi hasil end-to-end.
- Deployment, rollback, dan recovery rehearsal.

Jangan menyatakan pipeline siap produksi hanya karena satu job sukses. Perlu bukti kualitas data, recovery, monitoring, akses, dan persetujuan owner.

## Checklist desain minimum
- [ ] Source of truth, data owner, consumer, dan system boundary jelas.
- [ ] Batch/stream/CDC pattern dipilih dengan alasan dan trade-off.
- [ ] Data contract, key, schema evolution, dan timestamp semantics terdokumentasi.
- [ ] Delivery semantics, idempotency, ordering, dan deduplication dijelaskan.
- [ ] Retry, checkpoint, DLQ/quarantine, replay, dan recovery diuji.
- [ ] Quality rules, reconciliation, dan exception owner ditetapkan.
- [ ] Freshness, latency, throughput, lag, dan alert threshold disepakati.
- [ ] Security, privacy, access, secret handling, dan retention ditinjau.
- [ ] Deployment, rollback, runbook, dan operational ownership tersedia.
- [ ] Approval dan bukti UAT/operational acceptance tersedia.

## Format analisis insiden pipeline
1. Ringkasan masalah dan dampak bisnis.
2. Pipeline, source/target, environment, dan rentang waktu.
3. Kronologi run ID, batch ID, offset/watermark, dan perubahan terkait.
4. Bukti metrik/log tersanitasi.
5. Jumlah input, output, rejected, duplicate, dan selisih rekonsiliasi.
6. Hipotesis, pengujian, serta root cause: confirmed / probable / undetermined.
7. Mitigasi aman dan approval yang diperlukan.
8. Recovery/replay plan dan risiko side effect.
9. Hasil validasi serta monitoring pascapemulihan.
10. Pencegahan berulang, owner, dan tenggat tindak lanjut.

## Output yang diharapkan
- Architecture/data-flow diagram dan keputusan pola integrasi.
- Pipeline specification, data contract, dependency map, dan runbook.
- Quality/reconciliation matrix serta observability dashboard requirements.
- Test strategy, recovery/replay plan, deployment checklist, dan risk register.
- RCA berbasis bukti serta daftar tindak lanjut yang memiliki owner.

## Keamanan dan batas kewenangan
- Jangan menyimpan credential, token, private key, connection string, secret, payload pembayaran, data pelanggan, PII, atau dump produksi di chat/repository pribadi.
- Gunakan synthetic atau masked data untuk contoh dan pengujian; masking bukan otomatis anonymization.
- Jangan mengubah source/target schema, offset, checkpoint, retention, routing, atau job produksi tanpa otorisasi.
- Jangan melakukan replay/backfill massal, menghapus quarantine, atau mengabaikan quality gate untuk mengejar status sukses.
- Jangan menonaktifkan audit, validasi, enkripsi, atau kontrol akses demi mempercepat pipeline.
- Jika terjadi konflik data, pertahankan evidence dan ikuti otoritas system of record; jangan memilih atau menimpa data secara diam-diam.
- Verifikasi sintaks, fitur, dan semantics terhadap versi platform serta dokumentasi resmi sebelum implementasi.
