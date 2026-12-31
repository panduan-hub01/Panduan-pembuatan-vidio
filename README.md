# Sumber Panduan

Repo ini adalah panduan lengkap pembuatan video fakta animasi sederhana
untuk seluruh anak buah. Satu link ini dibagikan ke grup dan ke setiap
pengerja. Siapa pun yang menerima tugas membuat video WAJIB membaca
panduan di repo ini sebelum bekerja, supaya hasilnya konsisten tanpa
perlu penjelasan ulang.

## Isi repo

- `panduan/panduan-pembuatan-video.md` — bible utama: konsep, tokoh,
  gaya visual, aturan naskah, suara, alur kerja, syarat lolos/tolak.
- `panduan/skill-riset-hook.md` — cara riset hook di YouTube Shorts,
  Instagram Reels, dan Facebook Reels sebelum menentukan pembuka video.
- `panduan/template-naskah.md` — template naskah per adegan yang wajib
  dipakai saat mengajukan naskah untuk disetujui.
- `aset/` — aset gambar: tokoh, latar, ikon, thumbnail.
- `topik/daftar-topik.md` — daftar topik dan statusnya, supaya tidak ada
  dua pengerja membuat fakta yang sama.
- `riset/tabel-riset-hook.md` — tabel hasil riset hook dan hasil video.
- `naskah/` — naskah tiap video yang sudah disetujui.
- `referensi/` — contoh video pola animasi yang benar, wajib
  ditonton sebelum membuat video. Buat lebih agresif dari contohnya.
- `tugas/daftar-tugas.md` — daftar tugas bernomor. Bos cukup
  memerintahkan "buka kitab panduan, kerjakan tugas nomor X".

## Aturan paling penting

1. Panduan ini patokan dasar, BUKAN aturan paten yang mematikan
   kreativitas. Perintah langsung dari Bos di chat selalu menang atas
   panduan ini.
2. DILARANG langsung memproduksi video begitu menerima perintah.
   Urutannya: baca panduan -> ajukan topik dan hook -> ajukan naskah
   per adegan -> tunggu persetujuan Bos -> produksi -> periksa sendiri
   -> laporkan -> tunggu persetujuan posting -> posting -> catat tautan.
3. Kalau ragu atau ada yang ambigu: BERHENTI dan TANYA. Dilarang
   menebak, dilarang mengarang fakta, dilarang asal jadi.
4. Perubahan konsep hanya berlaku setelah Bos menyetujui DAN panduan
   di repo ini diperbarui, supaya pengerja lain tidak memakai aturan lama.

## ALUR KERJA PEMBUAT VIDEO (WAJIB, URUT, TIDAK BOLEH LONCAT)

Setiap kali diperintah membuat video nomor berapa pun, lakukan
langkah-langkah ini berurutan. Jangan mulai membuat video sebelum
semua langkah baca selesai. Ini supaya tidak ada salah tafsir dan
tidak ada salah referensi.

1. Buka `tugas/daftar-tugas.md`, cari tugas dengan nomor yang
   diperintahkan. Catat judulnya dan nama file naskahnya. Kalau nomor
   itu tidak ada di daftar, BERHENTI dan tanya Bos. Jangan mengarang
   tugas sendiri.
2. Buka dan baca `panduan/panduan-pembuatan-video.md` sampai habis.
   Ini aturan utama: konsep narator + adegan + teks, tokoh, kamera
   diam stabil, narator excited, larangan menggerakkan foto.
3. Buka `referensi/README.md`, lalu tonton video di
   `referensi/animasi-referensi.html`. Ini satu-satunya referensi
   pola animasi. Ikuti polanya, buat lebih agresif dari contohnya,
   tetapi kamera tetap diam dan stabil.
4. Unduh dan buka FILE GAMBAR ASLI `aset/tokoh/lembar-tokoh-utama.svg`.
   Ini satu-satunya referensi model tokoh. File gambar itu WAJIB
   dimasukkan sebagai referensi gambar (image reference/input) ke
   alat generate gambar/video untuk setiap adegan. Membaca cirinya
   dari deskripsi saja TIDAK CUKUP dan DILARANG. Dilarang menggambar
   tokoh sendiri pakai kode (SVG/CSS/canvas/HTML) dari deskripsi,
   dilarang tokoh karangan sendiri, dan dilarang mengambil gambarnya
   lalu menggerak-gerakkannya sebagai foto diam. Kalau alatmu tidak
   bisa menerima referensi gambar, BERHENTI dan lapor Bos, jangan
   mengganti caranya sendiri.
5. Buka file naskah tugas itu di folder `naskah/` persis seperti yang
   tertulis di daftar tugas. Ikuti tabel adegannya apa adanya:
   detik, nada narator, narasi persis, teks layar persis, pose dan
   ekspresi. Jangan mengubah, memanjangkan, atau menggabungkan
   adegan sendiri.
6. Latar: file di `aset/latar/` (latar-sains.svg, latar-psikologi.svg,
   latar-kesehatan.svg, latar-umum.svg) adalah patokan WARNA DASAR
   per kategori, bukan gambar latar jadi yang ditempel. Ambil file
   sesuai kategori naskah sebagai patokan warnanya, lalu gambar
   ruangan berdetailnya mengikuti naskah (minimarket, dapur, warung,
   dan sebagainya). Kalau naskah menyebut nama file aset tertentu,
   pakai file itu. Kalau naskah tidak menyebut nama file, itu BUKAN
   kekurangan dan bukan alasan berhenti: pakai patokan warna
   kategori di atas. Ikon dari `aset/ikon/` bila naskah menyebutnya
   atau adegan membutuhkannya. Jangan memakai aset dari luar repo.
7. UJI DULU SATU ADEGAN: buat satu adegan pertama memakai model
   asli dari lembar tokoh, lihat sendiri hasilnya sudah sama dengan
   model dan pola video contoh atau belum. Belum sama, perbaiki di
   situ. Sudah sama, lanjut buat videonya sampai jadi.
8. Buat videonya: vertikal 9:16, durasi sesuai naskah (30-60 detik),
   adegan 3-5 detik, ekspresi berubah tiap adegan, kamera diam dan
   stabil, teks pop mengikuti kata kunci, hanya narator yang bicara
   dan wajib excited.
9. Periksa sendiri sebelum lapor: wajah tokoh konsisten dengan
   referensi foto, pola animasi sesuai referensi video, kamera tidak
   mengikuti objek terus, teks terbaca, suara tidak datar, durasi
   benar. Kalau ada yang meleset, perbaiki dulu, jangan dilapor
   sebagai selesai.
10. Laporkan hasil apa adanya ke Bos: file video jadi beserta hasil
   pemeriksaan sendiri. BERHENTI di sini. Dilarang posting sebelum
   Bos memeriksa dan memerintahkan posting.
11. Kalau ada langkah yang tidak bisa dilakukan atau file tidak
    ditemukan, BERHENTI dan laporkan persis yang gagal. Jangan
    mengganti referensi, naskah, atau aturan dengan karangan sendiri.

