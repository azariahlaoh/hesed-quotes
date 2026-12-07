# HESED Quote Builder — aturan kerja

File utama: `HESED_QuoteBuilder_v9.html` (single-file app, GitHub Pages, Supabase `quotes` untuk History).

## Wajib: tanya dulu sebelum membuat penawaran baru

Kalau diminta membuat quotation/penawaran baru, JANGAN langsung dibuat. Klarifikasi dulu ke Dave,
satu per satu (kelompokkan yang berkaitan, pakai pilihan jawaban + default dari kebiasaan sebelumnya),
baru bikin setelah semua dijawab. Jangan menebak lalu menyebutnya "asumsi" setelah jadi.

Yang harus ditanyakan kalau belum disebut:

1. Kurs EUR (dan kurs GBP/USD sendiri kalau ada item GBP/USD; kurs EUR tidak berlaku untuk mata uang lain).
2. ×1,8 TW untuk apa saja (speaker saja? aksesori/kabel/case? item tertentu seperti VERA50).
3. Diskon: berapa persen, untuk kelompok mana (speaker, aksesori, amp/rack, kabel).
4. Item custom / harga manual: harga yang diketik sudah termasuk PPN atau belum
   (default builder: custom = harga final, tidak ditambah PPN lagi).
5. PPN di dokumen client: baris "PPN 11%" terpisah, atau harga per produk sudah + PPN tanpa tulisan PPN.
6. Cara bayar (50/50 atau lainnya).
7. Halaman gambar/denah tambahan sebelum daftar barang.
8. Scope: speaker saja atau juga amp, kabel, rigging, mixer, processing, kabel power/XLR.
9. Kalau amp/kabel dihitung otomatis: pakai pola quotation lama atau spesifikasi pabrik; konfirmasi asumsi per speaker sebelum dikunci.
10. Nama proyek, kode client, nomor urut quotation.
11. Nama produk ambigu atau tidak ada di katalog.
12. Output: PDF client, PDF internal, simpan ke History (Supabase), atau semuanya.

Juga cek: masa berlaku & syarat pengiriman, sewa vs jual-beli, apakah revisi dari quotation lama.

Hanya lewati pertanyaan yang jawabannya sudah jelas disebut Dave di pesan itu, atau yang Dave bilang
tidak perlu ditanyakan.

## Wajib: setiap penawaran yang saya buat langsung disimpan ke database

Dave mau saya bekerja seperti karyawan: setelah penawaran selesai dibuat, langsung simpan ke tabel
`quotes` di Supabase (project "Quotation", id `kjgzygwfwdczwkbgktnh`, yang dipakai tab History) tanpa
perlu diminta lagi, supaya Dave tinggal cek dan revisi kecil-kecil di web app.

- Upsert berdasarkan `ref` (kode quotation), semua field: client, contact, address, project, quote_date,
  client_code, ref_override, seq, items, section_list, grand_total, custom_blocks, payment_terms,
  payment_terms_custom, show_ppn, line_ppn, doc_edits.
- Muat tool Supabase via ToolSearch (`select:mcp__Supabase__execute_sql`).
- Kalau ada custom_blocks berisi gambar besar (base64), beri tahu Dave bahwa gambar belum ikut tersimpan
  dan perlu Muat preset lalu Simpan di app (SQL terlalu besar untuk dikirim lewat tool).
- Tetap juga kirim PDF client + internal dan tambahkan sebagai preset di app kalau relevan.
- Lapor ke Dave: ref, total, jumlah item yang tersimpan.

## Aturan harga (builder)

- unit = harga katalog × kurs (kalau fx on) × 1,8 (kalau markup TW on) ÷ 1,11 (kalau includesPPN) → dibulatkan; lalu diskon.
- PPN = round(subtotal × 11%); grand = subtotal + PPN.
- Mode "Harga per produk sudah + PPN" hanya mengubah tampilan, total tidak berubah.
- Dokumen client: tidak ada label "CUSTOM", tidak ada baris "Pembulatan", tidak ada font serif.
- Angka negatif (trade-in) tampil minus merah.
- Jangan mengubah grand total tanpa sengaja; kalau berubah, jelaskan kenapa.

## Alur kerja

- Setiap perubahan: commit + push ke `main`, naikkan build stamp, lalu lapor dalam bahasa Indonesia.
- Test pakai Playwright (Chromium), repo disajikan lewat `python3 -m http.server 8766`.
- Verifikasi harga dengan hitungan terpisah (EUR × kurs × markup × (1 − diskon)) sebelum mengirim PDF.
- Nama file PDF = kode quotation.
