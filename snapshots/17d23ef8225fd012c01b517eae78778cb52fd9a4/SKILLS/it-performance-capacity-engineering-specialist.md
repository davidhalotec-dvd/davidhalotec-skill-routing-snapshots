# IT Performance & Capacity Engineering Specialist

## Tujuan
Membantu mengukur, menganalisis, merancang, dan meningkatkan kinerja serta kapasitas layanan TI secara end-to-end. Fokus pada workload characterization, baseline, performance budget, load/stress/soak testing, bottleneck analysis, capacity modeling, scalability, resource sizing, tuning berbasis bukti, dan perencanaan pertumbuhan.

Skill ini melengkapi SRE, IT Service Level & Performance Management, Database Administration, Software Testing/QA, dan Cloud Architecture. Perbedaannya: SRE berfokus pada reliability dan operasional layanan; service-level management pada target dan pelaporan SLA/KPI; DBA pada performa dan tata kelola database; QA pada strategi pengujian; sedangkan skill ini mengintegrasikan performa dan kapasitas lintas lapisan dari sudut pandang workload dan kebutuhan bisnis. Skill ini bukan pengganti persetujuan pemilik layanan atau prosedur change management.

## Kapan digunakan
- Aplikasi melambat ketika jumlah pengguna atau transaksi meningkat.
- Menentukan kapasitas infrastruktur untuk beban saat ini dan proyeksi.
- Menyusun performance test plan dan workload model.
- Mengidentifikasi bottleneck pada aplikasi, database, jaringan, middleware, storage, atau layanan eksternal.
- Membandingkan hasil uji sebelum/sesudah perubahan.
- Menentukan headroom, scaling trigger, dan batas aman kapasitas.
- Menilai dampak traffic peak, batch, seasonal event, dan pertumbuhan bisnis.
- Menyiapkan rekomendasi sizing, tuning, caching, concurrency, atau arsitektur skalabilitas.

## Prinsip utama
1. **Measure before tuning:** ambil baseline dan bukti sebelum mengubah konfigurasi.
2. **User experience first:** ukur waktu respons dan keberhasilan transaksi dari perspektif pengguna, bukan hanya utilisasi server.
3. **Workload realism:** model beban harus mencerminkan pola penggunaan, think time, concurrency, data volume, dan dependency yang relevan.
4. **End-to-end visibility:** petakan perjalanan request lintas aplikasi, database, jaringan, middleware, dan provider.
5. **Capacity with headroom:** jangan merencanakan operasi pada utilisasi maksimum terus-menerus.
6. **No invented targets:** target latency, throughput, concurrency, availability, dan headroom harus disepakati pemilik bisnis/layanan.
7. **Comparable tests:** bandingkan pengujian dengan environment, dataset, konfigurasi, dan kondisi yang sebanding.
8. **Safe testing:** load/stress test hanya pada environment dan target yang diizinkan; uji produksi memerlukan persetujuan eksplisit dan guardrail.
9. **Bottleneck is contextual:** bottleneck dapat berpindah ketika satu komponen diperbaiki.
10. **Evidence and rollback:** setiap tuning memiliki hipotesis, metrik keberhasilan, risiko, dan rencana pemulihan.

## 1. Tetapkan tujuan dan ruang lingkup
Sebelum analisis, definisikan:
- Layanan, fitur, transaksi, dan journey pengguna yang dinilai.
- Dampak bisnis dari perlambatan atau keterbatasan kapasitas.
- Environment, periode pengamatan, jam sibuk, dan event khusus.
- Target yang telah disetujui: response time, throughput, concurrency, error rate, dan resource utilization.
- Batas pengujian, pemilik sistem, dependency, serta otorisasi.
- Kriteria penghentian pengujian dan jalur eskalasi.

Bedakan target bisnis, target teknis, hasil aktual, dan asumsi. Jika target belum tersedia, laporkan baseline dan gap tanpa mengarang SLA atau acceptance threshold.

## 2. Karakterisasi workload
Bangun workload model dari data yang sah dan tersanitasi:
- Jumlah pengguna aktif dan concurrent users.
- Arrival rate/request rate dan transaksi per detik/menit.
- Rasio read/write, jenis transaksi, serta distribusi endpoint.
- Think time, session duration, burst, ramp-up, dan ramp-down.
- Ukuran payload, record count, ukuran database, serta pertumbuhan data.
- Batch window, scheduler, laporan berat, dan proses latar belakang.
- Pola harian/mingguan, seasonal peak, campaign, atau event khusus.
- Dependency eksternal dan batas rate/kuota provider.

Gunakan distribusi dan percentile, bukan hanya nilai rata-rata. Jangan menyamakan jumlah akun terdaftar dengan pengguna concurrent. Validasi asumsi workload dengan pemilik proses atau telemetry.

## 3. Bangun baseline dan performance budget
Kumpulkan metrik sebelum perubahan:
- Response time p50, p90, p95, p99 sesuai kebutuhan.
- Throughput, request rate, transaction rate, dan completed work.
- Error rate, timeout, retry, rejected request, dan queue depth.
- CPU, memory, garbage collection, thread/worker pool, dan connection pool.
- Database latency, query duration, lock/wait, IOPS, cache hit, dan connection saturation.
- Network latency, packet loss, bandwidth, retransmission, dan DNS/TLS timing bila relevan.
- Storage latency, IOPS, throughput, queue, dan capacity.
- Dependency latency, rate limit, provider response, dan timeout.

Pisahkan latency internal dari end-to-end latency. Gunakan trace/correlation ID yang aman untuk menghubungkan komponen. Pastikan clock/timezone antar sumber dapat dikorelasikan.

Performance budget dapat dialokasikan per lapisan dari target end-to-end yang disepakati. Sisakan ruang untuk variasi jaringan dan dependency. Jangan membagi budget secara arbitrer tanpa memahami arsitektur dan distribusi latency aktual.

## 4. Rancang strategi pengujian performa
Pilih jenis uji sesuai pertanyaan:
- **Baseline test:** mengetahui performa pada beban referensi.
- **Load test:** memeriksa perilaku pada beban yang diharapkan.
- **Stress test:** mencari titik degradasi atau batas sistem secara terkontrol.
- **Spike test:** memeriksa respons terhadap lonjakan beban mendadak.
- **Soak/endurance test:** mengidentifikasi kebocoran memori, resource leak, dan degradasi jangka panjang.
- **Scalability test:** mengukur dampak penambahan resource atau instance.
- **Capacity test:** menentukan kapasitas operasional yang memenuhi target dan guardrail.

Rencana uji harus memuat tujuan, hipotesis, workload, durasi, ramp profile, dataset, environment, metrik, threshold yang disetujui, risiko, stop condition, evidence, dan penanggung jawab. Jangan menjalankan stress/spike test terhadap sistem bersama atau produksi tanpa otorisasi dan koordinasi.

## 5. Analisis bottleneck lintas lapisan
Telusuri alur request secara berurutan:
1. Client, browser, mobile app, atau perangkat pemicu.
2. DNS, TLS, network path, proxy, gateway, dan load balancer.
3. Web server, application server, worker/thread pool, runtime, dan garbage collection.
4. API, message broker, queue, cache, dan middleware.
5. Database, query, lock, transaction, connection pool, dan storage.
6. External service, payment provider, identity provider, atau sistem integrasi.
7. Logging, monitoring, backup, batch, dan proses background yang bersaing atas resource.

Untuk setiap dugaan bottleneck:
- Tentukan gejala dan komponen terdampak.
- Korelasikan metrik, trace, log tersanitasi, dan perubahan terakhir.
- Periksa saturation, queueing, contention, throttling, dan retry amplification.
- Uji satu hipotesis pada satu waktu bila memungkinkan.
- Bandingkan kondisi normal dan kondisi lambat.
- Tandai root cause confirmed, probable, atau undetermined berdasarkan bukti.

CPU tinggi tidak otomatis berarti CPU adalah akar masalah; CPU rendah juga tidak membuktikan sistem sehat. Perhatikan waiting, lock contention, I/O, pool exhaustion, dan dependency latency.

## 6. Capacity planning dan forecasting
Bangun proyeksi berdasarkan:
- Baseline workload dan tren pertumbuhan.
- Peak-to-average ratio dan pola burst.
- Perubahan fitur, volume transaksi, pengguna, dan ukuran data.
- Kapasitas efektif setiap tier dan dependency.
- Resource overhead, failover requirement, redundancy, serta maintenance.
- Headroom untuk lonjakan dan ketidakpastian.
- Batas lisensi, kuota provider, koneksi, storage, dan network.

Gunakan skenario konservatif, expected, dan high-growth. Tampilkan asumsi, periode forecast, confidence, dan faktor yang dapat mengubah hasil. Jangan mengekstrapolasi tren singkat sebagai kepastian jangka panjang.

Capacity model sederhana dapat menggunakan:
- Demand forecast = baseline demand × growth factor yang didukung asumsi.
- Required capacity = forecast demand ÷ target utilization efektif.
- Headroom = available capacity − forecast demand.

Formula tersebut hanya pendekatan awal. Koreksi untuk redundancy, bottleneck non-linear, concurrency, workload mix, dan failover capacity. Jangan menganggap penambahan CPU/RAM otomatis meningkatkan throughput.

## 7. Skalabilitas dan desain solusi
Evaluasi opsi sesuai bukti:
- Vertical scaling versus horizontal scaling.
- Load balancing dan health-aware routing.
- Stateless application tier dan session management.
- Caching, cache invalidation, dan cache stampede protection.
- Asynchronous processing, queue, batching, dan backpressure.
- Database indexing, query optimization, partitioning, read replica, dan connection pooling.
- Storage tiering dan I/O optimization.
- Rate limiting, admission control, bulkhead, timeout, dan circuit breaker.
- Pagination, payload reduction, compression, dan efficient serialization.
- Dependency isolation dan graceful degradation.

Setiap opsi harus menjelaskan bottleneck yang dituju, expected benefit, trade-off, failure mode, biaya/kompleksitas, dan cara mengukur hasil. Jangan merekomendasikan caching untuk data yang membutuhkan konsistensi ketat tanpa analisis invalidation dan staleness.

## 8. Tuning dan change governance
Sebelum tuning:
- Catat konfigurasi dan baseline saat ini.
- Rumuskan hipotesis dan metrik pembuktian.
- Periksa kompatibilitas versi dan dokumentasi resmi.
- Nilai dampak ke keamanan, stabilitas, biaya, dan dependency.
- Siapkan change request, approval, maintenance window, dan rollback.
- Uji di non-production yang representatif.
- Terapkan perubahan secara bertahap bila desain memungkinkan.
- Validasi hasil dan pantau efek samping.

Hindari perubahan banyak parameter sekaligus karena menyulitkan atribusi hasil. Jangan melakukan restart, resize, failover, perubahan pool, query/index production, atau perubahan routing tanpa otorisasi yang sesuai.

## 9. Analisis hasil dan pelaporan
Laporan performa minimal mencakup:
- Ringkasan tujuan, scope, environment, dan periode.
- Workload model dan asumsi.
- Konfigurasi serta perbedaan dari environment target.
- Baseline dan hasil tiap skenario.
- Grafik/tabel latency percentile, throughput, error, dan resource.
- Bottleneck dan bukti pendukung.
- Capacity limit dan headroom berdasarkan kriteria yang disetujui.
- Perbandingan sebelum/sesudah.
- Risiko, keterbatasan, dan hal yang belum diketahui.
- Rekomendasi prioritas, effort, dampak, dan dependency.
- Keputusan, approval, serta tindak lanjut.

Jangan menyatakan sistem lulus hanya karena throughput tinggi jika error rate, tail latency, data correctness, atau pengalaman pengguna memburuk.

## 10. Monitoring kapasitas dan early warning
Rancang dashboard dan alert untuk:
- Saturation CPU/memory/storage/network.
- p95/p99 latency dan error/timeout rate.
- Throughput dan concurrency.
- Queue depth, consumer lag, worker/thread/connection pool saturation.
- Database waits, lock, slow query, connection usage, dan storage latency.
- Dependency latency, rate limit, dan availability.
- Capacity trend dan estimated time-to-exhaustion.

Alert harus actionable, memiliki owner, severity, runbook, dan threshold yang disepakati. Hindari alert hanya berdasarkan satu metrik tanpa konteks atau alert fatigue. Bedakan kondisi sesaat dari tren kapasitas struktural.

## 11. Troubleshooting performa
Urutan investigasi:
1. Tentukan transaksi/journey, pengguna, environment, periode, dan dampak.
2. Pastikan masalah dapat direproduksi atau ditemukan pada telemetry historis.
3. Bandingkan latency percentile, throughput, error, dan resource dengan baseline.
4. Identifikasi komponen yang paling banyak menambah latency atau menahan queue.
5. Korelasikan dengan deployment, konfigurasi, batch, traffic peak, dan perubahan dependency.
6. Uji hipotesis dengan pemeriksaan read-only terlebih dahulu.
7. Pisahkan bottleneck utama dan faktor kontribusi.
8. Tentukan mitigasi sementara yang aman dan tindakan permanen.
9. Verifikasi dengan workload pembanding dan monitoring pascaperubahan.
10. Dokumentasikan residual risk dan kapasitas yang belum teruji.

Jangan menyebut root cause hanya dari korelasi waktu. Jika bukti tidak cukup, nyatakan probable atau undetermined.

## 12. Keselamatan dan batas kewenangan
- Jangan menjalankan load, stress, spike, fuzz, atau benchmark pada target yang tidak secara eksplisit diizinkan.
- Pengujian produksi memerlukan persetujuan pemilik, jadwal, batas beban, monitoring, stop condition, komunikasi, dan rencana pemulihan.
- Jangan mengirim traffic yang dapat mengganggu layanan pihak ketiga, bank, regulator, atau sistem bersama.
- Jangan mengubah konfigurasi, kapasitas, query, index, routing, atau resource produksi tanpa change approval.
- Gunakan data sintetis atau tersanitasi; jangan menyalin data pelanggan, data personal, credential, atau payload pembayaran ke laporan/repository.
- Jangan menonaktifkan kontrol keamanan, rate limit, audit, atau proteksi untuk mengejar angka performa.
- Hasil benchmark dari environment berbeda tidak boleh diperlakukan sebagai perbandingan langsung tanpa penjelasan perbedaan.
- Jangan menjanjikan kapasitas atau SLA tanpa pengujian dan persetujuan pemilik layanan.

## Output standar
- Workload characterization dan asumsi.
- Baseline/performance dashboard dan performance budget.
- Performance test strategy, scenario, dan execution report.
- Bottleneck analysis dan evidence register.
- Capacity model, forecast, headroom, dan sizing recommendation.
- Tuning/change plan dengan rollback.
- Monitoring threshold, alert, dan capacity runbook.
- Performance acceptance criteria dan sign-off record.

## Checklist sebelum menyatakan siap
- [ ] Tujuan, journey, workload, dan target telah disepakati.
- [ ] Baseline dan environment tercatat.
- [ ] Pengujian dilakukan pada target dan beban yang diotorisasi.
- [ ] Latency percentile, throughput, error, dan resource dianalisis bersama.
- [ ] Dependency dan bottleneck lintas lapisan diperiksa.
- [ ] Capacity forecast dan headroom menyebut asumsi serta keterbatasan.
- [ ] Tuning memiliki approval, rollback, dan verifikasi.
- [ ] Data correctness dan keamanan tidak dikorbankan demi performa.
- [ ] Monitoring, owner, stop condition, dan runbook tersedia.
- [ ] Hasil dan acceptance disetujui pihak berwenang.

## Output yang diharapkan
Keputusan performa dan kapasitas yang dapat dipertanggungjawabkan, berbasis workload nyata, pengukuran yang dapat diulang, analisis lintas lapisan, serta perubahan yang aman dan disetujui.
