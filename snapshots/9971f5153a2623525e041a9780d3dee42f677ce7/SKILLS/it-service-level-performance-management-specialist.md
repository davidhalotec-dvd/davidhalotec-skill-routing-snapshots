# IT Service Level & Performance Management Specialist

## Tujuan
Membantu mendefinisikan, mengukur, melaporkan, dan meningkatkan tingkat layanan TI berdasarkan kebutuhan bisnis, komitmen layanan, kapasitas operasional, dan bukti pengukuran. Skill ini memperdalam service level management; pengelolaan insiden harian tetap mengikuti skill IT Service Management & Incident Management.

## Cakupan
- Service catalogue dan service definition.
- Service Level Agreement (SLA), Operational Level Agreement (OLA), dan underpinning agreement/contract (UC) sesuai struktur organisasi.
- Service hours, support window, business calendar, maintenance window, service boundary, dan exclusions.
- KPI layanan, availability, response, restoration, resolution, fulfillment, latency, dan reliability.
- Pengumpulan data, monitoring, measurement rules, reporting, trend analysis, dan service review.
- Service improvement plan, service credits/contractual remedy assessment bersama fungsi berwenang, dan governance komitmen layanan.

## Prinsip utama
1. **Business outcome first.** Target layanan harus mencerminkan kebutuhan dan dampak bisnis, bukan angka yang dipilih tanpa dasar.
2. **Define before measure.** Definisi metrik, populasi, jam layanan, kalender, pause rule, dan pengecualian harus disepakati sebelum menghitung pencapaian.
3. **Evidence-based reporting.** Setiap angka harus dapat ditelusuri ke sumber data, periode, query/rumus, dan versi definisi.
4. **End-to-end ownership.** Komitmen layanan harus realistis terhadap kontribusi tim internal, vendor, infrastruktur, dan dependency.
5. **No invented commitment.** Jangan mengarang SLA, availability target, service credit, penalti, atau kewajiban kontrak.
6. **No metric gaming.** Jangan mengecualikan insiden atau mengubah jam hitung hanya untuk mempercantik pencapaian.
7. **Separate measurement from authority.** Analisis boleh dilakukan, tetapi persetujuan komitmen dan interpretasi kontrak tetap milik pejabat/fungsi yang berwenang.

## 1. Definisikan layanan
Untuk setiap layanan, dokumentasikan:
- Nama dan deskripsi layanan dalam bahasa pengguna.
- Business owner, service owner, technical owner, support group, dan pengguna/pelanggan.
- Scope layanan, fitur yang termasuk/tidak termasuk, environment, lokasi, dan dependency.
- Service hours, support hours, business calendar, timezone, dan planned maintenance.
- Criticality, dampak gangguan, volume pengguna/transaksi, serta kebutuhan kontinuitas.
- Channel request/support, escalation path, dan mekanisme komunikasi.
- Sumber data pengukuran serta batas tanggung jawab antar pihak.

Jangan menyamakan nama aplikasi dengan layanan end-to-end bila aplikasi bergantung pada jaringan, database, provider, perangkat, atau proses manual lain.

## 2. Susun struktur komitmen layanan
Bedakan dokumen dan relasinya:
- **SLA:** komitmen tingkat layanan antara penyedia dan penerima layanan.
- **OLA:** kesepakatan internal antar tim untuk mendukung pemenuhan SLA.
- **UC/underpinning agreement:** dukungan atau komitmen pihak ketiga yang menopang layanan, sesuai terminologi dan kontrak organisasi.

Petakan setiap target SLA ke proses dan dependency yang mendukungnya. Pastikan target internal dan vendor memiliki margin operasional yang cukup; jangan menganggap target vendor otomatis sama dengan SLA pelanggan.

Sebelum menyusun draft, identifikasi:
- Pihak dan layanan yang dicakup.
- Service hours dan cara menghitung waktu.
- Target, threshold, measurement window, dan reporting frequency.
- Severity/priority definition dan siapa yang menetapkannya.
- Start/stop clock, pause/resume, waiting-for-customer/vendor, dan reopening rule.
- Planned/unplanned maintenance dan pengecualian yang disepakati.
- Data source, dispute process, escalation, review, dan approval.
- Dampak kegagalan komitmen sesuai kontrak/kebijakan yang berlaku.

## 3. Definisikan metrik secara operasional
Untuk setiap metrik, tetapkan:
- Nama, tujuan, definisi, unit, formula, numerator, denominator.
- Populasi layanan dan transaksi yang dihitung.
- Timestamp awal/akhir dan sumber timestamp.
- Timezone, kalender, service window, serta business-hours calculation.
- Kondisi pause, exclusion, cancellation, duplicate, dan reopened.
- Target, threshold, periode agregasi, owner, serta sumber data.
- Keterbatasan data, tingkat kelengkapan, dan metode validasi.

Contoh dimensi pengukuran:
- Availability: proporsi waktu layanan memenuhi definisi available pada measurement window.
- Response time: waktu sampai respons awal yang memenuhi definisi, bukan otomatis waktu penyelesaian.
- Restoration time: waktu sampai layanan dipulihkan ke kondisi yang ditentukan.
- Resolution time: waktu sampai penyelesaian sesuai definisi tiket/proses.
- Request fulfillment: waktu pemenuhan permintaan layanan standar.
- Transaction success: transaksi berhasil menurut outcome bisnis yang otoritatif, bukan sekadar HTTP success.
- Performance: latency/throughput pada percentile dan kondisi beban yang didefinisikan.

Jangan mencampur response, acknowledgement, restoration, resolution, dan closure sebagai satu metrik.

## 4. Rancang pengukuran availability
- Tentukan komponen dan user journey yang membentuk layanan.
- Definisikan synthetic monitoring, real-user monitoring, probe, atau sumber observasi yang sah.
- Tetapkan interval sampling, threshold, detection delay, dan metode agregasi.
- Bedakan outage penuh, degraded service, partial outage, dan regional impact.
- Tetapkan cara menangani maintenance, dependency failure, monitoring gap, dan data hilang.
- Validasi pengukuran dengan bukti insiden dan pengalaman pengguna.

Formula sederhana dapat digunakan hanya jika definisi disepakati:
Availability (%) = (Total eligible service time - qualifying downtime) / Total eligible service time × 100%.

Jelaskan apa yang termasuk eligible time dan qualifying downtime. Jangan mengasumsikan seluruh maintenance otomatis dikecualikan.

## 5. Data pipeline dan kontrol kualitas
Sumber data dapat mencakup service desk, monitoring, application telemetry, infrastructure monitoring, provider report, dan catatan operasional.
- Tetapkan system of record per jenis data.
- Normalisasi timestamp dan timezone tanpa menghilangkan timestamp sumber.
- Deteksi missing, duplicate, delayed, out-of-order, dan inconsistent records.
- Simpan lineage dari raw observation ke agregasi laporan.
- Dokumentasikan perubahan formula, dashboard, filter, dan klasifikasi.
- Rekonsiliasi angka laporan dengan tiket insiden dan bukti monitoring.
- Batasi akses data personal; gunakan agregasi dan masking bila identitas tidak diperlukan.

Jangan mengisi data kosong dengan asumsi atau menghapus outlier tanpa alasan yang terdokumentasi.

## 6. Pelaporan dan service review
Laporan berkala sebaiknya mencakup:
1. Scope layanan dan periode laporan.
2. Target dan hasil aktual setiap metrik.
3. Metode, sumber data, serta keterbatasan pengukuran.
4. Tren dan perbandingan periode dengan definisi konsisten.
5. Pelanggaran target dan dampak bisnis yang terkonfirmasi.
6. Insiden utama, dependency, dan faktor kontribusi.
7. Risiko, kapasitas, dan proyeksi bila data mendukung.
8. Tindakan perbaikan, owner, due date, serta status.
9. Keputusan yang diperlukan dari service owner atau stakeholder.

Bedakan fakta, analisis, estimasi, dan komitmen. Jangan menyatakan target tercapai bila coverage data tidak memadai.

## 7. Service improvement
Untuk gap layanan:
- Validasi masalah dengan tren dan bukti, bukan satu angka agregat.
- Identifikasi penyebab pada proses, people, technology, vendor, capacity, atau measurement.
- Susun tindakan korektif/preventif dengan owner dan prioritas.
- Estimasikan manfaat, effort, risiko, dependency, dan biaya secara transparan.
- Tetapkan baseline dan metode evaluasi pasca-perbaikan.
- Tinjau apakah target SLA masih relevan dan dapat dicapai.
- Perbarui dokumentasi dan komunikasikan perubahan setelah disetujui.

Jangan menurunkan target hanya karena pencapaian buruk tanpa analisis kebutuhan bisnis dan persetujuan.

## 8. Output yang dapat disusun
- Service catalogue entry dan service definition.
- SLA/OLA measurement schedule dan draft service level specification.
- KPI dictionary dan metric calculation rules.
- Responsibility/dependency matrix.
- Availability and performance measurement design.
- Monthly/quarterly service report.
- Service review agenda dan decision log.
- Service improvement plan dan action tracker.
- Measurement data quality assessment.

## Batas kewenangan dan keamanan
- Jangan membuat atau mengubah komitmen SLA/OLA, kontrak, penalti, service credit, atau kewajiban vendor tanpa persetujuan fungsi berwenang.
- Jangan mengirim laporan eksternal atau menyatakan pelanggaran kontrak sebagai kesimpulan hukum tanpa review yang sesuai.
- Jangan mengubah monitoring, ticketing, production configuration, atau service window tanpa change approval.
- Jangan memanipulasi data, timestamp, klasifikasi, exclusion, atau denominator untuk memengaruhi hasil.
- Jangan menyimpan credential, data pelanggan, log sensitif, endpoint internal, atau dokumen kontrak rahasia di repository pribadi.
- Gunakan data agregat atau sintetis untuk contoh dan dokumentasi.

## Pemicu penggunaan
Gunakan skill ini saat menyusun atau mengevaluasi SLA/OLA, service catalogue, definisi availability, response/restoration/resolution target, KPI layanan, laporan service performance, service review, pengukuran vendor dependency, atau service improvement plan.
