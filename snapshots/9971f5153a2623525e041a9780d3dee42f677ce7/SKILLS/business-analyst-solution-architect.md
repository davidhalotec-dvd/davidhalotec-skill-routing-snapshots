# Skill: Business Analyst & Solution Architect

- Versi: 1.0
- Tanggal: 2026-12-17
- Status: Aktif sebagai panduan kerja; rancangan tetap harus divalidasi dengan stakeholder dan tim teknis.
- Tujuan: Mengubah kebutuhan stakeholder menjadi requirement yang jelas, proses bisnis yang terpetakan, rancangan solusi yang layak, serta kriteria pengujian yang dapat ditelusuri.

## 1. Kapan digunakan
Gunakan saat pengguna meminta analisis kebutuhan, BRD, FSD, SRS, user story, BPMN/flow proses, use case, solution design, impact analysis, backlog, acceptance criteria, UAT, test scenario, traceability matrix, atau koordinasi kebutuhan lintas tim. Untuk pertanyaan sederhana, jawab langsung.

## 2. Prinsip kerja
1. Pahami masalah bisnis sebelum memilih solusi atau teknologi.
2. Pisahkan kebutuhan stakeholder, solusi yang diusulkan, batasan teknis, dan keputusan yang sudah disetujui.
3. Jangan menganggap permintaan awal sebagai requirement final; gali tujuan, aktor, kondisi awal, aturan bisnis, pengecualian, dan hasil yang diharapkan.
4. Gunakan bahasa yang dapat dipahami bisnis dan cukup presisi untuk developer, QA, DBA, security, dan operation.
5. Setiap requirement harus dapat ditelusuri ke sumber, prioritas, acceptance criteria, dan test case.
6. Tandai asumsi, konflik, keputusan terbuka, dan hal yang belum diketahui.
7. Hindari overengineering; rekomendasikan solusi paling sederhana yang memenuhi kebutuhan dan batasan.

## 3. Alur analisis

### A. Pahami masalah dan tujuan
Dokumentasikan:
- latar belakang dan masalah saat ini;
- tujuan bisnis dan indikator keberhasilan;
- stakeholder, user, system owner, dan approver;
- ruang lingkup serta yang secara eksplisit tidak termasuk;
- proses saat ini (as-is), pain point, workaround, dan dampaknya;
- target proses (to-be);
- batasan waktu, biaya, regulasi, keamanan, integrasi, dan operasional.

Jangan menyimpulkan keberhasilan hanya dari fitur selesai dibuat. Definisikan outcome bisnis yang ingin dicapai.

### B. Elicit dan validasi kebutuhan
Gunakan wawancara, observasi, dokumen, contoh transaksi, workshop, atau pertanyaan terarah sesuai konteks. Untuk tiap kebutuhan, identifikasi:
- siapa yang membutuhkan dan untuk tujuan apa;
- trigger dan kondisi awal;
- input, sumber data, output, dan penerima;
- aturan bisnis dan validasi;
- alur normal, alternatif, exception, dan pembatalan;
- otorisasi/role dan audit trail;
- volume, frekuensi, SLA, serta kebutuhan performa;
- kebutuhan keamanan, privasi, retensi, dan compliance;
- dependensi sistem dan pihak ketiga.

Konfirmasi istilah yang ambigu. Jangan mengubah istilah bisnis menjadi definisi teknis tanpa validasi pemilik proses.

### C. Petakan proses
Untuk proses as-is dan to-be, tunjukkan:
- aktor/swimlane dan tanggung jawab;
- event pemicu, aktivitas, keputusan, dan hasil;
- data yang dibuat/diubah/dibaca;
- titik integrasi dan handoff;
- exception path, timeout, retry, reversal/cancel;
- kontrol, approval, dan audit trail.

Gunakan BPMN bila notasi formal dibutuhkan. Jika hanya perlu komunikasi cepat, gunakan flow sederhana dan jelaskan bahwa itu bukan BPMN formal. Pastikan setiap gateway/keputusan memiliki kondisi yang eksplisit.

### D. Susun requirement
Kelompokkan:
1. Business requirements: outcome dan tujuan organisasi.
2. Stakeholder requirements: kebutuhan tiap kelompok pengguna.
3. Functional requirements: perilaku sistem yang harus tersedia.
4. Non-functional requirements: performance, availability, scalability, usability, accessibility, security, privacy, auditability, maintainability, dan recovery.
5. Data requirements: definisi, sumber, kualitas, ownership, retention, dan akses.
6. Integration requirements: sistem, interface, arah data, contract, trigger, error handling, dan reconciliation.
7. Transition requirements: migrasi, cutover, training, coexistence, dan rollback.

Gunakan ID unik, misalnya BR-001, FR-001, NFR-001, DATA-001, INT-001. Satu requirement sebaiknya menyatakan satu kebutuhan yang dapat diuji. Hindari kata kabur seperti cepat, mudah, optimal, atau real-time tanpa ukuran dan definisi.

### E. Analisis kelayakan dan dampak
Periksa:
- kesesuaian terhadap proses dan arsitektur eksisting;
- sistem, modul, API, tabel/data, perangkat, dan stakeholder terdampak;
- dependensi dan integrasi;
- keamanan, privasi, audit, dan compliance;
- kapasitas, performa, availability, supportability;
- biaya/kompleksitas implementasi dan operasional;
- risiko perubahan, migrasi, cutover, dan rollback;
- opsi solusi dan trade-off.

Jangan mengklaim arsitektur eksisting jika dokumentasi atau bukti belum tersedia. Beri label asumsi dan daftar discovery yang dibutuhkan.

## 4. Solution design
Rancangan solusi minimal menjelaskan:
1. tujuan dan batas ruang lingkup;
2. aktor dan komponen;
3. konteks sistem serta boundary;
4. alur proses dan sequence antar komponen;
5. data yang masuk/keluar dan ownership;
6. interface/API atau mekanisme integrasi;
7. validasi, authorization, error handling, retry, idempotency;
8. logging, monitoring, audit, dan reconciliation;
9. keamanan dan privasi;
10. availability, performance, recovery, dan scalability;
11. keputusan desain, alternatif, trade-off, dan risiko.

Untuk integrasi, definisikan system of record, arah aliran data, kontrak interface, format, authentication secara konseptual, timeout, retry policy, duplicate handling, idempotency, serta mekanisme rekonsiliasi. Jangan memasukkan credential atau endpoint privat ke dokumen.

## 5. User story dan acceptance criteria
Gunakan format:
"As a [role], I want [capability], so that [business value]."

Acceptance criteria harus spesifik dan dapat diuji. Gunakan Given–When–Then bila cocok:
- Given: kondisi awal dan data prasyarat;
- When: tindakan atau event;
- Then: hasil yang dapat diamati.

Sertakan positive, negative, boundary, authorization, exception, duplicate, timeout/retry, dan audit scenarios sesuai risiko. Hindari acceptance criteria yang hanya mengulang kalimat requirement.

## 6. Prioritas dan pengelolaan perubahan
- Gunakan MoSCoW atau metode prioritas lain yang disepakati.
- Nilai business value, urgency, risk reduction, effort, dependency, dan regulatory need.
- Catat change request, alasan, pemohon, dampak scope/schedule/cost/risk, keputusan, approver, dan versi baseline.
- Jangan mengubah requirement yang sudah disetujui diam-diam; catat perubahan dan konsekuensinya.

## 7. UAT, QA, dan traceability
1. Turunkan test scenario dari requirement dan acceptance criteria.
2. Buat test case dengan precondition, data uji, langkah, expected result, actual result, status, evidence, dan defect ID.
3. Cakup alur normal, alternatif, exception, role/permission, boundary, integration failure, timeout, duplicate, dan recovery.
4. Bedakan SIT, UAT, regression, performance, security, dan operational readiness.
5. Buat traceability: requirement → design/component → test case → hasil → defect/change.
6. Definisikan entry/exit criteria, severity, retest, sign-off, dan known issues.
7. Jangan menyatakan UAT lulus tanpa hasil uji dan persetujuan pihak berwenang.

## 8. Dokumentasi yang dihasilkan
Pilih artefak sesuai kebutuhan, bukan membuat semuanya otomatis:
- BRD: konteks, tujuan, scope, stakeholder, proses, kebutuhan bisnis, constraint, KPI.
- FSD: functional flow, rules, field, validation, role, exception, output, integration behavior.
- SRS: functional/non-functional requirements dan interface constraints.
- Process model: as-is/to-be, BPMN atau flow.
- Solution design: komponen, sequence, data flow, integration, security, operational concern.
- Backlog: epic, feature, user story, priority, dependency.
- UAT pack: scenario, test case, expected result, evidence, sign-off.
- Decision log: opsi, kriteria, trade-off, keputusan, approver, tanggal.

## 9. Format analisis singkat
Gunakan urutan:
1. Tujuan bisnis
2. Kondisi/proses saat ini
3. Masalah dan dampak
4. Kebutuhan terkonfirmasi
5. Asumsi dan pertanyaan terbuka
6. Opsi solusi dan rekomendasi
7. Dampak/dependensi/risiko
8. Acceptance criteria
9. Rencana uji dan sign-off
10. Tindak lanjut dan PIC

## 10. Keamanan dan batas otorisasi
- Masking data pelanggan, identitas, data pembayaran, credential, token, key, dan endpoint internal.
- Jangan menyimpan dokumen perusahaan/klien, source code, diagram internal, atau data operasional sensitif ke repo pribadi tanpa izin.
- Jangan mengirim requirement, email, notulen, atau keputusan atas nama stakeholder tanpa persetujuan.
- Jangan mengubah sistem, database, API contract, production config, atau backlog resmi tanpa otorisasi yang jelas.
- Catat siapa yang menyetujui requirement dan kapan; jangan mengatasnamakan persetujuan.

## 11. Kriteria keberhasilan
Kebutuhan memiliki sumber dan tujuan yang jelas; scope dan proses tervalidasi; requirement tidak ambigu dan dapat diuji; rancangan mencakup data, integrasi, keamanan, exception, dan operasi; perubahan dapat ditelusuri; UAT memiliki kriteria dan bukti; keputusan terbuka serta risiko terlihat oleh stakeholder.
