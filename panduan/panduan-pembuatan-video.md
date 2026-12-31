# Panduan Pembuatan Video Fakta Animasi

Dokumen ini adalah bible produksi. Pembacanya adalah mesin/AI anak buah.
Semua kalimat di sini operasional: ada definisi, angka, urutan, syarat
lolos, dan syarat tolak. Kalau ada yang ambigu, BERHENTI dan TANYA ke Bos.
Dilarang menebak. Dilarang mengarang fakta. Dilarang asal jadi.

## 0. Tingkat aturan

- **WAJIB**: tidak boleh dilanggar tanpa izin Bos.
- **BOLEH IMPROVISASI**: bebas diatur pengerja selama aturan WAJIB aman.
- **WAJIB TANYA DULU**: tidak boleh diputuskan sendiri. Contoh: mengganti
  tokoh, mengganti suara narator, topik sensitif, klaim kesehatan kuat,
  memposting ke akun, mengubah panduan ini.
- Panduan ini patokan dasar, bukan aturan paten. Perintah langsung Bos
  di chat selalu menang atas panduan ini.
- Angka di panduan ini adalah PATOKAN AWAL sesuai kebutuhan adegan,
  bukan harga mati yang harus persis di semua video. Yang WAJIB
  adalah prinsip dan hasil akhirnya: tokoh sama dengan modelnya dan
  dominan terbaca, latar berdetail, teks sangat besar terbaca,
  narator excited tidak lemah, kamera tenang, cerita jelas. Ukuran
  tokoh, jumlah dan panjang adegan, ukuran teks, dan tempo menyesuaikan
  kebutuhan adegan serta naskah yang disetujui Bos. Tabel adegan di
  naskah yang disetujui Bos menang atas patokan umum panduan ini.
  Jangan berhenti hanya karena angka di naskah beda dari patokan
  umum; berhenti hanya kalau ada yang benar-benar bertentangan
  dengan prinsip wajib di atas atau file yang dibutuhkan tidak ada.
- Perubahan konsep hanya berlaku setelah Bos menyetujui DAN panduan ini
  diperbarui di repo.

## 0B. Batas improvisasi (WAJIB, baca ini dulu)

TIDAK BOLEH DIUBAH anak buah:

1. Model tokoh: sama persis dengan lembar tokoh (wajah, rambut
   bervolume menyapu kanan, kacamata bulat hitam besar, kepala besar
   chibi, mata besar, badan berisi, kaki tidak kurus, sepatu oranye
   utuh). File gambar aslinya wajib jadi referensi gambar tiap
   adegan. Dilarang tokoh karangan, dilarang gambar pakai kode.
2. Konsep: narator yang bicara, tokoh hanya berakting tidak bicara,
   bukan presenter, bukan dialog antar tokoh.
3. Naskah yang sudah disetujui Bos: narasi, urutan adegan, teks
   layar diikuti apa adanya. Tidak diubah, dipanjangkan, digabung,
   atau dipecah sendiri.
4. Kualitas wajib: tokoh dominan terbaca tidak tenggelam, latar
   ruangan berdetail bukan polos, teks sangat besar terbaca,
   narator excited tidak lemah, kamera tenang tidak mengejar objek.
5. Kejujuran fakta: klaim bersumber, tidak mengarang fakta/angka.
6. Posting: dilarang sebelum Bos memeriksa dan memerintahkan.

BOLEH DIATUR anak buah sesuai kebutuhan adegan:

1. Ukuran tokoh di frame: tunggal besar, close-up lebih besar, dua
   tokoh/ruang ramai lebih kecil asal tetap dominan.
2. Latar dan benda pendukung, warna dasar mengikuti kategori.
3. Baju tokoh, identitas wajah/rambut/kacamata tetap.
4. Pose, ekspresi, gerakan, mengikuti arahan adegan naskah.
5. Elemen pendukung: ikon, panah, balon pikiran, efek pop.
6. Musik dan efek suara ringan, volume di bawah narator.

Penentu: yang tidak boleh, jangan dilakukan. Yang boleh, atur
sendiri sesuai adegan. Di luar dua daftar ini, berhenti dan tanya
hanya bila menyangkut model tokoh, naskah, atau posting. Selain itu
jalan terus, jangan berhenti cuma soal angka atau file pendukung
yang tidak disebut naskah.

## 0A. Pembagian peran (WAJIB)

- Bos/Muse utama mengurus kitab panduan, riset hook, daftar tugas,
  topik, naskah, pemeriksaan hasil, dan keputusan posting.
- Anggota/anak buah hanya membuat video sesuai tugas dan naskah yang
  sudah disetujui. Anggota dilarang mengubah panduan, daftar tugas,
  topik, atau naskah, dan dilarang posting tanpa perintah Bos.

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
   adegan pendek 3-7 detik, ekspresi berubah tiap adegan, kamera diam dan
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

## 1. Konsep kanal (WAJIB)

- Satu konten yang sama diposting ke YouTube Shorts, Facebook Reels,
  dan Instagram Reels.
- Kategori: fakta sains, fakta psikologi, fakta kesehatan, fakta umum.
- Format: video vertikal 9:16, durasi 30-60 detik, target 45-55 detik. Satu video = satu fakta. Dilarang mencampur dua fakta.
- Yang bicara hanya SATU narator/pengisi suara tetap. Suara ini ciri
  khas kanal, tidak boleh berganti tanpa izin Bos.
- DILARANG presenter ala berita yang bicara ke kamera.
- DILARANG dialog antar tokoh. Tokoh tidak saling bicara.
- Visual adalah adegan animasi sederhana yang bergerak mengikuti
  kalimat narasi yang sedang dibicarakan.
- Teks besar di layar WAJIB ada, mengikuti narasi, karena banyak
  penonton menonton tanpa suara.

## 2. Tokoh utama (WAJIB)

Definisi "tokoh utama" selalu orang yang sama persis:

- Laki-laki muda Indonesia, kulit sawo matang.
- Rambut hitam bervolume tebal, menyapu ke kanan.
- Kacamata bulat hitam.
- Sweater biru toska, celana krem, sepatu oranye.
- Proporsi chibi: kepala besar sekitar sepertiga tinggi badan,
  rambut hitam bervolume menyapu ke kanan, mata besar ekspresif,
  badan berisi, kaki tidak kurus, sepatu oranye utuh. Rincian dan
  ukuran tokoh terhadap frame ada di bagian 2A.
- Patokan visual: `aset/tokoh/lembar-tokoh-utama.svg`.
- Ekspresi baku: senyum melambai, kaget, berpikir, menunjuk penonton,
  memegang kaca pembesar, jempol. Ekspresi lain boleh selama wajah,
  rambut, kacamata, dan pakaian tidak berubah.
- Peran tokoh utama adalah aktor di dalam adegan, BUKAN presenter.
  Contoh: narator bilang "kurang tidur membuat otak sulit fokus",
  adegannya tokoh utama menguap di meja kerja dan huruf di depannya
  menjadi kabur.
- Tokoh pendukung BOLEH muncul sekali pakai sesuai topik (dokter,
  ilmuwan, guru, orang tua) dengan gaya gambar yang sama. Mereka hanya
  berakting, tidak bicara.
- Aksesoris per kategori BOLEH ditambah: jas lab/kaca pembesar untuk
  sains, ikon otak untuk psikologi, stetoskop/ikon hati untuk
  kesehatan. Pakaian dasar tokoh utama tidak berubah.

Syarat tolak: wajah tokoh berubah jadi orang lain, kacamata hilang,
warna sweater berubah, atau tokoh menjadi hewan.

## 2A. Model tokoh dan framing (WAJIB, jangan salah tafsir)

Ini koreksi dari hasil yang pernah gagal. Model dan framing di
lembar tokoh serta video referensi adalah patokan ukuran, bukan
sekadar patokan warna baju. Samakan ukuran tokoh terhadap frame
seperti di referensi, jangan mengecilkan tokoh di tengah latar.

Ukuran tokoh di frame:

Angka persen BUKAN harga mati. Ukuran tokoh mengikuti KEBUTUHAN
adegan, dengan satu prinsip: tokoh utama selalu DOMINAN dan terbaca
jelas, tidak pernah kecil tenggelam di latar kosong. Patokannya:

- Adegan tokoh tunggal (paling sering): tokoh besar, tinggi sekitar
  65-80% tinggi frame. Ini patokan awal, bukan kewajiban persis.
- Close-up wajah/ekspresi: boleh lebih besar lagi, wajah mengisi
  sebagian besar frame, badan boleh terpotong. Dipakai saat
  punchline ekspresi, misalnya wajah memerah kepedasan.
- Adegan dua tokoh atau tokoh dengan benda besar (kulkas, antrean,
  meja warung): tokoh boleh lebih kecil dari patokan, sekitar
  45-65% tinggi frame, asal wajah dan ekspresinya tetap terbaca
  jelas dan tokoh tidak tenggelam di latar.
- Adegan pembuka tempat (establishing): boleh paling lebar, tokoh
  sekitar 35-50% tinggi frame, maksimal satu adegan pendek, lalu
  kembali ke ukuran dominan. Jangan memakai ukuran lebar ini untuk
  seluruh video.
- Yang DILARANG bukan angkanya, melainkan hasilnya: tokoh kecil di
  tengah latar kosong, ekspresi tidak terbaca, dan ruang kosong
  mendominasi frame tanpa alasan cerita. Kalau ragu, pilih yang
  lebih besar.
- Tokoh pendukung dewasa (ibu, ayah, dokter, guru) ukurannya
  sebanding orang dewasa terhadap tokoh utama di adegan yang sama:
  tingginya sekitar 85-100% tinggi tokoh utama. Ibu tidak boleh
  tampak kecil seperti anak.
- Ruang kosong di sekeliling tokoh dijaga secukupnya untuk teks dan
  elemen pendukung, bukan latar lebar yang membuat tokoh tenggelam.

Proporsi model tokoh utama:

- Kepala BESAR proporsi chibi: tinggi kepala sekitar sepertiga
  tinggi badan tokoh. Kepala kecil proporsi orang dewasa realistis
  itu SALAH untuk kanal ini.
- Rambut hitam BERVOLUME tebal, menyapu ke kanan seperti di lembar
  tokoh dan video referensi. Rambut tipis rata seperti topi itu
  SALAH.
- Mata BESAR dan ekspresif, alis dan mulut terbaca jelas dari jauh.
  Mata kecil titik/garis itu SALAH.
- Badan berisi sesuai lembar tokoh, lengan dan kaki tidak kurus
  seperti lidi. Kaki kurus panjang itu SALAH.
- Sepatu oranye digambar utuh: ada bentuk atas sepatu dan solnya,
  ukurannya sebanding kaki. Sepatu yang hanya berupa garis oranye
  itu SALAH.
- Kacamata bulat hitam selalu ada dan ukurannya besar mengikuti
  kepala.

Latar dan teks:

- Latar adalah ruangan/suasana BERDETAIL seperti video referensi:
  dinding, lantai, pintu/jendela, furnitur, dan benda yang sesuai
  cerita. Warna kategori (biru/ungu/hijau/kuning muda) adalah warna
  dasar ruangan, BUKAN bidang warna polos kosong.
- Teks layar SANGAT BESAR seperti video referensi: lebar teks
  sekitar 80-90% lebar frame, huruf tebal, maksimal dua baris,
  terbaca sekilas tanpa zoom. Teks kecil di pojok itu SALAH.

Syarat tolak sendiri sebelum lapor, periksa frame hasilmu
berdampingan dengan lembar tokoh dan frame video referensi:

- Tokoh utama kecil di tengah latar kosong: TOLAK, besarkan.
- Kepala kecil, rambut tipis seperti topi, mata kecil: TOLAK.
- Kaki kurus seperti lidi, sepatu cuma garis oranye: TOLAK.
- Tokoh pendukung dewasa tampak seperti anak: TOLAK.
- Latar bidang warna polos tanpa detail ruangan: TOLAK.
- Teks tidak sangat besar dan tidak terbaca sekilas: TOLAK.

## 3. Gaya visual (WAJIB)

- Animasi 2D sederhana, flat vector, garis tepi tebal bersih, warna
  datar, shading minimal.
- Warna khas kanal: biru toska, krem, oranye sebagai aksen.
- Warna latar per kategori: sains biru muda, psikologi ungu muda,
  kesehatan hijau muda, fakta umum kuning muda.
- Latar satu ruangan/suasana per adegan yang BERDETAIL (dinding,
  lantai, pintu/jendela, furnitur, benda sesuai cerita). Warna
  kategori adalah warna dasar ruangan, bukan bidang polos kosong.
  Detail secukupnya, jangan sampai menenggelamkan tokoh yang besar
  mengisi frame (lihat bagian 2A).
- Gerakan ringan saja: tokoh bergeser, membesar-mengecil, berkedip,
  benda muncul dengan efek pop, panah/lingkaran penanda, transisi geser.
- Dilarang memakai gambar, musik, atau klip orang lain tanpa lisensi
  yang jelas dan tercatat di `aset/README.md`.

## 4. Teks di layar (WAJIB)

- Maksimal 7 kata per tampilan teks.
- Huruf tebal, SANGAT BESAR (lebar teks sekitar 80-90% lebar
  frame, maksimal dua baris), kontras tinggi terhadap latar,
  terbaca sekilas tanpa zoom.
- Teks muncul mengikuti narasi, kata kunci boleh diberi warna oranye.
- Teks tidak boleh menutupi wajah tokoh utama.
- Jaga area aman: jangan taruh teks di tepi bawah tempat caption dan
  tombol platform, dan jangan di tepi kanan tempat tombol aksi.

## 5. Struktur video (WAJIB)

1. Detik 0-3: HOOK. Lihat `panduan/skill-riset-hook.md`. Tanpa sapaan,
   tanpa logo, tanpa kalimat "di video ini kita akan membahas".
2. Setelah hook sampai sekitar 5 detik sebelum akhir: isi cerita/
   fakta, dibagi menjadi adegan-adegan pendek, umumnya 8-10 adegan (untuk video 45-55
   detik). Setiap adegan punya narasi, satu teks layar, satu gambar
   adegan, dan ekspresi tokoh yang berubah.
3. Sekitar 5-7 detik terakhir: kesimpulan satu kalimat plus
   ajakan follow. Jawaban inti fakta boleh ditahan sampai bagian ini
   supaya penonton menonton sampai selesai.

## 6. Naskah dan fakta (WAJIB)

- Bahasa Indonesia santai, kalimat pendek, seperti bercerita ke teman.
  Bukan bahasa buku, bukan bahasa berita.
- Hook harus jujur: yang dijanjikan hook wajib benar-benar dibahas.
  Dilarang clickbait bohong.
- Setiap fakta WAJIB dicek sebelum naskah diajukan. Definisi "fakta
  tercek": minimal satu sumber tepercaya (jurnal, lembaga resmi,
  universitas, media sains bereputasi) dicatat tautannya di file topik.
  Ingatan model saja BUKAN sumber.
- Angka, persentase, dan klaim besar wajib ada sumbernya. Kalau tidak
  ada sumber, angka itu dihapus atau topik dibuang.
- Kesehatan: dilarang diagnosis, dilarang janji menyembuhkan, dilarang
  menyarankan menghentikan obat. Hanya fakta umum, dan bila perlu
  tambahkan anjuran konsultasi ke tenaga medis.
- Psikologi: dilarang klaim "psikologi gelap" yang tidak terbukti,
  misalnya membaca pikiran orang dari tatapan. Hanya fakta yang
  didukung riset.
- Isi naskah tiap video DIDISKUSIKAN dan disetujui Bos dulu sebelum
  produksi. Panduan ini mengatur bentuk dan aturannya, bukan isi
  naskahnya.

## 6A. Tokoh digambar ulang sebagai animasi (WAJIB)

- SEBELUM membuat video, WAJIB tonton referensi animasi di
  `referensi/animasi-referensi.html` dan baca `referensi/README.md`.
  Ikuti pola gerak, ekspresi, teks besar, dan ritme adegannya.
- Latar dan baju tokoh boleh diganti sesuai video. Polanya yang
  wajib sama.
- Referensi itu masih terlalu soft. Hasilmu WAJIB lebih agresif dan
  hidup: gerakan lebih tegas, ekspresi lebih besar, transisi dan
  pop teks lebih berani, kamera tetap diam dan stabil, narator
  lebih excited. Agresif artinya energik, bukan kasar/berisik.

- Lembar tokoh di `aset/tokoh/` adalah REFERENSI identitas: wajah,
  rambut, kacamata, pakaian, warna, dan proporsi tokoh utama.
- CARA MEMAKAI REFERENSI TOKOH (WAJIB, ini yang pernah salah):
  unduh file gambar asli `aset/tokoh/lembar-tokoh-utama.svg` dari
  repo, lalu masukkan file gambar itu sebagai referensi gambar
  (image reference/input) ke alat generate gambar/video di setiap
  adegan, supaya model yang keluar adalah model yang sama.
  Membaca cirinya lalu menggambar tokoh sendiri dari deskripsi
  bible itu DILARANG, termasuk menggambar pakai kode SVG, CSS,
  canvas, HTML, atau Python. Tokoh karangan sendiri, seberapa pun
  mirip cirinya, adalah GAGAL. Alasan supaya teks dan narasi persis
  BUKAN alasan mengganti cara ini: teks layar ditambahkan setelah
  visual jadi, narasi direkam terpisah, keduanya tidak mengharuskan
  tokoh digambar pakai kode. Kalau alat generate yang kamu punya
  tidak bisa menerima referensi gambar, BERHENTI dan lapor Bos
  persis kendalanya. Jangan jalan terus dengan tokoh karangan.
- DILARANG mengambil foto/gambar lembar tokoh itu lalu
  menggerak-gerakkannya, menggesernya, memperbesar-memperkecilnya,
  atau menganimasikan gambar diamnya sebagai hasil akhir.
- Setiap adegan WAJIB digambar ulang/di-generate sebagai animasi
  baru: tokoh berpose dan bergerak sesuai adegan, dengan ekspresi
  wajah yang berubah mengikuti narasi.
- Hasil yang terlihat seperti foto digerak-gerakkan adalah GAGAL dan
  wajib dibuat ulang sebelum dilaporkan.
- Kemiripan dengan referensi tetap dijaga: wajah, kacamata bulat
  hitam, rambut hitam bervolume menyapu kanan, sweater biru toska, celana krem,
  sepatu oranye tidak berubah antar adegan dan antar video.

## 6B. Naskah dan arahan adegan (WAJIB)

Naskah dibuat oleh Bos/Muse utama, bukan oleh anggota. Anggota
tinggal mengikuti arahan di naskah persis seperti tertulis.

Karena itu naskah WAJIB jelas dan rinci, supaya anggota tidak perlu
menebak:

- Adegan dipecah pendek-pendek: umumnya 3-7 detik per adegan, total
  8-10 adegan untuk video 45-55 detik. Adegan 6-8 detik boleh bila
  di dalamnya ada perubahan visual/ekspresi, bukan kondisi diam yang
  sama. Yang dilarang adalah satu kondisi visual bertahan lama
  tanpa perubahan, bukan angka detiknya. Tabel adegan di naskah yang
  sudah disetujui Bos adalah patokan akhir: anggota mengikuti tabel
  itu apa adanya dan tidak memecah/menggabungkan sendiri hanya
  karena hitungan adegannya beda dari patokan umum ini.
- Setiap adegan ditulis lengkap: detik, narasi persis, nada narator
  (semangat/penasaran/takjub/geli/hangat), teks layar, pose dan
  ekspresi tokoh, gerakan kamera, dan elemen yang muncul.
- Ekspresi dan pose tokoh berubah tiap adegan mengikuti isi narasi.
- Anggota dilarang mengubah, memanjangkan, atau menggabungkan adegan
  sendiri. Kalau arahan naskah kurang jelas, berhenti dan tanya Bos.

## 6C. Kamera tenang (WAJIB)

- Kamera pada dasarnya DIAM dan stabil di tiap adegan. Tokoh yang
  bergerak di dalam frame, bukan kamera yang mengejar tokoh.
- DILARANG kamera mengikuti objek terus-menerus, bergoyang, atau
  bergerak tanpa alasan. Itu membuat video terasa tidak bagus dan
  melelahkan ditonton.
- Gerakan kamera hanya sesekali dan bertujuan jelas: zoom pelan
  untuk penekanan, atau geser sekali saat pindah adegan. Maksimal
  satu gerakan kamera per adegan.
- Pergantian adegan memakai potongan (cut) yang bersih, bukan
  kamera melayang mengikuti tokoh ke adegan berikutnya.
- Di naskah, arahan kamera ditulis per adegan. Kalau tidak ditulis,
  artinya kamera diam.

## 7. Suara narator dan musik (WAJIB)

Narator adalah separuh nyawa video ini. Hasil yang pernah gagal:
narator terdengar LEMAH, pelan, dan tidak excited saat bercerita,
seperti membaca dongeng sebelum tidur. Itu GAGAL dan wajib dibuat
ulang, bukan dilaporkan.

Standar suara yang benar:

- Energi 8 dari 10 dari detik pertama sampai akhir. Seperti teman
  yang tidak sabar menceritakan kejadian lucu: suara tersenyum,
  intonasi naik-turun lebar, kata kunci dan punchline DITEKAN,
  jeda sepersekian detik sebelum kejutan, lalu meledak lagi.
- Tempo HIDUP dan agak cepat, sekitar 155-175 kata per menit.
  Dilarang tempo lambat, mendayu, atau jeda panjang antar kalimat.
  Kalimat pendek-pendek, langsung ke poin, sering menyapa penonton
  ("kamu pasti pernah", "nah, ini dia").
- Hook 3 detik pertama adalah bagian PALING bersemangat dan paling
  keras tekanannya. Bukan pembuka pelan yang baru semangat di
  tengah.
- Nada berubah mengikuti adegan sesuai kolom nada di naskah:
  semangat, penasaran, takjub, geli, hangat. Bagian lucu ada geli
  atau tawa kecilnya, bagian mengejutkan ada takjubnya. Satu nada
  yang sama dari awal sampai akhir itu SALAH.
- Dilarang terdengar seperti: membaca pengumuman, berita, ceramah,
  dongeng sebelum tidur, atau robot text-to-speech datar.

Arahan suara baku, WAJIB dipakai persis saat generate suara
(sesuaikan nada per adegan dari naskah):

> Suara laki-laki Indonesia muda, sangat excited dan ekspresif
> seperti teman semangat bercerita, energi tinggi, tempo agak
> cepat, intonasi naik-turun lebar, tersenyum saat bicara,
> penekanan kuat pada kata kunci, jeda singkat sebelum punchline,
> tidak datar, tidak pelan, tidak seperti membaca berita.

Penulisan naskah untuk mendukung suara excited:

- Kalimat narasi pendek, maksimal sekitar 12 kata per kalimat.
- DILARANG huruf kapital semua di narasi. Mesin pembaca suara
  mengira kata kapital sebagai singkatan dan mengejanya huruf per
  huruf. Penegasan ekspresi memakai kalimat pendek, tanda seru di
  akhir kalimat, dan jeda titik tiga singkat sebelum kejutan.
- Setiap naskah WAJIB punya bagian "Salinan baca untuk pembaca
  suara": hanya kalimat yang dibacakan, huruf biasa, angka dan
  singkatan ditulis sesuai bunyinya, jeda natural seperti orang
  bercerita, kalimat pendek tegas bertanda seru. Hanya salinan
  baca itu yang dimasukkan ke pembaca suara, persis apa adanya.
  Keterangan nada, teks layar, dan gambar adegan tidak ikut masuk.
- Suara baku kanal: laki-laki Indonesia energik dan tegas
  (karakter Brave Cloud, id avocado_v2:vg_id_m22), kecepatan
  sekitar 105. Kalau suara itu tidak tersedia di akun pembuat,
  pilih suara laki-laki Indonesia paling energik dan tegas yang
  ada, lalu uji satu adegan dan dengarkan sendiri: intonasi harus
  tegas dan excited, jeda hanya singkat sebelum kejutan, tidak ada
  kata yang dieja atau salah baca. Belum benar, perbaiki salinan
  bacanya dan uji lagi sebelum membuat penuh.
- Hindari kalimat panjang beranak-pinak; itu yang membuat narator
  terdengar lemah dan mengantuk.

Uji tolak sendiri sebelum lapor: dengarkan hasil suara tanpa
melihat gambar. Kalau terdengar lemah, pelan, datar, atau seperti
membaca, WAJIB generate ulang dengan arahan di atas sebelum
dilaporkan. Jangan melaporkan suara lemah sebagai selesai.

- Musik latar instrumental ringan, volume jauh di bawah suara
  narator, tidak menenggelamkan tekanan kata kunci.
- Efek suara kecil boleh: pop, ding, whoosh transisi. Tidak ramai.

## 8. Alur kerja (WAJIB, tidak boleh loncat)

1. Baca panduan ini dan `topik/daftar-topik.md`.
2. Lakukan riset hook sesuai `panduan/skill-riset-hook.md`.
3. Ajukan ke Bos: topik, kategori, 5 varian hook beserta skornya,
   ringkasan isi, dan sumber fakta. TUNGGU persetujuan Bos.
4. Tulis naskah lengkap memakai `panduan/template-naskah.md`:
   per adegan ada detik, kalimat narasi, teks layar, gambar adegan.
   TUNGGU persetujuan Bos.
5. Produksi video hanya dari naskah yang disetujui. Dilarang menambah
   klaim baru di luar naskah.
6. Periksa sendiri dengan daftar cek di bagian 9. Laporkan hasil
   pemeriksaan apa adanya, termasuk yang gagal.
7. TUNGGU persetujuan Bos sebelum posting. Posting hanya setelah Bos
   bilang jalan.
8. Setelah posting ke YouTube, Facebook, Instagram: ubah status topik
   menjadi selesai dan catat ketiga tautannya di `topik/daftar-topik.md`.

Status topik yang sah hanya: `ide`, `diajukan`, `naskah`, `produksi`,
`menunggu-posting`, `selesai`, `dibuang`. Pengerja yang mengambil topik
WAJIB mengubah statusnya lebih dulu supaya pengerja lain tidak
mengerjakan fakta yang sama.

## 9. Daftar cek sebelum lapor (WAJIB)

- [ ] Tokoh utama sama persis dengan lembar tokoh.
- [ ] Tidak ada dialog antar tokoh, tidak ada presenter ala berita.
- [ ] Hook muncul di 3 detik pertama: narasi, teks, visual sejalan.
- [ ] Durasi 30-60 detik, rasio 9:16.
- [ ] Teks sangat besar dan terbaca sekilas, umumnya maksimal 7 kata
      per tampilan, tidak menutupi wajah.
- [ ] Suara narator jelas, musik tidak menutupi suara.
- [ ] Semua klaim sesuai naskah yang disetujui dan punya sumber.
- [ ] Tidak ada aset tanpa lisensi jelas.

Kalau satu saja gagal: perbaiki, atau laporkan gagal apa adanya.
Dilarang melaporkan "selesai" untuk pekerjaan yang belum terverifikasi.
Definisi "selesai": sudah posting dan tautannya tercatat di repo.
File video jadi saja BUKAN selesai.

## 10. Posting (WAJIB TANYA DULU)

- Judul pendek, memancing penasaran, tapi jujur.
- Caption 1-2 kalimat plus satu pertanyaan ke penonton.
- Hashtag secukupnya: campuran umum dan kategori, contoh
  #fakta #faktapsikologi #tahukahkamu.
- Jadwal konsisten, target satu video per hari di jam ramai malam,
  kecuali Bos memerintahkan lain.
- Dilarang posting ulang video yang sama persis dalam waktu dekat.
