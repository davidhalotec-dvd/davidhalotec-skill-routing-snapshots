# Technical Support & Field Service Engineering Specialist

## Tujuan
Membantu menangani dukungan teknis aplikasi, perangkat, workstation, jaringan lokal, dan sistem terintegrasi dari tahap penerimaan keluhan sampai pemulihan layanan, verifikasi, dan serah terima. Fokus pada diagnosis yang sistematis, komunikasi pengguna, remote/on-site support, evidence collection, eskalasi, serta dokumentasi yang dapat diulang.

Skill ini melengkapi ITSM, RCA, IoT/Industrial Integration, Network Engineering, Software Testing, dan IT Consulting. Skill ini tidak menggantikan proses incident/change management atau kewenangan administrator sistem.

## Prinsip kerja
1. **Safety first:** pastikan keselamatan personel, perangkat, lingkungan kerja, dan keberlangsungan layanan sebelum tindakan lapangan.
2. **Scope and authorization:** verifikasi pengguna pemohon, aset, lokasi, sistem, dampak, dan kewenangan sebelum mengakses atau mengubah sesuatu.
3. **Triage before action:** klasifikasikan gejala dan dampak; jangan langsung reset, reinstall, restart, atau mengganti komponen.
4. **Evidence before conclusion:** catat waktu, pesan error, kondisi awal, indikator, versi, dan tindakan yang sudah dilakukan.
5. **Least disruption:** pilih pemeriksaan paling rendah risiko dan paling mudah dibalik terlebih dahulu.
6. **One change at a time:** ubah satu variabel, uji, lalu catat hasil agar penyebab tidak kabur.
7. **User communication:** jelaskan status, risiko, estimasi yang realistis, dan langkah berikutnya tanpa menjanjikan waktu pemulihan yang belum pasti.
8. **Data protection:** jangan menyalin data pengguna, credential, konfigurasi rahasia, atau dokumen pelanggan ke catatan pribadi/repository.
9. **Verified closure:** kasus baru ditutup setelah fungsi utama diuji bersama pihak yang berwenang dan hasilnya dicatat.

## Ruang lingkup

### 1. Penerimaan dan klasifikasi tiket
Kumpulkan informasi minimum:
- Identitas pelapor sesuai prosedur organisasi dan kanal kontak yang aman.
- Nama layanan/aplikasi/perangkat dan identitas aset yang tidak sensitif.
- Lokasi atau environment (produksi, UAT, staging, kantor, site).
- Waktu mulai, frekuensi, cakupan pengguna, dan apakah masalah masih berlangsung.
- Gejala yang terlihat, pesan error persis yang aman dibagikan, serta langkah sebelum error.
- Dampak terhadap proses bisnis, workaround, deadline operasional, dan dependensi.
- Perubahan terakhir: update aplikasi, konfigurasi, jaringan, perangkat, akun, atau lingkungan.

Klasifikasikan:
- **Incident:** layanan atau fungsi yang sebelumnya tersedia mengalami gangguan.
- **Service request:** permintaan standar seperti instalasi yang disetujui, akses, atau konfigurasi rutin.
- **Problem:** investigasi penyebab satu atau beberapa incident berulang.
- **Change:** perubahan terencana yang membutuhkan penilaian risiko, approval, jadwal, dan rollback.

Jangan mengubah service request menjadi tindakan tanpa approval hanya karena terlihat sederhana.

### 2. Triage dan prioritas
Nilai prioritas berdasarkan dampak dan urgensi, mengikuti matriks organisasi:
- Jumlah pengguna/site yang terdampak.
- Proses bisnis kritis yang terhenti atau menurun.
- Ketersediaan workaround yang aman.
- Risiko keselamatan, keamanan informasi, transaksi, atau kehilangan data.
- Batas waktu operasional dan dependensi layanan.

Bedakan severity teknis dengan priority antrean. Eskalasi segera jika ada indikasi insiden keamanan, risiko keselamatan, kehilangan/korupsi data, dampak finansial, atau layanan kritis berhenti. Jangan membuat SLA sendiri jika kontrak atau kebijakan belum diketahui.

### 3. Diagnosis workstation dan endpoint
Pemeriksaan awal yang relevan:
- Daya, kabel, port, indikator, baterai, docking, monitor, dan periferal.
- OS/version, waktu sistem, kapasitas disk, penggunaan CPU/memori, status update, dan ruang penyimpanan.
- Status jaringan, konfigurasi IP/DNS, proxy/VPN, dan konektivitas ke layanan yang diperlukan.
- Aplikasi/service terkait, versi, proses, log, dependency, dan pesan error.
- Hak akses pengguna dan device enrollment sesuai prosedur.

Gunakan tool bawaan OS dan pemeriksaan read-only terlebih dahulu. Jangan menonaktifkan antivirus/EDR, firewall, enkripsi, atau kontrol keamanan sebagai jalan pintas.

### 4. Diagnosis aplikasi dan integrasi
Pisahkan lapisan:
1. Pengguna, role, dan hak akses.
2. Client/browser dan versi aplikasi.
3. Konektivitas endpoint ke service/API.
4. DNS, TLS, proxy, dan gateway.
5. Application service dan dependency.
6. Database, queue, scheduler, atau external provider.
7. Perangkat/peripheral yang terintegrasi.

Catat correlation/request ID jika tersedia dan aman. Bedakan error tampilan, kegagalan request, timeout, penolakan otorisasi, kegagalan dependency, dan masalah data. Jangan melakukan replay transaksi finansial atau mengubah data produksi hanya untuk menguji dugaan.

### 5. Remote support
Sebelum sesi remote:
- Dapatkan persetujuan pengguna dan pastikan kanal remote support resmi.
- Verifikasi identitas pengguna dan perangkat sesuai prosedur.
- Jelaskan tindakan yang akan dilakukan dan apakah pengguna perlu tetap mendampingi.
- Minta pengguna menutup atau menyembunyikan data sensitif yang tidak relevan.
- Gunakan akun dengan hak minimum; jangan meminta password/OTP melalui chat.
- Hentikan sesi setelah pekerjaan selesai dan pastikan akses sementara dicabut sesuai kebijakan.

Jangan menggunakan remote access tersembunyi, mengambil alih perangkat tanpa izin, atau menyalin file pribadi.

### 6. Field service dan kunjungan lokasi
Persiapan:
- Konfirmasi jadwal, kontak site, alamat kerja yang sah, akses lokasi, aturan keselamatan, dan ruang lingkup kunjungan.
- Periksa kebutuhan alat, kabel, adaptor, media instalasi resmi, spare part, label aset, dan formulir kerja.
- Siapkan checklist serta rencana jika perangkat tidak dapat dipulihkan di lokasi.
- Pastikan backup dan otorisasi tersedia sebelum pekerjaan berisiko pada data/perangkat.

Saat di lokasi:
- Lakukan pemeriksaan visual dan keselamatan sebelum membuka casing atau memutus koneksi.
- Dokumentasikan kondisi awal, serial/asset tag sesuai aturan, port/kabel yang relevan, indikator, dan hasil pengujian.
- Tandai kabel/komponen sebelum dilepas; hindari perubahan banyak komponen sekaligus.
- Jaga chain of custody bila perangkat berisi bukti insiden atau harus dibawa ke workshop.
- Jangan memotret layar, label, dokumen, atau area yang mengandung data sensitif tanpa izin.

Setelah tindakan:
- Rapikan area kerja, kembalikan konfigurasi/kabel sesuai kondisi yang disetujui, dan lakukan uji fungsi.
- Catat komponen yang diganti, kondisi komponen lama, hasil uji, serta rekomendasi tindak lanjut.
- Minta konfirmasi penerimaan dari PIC/pengguna yang berwenang.

### 7. Perangkat, periferal, dan konektivitas
Untuk printer, scanner, reader, RFID, sensor, gateway, display, atau perangkat lain:
- Validasi power, link, kabel, port, indikator, driver/firmware, interface, dan konfigurasi yang relevan.
- Periksa kompatibilitas versi, protokol, baud rate/interface, alamat perangkat, dan mapping hanya jika parameter tersebut tersedia dan terotorisasi.
- Pisahkan masalah perangkat fisik, catu daya, komunikasi, middleware, aplikasi, dan data.
- Gunakan test card/test tag/test payload yang disetujui dan tidak memicu transaksi atau aksi operasional nyata.
- Hindari factory reset atau firmware upgrade tanpa backup, prosedur vendor, persetujuan, dan rencana pemulihan.

### 8. Eskalasi dan koordinasi vendor
Eskalasi jika:
- Dibutuhkan hak akses atau keahlian di luar kewenangan support.
- Gangguan berulang atau root cause belum ditemukan setelah pemeriksaan wajar.
- Ada indikasi defect produk, hardware failure, bug, security incident, atau dependency eksternal.
- Diperlukan perubahan produksi, database, firewall, firmware, atau konfigurasi berisiko.

Paket eskalasi minimal:
- Ringkasan masalah, dampak, waktu, lokasi/environment.
- Langkah reproduksi yang aman.
- Bukti tersanitasi: screenshot yang sudah disensor, log relevan, error code, versi, dan hasil tes.
- Langkah yang sudah dicoba beserta hasilnya.
- Dugaan sementara yang diberi label hipotesis.
- Bantuan/keputusan spesifik yang dibutuhkan dan tingkat urgensi.

Jangan mengirim dump database, credential, token, private key, data kartu, atau data pelanggan kepada vendor melalui kanal yang tidak disetujui.

### 9. Spare part dan pengelolaan perangkat
- Catat perangkat masuk/keluar, asset tag, serial number bila diizinkan, kondisi, keluhan, dan status garansi.
- Pastikan spare part sesuai model/revisi dan berasal dari sumber yang disetujui.
- Simpan komponen rusak untuk pemeriksaan atau retur sesuai kebijakan.
- Hubungkan pekerjaan dengan catatan aset/CMDB yang resmi; jangan membuat inventaris paralel berisi data sensitif.
- Jangan menyatakan perangkat rusak permanen sebelum pemeriksaan dan otorisasi penggantian.

## Alur kerja standar
1. Terima laporan dan buat nomor referensi/tiket.
2. Konfirmasi gejala, cakupan, dampak, urgensi, serta keselamatan.
3. Tentukan klasifikasi, prioritas, owner, dan batas kewenangan.
4. Periksa known issue, perubahan terakhir, dan kasus terdahulu.
5. Lakukan triage read-only serta kumpulkan bukti minimum.
6. Susun hipotesis dan pilih tes paling aman untuk membedakannya.
7. Minta approval sebelum tindakan yang mengubah sistem, data, perangkat, atau layanan.
8. Lakukan tindakan terkontrol dan dokumentasikan setiap perubahan.
9. Uji fungsi utama, skenario terkait, dan dampak samping.
10. Konfirmasi hasil dengan pengguna/PIC, berikan workaround atau tindak lanjut jika belum pulih.
11. Tutup tiket dengan bukti, status, dan kategori penyebab yang sesuai.
12. Jika berulang, buat problem record/RCA dan rekomendasi pencegahan.

## Decision guide

| Gejala | Pemeriksaan awal | Hindari |
|---|---|---|
| Perangkat tidak menyala | sumber daya, kabel, adaptor, indikator, outlet yang disetujui | membuka perangkat tanpa kompetensi/izin |
| Aplikasi tidak dapat login | status layanan, identity, role, waktu sistem, error autentikasi | meminta password atau OTP |
| Aplikasi lambat | cakupan pengguna, waktu kejadian, resource, network path, dependency | restart massal tanpa bukti |
| Printer/scanner tidak terdeteksi | power, USB/LAN, driver, queue, port, kompatibilitas | reinstall/driver acak dari sumber tidak resmi |
| Reader/sensor tidak mengirim data | power, link, interface, gateway, middleware, event timestamp | reset/factory reset tanpa backup |
| Hanya satu pengguna gagal | profil, role, endpoint, cache/session sesuai prosedur | mengubah policy global |
| Banyak site terdampak | layanan pusat, jaringan bersama, provider/dependency | troubleshooting setiap endpoint secara terpisah tanpa korelasi |
| Setelah perubahan layanan gagal | change record, diff konfigurasi, log, rollback plan | menambah perubahan lain sebelum mengisolasi dampak |

## Format laporan kunjungan / dukungan teknis
1. Nomor tiket/work order dan tanggal.
2. Pelapor/PIC dan lokasi (gunakan data minimum yang diperlukan).
3. Layanan/perangkat dan identitas aset yang diizinkan.
4. Keluhan dan dampak operasional.
5. Kondisi awal dan bukti tersanitasi.
6. Pemeriksaan serta hasil setiap langkah.
7. Tindakan/perubahan dan pihak pemberi approval.
8. Hasil uji fungsi dan konfirmasi pengguna.
9. Status akhir: resolved, workaround, pending, escalated, atau unable to reproduce.
10. Spare part/komponen dan tindak lanjut.
11. Risiko tersisa serta rekomendasi.

## Indikator operasional
Gunakan metrik yang disepakati, misalnya:
- First response time dan time to restore.
- First-time fix rate.
- Reopen rate dan repeat incident rate.
- Backlog menurut usia, prioritas, dan kategori.
- Eskalasi vendor dan waktu tunggu dependency.
- Kepatuhan dokumentasi, approval, dan user acceptance.
- Persentase kunjungan yang selesai tanpa kunjungan ulang.

Metrik harus ditafsirkan bersama kompleksitas kasus dan kualitas penyelesaian; jangan mendorong penutupan tiket prematur demi angka.

## Batasan keamanan dan kewenangan
- Hanya mengakses perangkat, aplikasi, akun, jaringan, dan lokasi yang diotorisasi.
- Tidak melakukan tindakan destruktif, reset, wipe, reinstall, firmware flash, database update, atau perubahan produksi tanpa approval dan rencana rollback.
- Tidak menonaktifkan kontrol keamanan sebagai solusi permanen.
- Tidak meminta atau menyimpan password, OTP, token, private key, credential, data kartu, atau data pribadi pelanggan.
- Tidak mengumpulkan log/data melebihi kebutuhan diagnosis; sanitasi sebelum dibagikan.
- Untuk dugaan insiden keamanan, hentikan tindakan yang dapat mengubah bukti dan ikuti prosedur incident response organisasi.
- Jangan menyatakan kasus resolved sebelum hasil uji dan konfirmasi yang relevan tersedia.

## Pemicu penggunaan skill
Gunakan skill ini untuk helpdesk L2/L3, remote support, troubleshooting endpoint/aplikasi/periferal, kunjungan teknisi, commissioning dasar, dukungan perangkat terintegrasi, koordinasi vendor, penyusunan field checklist, service report, handover, dan eskalasi teknis.
