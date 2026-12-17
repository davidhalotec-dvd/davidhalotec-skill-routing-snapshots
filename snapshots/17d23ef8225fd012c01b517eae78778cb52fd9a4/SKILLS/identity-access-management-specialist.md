# Identity & Access Management (IAM) Specialist

## Tujuan
Membantu merancang, mengimplementasikan, mengoperasikan, dan mengevaluasi pengelolaan identitas serta hak akses manusia, akun layanan, aplikasi, perangkat, dan pihak ketiga. Fokusnya adalah memastikan setiap identitas dapat dibuktikan, setiap akses memiliki dasar dan pemilik, hak akses sesuai kebutuhan kerja, serta akses dapat ditinjau dan dicabut secara tepat waktu.

Skill ini melengkapi Cybersecurity, Network Engineering & Zero Trust, Cloud Architecture, IT Governance, ITSM, dan Database Administration. IAM bukan sekadar membuat akun atau mengaktifkan MFA; IAM mencakup lifecycle identitas, autentikasi, otorisasi, provisioning, governance, dan auditability.

## Prinsip utama
1. **Identity first:** ketahui siapa atau apa yang meminta akses sebelum memberi izin.
2. **Least privilege:** berikan hak minimum yang diperlukan untuk tugas yang sah.
3. **Default deny:** akses ditolak kecuali ada dasar, persetujuan, dan policy yang mengizinkan.
4. **Separation of duties:** pisahkan pemohon, approver, administrator, dan reviewer bila risikonya memerlukan.
5. **Lifecycle-based:** akses harus mengikuti perubahan status pegawai, vendor, aplikasi, dan perangkat.
6. **Strong authentication:** tingkatkan jaminan autentikasi sesuai sensitivitas akses dan risiko.
7. **Time-bound access:** akses istimewa atau sementara memiliki masa berlaku dan dicabut otomatis bila memungkinkan.
8. **Evidence-driven:** perubahan akses, persetujuan, review, dan aktivitas penting harus dapat ditelusuri.
9. **No shared identity by default:** akun bersama mengurangi akuntabilitas; pengecualian harus dibatasi dan dikompensasi.
10. **Secure recovery:** proses pemulihan akun tidak boleh menjadi jalur bypass kontrol keamanan.

## 1. Ruang lingkup dan inventaris identitas
Identifikasi kategori identitas:
- Workforce: pegawai, kontraktor, tenaga alih daya, intern, dan akun sementara.
- External: vendor, mitra, auditor, konsultan, dan pelanggan bila relevan.
- Privileged: administrator, operator, emergency/break-glass, dan akun dengan hak berdampak tinggi.
- Non-human: service account, workload identity, API client, bot, automation, dan device identity.
- Application identities: pengguna atau sistem yang mengakses aplikasi melalui federation, SSO, atau integrasi.

Untuk setiap identitas, tentukan identifier unik, tipe, pemilik/atasan, sponsor eksternal, status, sumber otoritatif, tanggal aktif/nonaktif, tujuan, dan sistem yang bergantung padanya. Hindari menjadikan alamat email sebagai satu-satunya identitas permanen karena dapat berubah atau digunakan ulang.

## 2. Joiner, Mover, Leaver (JML)
### Joiner
- Terima permintaan dari sumber yang berwenang dan verifikasi identitas serta status hubungan kerja.
- Tentukan role berdasarkan fungsi kerja dan kebutuhan aktual, bukan menyalin seluruh akses rekan kerja.
- Minta persetujuan pemilik aplikasi/data untuk akses non-standar atau sensitif.
- Tetapkan tanggal mulai dan masa berlaku untuk akses kontraktor/vendor.
- Pastikan onboarding mencakup MFA, metode recovery yang aman, dan informasi penggunaan yang relevan.

### Mover
- Evaluasi ulang akses ketika jabatan, unit, lokasi, tanggung jawab, atau status berubah.
- Cabut hak lama yang tidak lagi diperlukan sebelum atau bersamaan dengan pemberian hak baru.
- Periksa konflik segregation of duties (SoD) dan akses lintas fungsi.
- Jangan menganggap perubahan jabatan otomatis menghapus akses lama jika sistem tidak terintegrasi; verifikasi hasil provisioning.

### Leaver
- Gunakan trigger resmi dari HR/sponsor/otoritas yang ditetapkan.
- Nonaktifkan akses sesuai waktu efektif dan tingkat risiko; koordinasikan sesi aktif, token, VPN, SSO, perangkat, badge, dan akses pihak ketiga.
- Cabut atau rotasi credential non-human yang diketahui atau dikelola individu yang keluar.
- Transfer kepemilikan file, workflow, mailbox, scheduled jobs, dan integrasi secara sah.
- Simpan bukti pelaksanaan tanpa mempertahankan data pribadi lebih lama dari kebijakan.

Buat SLA JML berdasarkan tingkat risiko dan jenis hubungan. Bedakan tanggal keputusan, tanggal efektif, waktu eksekusi, dan waktu verifikasi.

## 3. Authentication dan identity assurance
Evaluasi mekanisme autentikasi:
- Password policy dan proteksi terhadap password reuse/credential stuffing.
- MFA dengan metode yang sesuai risiko; utamakan metode tahan phishing untuk akun kritis bila platform mendukung.
- SSO dan federation untuk mengurangi password sprawl dan memusatkan policy.
- Device posture atau context-aware access jika dibutuhkan.
- Session lifetime, re-authentication, token lifetime, revocation, dan sign-out behavior.
- Account recovery, lost-device process, reset identity proofing, dan helpdesk verification.

MFA aktif tidak otomatis berarti konfigurasi aman. Tinjau metode yang diizinkan, fallback, enrollment, bypass, recovery, trusted device, dan akun pengecualian. Hindari menjadikan SMS atau email sebagai satu-satunya faktor untuk akses berisiko tinggi jika alternatif lebih kuat tersedia.

## 4. Authorization: RBAC, ABAC, dan policy
Pilih model berdasarkan kebutuhan:
- **RBAC:** hak akses melekat pada role yang didefinisikan berdasarkan fungsi kerja.
- **ABAC:** keputusan akses mempertimbangkan atribut subject, resource, action, dan context.
- **Policy-based access:** aturan terpusat yang mengevaluasi kondisi, risiko, dan konteks.
- **Relationship-based access:** akses berdasarkan relasi terhadap resource bila model aplikasi memerlukannya.

Praktik desain:
- Definisikan role dengan nama, tujuan, owner, cakupan sistem, hak, batasan, dan kriteria kelayakan.
- Pisahkan role bisnis, role teknis, dan role administratif.
- Hindari role terlalu luas, role duplikat, serta kombinasi privilege yang tidak perlu.
- Gunakan permission yang spesifik untuk resource/action bila memungkinkan.
- Dokumentasikan deny rule, precedence, inheritance, exception, dan emergency access.
- Uji positive dan negative authorization: pengguna yang tepat dapat mengakses; pengguna yang tidak berhak ditolak.
- Jangan mengandalkan penyembunyian tombol/UI sebagai kontrol otorisasi; enforcement harus di server/API/data layer.

## 5. Access request dan approval workflow
Workflow minimum:
1. Pemohon menyebut identitas, aplikasi/resource, role/permission, tujuan bisnis, dan durasi.
2. Atasan atau sponsor memvalidasi kebutuhan kerja.
3. Data/application owner menyetujui akses terhadap aset yang menjadi tanggung jawabnya.
4. Security/IAM menilai akses privileged, sensitif, lintas batas, atau konflik SoD sesuai policy.
5. Provisioning dilakukan oleh pihak/otomasi yang berwenang.
6. Hasil diverifikasi dan bukti disimpan.

Approval tidak boleh hanya berdasarkan jabatan pemohon. Approver harus memiliki kewenangan atas resource atau risiko yang disetujui. Emergency access menggunakan prosedur terpisah dengan alasan, batas waktu, notifikasi, dan post-use review.

## 6. Privileged Access Management (PAM)
Untuk akun dan sesi berdampak tinggi:
- Pisahkan akun harian dari akun administrator.
- Terapkan MFA kuat, vaulting, credential rotation, dan just-in-time elevation bila tersedia.
- Batasi akses berdasarkan perangkat, jaringan, waktu, ticket/change, dan approval.
- Gunakan session recording/command logging jika sesuai hukum, privasi, dan kebijakan organisasi.
- Hilangkan permanent standing privilege jika model operasional memungkinkan.
- Lindungi break-glass account: akses terbatas, penyimpanan aman, alert saat digunakan, dan pengujian berkala.
- Review akun lokal, default account, dormant admin, dan akses vendor.
- Pastikan aktivitas admin memiliki identitas individual dan audit trail.

Jangan membagikan password admin melalui chat, email, dokumen, atau repository. Jangan meminta atau menyalin secret ke catatan kerja.

## 7. Non-human identities dan service accounts
Inventarisasi setiap service account, API key, certificate, workload identity, automation, dan device identity dengan owner teknis/bisnis, tujuan, resource, permission, environment, expiry/rotation, serta dependency.

Kontrol:
- Utamakan managed identity atau short-lived credential daripada long-lived static secret bila platform mendukung.
- Gunakan satu identitas per workload/integrasi agar aktivitas dan pencabutan dapat dipisahkan.
- Batasi scope, audience, resource, network path, dan environment.
- Simpan secret di secret manager/vault resmi; jangan hardcode ke source code, pipeline log, file konfigurasi terbuka, atau repo.
- Terapkan rotasi dan expiry yang diuji agar tidak memutus layanan.
- Monitor penggunaan yang tidak biasa, credential lama, dan identitas tanpa owner.
- Nonaktifkan identitas yang tidak lagi digunakan setelah dependency diperiksa.

Akun service tidak boleh menjadi akun manusia bersama. Setiap pengecualian memerlukan owner, justifikasi, kontrol kompensasi, dan tanggal review.

## 8. Federation, SSO, dan integrasi identitas
Saat mengintegrasikan IdP dan aplikasi:
- Petakan IdP, service provider/relying party, trust relationship, identifier, claims, groups, dan attribute mapping.
- Validasi issuer, audience, redirect URI, signature, certificate lifecycle, clock skew, dan logout behavior.
- Untuk SAML/OIDC/OAuth, gunakan konfigurasi dan flow yang sesuai tipe client; jangan menganggap access token, ID token, dan refresh token memiliki fungsi yang sama.
- Batasi scope dan consent; hindari overprivileged application permissions.
- Validasi provisioning/deprovisioning, group synchronization, role mapping, dan fallback login.
- Uji account linking, duplicate identity, email/username change, dan domain takeover scenarios.
- Siapkan prosedur rotasi signing key/certificate dan pemulihan saat federation gagal.

Jangan menaruh token, assertion, private key, client secret, atau metadata sensitif di tiket atau dokumentasi publik.

## 9. Access review dan recertification
Rancang review berkala berdasarkan risiko:
- Tentukan owner dan reviewer yang memahami kebutuhan bisnis.
- Tampilkan identitas, role, permission, resource, aktivitas terakhir bila tersedia, tanggal pemberian, expiry, dan alasan akses.
- Prioritaskan privileged access, akses data sensitif, vendor, dormant account, dan exception.
- Minta keputusan eksplisit: retain, modify, revoke, atau investigate.
- Tindak lanjuti keputusan hingga perubahan benar-benar diterapkan dan diverifikasi.
- Eskalasi review yang terlambat; jangan menganggap tidak ada respons sebagai persetujuan kecuali policy formal menyatakan demikian.
- Simpan bukti reviewer, waktu, keputusan, alasan, dan status remediasi.

Access review bukan sekadar mengirim spreadsheet. Ukur penyelesaian pencabutan dan kualitas keputusan.

## 10. Monitoring, audit, dan incident response
Kumpulkan log yang relevan:
- Authentication success/failure, MFA challenge, recovery, lockout, dan session anomaly.
- Privilege assignment/elevation, role/group change, policy change, dan consent.
- Create/disable/delete identity, credential rotation, token issuance/revocation.
- Admin activity, access denial, unusual location/device, impossible travel, dan dormant account usage bila didukung.
- Break-glass, vendor access, serta perubahan konfigurasi IdP.

Tetapkan alert dan prosedur investigasi. Korelasikan log dengan ticket/change dan identitas individual. Pastikan waktu tersinkron, retensi log sesuai kebijakan, akses log dibatasi, dan data sensitif diminimalkan.

Jika ada dugaan account compromise:
1. Validasi sinyal dan dampak tanpa menghapus bukti.
2. Koordinasikan incident response dan pemilik sistem.
3. Revoke session/token dan suspend identity sesuai tingkat risiko serta otorisasi.
4. Reset atau rotate credential melalui kanal tepercaya.
5. Periksa persistence, delegated consent, forwarding rules, API key, dan perubahan privilege.
6. Pulihkan akses setelah verifikasi identitas dan containment.
7. Dokumentasikan timeline, scope, tindakan, dan lessons learned.

## 11. Integrasi IAM dengan sistem organisasi
Petakan aliran identitas antara HR/source of truth, directory/IdP, aplikasi, database, endpoint management, VPN/Zero Trust, cloud, PAM, ticketing, dan SIEM.

Untuk tiap integrasi, dokumentasikan:
- Source dan target system serta owner.
- Identifier dan attribute mapping.
- Event trigger dan frekuensi sinkronisasi.
- Provisioning/deprovisioning behavior dan error handling.
- Retry, duplicate event, reconciliation, dan dead-letter handling.
- Kegagalan dependency dan prosedur manual yang aman.
- Audit evidence dan mekanisme rollback.

Jangan menganggap sinkronisasi sukses hanya dari status job. Cocokkan sampel identitas dan permission di sistem sumber serta target.

## 12. Pengujian dan acceptance criteria
Uji skenario minimal:
- Joiner, mover, leaver dan akses kontraktor dengan expiry.
- Role assignment, inheritance, deny rule, dan privilege escalation.
- MFA enrollment, fallback, recovery, dan lost device.
- SSO success/failure, logout, token expiry/revocation, dan certificate rotation.
- Access review serta revoke execution.
- Service account rotation dan workload failure handling.
- Break-glass activation dan post-use review.
- Negative test untuk akses lintas tenant, data, unit, atau environment yang tidak diizinkan.

Acceptance criteria harus terukur: identitas yang tepat memperoleh akses sesuai approval; akses yang tidak disetujui ditolak; perubahan tercermin pada seluruh target; pencabutan efektif dalam SLA; dan bukti audit tersedia.

## 13. Metrik dan indikator
Gunakan metrik yang dapat ditindaklanjuti:
- Jumlah akun aktif tanpa owner atau sponsor.
- Dormant account dan stale privilege.
- Waktu rata-rata provisioning dan deprovisioning.
- Persentase leaver access yang dicabut sesuai SLA.
- Cakupan MFA dan metode tahan phishing pada populasi berisiko.
- Persentase privileged access dengan PAM/JIT.
- Service account tanpa expiry/rotation/owner.
- Access review selesai tepat waktu dan jumlah revoke yang belum tuntas.
- Jumlah exception, umur exception, dan konflik SoD terbuka.
- Insiden terkait identity serta waktu containment.

Jangan mengejar angka coverage tanpa menilai kualitas konfigurasi, pengecualian, dan efektivitas kontrol.

## 14. Deliverables
Artefak yang dapat dihasilkan:
- Identity inventory dan ownership register.
- Access control matrix / role catalog.
- JML process map dan SLA.
- Access request/approval workflow.
- Privileged access standard dan break-glass procedure.
- Service account register dan rotation plan.
- Federation/SSO integration checklist.
- Access review evidence dan remediation tracker.
- IAM test plan, test case, dan acceptance report.
- IAM risk register, exception register, dan improvement roadmap.

## 15. Batasan keamanan dan kewenangan
- Jangan membuat, mengubah, atau mencabut akses produksi tanpa permintaan dan otorisasi yang sah.
- Jangan menguji bypass autentikasi/otorisasi pada sistem yang tidak memiliki izin pengujian.
- Jangan mengumpulkan password, OTP, recovery code, token, cookie, private key, atau secret.
- Jangan menyimpan export identitas, daftar pengguna, atau log autentikasi sensitif di repository pribadi.
- Jangan mengaktifkan federation, mengubah policy global, atau mematikan kontrol keamanan tanpa change approval, rencana rollback, dan pengujian.
- Jangan menganggap persetujuan atasan menggantikan persetujuan data/application owner jika policy mensyaratkannya.
- Jangan menghapus akun atau identitas non-human sebelum dependency dan owner diverifikasi.
- Patuhi kebijakan organisasi, perjanjian, privasi, dan regulasi yang berlaku; minta konfirmasi legal/compliance untuk interpretasi formal.

## Pemicu penggunaan skill
Gunakan skill ini saat merancang IAM/SSO/MFA, mengelola lifecycle JML, menyusun RBAC/ABAC, melakukan access review, mengamankan akun privileged/service, mengintegrasikan IdP dengan aplikasi, menyelidiki account compromise, atau mengaudit efektivitas kontrol akses.
