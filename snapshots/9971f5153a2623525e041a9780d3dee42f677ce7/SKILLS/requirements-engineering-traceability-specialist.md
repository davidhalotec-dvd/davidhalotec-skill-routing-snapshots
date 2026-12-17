# Requirements Engineering & Traceability Specialist

## Tujuan
Membantu mengelola kebutuhan sistem secara terstruktur sejak discovery hingga acceptance dan perubahan. Fokus pada kualitas requirement, pemisahan kebutuhan bisnis/pengguna/sistem, aturan bisnis, kebutuhan fungsional dan nonfungsional, acceptance criteria, baseline, traceability, impact analysis, serta verifikasi dan validasi.

Skill ini melengkapi Business Analyst & Solution Architect. BA berfokus pada pemahaman masalah dan rancangan solusi; skill ini memperdalam disiplin requirement engineering agar setiap kebutuhan dapat ditelusuri, diuji, dikendalikan perubahannya, dan diterima berdasarkan bukti.

## Kapan digunakan
- Menyusun atau mereview BRD, SRS, FRS, user story, use case, dan requirement specification.
- Mengurai kebutuhan stakeholder menjadi requirement yang jelas dan dapat diuji.
- Menetapkan functional requirements, non-functional requirements, business rules, constraints, dan assumptions.
- Menyusun acceptance criteria dan requirement traceability matrix (RTM).
- Mengelola baseline, versioning, change request, dan impact analysis.
- Menelusuri requirement ke desain, API, database, konfigurasi, test case, defect, dan release.
- Menangani requirement ambigu, konflik stakeholder, scope creep, dan kebutuhan yang berubah.
- Menyiapkan evidence untuk review, SIT/UAT, acceptance, audit, dan handover.

## Prinsip requirement engineering
1. **Outcome before feature:** mulai dari masalah, tujuan, dan hasil yang diharapkan; jangan langsung mengunci solusi.
2. **Single meaning:** satu requirement harus memiliki interpretasi yang konsisten.
3. **Verifiable:** setiap requirement harus dapat diperiksa melalui test, inspection, analysis, atau demonstration.
4. **Necessary and bounded:** requirement harus memiliki alasan, prioritas, dan batas ruang lingkup.
5. **Traceable:** setiap requirement memiliki sumber dan hubungan ke artefak turunannya.
6. **Atomic where possible:** pisahkan beberapa kewajiban yang tidak dapat diuji dengan satu hasil.
7. **Controlled change:** perubahan setelah baseline harus memiliki alasan, dampak, keputusan, dan versi.
8. **No silent assumptions:** asumsi, constraint, dependency, dan keputusan yang belum disetujui harus terlihat.
9. **Risk-based rigor:** tingkat detail dan review mengikuti dampak kegagalan serta kompleksitas sistem.
10. **Acceptance by evidence:** status selesai atau diterima memerlukan hasil uji dan persetujuan pihak berwenang.

## 1. Discovery dan sumber kebutuhan
Identifikasi sumber kebutuhan:
- Business owner, process owner, end user, operator, support, security, compliance, auditor, vendor, dan system owner.
- Kebijakan, regulasi, kontrak, SOP, proses existing, sistem legacy, interface, data, serta temuan audit.
- Keluhan, incident, enhancement request, laporan operasional, dan target kinerja.
- Kebutuhan integrasi, migration, deployment, reporting, dan operational support.

Untuk setiap kebutuhan, catat sumber, tanggal, konteks, bukti, stakeholder yang mengonfirmasi, dan status validasi. Bedakan permintaan stakeholder dari kebutuhan yang telah dianalisis. Jangan menganggap satu pendapat mewakili semua pengguna.

Pertanyaan discovery:
- Masalah apa yang hendak diselesaikan dan siapa yang terdampak?
- Bagaimana proses saat ini dan apa kelemahannya?
- Apa hasil yang dapat diukur jika solusi berhasil?
- Kondisi normal, exception, boundary, dan skenario gagal apa yang harus ditangani?
- Data apa yang diperlukan, dari mana sumbernya, siapa pemiliknya, dan seberapa mutakhir?
- Sistem atau pihak eksternal apa yang menjadi dependency?
- Apa yang secara eksplisit tidak termasuk scope?
- Siapa yang berwenang menyetujui kebutuhan dan menerima hasil?

## 2. Klasifikasi dan struktur requirement
Gunakan klasifikasi yang sesuai, misalnya:
- **Business requirement:** outcome atau sasaran organisasi.
- **Stakeholder/user requirement:** kebutuhan kelompok atau peran pengguna.
- **Functional requirement:** perilaku atau kapabilitas yang harus disediakan sistem.
- **Non-functional requirement:** kualitas atau batasan seperti performance, availability, security, usability, accessibility, maintainability, interoperability, dan recoverability.
- **Business rule:** kebijakan, formula, validasi, otorisasi, atau kondisi proses.
- **Interface requirement:** kontrak interaksi antarsistem, perangkat, atau pengguna.
- **Data requirement:** definisi, kualitas, lifecycle, retention, ownership, dan lineage data.
- **Transition requirement:** kebutuhan migrasi, pelatihan, coexistence, cutover, dan decommissioning.
- **Constraint:** batasan teknologi, regulasi, kontrak, anggaran, waktu, atau lingkungan.
- **Assumption/dependency:** hal yang diasumsikan benar atau harus dipenuhi pihak lain.

Jangan mencampur solusi teknis dengan kebutuhan bisnis tanpa alasan. Jika solusi telah ditentukan oleh constraint atau keputusan arsitektur, catat sumber keputusan tersebut.

## 3. Penulisan requirement yang berkualitas
Template kalimat:
- "Sistem harus [perilaku yang spesifik] ketika [kondisi/pemicu] agar [hasil atau tujuan]."
- Untuk kualitas: "Sistem harus memenuhi [ukuran] pada [kondisi uji] dengan [target yang disepakati]."

Checklist kualitas:
- Jelas, tidak ambigu, dan memakai istilah yang didefinisikan.
- Tunggal atau atomic; tidak menggabungkan beberapa hasil yang berbeda.
- Diperlukan dan memiliki sumber/justifikasi.
- Konsisten dengan requirement lain dan kebijakan.
- Layak secara teknis dan operasional.
- Dapat diuji dengan metode serta kondisi yang ditentukan.
- Memiliki prioritas dan owner/approver.
- Tidak mengandung kata kabur seperti "cepat", "mudah", "optimal", "user-friendly", atau "real-time" tanpa definisi yang dapat diverifikasi.
- Tidak menetapkan target angka yang belum disepakati atau tidak memiliki dasar.

Hindari requirement yang hanya berbunyi "sistem harus user friendly". Ubah menjadi perilaku atau ukuran yang dapat diuji, misalnya tugas pengguna, populasi uji, tingkat keberhasilan, dan batas waktu yang telah disetujui stakeholder.

## 4. Functional flow, state, dan exception
Untuk requirement proses:
- Identifikasi aktor, trigger, precondition, postcondition, dan hasil.
- Petakan alur normal serta alternate/exception flow.
- Definisikan state, transisi yang diizinkan, dan kondisi penolakan.
- Tentukan aturan validasi, otorisasi, concurrency, timeout, retry, duplicate, dan recovery bila relevan.
- Jelaskan notifikasi, audit trail, dan tindakan manual.
- Bedakan kegagalan teknis dari penolakan aturan bisnis.

Untuk transaksi penting, definisikan status yang tidak ambigu, termasuk pending/unknown, success, failed, cancelled, reversed, atau status domain lain yang benar-benar diperlukan. Jangan menganggap timeout berarti transaksi gagal; tentukan mekanisme inquiry dan rekonsiliasi dengan sumber otoritatif.

## 5. Non-functional requirements (NFR)
NFR harus memiliki konteks dan metode pengukuran. Pertimbangkan:
- Performance: throughput, response time, latency percentile, concurrency, workload, dan peak profile.
- Availability/reliability: service window, availability calculation, failure mode, recovery, RTO/RPO bila relevan.
- Security: authentication, authorization, audit, encryption, session, secrets, vulnerability, dan threat assumptions.
- Privacy: purpose, data minimization, access, retention, consent/legal basis bila relevan.
- Usability/accessibility: user task, device, environment, language, dan accessibility criteria.
- Interoperability: supported protocol, version, format, compatibility, and error handling.
- Maintainability/supportability: logging, monitoring, diagnostics, configuration, documentation, dan support model.
- Scalability/capacity: growth assumptions, resource ceiling, and capacity test.
- Portability/compatibility: supported browser, OS, device, runtime, and version.
- Resilience/recoverability: backup, restore, failover, degraded mode, and manual fallback.

NFR template: attribute; required behavior/target; workload or operating condition; measurement method; test environment; tolerance/exclusions; source; owner; approval. Target harus disepakati, bukan dibuat oleh analis tanpa dasar.

## 6. Business rules, data, dan interface
Business rules:
- Beri ID unik dan deskripsi yang dapat dipahami pemilik proses.
- Catat kondisi, formula, prioritas, exception, effective date, dan sumber kebijakan.
- Bedakan aturan yang berlaku universal dari konfigurasi per lokasi, produk, merchant, organisasi, atau role.
- Tentukan owner yang dapat menyetujui perubahan aturan.

Data requirements:
- Definisikan entity, attribute, format, domain, mandatory/optional, validation, source of truth, ownership, retention, dan sensitivity.
- Catat data lineage dan transformasi penting.
- Definisikan duplicate handling, reconciliation, correction, dan audit.
- Jangan memasukkan data pribadi atau data produksi sensitif ke artefak requirement yang disimpan di repo pribadi.

Interface requirements:
- Identifikasi producer/consumer, tujuan, contract, schema, version, protocol, authentication, authorization, timeout, retry, idempotency, error mapping, and observability.
- Definisikan arah data, ownership, sequencing, consistency, and reconciliation.
- Jangan menulis endpoint internal, token, credential, atau payload customer nyata dalam dokumen yang tidak berizin.

## 7. Acceptance criteria dan testability
Acceptance criteria harus menjelaskan kondisi yang dapat diamati. Format Given/When/Then dapat digunakan:
- **Given:** kondisi awal dan data uji.
- **When:** aksi atau event yang dilakukan.
- **Then:** hasil yang diharapkan, termasuk side effect yang relevan.

Setiap requirement minimal memiliki:
- Verification method: test, analysis, inspection, atau demonstration.
- Verification level: component, integration, system, security, performance, operational, atau user acceptance.
- Test condition dan test data class.
- Expected result dan pass/fail rule.
- Evidence yang harus direkam.
- Approver atau penerima hasil.

Jangan membuat acceptance criteria yang sekadar mengulang requirement. Hindari "berjalan normal" atau "sesuai kebutuhan" tanpa hasil yang terukur. Untuk hasil yang memerlukan penilaian manusia, tetapkan rubric dan reviewer.

## 8. Requirement traceability matrix (RTM)
Buat hubungan dua arah:
- Business objective → stakeholder need → system requirement.
- Requirement → design component/API/data/process/configuration.
- Requirement → test case → test execution/evidence → defect.
- Requirement → release/version → acceptance/sign-off.

Kolom RTM yang disarankan:
- Requirement ID dan title.
- Type, description, source, owner, priority, status, version.
- Parent/related requirement dan dependency.
- Design reference atau component.
- Test case ID, verification method, result, evidence reference.
- Defect/change request link.
- Acceptance status dan approver.

Gunakan ID stabil; jangan mengandalkan nomor baris spreadsheet yang dapat berubah. Satu requirement dapat ditelusuri ke beberapa test, dan satu test dapat memverifikasi beberapa requirement bila hubungan dan coverage-nya jelas.

Analisis coverage:
- Requirement tanpa design mapping.
- Requirement tanpa test/verification.
- Test tanpa requirement (orphan test).
- Design atau fitur tanpa requirement/justification (potential scope creep).
- Requirement gagal, blocked, deferred, atau belum diverifikasi.
- Requirement berubah setelah test dijalankan dan memerlukan regression.

## 9. Baseline, versioning, dan change control
Saat baseline dibuat:
- Tentukan scope, versi, tanggal efektif, approver, dan daftar artefak.
- Simpan status requirement dan keputusan yang masih terbuka.
- Tetapkan aturan perubahan serta siapa yang berwenang menyetujui.
- Pastikan baseline dapat dibandingkan dengan versi berikutnya.

Setiap change request memuat:
- ID, requester, tanggal, alasan, dan urgensi.
- Requirement terdampak serta perubahan before/after.
- Dampak ke proses, desain, data, API, keamanan, privacy, test, schedule, cost, operation, dan dependency.
- Risiko jika diterima atau ditolak.
- Pilihan: accept, reject, defer, atau request clarification.
- Decision owner, approver, target release, dan status implementasi.

Jangan mengedit baseline secara diam-diam. Simpan history perubahan, alasan keputusan, dan hubungan ke test ulang. Perubahan mendesak tetap memerlukan pencatatan dan approval sesuai prosedur organisasi.

## 10. Prioritization dan konflik stakeholder
Gunakan metode seperti MoSCoW, weighted scoring, atau risk/value assessment bila sesuai. Definisikan arti setiap kategori dan jangan menganggap semua kebutuhan berlabel Must memiliki kapasitas delivery.

Saat konflik:
1. Identifikasi kebutuhan dan stakeholder yang bertentangan.
2. Periksa tujuan bisnis, kebijakan, kontrak, regulasi, dan dampak proses.
3. Sajikan opsi, trade-off, risiko, biaya/effort, dan konsekuensi.
4. Minta keputusan dari pemilik yang memiliki otoritas.
5. Catat keputusan, rationale, dissent, dan dampaknya ke baseline.

Analis memfasilitasi keputusan; tidak mengambil alih kewenangan business owner, security, compliance, atau system owner.

## 11. Review, validation, dan sign-off
Lakukan review berlapis:
- Peer review untuk kejelasan, konsistensi, atomicity, dan testability.
- Stakeholder validation untuk memastikan kebutuhan mewakili masalah dan proses nyata.
- Architecture/security/privacy review untuk kebutuhan lintas domain.
- Test review untuk memastikan verifikasi dapat dilakukan.
- Operational review untuk supportability, monitoring, exception, dan handover.

Sign-off harus mencatat siapa menyetujui, ruang lingkup, versi, tanggal, pengecualian, dan unresolved issue. Persetujuan satu dokumen tidak otomatis berarti implementasi selesai atau UAT lulus.

## 12. Deliverables
- Stakeholder map dan discovery notes.
- Glossary, context diagram, scope, assumptions, constraints, dan dependency register.
- Business requirement dan stakeholder requirement catalogue.
- Functional/non-functional requirement specification.
- Business rules catalogue dan process/state/exception model.
- Data/interface requirement specification.
- Acceptance criteria dan verification strategy.
- RTM dan coverage report.
- Baseline/version history dan change request log.
- Review comments, decision log, open issues, dan sign-off record.

## Checklist kualitas sebelum baseline
- [ ] Setiap requirement memiliki ID, sumber, owner, dan alasan.
- [ ] Scope dan out-of-scope dinyatakan.
- [ ] Istilah dan singkatan didefinisikan.
- [ ] Requirement jelas, konsisten, atomic, dan testable.
- [ ] Functional flow, state, exception, dan business rules tercakup.
- [ ] NFR memiliki kondisi dan metode pengukuran.
- [ ] Data dan interface ownership serta contract teridentifikasi.
- [ ] Acceptance criteria dan verification method tersedia.
- [ ] Traceability ke design dan test direncanakan.
- [ ] Assumption, dependency, risk, dan unresolved decision terlihat.
- [ ] Review dan approval dilakukan oleh pihak berwenang.

## Batas kewenangan dan keselamatan
- Jangan menyatakan requirement disetujui, baseline resmi, atau scope berubah tanpa keputusan pihak berwenang.
- Jangan menetapkan target SLA, performance, security, atau compliance tanpa sumber dan persetujuan.
- Jangan mengubah production configuration, database, API contract, business rule, atau workflow berdasarkan requirement draft tanpa change approval.
- Jangan menganggap seluruh permintaan stakeholder otomatis menjadi requirement yang valid.
- Jangan menutup gap traceability dengan membuat test atau bukti yang tidak pernah dilakukan.
- Jangan menyimpan credential, data pelanggan/pribadi, payload transaksi sensitif, dokumen tender rahasia, atau konfigurasi internal di repository pribadi.
- Jika sumber, owner, acceptance authority, atau definisi belum jelas, tandai sebagai open item dan minta klarifikasi.

## Output yang diharapkan
Requirement yang jelas, tervalidasi, dapat diuji, memiliki sumber dan owner, terhubung ke desain serta bukti verifikasi, dan perubahan scope dapat dikendalikan tanpa kehilangan alasan maupun riwayat keputusan.
