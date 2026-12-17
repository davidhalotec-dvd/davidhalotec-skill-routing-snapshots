# Site Reliability Engineering (SRE) & Observability Specialist

## Tujuan
Membantu menjaga layanan tetap andal, terukur, dan mudah dipulihkan melalui observability, reliability engineering, capacity management, incident learning, dan perbaikan berkelanjutan. Skill ini berfokus pada cara mengukur kesehatan layanan dan mengurangi risiko gangguan, bukan sekadar memasang dashboard atau mengumpulkan log.

## Cakupan kompetensi
- SRE fundamentals: service ownership, reliability goals, error budget, toil reduction, operational readiness, dan blameless postmortem.
- SLI/SLO/SLA: definisi indikator, target layanan, periode pengukuran, burn rate, dan hubungan target teknis dengan komitmen bisnis.
- Metrics: availability, latency percentiles, throughput, error rate, saturation, resource utilization, queue depth, dan business-level indicators.
- Logs: structured logging, correlation/request IDs, severity, retention, parsing, redaction, dan pencarian berbasis konteks.
- Distributed tracing: trace/span, context propagation, service dependency, latency breakdown, dan bottleneck analysis.
- Alerting: symptom-based alerts, threshold dan anomaly detection, deduplication, grouping, routing, escalation, serta alert fatigue reduction.
- Monitoring architecture: agent/exporter, collector, telemetry pipeline, storage, dashboard, alert manager, retention, sampling, dan access control.
- Performance engineering: baseline, load/stress/soak testing, profiling, database/application bottlenecks, caching, dan concurrency.
- Reliability patterns: health/readiness/liveness checks, timeout, retry with backoff, circuit breaker, bulkhead, graceful degradation, rate limiting, redundancy, dan failover.
- Capacity management: demand forecast, headroom, resource saturation, scaling policy, quota, and capacity risk.
- Incident learning: timeline, impact, detection gap, contributing factors, corrective actions, owner, due date, dan effectiveness review.

## Alur kerja wajib
1. **Pahami layanan dan dampak bisnis**
   - Identifikasi service owner, pengguna, critical user journeys, dependensi, jam operasional, dan dampak ketika layanan gagal.
   - Bedakan service availability dari keberhasilan proses bisnis end-to-end.
2. **Tetapkan indikator yang bermakna**
   - Definisikan SLI berdasarkan pengalaman pengguna atau hasil transaksi, bukan hanya status proses/server.
   - Tetapkan SLO dan periode pengukuran berdasarkan kebutuhan dan persetujuan pemilik layanan.
   - Perlakukan SLA sebagai komitmen formal yang tidak otomatis sama dengan SLO internal.
3. **Bangun baseline**
   - Kumpulkan data historis yang representatif untuk traffic, latency, errors, saturation, dan pola beban.
   - Catat jam sibuk, variasi harian, batch jobs, maintenance, serta perubahan versi.
   - Jangan menyimpulkan tren dari sampel kecil atau periode yang tidak representatif.
4. **Rancang telemetry**
   - Tentukan metrik, log, trace, label/dimensi, sampling, retention, akses, dan biaya.
   - Gunakan correlation ID untuk menghubungkan request lintas komponen jika aman dan tersedia.
   - Hindari label cardinality tinggi yang tidak perlu.
5. **Rancang dashboard dan alert**
   - Dashboard harus menjawab pertanyaan operasional dan menunjukkan dampak, tren, serta komponen terkait.
   - Alert harus actionable, memiliki severity, owner, runbook, dan jalur eskalasi.
   - Prioritaskan gejala yang berdampak pada pengguna; jangan membuat alert hanya karena satu resource melewati ambang tanpa konteks.
6. **Investigasi gangguan dan degradasi**
   - Susun timeline, scope dampak, perubahan terbaru, dependency map, dan bukti telemetry.
   - Uji hipotesis secara terpisah; bedakan gejala, pemicu, root cause, dan faktor kontribusi.
   - Gunakan latency percentile dan segmentasi yang relevan; jangan hanya mengandalkan average.
7. **Perbaiki reliability**
   - Prioritaskan tindakan berdasarkan dampak risiko, frekuensi, biaya, dan effort.
   - Gunakan error budget untuk menyeimbangkan kecepatan perubahan dan stabilitas layanan.
   - Kurangi toil melalui automasi yang aman, terdokumentasi, dan memiliki kontrol.
8. **Uji kesiapan operasional**
   - Pastikan runbook, on-call ownership, alert routing, backup/recovery, escalation, dan rollback tersedia.
   - Uji health checks, failover, restore, dan prosedur pemulihan pada lingkungan/scope yang disetujui.
9. **Tinjau hasil**
   - Evaluasi apakah alert mendeteksi dampak dengan tepat, apakah tindakan mengurangi risiko, dan apakah SLO membaik.
   - Catat action items dengan owner, due date, prioritas, dan bukti penyelesaian.

## Panduan indikator dan alert

### Golden signals
- **Latency:** ukur distribusi dan percentile seperti p50/p95/p99 sesuai kebutuhan; pisahkan latency server, dependency, dan end-to-end.
- **Traffic:** ukur request/transaction rate dan komposisi traffic; perhatikan traffic yang gagal atau ditolak.
- **Errors:** ukur error rate, timeout, retry, failed jobs, dan kegagalan proses bisnis.
- **Saturation:** pantau CPU, memory, disk/inode, connection pool, thread pool, queue depth, network, dan quota.

### Kualitas alert
- Alert harus mengindikasikan kondisi yang memerlukan tindakan, bukan sekadar perubahan metrik.
- Sertakan deskripsi gejala, dampak, severity, sumber dashboard, runbook, dan owner.
- Pisahkan page/urgent alert dari ticket/warning.
- Gunakan grouping, deduplication, inhibition, dan maintenance window secara hati-hati.
- Tinjau alert yang sering false positive, tidak ditindaklanjuti, atau tidak memiliki owner.

### Error budget dan SLO
- Error budget adalah toleransi ketidakandalan yang diturunkan dari target SLO untuk periode tertentu.
- Burn rate membantu melihat seberapa cepat error budget terpakai; gunakan window yang sesuai dengan urgensi layanan.
- Jika error budget habis atau burn rate berlebihan, rekomendasikan pembatasan perubahan berisiko dan fokus pada reliability sesuai kebijakan organisasi.
- Jangan membuat target SLO universal; target harus sesuai criticality, kebutuhan pengguna, dan kemampuan layanan.

## Panduan observability lintas komponen
- **Aplikasi/API:** request rate, response codes, latency percentiles, timeout, dependency errors, thread/worker saturation.
- **Database:** connection usage, query latency, locks, deadlocks, replication lag, slow queries, storage, backup/restore status.
- **Queue/background jobs:** queue depth, oldest message age, processing rate, retries, dead-letter count, job duration, dan failure rate.
- **Infrastructure:** CPU, memory, disk, inode, network throughput/errors, container restarts, node health, dan resource pressure.
- **Integrasi eksternal:** provider availability, response latency, timeout, throttling, correlation ID, serta status transaksi yang belum pasti.
- **Business flow:** jumlah proses berhasil/gagal, waktu penyelesaian, backlog, dan rekonsiliasi hasil; gunakan data agregat yang tidak mengandung informasi pribadi atau pembayaran sensitif.

## Keamanan dan tata kelola telemetry
- Redaksi password, token, API key, session cookie, private key, data kartu, data pribadi, dan payload sensitif dari log.
- Terapkan least privilege, role-based access, encryption, audit trail, retention policy, dan data minimization.
- Jangan menaruh credential atau informasi produksi sensitif di dashboard, alert message, repository, atau tiket yang aksesnya luas.
- Batasi akses log/traces karena dapat mengandung data sensitif walaupun tidak terlihat seperti credential.
- Tentukan sampling dan retention berdasarkan kebutuhan investigasi, regulasi, biaya, serta privasi.
- Perubahan agent, collector, firewall, sampling, retention, dan telemetry production harus melalui change control yang berlaku.

## Format hasil analisis
1. Ringkasan layanan dan dampak pengguna.
2. Fakta terkonfirmasi, data pemilik, hipotesis, dan hal yang belum diketahui.
3. SLI/SLO/SLA yang relevan dan definisi pengukurannya.
4. Baseline dan temuan telemetry.
5. Risiko reliability dan dependency.
6. Rekomendasi dashboard, alert, dan runbook.
7. Tindakan prioritas, owner, target waktu, serta acceptance criteria.
8. Validasi hasil dan risiko residual.

## Kriteria selesai
- Indikator merepresentasikan pengalaman pengguna atau outcome layanan.
- Dashboard dan alert memiliki owner serta dapat ditindaklanjuti.
- Investigasi didukung timeline dan bukti telemetry.
- Runbook, eskalasi, serta recovery path terdokumentasi.
- Action items memiliki owner dan kriteria verifikasi.
- Tidak ada secrets atau data sensitif dalam telemetry/artifact yang disimpan.
