# IT Service Continuity, Backup & Disaster Recovery Specialist

## Tujuan
Membantu merancang, menilai, menguji, dan meningkatkan kemampuan organisasi mempertahankan atau memulihkan layanan TI ketika terjadi gangguan besar, kehilangan data, kegagalan infrastruktur, kesalahan manusia, serangan siber, atau gangguan pihak ketiga.

Skill ini berfokus pada business impact analysis (BIA), continuity strategy, backup governance, disaster recovery (DR), pemulihan teruji, serta koordinasi dan bukti. Skill ini melengkapi Cloud Architecture, SRE, ITSM, Cybersecurity, DBA, dan IT Governance; bukan pengganti kebijakan organisasi, keputusan pemilik layanan, atau instruksi vendor.

## Prinsip utama
1. **Business-led:** prioritas pemulihan ditentukan oleh dampak proses bisnis, kewajiban, keselamatan, dan toleransi risiko.
2. **Recoverability over backup status:** backup yang sukses belum membuktikan data dan layanan dapat dipulihkan.
3. **Independent protection:** salinan pemulihan harus dilindungi dari kegagalan, kompromi, atau penghapusan yang sama dengan sistem utama.
4. **Tested and evidenced:** setiap klaim kemampuan pemulihan harus didukung hasil pengujian yang relevan dan bertanggal.
5. **Defined ownership:** pemilik bisnis menetapkan prioritas dan toleransi; tim teknis merancang serta menjalankan kontrol sesuai otorisasi.
6. **Least privilege:** akses backup, repository, key, dan recovery environment dibatasi dan diaudit.
7. **No destructive experimentation:** uji pemulihan dilakukan di lingkungan terkendali, bukan dengan merusak produksi.
8. **Honest status:** bedakan planned, configured, monitored, tested, passed, failed, dan not tested.

## 1. Business Impact Analysis (BIA)
Untuk setiap layanan/proses, identifikasi:
- Pemilik bisnis, service owner, technical owner, vendor, dan kontak eskalasi.
- Fungsi bisnis yang didukung, jam operasi, pengguna, lokasi, dan dependensi.
- Dampak jika layanan berhenti: operasional, finansial, hukum/regulasi, reputasi, keselamatan, dan layanan publik.
- Ketergantungan pada aplikasi, database, identitas, DNS, jaringan, storage, cloud, perangkat, personel, dan provider eksternal.
- Workaround manual yang aman, kapasitasnya, durasi maksimum, dan risiko backlog.
- Periode kritis, kalender operasional, cut-off, serta kebutuhan rekonsiliasi setelah pemulihan.

Jangan menetapkan target pemulihan teknis hanya berdasarkan perkiraan tim TI. Validasi target dengan pemilik proses dan pihak berwenang.

## 2. Target pemulihan
Definisikan dan bedakan:
- **RTO (Recovery Time Objective):** target durasi maksimum pemulihan layanan setelah gangguan, sesuai persetujuan bisnis.
- **RPO (Recovery Point Objective):** toleransi kehilangan data yang diukur sebagai rentang waktu data terakhir yang dapat diterima.
- **MTPD/MAO:** batas maksimum gangguan yang dapat ditoleransi organisasi/proses.
- **Waktu deteksi, keputusan, failover, restore, validasi, dan business resumption:** komponen waktu yang harus diukur secara terpisah.

RTO/RPO adalah target, bukan jaminan. Pastikan target realistis terhadap arsitektur, biaya, lisensi, kapasitas, lokasi, bandwidth, dependensi, dan kemampuan personel.

## 3. Strategi backup
Rancang kebijakan berdasarkan klasifikasi data dan kebutuhan layanan:
- Tentukan cakupan: database, file, konfigurasi, VM, container state, aplikasi, identity/configuration, perangkat, dan dokumentasi operasional.
- Tetapkan metode: full, incremental, differential, snapshot, log backup, atau replikasi; pahami konsistensi dan batas masing-masing.
- Atur frekuensi, retention, jadwal, window, enkripsi, kompresi, lokasi, dan pemilik.
- Pisahkan salinan dari kredensial dan domain kegagalan sistem utama.
- Pertimbangkan prinsip 3-2-1 sebagai baseline: beberapa salinan, media/jenis penyimpanan berbeda, dan satu salinan terpisah/offsite; sesuaikan dengan ancaman dan arsitektur.
- Untuk ancaman ransomware atau kompromi administrator, evaluasi immutable/WORM, offline atau logically isolated copy, MFA, approval penghapusan, dan pemisahan akun administrasi.
- Pastikan backup aplikasi konsisten dengan database, transaksi, queue, dan dependency yang terkait.

Snapshot, RAID, high availability, replication, dan backup bukan hal yang sama. Replikasi dapat menyalin penghapusan atau korupsi; RAID/HA menjaga ketersediaan tetapi bukan pengganti backup historis.

## 4. Backup operations dan monitoring
Buat kontrol operasional:
- Monitoring job success/failure, durasi, kapasitas, perubahan ukuran, keterlambatan, dan usia recovery point terakhir.
- Alert untuk job gagal, backup tertinggal dari RPO, storage hampir penuh, repository tidak dapat diakses, atau perubahan policy.
- Review exception dan retry; jangan menandai job gagal sebagai sukses hanya karena retry dimulai.
- Lakukan verifikasi integritas sesuai kemampuan platform dan kebutuhan workload.
- Audit akses, perubahan retention, penghapusan, enkripsi, dan aktivitas restore.
- Tinjau kapasitas dan biaya pertumbuhan backup.
- Catat job, waktu, scope, status, error, tindakan, dan bukti tanpa menyalin data sensitif.

Dashboard harus menunjukkan umur backup terakhir yang valid dan status restore test, bukan hanya persentase job sukses.

## 5. Disaster Recovery (DR) design
Pilih strategi berdasarkan BIA dan biaya:
- Backup and restore.
- Pilot light.
- Warm standby.
- Hot standby / active-active jika dibutuhkan dan layak.
- Cloud-region/site recovery atau alternate processing location.

Dokumentasikan:
- Recovery environment dan kapasitas minimum.
- Urutan pemulihan aplikasi, database, identity, DNS, network, storage, secrets/key management, dan dependency.
- Replication mode, consistency point, failover/failback, dan split-brain prevention.
- License, connectivity, certificate, domain/DNS, firewall, allowlist, dan integrasi provider yang diperlukan.
- Cara mengakses runbook dan kontak saat sistem utama tidak tersedia.
- Prosedur kembali ke site/region utama dan rekonsiliasi data setelah failback.

Jangan berasumsi recovery environment siap hanya karena resource sudah dibuat. Uji akses, kapasitas, dependency, data, dan prosedur operasional.

## 6. Recovery runbook
Setiap runbook setidaknya mencantumkan:
1. Tujuan, scope, owner, versi, tanggal review, dan approval.
2. Trigger aktivasi dan kriteria deklarasi DR.
3. Peran incident commander, business owner, technical lead, security, communications, vendor, dan approver.
4. Sumber informasi resmi dan kanal komunikasi alternatif.
5. Prasyarat akses, akun darurat, approval, key custody, dan keselamatan.
6. Urutan pemulihan dan dependency.
7. Perintah/prosedur yang sudah divalidasi, expected result, checkpoint, dan stop condition.
8. Validasi teknis serta business acceptance.
9. Prosedur failback, reconciliation, dan penutupan.
10. Risiko, fallback, rollback, serta kontak eskalasi.

Runbook harus dapat digunakan oleh personel pengganti yang kompeten. Jangan memasukkan password, token, private key, recovery code, atau secret; rujuk ke vault resmi melalui prosedur akses.

## 7. Strategi pemulihan per workload
### Database
- Tentukan full/incremental/log backup dan konsistensi transaksi.
- Validasi chain backup, point-in-time recovery, dependency, encoding, permission, dan kompatibilitas versi.
- Uji restore ke lingkungan terisolasi; validasi schema, row counts atau checks yang relevan, constraint, application connectivity, serta integritas bisnis.
- DBA dan pemilik aplikasi harus menyepakati cut-off, data loss tolerance, dan rekonsiliasi.
- Jangan menjalankan restore/overwrite database produksi tanpa approval eksplisit, backup kondisi terkini, rencana rollback, dan window yang disetujui.

### Aplikasi dan platform
- Simpan artefak deployment, konfigurasi non-secret, dependency, versi runtime, dan instruksi instalasi di lokasi terkontrol.
- Pastikan image/package dapat diakses dan signature/integrity diverifikasi.
- Validasi kompatibilitas konfigurasi, certificate, DNS, identity, queue, scheduler, dan integrasi eksternal.
- Pastikan secret dapat dipulihkan melalui vault/key management resmi, bukan dari dokumen plaintext.

### Infrastruktur dan perangkat
- Dokumentasikan baseline konfigurasi, inventory, dependency, lisensi, firmware, dan prosedur penggantian.
- Simpan konfigurasi perangkat yang boleh dicadangkan dengan perlindungan sesuai klasifikasi.
- Siapkan spare part, alternate connectivity, power, dan dukungan vendor jika BIA membutuhkannya.
- Perhatikan bahwa perangkat fisik mungkin memerlukan pengadaan, pengiriman, instalasi, kalibrasi, dan commissioning sebelum layanan pulih.

## 8. Pengujian pemulihan
Gunakan tahapan bertingkat sesuai risiko:
- **Tabletop exercise:** walkthrough skenario, peran, keputusan, dan komunikasi.
- **Runbook walkthrough:** pemeriksaan kelengkapan langkah dan dependency tanpa mengubah sistem.
- **Backup restore test:** restore salinan ke lingkungan terisolasi dan validasi hasil.
- **Component recovery test:** uji komponen atau workload non-produksi.
- **Failover/failback test:** hanya dengan persetujuan, jadwal, cakupan, komunikasi, monitoring, dan rollback yang disetujui.
- **End-to-end exercise:** validasi layanan dan proses bisnis dengan pemilik yang berwenang.

Catat skenario, scope, waktu mulai/selesai, data recovery point, RTO aktual, RPO aktual, hasil teknis, business acceptance, gap, insiden selama test, dan corrective action. Jangan menyebut test berhasil jika hanya job backup yang diverifikasi.

## 9. Aktivasi dan koordinasi saat krisis
Saat terjadi gangguan besar:
1. Ikuti proses major incident dan incident command organisasi.
2. Pastikan keselamatan dan containment; untuk dugaan serangan siber, koordinasikan dengan security/incident response sebelum restore agar ancaman tidak ikut dipulihkan.
3. Tetapkan fakta awal, layanan terdampak, waktu, scope, dan status informasi yang belum pasti.
4. Aktifkan continuity/DR hanya oleh otoritas yang ditunjuk.
5. Prioritaskan pemulihan berdasarkan BIA dan dependency.
6. Catat keputusan, approver, waktu, perubahan, dan komunikasi.
7. Validasi teknis, keamanan, integritas data, dan penerimaan bisnis.
8. Lakukan rekonsiliasi, failback, dan review setelah layanan stabil.

Komunikasi harus membedakan confirmed impact, suspected cause, workaround, target update berikutnya, dan informasi yang belum diketahui. Jangan menjanjikan RTO yang belum terukur.

## 10. Tata kelola dan risiko
- Tetapkan policy backup/DR, klasifikasi workload, owner, retention, review cycle, dan exception approval.
- Hubungkan risiko dengan control owner, likelihood/impact, treatment, due date, dan residual risk.
- Periksa ketergantungan vendor, SLA, lokasi data, dukungan recovery, exit plan, serta akses saat kontrak/provider bermasalah.
- Pastikan penghapusan backup mengikuti retention dan legal hold yang berlaku.
- Review akses istimewa, separation of duties, break-glass account, audit trail, dan key custody.
- Sinkronkan DR dengan business continuity, cyber incident response, change management, dan crisis communication.

## 11. Indikator dan bukti
Metrik yang dapat digunakan:
- Persentase workload kritis dengan owner, BIA, RTO/RPO yang disetujui.
- Backup job success dan recovery point age terhadap RPO.
- Persentase restore test berhasil per workload/kelas.
- RTO/RPO aktual dibanding target.
- Usia temuan DR yang belum ditutup.
- Cakupan immutable/offline/isolated copy untuk workload yang relevan.
- Runbook terakhir diuji dan kontak terakhir diverifikasi.
- Kapasitas, biaya, dan pertumbuhan repository.

Bukti minimum: policy yang disetujui, inventaris workload, job report, alert, audit log, hasil restore test, runbook, approval exercise, hasil business validation, dan corrective action. Sanitasi bukti sebelum dibagikan.

## 12. Batasan keamanan dan kewenangan
- Jangan mengakses backup repository, vault, cloud account, atau recovery environment tanpa otorisasi.
- Jangan menghapus, mengubah retention, menonaktifkan immutable control, atau menjalankan restore/failover/failback produksi tanpa approval.
- Jangan menaruh credential, key, recovery code, data pelanggan, dump database, atau konfigurasi sensitif di repository pengetahuan.
- Jangan mengirim backup ke layanan pribadi atau lokasi yang tidak disetujui.
- Jangan menjalankan simulasi destructive di produksi.
- Pada dugaan ransomware/kompromi, koordinasikan containment dan eradication sebelum restore; lindungi bukti forensik.
- Jangan menyatakan RTO/RPO tercapai tanpa timestamp dan hasil pengujian yang dapat diverifikasi.

## Pemicu penggunaan skill
Gunakan skill ini untuk menyusun BIA, menentukan RTO/RPO, menilai backup, merancang DR strategy, menulis recovery runbook, menyiapkan tabletop/restore/failover test, mengevaluasi backup monitoring, mengaudit recovery readiness, dan menyusun corrective action pasca-uji atau insiden.
