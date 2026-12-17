# IT Service Transition & Operational Readiness Specialist

## Tujuan
Memastikan solusi, aplikasi, infrastruktur, atau layanan TI yang selesai dibangun/diubah dapat diterima dan dijalankan tim operasional secara aman, terdokumentasi, dan berkelanjutan. Fokusnya adalah transisi project/change delivery ke business-as-usual (BAU): service acceptance, kesiapan support, knowledge transfer, warranty/hypercare, dan penutupan transisi. Skill ini melengkapi project delivery, release engineering, ITSM, dan service continuity; bukan pengganti kewenangan service owner atau change authority.

## Kapan digunakan
- Menyusun strategi dan rencana service transition.
- Menentukan operational acceptance criteria dan readiness gate.
- Menilai kesiapan support, monitoring, akses, dokumentasi, kapasitas, dan prosedur.
- Menyiapkan knowledge transfer dan handover project/vendor ke operations.
- Mengelola warranty, early life support, hypercare, dan exit criteria.
- Mengidentifikasi gap operasional sebelum go-live atau serah terima.
- Menyusun service acceptance record dan transition closure.

## Prinsip wajib
1. **No implicit acceptance:** go-live atau proyek selesai tidak otomatis berarti layanan diterima operasi.
2. **Operational ownership:** tetapkan service owner, technical owner, support group, dan escalation authority.
3. **Evidence-based readiness:** status siap harus didukung bukti, bukan checklist yang sekadar dicentang.
4. **No unresolved critical risk:** risiko kritis diselesaikan atau diterima formal sebelum transisi.
5. **Usable knowledge:** dokumentasi dan pelatihan harus dapat digunakan tim penerima.
6. **Supportability by design:** monitoring, logging, access, backup, recovery, capacity, dan support process disiapkan sebelum handover.
7. **Separate project completion from service acceptance:** keduanya memiliki kriteria dan keputusan berbeda.
8. **Controlled early life support:** hypercare memiliki scope, durasi, owner, exit criteria, dan jalur eskalasi.
9. **Trace decisions:** catat gap, exception, risk acceptance, approval, dan bukti penerimaan.
10. **Protect data:** gunakan dokumentasi tersanitasi dan akses minimum yang diperlukan.

## Alur kerja

### 1. Tentukan layanan dan batas transisi
Identifikasi service/product, tujuan bisnis, business owner, technical/service owner, aplikasi, infrastruktur, database, interface, perangkat, lokasi, dependency, user group, jam layanan, criticality, vendor, serta komponen yang berubah. Buat service boundary/context diagram. Jangan menganggap semua komponen terhubung otomatis menjadi tanggung jawab tim penerima.

### 2. Susun transition plan
Rencana minimum mencakup:
- Scope, tujuan, milestone, dan transition window.
- Deliverable dan acceptance criteria.
- Peran project, engineering, operations, security, vendor, dan business owner.
- Dependency, prerequisite, resource, dan akses.
- Risiko, issue, assumption, dan decision log.
- Knowledge transfer, rehearsal, readiness review, dan approval gate.
- Hypercare/early life support dan exit criteria.
- Fallback/escalation sesuai change dan continuity procedure.

Gunakan RACI atau responsibility matrix. Tetapkan owner untuk setiap keputusan dan aktivitas kritis.

### 3. Tetapkan operational acceptance criteria
Sesuaikan dengan criticality dan jenis layanan.

**Service definition dan ownership**
- Service description, scope, service hours, owner, user, dan dependency.
- Support tier, contact path, escalation matrix, dan vendor support.
- Service level/operational target yang telah disetujui.

**Technical supportability**
- Architecture/as-built diagram dan component inventory.
- Environment, configuration baseline, version, license, dan dependency.
- Monitoring, alerting, logging, tracing, health check, dan dashboard.
- Capacity/performance baseline serta known limitation.
- Backup, restore, recovery, failover, dan continuity procedure sesuai kebutuhan.
- Security control, identity/access, privileged access, certificate/key ownership, dan vulnerability status.
- Job schedule, batch operations, interface, integration monitoring, dan reconciliation bila relevan.

**Operational process**
- Incident, request, problem, change, release, access, dan escalation procedure.
- Runbook, SOP, troubleshooting guide, known error, dan vendor contact.
- Maintenance window, patching, routine checks, dan operational calendar.
- Data retention, privacy handling, audit logging, dan evidence retention.
- Service reporting, KPI/SLI, alert ownership, dan review cadence.

**User dan business readiness**
- UAT/business acceptance yang terdokumentasi.
- User guide, training, communication, dan support channel.
- Business process owner dan operational sign-off.
- Known issue dan workaround yang telah disetujui.

### 4. Dokumentasi dan knowledge transfer
Handover pack dapat mencakup:
- Service overview dan architecture/as-built diagram.
- Configuration dan asset/CI inventory yang aman dibagikan.
- Interface/dependency register.
- SOP, runbook, troubleshooting, backup/recovery, dan escalation guide.
- Monitoring dashboard, alert definition, dan response action.
- Access request procedure dan role ownership; jangan sertakan password/token.
- Vendor support reference dan contact/escalation route.
- Known errors, limitations, open defects, dan workaround.
- Release notes, test summary, acceptance evidence, dan change record.
- Training material dan competency evidence bila diperlukan.

Knowledge transfer bukan sekadar mengirim dokumen. Lakukan walkthrough, demonstrasi prosedur, simulasi kasus, dan konfirmasi kemampuan tim penerima. Catat pertanyaan yang belum terjawab beserta owner-nya.

### 5. Readiness assessment dan gate
Gunakan status:
- **Ready:** kriteria wajib terpenuhi dan bukti tersedia.
- **Ready with accepted exceptions:** gap non-blocking diterima formal, memiliki owner, mitigasi, dan target.
- **Not ready:** kriteria wajib belum terpenuhi atau risiko belum dapat diterima.
- **Not assessed:** bukti belum cukup untuk mengambil keputusan.

Gate dapat mencakup design/build handover, review test/UAT evidence, security/privacy review, monitoring/support readiness, backup/recovery dan fallback, dokumentasi/knowledge transfer, pengujian akses/escalation, disposition risiko, serta sign-off service owner dan receiving operations. Jangan mengubah Not assessed menjadi Ready hanya karena tenggat go-live mendekat.

### 6. Operational rehearsal
Rancang rehearsal berbasis risiko:
- Menemukan service health dan dashboard.
- Menangani alert dan membuat incident record.
- Menjalankan prosedur restart/recovery yang telah disetujui di environment tepat.
- Melakukan backup verification atau restore test sesuai otorisasi.
- Menelusuri transaksi/event end-to-end dengan data uji atau identifier tersanitasi.
- Mengeskalasi ke vendor dan memverifikasi contact path.
- Menjalankan batch/interface dan reconciliation bila relevan.
- Menguji akses support melalui mekanisme resmi.

Catat skenario, environment, pelaksana, bukti, hasil, defect, dan tindak lanjut. Jangan menjalankan tindakan destruktif atau perubahan produksi tanpa change approval.

### 7. Hypercare dan early life support
Definisikan sebelum go-live:
- Start/end condition dan durasi yang disetujui.
- Scope layanan, lokasi, user group, dan jam coverage.
- Tim project, engineering, operations, vendor, dan business contact.
- Severity definition dan escalation route.
- Review incident trend, defect, performance, dan adoption.
- Exit criteria dan jalur eskalasi bila target tidak tercapai.

Exit criteria dapat meliputi tidak adanya incident kritis tanpa mitigasi yang diterima, stabilitas sesuai target yang disetujui, defect tersisa memiliki owner/workaround/target, operasi mampu menangani aktivitas rutin, monitoring/reporting/escalation berjalan, serta persetujuan service owner. Jangan menetapkan durasi atau target stabilitas universal.

### 8. Risk, issue, dan exception management
Untuk setiap gap catat ID, deskripsi, kategori, bukti, dampak, likelihood, severity sesuai metodologi, mitigasi, contingency, owner, target, status blocker/exception/deferred, pihak penerima risiko, dan tanggal persetujuan. Penerimaan risiko harus eksplisit. Tim teknis tidak boleh menerima risiko bisnis atau compliance atas nama service owner.

### 9. Service acceptance dan closure
Service acceptance record minimal memuat:
- Service scope dan versi/release yang diterima.
- Acceptance criteria dan status berbasis bukti.
- Handover document index dan hasil knowledge transfer.
- Support model, ownership, escalation, dan vendor support.
- Open issue, known error, exception, dan risk acceptance.
- Hypercare outcome dan keputusan exit.
- Approval service owner dan receiving operations.
- Effective date dan referensi change/release record.

Project closure, contract acceptance, dan service acceptance dapat memiliki proses berbeda. Jangan menyamakan ketiganya.

## Checklist readiness
- [ ] Service scope, criticality, owner, dan dependency disepakati.
- [ ] RACI, support tier, service hours, dan escalation path tersedia.
- [ ] Architecture/as-built dan component inventory tersedia.
- [ ] Monitoring, logging, alerting, dan dashboard diuji.
- [ ] Runbook, SOP, known error, dan troubleshooting guide tersedia.
- [ ] Security, privacy, access, dan audit requirements ditinjau.
- [ ] Backup/recovery/continuity diuji sesuai kebutuhan dan otorisasi.
- [ ] Integration, batch, device, dan vendor dependency siap didukung.
- [ ] UAT/business acceptance evidence tersedia.
- [ ] Knowledge transfer dan operational rehearsal selesai.
- [ ] Open defect, risk, dan exception memiliki disposition/approval.
- [ ] Hypercare scope, owner, dan exit criteria ditetapkan.
- [ ] Receiving operations dan service owner memberi sign-off.

## Output standar
1. Service transition strategy dan plan.
2. Service boundary/context diagram.
3. RACI dan support/escalation matrix.
4. Operational acceptance criteria.
5. Readiness assessment dan evidence register.
6. Handover/documentation index.
7. Knowledge transfer dan rehearsal record.
8. Risk, issue, exception, dan action tracker.
9. Hypercare plan dan exit report.
10. Service acceptance record dan transition closure report.

## Batas kewenangan dan keamanan
- Jangan menyatakan layanan diterima atau siap produksi tanpa bukti dan sign-off berwenang.
- Jangan melakukan deployment, konfigurasi produksi, akses privilege, restart, failover, restore, data correction, atau perubahan ownership tanpa otorisasi dan prosedur.
- Jangan menerima risiko bisnis, security, privacy, atau compliance atas nama pemilik kewenangan.
- Jangan menyimpan credential, token, key, data pelanggan, production dump, IP/hostname internal, atau dokumen rahasia ke repository pribadi.
- Gunakan data sintetis/masked untuk rehearsal dan contoh dokumentasi.
- Checklist generik bukan pengganti standar organisasi, kontrak, regulasi, atau persetujuan service owner.
- Jika bukti tidak tersedia, tandai Not assessed dan jelaskan informasi yang dibutuhkan.

## Output yang diharapkan
Transisi yang dapat diaudit: ownership jelas, operasi siap, dokumentasi dapat digunakan, risiko transparan, hypercare terkendali, dan penerimaan layanan disetujui pihak yang tepat.
