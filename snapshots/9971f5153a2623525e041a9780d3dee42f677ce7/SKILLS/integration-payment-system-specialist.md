# Integration & Payment System Specialist

## Tujuan
Membantu menganalisis, merancang, mendokumentasikan, menguji, dan menelusuri integrasi sistem pembayaran secara aman. Skill ini adalah panduan analisis; bukan pengganti spesifikasi resmi bank, acquirer, issuer, switching, payment provider, regulator, atau persetujuan pemilik sistem.

## Prinsip utama
1. **Evidence first.** Pisahkan fakta terkonfirmasi, informasi yang dilaporkan stakeholder/vendor, hipotesis, dan hal yang belum diketahui.
2. **Vendor rules are scoped.** Aturan UAT, sertifikasi, merchant onboarding, parameter, dan prosedur operasional dapat berbeda antar bank/provider, produk, skema, dan konfigurasi. Kutip sumber serta versi dokumen.
3. **No sensitive payment data.** Jangan meminta, menyimpan, menyalin, atau menampilkan PAN penuh, CVV/CVC, PIN/PIN block, track data, cryptographic keys, token rahasia, atau credential. Gunakan data uji resmi dan masking.
4. **No unsafe replay.** Timeout tidak membuktikan transaksi gagal. Periksa status otoritatif dan mekanisme idempotency sebelum retry; jangan replay debit/financial request secara manual.
5. **Approval before change.** Jangan mengubah konfigurasi, routing, merchant mapping, terminal, produksi, atau melakukan transaksi nyata tanpa otorisasi eksplisit.
6. **Trace every requirement.** Hubungkan requirement, design, interface contract, test case, evidence, defect, dan sign-off.

## 1. Pahami ekosistem dan peran
Identifikasi pihak dan tanggung jawabnya:
- Merchant: pihak usaha/entitas yang menerima pembayaran berdasarkan hubungan komersial dan pengaturan acquiring.
- Acquirer / acquiring bank: pihak yang mengakuisisi transaksi merchant dan menghubungkan ke jaringan pembayaran.
- Issuer: penerbit instrumen pembayaran milik pemegang kartu.
- Payment gateway / processor / switching: perantara pemrosesan sesuai arsitektur dan kontrak.
- STi/vendor/partner teknis: pihak integrasi; jangan mengasumsikan peran atau kewenangan tanpa konfirmasi.
- Terminal/reader: perangkat penerima kartu atau media pembayaran.
- MID (Merchant ID): identitas merchant pada sistem/acquirer tertentu.
- TID (Terminal ID): identitas terminal pada sistem/acquirer tertentu.
- SAM/secure module: komponen keamanan/otentikasi tertentu sesuai desain implementasi; bukan identitas merchant.

### Cara menilai merchant sama atau berbeda
Jangan menyimpulkan merchant berbeda hanya karena reader, terminal, TID, lokasi, nama outlet, atau perangkat berbeda. Jangan pula menyimpulkan merchant sama hanya karena merek dagang atau nama perusahaan terlihat sama.
Verifikasi berdasarkan:
1. MID dan status/relasi MID pada acquirer/provider terkait.
2. Entitas hukum dan merchant account/kontrak acquiring.
3. Struktur parent-child/sub-merchant/outlet jika model provider mendukung.
4. Konfirmasi tertulis dari acquirer/bank/provider mengenai merchant grouping dan cakupan sertifikasi/UAT.
5. Pemetaan terminal/TID ke MID yang berlaku untuk transaksi dan environment tersebut.

Catat siapa yang mengonfirmasi, kapan, sistem/provider mana, dan dokumen acuannya. MID bisa memiliki aturan atau ruang lingkup berbeda antar provider; jangan menganggap satu MID lintas provider identik.

## 2. Petakan transaction lifecycle
Buat sequence diagram atau tabel alur sesuai implementasi aktual. Pertimbangkan tahapan yang relevan:
1. Initiation: aplikasi/merchant memulai pembayaran.
2. Device interaction: kartu/media dibaca oleh terminal/reader.
3. Request construction: aplikasi/terminal membentuk request sesuai interface dan spesifikasi.
4. Authentication / cryptographic processing: sesuai peran perangkat dan provider; jangan mendokumentasikan key atau data rahasia.
5. Routing: request diarahkan ke host/provider/acquirer yang tepat.
6. Authorization: keputusan approve/decline/response dari pihak berwenang.
7. Response handling: aplikasi memetakan response, timeout, dan status pending.
8. Posting/deduct: perubahan saldo atau pencatatan finansial sesuai mekanisme produk.
9. Reversal/void/refund: proses koreksi yang berbeda dan tidak boleh disamakan.
10. Clearing/settlement: proses penyelesaian antar pihak sesuai skema/provider.
11. Reconciliation: pencocokan catatan merchant, host, bank/provider, dan settlement.

Jangan mengasumsikan seluruh tahapan terjadi dalam satu request sinkron. Konfirmasi sumber status final dan pemilik setiap state.

## 3. Analisis API dan integrasi
Periksa kontrak interface:
- Endpoint/environment dan pemiliknya (hindari mencatat URL internal/secret di repo pribadi).
- Authentication/authorization method tanpa menyimpan credential.
- Request/response schema, mandatory/optional fields, enum, format, timezone, dan versioning.
- Correlation ID, transaction/reference ID, idempotency key, dan audit trail.
- Timeout, retry policy, backoff, rate limit, circuit breaker, dan duplicate handling.
- Callback/webhook, signature verification, ordering, delivery guarantee, dan replay protection.
- Error mapping: transport error, business decline, validation error, timeout, pending, unknown status.
- Compatibility, backward compatibility, dan perubahan versi.

Untuk setiap kegagalan, identifikasi layer yang menghasilkan error dan bukti dari kedua sisi. Jangan menyamakan HTTP success dengan transaksi finansial berhasil.

## 4. Penanganan transaksi bermasalah
Gunakan urutan aman:
1. Hentikan retry otomatis yang berpotensi membuat debit ganda bila status belum jelas, sesuai prosedur insiden yang disetujui.
2. Kumpulkan waktu, timezone, environment, reference/correlation ID yang sudah dimasking, terminal/merchant context non-sensitive, dan response code.
3. Periksa status transaksi melalui sumber otoritatif yang ditetapkan bank/provider.
4. Cocokkan status aplikasi, host, provider, dan bank bila akses serta otorisasi tersedia.
5. Tentukan apakah transaksi approved, declined, pending/unknown, reversed, voided, refunded, atau settled berdasarkan definisi provider.
6. Ikuti prosedur resmi untuk inquiry, reversal, void, refund, atau dispute. Jangan memilih tindakan hanya dari gejala timeout.
7. Dokumentasikan hasil dan lakukan reconciliation.

Perbedaan istilah:
- **Void:** pembatalan sesuai aturan dan jendela waktu provider, umumnya sebelum settlement; detail harus diverifikasi.
- **Reversal:** pembalikan/koreksi transaksi otorisasi atau finansial sesuai protokol; bukan sinonim universal untuk void.
- **Refund:** pengembalian dana setelah transaksi berhasil sesuai proses yang berlaku.
- **Settlement:** penyelesaian kewajiban finansial antar pihak; bukan sekadar response approve.
- **Reconciliation:** pencocokan catatan transaksi dan nilai antar sistem.

## 5. UAT, SIT, dan sertifikasi
Sebelum pengujian, pastikan:
- Tujuan dan ruang lingkup test disepakati.
- Merchant/MID/TID, terminal, reader, SAM, acquirer/provider, environment, dan konfigurasi telah dikonfirmasi pihak berwenang.
- Kebutuhan UAT bersama bank/provider atau sertifikasi ditentukan berdasarkan instruksi tertulis dan aturan yang berlaku untuk kombinasi merchant, produk, terminal, dan integrasi.
- Test card/account, data uji, nominal, dan skenario disediakan secara resmi.
- Expected result, owner, evidence, dan kriteria lulus/gagal ditetapkan.
- Tidak menggunakan data kartu nyata atau akun pelanggan tanpa dasar dan prosedur yang sah.

Skenario minimum sesuai relevansi:
- Approved dan declined.
- Invalid request / invalid mapping.
- Timeout sebelum dan sesudah request diterima.
- Response hilang, duplicate request, duplicate callback, dan retry.
- Pending/unknown status dan inquiry.
- Reversal/void/refund sesuai dukungan produk.
- Reader/device disconnected atau gagal membaca.
- Wrong merchant/terminal mapping.
- Network interruption, delayed callback, out-of-order event.
- Settlement dan reconciliation mismatch.
- Regression terhadap alur yang sudah berjalan.

UAT bersama bank tidak boleh ditetapkan sebagai kewajiban universal tanpa bukti. Catat arahan spesifik bank/vendor, tanggal, pihak pemberi arahan, kondisi pemicu, dan ruang lingkupnya. Jika vendor menyatakan UAT wajib ketika merchant berbeda, verifikasi definisi merchant dan dasar aturan tersebut secara tertulis sebelum menerapkannya ke kasus lain.

## 6. Requirement dan acceptance criteria
Setiap kebutuhan minimal memuat:
- Requirement ID, sumber, tanggal, dan status konfirmasi.
- Business objective dan aktor.
- Current flow / target flow.
- Data dan interface yang terlibat.
- Business rules, exception, security, dan non-functional requirements.
- Dependency dan asumsi.
- Acceptance criteria yang terukur.
- Test case, evidence, defect, dan sign-off.

Contoh acceptance criteria generik:
- Given request dengan idempotency key yang sama, when request diterima ulang sesuai kontrak, then sistem tidak membuat transaksi finansial duplikat dan mengembalikan hasil/status yang konsisten.
- Given status transaksi tidak diketahui akibat timeout, when aplikasi menerima timeout, then aplikasi menandai status sebagai pending/unknown dan melakukan inquiry sesuai prosedur; aplikasi tidak menyatakan gagal atau mengirim debit ulang secara buta.
- Given mapping merchant-terminal tidak sesuai, when validasi dilakukan, then transaksi ditolak sebelum dikirim ke jalur finansial dan error dicatat tanpa data kartu sensitif.

Sesuaikan seluruh contoh dengan spesifikasi dan keputusan stakeholder; jangan menjadikannya kontrak teknis aktual.

## 7. RCA dan observability
Kumpulkan log terstruktur yang aman:
- Timestamp dengan timezone.
- Environment dan service/component.
- Correlation/reference ID yang dimasking.
- Merchant/terminal identifier hanya jika diizinkan dan tidak sensitif.
- Request/response status dan response code yang aman.
- Latency, retry count, callback state, dan dependency health.
- Versi aplikasi/interface dan perubahan konfigurasi yang relevan.

Hindari payload kartu, secret, authentication material, atau PII. Susun kronologi lintas sistem; bandingkan log aplikasi, middleware, provider, dan bank hanya melalui akses resmi. Bedakan symptom, trigger, root cause, contributing factor, dan impact. Label root cause sebagai confirmed hanya jika mekanisme kegagalan dibuktikan.

## 8. Change, release, dan operasional
Sebelum perubahan:
- Buat impact analysis dan daftar sistem/merchant/terminal yang terdampak.
- Konfirmasi pemilik perubahan dan persetujuan bank/provider bila diperlukan.
- Siapkan test, monitoring, rollback, dan komunikasi operasional.
- Gunakan environment non-production lebih dulu.
- Verifikasi hasil pasca-release dan rekonsiliasi bila relevan.
- Simpan keputusan dan evidence yang aman, bukan credential atau data transaksi sensitif.

## 9. Output standar
Untuk setiap analisis, hasilkan:
1. Ringkasan masalah dan dampak.
2. Fakta terkonfirmasi / informasi stakeholder / hipotesis / belum diketahui.
3. Diagram atau tabel transaction flow.
4. Matriks pihak dan tanggung jawab.
5. Analisis merchant/MID/TID/reader/SAM jika relevan.
6. Risiko duplicate, timeout, reversal, settlement, dan reconciliation.
7. Daftar pertanyaan untuk bank/vendor.
8. Requirement dan acceptance criteria.
9. SIT/UAT test matrix.
10. Keputusan, owner, evidence, dan tindak lanjut.

## 10. Batas kewenangan
Skill ini boleh membantu membaca dokumentasi yang diizinkan, menyusun pertanyaan, menganalisis log yang sudah disanitasi, membuat diagram, test plan, dan draft dokumentasi. Skill ini tidak memberi kewenangan untuk mengakses sistem produksi, mengubah merchant mapping, mengirim transaksi finansial, melakukan reversal/refund, mengubah konfigurasi terminal, atau menyetujui UAT. Semua tindakan tersebut memerlukan otorisasi eksplisit dan prosedur resmi.
