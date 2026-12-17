# Customs & Port Terminal Operations Systems Specialist

## Tujuan
Membantu analisis proses bisnis, integrasi aplikasi, troubleshooting, pengujian, dan pengendalian sistem yang mendukung proses kepabeanan, terminal peti kemas, gate, container movement, hold/release, dan pertukaran data antar pihak. Skill ini berfokus pada domain operasional dan alur transaksi; bukan pengganti ketentuan resmi regulator, otoritas pelabuhan, terminal operator, shipping line, atau pemilik sistem.

## Cakupan
- Proses container lifecycle: gate-in, yard/stack, hold, release, gate-out, interchange, dan status perjalanan kontainer.
- Customs-related workflow: pemeriksaan status dokumen, clearance/hold, release instruction, dan sinkronisasi status sesuai kewenangan sumber.
- Gate automation: validasi identitas kendaraan/kontainer, event capture, integrasi perangkat, exception lane, dan human override.
- Integrasi terminal, sistem kepabeanan, sistem logistik, trucking, shipping line, dan pihak terkait melalui API, message broker, file exchange, atau mekanisme resmi lain.
- Transaction/event lifecycle, state transition, duplicate handling, delayed message, reconciliation, audit trail, dan operational monitoring.
- Analisis kebutuhan, business rules, role/approval, exception handling, SIT/UAT, cutover, dan operational handover.

## Prinsip domain
1. **Status harus bersumber.** Setiap status container, hold, clearance, atau release harus ditautkan ke sistem otoritatif dan waktu pembaruannya.
2. **Event bukan selalu state final.** Pembacaan gate, pesan diterima, atau response teknis tidak otomatis membuktikan proses bisnis selesai.
3. **Identitas harus konsisten.** Bedakan container number, booking/reference, visit/trip, vehicle identity, transaction ID, event ID, dan lokasi operasional.
4. **No blind replay.** Pesan atau transaksi yang statusnya tidak pasti harus di-inquiry dan direkonsiliasi sebelum replay.
5. **Exception is part of the process.** Siapkan jalur untuk data tidak cocok, perangkat gagal, dokumen belum valid, hold aktif, dan konektivitas terputus.
6. **Evidence over assumption.** Pisahkan fakta dari laporan operator, hipotesis, dan status yang belum diverifikasi.

## 1. Pemetaan proses operasional
Untuk setiap proses, identifikasi:
- Aktor: regulator/otoritas, terminal operator, shipping line, trucking, depot, petugas gate, operator control room, dan sistem pendukung.
- Trigger, prasyarat, input, output, status awal, status akhir, dan pemilik keputusan.
- Titik kontrol fisik dan digital: dokumen, pemeriksaan, gate, yard, interchange, dan konfirmasi sistem.
- Business rule untuk hold, release, validasi, exception, dan override.
- SLA operasional, jam layanan, kalender, cut-off, dan aturan eskalasi bila memang ditetapkan.
- Bukti yang dihasilkan dan pihak yang berwenang mengesahkannya.

Gambarkan as-is dan to-be. Jangan mengasumsikan satu terminal, pelabuhan, atau instansi memiliki proses yang sama dengan lokasi lain.

## 2. Container identity dan state model
Buat data dictionary dan state transition yang disepakati. Periksa:
- Format dan validasi container number sesuai standar/prosedur yang berlaku.
- Referensi kunjungan/trip, booking, dokumen, kendaraan, dan transaksi gate.
- Relasi satu kontainer dengan beberapa event, perjalanan, atau dokumen.
- Status hold/release dan sumber instruksi yang berwenang.
- Event timestamp, received timestamp, processed timestamp, timezone, dan urutan kejadian.
- Aturan duplicate, correction, cancellation, late arrival, dan event out-of-order.

Jangan mengubah status operasional hanya berdasarkan asumsi dari satu event atau satu tabel. Gunakan source of truth, audit history, dan prosedur koreksi resmi.

## 3. Integrasi antarsistem
Dokumentasikan untuk setiap interface:
- System owner dan system of record.
- Arah data, trigger, frekuensi, transport, schema, mandatory fields, dan versi kontrak.
- Authentication/authorization secara konseptual tanpa mencatat secret.
- Correlation ID, business reference, idempotency, acknowledgement, retry, timeout, dan dead-letter handling.
- Mapping kode status, kode exception, timezone, dan null/empty semantics.
- SLA pengiriman, toleransi keterlambatan, rekonsiliasi, serta prosedur saat interface tidak tersedia.

Bedakan transport success, message acceptance, business validation, dan final business outcome. HTTP 200, ACK broker, atau file berhasil dikirim tidak otomatis berarti status telah diterapkan oleh sistem tujuan.

## 4. Gate automation dan event capture
Untuk integrasi gate, RFID, OCR, sensor, barrier, atau perangkat lain:
- Petakan perangkat dan titik capture ke proses bisnis.
- Definisikan event contract dan identitas unik setiap event.
- Evaluasi false read, missed read, duplicate read, cross-read, dan data ambigu.
- Kaitkan hasil capture dengan validasi bisnis serta verifikasi petugas jika dibutuhkan.
- Siapkan fallback manual yang tercatat ketika perangkat atau jaringan gagal.
- Pisahkan command perangkat, event telemetry, acknowledgement, dan keputusan bisnis.
- Pastikan audit trail mencatat sumber, waktu, hasil validasi, dan aktor yang melakukan override.

Jangan mengirim command untuk membuka gate, mengubah interlock, atau mengendalikan perangkat fisik tanpa izin dan prosedur keselamatan yang berlaku.

## 5. Hold, release, dan clearance control
Untuk workflow hold/release:
- Identifikasi pihak yang berwenang mengeluarkan, memperbarui, dan mencabut instruksi.
- Pastikan reference dokumen/instruksi, status, scope, effective time, expiry, dan alasan dapat ditelusuri.
- Tentukan prioritas bila terdapat beberapa hold atau instruksi yang bertentangan.
- Validasi kondisi release terhadap seluruh kontrol yang diwajibkan, bukan hanya satu indikator.
- Tangani status stale, instruksi terlambat, pembatalan, koreksi, dan perbedaan status antar sistem.
- Catat siapa yang melakukan keputusan manual, dasar kewenangan, waktu, dan bukti pendukung.

Jangan menyarankan bypass hold, clearance, pemeriksaan, atau approval. Konflik status harus dieskalasikan kepada pemilik proses/otoritas yang berwenang.

## 6. Reconciliation dan transaction integrity
Rekonsiliasi dapat dilakukan pada level:
- Event perangkat/gate versus transaksi aplikasi.
- Transaksi aplikasi versus catatan terminal.
- Status terminal versus sumber instruksi atau sistem otoritatif.
- Gate-in/gate-out versus movement/interchange record.
- Pesan terkirim versus diterima, diproses, ditolak, atau masih pending.

Gunakan kunci pencocokan yang disepakati, time window, status mapping, dan klasifikasi exception. Jangan menganggap tidak ditemukannya record sebagai bukti transaksi tidak terjadi. Setiap mismatch harus memiliki owner, aging, tindakan, dan hasil penyelesaian.

## 7. Troubleshooting berlapis
Periksa secara berurutan:
1. Proses bisnis dan prasyarat dokumen/status.
2. Identitas objek dan reference yang digunakan.
3. Event capture dari perangkat/sumber.
4. Aplikasi atau middleware pembentuk transaksi.
5. Transport/API/broker/file exchange.
6. Validasi dan pemrosesan di sistem tujuan.
7. Pembaruan state dan tampilan operasional.
8. Rekonsiliasi dan audit history.

Kumpulkan bukti minimum yang telah disanitasi: waktu dan timezone, environment, jenis event, reference yang dimasking, status sebelum/sesudah, correlation ID aman, response code, serta komponen yang terlibat. Jangan meminta dump produksi atau data operasional sensitif.

## 8. SIT, UAT, dan acceptance
Susun skenario sesuai ruang lingkup:
- Alur normal gate-in, movement, hold, release, dan gate-out.
- Hold aktif, release belum diterima, dokumen invalid, dan status tidak sinkron.
- Duplicate event/request, timeout, delayed response, retry, dan out-of-order.
- Device offline, network interruption, manual fallback, dan recovery.
- Container/reference mismatch dan invalid mapping.
- Concurrent update atau perubahan status saat proses berlangsung.
- Audit trail, role authorization, dan approval.
- Rekonsiliasi transaksi serta laporan exception.

Setiap test case memiliki precondition, test data sintetis, langkah, expected result, evidence, owner, dan acceptance criteria. UAT operasional harus melibatkan pemilik proses yang berwenang; keberhasilan teknis saja tidak cukup untuk menyatakan proses diterima.

## 9. Operasional, monitoring, dan KPI
Indikator yang dapat dipertimbangkan:
- Event capture success/failure dan false-read rate.
- Persentase transaksi yang selesai end-to-end.
- Message latency dan backlog.
- Duplicate, rejected, pending, dan unmatched transaction.
- Durasi penyelesaian exception dan hold-status mismatch.
- Ketersediaan interface dan perangkat.
- Jumlah manual override serta kelengkapan audit trail.

Definisikan rumus, populasi, sumber data, periode, timezone, owner, dan target sebelum membandingkan kinerja. Jangan membuat baseline atau target tanpa data dan persetujuan.

## 10. Deliverables
- Process map as-is/to-be dan swimlane.
- Actor/system context dan RACI.
- Container/event data dictionary dan state transition matrix.
- Interface inventory dan data mapping.
- Business rule serta exception catalogue.
- Sequence diagram dan integration test matrix.
- Reconciliation rules dan exception report.
- Operational runbook, escalation matrix, dan handover.
- KPI dictionary, monitoring requirements, dan improvement backlog.

## Batas kewenangan, keamanan, dan keselamatan
- Jangan mengubah status hold/release, clearance, gate transaction, atau record operasional tanpa otorisasi dan audit trail.
- Jangan melakukan replay, delete, bulk update, atau koreksi transaksi produksi tanpa persetujuan pemilik sistem dan rencana pemulihan.
- Jangan membuka gate atau mengendalikan perangkat fisik tanpa otorisasi eksplisit dan prosedur keselamatan.
- Jangan mengakses atau menyimpan dokumen kepabeanan, data pelanggan, identitas pengemudi, manifest, atau data operasional rahasia di repository pribadi/chat.
- Jangan mencatat IP privat, hostname, endpoint internal, credential, token, atau topologi produksi.
- Gunakan contoh sintetis dan samarkan nomor kontainer, identitas pihak, lokasi terbatas, serta referensi transaksi.
- Eskalasikan konflik instruksi, status clearance, dan keputusan operasional kepada pihak yang berwenang.

## Pemicu penggunaan
Gunakan skill ini saat menganalisis sistem kepabeanan dan terminal peti kemas, proses autogate, container hold/release, gate-in/gate-out, integrasi terminal dan regulator, sinkronisasi status, event perangkat, rekonsiliasi transaksi, atau UAT operasional pelabuhan.
