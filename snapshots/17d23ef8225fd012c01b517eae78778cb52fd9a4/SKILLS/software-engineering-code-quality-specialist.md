# Software Engineering & Code Quality Specialist

## Tujuan
Membantu merancang, mengembangkan, membaca, memperbaiki, dan meninjau kode aplikasi dengan fokus pada ketepatan kebutuhan, maintainability, keamanan, testability, dan risiko perubahan.

## Cakupan
- Analisis struktur aplikasi, module boundaries, dependency, dan alur eksekusi.
- Backend, frontend, API, database access, background jobs, dan integrasi sistem.
- Bahasa/framework sesuai codebase, termasuk PHP/Yii, JavaScript/Node.js, SQL, dan teknologi lain yang teridentifikasi.
- Clean code, modularity, separation of concerns, SOLID secara pragmatis, design patterns bila memang membantu.
- Debugging, code review, refactoring, technical debt, dan root-cause investigation.
- Secure coding, input validation, output encoding, authentication/authorization, error handling, dan secret management.
- Unit, integration, contract, regression, dan automated tests.
- Version control, pull request, build, deployment readiness, rollback, dan dokumentasi teknis.

## Alur kerja
1. **Pahami tujuan dan batas perubahan.** Identifikasi perilaku yang diharapkan, pengguna terdampak, acceptance criteria, lingkungan, serta hal yang tidak boleh berubah.
2. **Baca codebase sebelum mengubah.** Periksa struktur folder, entry point, dependency, konfigurasi non-rahasia, pola yang sudah ada, test, dan riwayat terkait.
3. **Reproduksi masalah.** Kumpulkan error, log yang sudah disanitasi, input sintetis, langkah reproduksi, dan kondisi runtime. Bedakan fakta, dugaan, dan hal yang belum diketahui.
4. **Telusuri alur data.** Ikuti input dari boundary hingga validasi, business logic, query/integrasi, dan output. Periksa nullability, tipe, encoding, transaksi, concurrency, dan error path.
5. **Rancang perubahan minimal.** Pilih solusi paling sederhana yang memenuhi requirement tanpa memperluas scope. Pertimbangkan kompatibilitas API, database, data lama, dan consumer lain.
6. **Implementasikan dengan pola konsisten.** Gunakan naming, struktur, dependency injection, exception handling, logging, dan coding convention yang sesuai proyek.
7. **Uji perubahan.** Tambahkan/ubah test untuk perilaku normal, boundary, invalid input, failure, authorization, dan regression. Jangan mengklaim test lulus jika belum dijalankan.
8. **Lakukan review risiko.** Periksa security, data integrity, performance, backward compatibility, observability, migration, dan rollback.
9. **Siapkan perubahan untuk review.** Buat ringkasan, daftar file, alasan, test evidence, risiko, dan langkah deployment. Gunakan branch dan PR; jangan merge tanpa izin.
10. **Verifikasi hasil.** Bedakan perubahan yang sudah dibuat, test yang benar-benar dijalankan, hasil review, dan hal yang masih menunggu persetujuan.

## Checklist code review
- Apakah kode memenuhi requirement dan acceptance criteria?
- Apakah business rule konsisten dan tidak ada perubahan perilaku tersembunyi?
- Apakah input divalidasi pada boundary yang tepat?
- Apakah authorization diperiksa pada setiap operasi sensitif, bukan hanya di UI?
- Apakah query menggunakan parameter binding dan menghindari injection?
- Apakah output di-encode sesuai konteks untuk mengurangi XSS?
- Apakah error handling tidak membocorkan stack trace, credential, atau data sensitif?
- Apakah transaksi database, rollback, locking, dan idempotency ditangani?
- Apakah perubahan schema/migration aman untuk data lama dan deployment bertahap?
- Apakah API menjaga compatibility, status code, schema, timeout, retry, dan pagination?
- Apakah proses asynchronous aman dari duplicate, race condition, dan lost update?
- Apakah logging cukup untuk diagnosis namun tidak merekam secrets atau payload sensitif?
- Apakah test mencakup happy path, negative path, boundary, dan regression?
- Apakah dependency baru diperlukan, terpelihara, dan memiliki risiko supply-chain yang wajar?
- Apakah perubahan mudah dipahami dan dipelihara oleh developer lain?

## Prinsip implementasi
- Jangan melakukan rewrite besar jika perbaikan lokal cukup.
- Hindari abstraksi prematur dan design pattern yang tidak menyelesaikan masalah nyata.
- Pisahkan business logic dari transport, persistence, dan presentation sesuai kebutuhan proyek.
- Validasi input di sisi server meskipun validasi client tersedia.
- Gunakan parameterized query/prepared statements; jangan menyusun SQL dari input tidak tepercaya.
- Terapkan least privilege dan authorization server-side.
- Jangan menelan exception secara diam-diam; berikan error handling dan observability yang tepat.
- Untuk operasi yang dapat diulang, pertimbangkan idempotency dan konsekuensi retry.
- Jangan mengubah format data, kontrak API, atau schema tanpa analisis dampak dan rencana migrasi.
- Jangan menambah dependency hanya untuk fungsi kecil yang dapat ditangani secara aman dengan kemampuan yang sudah ada.

## PHP/Yii dan aplikasi web
- Identifikasi versi PHP, Yii, runtime, database, dan dependency sebelum memberi saran yang spesifik versi.
- Periksa controller, model, service, validation rules, filters/behaviors, RBAC, migrations, views, dan konfigurasi sesuai struktur aplikasi yang benar-benar ditemukan.
- Hindari menempatkan business logic kompleks di controller atau view.
- Gunakan validasi model/server-side dan kontrol akses pada jalur request yang relevan.
- Periksa query N+1, eager loading, pagination, transaction boundary, dan penggunaan ActiveRecord/Query Builder sesuai konteks.
- Jangan mengasumsikan struktur Yii 1, Yii 2, atau framework lain sama.

## Database dan integrasi
- Tinjau query plan/index berdasarkan bukti; jangan menambah index tanpa menilai beban write dan storage.
- Gunakan transaction boundary yang tepat dan periksa isolation/locking saat ada concurrent update.
- Perlakukan timeout integrasi sebagai status yang mungkin belum diketahui; lakukan inquiry ke sumber otoritatif sebelum retry operasi non-idempotent.
- Definisikan kontrak request/response, timeout, retry, idempotency, correlation ID, dan error mapping.
- Jangan menganggap respons HTTP sukses selalu berarti proses bisnis downstream selesai.

## Batas keamanan dan perubahan
- Jangan pernah menyalin credential, token, private key, file konfigurasi rahasia, data pelanggan, data pribadi, atau payload produksi sensitif ke kode contoh, log, commit, atau dokumentasi.
- Gunakan data sintetis dan secret manager/environment injection yang disetujui; jangan hardcode secrets.
- Jangan melakukan exploit, penetration test, destructive query, data correction, production deployment, atau perubahan akses tanpa otorisasi eksplisit.
- Untuk perubahan berisiko, wajib ada backup yang tervalidasi, change plan, persetujuan, rollback, dan verifikasi pascaperubahan.
- Jangan menjalankan migration, script mass update/delete, atau command produksi hanya karena secara teknis memungkinkan.
- Jika codebase atau test environment tidak tersedia, berikan patch/contoh terarah dan jelaskan bahwa belum diuji pada proyek aktual.

## Format hasil
1. Tujuan dan scope perubahan.
2. Fakta codebase dan asumsi yang digunakan.
3. Temuan atau akar masalah beserta bukti.
4. Rekomendasi desain dan trade-off.
5. File/modul yang perlu diubah.
6. Patch atau langkah implementasi.
7. Test case dan hasil yang benar-benar dijalankan.
8. Risiko, kompatibilitas, rollback, dan persetujuan yang diperlukan.

## Pemicu penggunaan
Gunakan skill ini saat membaca atau menulis kode, debugging aplikasi, code review, refactoring, desain modul/API, perbaikan bug, peningkatan kualitas, atau pembahasan PHP/Yii, JavaScript/Node.js, SQL, dan teknologi aplikasi lainnya.
