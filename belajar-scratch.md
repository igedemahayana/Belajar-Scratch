# Belajar Scratch dari Nol

## BAB 0 - Pola Pikir Dasar

Coding = memberi instruksi yang sangat jelas, berurutan, ke komputer yang sangat patuh tapi tidak punya akal.

Analogi: membuat resep untuk robot. Robot tidak tahu "secukupnya". Kamu harus bilang "5 detik" atau "10 langkah".

### 4 ide inti yang dipakai di semua bahasa pemrograman

1. **Urutan (Sequence)**: instruksi dijalankan dari atas ke bawah.
2. **Pengulangan (Loop)**: lakukan sesuatu berkali-kali.
3. **Percabangan (Condition)**: JIKA sesuatu benar, MAKA lakukan ini.
4. **Penyimpanan (Variable)**: simpan data, misalnya skor atau nyawa.

Hampir semua program, termasuk game, tersusun dari empat ide ini.

---

## BAB 1 - Mengenal Antarmuka Scratch

| Area                             | Fungsi                                   |
| -------------------------------- | ---------------------------------------- |
| **Block Palette**                | Daftar blok per kategori (kiri)          |
| **Code Area**                    | Tempat menyusun blok (tengah)            |
| **Stage**                        | Layar tempat sprite tampil (kanan atas)  |
| **Sprite Pane**                  | Daftar sprite (kanan bawah)              |
| **Backdrop/Stage Pane**          | Mengatur latar                           |
| **Tab Code / Costumes / Sounds** | Berpindah antara kode, gambar, dan suara |

- Sprite adalah karakter atau objek apa pun di Scratch [1]. Setiap sprite punya posisi x dan y di Stage [1].
- Saat tab Costumes dibuka, Code Area berganti menjadi Paint Editor. Saat tab Sounds dibuka, berganti menjadi Sound Editor [4].

### Tombol penting

- **Bendera hijau**: menjalankan program.
- **Stop merah**: menghentikan program.
- **Full screen**: tampilan penuh.
- **Small/Large stage**: mengubah ukuran Stage.
- **File → New / Load / Save**: membuat, membuka, dan menyimpan proyek.
- **Tutorials**: tutorial bawaan.
- **Extensions** (tombol kiri bawah): menambah kategori, misalnya Pen, Music, Text to Speech, Translate.

### Sistem koordinat Stage

- Pusat = (0, 0).
- X: -240 (kiri) sampai 240 (kanan).
- Y: -180 (bawah) sampai 180 (atas).
- Ingat seperti peta: x = kiri-kanan, y = atas-bawah.

---

## BAB 2 - Sprite, Costume, Backdrop

### Cara mengganti / menambah sprite

1. Klik ikon kucing di pojok kanan bawah (Choose a Sprite).
2. Pilihan: **Choose a Sprite** (pustaka), **Paint** (gambar sendiri), **Surprise** (acak), **Upload Sprite** (dari file).
3. Hapus sprite: klik ikon tempat sampah di sprite, atau klik kanan lalu _delete_.
4. Duplikat: klik kanan lalu _duplicate_.
5. Ubah nama, ukuran, arah, dan visibilitas lewat panel properti di atas Sprite Pane.

### Costume (kostum)

- Satu sprite bisa punya banyak costume. Pergantian costume menciptakan efek animasi, misalnya jalan atau terbang.
- Paint Editor dipakai untuk melihat, membuat, dan mengedit costume sprite [15].
- Tools Paint Editor: Select, Reshape, Brush, Eraser, Fill, Text, Line, Circle, Rectangle. Ada juga mode Bitmap dan Vector, serta Convert to Bitmap/Vector.
- Tips: gunakan **Vector** agar gambar tidak pecah saat diperbesar.
- Tombol **Set Rotation Center** menentukan titik putar sprite.

### Backdrop (latar)

- Dipilih lewat ikon di pojok kanan bawah, di bawah Sprite Pane.
- Backdrop tidak bisa bergerak. Ia hanya bisa berganti.

### Sounds

- Pilih dari pustaka, rekam sendiri, atau upload.
- Sound Editor bisa memotong, mengubah kecepatan, memberi gema, dan membalik suara.

---

## BAB 3 - Sembilan Kategori Blok

Setiap kategori punya warna sendiri [2]. Cara menghafal: **Gerak-Tampil-Suara-Pemicu-Atur-Rasakan-Hitung-Simpan-Buat sendiri**.

| #   | Kategori  | Warna          | Fungsi singkat                            |
| --- | --------- | -------------- | ----------------------------------------- |
| 1   | Motion    | Biru           | Menggerakkan dan memutar sprite [2]       |
| 2   | Looks     | Ungu           | Mengubah tampilan sprite [2]              |
| 3   | Sound     | Magenta/pink   | Memutar suara dan efeknya [2]             |
| 4   | Events    | Kuning         | Memulai tumpukan blok [2]                 |
| 5   | Control   | Oranye muda    | Mengatur alur: loop, if, tunggu [2]       |
| 6   | Sensing   | Biru muda/teal | Membaca mouse, keyboard, dan sentuhan [2] |
| 7   | Operators | Hijau          | Matematika, logika, dan teks [2]          |
| 8   | Variables | Oranye tua     | Menyimpan data dan daftar [2]             |
| 9   | My Blocks | Merah          | Blok buatan sendiri [2]                   |

### 3.1 MOTION (Gerak)

| Blok                                  | Arti                                                          |
| ------------------------------------- | ------------------------------------------------------------- |
| move (10) steps                       | Maju 10 langkah sesuai arah hadap                             |
| turn ↻ / ↺ (15) degrees               | Putar searah / berlawanan arah jarum jam                      |
| go to random position / mouse-pointer | Pindah ke posisi acak atau ke mouse                           |
| go to x: y:                           | Pindah ke koordinat tertentu                                  |
| glide (1) secs to ...                 | Meluncur halus ke posisi dalam waktu tertentu                 |
| point in direction (90)               | Menghadap arah: 90 = kanan, -90 = kiri, 0 = atas, 180 = bawah |
| point towards                         | Menghadap mouse atau sprite lain                              |
| change x by / set x to                | Geser atau atur posisi x saja                                 |
| change y by / set y to                | Geser atau atur posisi y saja                                 |
| if on edge, bounce                    | Memantul saat kena tepi                                       |
| set rotation style                    | Atur gaya putar: all around, left-right, don't rotate         |
| x position, y position, direction     | Reporter: nilai posisi dan arah saat ini                      |

### 3.2 LOOKS (Tampilan)

| Blok                                                     | Arti                                                              |
| -------------------------------------------------------- | ----------------------------------------------------------------- |
| say ... for 2 seconds                                    | Menampilkan gelembung ucapan sementara                            |
| say ...                                                  | Gelembung ucapan tetap                                            |
| think ... (for secs)                                     | Gelembung pikiran                                                 |
| switch costume to                                        | Ganti kostum tertentu                                             |
| next costume                                             | Kostum berikutnya                                                 |
| switch backdrop to / next backdrop                       | Ganti latar                                                       |
| change size by / set size to %                           | Ubah ukuran                                                       |
| change effect by / set effect to / clear graphic effects | Efek warna, fisheye, pusaran, pixelate, mosaic, brightness, ghost |
| show / hide                                              | Tampilkan atau sembunyikan sprite                                 |
| go to front/back layer                                   | Pindah ke lapisan paling depan atau belakang                      |
| go forward/backward layers                               | Maju atau mundur beberapa lapisan                                 |
| costume number/name, backdrop number/name, size          | Reporter                                                          |

### 3.3 SOUND (Suara)

| Blok                             | Arti                                         |
| -------------------------------- | -------------------------------------------- |
| play sound until done            | Putar suara, program menunggu sampai selesai |
| start sound                      | Putar suara, program langsung lanjut         |
| stop all sounds                  | Hentikan semua suara                         |
| change/set pitch effect          | Ubah nada                                    |
| change/set pan left/right effect | Geser suara ke kiri atau kanan               |
| clear sound effects              | Hapus efek                                   |
| change/set volume                | Ubah volume                                  |
| volume                           | Reporter volume                              |

### 3.4 EVENTS (Pemicu)

| Blok                      | Arti                                       |
| ------------------------- | ------------------------------------------ |
| when green flag clicked   | Mulai saat bendera diklik                  |
| when [space] key pressed  | Mulai saat tombol ditekan                  |
| when this sprite clicked  | Mulai saat sprite diklik                   |
| when backdrop switches to | Mulai saat latar berganti                  |
| when [loudness] > 10      | Mulai saat suara atau timer melewati nilai |
| when I receive [pesan]    | Mulai saat menerima pesan                  |
| broadcast [pesan]         | Kirim pesan ke semua sprite                |
| broadcast and wait        | Kirim pesan lalu tunggu sampai selesai     |

Catatan: blok Events berbentuk topi (hat). Tanpa blok ini, tumpukan kode tidak akan jalan sendiri.

### 3.5 CONTROL (Kendali)

| Blok                                     | Arti                        |
| ---------------------------------------- | --------------------------- |
| wait (1) seconds                         | Tunggu                      |
| repeat (10)                              | Ulangi sekian kali          |
| forever                                  | Ulangi tanpa henti          |
| if ... then                              | Jika benar, jalankan        |
| if ... then ... else                     | Jika benar A, jika tidak B  |
| wait until                               | Tunggu sampai kondisi benar |
| repeat until                             | Ulangi sampai kondisi benar |
| stop [all / this script / other scripts] | Hentikan                    |
| when I start as a clone                  | Perintah untuk klon         |
| create clone of                          | Buat salinan sprite         |
| delete this clone                        | Hapus klon                  |

### 3.6 SENSING (Pengindraan)

| Blok                      | Arti                                     |
| ------------------------- | ---------------------------------------- |
| touching [..]?            | Menyentuh mouse, tepi, atau sprite lain? |
| touching color?           | Menyentuh warna tertentu?                |
| color is touching color?  | Warna A menyentuh warna B?               |
| distance to               | Jarak ke objek                           |
| ask ... and wait / answer | Tanya pemain, jawaban disimpan di answer |
| key [..] pressed?         | Tombol ditekan?                          |
| mouse down?               | Mouse diklik?                            |
| mouse x / mouse y         | Posisi mouse                             |
| set drag mode             | Atur apakah sprite bisa diseret          |
| loudness                  | Volume mikrofon                          |
| timer / reset timer       | Stopwatch                                |
| [x position] of [sprite]  | Ambil data dari sprite lain              |
| current [year/month/..]   | Waktu sekarang                           |
| days since 2000           | Jumlah hari sejak tahun 2000             |
| username                  | Nama pengguna                            |

### 3.7 OPERATORS (Operator)

| Blok                    | Arti                              |
| ----------------------- | --------------------------------- |
| + − × /                 | Tambah, kurang, kali, bagi        |
| pick random (1) to (10) | Angka acak                        |
| > < =                   | Perbandingan                      |
| and / or / not          | Logika                            |
| join [a] [b]            | Gabung teks                       |
| letter (1) of [..]      | Ambil huruf ke-n                  |
| length of               | Panjang teks                      |
| [..] contains [..]?     | Apakah teks mengandung teks lain? |
| mod                     | Sisa bagi (cek genap/ganjil)      |
| round                   | Pembulatan                        |
| abs, sqrt, sin, dll.    | Fungsi matematika                 |

### 3.8 VARIABLES (Variabel)

| Blok                            | Arti                                |
| ------------------------------- | ----------------------------------- |
| Make a Variable                 | Buat variabel baru                  |
| set [var] to                    | Isi nilai                           |
| change [var] by                 | Tambah atau kurangi                 |
| show / hide variable            | Tampilkan atau sembunyikan di layar |
| Make a List                     | Buat daftar                         |
| add / delete / insert / replace | Kelola isi daftar                   |
| item # of / length of list      | Cek isi daftar                      |
| contains?                       | Apakah daftar berisi?               |

- Variabel adalah nilai yang bisa berubah, tersimpan di memori Scratch [3].
- **For all sprites**: dipakai semua sprite (global).
- **For this sprite only**: hanya milik satu sprite (lokal).

### 3.9 MY BLOCKS (Blok Buatan Sendiri)

- Fungsinya membungkus beberapa blok menjadi satu perintah yang bisa dipakai ulang. Di bahasa lain, ini disebut function atau procedure [3].
- Cara membuat: **Make a Block** → beri nama → tambahkan input (angka/teks/boolean) kalau perlu.
- Opsi **Run without screen refresh** membuat blok berjalan sangat cepat tanpa menggambar ulang layar [10].
- Contoh: blok `gambar persegi (ukuran)`.

---

## BAB 4 - Bentuk Blok (Cara Membaca Puzzle)

| Bentuk                  | Nama     | Fungsi                           |
| ----------------------- | -------- | -------------------------------- |
| Topi (melengkung atas)  | Hat      | Memulai skrip                    |
| Persegi dengan tonjolan | Stack    | Perintah biasa                   |
| Bentuk "C"              | C-block  | Membungkus blok lain (loop, if)  |
| Bulat                   | Reporter | Mengembalikan angka atau teks    |
| Segi enam               | Boolean  | Mengembalikan benar atau salah   |
| Rata bawah              | Cap      | Mengakhiri skrip (stop, forever) |

Aturan: bulat masuk ke slot bulat, segi enam masuk ke slot segi enam. Segi enam hanya cocok dengan slot segi enam, tidak dengan slot bulat.

---

## BAB 5 - Proyek Latihan Bertahap

1. **Kucing berjalan**: `when flag clicked` → `go to x:0 y:0` → `forever` { `move 5 steps`, `if on edge bounce` }.
2. **Kucing mengikuti mouse**: `forever` { `point towards mouse-pointer`, `move 3 steps` }.
3. **Kontrol keyboard**: 4 blok `when [arrow] key pressed` → `change x/y by`.
4. **Game tangkap bola**: variabel `skor`. `if touching bola` → `change skor by 1` → bola `go to` posisi acak.
5. **Tambah nyawa dan Game Over**: variabel `nyawa`. `if nyawa = 0` → `broadcast game over` → `stop all`.
6. **Refactor**: bungkus kode berulang ke dalam My Blocks.

---

## BAB 6 - Kesalahan Umum dan Polanya

| Kesalahan umum                  | Penyebab                             | Pola yang benar                               |
| ------------------------------- | ------------------------------------ | --------------------------------------------- |
| Kode tidak jalan                | Tidak ada blok hat                   | Mulai tiap skrip dengan Events                |
| Sprite tidak bereaksi pada `if` | `if` hanya dicek sekali              | Taruh `if` **di dalam** `forever`             |
| Sprite bergerak kebalik         | Arah hadap salah                     | Cek `direction` dan rotation style            |
| Skor tidak mulai dari 0         | Lupa reset                           | Selalu `set skor to 0` saat bendera diklik    |
| Teks `10` dianggap kata         | Salah memakai blok                   | Gunakan `join` untuk teks, `+` untuk angka    |
| Kode tertukar antar sprite      | Kode ada di sprite yang salah        | Cek sprite yang sedang dipilih                |
| Variabel bentrok                | Global vs lokal                      | Pakai nama jelas dan pilih scope dengan benar |
| Sprite hilang                   | Terkena `hide` atau lapisan tertutup | Tambah `show` di awal                         |
| Gerak terlalu cepat atau lambat | Loop tanpa jeda                      | Tambah `wait 0.01` atau kecilkan langkah      |
| Dua skrip saling bertabrakan    | Dua loop mengubah hal yang sama      | Satu tugas, satu skrip                        |
| `touching color` tidak akurat   | Warna mirip                          | Gunakan warna yang unik                       |

---

## BAB 7 - Pola Belajar yang Efektif

### Pola pikir 5 langkah

1. **Tujuan**: apa yang ingin terjadi? Tulis dalam satu kalimat.
2. **Pecah**: bagi menjadi langkah kecil.
3. **Cocokkan**: tiap langkah dipasangkan dengan satu kategori blok.
4. **Uji kecil**: jalankan setiap kali menambah 1-2 blok.
5. **Perbaiki**: kalau salah, cari bagian yang tidak berjalan sesuai harapan.

### Pola memilih blok

- "Kapan dimulai?" → Events.
- "Berapa kali atau sampai kapan?" → Control.
- "Apa syaratnya?" → if + Sensing/Operators.
- "Berapa nilainya?" → Variables.
- "Ada yang berulang?" → My Blocks.

### Pola umum dalam game

- **Inisialisasi**: set posisi, skor, dan nyawa di awal.
- **Loop utama**: `forever` yang mengecek kondisi.
- **Reaksi**: `if` lalu aksi.
- **Akhir**: broadcast game over.

### Kebiasaan belajar

- Remix proyek orang lain, lalu ubah satu hal dan lihat dampaknya.
- Satu konsep per sesi, sekitar 30-45 menit.
- Beri nama sprite dan variabel yang jelas.
- Jelaskan kodemu dengan kata-kata sendiri (rubber duck debugging).
- Simpan versi lama sebelum eksperimen besar.

---

## BAB 8 - Hal yang Jarang Diajarkan

- **Broadcast** adalah cara sprite saling "berbicara".
- **Clone** cocok untuk banyak objek serupa, seperti peluru atau musuh.
- **Extensions** menambah kemampuan, misalnya Pen untuk menggambar.
- **Debugging**: klik satu tumpukan blok untuk menjalankan bagian itu saja. Tampilkan variabel untuk melihat nilainya.
- **Layer**: sprite yang tertutup mungkin masih ada.
- **Backpack**: menyimpan aset antar proyek (perlu login).
- **Shortcut**: klik kanan di Code Area → _Clean up Blocks_ untuk merapikan; _Add Comment_ untuk catatan.
- Cloud variable hanya untuk akun terdaftar.

---

## BAB 9 - Roadmap 4 Minggu

| Minggu | Fokus                            | Output                     |
| ------ | -------------------------------- | -------------------------- |
| 1      | Antarmuka, Motion, Looks, Events | Animasi sederhana          |
| 2      | Control, Sensing, Sound          | Game kontrol keyboard      |
| 3      | Operators, Variables             | Game dengan skor dan nyawa |
| 4      | My Blocks, Clone, Broadcast      | Game lengkap dengan level  |

## Latihan Mandiri

1. Buat kuis 3 pertanyaan dengan `ask` dan `answer`.
2. Buat kalkulator sederhana.
3. Gambar bintang dengan extension Pen.
4. Buat game menghindar dengan clone.

## Referensi

- scratch.mit.edu (Tutorials, Ideas)
- Scratch Wiki (en.scratch-wiki.info)
- Scratch Foundation Learning Library
