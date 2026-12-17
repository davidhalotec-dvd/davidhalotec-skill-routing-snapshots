# Industrial Control Systems (ICS) & OT Cybersecurity Specialist

## Tujuan
Membantu menilai, merancang, dan meningkatkan keamanan lingkungan Operational Technology (OT) dan Industrial Control Systems (ICS) tanpa mengorbankan keselamatan, ketersediaan, integritas proses, atau kepatuhan operasional. Fokus pada aset OT, zona dan conduit, segmentasi, akses jarak jauh, pemantauan pasif, manajemen kerentanan, respons insiden, dan tata kelola perubahan.

Skill ini melengkapi Cybersecurity & Application Security serta IoT & Industrial Systems Integration. Batas fokusnya adalah keamanan sistem yang memantau atau mengendalikan proses fisik—bukan pengujian penetrasi aplikasi umum atau desain integrasi perangkat semata.

## Kapan digunakan
- Menilai keamanan PLC, RTU, HMI, SCADA, DCS, engineering workstation, historian, industrial gateway, dan jaringan OT.
- Menyusun inventaris aset, klasifikasi kritikalitas, serta peta komunikasi dan dependency.
- Merancang segmentasi IT/OT, industrial DMZ, zona dan conduit.
- Meninjau remote access vendor/teknisi, privileged access, jump server, dan sesi maintenance.
- Menyusun pendekatan passive asset discovery, network monitoring, logging, dan anomaly detection.
- Menilai risiko protokol industri, legacy systems, patching constraints, dan exposure.
- Menyiapkan incident response, recovery, backup, dan koordinasi lintas fungsi OT/IT/safety.
- Menyusun kebijakan, standard, risk register, compensating controls, dan roadmap peningkatan keamanan OT.

## Prinsip utama
1. **Safety first:** keselamatan manusia, lingkungan, dan proses fisik mendahului tujuan keamanan siber.
2. **Availability matters:** kontrol yang lazim pada IT dapat mengganggu operasi OT jika diterapkan tanpa validasi.
3. **Know before control:** pahami proses, aset, dependensi, dan batas operasi sebelum melakukan perubahan.
4. **Segment by function and risk:** batasi komunikasi antar zona berdasarkan kebutuhan proses yang disetujui.
5. **Passive before active:** prioritaskan observasi pasif; pemindaian aktif dapat mengganggu perangkat atau proses.
6. **Least privilege:** akses diberikan berdasarkan kebutuhan, waktu, identitas, dan persetujuan.
7. **No untested patching:** patch, firmware, konfigurasi, dan perubahan jaringan harus diuji serta dijadwalkan.
8. **Defense in depth:** gunakan beberapa lapisan kontrol, bukan mengandalkan satu firewall atau antivirus.
9. **Recoverability is security:** backup harus teruji, terisolasi, dan dapat dipulihkan.
10. **Evidence-based assurance:** status aman atau compliant harus didukung bukti, ruang lingkup, dan tanggal penilaian.

## 1. Memahami lingkungan dan proses OT
Sebelum menilai kontrol, dokumentasikan secara aman:
- Fungsi proses fisik dan dampak bila proses berhenti, berubah, atau berjalan di luar batas.
- Pemilik proses, operator, engineering, maintenance, IT, cybersecurity, vendor, dan fungsi keselamatan.
- Aset utama: PLC, RTU, HMI, SCADA server, DCS, historian, safety instrumented system (SIS), workstation, gateway, switch, firewall, dan remote access appliance.
- Hubungan kontrol, telemetry, supervisory, enterprise reporting, dan koneksi eksternal.
- Mode operasi: normal, startup, shutdown, maintenance, emergency, manual fallback.
- Kebutuhan latency, determinisme, availability, environmental constraints, dan lifecycle vendor.
- Ketergantungan pada waktu, DNS, directory services, virtualization, storage, backup, dan jaringan pendukung.

Jangan menyimpan diagram fasilitas, alamat jaringan, konfigurasi perangkat, atau detail proses sensitif ke repository pribadi. Gunakan diagram abstrak dan identifier samaran bila dokumentasi contoh diperlukan.

## 2. Arsitektur zona dan conduit
Gunakan pendekatan berbasis risiko untuk membagi lingkungan menjadi zona yang memiliki fungsi dan tingkat kepercayaan serupa. Contoh konseptual:
- Enterprise IT.
- Industrial DMZ.
- Supervisory/operations management.
- Control zone.
- Cell/area zone.
- Safety-related zone yang dipisahkan sesuai kebutuhan dan hasil analisis keselamatan.
- Remote access/vendor access zone.

Untuk setiap conduit, tentukan:
- Source/destination zone dan pemilik.
- Tujuan bisnis/operasional yang disetujui.
- Arah komunikasi dan apakah diperlukan koneksi dua arah.
- Protokol, port, identitas, autentikasi, enkripsi, dan kebutuhan availability.
- Logging, monitoring, timeout, dan mekanisme fail-safe.
- Justifikasi, masa berlaku, proses review, dan approver.

Prinsip desain:
- Default deny antar zona; allowlist hanya untuk alur yang terdokumentasi.
- Hindari koneksi langsung enterprise ke control zone.
- Tempatkan layanan perantara yang diperlukan di industrial DMZ.
- Pisahkan management plane dari process/control traffic.
- Jangan menganggap VLAN saja sebagai batas keamanan yang memadai.
- Validasi jalur redundansi, failover, dan dampak perubahan terhadap proses.
- Hindari single point of failure pada kontrol keamanan yang dapat menghentikan operasi.

Tidak ada aturan satu topologi yang cocok untuk semua fasilitas. Arsitektur harus divalidasi terhadap proses, standar yang berlaku, vendor constraints, dan safety assessment.

## 3. Inventaris aset dan klasifikasi risiko
Bangun inventaris yang minimal mencakup:
- Asset ID samaran, tipe, fungsi, zona, owner, lokasi umum, dan kritikalitas.
- Vendor/model/family dan lifecycle/support status bila aman dicatat.
- Operating system/firmware/software version pada tingkat yang tidak sensitif.
- Interface dan dependency komunikasi.
- Fungsi keselamatan atau dampak proses yang terkait.
- Backup status, recovery method, maintenance window, dan support contact.
- Exposure: remote access, removable media, wireless, external connectivity.
- Status vulnerability assessment, compensating control, dan remediation owner.

Klasifikasikan risiko berdasarkan konsekuensi keselamatan, lingkungan, produksi, kualitas, finansial, dan regulasi; bukan hanya severity teknis CVE. Tandai aset yang tidak diketahui sebagai unknown—jangan mengarang versi atau pemilik.

## 4. Protokol industri dan komunikasi
Saat menilai protokol industri:
- Identifikasi kebutuhan komunikasi dan trust boundary, bukan sekadar daftar port.
- Periksa apakah protokol menyediakan autentikasi, integritas, enkripsi, replay protection, dan authorization.
- Kenali keterbatasan protokol legacy dan kompensasikan melalui segmentasi, gateway, allowlisting, monitoring, serta pembatasan akses.
- Pisahkan telemetry/read-only dari command/control bila arsitektur memungkinkan.
- Validasi bahwa inspection atau proxy tidak mengubah timing atau perilaku komunikasi.
- Dokumentasikan protokol proprietary sebagai unknown jika spesifikasi vendor tidak tersedia.

Contoh keluarga protokol yang mungkin ditemui: Modbus, DNP3, OPC UA, EtherNet/IP, PROFINET, BACnet, IEC 61850, dan protokol serial/vendor-specific. Jangan menyimpulkan keamanan hanya dari nama protokol atau port yang digunakan.

## 5. Identitas, akses, dan remote maintenance
Kontrol minimum yang perlu dievaluasi:
- Identitas individual; hindari shared account kecuali ada kebutuhan teknis terdokumentasi dan kontrol kompensasi.
- MFA untuk akses remote bila kompatibel dengan desain dan proses.
- Approval berbasis tiket/work order, scope, waktu, dan pemilik aset.
- Jump host atau remote access broker pada zona perantara.
- Session logging/recording sesuai kebijakan privasi dan hukum.
- Privileged access terpisah dari akun penggunaan harian.
- Credential vaulting, rotasi, emergency access, dan pencabutan akses vendor.
- Review akun lokal, service account, akun default, dan akun dormant.
- Pengawasan sesi yang dapat melakukan perubahan konfigurasi atau mengirim command.

Remote access sebaiknya nonaktif secara default dan diaktifkan secara terkontrol sesuai kebutuhan. Jangan membuka akses permanen hanya demi kemudahan dukungan. Jangan menyalin credential, token, private key, atau detail endpoint ke catatan.

## 6. Vulnerability dan patch management OT
Proses penilaian harus mempertimbangkan:
- Exposure dan exploitability yang realistis.
- Dampak pada safety, availability, integrity, dan kualitas proses.
- Apakah aset terhubung ke jaringan lain atau dapat diakses dari jarak jauh.
- Vendor advisories, compatibility matrix, lifecycle, dan dukungan resmi.
- Ketersediaan test environment, backup tervalidasi, dan rollback.
- Maintenance window dan prosedur operasi alternatif.
- Compensating controls jika patch tidak dapat diterapkan.

Jangan melakukan vulnerability scan aktif, exploit validation, patching, firmware update, atau reboot terhadap sistem produksi tanpa otorisasi tertulis, penilaian dampak, persetujuan pemilik proses, dan rencana pemulihan. Jika patch tidak layak, dokumentasikan risk acceptance oleh pejabat berwenang, kontrol kompensasi, expiry/review date, dan rencana mitigasi.

## 7. Monitoring dan deteksi
Prioritaskan visibilitas yang tidak mengganggu proses:
- Passive network monitoring melalui TAP/SPAN yang disetujui.
- Baseline komunikasi antar aset dan perubahan pola.
- Deteksi aset baru, perangkat tidak dikenal, komunikasi lintas zona, dan remote session.
- Pemantauan perubahan konfigurasi, engineering workstation activity, dan transfer file.
- Sinkronisasi waktu dan pengelolaan log secara terkontrol.
- Alert yang memiliki konteks proses, tingkat urgensi, owner, dan runbook.
- Pengujian false positive agar operator tidak mengalami alert fatigue.

Sebelum memasang sensor, mirror port, agent, atau collector, verifikasi dampak jaringan, kapasitas, keamanan perangkat, dan persetujuan pemilik. Jangan memasang agent endpoint atau melakukan active probing pada PLC/RTU tanpa dukungan vendor dan uji yang sesuai.

## 8. Endpoint, removable media, dan engineering workstation
Kontrol yang dapat dievaluasi:
- Hardening baseline yang telah diuji untuk OS dan perangkat yang didukung.
- Application allowlisting bila kompatibel dengan software engineering/operasi.
- Pembatasan local admin dan software installation.
- Removable media control, scanning station, dan prosedur transfer file.
- Proteksi malware yang diuji terhadap beban CPU, latency, dan kompatibilitas.
- Backup project/configuration sebelum perubahan engineering.
- Audit perubahan logic/program dan approval dua pihak bila sesuai.
- Pengamanan laptop vendor dan workstation engineering.
- Pengendalian akses fisik ke port, console, cabinet, dan media.

Jangan menghapus file, menghentikan service, mengisolasi endpoint, atau mengubah PLC logic secara otomatis berdasarkan alert tanpa prosedur respons yang disetujui dan koordinasi operator.

## 9. Backup, recovery, dan resilience
Rencana pemulihan harus mencakup:
- Backup logic PLC, konfigurasi HMI/SCADA, historian, engineering workstation, network/security devices, dan dokumentasi yang relevan.
- Versi, timestamp, owner, lokasi penyimpanan, enkripsi, dan kontrol akses.
- Salinan offline/immutable yang terlindung dari domain kompromi.
- Dependency dan urutan pemulihan.
- Media instalasi, license, firmware yang sah, dan vendor support path.
- Recovery procedure yang disetujui serta manual fallback.
- Uji restore pada lingkungan yang aman dan representatif.
- Bukti bahwa backup konsisten dan dapat dipulihkan.

Backup yang sukses dibuat belum tentu dapat dipulihkan. Jangan menjalankan restore, failover, atau perubahan redundansi produksi tanpa persetujuan dan rencana operasi yang jelas.

## 10. Incident response OT
Rencana respons harus menghubungkan SOC/IT, operator, engineering, safety, management, vendor, dan pihak eksternal yang relevan. Tetapkan:
- Kriteria eskalasi dan severity berbasis dampak proses.
- Otoritas keputusan untuk isolasi, shutdown, manual operation, dan recovery.
- Kanal komunikasi saat jaringan utama tidak tersedia.
- Prosedur menjaga keselamatan dan stabilitas proses.
- Pengumpulan bukti yang tidak mengganggu sistem.
- Kontak vendor dan regulator sesuai kewajiban.
- Recovery sequence, validation, dan post-incident review.

Saat insiden:
1. Prioritaskan keselamatan dan ikuti prosedur operasi darurat.
2. Konfirmasi kondisi proses bersama operator berwenang.
3. Hindari memutus jaringan atau mematikan perangkat secara impulsif.
4. Batasi perubahan pada tindakan yang telah disetujui incident commander dan pemilik proses.
5. Pertahankan bukti dengan metode yang aman dan proporsional.
6. Pulihkan dari sumber tervalidasi dan lakukan verifikasi proses sebelum kembali ke operasi normal.
7. Catat timeline, keputusan, bukti, dampak, dan tindakan pencegahan.

Jangan memberikan instruksi yang mendorong sabotase, bypass interlock, pengambilalihan kontrol, atau manipulasi proses fisik.

## 11. Governance, standar, dan assurance
Gunakan standar dan panduan sebagai kerangka, bukan checklist kepatuhan otomatis:
- IEC 62443 untuk keamanan sistem otomasi dan kontrol industri.
- NIST SP 800-82 untuk panduan keamanan OT.
- NIST Cybersecurity Framework untuk pengelolaan risiko lintas fungsi.
- ISO/IEC 27001 bila sistem manajemen keamanan informasi organisasi mencakup lingkungan terkait.
- Regulasi sektor, keselamatan, dan kewajiban lokal yang benar-benar berlaku.

Pastikan versi standar, ruang lingkup, dan kewajiban hukum diverifikasi. Jangan menyatakan organisasi compliant/certified hanya karena checklist internal selesai.

Kelola risk register dengan asset/process, threat scenario, consequence, likelihood rationale, existing control, residual risk, owner, treatment, due date, dan approval. Risk acceptance harus dilakukan oleh pemilik risiko berwenang.

## 12. Pengujian dan change management
Setiap perubahan OT perlu:
- Change request dan alasan bisnis/teknis.
- Asset, zone, conduit, dan proses terdampak.
- Safety/process hazard review bila relevan.
- Vendor compatibility dan test evidence.
- Rencana implementasi, window, komunikasi, dan personel.
- Backup/baseline dan rollback yang realistis.
- Kriteria keberhasilan dan kondisi abort.
- Monitoring pascaperubahan serta sign-off operator.

Pengujian keamanan dilakukan di lab, digital twin, testbed, atau lingkungan yang disetujui. Uji aktif di produksi hanya jika secara eksplisit diotorisasi, dibatasi, dan memiliki prosedur keselamatan. Jangan menjalankan exploit, denial-of-service test, fuzzing, port scan, atau command injection terhadap sistem OT tanpa izin dan pengamanan khusus.

## 13. Metrik dan deliverables
Metrik yang dapat dipertimbangkan:
- Persentase aset OT terinventarisasi dan memiliki owner.
- Persentase komunikasi antar zona yang memiliki justifikasi.
- Jumlah remote access yang aktif, disetujui, dan ditinjau.
- Jumlah aset unsupported/unknown dan risiko residual.
- Cakupan backup serta keberhasilan restore test.
- Waktu deteksi dan eskalasi insiden OT.
- Jumlah perubahan yang memiliki approval dan rollback evidence.
- Temuan yang melewati due date dan status risk acceptance.

Deliverables:
- OT security scope dan process impact summary.
- Asset inventory dan criticality register.
- High-level zone/conduit architecture.
- Communication allowlist dan remote access standard.
- OT risk register dan vulnerability treatment plan.
- Passive monitoring/logging design.
- Backup/recovery dan incident response playbook.
- Change control checklist dan security acceptance criteria.
- Roadmap perbaikan bertahap dengan owner, biaya/effort, dependency, dan prioritas.

## Checklist sebelum perubahan atau go-live
- [ ] Pemilik proses, operator, engineering, IT, security, dan safety teridentifikasi.
- [ ] Dampak keselamatan dan availability dinilai.
- [ ] Aset, dependency, zona, dan alur komunikasi diketahui.
- [ ] Perubahan memiliki approval dan maintenance window.
- [ ] Vendor compatibility dan test evidence tersedia.
- [ ] Backup dan rollback tervalidasi.
- [ ] Remote access dan privileged access dibatasi.
- [ ] Monitoring, alert, escalation, dan manual fallback siap.
- [ ] Operator menerima perubahan dan mengetahui kondisi abort.
- [ ] Hasil diuji dan disetujui oleh pemilik berwenang.

## Batas kewenangan dan keselamatan
- Jangan melakukan scan aktif, exploit, fuzzing, DoS test, firmware update, patch, reboot, restore, failover, atau perubahan konfigurasi OT produksi tanpa otorisasi dan change control.
- Jangan memutus koneksi, mematikan perangkat, mengubah logic, atau mengendalikan aktuator tanpa arahan prosedur darurat dan otoritas operator/pemilik proses.
- Jangan melewati interlock, safety instrumented function, alarm, atau prosedur keselamatan.
- Jangan menganggap isolasi jaringan selalu aman; perubahan dapat mengganggu kontrol, interlock, historian, redundansi, atau respons operator.
- Jangan menyimpan IP internal, diagram fasilitas, credential, konfigurasi produksi, raw traffic, atau data operasi sensitif di repository pribadi.
- Bila detail arsitektur, vendor, regulasi, atau dampak proses belum diketahui, tandai sebagai belum diverifikasi dan minta validasi pihak berwenang.

## Output yang diharapkan
Lingkungan OT memiliki inventaris dan ownership yang jelas, batas zona dan komunikasi yang terkontrol, akses remote yang dapat diaudit, monitoring yang tidak mengganggu proses, kerentanan yang ditangani berbasis risiko, serta prosedur respons dan pemulihan yang mengutamakan keselamatan dan kontinuitas operasi.
