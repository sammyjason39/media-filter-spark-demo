# AI Search · Demo metadata

Fitur ini membaca `Footage Sample/media-tags.json` ketika lo memilih **folder induk Footage Sample** di app. Nama file, folder, tag, dan deskripsi masuk ke indeks lokal. App tidak menganalisis piksel, audio, transkrip, atau metadata EXIF, dan tidak memanggil model AI. Ini demo pencarian berbasis tag kurasi.

## Take untuk screen recording
1. Buka `index.html` di Chrome/Edge. Klik **Pilih folder**, pilih **Footage Sample**. Tunggu sampai app menampilkan **23 file dengan tag**.
2. Ketik `human` atau `orang`: **9 hasil** (7 video, 2 gambar). Pilih tab **Video** untuk melihat 7 klip. Shot close-up tangan tanpa subjek orang ditag `hands`, bukan `human`.
3. Tambahkan kata `opening` (jadi `human opening`): **3 hasil**. Klik satu klip untuk memperlihatkan preview dan tag aslinya.
4. Untuk variasi, cari `outdoor` atau `ambience`. Tab Audio + `ambience` menghasilkan room tone dan angin sintetis.
5. Lanjut ke prompt di README untuk filter tanggal. Fitur itu sengaja belum dipasang.

## Tambah aset dan tag
Simpan media di folder yang sama dengan manifest atau subfolder di bawahnya. Gunakan path relatif dari `media-tags.json` (huruf besar/kecil dan spasi harus sama). Contoh:
```json
{
  "version": 1,
  "entries": {
    "Project Baru/wawancara.mp4": {
      "tags": ["human", "interview"],
      "description": "Wawancara di studio."
    }
  }
}
```
Simpan manifest, lalu impor kembali folder induk. File lepas yang tidak membawa manifest tetap bisa dicari berdasarkan nama file. Tidak ada pengiriman file keluar dari perangkat.
