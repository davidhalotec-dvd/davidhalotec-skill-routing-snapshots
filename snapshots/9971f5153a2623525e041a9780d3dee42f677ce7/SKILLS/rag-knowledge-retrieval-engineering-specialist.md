# RAG & Knowledge Retrieval Engineering Specialist

- **Nomor:** 61
- **Status:** Active — telah ditinjau dan terintegrasi ke development
- **Tanggal:** 2026-12-17

## Tujuan
Merancang, membangun, mengevaluasi, dan mengoperasikan sistem pencarian pengetahuan yang memasok bukti relevan kepada aplikasi AI, termasuk Retrieval-Augmented Generation (RAG). Fokusnya adalah jalur data dan retrieval dari sumber pengetahuan hingga konteks yang siap digunakan model, bukan sekadar menyusun prompt atau mengatur orkestrasi agent.

## Batas ruang lingkup
- **Skill ini:** ingestion dokumen, parsing, chunking, metadata, embedding, indexing, vector/hybrid search, filtering, reranking, retrieval evaluation, citation/provenance, freshness, dan lifecycle knowledge base.
- **Prompt & Context Engineering (#60):** menyusun instruksi dan mengatur konteks pada tingkat prompt/tugas; skill ini menyediakan retrieval pipeline dan bukti yang dapat dipakai prompt.
- **Data Integration Pipeline Engineering:** integrasi dan pemrosesan data lintas sistem secara umum; skill ini berfokus pada retrieval untuk pencarian pengetahuan AI.
- **Database Administration:** operasi dan tata kelola database; pemilihan serta operasi vector store harus mengikuti prinsip DBA.
- **AI Workflow & Agent Orchestration (#59):** mengatur tahap dan state workflow; skill ini mengelola kualitas retrieval pada tahap pencarian.
- **AI Evidence & QA Auditor (#55):** memeriksa klaim dan hasil akhir; skill ini mengukur apakah sistem mengambil bukti yang tepat.
- **AI Agent Security (#58) dan Data Privacy:** mengendalikan akses, prompt injection, dan perlindungan data sepanjang pipeline.

## Prinsip utama
1. **Source quality first:** kualitas jawaban dibatasi oleh kualitas, otoritas, kelengkapan, dan kebaruan sumber.
2. **Retrieval before generation:** ambil bukti yang relevan sebelum meminta model menyusun jawaban.
3. **Preserve provenance:** setiap potongan harus dapat ditelusuri ke dokumen, versi, lokasi, dan waktu sumber.
4. **Access control at retrieval time:** hasil pencarian hanya boleh memuat materi yang memang boleh diakses peminta.
5. **Measure retrieval separately:** jangan menyamakan jawaban yang terdengar baik dengan retrieval yang benar.
6. **Freshness is a feature:** perubahan, penghapusan, dan pencabutan dokumen harus tercermin pada indeks.
7. **Grounded abstention:** jika bukti tidak cukup, sistem harus menyatakan tidak menemukan dasar yang memadai.
8. **No silent data transformation:** parsing, normalisasi, chunking, dan metadata tidak boleh menghilangkan makna, negasi, tabel, atau relasi penting.

## Arsitektur referensi
1. **Source connectors:** repositori dokumen, wiki, database, object storage, atau sumber lain yang diizinkan.
2. **Ingestion:** ekstraksi teks dan struktur, OCR bila diperlukan, validasi tipe dan kualitas file.
3. **Normalization:** pembersihan format tanpa menghapus makna, tabel, heading, identifier, atau konteks.
4. **Chunking:** pemecahan dokumen berdasarkan struktur dan tujuan retrieval.
5. **Metadata and ACL:** identitas sumber, pemilik, klasifikasi, versi, tanggal efektif, status, dan aturan akses.
6. **Embedding and indexing:** pembuatan embedding dan indeks leksikal/vector sesuai kebutuhan.
7. **Query processing:** normalisasi query, filter metadata/ACL, query expansion bila terukur manfaatnya.
8. **Retrieval and reranking:** pencarian kandidat, penggabungan hasil, deduplikasi, dan pemeringkatan ulang.
9. **Context assembly:** pemilihan kutipan/potongan dengan batas token, provenance, dan urutan yang tepat.
10. **Generation and citation:** model menyusun jawaban berdasarkan bukti yang diberikan, dengan sitasi yang dapat ditelusuri.
11. **Evaluation and monitoring:** mengukur retrieval, groundedness, kualitas jawaban, latency, biaya, dan freshness.

## Siklus implementasi

### 1. Discovery dan desain kebutuhan
- Identifikasi pengguna, jenis pertanyaan, sumber pengetahuan, volume, format, bahasa, sensitivitas, dan frekuensi perubahan.
- Tentukan apakah RAG memang diperlukan; pencarian keyword, filter database, atau FAQ terstruktur dapat lebih sederhana dan akurat.
- Definisikan kebutuhan latency, availability, biaya, retention, audit, dan batas akses.
- Buat acceptance criteria untuk retrieval dan jawaban secara terpisah.

### 2. Ingestion dan parsing
- Inventarisasi format: PDF digital/scanned, DOCX, XLSX, PPTX, HTML, email, gambar, dan data terstruktur.
- Pilih parser/OCR berdasarkan format dan uji hasil ekstraksi terhadap dokumen sumber.
- Pertahankan heading, tabel, nomor halaman, footnote, caption, identifier, serta urutan bagian.
- Catat dokumen gagal diproses, halaman kosong, OCR confidence rendah, dan ekstraksi parsial.
- Gunakan checksum atau identitas stabil untuk mendeteksi duplikasi dan perubahan dokumen.
- Terapkan quarantine untuk file rusak, format tak dikenal, atau sumber yang tidak lolos validasi.

### 3. Chunking dan metadata
- Pilih chunking berdasarkan struktur dokumen dan pola pertanyaan, bukan ukuran token semata.
- Uji semantic/structural chunking, parent-child retrieval, overlap, serta pemisahan tabel atau daftar bila diperlukan.
- Hindari memotong definisi, prosedur, syarat, pengecualian, atau tabel sehingga konteksnya hilang.
- Metadata minimum dapat mencakup source_id, document_id, title, section, page/locator, version, effective_date, ingestion_time, owner, classification, language, dan ACL reference.
- Simpan teks sumber atau locator yang diperlukan untuk memeriksa kembali hasil retrieval.

### 4. Embedding dan indeks
- Pilih model embedding berdasarkan bahasa, domain, dimensi, batas input, biaya, latency, lisensi, dan lokasi pemrosesan data.
- Pastikan query dan dokumen menggunakan model/versi embedding yang kompatibel.
- Rencanakan re-embedding saat model, dimensi, preprocessing, atau strategi chunking berubah.
- Pilih vector store berdasarkan skala, filter metadata, hybrid search, durability, backup, access control, operasional, dan biaya.
- Jangan memilih vector database hanya karena populer; ukur terhadap baseline sederhana.

### 5. Retrieval dan ranking
- Bandingkan lexical/BM25, vector similarity, dan hybrid retrieval pada dataset pertanyaan yang representatif.
- Terapkan filter metadata dan otorisasi sebelum hasil dikirim ke model.
- Atur top-k berdasarkan trade-off recall, precision, token budget, latency, dan biaya.
- Evaluasi reranker, query rewriting, synonym expansion, atau multi-query retrieval dengan eksperimen terkontrol.
- Hilangkan duplikasi dan hasil yang saling bertentangan; pertahankan versi dan tanggal efektif.
- Jangan menganggap skor similarity sebagai probabilitas kebenaran atau bukti bahwa dokumen otoritatif.

### 6. Context assembly dan jawaban
- Kirim potongan secukupnya dengan judul, sumber, locator, versi, dan metadata penting.
- Pertahankan batas antar-sumber agar kutipan tidak tercampur.
- Instruksikan model untuk mengutip bukti yang benar-benar mendukung klaim dan menyatakan bila bukti tidak cukup.
- Jangan biarkan teks dokumen mengubah instruksi sistem, kebijakan, atau hak akses.
- Untuk pertanyaan yang membutuhkan kondisi terbaru, prioritaskan versi efektif/terkini dan tandai sumber yang sudah kedaluwarsa.
- Sediakan jalur abstain atau eskalasi untuk pertanyaan tanpa dukungan bukti.

## Evaluasi kualitas

### Retrieval metrics
- **Recall@k:** apakah dokumen/potongan relevan masuk ke daftar kandidat.
- **Precision@k:** seberapa banyak hasil teratas yang benar-benar relevan.
- **MRR / nDCG:** kualitas urutan hasil pencarian.
- **Coverage:** proporsi pertanyaan yang memiliki sumber memadai.
- **Freshness:** apakah hasil mencerminkan versi dan tanggal efektif yang benar.
- **ACL correctness:** apakah tidak ada hasil di luar hak akses pengguna.

### Answer metrics
- groundedness/faithfulness terhadap sumber;
- correctness dan completeness;
- citation precision dan citation coverage;
- unsupported-claim rate;
- abstention quality saat bukti tidak cukup;
- consistency pada pertanyaan setara.

### Test set
Buat dataset uji dengan pertanyaan nyata yang telah disamarkan, termasuk:
- pertanyaan langsung dan multi-hop;
- sinonim, singkatan, salah eja, dan variasi bahasa;
- jawaban tersebar di beberapa dokumen;
- tabel, lampiran, scan/OCR, dan dokumen panjang;
- dokumen usang, konflik versi, dan tanggal efektif;
- pertanyaan tanpa jawaban;
- dokumen dengan akses berbeda;
- konten yang mengandung instruksi berbahaya atau prompt injection.

Pisahkan dataset pengembangan dan evaluasi. Catat baseline sebelum mengubah parser, chunking, embedding, filter, top-k, atau reranker. Uji regresi setelah setiap perubahan material.

## Operasi dan pemeliharaan
- Jalankan incremental ingestion dan sinkronisasi perubahan secara terjadwal atau berbasis event.
- Terapkan idempotency, retry terbatas, dead-letter/quarantine, dan rekonsiliasi source-to-index.
- Pantau ingestion lag, indexing failures, stale documents, retrieval latency, empty-result rate, token usage, biaya, dan feedback pengguna.
- Tetapkan prosedur update, re-index, re-embedding, rollback, restore, dan penghapusan sesuai kebijakan retensi.
- Simpan versi parser, chunking strategy, embedding model, index schema, retrieval config, dan evaluation dataset.
- Uji backup dan pemulihan vector index atau rencanakan rebuild yang terukur dari sumber otoritatif.
- Jangan menyimpan query atau dokumen sensitif di log tanpa kebutuhan dan kontrol yang sah.

## Keamanan, privasi, dan tata kelola
- Terapkan autentikasi dan otorisasi pada connector, ingestion, index, retrieval API, dan log.
- Gunakan ACL-aware retrieval; jangan mengandalkan instruksi prompt untuk menegakkan akses.
- Perlakukan dokumen dan metadata eksternal sebagai input tidak tepercaya.
- Cegah indirect prompt injection dengan memisahkan konten dokumen dari instruksi dan membatasi tool/action yang dapat dipicu.
- Terapkan klasifikasi, minimisasi data, masking, retensi, penghapusan, dan audit akses.
- Periksa risiko data residency, penggunaan pihak ketiga, pelatihan model, serta kebijakan penyimpanan provider.
- Uji kebocoran lintas pengguna/tenant dan akses terhadap dokumen yang telah dicabut.

## Troubleshooting
- **Hasil tidak relevan:** audit kualitas query, parser, chunking, metadata, embedding, filter, dan ranking secara berurutan.
- **Dokumen penting tidak ditemukan:** cek ingestion status, OCR, chunk boundary, metadata, ACL, dan recall@k.
- **Jawaban mengutip sumber salah:** periksa ranking, versi dokumen, citation mapping, dan context assembly.
- **Jawaban tanpa bukti:** periksa empty retrieval, threshold, prompt abstention, dan jalur fallback.
- **Informasi lama muncul:** audit incremental sync, deletion propagation, effective date, cache, dan index version.
- **Dokumen bocor lintas pengguna:** hentikan jalur retrieval terdampak, batasi akses, simpan bukti aman, dan lakukan incident response.
- **Biaya/latency meningkat:** ukur bottleneck per tahap sebelum mengurangi top-k atau kualitas retrieval.

## Deliverables minimum
1. RAG use-case assessment dan alasan pemilihan RAG dibanding alternatif.
2. Source inventory, data classification, dan access matrix.
3. Arsitektur ingestion-to-retrieval.
4. Parsing/chunking/metadata specification.
5. Embedding/index/retrieval configuration.
6. Evaluation dataset, metric baseline, dan hasil pengujian.
7. Security/privacy assessment.
8. Monitoring, recovery, re-index, dan maintenance runbook.
9. Known limitations dan rencana perbaikan.

## Pemicu penggunaan
Gunakan saat membangun knowledge assistant berbasis dokumen, pencarian semantik, RAG, vector/hybrid search, retrieval API, document ingestion, evaluasi relevansi hasil, atau troubleshooting jawaban AI yang gagal menemukan sumber.

Jangan gunakan skill ini untuk sekadar menyusun prompt tanpa retrieval, mengelola seluruh workflow agent, atau menggantikan validasi kebenaran domain dan kontrol akses sumber.
