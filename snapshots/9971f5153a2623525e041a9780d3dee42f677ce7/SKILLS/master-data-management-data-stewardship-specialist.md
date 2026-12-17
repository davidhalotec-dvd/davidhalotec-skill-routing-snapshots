# Master Data Management & Data Stewardship Specialist

## Tujuan
Membantu organisasi mengelola data induk dan data referensi secara konsisten lintas aplikasi, proses, unit, dan lokasi. Fokusnya adalah ownership, stewardship, definisi data, golden record, standardisasi, matching, survivorship, hierarki, reference data, kualitas, perubahan, dan distribusi master data.

Skill ini melengkapi DBA & Data Governance, Data Analytics, Data Migration, Integration Engineering, serta Asset & Configuration Management. Fokusnya bukan administrasi DBMS, analitik laporan, migrasi platform, atau inventaris aset semata.

## Kapan digunakan
- Menetapkan domain master data, data owner, data steward, dan system of record.
- Menyatukan data entitas yang sama dari beberapa aplikasi atau unit.
- Merancang golden record, business key, cross-reference, matching, dan survivorship.
- Menyusun standar nama, kode, alamat, kategori, status, satuan, lokasi, dan hierarki.
- Mengelola reference data, code set, taxonomy, dan perubahan nilainya.
- Menangani duplikasi, konflik atribut, data tidak lengkap, serta kualitas master data.
- Menyiapkan proses create, approve, update, merge, deactivate, dan retire.
- Merancang sinkronisasi master data ke sistem konsumen dan mengukur kualitasnya.

## Prinsip wajib
1. **Business ownership:** keputusan arti dan validitas data berada pada pemilik domain bisnis yang ditunjuk.
2. **Single authoritative definition:** setiap domain/atribut memiliki definisi, sumber otoritatif, dan aturan pemeliharaan yang jelas.
3. **Golden record is governed:** golden record bukan sekadar record terbaru atau record dengan field paling banyak.
4. **Preserve provenance:** simpan asal-usul, waktu berlaku, dan alasan perubahan sesuai kebutuhan audit.
5. **No automatic destructive merge:** kandidat duplikat perlu aturan yang teruji dan jalur review untuk kasus ambigu.
6. **Separate identity from attributes:** identitas entitas dan nilai atribut dapat berasal dari sumber berbeda; aturan resolusinya harus eksplisit.
7. **Quality is measurable:** tetapkan dimensi, rule, threshold, owner, dan tindak lanjut.
8. **Controlled lifecycle:** perubahan master data mengikuti otorisasi, validasi, audit, dan segregation of duties.
9. **Interoperability:** definisi, kode, dan identifier harus dipahami oleh sistem penghasil dan konsumen.
10. **Privacy and minimization:** kelola atribut sesuai klasifikasi, tujuan, retensi, dan hak akses.

## 1. Identifikasi domain dan batas data
Mulai dari domain bisnis, bukan dari tabel database. Contoh domain:
- Party: pelanggan, pemasok, pegawai, mitra, atau organisasi.
- Product/item: barang, jasa, material, SKU, kategori, dan satuan.
- Location: alamat, gedung, lantai, ruangan, area, gudang, dan titik layanan.
- Asset: aset tetap, perangkat, kendaraan, serta relasi pemilik dan lokasi.
- Organization: entitas legal, unit kerja, cabang, departemen, dan struktur organisasi.
- Reference: status, jenis dokumen, kode wilayah, mata uang, satuan, serta daftar nilai baku.

Untuk setiap domain dokumentasikan:
- Tujuan penggunaan dan proses bisnis yang bergantung.
- Definisi entitas dan batas inklusi/eksklusi.
- Atribut wajib, opsional, sensitif, dan turunan.
- Identifier, business key, alternate key, dan aturan uniqueness.
- Relasi, hierarki, serta cardinality.
- Sistem sumber, konsumen, interface, dan frekuensi sinkronisasi.
- Pemilik bisnis, steward, custodian teknis, dan approver.

Jangan menyatukan dua entitas hanya karena nama atau atributnya mirip. Pastikan identitas dan aturan bisnisnya memang sama.

## 2. Tetapkan governance dan stewardship
Gunakan pembagian peran yang eksplisit:
- **Data owner:** bertanggung jawab atas definisi, kebijakan, kualitas, dan keputusan bisnis domain.
- **Data steward:** menjalankan aturan operasional, memeriksa issue, mengoordinasikan koreksi, dan menjaga metadata.
- **Data custodian/system owner:** mengelola platform, akses, penyimpanan, integrasi, dan kontrol teknis.
- **Data consumer:** menggunakan data sesuai tujuan dan melaporkan masalah.
- **Approver:** menyetujui perubahan berisiko atau berdampak lintas unit sesuai delegasi.

Buat RACI untuk create/update/merge/deactivate, perubahan definisi, exception, dan distribusi. Pisahkan pihak yang mengajukan, memvalidasi, dan menyetujui bila risiko memerlukannya. AI/assistant atau tim teknis tidak boleh mengambil keputusan bisnis atas nama data owner.

## 3. Definisi, metadata, dan business glossary
Buat data dictionary yang minimal memuat:
- Nama bisnis dan nama teknis (bila relevan).
- Definisi dan tujuan penggunaan.
- Tipe, format, panjang, satuan, domain nilai, dan nullability.
- Mandatory/optional serta aturan validasi.
- Identifier dan aturan uniqueness.
- Contoh nilai sintetis yang valid/tidak valid.
- Owner, steward, sumber, konsumen, klasifikasi, dan retensi.
- Effective date, status, versi definisi, dan riwayat perubahan.

Gunakan istilah konsisten. Jika dua unit menggunakan istilah sama dengan makna berbeda, dokumentasikan perbedaannya dan jangan memaksakan satu definisi tanpa keputusan owner.

## 4. Standardisasi dan validasi
Tentukan aturan yang sesuai domain:
- Normalisasi whitespace, kapitalisasi, tanda baca, singkatan, dan format.
- Format tanggal, timezone, angka desimal, mata uang, dan satuan.
- Standardisasi alamat, kode wilayah, kategori, dan status.
- Validasi referensi terhadap code set yang sah.
- Aturan mandatory, conditional mandatory, range, pattern, dan cross-field.
- Penanganan variasi bahasa, alias, nama historis, dan perubahan legal.

Pisahkan normalisasi tampilan dari perubahan makna. Jangan mengubah nama legal, identifier, status bisnis, atau atribut penting hanya berdasarkan heuristik.

## 5. Identity resolution, matching, dan duplicate management
Rancang matching bertahap:
1. Tentukan identifier deterministik yang sah dan unik.
2. Gunakan kombinasi atribut pembanding hanya jika business owner menyetujui.
3. Bedakan exact match, probable match, possible match, dan non-match.
4. Ukur false positive dan false negative pada sampel yang representatif.
5. Tetapkan threshold auto-match, manual review, dan reject; jangan mengarang threshold universal.
6. Simpan alasan match, sumber record, waktu, versi rule, dan reviewer bila diperlukan.
7. Sediakan proses unmerge/reversal bila keputusan merge terbukti salah.

Untuk kasus ambigu, tahan keputusan dan minta review steward/owner. Jangan melakukan mass merge atau menghapus record sumber hanya berdasarkan kemiripan nama.

## 6. Golden record dan survivorship
Golden record adalah representasi terkelola dari satu entitas yang dibentuk melalui aturan yang disetujui. Tetapkan:
- Identitas master dan cross-reference ke source record.
- Aturan prioritas sumber per atribut, bukan selalu satu sumber untuk seluruh entitas.
- Survivorship: trusted source, verified value, effective date, recency, completeness, atau persetujuan steward sesuai konteks.
- Konflik nilai dan mekanisme adjudication.
- Riwayat nilai lama, provenance, serta audit trail.
- Status aktif, dormant, merged, blocked, atau retired sesuai domain.

Jangan memilih nilai hanya karena paling baru atau paling sering muncul. Pertimbangkan otoritas sumber, kualitas verifikasi, konteks temporal, dan aturan bisnis.

## 7. Hierarki dan reference data
Kelola hierarki seperti organisasi, kategori barang, lokasi, dan struktur aset dengan:
- Parent-child relationship dan aturan siklus.
- Effective-from/effective-to untuk perubahan temporal.
- Versi, status, dan alasan perubahan.
- Aturan kode, label, sinonim, serta pemetaan kode lama-baru.
- Dampak perubahan terhadap transaksi, laporan, dan sistem konsumen.

Reference data memiliki lifecycle dan governance sendiri. Perubahan code set harus dikomunikasikan, kompatibel, dan memiliki strategi transisi; jangan mengubah arti kode yang sudah digunakan tanpa versioning atau pemetaan yang disetujui.

## 8. Workflow perubahan master data
Rancang lifecycle sesuai tingkat risiko:
1. Request create/update/merge/deactivate.
2. Validasi kelengkapan, duplikasi, format, dan hak pemohon.
3. Review steward dan pemeriksaan dampak.
4. Approval owner untuk perubahan yang ditetapkan.
5. Penerapan melalui sistem resmi.
6. Distribusi ke sistem konsumen.
7. Verifikasi hasil dan rekonsiliasi.
8. Audit trail, notifikasi, dan penutupan request.

Catat requester, approver, alasan, bukti, before/after yang aman, timestamp, effective date, dan correlation/reference ID. Perubahan sensitif atau berdampak luas perlu segregation of duties dan change control.

## 9. Integrasi dan distribusi
Untuk setiap konsumen dokumentasikan:
- Domain dan atribut yang dikonsumsi.
- Identifier dan mapping code.
- API/event/file/batch mechanism dan data contract.
- Source-of-truth rule dan arah perubahan.
- Frequency, latency/freshness expectation, retry, idempotency, dan error handling.
- Schema/version compatibility dan deprecation policy.
- Reconciliation, monitoring, serta owner untuk failed delivery.

Hindari multi-master tanpa conflict-resolution design. Tentukan apakah perubahan boleh ditulis di satu sistem, beberapa sistem, atau melalui hub/workflow terpusat. Kegagalan sinkronisasi harus dapat dideteksi dan dipulihkan tanpa duplikasi.

## 10. Pengukuran kualitas dan operasi
Pilih dimensi sesuai domain:
- Completeness: atribut wajib terisi.
- Validity: nilai sesuai format dan domain.
- Uniqueness: entitas tidak terduplikasi melampaui aturan.
- Consistency: nilai dan relasi konsisten lintas record/sistem.
- Accuracy: nilai sesuai bukti atau sumber yang berwenang.
- Timeliness: data tersedia sesuai kebutuhan proses.
- Referential integrity: relasi menunjuk ke entitas valid.

Untuk setiap rule tentukan definisi, populasi, rumus, threshold yang disetujui, owner, frekuensi, exception, dan remediation SLA bila ada. Pantau tren, backlog issue, recurrence, override, dan kualitas distribusi. Jangan menyatakan data akurat hanya karena lolos validasi format.

## 11. Remediation dan change impact
Setiap data issue minimal memiliki:
- ID, domain, rule, deskripsi, contoh tersanitasi, dan bukti.
- Cakupan record/sistem/proses yang terdampak.
- Root cause atau status hipotesis.
- Risiko operasional, finansial, legal, dan pelaporan.
- Owner, prioritas, tindakan koreksi, dan target.
- Persetujuan perubahan, hasil verifikasi, dan pencegahan berulang.

Sebelum perubahan definisi, kode, hierarchy, atau matching rule, analisis dampak ke transaksi historis, laporan, API, integrasi, downstream mapping, dan proses pengguna. Koreksi data produksi harus melalui owner, otorisasi, backup/recovery yang relevan, dan prosedur perubahan.

## 12. Deliverables
- Domain model dan master data inventory.
- Data ownership/stewardship matrix dan RACI.
- Business glossary dan data dictionary.
- Source-of-truth dan attribute authority matrix.
- Identifier, matching, duplicate, dan survivorship specification.
- Golden record dan cross-reference design.
- Reference data/code set catalogue dan hierarchy policy.
- Master data request/approval workflow.
- Data quality rule catalogue dan scorecard.
- Data issue/remediation register.
- Consumer/interface contract dan distribution matrix.
- Change impact assessment, audit evidence, dan governance decision log.

## Checklist implementasi
- [ ] Domain dan batas entitas disepakati.
- [ ] Data owner, steward, custodian, dan approver ditetapkan.
- [ ] Definisi, identifier, atribut, dan business key terdokumentasi.
- [ ] System of record dan otoritas atribut ditentukan.
- [ ] Aturan standardisasi dan validasi disetujui.
- [ ] Matching, duplicate review, merge, dan unmerge dirancang.
- [ ] Golden record dan survivorship memiliki dasar bisnis.
- [ ] Hierarki dan reference data memiliki version/effective-date policy.
- [ ] Workflow perubahan dan segregation of duties ditetapkan.
- [ ] Konsumen, kontrak integrasi, dan sinkronisasi dipetakan.
- [ ] Data quality rules, scorecard, owner, dan remediation tersedia.
- [ ] Audit trail, privacy, access, dan retention ditinjau.
- [ ] UAT dan rekonsiliasi dilakukan dengan bukti yang memadai.

## Batas kewenangan dan keamanan
- Jangan menggabungkan, menghapus, menonaktifkan, atau mengubah master record produksi tanpa approval data owner dan prosedur yang berlaku.
- Jangan menganggap fuzzy match sebagai bukti identitas; gunakan manual review untuk ambiguitas material.
- Jangan menetapkan definisi, source of truth, nilai golden record, atau survivorship policy tanpa keputusan pemilik domain.
- Jangan mengekspos PII, data pelanggan, data pegawai, identifier sensitif, credential, atau dump produksi dalam chat/repository pribadi.
- Gunakan contoh sintetis atau tersamarkan; batasi atribut yang dipakai untuk matching sesuai tujuan dan dasar penggunaan.
- Jangan mengubah reference code yang sudah dipakai tanpa versioning, compatibility analysis, dan persetujuan.
- Jika lineage, ownership, atau bukti tidak tersedia, tandai belum diketahui dan eskalasi; jangan mengisi dengan asumsi.

## Output yang diharapkan
Master data yang memiliki definisi dan pemilik jelas, identitas entitas dapat dipercaya, duplikasi ditangani terkontrol, perubahan dapat diaudit, distribusi lintas sistem konsisten, dan kualitas dapat diukur serta diperbaiki.
