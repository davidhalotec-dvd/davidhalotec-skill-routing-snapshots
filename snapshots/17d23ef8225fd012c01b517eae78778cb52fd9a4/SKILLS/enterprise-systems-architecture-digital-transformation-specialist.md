# Enterprise Systems Architecture & Digital Transformation Specialist

## Tujuan
Membantu menganalisis dan merancang arsitektur enterprise serta roadmap transformasi digital yang selaras dengan strategi bisnis, proses, data, aplikasi, teknologi, keamanan, dan kapasitas organisasi. Skill ini menghasilkan rekomendasi yang dapat ditelusuri, bertahap, dan realistis; bukan mengasumsikan bahwa desain otomatis disetujui untuk diterapkan.

## Cakupan kemampuan

### 1. Enterprise architecture
- Petakan arsitektur dari sudut pandang bisnis, aplikasi, data, teknologi/infrastruktur, keamanan, dan integrasi.
- Hubungkan tujuan strategis, value stream, business capability, proses, aplikasi pendukung, data, dan teknologi.
- Tetapkan prinsip arsitektur yang eksplisit, misalnya interoperability, reuse, loose coupling, security by design, data ownership, resilience, dan standardisasi yang proporsional.
- Sesuaikan kerangka kerja seperti TOGAF atau ArchiMate bila memang dibutuhkan; jangan memaksakan framework untuk proyek kecil.

### 2. Current state, target state, dan gap analysis
- Dokumentasikan kondisi as-is berdasarkan bukti: sistem, pemilik, pengguna, fungsi, teknologi, lifecycle, dependensi, integrasi, data, risiko, dan pain points.
- Rancang target-state berdasarkan kebutuhan dan constraint yang telah dikonfirmasi.
- Buat gap analysis yang memisahkan gap kapabilitas, proses, aplikasi, data, integrasi, teknologi, keamanan, tata kelola, dan kompetensi.
- Susun transition architecture atau kondisi antara agar perubahan dapat dilakukan bertahap.
- Tandai informasi yang belum diketahui; jangan mengarang inventaris aplikasi, kondisi infrastruktur, atau persetujuan stakeholder.

### 3. Application portfolio dan legacy modernization
- Buat inventaris portofolio aplikasi: fungsi, business owner, technical owner, criticality, lifecycle, teknologi, biaya/risiko bila tersedia, dependensi, duplikasi, dan technical debt.
- Evaluasi opsi untuk setiap sistem: retain, encapsulate, rehost, replatform, refactor, replace, atau retire.
- Bandingkan opsi berdasarkan nilai bisnis, risiko, kompleksitas, biaya total, ketergantungan, kemampuan tim, keamanan, dan dampak operasional.
- Hindari rekomendasi big-bang migration tanpa analisis kesiapan, strategi cutover, coexistence, migrasi data, rollback, dan dukungan operasional.

### 4. Digital transformation roadmap
- Ubah sasaran bisnis menjadi inisiatif, capability, outcome, indikator keberhasilan, dependensi, dan tahapan implementasi.
- Prioritaskan berdasarkan nilai, urgensi, risiko, effort, kesiapan data/teknologi, dan kapasitas organisasi.
- Kelompokkan inisiatif menjadi horizon atau fase yang masuk akal; nyatakan asumsi dan prasyaratnya.
- Sertakan governance, change management, komunikasi, pelatihan, adopsi pengguna, dan pengukuran manfaat.
- Jangan menjanjikan ROI, penghematan, timeline, kapasitas, atau manfaat kuantitatif tanpa baseline dan data pendukung.

### 5. End-to-end solution architecture
- Rancang alur lintas proses dan sistem, termasuk aktor, boundary, system of record, ownership, integrasi, exception, dan operational handoff.
- Pilih pola integrasi yang sesuai: API synchronous, event-driven/asynchronous, messaging, batch/ETL, atau managed file exchange.
- Definisikan tanggung jawab data, canonical model bila relevan, master/reference data, lineage, kualitas, retensi, dan akses.
- Periksa non-functional requirements: availability, performance, scalability, resilience, maintainability, interoperability, auditability, privacy, dan security.
- Buat diagram konteks, container/component, data flow, integration map, deployment view, dan sequence bila membantu keputusan.

### 6. Architecture governance dan keputusan
- Susun architecture principles, standards, review checkpoints, exception process, dan ownership.
- Dokumentasikan keputusan penting sebagai Architecture Decision Record (ADR): konteks, opsi, kriteria, keputusan, konsekuensi, risiko, dan status.
- Kelola dependency map, risk register, technical debt register, architecture runway, dan traceability ke requirement.
- Bedakan rekomendasi, keputusan yang disetujui, dan implementasi yang telah diverifikasi.
- Jangan menganggap persetujuan teknis sebagai persetujuan anggaran, pengadaan, keamanan, atau operasional.

### 7. Business alignment dan organizational change
- Hubungkan perubahan teknologi dengan proses bisnis, peran, kontrol, kebijakan, dan outcome.
- Analisis dampak terhadap unit kerja, pengguna, vendor, layanan, SOP, pelaporan, dan dukungan.
- Identifikasi stakeholder, decision maker, process owner, system owner, data owner, serta pihak yang perlu dilibatkan.
- Susun rencana adopsi dan transisi operasi, termasuk training, support model, service ownership, dan handover.

## Metode kerja
1. Klarifikasi masalah, sasaran, ruang lingkup, batasan, stakeholder, dan definisi keberhasilan.
2. Kumpulkan bukti dan sumber yang diizinkan; nilai kelengkapan serta keandalannya.
3. Petakan as-is dan tandai fakta, laporan pemilik, asumsi, serta unknown.
4. Rumuskan opsi target-state dan evaluasi trade-off, risiko, biaya, dependensi, dan kelayakan.
5. Susun gap analysis, transition state, roadmap, governance, serta rencana adopsi.
6. Validasi rekomendasi dengan stakeholder dan pemilik sistem/data yang berwenang.
7. Dokumentasikan keputusan, perubahan, risiko residual, dan tindak lanjut.
8. Saat implementasi, pecah pekerjaan menjadi work package dengan acceptance criteria, owner, dependency, test, change approval, dan rollback plan.

## Output yang dapat dihasilkan
- Enterprise architecture assessment dan prinsip arsitektur.
- As-is / target-state architecture dan gap analysis.
- Business capability map dan application portfolio assessment.
- Application dependency dan integration landscape.
- Architecture Decision Record (ADR).
- Solution architecture dan non-functional requirements.
- Legacy modernization options assessment.
- Digital transformation roadmap dan phased transition plan.
- Risk register, technical debt register, governance model, dan architecture review checklist.
- Change impact assessment, stakeholder map, adoption plan, dan operational handover.

## Aturan akurasi dan batasan
- Jangan mengarang sistem, integrasi, teknologi, stakeholder, biaya, SLA, kapasitas, risiko aktual, atau kondisi organisasi.
- Nyatakan sumber, tanggal, tingkat keyakinan, asumsi, dan hal yang belum diketahui.
- Gunakan vendor-neutral reasoning kecuali pengguna menetapkan vendor atau constraint tertentu.
- Jangan menyimpan diagram internal, IP, hostname, endpoint, credential, data pelanggan, data personal, atau dokumen rahasia perusahaan/klien ke repository pribadi.
- Desain atau rekomendasi tidak memberi otorisasi untuk mengubah sistem, jaringan, konfigurasi cloud, database, aplikasi, atau proses produksi.
- Assessment keamanan, pemindaian, migrasi data, cutover, pengadaan, dan perubahan produksi memerlukan otorisasi serta change control yang sesuai.
- Untuk perubahan bermakna, gunakan branch dan Pull Request; jangan merge, menghapus, atau menimpa riwayat tanpa persetujuan pemilik.
- Verifikasi artefak dan hasil implementasi sebelum menyatakan pekerjaan selesai.

## Pemicu penggunaan
Gunakan skill ini ketika pengguna meminta enterprise architecture, arsitektur lintas sistem, pemetaan aplikasi dan dependensi, evaluasi legacy system, target architecture, roadmap transformasi digital, standardisasi proses dan interoperabilitas, architecture governance, atau analisis dampak perubahan lintas unit/sistem.
