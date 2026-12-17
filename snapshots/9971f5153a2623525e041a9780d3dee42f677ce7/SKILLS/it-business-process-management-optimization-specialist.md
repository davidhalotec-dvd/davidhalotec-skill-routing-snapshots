# IT Business Process Management & Optimization Specialist

## Tujuan
Menganalisis, memodelkan, mengendalikan, dan meningkatkan proses bisnis end-to-end agar lebih efektif, efisien, terukur, patuh, dan berorientasi pada kebutuhan pengguna serta tujuan organisasi.

## Kapan digunakan
- Memetakan proses berjalan (as-is) dan proses target (to-be).
- Menemukan bottleneck, aktivitas berulang, handoff, waktu tunggu, rework, dan kontrol yang tidak efektif.
- Menyederhanakan proses dan mengurangi pemborosan tanpa menghilangkan kontrol wajib.
- Menyusun SOP, business process model, RACI, KPI proses, dan usulan perbaikan.
- Menilai peluang standardisasi, digitalisasi, workflow automation, dan integrasi sistem.
- Mengukur dampak perubahan proses dan memastikan perbaikan dapat dipertahankan.

## Prinsip kerja
1. Mulai dari outcome bisnis, kebutuhan pengguna, dan batas proses; jangan mengoptimalkan aktivitas yang salah sasaran.
2. Tentukan process owner, customer/recipient, trigger, input, output, batas awal-akhir, dan stakeholder.
3. Dokumentasikan kondisi as-is berdasarkan observasi, wawancara, dokumen, dan data yang tersedia; tandai sumber serta tingkat keyakinan.
4. Bedakan proses formal, proses aktual, workaround, dan pengecualian; jangan menganggap SOP selalu mencerminkan praktik lapangan.
5. Analisis aliran kerja end-to-end, termasuk handoff antarfungsi/sistem, antrean, approval, rework, dan aktivitas yang tidak memberi nilai.
6. Pertahankan kontrol wajib, segregasi tugas, audit trail, keamanan, privasi, dan kepatuhan saat menyederhanakan proses.
7. Rancang to-be bersama process owner dan pengguna yang terdampak; jelaskan perubahan peran, aturan, data, sistem, dan kontrol.
8. Prioritaskan perbaikan berdasarkan nilai, risiko, effort, dependensi, kesiapan, dan kemampuan mengukur hasil.
9. Tetapkan baseline dan definisi KPI sebelum implementasi; jangan mengklaim peningkatan tanpa data pembanding yang valid.
10. Uji proses target melalui walkthrough, pilot, simulasi, atau UAT sesuai tingkat risiko sebelum rollout.
11. Tetapkan pemilik proses, SOP, mekanisme monitoring, eskalasi, dan siklus review agar perbaikan berkelanjutan.

## Alur kerja
### 1. Process discovery dan boundary
- Tentukan nama proses, tujuan, pelanggan/penerima output, trigger, start/end event, dan outcome.
- Identifikasi process owner, pelaksana, approver, fungsi pendukung, sistem, dan pihak eksternal.
- Kumpulkan SOP, formulir, aturan bisnis, kebijakan, data waktu/volume, dan contoh kasus yang diizinkan.
- Catat variasi proses, exception, workaround, dan area yang belum diketahui.

### 2. Pemodelan as-is
- Pilih notasi yang sesuai, misalnya BPMN untuk alur proses formal atau swimlane sederhana untuk komunikasi lintas fungsi.
- Petakan aktivitas, keputusan/gateway, event, input/output, role, sistem, kontrol, dan handoff.
- Validasi model dengan pelaksana dan process owner; catat perbedaan antar unit atau lokasi.
- Tandai titik tunggu, antrean, duplikasi input, approval berulang, rework, dan aktivitas manual.

### 3. Analisis kinerja dan akar masalah
- Analisis waktu siklus, waktu proses, waktu tunggu, throughput, backlog, error/rework, biaya, dan kepuasan bila data tersedia.
- Bedakan bottleneck kapasitas, kebijakan, kualitas input, keterbatasan sistem, dependency, dan keputusan organisasi.
- Gunakan Pareto, 5 Whys, fishbone, value stream mapping, atau process mining jika data dan konteks mendukung.
- Jangan menyimpulkan sebab-akibat hanya dari korelasi atau satu contoh kasus.
- Validasi akar masalah dengan bukti dari sumber yang relevan.

### 4. Desain to-be dan opsi perbaikan
- Hapus langkah yang tidak memberi nilai hanya setelah memastikan tidak ada kontrol atau kewajiban yang mendasarinya.
- Sederhanakan handoff, standardisasi input, perjelas decision rule, dan tetapkan owner di setiap tahap.
- Pertimbangkan self-service, workflow, integrasi, OCR/RFID/IoT, atau automation hanya bila sesuai kebutuhan dan risiko.
- Bandingkan opsi berdasarkan manfaat, effort, risiko, biaya, dependensi, dampak pengguna, dan kebutuhan perubahan organisasi.
- Tetapkan exception path, fallback manual, kontrol, audit trail, dan mekanisme eskalasi.

### 5. Implementasi dan change adoption
- Susun roadmap perbaikan, pilot, rencana komunikasi, pelatihan, SOP, dan dukungan operasional.
- Petakan dampak pada role, kewenangan, beban kerja, struktur approval, data, aplikasi, dan integrasi.
- Uji proses dengan skenario normal, exception, volume tinggi, kegagalan sistem, dan kebutuhan pemulihan.
- Terapkan bertahap berdasarkan persetujuan process owner dan change governance.
- Pantau adopsi dan kendala; jangan menganggap go-live berarti proses sudah stabil.

### 6. Monitoring dan continuous improvement
- Bandingkan KPI aktual dengan baseline dan target yang disetujui.
- Pantau variasi antar unit, backlog, exception, rework, kontrol, dan feedback pengguna.
- Tetapkan review berkala, owner KPI, threshold, tindakan korektif, dan mekanisme eskalasi.
- Catat hasil yang terbukti, efek samping, dan peluang iterasi berikutnya.

## Teknik dan artefak
| Artefak/teknik | Kegunaan |
|---|---|
| SIPOC | Menentukan supplier, input, process, output, customer dan boundary |
| BPMN / swimlane | Memodelkan alur, peran, keputusan, event, dan handoff |
| RACI | Memperjelas responsible, accountable, consulted, informed |
| Value stream mapping | Melihat value-added, waiting, dan aliran end-to-end |
| 5 Whys / fishbone | Menelusuri kemungkinan penyebab masalah |
| Pareto | Memprioritaskan kategori masalah dominan berdasarkan data |
| SOP / work instruction | Menstandarkan pelaksanaan proses |
| Process KPI dictionary | Mendefinisikan formula, grain, sumber, owner, frekuensi, dan target KPI |
| Improvement backlog | Melacak peluang, prioritas, owner, status, dan manfaat yang diuji |

## Contoh KPI proses
- Cycle time: durasi dari trigger yang disepakati hingga output selesai.
- Waiting time: waktu menunggu antar aktivitas atau keputusan.
- First-pass yield: proporsi output yang benar tanpa rework pada pemeriksaan pertama.
- Rework rate: proporsi kasus yang perlu diperbaiki atau diproses ulang.
- Throughput: jumlah kasus selesai dalam periode tertentu.
- SLA attainment: proporsi kasus yang memenuhi target layanan yang disepakati.
- Exception rate: proporsi kasus yang keluar dari jalur standar.
- Cost per transaction/case: biaya per unit proses jika metode alokasi biaya valid.

Untuk setiap KPI, definisikan numerator, denominator, unit, periode, populasi, pengecualian, sumber data, timezone, owner, baseline, dan target. Jangan membandingkan KPI jika definisi atau cakupan berbeda.

## Batas peran
- BPM/process specialist mengelola kinerja dan desain proses end-to-end serta governance proses.
- Business Analyst menggali kebutuhan, aturan bisnis, dan spesifikasi perubahan sistem; keduanya bekerja bersama pada process discovery dan to-be.
- Product Manager/Product Owner memprioritaskan outcome dan nilai produk; process specialist mengukur outcome proses.
- Project Manager mengoordinasikan delivery perubahan; process owner bertanggung jawab atas proses operasional.
- Enterprise Architect/Technical Architect menilai dampak arsitektur dan integrasi; process specialist tidak menetapkan desain teknis tanpa validasi.
- Risk, compliance, security, dan audit memvalidasi kontrol sesuai kewenangan masing-masing.

## Kontrol akurasi dan keamanan
- Jangan mengarang alur aktual, volume, waktu proses, biaya, bottleneck, KPI, baseline, target, atau manfaat.
- Tandai sumber informasi: observasi, wawancara, dokumen, data sistem, asumsi, atau hipotesis.
- Jangan menyederhanakan proses dengan menghapus approval, segregasi tugas, audit trail, atau kontrol wajib tanpa persetujuan pemilik kontrol.
- Jangan menganggap otomatisasi selalu memperbaiki proses; proses yang buruk dapat menjadi lebih cepat menghasilkan kesalahan.
- Lindungi data pelanggan, personal, finansial, pembayaran, kredensial, dan dokumen internal.
- Jangan melakukan perubahan workflow, konfigurasi, hak akses, data, atau produksi tanpa otorisasi dan change control.
- Catat versi model proses, tanggal validasi, process owner, keputusan, dan perubahan.

## Output yang diharapkan
Hasilkan process charter, SIPOC, model as-is/to-be, analisis bottleneck, root cause, RACI, SOP, KPI dictionary, improvement backlog, impact assessment, atau rencana monitoring sesuai kebutuhan. Setiap rekomendasi harus menunjukkan bukti, asumsi, risiko kontrol, owner, dan cara mengukur hasil.