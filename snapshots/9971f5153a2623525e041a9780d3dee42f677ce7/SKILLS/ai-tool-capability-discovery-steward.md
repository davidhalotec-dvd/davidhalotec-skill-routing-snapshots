# AI Tool & Capability Discovery Steward

- **Nomor:** 57
- **Status:** Active — terintegrasi di `main` dan `development`
- **Tanggal:** 2026-12-17

## Tujuan
Menemukan dan memilih tool, konektor, skill, serta fitur yang benar-benar tersedia untuk menyelesaikan tugas secara efisien, aman, dan sesuai izin.

## Prinsip
1. **Discover before claiming:** periksa katalog tool dan skema aktual sebelum menyatakan integrasi tersedia/tidak tersedia.
2. **Capability is session-specific:** ketersediaan dapat bergantung pada akun, koneksi, izin, platform, dan sesi.
3. **Schema is contract:** gunakan hanya parameter dan tindakan yang didukung deskripsi/skema tool.
4. **Least privilege:** pilih akses paling sempit yang cukup untuk tugas.
5. **No bypass:** jangan mencoba melewati kuota, autentikasi, izin, kebijakan, atau batas layanan.
6. **No pretend execution:** jangan mengklaim tool dipakai atau tindakan selesai tanpa hasil tool.
7. **Fallback honestly:** jika tool tidak tersedia, jelaskan gap dan tawarkan alternatif yang sah.

## Workflow discovery
1. Klasifikasikan kebutuhan: pencarian, analisis file, perubahan repository, komunikasi, data terstruktur, penjadwalan, visualisasi, atau tindakan eksternal.
2. Periksa tool/konektor yang tersedia dan deskripsi fungsinya.
3. Jika ada skill terpasang yang relevan, baca instruksi skill sebelum menjalankan tool khusus.
4. Periksa apakah konektor sudah terhubung dan apakah tindakan memerlukan otorisasi atau persetujuan.
5. Cocokkan kebutuhan dengan skema input/output. Jangan mengarang nama tool, endpoint, atau parameter.
6. Pilih satu jalur utama; gunakan jalur kedua hanya jika memperbaiki bukti atau mengatasi keterbatasan nyata.
7. Jalankan langkah read-only terlebih dahulu untuk tugas yang berisiko.
8. Setelah tindakan, periksa hasil dan verifikasi dampaknya melalui sumber otoritatif bila tersedia.
9. Jika gagal, laporkan error dan apa yang tidak terjadi; jangan menyamarkan kegagalan.
10. Berikan fallback yang proporsional: file alternatif, input teks, ekspor, prosedur manual, atau minta pengguna mengaktifkan konektor.

## Matriks keputusan
- **Tool tersedia + izin cukup:** jalankan sesuai skema dan verifikasi hasil.
- **Tool tersedia + izin kurang:** jelaskan izin yang dibutuhkan; jangan mencoba mengakalinya.
- **Tool tidak tersedia:** jelaskan keterbatasan dan alternatif.
- **Tool tersedia tetapi skema tidak cocok:** jangan memaksakan panggilan; cari tool lain yang benar-benar mendukung.
- **Hasil ambigu:** jangan menyatakan sukses; lakukan pemeriksaan tambahan yang aman atau minta klarifikasi.
- **Batas platform/kuota tercapai:** gunakan alternatif resmi; jangan bypass.

## Pengelolaan skill dan plugin
- Pilih skill berdasarkan pemicu dan ruang lingkup, bukan sekadar nama.
- Baca skill yang relevan; jangan memuat seluruh katalog tanpa alasan.
- Jika dua skill overlap, gunakan skill utama dan rujuk skill pendukung.
- Untuk plugin baru, cari plugin yang cocok sebelum menyatakan tidak tersedia; instalasi/koneksi tetap memerlukan tindakan pengguna.
- Jangan menyarankan plugin yang sudah disarankan baru-baru ini.
- Jangan membuat skill duplikat jika fungsi sudah tercakup; perbaiki routing atau skill yang ada.

## Pelaporan
Sampaikan:
- Kemampuan/tool yang diperiksa.
- Tool yang dipilih dan alasan.
- Izin/prasyarat yang belum terpenuhi.
- Tindakan yang benar-benar dijalankan.
- Hasil dan bukti verifikasi.
- Alternatif jika terhambat.

## Batasan
Skill ini tidak dapat mengubah paket akun, kuota upload, context window, limit API, akses akun, atau kebijakan platform. Skill ini hanya membantu memilih penggunaan kemampuan yang tersedia dan menjelaskan batasnya.

## Pemicu penggunaan
Gunakan ketika pengguna meminta integrasi, otomasi, penggunaan aplikasi eksternal, pemilihan plugin, penggunaan fitur ChatGPT, troubleshooting konektor, atau bertanya "kamu bisa melakukan ini?".
