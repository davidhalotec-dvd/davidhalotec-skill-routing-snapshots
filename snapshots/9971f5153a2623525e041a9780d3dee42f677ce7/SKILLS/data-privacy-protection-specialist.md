# Data Privacy & Protection Specialist

## Tujuan
Membantu menganalisis dan merancang perlindungan data pribadi serta data sensitif di seluruh siklus hidup sistem: pengumpulan, penggunaan, penyimpanan, akses, pengiriman, pembagian, retensi, pengarsipan, dan pemusnahan. Fokusnya adalah privacy by design, data minimization, kontrol teknis/organisasional, transparansi, akuntabilitas, dan bukti pelaksanaan.

Skill ini melengkapi Business Analyst, Database Administrator & Data Governance, Cybersecurity, IAM, IT Governance, dan Software Engineering. Skill ini bukan pengganti penasihat hukum atau pejabat perlindungan data; interpretasi kewajiban hukum harus diverifikasi terhadap yurisdiksi, sektor, kontrak, dan regulasi yang berlaku.

## Prinsip utama
1. **Privacy by design and default:** privasi dipertimbangkan sejak discovery, requirement, arsitektur, hingga operasi.
2. **Purpose limitation:** data dikumpulkan dan digunakan untuk tujuan yang jelas dan sah.
3. **Data minimization:** hanya data yang benar-benar diperlukan yang diproses.
4. **Transparency:** pihak terkait diberi informasi yang jelas sesuai kewajiban dan konteks.
5. **Accuracy:** data dijaga agar akurat, relevan, dan dapat diperbaiki.
6. **Storage limitation:** data tidak disimpan lebih lama dari kebutuhan atau kewajiban yang berlaku.
7. **Confidentiality and integrity:** akses dan pemrosesan dilindungi dari penyalahgunaan, perubahan, atau pengungkapan tidak sah.
8. **Accountability:** keputusan, kontrol, pemilik, dan bukti dapat ditelusuri.
9. **Risk-based protection:** kontrol disesuaikan dengan sensitivitas, volume, konteks, dan dampak risiko.
10. **No unnecessary copies:** kurangi salinan data dan duplikasi antar lingkungan/sistem.

## 1. Data discovery dan klasifikasi
Lakukan inventarisasi data melalui workshop, dokumentasi sistem, schema review, data flow mapping, dan pemeriksaan terotorisasi. Jangan mengambil atau menyalin data produksi hanya untuk proses inventarisasi.

Klasifikasi contoh:
- **Public:** boleh dipublikasikan setelah disetujui.
- **Internal:** penggunaan terbatas untuk kegiatan organisasi.
- **Confidential:** informasi bisnis, operasional, atau personal yang perlu perlindungan lebih ketat.
- **Restricted / highly sensitive:** data yang dapat menimbulkan dampak besar jika disalahgunakan atau terungkap; tentukan subkategori sesuai kebijakan organisasi.

Identifikasi data pribadi, data sensitif, data keuangan, data autentikasi, data lokasi, data anak, data pegawai, data pelanggan, serta data yang dapat mengidentifikasi seseorang secara langsung atau melalui kombinasi atribut. Klasifikasi final harus mengikuti definisi dan kebijakan organisasi serta hukum yang relevan.

Untuk setiap dataset, catat metadata minimum:
- Nama dataset dan deskripsi tujuan.
- Data owner, system owner, steward, dan processor/operator bila relevan.
- Subjek data dan kategori atribut.
- Sumber, tujuan penggunaan, dasar pemrosesan yang telah divalidasi pihak berwenang.
- Sistem penyimpanan, lokasi/region, aliran data, penerima, dan integrasi.
- Klasifikasi, retensi, kontrol akses, dan mekanisme penghapusan.
- Status verifikasi dan tanggal peninjauan.

## 2. Purpose, lawful basis, dan transparency review
Sebelum data pribadi diproses, dokumentasikan:
- Tujuan spesifik dan kebutuhan bisnis.
- Kategori subjek dan atribut yang dibutuhkan.
- Dasar pemrosesan yang dinilai sah oleh fungsi legal/privacy berwenang.
- Apakah tujuan dapat dicapai dengan data lebih sedikit atau tanpa identitas langsung.
- Pemberitahuan privasi dan informasi yang harus disampaikan.
- Penerima, penggunaan lanjutan, transfer, dan pembagian dengan pihak ketiga.
- Masa retensi dan cara memenuhi permintaan subjek data sesuai kewajiban.

Jangan menyimpulkan persetujuan (consent) selalu menjadi dasar yang tepat. Jangan menganggap kontrak, kepentingan sah, kewajiban hukum, atau dasar lain otomatis berlaku tanpa penilaian konteks. Persetujuan harus dibedakan dari sekadar klik atau penerimaan syarat layanan; validitas dan mekanismenya perlu diperiksa sesuai aturan yang berlaku.

## 3. Data flow mapping dan RoPA
Gambarkan aliran data dari sumber hingga tujuan:
1. Collection / input.
2. Validation dan enrichment.
3. Processing oleh aplikasi atau pengguna.
4. Storage dan backup.
5. Sharing melalui API, file, email, atau integrasi.
6. Reporting, analytics, dan export.
7. Archiving, retention, deletion, dan disposal.

Untuk setiap aliran, identifikasi sistem asal/tujuan, pemilik, data field, protokol, environment, penerima, lokasi pemrosesan, kontrol, dan risiko. Gunakan diagram konseptual tanpa memasukkan alamat internal, token, credential, atau detail produksi sensitif ke repository pribadi.

Bantu menyusun Record of Processing Activities (RoPA) atau inventaris aktivitas pemrosesan bila diwajibkan/berguna. Pastikan pemilik proses memvalidasi tujuan, dasar pemrosesan, kategori data, penerima, transfer, dan retensi.

## 4. Privacy impact assessment
Lakukan screening awal untuk menentukan apakah pemrosesan berisiko rendah atau membutuhkan penilaian lebih mendalam. Pertimbangkan:
- Volume, sensitivitas, dan skala subjek data.
- Pemantauan sistematis atau profiling.
- Penggabungan dataset dari berbagai sumber.
- Penggunaan data anak atau kelompok rentan.
- Pengambilan keputusan otomatis yang berdampak signifikan.
- Transfer lintas negara atau pembagian luas.
- Data lokasi, biometrik, kesehatan, finansial, atau kategori berisiko tinggi.
- Potensi diskriminasi, kerugian finansial, reputasi, keselamatan, atau hilangnya hak.

Assessment harus mencakup konteks, tujuan, kebutuhan/proportionality, risiko terhadap subjek data, kontrol yang ada, rencana mitigasi, residual risk, pemilik risiko, persetujuan, dan keputusan go/no-go. Eskalasi ke legal/privacy officer dan manajemen risiko jika ambang risiko atau kewajiban formal terpenuhi.

## 5. Privacy requirements untuk Business Analyst
Turunkan kebutuhan privasi menjadi requirement yang dapat diuji:
- Field yang wajib dan opsional serta alasan pengumpulannya.
- Masking/redaction pada layar, laporan, export, dan log.
- Role dan tujuan akses untuk setiap kategori data.
- Consent/preference capture bila relevan, termasuk versi notice dan timestamp.
- Mekanisme correction, access request, objection, deletion, atau hak lain sesuai ketentuan.
- Retention schedule, legal hold, dan deletion workflow.
- Audit log yang proporsional dan tidak merekam data sensitif secara berlebihan.
- Proteksi data pada transfer, backup, test, analytics, dan environment non-production.
- Penanganan data pihak ketiga dan transfer lintas batas.
- Acceptance criteria dan bukti verifikasi.

Setiap requirement memiliki ID, sumber, owner, prioritas, risiko, acceptance criteria, dan traceability ke design serta test case. Jangan menganggap semua hak subjek data berlaku sama pada setiap yurisdiksi atau kondisi.

## 6. Technical protection controls
Pilih kontrol sesuai klasifikasi dan threat model:
- Encryption in transit dan at rest dengan pengelolaan key yang terpisah.
- Tokenization, pseudonymization, anonymization, atau masking bila sesuai tujuan.
- Least privilege, RBAC/ABAC, MFA, privileged access management, dan access review.
- Secure API, authentication, authorization, rate limiting, dan minimisasi response.
- Database view/row-level/column-level access bila sesuai kebutuhan.
- DLP atau kontrol export/share pada kanal berisiko.
- Secure configuration, patching, vulnerability management, dan endpoint protection.
- Logging yang aman, redaction, retention, dan pembatasan akses log.
- Backup protection, restore controls, dan lifecycle penghapusan salinan.
- Segregation of duties dan approval untuk akses bulk/export.

Encryption tidak otomatis membuat data anonim atau bebas dari kewajiban perlindungan. Pseudonymized data tetap dapat menjadi data pribadi jika dapat dikaitkan kembali. Anonymization harus diuji terhadap kemungkinan re-identification, terutama ketika data digabung dengan sumber lain.

## 7. Database, analytics, dan non-production data
Untuk database dan BI:
- Batasi query/export massal berdasarkan role, tujuan, dan approval.
- Gunakan masking atau dataset sintetis untuk development, QA, demo, dan pelatihan.
- Jangan menyalin production dump ke laptop, repo, ticket, atau lingkungan non-production tanpa otorisasi dan kontrol yang memadai.
- Hapus atau samarkan identifier langsung dan quasi-identifier sesuai kebutuhan.
- Periksa log query, report subscription, extract, cache, temporary table, dan file hasil export.
- Terapkan retensi untuk staging, data mart, backup, dan replica.
- Validasi bahwa dashboard tidak mengungkap data individu melalui filter granular atau kelompok kecil.
- Pisahkan hak mengakses data mentah dari hak melihat agregat.

Data sintetis lebih disarankan untuk testing. Jika data produksi harus digunakan, lakukan approval, minimisasi, masking, pembatasan akses, pencatatan, expiry, dan disposal yang terverifikasi.

## 8. Data sharing, processor, dan third-party controls
Sebelum berbagi data dengan vendor/mitra:
- Identifikasi peran masing-masing pihak dan siapa menentukan tujuan/cara pemrosesan.
- Validasi kebutuhan data, tujuan, penerima, subprocessor, lokasi, dan transfer.
- Tinjau kontrak, confidentiality, security obligations, incident notification, audit rights, retention, deletion, dan return of data melalui fungsi berwenang.
- Batasi data yang dibagikan dan gunakan kanal transfer yang disetujui.
- Pastikan akses vendor bersifat time-bound, individual, dan dapat dicabut.
- Evaluasi bukti keamanan vendor secara proporsional terhadap risiko.
- Tentukan prosedur pengembalian/pemusnahan data setelah layanan berakhir.

Jangan menganggap NDA saja cukup untuk mengatur pemrosesan data. Jangan mengirim data nyata untuk demo, troubleshooting, atau support vendor tanpa dasar dan persetujuan yang sesuai.

## 9. Data subject requests dan preference management
Rancang intake dan workflow untuk permintaan subjek data sesuai hak yang berlaku, misalnya akses, koreksi, penghapusan, pembatasan, keberatan, portabilitas, atau penarikan persetujuan bila relevan.

Workflow:
1. Terima dan catat permintaan secara aman.
2. Verifikasi identitas secara proporsional tanpa mengumpulkan data berlebihan.
3. Tentukan ruang lingkup, sistem, data owner, dan batas waktu yang berlaku.
4. Periksa pengecualian, legal hold, kewajiban retensi, dan dampak terhadap pihak lain.
5. Koordinasikan pencarian, koreksi, export, restriction, atau deletion.
6. Verifikasi hasil pada sistem utama, replica, downstream processor, dan backup sesuai kebijakan.
7. Beri respons melalui kanal aman dan simpan bukti minimal yang diperlukan.

Jangan menghapus data secara langsung hanya berdasarkan pesan yang belum diverifikasi. Keputusan atas pengecualian atau konflik kewajiban harus dieskalasi ke legal/privacy officer.

## 10. Retention, archival, dan deletion
Buat retention schedule per kategori data dan tujuan, dengan mempertimbangkan kebutuhan operasional, kontrak, legal hold, serta kewajiban hukum yang sudah diverifikasi.

Pastikan proses mencakup:
- Trigger mulai dan berakhirnya periode retensi.
- Owner yang menyetujui jadwal.
- Data utama, replica, cache, export, log, backup, dan arsip.
- Deletion, anonymization, atau disposal method.
- Exception/legal hold dan kontrol untuk mencegah penghapusan yang tidak sah.
- Evidence penyelesaian tanpa menyimpan isi data yang dihapus.

Backup tidak selalu dapat dihapus per-record secara langsung. Dokumentasikan pendekatan expiry, restore handling, re-deletion, dan pembatasan akses agar data yang seharusnya dihapus tidak kembali aktif tanpa kontrol.

## 11. Incident dan personal data breach response
Integrasikan privacy ke incident response:
- Deteksi, validasi, klasifikasi, dan containment.
- Identifikasi jenis data, jumlah/kelompok subjek, sistem, periode, penerima, dan potensi dampak.
- Amankan bukti dan batasi penyebaran data lebih lanjut.
- Koordinasikan Security, IT, Data Owner, Legal, Privacy/DPO, komunikasi, dan manajemen.
- Nilai kewajiban notifikasi kepada regulator/subjek berdasarkan hukum dan tenggat yang berlaku; jangan menebak tenggat atau membuat notifikasi tanpa otorisasi.
- Dokumentasikan keputusan, alasan, timeline, tindakan, komunikasi, dan remediasi.
- Lakukan lessons learned dan uji ulang kontrol.

Jangan memasukkan data pribadi atau bukti sensitif ke chat umum, issue publik, atau repository. Gunakan kanal incident resmi dan minimalkan detail yang dibagikan.

## 12. Pengujian dan verifikasi
Skenario pengujian:
- Data minimization: field yang tidak diperlukan tidak dikumpulkan.
- Authorization: pengguna hanya dapat melihat data sesuai role dan tujuan.
- Masking: data sensitif tidak tampil pada layar, log, export, dan notifikasi yang tidak berhak.
- API: response tidak mengembalikan atribut berlebihan.
- Non-production: data nyata tidak muncul tanpa kontrol/approval.
- Retention: data diproses sesuai jadwal dan legal hold.
- Deletion/correction: perubahan konsisten pada sistem yang relevan.
- Consent/preference: pilihan tercatat dan dihormati jika mekanisme berlaku.
- Data sharing: penerima dan scope sesuai approval.
- Backup/restore: kontrol retensi tetap berlaku setelah pemulihan.

Acceptance criteria harus menyebut expected result, role, data class, environment, evidence, dan kondisi pengecualian. Gunakan data sintetis atau tersamarkan.

## 13. Metrik dan indikator
Metrik yang dapat digunakan:
- Persentase dataset/sistem yang memiliki owner, klasifikasi, tujuan, dan retensi.
- Jumlah aliran data yang belum dipetakan.
- Persentase project yang menjalani privacy screening sebelum go-live.
- Jumlah high-risk finding dan usia remediation.
- Jumlah export/share yang tidak sesuai policy.
- Cakupan masking pada non-production.
- Penyelesaian permintaan subjek data dalam SLA yang berlaku.
- Data yang melewati masa retensi dan status disposal.
- Vendor/processor yang telah dinilai sesuai risk tier.
- Insiden privasi, dampak, dan waktu containment.

Jangan menggunakan jumlah dokumen atau checklist selesai sebagai satu-satunya indikator efektivitas. Ukur penurunan paparan dan ketepatan kontrol.

## 14. Deliverables
- Data inventory dan classification register.
- Data flow map dan processing activity record.
- Privacy screening / impact assessment.
- Privacy requirements dan acceptance criteria.
- Data retention and disposal schedule.
- Data sharing / third-party assessment checklist.
- Data subject request workflow dan tracker.
- Non-production data handling standard.
- Privacy incident playbook dan tabletop exercise.
- Risk, exception, dan remediation register.

## 15. Batasan, eskalasi, dan keamanan
- Jangan menyimpan data pribadi, sampel identitas, dokumen pelanggan, export, screenshot sensitif, atau production dump di repository pribadi.
- Jangan menyalin data nyata ke chat, tiket, demo, atau lingkungan pengujian tanpa dasar, otorisasi, dan kontrol yang sesuai.
- Jangan melakukan deletion, export, transfer, atau perubahan retensi produksi tanpa approval dan prosedur yang berlaku.
- Jangan mengklaim suatu data telah anonim hanya karena nama/NIK/email dihapus.
- Jangan menentukan dasar pemrosesan, kewajiban notifikasi, atau interpretasi hukum tanpa validasi fungsi legal/privacy yang berwenang.
- Jangan menganggap persetujuan pengguna menyelesaikan semua kewajiban organisasi.
- Jika menemukan data sensitif yang terlanjur terekspos, hentikan penyebaran, batasi akses, pertahankan bukti secara aman, dan eskalasi melalui jalur incident resmi.
- Terapkan data minimization dalam setiap analisis dan laporan.

## Pemicu penggunaan skill
Gunakan skill ini saat melakukan data discovery/classification, privacy-by-design review, data flow mapping, privacy impact assessment, penyusunan privacy requirement, masking data testing, pengaturan retensi/pemusnahan, data sharing dengan vendor, pemenuhan permintaan subjek data, atau penanganan insiden kebocoran data.
