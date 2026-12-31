# Daftar Tugas

Daftar tugas ini SENGAJA dikosongkan. Tugas tidak dibuat duluan oleh
anak buah. Tugas hanya masuk daftar ini setelah Bos memerintahkannya.

Cara pakainya:

1. Bos membuka akun anak buah dan memerintahkan, misalnya:
   "Buka kitab panduan di repo ini, kerjakan tugas nomor 1."
2. Anak buah WAJIB membaca `README.md` dan panduan yang disebut di
   tugas itu sebelum bekerja.
3. Anak buah hanya mengerjakan tugas nomor yang diperintahkan.
   Dilarang mengerjakan tugas lain tanpa perintah Bos.
4. Sebelum mulai, anak buah mengubah status tugas menjadi `dikerjakan`
   dan menulis namanya, supaya anak buah lain tidak dobel.
5. Hasil tugas dilaporkan ke Bos sesuai kolom "Hasil yang dilaporkan".
   Tugas yang punya gerbang persetujuan TIDAK boleh lanjut ke langkah
   berikutnya sebelum Bos menyetujui.
6. Setelah Bos menerima hasil, status diubah menjadi `selesai`.
   Kalau gagal, status `gagal` beserta alasannya. Dilarang melaporkan
   selesai untuk pekerjaan yang belum terverifikasi.

Status yang sah: `belum`, `dikerjakan`, `menunggu-persetujuan`,
`selesai`, `gagal`, `dibatalkan`.

Format menulis tugas baru (hanya setelah Bos memerintahkan):

```markdown
## Tugas <nomor> — <judul tugas>

- Status: belum
- Penanggung jawab: -
- Baca dulu: <file panduan yang wajib dibaca>
- Langkah:
  1. <langkah yang jelas dan tidak ambigu>
- Hasil yang dilaporkan: <hasil persis yang harus dilaporkan ke Bos>
- Gerbang persetujuan: <ada/tidak, dan kapan harus berhenti menunggu Bos>
```

---

## Pembagian peran

- Bos/Muse utama: mengurus kitab panduan ini, meriset hook, mereset
  dan menulis daftar tugas, menentukan topik dan naskah, memeriksa
  hasil, dan memutuskan posting.
- Anggota/anak buah: HANYA membuat video sesuai tugas nomor yang
  diperintahkan dan naskah yang sudah disetujui. Anggota dilarang
  meriset hook sendiri, mengubah panduan, mengubah daftar tugas,
  mengganti topik/naskah, atau posting tanpa perintah Bos.

## Daftar tugas saat ini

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

## Tugas Video 1 — Kenapa Menguap Itu Menular?

- Status: belum
- Penanggung jawab: -
- Baca dulu: `panduan/panduan-pembuatan-video.md`, `aset/README.md`,
  `naskah/video-01-menguap-menular.md`
- Langkah:
  1. Buat video vertikal 9:16, durasi sekitar 45 detik, persis
     mengikuti tabel adegan di naskah video 01.
  2. Tokoh utama dari `aset/tokoh/lembar-tokoh-utama.svg`, latar
     `aset/latar/latar-psikologi.svg`, ikon otak dari `aset/ikon/`.
  3. Hanya narator yang bicara. Tokoh tidak bicara, tidak ada dialog
     antar tokoh.
  4. Teks layar persis seperti kolom teks di naskah, mengikuti narasi.
  5. Periksa sendiri: wajah tokoh konsisten, teks terbaca, suara
     jelas, durasi 30-60 detik.
- Hasil yang dilaporkan: file video jadi beserta hasil pemeriksaan
  sendiri apa adanya. Dilarang posting tanpa perintah Bos.
- Gerbang persetujuan: WAJIB. Berhenti setelah video jadi, tunggu
  Bos memeriksa dan memerintahkan posting.

## Tugas Video 2 — Baru Masuk Kamar, Langsung Lupa Mau Ngapain?

- Status: belum
- Penanggung jawab: -
- Baca dulu: `panduan/panduan-pembuatan-video.md`, `aset/README.md`,
  `naskah/video-02-efek-pintu.md`
- Langkah:
  1. Buat video vertikal 9:16, durasi sekitar 55 detik, persis
     mengikuti tabel adegan di naskah video 02.
  2. Tokoh utama dari `aset/tokoh/lembar-tokoh-utama.svg`, latar
     `aset/latar/latar-psikologi.svg`, ikon dari `aset/ikon/`.
  3. Hanya narator yang bicara. Tokoh tidak bicara, tidak ada dialog
     antar tokoh.
  4. Teks layar persis seperti kolom teks di naskah, mengikuti narasi.
  5. Periksa sendiri: wajah tokoh konsisten, teks terbaca, suara
     jelas, durasi 30-60 detik.
- Hasil yang dilaporkan: file video jadi beserta hasil pemeriksaan
  sendiri apa adanya. Dilarang posting tanpa perintah Bos.
- Gerbang persetujuan: WAJIB. Berhenti setelah video jadi, tunggu
  Bos memeriksa dan memerintahkan posting.

## Tugas Video 3 — Sudah Jatuh, Baru Dibilang Awas

- Status: belum
- Penanggung jawab: -
- Baca dulu: `panduan/panduan-pembuatan-video.md`, `aset/README.md`,
  `naskah/video-03-sudah-jatuh-baru-awas.md`
- Langkah:
  1. Buat video vertikal 9:16, durasi sekitar 50 detik, persis
     mengikuti tabel adegan di naskah video 03.
  2. Tokoh utama dari `aset/tokoh/lembar-tokoh-utama.svg`, latar
     `aset/latar/latar-umum.svg`, ikon dari `aset/ikon/`.
  3. Hanya narator yang bicara, dengan gaya santai. Tokoh tidak
     bicara, tidak ada dialog antar tokoh.
  4. Teks layar persis seperti kolom teks di naskah, mengikuti narasi.
  5. Periksa sendiri: wajah tokoh konsisten, teks terbaca, suara
     jelas, durasi 30-60 detik.
- Hasil yang dilaporkan: file video jadi beserta hasil pemeriksaan
  sendiri apa adanya. Dilarang posting tanpa perintah Bos.
- Gerbang persetujuan: WAJIB. Berhenti setelah video jadi, tunggu
  Bos memeriksa dan memerintahkan posting.

## Tugas Video 4 — Baru Kenalan, Namanya Langsung Lupa?

- Status: belum
- Penanggung jawab: -
- Baca dulu: `panduan/panduan-pembuatan-video.md`, `aset/README.md`,
  `naskah/video-04-tips-ingat-nama.md`
- Langkah:
  1. Buat video vertikal 9:16, durasi sekitar 50 detik, persis
     mengikuti tabel adegan di naskah video 04, termasuk nada
     narator tiap adegan.
  2. Tokoh digambar ulang sebagai animasi dari referensi
     `aset/tokoh/lembar-tokoh-utama.svg`, latar
     `aset/latar/latar-psikologi.svg`. Dilarang menggerakkan foto.
  3. Narator excited dan ekspresif. Hanya narator yang bicara.
  4. Teks layar persis seperti kolom teks di naskah, muncul pop
     mengikuti kata kunci.
  5. Periksa sendiri: wajah tokoh konsisten, ekspresi berubah tiap
     adegan, teks terbaca, suara jelas dan tidak datar, durasi
     30-60 detik.
- Hasil yang dilaporkan: file video jadi beserta hasil pemeriksaan
  sendiri apa adanya. Dilarang posting tanpa perintah Bos.
- Gerbang persetujuan: WAJIB. Berhenti setelah video jadi, tunggu
  Bos memeriksa dan memerintahkan posting.

## Tugas Video 5 — Payung Dibawa Pas Cerah, Ditinggal Pas Hujan

- Status: belum
- Penanggung jawab: -
- Baca dulu: `panduan/panduan-pembuatan-video.md`, `referensi/README.md`,
  `naskah/video-05-payung-pas-cerah.md`
- Langkah:
  1. Tonton referensi animasi, lalu buat video vertikal 9:16,
     durasi sekitar 50 detik, persis mengikuti tabel adegan naskah,
     termasuk nada narator tiap adegan. Buat lebih agresif dari
     referensi, kamera diam dan stabil.
  2. Tokoh digambar ulang sebagai animasi dari referensi lembar
     tokoh. Dilarang menggerakkan foto.
  3. Narator excited dan ekspresif. Hanya narator yang bicara.
  4. Teks layar persis seperti kolom teks di naskah, muncul pop.
  5. Periksa sendiri: wajah konsisten, ekspresi berubah tiap
     adegan, kamera tidak mengikuti objek terus, teks terbaca,
     suara tidak datar, durasi 30-60 detik.
- Hasil yang dilaporkan: file video jadi beserta hasil pemeriksaan
  sendiri apa adanya. Dilarang posting tanpa perintah Bos.
- Gerbang persetujuan: WAJIB. Berhenti setelah video jadi, tunggu
  Bos memeriksa dan memerintahkan posting.

## Tugas Video 6 — Sudah di Kasir, Dompet Ketinggalan

- Status: belum
- Penanggung jawab: -
- Baca dulu: `panduan/panduan-pembuatan-video.md`, `referensi/README.md`,
  `naskah/video-06-dompet-di-kasir.md`
- Langkah:
  1. Tonton referensi animasi, lalu buat video vertikal 9:16,
     durasi sekitar 50 detik, persis mengikuti tabel adegan naskah,
     termasuk nada narator tiap adegan. Buat lebih agresif dari
     referensi, kamera diam dan stabil.
  2. Tokoh digambar ulang sebagai animasi dari referensi lembar
     tokoh. Dilarang menggerakkan foto.
  3. Narator excited dan ekspresif. Hanya narator yang bicara.
  4. Teks layar persis seperti kolom teks di naskah, muncul pop.
  5. Periksa sendiri: wajah konsisten, ekspresi berubah tiap
     adegan, kamera tidak mengikuti objek terus, teks terbaca,
     suara tidak datar, durasi 30-60 detik.
- Hasil yang dilaporkan: file video jadi beserta hasil pemeriksaan
  sendiri apa adanya. Dilarang posting tanpa perintah Bos.
- Gerbang persetujuan: WAJIB. Berhenti setelah video jadi, tunggu
  Bos memeriksa dan memerintahkan posting.

## Tugas Video 7 — Dipanggil Ibu, Pura-Pura Tidak Dengar

- Status: belum
- Penanggung jawab: -
- Baca dulu: `panduan/panduan-pembuatan-video.md`, `referensi/README.md`,
  `naskah/video-07-dipanggil-ibu.md`
- Langkah:
  1. Tonton referensi animasi, lalu buat video vertikal 9:16,
     durasi sekitar 50 detik, persis mengikuti tabel adegan naskah,
     termasuk nada narator tiap adegan. Buat lebih agresif dari
     referensi, kamera diam dan stabil.
  2. Tokoh digambar ulang sebagai animasi dari referensi lembar
     tokoh. Dilarang menggerakkan foto.
  3. Narator excited dan ekspresif. Hanya narator yang bicara.
  4. Teks layar persis seperti kolom teks di naskah, muncul pop.
  5. Periksa sendiri: wajah konsisten, ekspresi berubah tiap
     adegan, kamera tidak mengikuti objek terus, teks terbaca,
     suara tidak datar, durasi 30-60 detik.
- Hasil yang dilaporkan: file video jadi beserta hasil pemeriksaan
  sendiri apa adanya. Dilarang posting tanpa perintah Bos.
- Gerbang persetujuan: WAJIB. Berhenti setelah video jadi, tunggu
  Bos memeriksa dan memerintahkan posting.

## Tugas Video 8 — Bilang Tidak Pedas, Padahal Keringatan

- Status: belum
- Penanggung jawab: -
- Baca dulu: ikuti ALUR KERJA PEMBUAT VIDEO di atas, naskahnya
  `naskah/video-08-tidak-pedas.md`
- Langkah:
  1. Buat video vertikal 9:16, durasi sekitar 50 detik, persis
     mengikuti tabel adegan naskah, termasuk nada narator dan kata
     HURUF KAPITAL yang ditekan. Buat lebih agresif dari referensi,
     kamera diam dan stabil.
  2. Tokoh dominan sesuai kebutuhan adegan (bible bagian 2A), kepala besar
     chibi, rambut bervolume menyapu kanan, mata besar, latar warung
     berdetail, teks sangat besar (bible bagian 2A). Tokoh digambar
     ulang sebagai animasi dari referensi lembar tokoh. Dilarang
     menggerakkan foto.
  3. Narator excited energi 8/10 dengan arahan suara baku bible
     bagian 7. Hanya narator yang bicara. Suara lemah/pelan/datar
     wajib generate ulang.
  4. Periksa sendiri berdampingan dengan lembar tokoh dan frame
     referensi: ukuran tokoh, kepala, rambut, mata, kaki, sepatu,
     latar berdetail, teks terbaca, suara tidak lemah, durasi
     30-60 detik.
- Hasil yang dilaporkan: file video jadi beserta hasil pemeriksaan
  sendiri apa adanya. Dilarang posting tanpa perintah Bos.
- Gerbang persetujuan: WAJIB. Berhenti setelah video jadi, tunggu
  Bos memeriksa dan memerintahkan posting.

## Tugas Video 9 — Kenapa Antrean Sebelah Selalu Lebih Cepat?

- Status: belum
- Penanggung jawab: -
- Baca dulu: ikuti ALUR KERJA PEMBUAT VIDEO di atas, naskahnya
  `naskah/video-09-antrean-sebelah.md`
- Langkah:
  1. Buat video vertikal 9:16, durasi sekitar 50 detik, persis
     mengikuti tabel adegan naskah, termasuk nada narator dan kata
     HURUF KAPITAL yang ditekan. Buat lebih agresif dari referensi,
     kamera diam dan stabil.
  2. File gambar asli lembar tokoh WAJIB dimasukkan sebagai
     referensi gambar ke alat generate tiap adegan. Dilarang
     menggambar tokoh pakai kode dari deskripsi. Tokoh besar
     dominan sesuai kebutuhan adegan (bible 2A), kepala besar chibi, latar berdetail,
     teks sangat besar (bible bagian 2A).
  3. Narator excited energi 8/10 dengan arahan suara baku bible
     bagian 7. Hanya narator yang bicara. Suara lemah wajib
     generate ulang.
  4. Periksa sendiri berdampingan dengan lembar tokoh dan frame
     referensi sebelum lapor.
- Hasil yang dilaporkan: file video jadi beserta hasil pemeriksaan
  sendiri apa adanya. Dilarang posting tanpa perintah Bos.
- Gerbang persetujuan: WAJIB. Berhenti setelah video jadi, tunggu
  Bos memeriksa dan memerintahkan posting.

## Tugas Video 10 — Buka Kulkas Cuma Bengong

- Status: belum
- Penanggung jawab: -
- Baca dulu: ikuti ALUR KERJA PEMBUAT VIDEO di atas, naskahnya
  `naskah/video-10-buka-kulkas-bengong.md`
- Langkah:
  1. Buat video vertikal 9:16, durasi sekitar 50 detik, persis
     mengikuti tabel adegan naskah, termasuk nada narator dan kata
     HURUF KAPITAL yang ditekan. Buat lebih agresif dari referensi,
     kamera diam dan stabil.
  2. File gambar asli lembar tokoh WAJIB dimasukkan sebagai
     referensi gambar ke alat generate tiap adegan. Dilarang
     menggambar tokoh pakai kode dari deskripsi. Tokoh besar
     dominan sesuai kebutuhan adegan (bible 2A), kepala besar chibi, latar berdetail,
     teks sangat besar (bible bagian 2A).
  3. Narator excited energi 8/10 dengan arahan suara baku bible
     bagian 7. Hanya narator yang bicara. Suara lemah wajib
     generate ulang.
  4. Periksa sendiri berdampingan dengan lembar tokoh dan frame
     referensi sebelum lapor.
- Hasil yang dilaporkan: file video jadi beserta hasil pemeriksaan
  sendiri apa adanya. Dilarang posting tanpa perintah Bos.
- Gerbang persetujuan: WAJIB. Berhenti setelah video jadi, tunggu
  Bos memeriksa dan memerintahkan posting.
