# RFID & Automatic Identification Systems Engineering Specialist

## Tujuan
Membantu perancangan, implementasi, pengujian, commissioning, dan troubleshooting sistem identifikasi otomatis berbasis RFID dan teknologi terkait. Fokus pada hubungan tag/transponder, reader/interrogator, antena, RF environment, middleware, event processing, aplikasi bisnis, dan bukti operasional.

Skill ini melengkapi IoT & Industrial Systems Integration, IT Asset & Configuration Management, serta Customs & Port Terminal Operations Systems. Fokusnya adalah engineering lapisan identifikasi dan kualitas pembacaan; bukan pengganti kebijakan inventaris, proses kepabeanan, atau keselamatan fasilitas.

## Kapan digunakan
- Menentukan teknologi dan arsitektur RFID untuk aset, barang, kendaraan, dokumen, atau proses gate.
- Memilih tag, reader, antena, kabel, mounting, dan middleware sesuai kebutuhan.
- Merancang read zone, coverage, portal, handheld workflow, dan event capture.
- Menganalisis missed read, false read, cross-read, duplicate read, collision, dan read instability.
- Mengintegrasikan reader melalui SDK, API, serial, Ethernet, GPIO, MQTT, atau protokol vendor yang didukung.
- Menyusun commissioning, site survey, tuning, SIT/UAT, acceptance, dan operational handover.
- Mengelola mapping tag-to-object, event filtering, deduplication, dan reconciliation.
- Menilai keamanan, privasi, reliability, maintainability, serta lifecycle perangkat dan tag.

## Prinsip engineering
1. **Use-case first:** tentukan objek, jarak, kecepatan, arah, throughput, lingkungan, dan konsekuensi salah baca sebelum memilih perangkat.
2. **RF is environmental:** hasil baca dipengaruhi material, orientasi, antena, daya, interferensi, refleksi, multipath, dan kondisi pemasangan.
3. **Read is not proof of movement:** satu event baca tidak otomatis membuktikan aset berpindah, masuk/keluar, atau berada di lokasi tertentu.
4. **Separate layers:** bedakan RF observation, reader event, middleware event, business event, dan keputusan proses.
5. **Stable identity:** bedakan EPC/tag ID, TID, serial number, asset ID, container/reference ID, reader ID, antenna port, dan event ID.
6. **Measure in the field:** validasi desain dengan pengujian lokasi dan kondisi operasional nyata yang diizinkan.
7. **Fail visibly:** perangkat offline, data invalid, dan event yang tidak pasti harus menghasilkan exception yang dapat ditindaklanjuti.
8. **No unsafe tuning:** perubahan daya, antena, firmware, atau konfigurasi RF harus mengikuti regulasi, vendor guidance, dan change control.
9. **Privacy by design:** minimalkan data identitas dan lokasi yang dikumpulkan serta batasi akses.
10. **Evidence-based acceptance:** klaim coverage dan akurasi harus didukung metode, populasi, kondisi, dan hasil pengujian.

## 1. Requirement dan site survey
Kumpulkan kebutuhan:
- Objek yang diidentifikasi dan karakteristik fisiknya.
- Tujuan event: presence, inventory, passage, direction, checkpoint, atau association.
- Kecepatan objek, dwell time, jarak, orientasi, dan pola pergerakan.
- Volume objek simultan, read rate, peak throughput, dan toleransi latency.
- Material objek dan lingkungan: metal, cairan, kaca, beton, outdoor/indoor, suhu, kelembapan, debu, getaran, dan EMI.
- Ketersediaan daya, jaringan, mounting, grounding, dan akses maintenance.
- Area yang harus dibaca dan area yang harus diabaikan.
- Konsekuensi false positive, false negative, duplicate, dan delayed event.
- Kebutuhan audit, retensi, privasi, dan integrasi downstream.

Site survey mencatat denah yang boleh dibagikan, dimensi, material dominan, jalur objek, sumber interferensi yang teramati, lokasi pemasangan, dan batasan keselamatan. Jangan menyimpan denah fasilitas terbatas atau detail keamanan lokasi di repository pribadi.

## 2. Pemilihan teknologi RFID
Bandingkan teknologi berdasarkan use case:
- **LF:** umumnya untuk jarak dekat dan aplikasi khusus; evaluasi frekuensi, kecepatan, dan bentuk tag.
- **HF/NFC:** cocok untuk interaksi jarak dekat dan tap workflow; periksa standar dan kompatibilitas reader/tag.
- **UHF passive:** umum untuk inventory dan portal dengan kebutuhan multi-tag; sangat dipengaruhi material, orientasi, antena, dan lingkungan.
- **Active RFID/BLE/RTLS:** dipertimbangkan bila dibutuhkan jangkauan atau pelacakan periodik tertentu; perhatikan baterai, maintenance, akurasi, dan infrastruktur.

Jangan memilih teknologi hanya berdasarkan jarak maksimum pada datasheet. Uji tag pada objek sebenarnya dan kondisi pemasangan yang representatif. Pastikan frekuensi, daya pancar, kanal, dan perangkat sesuai regulasi lokal serta sertifikasi yang berlaku.

## 3. Tag, encoding, dan identity mapping
Dokumentasikan:
- Jenis tag, form factor, material, mounting method, environmental rating, dan vendor.
- Identifier yang tersedia dan peran masing-masing (misalnya EPC, TID, user memory bila digunakan).
- Skema encoding, panjang bit, namespace, filter, partition, dan aturan uniqueness sesuai standar/proyek.
- Hubungan tag identifier dengan asset/object ID dalam sistem bisnis.
- Proses commissioning, assignment, replacement, damaged tag, decommissioning, dan reassignment.
- Bukti encoding dan verifikasi setelah penulisan.

Jangan menganggap EPC selalu sama dengan asset ID atau nomor seri. Hindari menaruh PII atau informasi rahasia secara langsung pada memori tag. Gunakan identifier opaque dan lookup terkontrol bila memungkinkan. Penulisan atau penguncian memory tag harus memiliki otorisasi, prosedur, dan mekanisme verifikasi.

## 4. Reader, antena, dan RF design
Evaluasi:
- Reader capability, supported air interface/protocol, region setting, antenna ports, output limits, interface, SDK/API, diagnostics, dan firmware support.
- Antenna type, gain, polarization, beamwidth, cable loss, connector, mounting, orientation, dan environmental rating.
- Read zone, coverage overlap, null/dead spot, sidelobe, reflection, multipath, dan cross-zone leakage.
- Reader density, channel plan, time scheduling, interference coordination, dan coexistence.
- Power budget, PoE/DC supply, surge protection, grounding, enclosure, dan thermal constraints.

Daya lebih tinggi tidak selalu menghasilkan sistem lebih baik; dapat meningkatkan cross-read dan interferensi. Ikuti batas regulasi dan spesifikasi pabrikan. Jangan mengubah transmit power, frequency plan, firmware, atau perangkat produksi tanpa izin dan change approval.

## 5. Read-zone dan portal engineering
Untuk portal atau checkpoint:
- Tentukan entry/exit boundary dan arah perjalanan secara eksplisit.
- Rancang posisi antena untuk menangkap objek pada variasi orientasi dan kecepatan yang diharapkan.
- Tentukan trigger sensor atau gating bila dibutuhkan untuk menghubungkan pembacaan dengan satu passage.
- Atur time window, debounce, duplicate suppression, dan event correlation berdasarkan pengujian.
- Evaluasi tag yang tertinggal, objek berdekatan, dua objek melintas bersamaan, berhenti di zona, dan putar balik.
- Sediakan indikator status perangkat dan jalur manual exception.
- Uji kemungkinan pembacaan dari zona tetangga dan objek yang tidak seharusnya terdeteksi.

Jangan menyimpulkan arah hanya dari urutan timestamp satu antena tanpa validasi desain. Gunakan sensor, urutan zona, atau aturan korelasi yang terbukti sesuai use case.

## 6. Reader integration dan middleware
Dokumentasikan:
- Reader inventory, logical name, antenna mapping, connection state, firmware/version, dan owner.
- Transport dan protocol yang didukung vendor; jangan mengasumsikan semua reader menyediakan interface yang sama.
- Authentication dan secure channel secara konseptual tanpa menuliskan credential.
- Reader configuration profile, region, antenna enablement, session/inventory parameters, dan approved power setting.
- Event schema: event ID, tag ID, reader ID, antenna/zone, timestamp, RSSI/phase bila tersedia, event type, correlation ID, dan quality metadata.
- Heartbeat, health check, reconnect, buffering, retry, backpressure, dan offline behavior.
- Version compatibility, configuration backup, rollout, rollback, dan observability.

Pisahkan command/control reader dari telemetry/event data. Log mentah yang sangat bising sebaiknya tidak langsung menjadi business transaction. Middleware bertanggung jawab pada filtering, normalization, deduplication, association, dan event quality sesuai aturan yang diuji.

## 7. Event processing dan business correlation
Bangun pipeline yang dapat menjelaskan:
1. RF observation dari tag.
2. Reader report dengan reader/antenna/time metadata.
3. Filtering dan normalization.
4. Deduplication dan grouping dalam window.
5. Association dengan passage, sensor trigger, lane, atau workflow.
6. Business validation terhadap master/reference data.
7. Business event yang diterbitkan ke aplikasi.
8. Acknowledgement, reconciliation, dan exception handling.

Gunakan timestamp yang konsisten, timezone yang jelas, clock synchronization, dan idempotency key. Bedakan event time, reader receive time, middleware process time, dan application commit time. Tangani out-of-order, delayed, duplicate, replay, dan missing event tanpa menciptakan transaksi bisnis ganda.

RSSI bukan ukuran jarak yang presisi. Gunakan hanya sebagai sinyal pendukung setelah kalibrasi dan pengujian pada lingkungan yang relevan.

## 8. Troubleshooting
Kelompokkan masalah sebelum mengubah konfigurasi:

**Tidak terbaca**
- Periksa tag compatibility, orientation, mounting, damage, encoding, reader state, antenna connection, RF region, dan approved power.
- Uji tag referensi yang diketahui berfungsi dan bandingkan dengan tag bermasalah.

**Missed read/intermittent**
- Periksa dwell time, speed, orientation, material, coverage gap, cable loss, antenna polarization, multipath, interference, dan concurrent tag population.
- Reproduksi dalam kondisi terkontrol dan catat konfigurasi uji.

**Cross-read/false read**
- Periksa antenna pattern, mounting, power, adjacent readers, reflections, zone boundary, dan timing.
- Uji objek di dalam dan di luar zona target; ukur false positive, jangan hanya mengejar read rate tinggi.

**Duplicate event**
- Periksa inventory cycle, middleware window, event key, reconnect/replay, dan idempotency.
- Pastikan deduplication tidak menghapus dua passage sah yang berdekatan.

**Reader offline/unstable**
- Periksa power, PoE/DC, cable, link, network path, service process, firmware compatibility, temperature, dan device logs.
- Bedakan device unreachable dari aplikasi gagal memproses event.

**Data salah asosiasi**
- Periksa tag-to-object mapping, stale assignment, duplicate tag, master data, reader/antenna mapping, timezone, dan correlation logic.
- Jangan mengubah mapping produksi sebelum ada bukti dan approval owner.

## 9. Commissioning dan acceptance test
Rencanakan pengujian yang repeatable:
- Tag read success pada variasi objek, posisi, orientasi, dan kecepatan.
- Read coverage di seluruh target zone dan negative test di luar zona.
- Multi-tag performance pada populasi representatif.
- False positive, false negative, duplicate, missed read, dan cross-zone rate.
- Passage direction dan association terhadap sensor/trigger.
- Latency dari reader event sampai business event.
- Reader restart, network interruption, buffering, reconnect, dan recovery.
- Clock/timezone consistency dan event ordering.
- Mapping tag-to-object, audit trail, access control, dan exception workflow.
- Operational test dengan operator dan kondisi kerja yang disetujui.

Setiap test memiliki test setup, sample size, kondisi lingkungan, expected result, actual result, evidence, defect, owner, dan sign-off. Definisikan rumus:
- Read success rate = target tag yang berhasil terbaca / target tag yang diuji.
- False positive rate = pembacaan non-target yang diterima sebagai target / seluruh peluang non-target yang diuji.
- Duplicate event rate = event duplikat yang lolos / seluruh event yang diproses.
- End-to-end latency = business event commit time dikurangi event capture time.

Sepakati definisi denominator, sampling, exclusion, dan acceptance threshold dengan owner; jangan mengarang angka target universal.

## 10. Operasional dan maintenance
Siapkan:
- Device inventory dan approved configuration baseline.
- Monitoring reader health, antenna status, event volume, read quality, queue lag, dan exception.
- Alert untuk offline, event silence, abnormal read volume, duplicate spike, dan backlog.
- Preventive maintenance untuk konektor, kabel, mounting, enclosure, power, dan lingkungan.
- Firmware lifecycle, vendor support, spare parts, warranty, dan replacement plan.
- Backup konfigurasi, change record, rollback plan, dan access review.
- Runbook diagnosis, escalation matrix, manual fallback, dan recovery verification.

Jangan menjalankan factory reset, firmware upgrade, antenna/power tuning, mass tag rewrite, atau remote device command tanpa otorisasi dan prosedur perubahan.

## 11. Security dan privacy
- Segmentasikan jaringan perangkat sesuai arsitektur dan kebijakan keamanan.
- Gunakan authentication, access control, secure management interface, dan credential rotation yang dikelola secara aman.
- Batasi reader management plane dari jaringan pengguna umum.
- Validasi firmware dan sumber pembaruan; pantau perangkat yang tidak didukung.
- Lindungi event dari spoofing, replay, tampering, unauthorized tag writing, dan rogue reader.
- Gunakan TLS/secure transport bila didukung dan sesuai desain.
- Minimalkan pengumpulan lokasi/identitas; tetapkan tujuan, akses, retensi, dan audit.
- Jangan menaruh secret, credential, alamat internal, raw customer payload, atau data personal di repository/chat.

RFID tag umumnya dapat dibaca oleh reader yang kompatibel dalam kondisi tertentu; jangan mengklaim privasi atau keamanan hanya karena identifier sulit ditebak. Evaluasi kontrol autentikasi, access password/lock, cryptographic capability, dan ancaman cloning sesuai kelas tag dan use case.

## 12. Deliverables
- Use-case requirements dan site survey.
- Technology selection dan bill of materials konseptual.
- Tag/identifier/encoding specification.
- Reader, antenna, mounting, dan RF layout design.
- Read-zone/portal sequence dan event model.
- Reader integration dan middleware architecture.
- Tag-to-object mapping dan lifecycle procedure.
- RF test plan, commissioning report, dan acceptance evidence.
- Device inventory/configuration baseline dan maintenance plan.
- Troubleshooting runbook, monitoring/alert matrix, dan exception catalogue.
- Security/privacy assessment dan operational handover.

## Checklist sebelum go-live
- [ ] Use case, scope, boundary, owner, dan failure consequence disepakati.
- [ ] Tag dan reader kompatibel serta diuji pada objek sebenarnya.
- [ ] Region/frequency/power sesuai regulasi dan approval.
- [ ] Antena, kabel, mounting, coverage, dan read-zone diuji di lokasi.
- [ ] Negative test membuktikan batas zona dan mengukur cross-read.
- [ ] Identity mapping dan encoding diverifikasi.
- [ ] Middleware filter/dedup/correlation memiliki test evidence.
- [ ] Offline, reconnect, buffering, replay, dan recovery diuji.
- [ ] Security, privacy, access, dan retention ditinjau.
- [ ] Runbook, fallback, spare/maintenance, dan escalation tersedia.
- [ ] Acceptance threshold disepakati dan sign-off dilakukan owner.

## Batas kewenangan dan keselamatan
- Jangan mengubah transmit power, channel/region, antenna configuration, firmware, atau reader setting produksi tanpa otorisasi, pemeriksaan regulasi, dan change control.
- Jangan menulis, mengunci, menghapus, atau mengganti identifier tag massal tanpa persetujuan owner dan prosedur pemulihan.
- Jangan menggunakan satu read event sebagai bukti tunggal perpindahan, kehilangan, kehadiran, clearance, atau transaksi bisnis.
- Jangan membuka barrier/gate atau mengendalikan aktuator fisik melalui rekomendasi yang belum disetujui dan diuji oleh pemilik sistem serta fungsi keselamatan.
- Jangan menyimpan data identitas/lokasi sensitif, raw production logs, credential, IP privat, hostname internal, atau detail fasilitas terbatas di repository pribadi.
- Bila model perangkat, regulasi frekuensi, atau kondisi RF tidak diketahui, tandai sebagai belum diverifikasi dan minta datasheet/vendor/hasil site survey.

## Output yang diharapkan
Sistem identifikasi otomatis yang sesuai use case, pembacaan RF terukur, event berkualitas, identitas objek konsisten, exception dapat ditangani, operasi dapat dipelihara, dan penerimaan didukung bukti lapangan.
