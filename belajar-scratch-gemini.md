# 🎓 CS50xScratch: Panduan Belajar Coding dari Nol Tanpa Pusing
**Oleh: Profesor Ilmu Komputer (MIT Media Lab Style)**  
*Target: Pemula mutlak yang belum pernah menyentuh logika pemrograman sama sekali.*

---

## 🌟 Bagian 1: Apa Itu Coding & Scratch? (Bahasa Bayi)

Bayangkan kamu punya **robot peliharaan yang sangat penurut, tapi sangat polos**. Robot ini tidak bisa menebak keinginanmu. Jika kamu bilang *"Ambilkan minum"*, dia akan diam saja karena tidak tahu cara jalan, tidak tahu di mana gelasnya, dan tidak tahu cara memegang.

Kamu harus menyuruhnya langkah demi langkah:
1. Jalan maju 5 langkah.
2. Angkat tangan kanan.
3. Genggam gelas.

Nah, **Coding** adalah cara kita menulis daftar perintah untuk si robot.  
**Scratch** adalah bahasa perintah yang bentuknya seperti **mainan bongkar pasang LEGO**. Kamu tidak perlu mengetik tulisan bahasa Inggris yang rumit dan rawan salah ketik. Kamu cukup menyusun balok-balok warna-warni. Jika bentuk baloknya cocok, artinya perintahnya masuk akal!

---

## 🖥️ Bagian 2: Mengenal Ruang Kerja (Tools) Scratch

Saat kamu membuka Scratch, layarnya terbagi menjadi **4 area utama**. Anggap saja ini seperti meja kerja seorang sutradara film animasi:

1. **Stage (Panggung) - *Kanan Atas***
   * **Apa ini?** Layar TV tempat film atau game kamu diputar.
   * **Bendera Hijau (Go):** Tombol "Action!" untuk memulai program.
   * **Tanda Stop Merah:** Tombol "Cut!" untuk menghentikan semuanya.
   * **Koordinat (X dan Y):** Di bawah panggung ada tulisan `x` dan `y`. Bayangkan panggung ini punya garis tak terlihat. 
     * `X` adalah jalan mendatar (**Kiri** = minus `-`, **Kanan** = plus `+`).
     * `Y` adalah jalan tegak (**Bawah** = minus `-`, **Atas** = plus `+`).
     * Titik tengah layar adalah `x: 0, y: 0`.

2. **Sprite List (Daftar Aktor) - *Kanan Bawah***
   * **Sprite** adalah sebutan untuk aktor atau benda di dalam game (misalnya: Kucing Scratch, bola, mobil, musuh).
   * **Cara Ganti/Tambah Sprite:** Klik ikon **Kepala Kucing dengan tanda `+`** di pojok kanan bawah. Kamu bisa pilih dari galeri, gambar sendiri, atau *upload* foto dari komputermu.
   * **Backdrop (Latar Belakang):** Di sebelah kanan daftar Sprite, ada tombol bergambar **Lukisan dengan tanda `+`**. Ini untuk mengganti *wallpaper* panggung (misal: ganti jadi luar angkasa, kamar tidur, atau lapangan bola).

3. **Block Palette (Kotak Perkakas) - *Kiri***
   * Tempat semua balok LEGO perintah disimpan, dikelompokkan berdasarkan warna.
   * **Tab di Kiri Atas (Sangat Penting!):**
     * **Code:** Tempat balok perintah.
     * **Costumes (Kostum):** Tempat mengganti baju/pose aktor (misal: kucing jalan kaki kiri, kucing jalan kaki kanan) agar terlihat seperti bergerak sungguhan.
     * **Sounds (Suara):** Tempat merekam suaramu sendiri atau memilih efek suara (meong, ledakan, musik).

4. **Coding Area (Meja Rakit) - *Tengah***
   * Area kosong tempat kamu menyeret (*drag and drop*) balok dari kiri dan menyambungkannya ke bawah seperti rantai.

---

## 🧱 Bagian 3: Bedah Tuntas 9 Kategori Blok Utama

Di Scratch, ada 9 kelompok balok utama. Mari kita kenali sifat mereka satu per satu:

### 1. 🔵 Motion (Gerakan) - *Warna Biru Tua*
* **Fungsi:** Mengatur ke mana aktor pergi dan ke mana dia menghadap.
* **Analogi Bayi:** Kaki dan kompas si aktor.
* **Blok Wajib Tahu:**
  * `move 10 steps`: Maju ke arah hadapnya. (Kalau mau mundur, isi angka minus, misal `-10`).
  * `turn ↻ 15 degrees` / `turn ↺ 15 degrees`: Berputar ke kanan atau ke kiri.
  * `go to x: 0 y: 0`: Teleportasi instan ke titik koordinat tertentu.
  * `glide 1 secs to x: ... y: ...`: Meluncur mulus dari tempat asal ke tujuan dalam waktu 1 detik (tidak teleportasi).
  * `point in direction 90`: Menghadap ke arah tertentu (`90` = kanan, `-90` = kiri, `0` = atas, `180` = bawah).
  * `if on edge, bounce`: Kalau menabrak pinggir layar, langsung memantul balik.

### 2. 🟣 Looks (Tampilan) - *Warna Ungu*
* **Fungsi:** Mengatur apa yang dilihat penonton dari si aktor.
* **Analogi Bayi:** Baju, riasan wajah, ukuran tubuh, dan balon komik ucapan.
* **Blok Wajib Tahu:**
  * `say "Hello!" for 2 seconds`: Memunculkan balon komik tulisan selama 2 detik.
  * `switch costume to ...` / `next costume`: Mengganti pose aktor (penting untuk bikin animasi lari!).
  * `switch backdrop to ...`: Mengganti latar belakang panggung.
  * `change size by 10` / `set size to 100%`: Membesarkan atau mengecilkan ukuran aktor.
  * `show` / `hide`: Menampilkan aktor atau membuatnya menghilang (menjadi hantu/tak terlihat).

### 3. 🩷 Sound (Suara) - *Warna Merah Muda / Magenta*
* **Fungsi:** Mengatur telinga penonton.
* **Analogi Bayi:** Mulut dan pemutar musik.
* **Blok Wajib Tahu:**
  * `play sound ... until done`: Mainkan suara sampai habis dulu, baru lanjut ke perintah berikutnya.
  * `start sound ...`: Mulai bunyikan suara, dan langsung lanjut ke perintah berikutnya tanpa menunggu suaranya selesai (cocok untuk efek tembakan!).
  * `stop all sounds`: Matikan semua suara yang sedang berisik.

### 4. 🟡 Events (Kejadian / Pemicu) - *Warna Kuning*
* **Fungsi:** Tombol *Start* atau pemicu kapan sebuah rangkaian perintah harus mulai berjalan. **Bentuk atasnya melengkung seperti topi** (tidak bisa disambung balok lain di atasnya).
* **Analogi Bayi:** Peluit wasit atau bel rumah. Tanpa bel berbunyi, tidak ada yang bergerak.
* **Blok Wajib Tahu:**
  * `when 🚩 clicked`: Mulai jalan saat bendera hijau diklik.
  * `when [space] key pressed`: Mulai jalan saat tombol spasi (atau panah keyboard) ditekan.
  * `when this sprite clicked`: Mulai jalan saat aktor ini diklik pakai mouse.
  * `when I receive [pesan1]` & `broadcast [pesan1]`: **Sistem Walkie-Talkie!** Satu aktor berteriak lewat radio (*broadcast*), aktor lain yang mendengar (*receive*) akan langsung bereaksi.

### 5. 🟠 Control (Kendali / Alur) - *Warna Oranye*
* **Fungsi:** Mengatur waktu, pengulangan, dan pengambilan keputusan (otak logika). Bentuknya sering seperti **mulut buaya yang menganga** untuk memeluk balok lain di dalamnya.
* **Analogi Bayi:** Lampu lalu lintas dan jam tangan.
* **Blok Wajib Tahu:**
  * `wait 1 seconds`: Berhenti sejenak (jeda) sebelum melakukan perintah berikutnya.
  * `repeat 10`: Ulangi perintah di dalam mulut buaya sebanyak 10 kali.
  * `forever`: Ulangi terus-menerus tanpa henti sampai tombol stop merah ditekan!
  * `if < ... > then`: **Logika "JIKA... MAKA..."**. Jika syarat di dalam segi enam terpenuhi, lakukan perintah di dalamnya.
  * `if < ... > then ... else ...`: **Logika "JIKA... MAKA... KALAU TIDAK..."**. Punya dua pilihan jalan.
  * `create clone of [myself]`: Menggandakan diri sendiri (misal: bikin peluru yang ditembakkan berkali-kali).

### 6. 🩵 Sensing (Sensor / Indra) - *Warna Biru Muda*
* **Fungsi:** Mendeteksi keadaan di sekitar aktor. Bentuknya **segi enam (lancip kiri-kanan)** atau **lonjong**. Tidak bisa berdiri sendiri, harus dimasukkan ke dalam lubang blok *Control* atau *Operators*.
* **Analogi Bayi:** Mata, kulit peraba, dan telinga si aktor.
* **Blok Wajib Tahu:**
  * `touching [mouse-pointer / edge / Sprite2]?`: Apakah aku sedang menyentuh musuh/pinggir layar? (Jawabannya cuma *Ya* atau *Tidak*).
  * `touching color [warna]?`: Apakah aku menyentuh warna tertentu (misal: warna hijau rumput atau merah lava)?
  * `key [space] pressed?`: Apakah tombol spasi sedang ditekan sekarang?
  * `ask "Siapa namamu?" and wait`: Memunculkan kotak ketik di layar untuk pemain mengisi jawaban, lalu menyimpannya di blok lonjong `answer`.

### 7. 🟢 Operators (Matematika & Logika) - *Warna Hijau*
* **Fungsi:** Kalkulator dan penyambung kata. Bentuknya juga segi enam dan lonjong.
* **Analogi Bayi:** Otak bagian berhitung dan membandingkan.
* **Blok Wajib Tahu:**
  * `+`, `-`, `*` (kali), `/` (bagi): Kalkulator dasar.
  * `pick random 1 to 10`: Mengocok dadu angka acak dari 1 sampai 10 (bagus untuk membuat musuh muncul di tempat tak terduga).
  * `>`, `<`, `=`: Membandingkan angka (Lebih besar dari, lebih kecil dari, sama dengan).
  * `< ... > and < ... >`: Keduanya **HARUS** benar.
  * `< ... > or < ... >`: Salah satu saja benar sudah cukup.
  * `not < ... >`: Kebalikannya (jika tidak menyentuh, maka...).

### 8. 🟧 Variables (Variabel / Kotak Penyimpan) - *Warna Oranye Tua*
* **Fungsi:** Menyimpan data yang bisa berubah-ubah selama game berjalan.
* **Analogi Bayi:** Kotak makan berlabel nama. Misalnya kotak bernama **"SKOR"** atau **"NYAWA"**. Isinya bisa ditambah atau dikurangi.
* **Blok Wajib Tahu:**
  * `set [Skor] to 0`: Mengatur isi kotak menjadi 0 (wajib dipasang di awal game agar skor ter-reset!).
  * `change [Skor] by 1`: Menambah isi kotak sebanyak 1 (misal saat dapat koin). Kalau mau mengurangi nyawa, isi dengan `-1`.

### 9. 🟥 My Blocks (Blok Buatanku) - *Warna Merah Muda Gelap*
* **Fungsi:** Membuat blok perintah custom sendiri.
* **Analogi Bayi:** Membuat "jurus rahasia". Daripada menyusun 10 balok yang sama berulang kali untuk gerakan melompat, kamu bungkus 10 balok itu jadi 1 balok baru bernama `Lompat Tinggi`.

---

## 🧩 Bagian 4: 4 Pola Emas & Jebakan Pemula (Wajib Hafal!)

Sebagai dosen Ilmu Komputer, saya melihat 90% pemula melakukan kesalahan yang sama persis. Ini adalah **Pola Rahasia** agar kamu langsung jago:

### Pola 1: Pola "Reset di Awal" (Anti-Berantakan)
* **Kesalahan Pemula:** Saat game diulang (klik bendera hijau), karakter masih berada di posisi kalah, ukurannya masih raksasa, atau skornya masih sisa permainan sebelumnya.
* **Polanya:** Setiap kali membuat program, di bawah `when 🚩 clicked`, **SELALU** pasang status awal:
  * `go to x: 0 y: 0` (posisi awal)
  * `show` (pastikan terlihat)
  * `set size to 100%` (ukuran normal)
  * `set [Skor] to 0` (skor mulai dari nol)

### Pola 2: Pola "Satpam 24 Jam" (`Forever` + `If`)
* **Kesalahan Pemula:** Pemula menaruh blok `if <touching musuh?> then` langsung di bawah `when 🚩 clicked` tanpa pembungkus. Akibatnya, komputer hanya mengecek tabrakan selama **0,001 detik** saat bendera diklik, setelah itu komputer tidur!
* **Polanya:** Jika kamu ingin komputer terus-menerus mengecek sesuatu (seperti tombol keyboard ditekan atau tabrakan musuh), **WAJIB** bungkus `if` di dalam `forever`.
  ```text
  when 🚩 clicked
  forever
      if <key [right arrow] pressed?> then
          change x by 10
      end
  end
  ```

### Pola 3: Pola "Animasi Terlalu Cepat"
* **Kesalahan Pemula:** Memasang `forever` -> `next costume`. Hasilnya karakter berganti baju sangat cepat seperti kesetrum (1 detik ganti 30 kali!).
* **Polanya:** Selalu selipkan jeda waktu kecil di dalam pengulangan animasi.
  ```text
  forever
      next costume
      wait 0.1 seconds
  end
  ```

### Pola 4: Pola "Gaya Jalan Kiri-Kanan Terbalik"
* **Kesalahan Pemula:** Saat karakter disuruh menghadap ke kiri (`point in direction -90`), gambarnya malah jungkir balik kepalanya di bawah!
* **Polanya:** Tambahkan satu blok dari kategori *Motion* di awal game: `set rotation style [left-right]`. Ini mengunci karakter agar hanya menoleh kanan-kiri, bukan berputar jungkir balik seperti jarum jam.

---

## 💡 Bagian 5: Rahasia Tingkat Lanjut yang Jarang Diketahui Pemula

Jika kamu sudah paham 4 bagian di atas, 3 konsep tersembunyi ini akan membuat levelmu setara mahasiswa tingkat lanjut:

1. **Extension (Ekstensi Rahasia di Pojok Kiri Bawah):**
   Lihat tombol biru kecil di pojok kiri bawah layar (gambar balok + tanda tambah). Di sana ada fitur tersembunyi yang keren! Kamu bisa mengaktifkan **Pen** (membuat aktor bisa menggambar garis saat berjalan), **Text to Speech** (membuat komputermu bisa berbicara membaca teks bahasa Indonesia/Inggris), hingga **Video Sensing** (menggerakkan game pakai gerakan tanganmu di depan kamera webcam!).
2. **Backpack (Tas Ransel di Bawah Layar):**
   Di bagian paling bawah layar ada tab tulisan **Backpack**. Jika kamu sudah susah payah membuat kodingan lompat yang bagus di satu proyek, kamu bisa menyeret balok itu masuk ke dalam *Backpack*. Saat kamu membuat proyek baru, kamu tinggal buka ranselmu dan mengeluarkan kodingan itu tanpa perlu merakit ulang dari nol!
3. **Konsep "Parallelism" (Multitasking):**
   Di dalam satu aktor (Sprite), kamu **boleh** punya lebih dari satu topi `when 🚩 clicked` yang berjalan bersamaan! 
   * *Tumpukan 1:* Khusus mengurus gerakan maju-mundur.
   * *Tumpukan 2:* Khusus mengurus musik latar.
   * *Tumpukan 3:* Khusus mengecek apakah nyawa sudah habis.
   Ini membuat kode kamu rapi dan tidak menumpuk panjang ke bawah seperti kereta api.

---

## 🚀 Tantangan Pertama Mahasiswa Baru (Coba Sekarang!)

Untuk membuktikan kamu sudah paham, coba buat proyek mini **1 Menit** ini:
1. Pilih Sprite Kucing.
2. Pasang topi `when 🚩 clicked`.
3. Pasang blok `forever`.
4. Di dalam `forever`, masukkan `move 10 steps`, `if on edge, bounce`, dan `next costume`.
5. Tambahkan `set rotation style [left-right]` tepat di bawah bendera hijau.
6. Klik Bendera Hijau, dan lihat kucingmu berpatroli bolak-balik!

*Selamat! Kamu baru saja memahami konsep dasar Loop (Pengulangan), Condition (Kondisi), dan State (Keadaan) yang digunakan oleh para insinyur perangkat lunak di seluruh dunia!*
```

Catatan lengkapnya sudah tersusun rapi di atas dalam format Markdown (`.md`) yang siap kamu simpan atau cetak. Apakah ada bagian tertentu yang ingin kita praktikkan langsung dengan membuat satu ide game sederhana?