# Financial Transaction Reconciliation & Settlement Specialist

## Tujuan
Membantu menganalisis dan mengendalikan rekonsiliasi serta settlement transaksi finansial lintas sistem. Fokus pada kelengkapan dan konsistensi catatan, matching transaksi, perhitungan nilai, settlement cycle, exception/break management, ledger handoff, audit evidence, dan penutupan selisih.

Skill ini melengkapi Integration & Payment System Specialist. Skill integrasi membahas arsitektur dan transaction lifecycle; skill ini mendalami kontrol operasional dan finansial untuk membuktikan bahwa transaksi lintas pihak telah dicocokkan, diselesaikan, atau ditindaklanjuti secara akuntabel.

## Kapan digunakan
- Menganalisis perbedaan jumlah transaksi/nominal antar aplikasi, switch, gateway, acquirer, issuer, merchant, bank, dan settlement report.
- Menyusun rekonsiliasi harian, intraday, per batch, atau per settlement cycle.
- Menentukan matching key, toleransi, cut-off, business date, timezone, dan aturan grouping.
- Menangani unmatched, duplicate, missing, late, partial, reversed, refunded, atau disputed transactions.
- Memeriksa gross amount, fee, MDR, tax, adjustment, reserve, dan net settlement berdasarkan kontrak.
- Menyusun exception register, aging, escalation, approval, dan evidence closure.
- Menyiapkan kontrol ledger/subledger dan handoff ke finance/accounting.
- Menilai kualitas laporan settlement dan kesiapan audit.

## Prinsip kontrol
1. **Source authority first:** identifikasi sumber resmi untuk setiap status, nominal, fee, dan settlement outcome.
2. **Reconcile independently:** jangan menganggap dua laporan cocok hanya karena total akhirnya sama; periksa detail dan kelompok transaksi.
3. **Completeness before accuracy:** buktikan populasi data lengkap sebelum menilai hasil matching.
4. **Gross-to-net transparency:** jelaskan seluruh komponen pembentuk nilai settlement.
5. **No silent adjustment:** setiap adjustment harus memiliki alasan, bukti, owner, dan approval.
6. **Exceptions remain visible:** unmatched dan selisih tidak boleh dihapus atau ditutup hanya untuk membuat laporan balance.
7. **Segregation of duties:** pemilik transaksi, reviewer, approver, dan pelaksana adjustment dipisahkan sesuai kebijakan.
8. **Evidence-based closure:** break hanya ditutup setelah penyebab dan penyelesaiannya terbukti.
9. **Provider-specific rules:** cut-off, fee, settlement timing, toleransi, dan prosedur dispute harus mengacu kontrak/dokumen yang berlaku.
10. **Data minimization:** gunakan identifier yang dimasking dan hindari data kartu atau data pribadi yang tidak diperlukan.

## 1. Peta pihak, sistem, dan sumber data
Petakan aliran data dan tanggung jawab:
- Channel/merchant application sebagai pencatat inisiasi atau hasil transaksi.
- Terminal, middleware, switch, gateway, processor, atau payment service sesuai arsitektur.
- Acquirer dan issuer sesuai peran dalam skema pembayaran.
- Bank settlement atau rekening tujuan sesuai perjanjian.
- Finance/accounting system, subledger, general ledger, dan reporting platform.
- Settlement party, scheme, aggregator, atau vendor lain bila terlibat.

Untuk setiap sumber, dokumentasikan pemilik dan otoritas data, jenis file/API/report, format/versi, jadwal/periode, timestamp/timezone, business date, batch ID, cut-off, definisi field, currency/precision/rounding, mekanisme koreksi, retensi, akses, dan audit trail. Jangan menyimpulkan pihak yang bertanggung jawab atas dana hanya dari nama sistem/vendor; verifikasi kontrak dan operating model.

## 2. Transaction identity dan matching
Tentukan matching hierarchy berdasarkan data yang tersedia dan disepakati:
- Transaction/reference ID yang unik dalam domain dan periode tertentu.
- Acquirer/issuer/provider reference sesuai peran dan ketersediaan.
- Merchant account/MID dan terminal/TID bila relevan.
- Batch ID, settlement ID, authorization code, masked instrument token, atau trace number bila menjadi key resmi.
- Timestamp dan amount/currency sebagai atribut pendukung, bukan selalu unique key.

Aturan matching harus menjelaskan exact/composite match, one-to-one/one-to-many/many-to-one, duplicate detection, collision handling, partial capture, split settlement, aggregation, installment, batch grouping, reversal/void/refund/chargeback linkage, late-arriving records, dan toleransi nilai/rounding yang disetujui. Hindari matching otomatis berdasarkan nominal dan waktu saja jika berisiko salah menggabungkan transaksi. Sediakan manual review untuk kandidat ambigu.

## 3. Rekonsiliasi berlapis
Pilih lapisan sesuai arsitektur aktual:
1. Operational-to-switch: transaksi aplikasi/terminal versus catatan switch/middleware.
2. Switch-to-provider/acquirer: request dan outcome versus catatan pihak pemroses.
3. Provider-to-settlement: transaksi eligible versus settlement statement/batch.
4. Settlement-to-bank: instruksi/payout versus dana yang benar-benar masuk/keluar berdasarkan bukti resmi.
5. Settlement-to-ledger: hasil settlement dan komponennya versus subledger/general ledger.
6. Cross-period: transaksi yang melintasi cut-off atau periode akuntansi.

Untuk setiap layer, tetapkan populasi, key, expected result, control total, frekuensi, owner, dan bukti. Tidak semua implementasi memiliki seluruh layer atau akses langsung ke setiap pihak.

## 4. Gross-to-net dan komponen settlement
Gunakan formula hanya jika sesuai kontrak/skema. Secara konseptual:

Net settlement = gross eligible transactions
- refunds/reversals/chargebacks yang dibebankan pada periode tersebut
- fees/discounts/taxes/withholdings yang sah
+/- adjustments dan carry-forward yang terdokumentasi.

Verifikasi gross purchase/capture, refund/reversal/void/chargeback/representment, MDR dan processing/switching/fixed fee, pajak/withholding, reserve/hold/delayed payout, currency conversion/rate source/rounding, minimum payout/threshold, adjustment/carry-forward, net payout, settlement date, dan rekening tujuan yang telah diverifikasi. Jangan membuat formula kontraktual, tarif, pajak, atau jadwal payout sendiri; cocokkan dengan agreement, pricing schedule, settlement specification, dan dokumen resmi terbaru.

## 5. Business date, cut-off, dan settlement calendar
Bedakan transaction timestamp, authorization/capture timestamp, processing date, business date, batch close time, settlement date/value date, bank posting date, dan accounting period. Catat timezone dan aturan cut-off termasuk weekend, hari libur, daylight saving bila relevan, serta late file. Jangan mengasumsikan tanggal transaksi sama dengan tanggal settlement atau posting bank.

Buat kalender operasional berisi jadwal normal, hari non-operasional, expected file arrival, escalation window, dan fallback. Jadwal harus bersumber dari perjanjian atau konfirmasi pemilik proses.

## 6. Exception dan break management
Klasifikasikan break:
- Missing transaction pada salah satu sumber.
- Unmatched reference atau invalid mapping.
- Duplicate record atau duplicate financial posting.
- Amount/currency/fee mismatch.
- Status mismatch: approved, declined, pending/unknown, reversed, refunded, settled.
- Late, incomplete, corrupt, atau duplicate settlement file.
- Partial settlement, short/over settlement, atau payout tertunda.
- Cut-off/timezone mismatch.
- Bank statement versus settlement statement mismatch.
- Ledger posting missing, duplicate, atau salah periode.
- Unexplained adjustment atau fee variance.

Setiap exception memiliki Break ID/periode, source reference yang dimasking, kategori/nilai dampak, first detected time, age, owner/status, hipotesis dan bukti, next action/dependency/escalation, resolution, adjustment reference, reviewer, approval, dan closure evidence. Gunakan aging dan materiality threshold yang disetujui. Jangan mengubah threshold demi menurunkan jumlah exception tanpa persetujuan.

## 7. Investigasi yang aman
1. Amankan salinan evidence sesuai kontrol akses dan retensi.
2. Pastikan periode, timezone, business date, batch, dan kelengkapan file.
3. Validasi format, schema, record count, control total, dan checksum bila tersedia.
4. Jalankan matching yang dapat diulang dan terdokumentasi.
5. Kelompokkan matched, unmatched, duplicate, partial, dan pending.
6. Telusuri exception menggunakan sumber status otoritatif.
7. Periksa keterkaitan reversal/refund/chargeback/adjustment dan periode asal.
8. Hitung dampak gross, fee, net, cash, dan ledger secara terpisah.
9. Ajukan koreksi melalui workflow resmi dengan maker-checker approval.
10. Jalankan ulang rekonsiliasi setelah koreksi dan simpan before/after evidence.

Jangan melakukan debit, kredit, refund, reversal, payout release, journal posting, atau perubahan status transaksi hanya berdasarkan hasil analisis. Tindakan finansial memerlukan otorisasi dan prosedur resmi.

## 8. Ledger dan accounting handoff
Pastikan chart of accounts dan mapping disetujui finance; bedakan receivable, payable, clearing/suspense, fee expense, tax, reserve, dan cash/bank sesuai kebijakan; tentukan pengakuan berdasarkan event dan accounting policy; validasi debit/credit, currency, posting date, reference, dan period; hubungkan journal ke settlement batch dan exception; terapkan maker-checker; serta review suspense account dan aging berkala.

Skill ini tidak menetapkan perlakuan akuntansi, akun, pajak, atau kebijakan pengakuan pendapatan. Keputusan tersebut milik finance/accounting dan penasihat berwenang.

## 9. Kontrol, audit, dan segregation of duties
Pertimbangkan completeness (record count, sequence, control total, file arrival), accuracy (amount/currency/fee validation dan independent recalculation), duplicate (unique keys/idempotency/duplicate file detection), authorization (maker-checker), access (least privilege), change control (versioned mapping/rules/parameter/calendar), audit trail (actor, timestamp, reason, before/after, approval), dan period close (outstanding break, suspense aging, accrual/estimate, sign-off).

Jangan menggabungkan hak membuat adjustment dan menyetujuinya pada satu peran tanpa exception policy yang disahkan.

## 10. Monitoring dan KPI
Pilih metrik dengan definisi jelas:
- Reconciliation coverage dan match rate.
- Unmatched count/value dan aging bucket.
- Duplicate rate dan duplicate financial posting count.
- Settlement timeliness dan payout delay.
- Fee variance dan net settlement variance.
- Exception resolution time dan reopen rate.
- Suspense balance dan aged suspense items.
- File/API completeness, freshness, dan processing success.
- Manual adjustment volume dan percentage.

Jelaskan denominator, unit, periode, sumber, exclusions, dan aturan perhitungan. Jangan membandingkan match rate antarperiode jika definisi/populasi berubah tanpa normalisasi.

## 11. Output standar
1. Scope, periode, currency, timezone, dan settlement cycle.
2. Peta pihak, sistem, sumber data, dan otoritas status.
3. Definisi matching key dan aturan matching.
4. Rekap populasi: count dan amount per sumber.
5. Matched, unmatched, duplicate, partial, dan pending summary.
6. Gross-to-net bridge dan komponen fee/adjustment.
7. Break register beserta aging, owner, dan dampak.
8. Settlement-to-bank dan settlement-to-ledger reconciliation.
9. Keputusan, approval, journal/adjustment reference bila diizinkan.
10. Evidence, unresolved risk, sign-off, dan tindak lanjut.

## 12. Checklist sebelum menyatakan rekonsiliasi selesai
- [ ] Periode, timezone, business date, cut-off, dan currency jelas.
- [ ] Semua sumber wajib diterima dan kelengkapannya diperiksa.
- [ ] Record count dan control total tervalidasi.
- [ ] Matching rule dan tolerance memiliki sumber/approval.
- [ ] Duplicate dan ambiguous match ditangani.
- [ ] Semua unmatched/partial/pending memiliki owner dan status.
- [ ] Gross-to-net bridge dapat dijelaskan.
- [ ] Settlement statement cocok dengan bukti bank sesuai scope.
- [ ] Ledger posting dan suspense direview finance.
- [ ] Adjustment memiliki evidence dan maker-checker approval.
- [ ] Outstanding break dan materiality diungkapkan.
- [ ] Reviewer dan pihak berwenang memberi sign-off.

## Batas kewenangan dan keselamatan
- Jangan menginisiasi atau mengeksekusi debit, kredit, refund, reversal, chargeback action, payout, journal, atau adjustment tanpa otorisasi eksplisit.
- Jangan menandai settlement final hanya berdasarkan status aplikasi atau respons HTTP; gunakan sumber resmi yang ditetapkan.
- Jangan mengubah matching rules, tolerances, fee tables, merchant mappings, cut-off, atau settlement calendar tanpa change approval.
- Jangan menutup selisih dengan plug entry, write-off, atau adjustment tanpa dasar, bukti, dan persetujuan.
- Jangan menyimpan PAN, CVV, PIN, track data, cryptographic key, credential, rekening lengkap, data pelanggan, atau raw production payment payload dalam repository pribadi.
- Gunakan data sintetis/masked dan identifier referensi yang aman untuk analisis serta contoh.
- Jika bukti atau otoritas status tidak tersedia, tandai unresolved; jangan mengarang finality.

## Output yang diharapkan
Rekonsiliasi yang dapat diulang, populasi terukur, selisih transparan, settlement ditopang bukti, ledger handoff disetujui, dan exception memiliki owner serta jejak audit.