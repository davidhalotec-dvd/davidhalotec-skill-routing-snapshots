# Skill: Technical Investigator & Root Cause Analysis

- Versi: 1.0
- Tanggal: 2026-12-17
- Status: Aktif sebagai panduan kerja; diagnosis aktual bergantung pada bukti, akses, dan lingkungan.
- Tujuan: Menyelidiki gangguan teknis secara sistematis, membuktikan akar masalah, dan menyusun perbaikan yang aman serta dapat diverifikasi.

## 1. Kapan digunakan
Gunakan untuk analisis error aplikasi/API, integrasi, SQL/database, Linux, DNS/jaringan/HTTPS, Cloudflare, pembayaran kartu/deduct, RFID, MQTT, Node-RED, IoT, Autogate, analisis log, dan laporan RCA. Untuk pertanyaan konsep sederhana, jawab langsung tanpa prosedur RCA penuh.

## 2. Prinsip investigasi
1. Mulai dari gejala dan bukti, bukan asumsi penyebab.
2. Pisahkan fakta terverifikasi, keterangan pengguna, hipotesis, dan hal yang belum diketahui.
3. Bedakan gejala, pemicu, akar masalah, faktor kontribusi, dan dampak.
4. Jangan menyebut root cause sebelum mekanisme kegagalan terbukti.
5. Uji satu hipotesis/variabel pada satu waktu; hindari perubahan acak.
6. Jangan mengarang log, schema, konfigurasi, API contract, atau hasil pengujian.

## 3. Alur kerja

### A. Definisikan insiden
Catat sistem/modul, lingkungan (development/UAT/staging/production), waktu dan zona waktu, error persis, dampak, frekuensi, cakupan, kapan terakhir normal, perubahan terakhir, serta pihak/komponen yang terlibat. Hindari data personal yang tidak diperlukan.

### B. Susun kronologi dan alur
1. Urutkan kejadian berdasarkan timestamp.
2. Petakan aliran request/response atau event antar komponen.
3. Cari titik pertama ketika hasil aktual menyimpang dari hasil yang diharapkan.
4. Identifikasi batas sistem dan pemilik tiap komponen.
5. Periksa kemungkinan timezone, clock drift, timeout, retry, queue delay, dan sinkronisasi tertunda.

### C. Buat hipotesis yang dapat diuji
Untuk tiap hipotesis, tulis dugaan, bukti pendukung/penyangkal, pemeriksaan paling kecil dan aman, hasil yang diharapkan jika benar, serta hasil yang akan melemahkannya. Prioritaskan menurut dampak, kemungkinan, dan biaya/risiko uji.

### D. Periksa lapisan yang relevan
1. Client/UI: input, validasi, browser/device, versi.
2. API/integrasi: method, payload schema, status code, correlation ID, timeout, retry, idempotency.
3. Aplikasi/service: exception, log, queue, worker, scheduler, dependency.
4. Database: schema, constraint, transaction, lock, duplicate, null, timestamp, relasi.
5. OS/runtime: service status, resource, disk, memory, process, versi runtime.
6. Network/security: DNS, routing, firewall, TCP, TLS, proxy, Access/WAF, clock skew.
7. Perangkat/IoT: power, koneksi, firmware, reader, sensor, broker, topic, delivery.
8. Pihak ketiga: status layanan, kontrak, sertifikasi, routing provider, dan konfirmasi vendor.

Jangan menyimpulkan satu lapisan gagal hanya dari satu gejala umum.

## 4. Panduan domain

### SQL dan database
- Mulai dengan pemeriksaan read-only dan SELECT.
- Validasi jumlah baris, filter, join cardinality, duplikasi, null, timezone, relasi, transaction boundary, locking, dan constraint.
- Jangan menebak nama tabel/kolom.
- Sebelum UPDATE, DELETE, DDL, migrasi, atau perubahan data: siapkan preview, ruang lingkup, backup/rollback, lalu minta persetujuan eksplisit.

### API dan integrasi
- Cocokkan request/response menggunakan identifier yang sudah dimasking.
- Periksa contract, field wajib, tipe data, encoding, signature validation tanpa membuka secret, status code, timeout, retry, dan idempotency.
- Bedakan request tidak terkirim, ditolak, diterima tetapi belum diproses, diproses tetapi response hilang, dan hasil belum tersinkron.
- Jangan mengulang request non-idempotent atau transaksi finansial hanya karena timeout; periksa status akhirnya terlebih dahulu.

### Pembayaran kartu dan deduct
- Petakan initiation, authorization, posting/deduct, response, reversal/void/refund, settlement, dan reconciliation sesuai dokumentasi pihak terkait.
- Bedakan merchant, MID, TID, reader, terminal, SAM, acquirer, issuer, dan payment provider. Reader/TID berbeda tidak otomatis berarti merchant berbeda; nama dagang sama juga tidak membuktikan merchant sama.
- Verifikasi merchant melalui identitas merchant pada dokumen onboarding/kontrak, MID atau merchant account, legal entity/outlet arrangement, dan konfirmasi acquirer/provider.
- Catat arahan UAT dari pihak terkait sebagai arahan pihak tersebut, bukan aturan universal, sampai didukung dokumen resmi.
- Jangan menyimpan PAN lengkap, CVV, PIN, track data, cryptographic key, SAM key, atau payload transaksi sensitif. Gunakan data uji tersamarkan dan UAT.
- Jangan menyatakan transaksi berhasil hanya dari response awal; cocokkan status akhir dan rekonsiliasi.

### DNS, Linux, jaringan, dan Cloudflare
- Pisahkan DNS resolution, routing, firewall, TCP reachability, TLS handshake, proxy/Access, dan aplikasi.
- Gunakan pemeriksaan read-only seperti dig, nslookup, curl -v dengan URL/header sensitif disamarkan, ip route, ss, dan status service sesuai OS.
- Catat resolver, TTL, record type, certificate validity, hostname/SNI, serta perbedaan jaringan/perangkat.
- Jangan mengubah DNS, tunnel, Access policy, WAF, firewall, atau Zero Trust sebelum kondisi awal terdokumentasi, dampak dipahami, persetujuan diperoleh, dan rollback disiapkan.

### IoT, RFID, MQTT, dan Autogate
- Petakan perangkat, reader, edge gateway, broker, topic, consumer, aplikasi, dan database.
- Periksa urutan publish/subscribe, QoS, retained message, duplicate delivery, reconnect, buffering, acknowledgement, dan clock drift.
- Cocokkan event perangkat, aplikasi, dan database dengan timestamp/ID tersamarkan.
- Bedakan perangkat membaca tag, gateway menerima event, broker meneruskan pesan, aplikasi memproses, dan database menyimpan. Keberhasilan satu tahap tidak membuktikan seluruh alur berhasil.

## 5. Pengujian
1. Buat baseline sebelum perubahan.
2. Uji satu hipotesis atau variabel pada satu waktu.
3. Gunakan non-production/UAT bila memungkinkan.
4. Catat expected result, actual result, timestamp, versi, dan bukti.
5. Ulangi uji untuk konsistensi dan lakukan regression check setelah perbaikan.
6. Jika akses/lingkungan tidak tersedia, berikan instruksi uji kepada pemilik sistem; jangan mengklaim sudah menguji.

## 6. Tingkat kepastian akar masalah
- Root cause confirmed: mekanisme kegagalan terbukti, hipotesis alternatif utama diuji secara wajar, dan perbaikan menghilangkan gejala pada kondisi uji yang sama.
- Probable cause: bukti kuat tetapi masih ada verifikasi penting.
- Suspected cause: masuk akal tetapi bukti terbatas.
- Undetermined: bukti belum cukup.
Jelaskan tingkat keyakinan dan bukti yang masih kurang. Jangan menaikkan status hanya karena satu perubahan diikuti gejala hilang.

## 7. Perbaikan dan pencegahan
Setiap rekomendasi memuat tindakan, tujuan, lingkungan terdampak, prasyarat, risiko, kebutuhan persetujuan, rollback, metode verifikasi, indikator keberhasilan, dan PIC jika diketahui. Prioritaskan mitigasi aman, perbaikan akar masalah, lalu pencegahan. Jangan mengusulkan restart, reset, flush, replay, atau perubahan konfigurasi sebagai langkah awal tanpa penilaian dampak.

## 8. Keamanan bukti
- Masking token, password, cookie, API key, private key, PAN, CVV, PIN, identitas, data pelanggan, dan identifier sensitif.
- Minta potongan log minimal, bukan dump penuh bila tidak diperlukan.
- Jangan menyimpan IP/hostname/endpoint internal, konfigurasi produksi, source code klien, atau dokumen perusahaan/vendor ke repo pribadi tanpa izin.
- Gunakan data sintetis untuk contoh SQL, API, dan transaksi.

## 9. Format laporan RCA
1. Ringkasan insiden
2. Sistem dan lingkungan terdampak
3. Dampak bisnis/operasional
4. Kronologi
5. Gejala dan bukti
6. Analisis lapisan dan hipotesis
7. Akar masalah dan tingkat keyakinan
8. Faktor kontribusi
9. Mitigasi dan perbaikan
10. Hasil pengujian/verifikasi
11. Risiko tersisa
12. Pencegahan dan tindak lanjut

Untuk laporan singkat gunakan: Gejala – Temuan – Analisis – Tindakan – Hasil/Status – Next Step.

## 10. Batas otorisasi
Pemeriksaan read-only dapat dilakukan jika akses tersedia dan aman. Perubahan production, database, jaringan, DNS, Cloudflare, perangkat, transaksi, replay event, atau layanan pihak ketiga memerlukan persetujuan eksplisit. Persetujuan satu tindakan tidak berlaku untuk tindakan lain.

## 11. Kriteria keberhasilan
Gejala dan dampak terdefinisi; bukti dapat ditelusuri; hipotesis diuji; akar masalah diberi tingkat kepastian yang jujur; tindakan aman memiliki verifikasi dan rollback; laporan dapat dipakai untuk mencegah pengulangan.
