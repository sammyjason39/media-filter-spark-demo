# Media Filter
Versi dasar untuk demo MSI RTX Spark Part 1, tanpa server, akun, internet, atau instalasi paket.

## Mulai
1. Ekstrak ZIP. Buka `index.html` di Edge atau Chrome.
2. Klik **Pilih folder**, lalu pilih folder `Footage Sample` yang ada di samping `index.html`. Ada 23 aset: 15 video, 4 gambar, dan 4 audio. Pilih folder induk supaya tag ikut terbaca.
3. Ketik **opening**. Akan muncul tiga klip A-roll yang bisa dipratinjau. Tanggal file disimulasikan untuk demo, bukan tanggal rekaman.
4. Sebelum memublikasikan klip, cek sumber dan syarat per klip di `Footage Sample/KREDIT DAN LISENSI.md`.

Pencarian mencocokkan nama, jalur folder, dan tag kurasi dari media-tags.json. Ini demo metadata, bukan AI yang menganalisis isi file. Lihat PENCARIAN TAG.md untuk contoh dan urutan rekam. MP4/WebM biasa bisa dipratinjau kalau browser mendukung codec-nya. RAW/codec yang tidak didukung tetap bisa dicari. Indeks hanya hidup selama tab terbuka. Bisa pilih folder lagi setelah reload.

## Lanjut dari Hermes
Buka folder hasil ekstrak di VS Code dan jalankan Hermes pada folder yang sama. Simpan versi awal untuk shot sebelum/sesudah. Bagian tanggal sengaja belum punya filter. Kolom tanggal yang sudah tampil menggunakan **tanggal file terakhir diubah** (`File.lastModified`), bukan tanggal pengambilan kamera. Titik perubahan tersedia di komentar `HERMES` pada `index.html`.

Prompt siap pakai:

> Di index.html, tambahkan filter rentang tanggal lokal Dari dan Sampai berdasarkan entry.modifiedAt. Kedua tanggal inklusif, dan boleh diisi salah satu saja. Tambahkan tombol Reset tanggal dan pesan bila Dari melebihi Sampai. Pastikan filter digabung dengan pencarian nama, folder, dan jenis media, bukan menggantikannya. Pertahankan desain, preview, dan cara buka offline tanpa menambah dependensi atau jaringan. Setelah selesai, buka app, impor Footage Sample, cari opening, lalu tes rentang tanggal 10–10 Desember 2026. Harus muncul hanya 01_opening_take01_talking_head.mp4 jika timestamp ZIP dipertahankan saat ekstraksi. Kalau extractor mengganti waktu file, pilih rentang menggunakan tanggal yang ditampilkan app atau atur tanggal modifikasi file contoh terlebih dulu.

## Urutan untuk screen recording
- BEFORE: ketik opening. Tunjukkan tiga hasil dan klik satu klip.
- Putus koneksi internet. Minta Hermes tambahkan filter tanggal dari prompt di atas.
- AFTER: simpan perubahan, reload app dan impor lagi folder yang sama. Ketik opening lagi, isi rentang, tunjukkan perubahan tiga hasil menjadi satu.
