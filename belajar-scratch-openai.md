# BELAJAR SCRATCH DARI NOL
## Modul pemula: dari “aku belum paham coding” sampai bisa membuat project sendiri

> **Cara belajar:** pelan-pelan, satu ide setiap kali, langsung dicoba. Kamu tidak perlu jago matematika atau pernah belajar coding untuk mulai.
>
> Materi ini menggunakan bahasa sederhana. Istilah teknis tetap dikenalkan, tetapi selalu diterjemahkan ke contoh sehari-hari.

**Versi:** Scratch 3.0  
**Target:** pemula total  
**Bahasa:** Indonesia  
**Tujuan akhir:** memahami cara kerja Scratch, mengenali kategori blok, dan membuat animasi serta game sederhana.

---

## Daftar isi

1. [Apa itu Scratch?](#1-apa-itu-scratch)
2. [Cara berpikir seperti programmer](#2-cara-berpikir-seperti-programmer)
3. [Mengenal layar Scratch](#3-mengenal-layar-scratch)
4. [Sprite, costume, backdrop, dan sound](#4-sprite-costume-backdrop-dan-sound)
5. [Bentuk blok dan cara menyambungkannya](#5-bentuk-blok-dan-cara-menyambungkannya)
6. [Sembilan konsep dasar Scratch](#6-sembilan-konsep-dasar-scratch)
   - Motion
   - Looks
   - Sound
   - Events
   - Control
   - Sensing
   - Operators
   - Variables
   - My Blocks
7. [Daftar blok inti berdasarkan kategori](#7-daftar-blok-inti-berdasarkan-kategori)
8. [Extensions: fitur tambahan](#8-extensions-fitur-tambahan)
9. [Pola berpikir yang sering dipakai](#9-pola-berpikir-yang-sering-dipakai)
10. [Kesalahan pemula dan cara memperbaikinya](#10-kesalahan-pemula-dan-cara-memperbaikinya)
11. [Latihan proyek bertahap](#11-latihan-proyek-bertahap)
12. [Cara mencari bug / debugging](#12-cara-mencari-bug--debugging)
13. [Kamus istilah sederhana](#13-kamus-istilah-sederhana)
14. [Rencana belajar 14 hari](#14-rencana-belajar-14-hari)
15. [Checklist kemampuan](#15-checklist-kemampuan)
16. [Sumber belajar](#16-sumber-belajar)

---

# 1. Apa itu Scratch?

**Scratch** adalah bahasa pemrograman visual. Artinya, kita membuat perintah dengan menyusun balok-balok berwarna, bukan mengetik kode panjang.

Bayangkan kamu sedang menyusun LEGO:

- Satu balok = satu perintah.
- Beberapa balok yang tersambung = satu rangkaian perintah.
- Rangkaian perintah = program.
- Hasil program = animasi, cerita, permainan, musik, atau karya interaktif.

Scratch dikembangkan oleh tim di MIT Media Lab. Scratch dirancang agar pemula dapat belajar membuat sesuatu sambil memahami cara berpikir komputasional.

### Apa yang bisa dibuat?

- Animasi karakter berjalan.
- Cerita interaktif dengan pilihan.
- Game menangkap benda.
- Game labirin.
- Kuis sederhana.
- Musik dan pola visual.
- Simulasi sederhana.

### Scratch bukan sekadar permainan anak-anak

Di balik balok yang lucu, Scratch mengajarkan ide pemrograman yang juga dipakai dalam bahasa pemrograman lain:

- **Sequence:** urutan instruksi.
- **Event:** sesuatu yang memulai aksi.
- **Loop:** mengulang aksi.
- **Condition:** mengambil keputusan.
- **Variable:** menyimpan informasi.
- **Function / procedure:** mengelompokkan instruksi agar dapat dipakai ulang.
- **Debugging:** mencari dan memperbaiki kesalahan.

**Ingat:** belajar Scratch bukan menghafal semua balok. Belajar Scratch adalah belajar memilih balok yang cocok untuk tujuan tertentu.

## 1.1 Mulai membuka Scratch

1. Buka <https://scratch.mit.edu/>.
2. Pilih **Create** untuk membuka editor.
3. Kamu akan melihat proyek baru, biasanya sudah berisi sprite kucing.
4. Coba klik bendera hijau setelah ada kode yang bisa dijalankan.

Kamu dapat mencoba editor tanpa harus langsung memahami semuanya. Jangan takut menekan tombol; proyek latihan bisa dibuat baru kapan saja.

---

# 2. Cara berpikir seperti programmer

Sebelum belajar balok, kita belajar cara memberi instruksi.

## 2.1 Komputer itu patuh, bukan pembaca pikiran

Misalnya kamu berkata kepada teman:

> “Tolong ambilkan minum.”

Temanmu mungkin bisa menebak maksudmu. Komputer tidak boleh diminta menebak. Instruksi perlu dibuat jelas.

Instruksi yang lebih jelas:

1. Berdiri.
2. Jalan ke meja.
3. Ambil gelas.
4. Tuang air.
5. Bawa gelas ke sini.

Dalam coding, urutan langkah seperti ini disebut **algoritma**.

**Algoritma = daftar langkah untuk menyelesaikan suatu tugas.**

## 2.2 Tiga pertanyaan sebelum menyusun blok

Setiap kali ingin membuat sesuatu, tanyakan:

1. **Kapan mulai?**  
   Contoh: saat bendera hijau diklik, tombol spasi ditekan, atau sprite diklik.

2. **Apa yang dilakukan?**  
   Contoh: bergerak, berbicara, berganti kostum, atau menambah skor.

3. **Kapan berhenti atau mengulang?**  
   Contoh: berhenti setelah 3 detik, mengulang terus, atau berhenti saat menyentuh garis.

Pola ini akan membantumu memilih kategori blok.

## 2.3 Urutan, pengulangan, dan keputusan

| Konsep | Bahasa sehari-hari | Contoh |
|---|---|---|
| Sequence | Kerjakan A, lalu B, lalu C | Jalan, bicara, lalu melompat |
| Loop | Ulangi lagi | Kedip terus |
| Condition | Kalau begini, lakukan itu | Kalau menyentuh apel, tambah skor |
| Event | Saat sesuatu terjadi | Saat tombol spasi ditekan |
| Variable | Kotak penyimpanan | Menyimpan skor |

## 2.4 Jangan mulai dari blok. Mulai dari tujuan.

Contoh tujuan: “Aku ingin kucing bergerak ke kanan ketika tombol panah kanan ditekan.”

Terjemahkan dulu:

- Kapan? Saat tombol panah kanan ditekan.
- Siapa? Sprite kucing.
- Melakukan apa? Bergerak ke kanan.
- Seberapa jauh? Misalnya 10 langkah.

Baru pilih blok:

```text
when [right arrow] key pressed
    change x by (10)
```

Selesai. Kamu baru saja membuat program kecil.

---

# 3. Mengenal layar Scratch

Tampilan Scratch 3.0 bisa sedikit berbeda tergantung ukuran layar, bahasa, dan pembaruan. Namun bagian utamanya sama.

## 3.1 Bagian-bagian editor

| Bagian | Fungsi | Bayangkan seperti... |
|---|---|---|
| **Stage / Panggung** | Tempat sprite tampil dan program terlihat | Panggung teater |
| **Sprite List** | Daftar karakter dan objek | Daftar pemain |
| **Block Palette** | Tempat mengambil blok | Kotak LEGO |
| **Code Area** | Tempat menyusun blok | Meja merakit |
| **Code tab** | Tempat membuat program | Ruang kerja coding |
| **Costumes tab** | Mengedit tampilan sprite | Lemari pakaian karakter |
| **Sounds tab** | Mengelola suara | Studio audio |
| **Backdrop** | Latar belakang Stage | Dekorasi panggung |
| **Green Flag** | Memulai skrip yang menunggu bendera hijau | Tombol mulai |
| **Stop button** | Menghentikan project yang sedang berjalan | Tombol berhenti |

### Cara kerja sederhana

1. Pilih sprite di Sprite List.
2. Buka tab **Code**.
3. Ambil blok dari Block Palette.
4. Seret blok ke Code Area.
5. Sambungkan blok.
6. Jalankan dengan bendera hijau atau event yang sesuai.

**Penting:** kode yang terlihat di Code Area adalah kode untuk sprite atau Stage yang sedang dipilih. Kalau kamu memilih sprite lain, kamu akan melihat kode milik sprite itu.

## 3.2 Cara memilih dan menghapus sprite

- Klik sprite di Sprite List untuk memilihnya.
- Gunakan tombol tambah sprite untuk memilih sprite dari pustaka, menggambar sendiri, mengunggah gambar, atau pilihan lain yang tersedia.
- Untuk menghapus sprite, gunakan kontrol hapus pada sprite atau menu yang tersedia di editor.
- Untuk mengganti nama, pilih sprite lalu ubah nama di panel informasinya.

**Jangan tertukar:** menghapus sprite tidak sama dengan menghapus satu blok kode. Pastikan objek yang dipilih benar sebelum menghapus.

## 3.3 Mengubah ukuran dan posisi sprite

Di panel informasi sprite, kamu dapat melihat atau mengubah hal seperti:

- Nama sprite.
- Posisi X.
- Posisi Y.
- Ukuran.
- Arah.
- Gaya rotasi.

Nilai posisi juga bisa diubah melalui blok Motion.

## 3.4 Mengubah bahasa editor

Scratch menyediakan pilihan bahasa di menu bahasa. Nama blok akan berubah mengikuti bahasa yang dipilih. Dalam materi ini, nama blok ditulis dalam bahasa Inggris agar mudah dicocokkan dengan banyak tutorial.

---

# 4. Sprite, costume, backdrop, dan sound

Empat istilah ini sering tertukar. Kita pisahkan.

## 4.1 Sprite = tokoh atau benda yang bisa diberi program

Contoh:

- Kucing.
- Bola.
- Apel.
- Mobil.
- Tombol mulai.
- Musuh dalam game.

Satu proyek dapat memiliki banyak sprite. Setiap sprite bisa punya kode, kostum, dan suara sendiri.

## 4.2 Costume = pakaian atau gambar alternatif sprite

Satu sprite dapat memiliki beberapa costume.

Contoh sprite kucing:

- Costume 1: kaki kiri di depan.
- Costume 2: kaki kanan di depan.

Jika program berganti costume berulang kali, kucing terlihat berjalan.

**Sprite adalah tokohnya. Costume adalah tampilan tokoh tersebut.**

## 4.3 Backdrop = latar belakang Stage

Contoh:

- Hutan.
- Kota.
- Kamar.
- Laut.
- Layar kemenangan.

Backdrop dimiliki oleh Stage, bukan sprite biasa. Stage juga dapat memiliki kode dan suara, tetapi tidak memiliki blok Motion seperti sprite.

## 4.4 Sound = suara

Suara dapat berupa:

- Efek klik.
- Suara langkah.
- Musik latar.
- Suara karakter.
- Bunyi saat menang atau kalah.

Suara bisa ditambahkan dari pustaka, diunggah, atau direkam melalui fitur yang tersedia.

## 4.5 Contoh hubungan keempatnya

Bayangkan game menangkap apel:

- **Stage:** gambar taman.
- **Sprite 1:** keranjang.
- **Sprite 2:** apel.
- **Costume:** gambar apel berbeda jika ingin efek tertentu.
- **Sound:** bunyi “pop” saat apel tertangkap.

---

# 5. Bentuk blok dan cara menyambungkannya

Tidak semua blok punya bentuk yang sama. Bentuknya memberi petunjuk tentang cara menggunakannya.

## 5.1 Hat block — blok topi

Bentuknya memiliki bagian atas melengkung dan biasanya berada di awal skrip.

Contoh:
- `when green flag clicked`
- `when [space] key pressed`
- `when this sprite clicked`

Fungsinya: memberi tahu **kapan skrip dimulai**.

Biasanya tidak disambungkan di bawah blok lain.

## 5.2 Stack block — blok perintah

Bentuknya seperti potongan puzzle yang bisa disambung atas-bawah.

Contoh:
- `move (10) steps`
- `say [Hello!]`
- `wait (1) seconds`

Fungsinya: melakukan tindakan.

## 5.3 C block — blok berbentuk huruf C

Bagian tengahnya kosong untuk menaruh blok lain.

Contoh:
- `repeat (10)`
- `forever`
- `if <> then`
- `if <> then else`
- `repeat until <>`

Fungsinya: membungkus perintah yang perlu diulang atau dijalankan berdasarkan kondisi.

## 5.4 Cap block — blok penutup

Bentuknya rata di bagian bawah. Contohnya:

- `stop [all]`
- `stop [this script]`

Fungsinya: menghentikan skrip atau program sesuai pilihan.

## 5.5 Reporter block — blok pelapor nilai

Bentuknya oval atau membulat.

Contoh:
- `x position`
- `answer`
- `timer`
- `length of [list]`

Fungsinya: memberikan nilai, misalnya angka, teks, atau informasi.

Reporter biasanya dimasukkan ke lubang input blok lain.

Contoh:

```text
say (x position)
```

Artinya: tampilkan angka posisi X sprite.

## 5.6 Boolean block — blok benar atau salah

Bentuknya seperti wajik/hexagon.

Contoh:
- `<touching [mouse-pointer]?>`
- `<(score) > (10)>`
- `<key [space] pressed?>`

Hasilnya hanya dua kemungkinan:

- `true` = benar.
- `false` = salah.

Boolean sering dimasukkan ke lubang kondisi pada `if`, `repeat until`, atau `wait until`.

## 5.7 Kenapa bentuknya penting?

Kalau blok tidak bisa masuk ke lubang tertentu, jangan dipaksa. Bisa jadi jenis datanya berbeda.

Contoh:
- Lubang kondisi meminta benar/salah.
- Reporter angka memberi angka.
- Reporter teks memberi tulisan.

Pahami bentuk blok seperti memahami bentuk colokan: bentuk yang cocok biasanya menunjukkan hubungan yang benar.

---

# 6. Sembilan konsep dasar Scratch

Ini adalah inti belajar Scratch. Pelajari satu kategori, coba, lalu lanjut. Jangan berusaha menghafal semuanya dalam satu hari.

## 6.1 Motion — menggerakkan sprite

**Warna:** biru.  
**Pertanyaan:** “Bagaimana cara membuat tokoh bergerak?”

Motion mengatur posisi, arah, dan gerakan sprite.

Bayangkan sprite adalah orang di atas panggung:

- `move` = melangkah.
- `turn` = berputar.
- `go to` = pindah tempat secara langsung.
- `glide` = meluncur.
- `x` = kiri-kanan.
- `y` = bawah-atas.

### Mengenal koordinat X dan Y

Stage Scratch memiliki titik tengah:

- X = 0 berarti tengah secara horizontal.
- Y = 0 berarti tengah secara vertikal.
- X positif = ke kanan.
- X negatif = ke kiri.
- Y positif = ke atas.
- Y negatif = ke bawah.

Ukuran Stage standar kira-kira dari X -240 sampai 240 dan Y -180 sampai 180.

```text
go to x: (0) y: (0)
```

Artinya: pindah ke tengah panggung.

```text
change x by (10)
```

Artinya: geser 10 langkah ke kanan.

```text
change y by (10)
```

Artinya: geser 10 langkah ke atas.

### Percobaan Motion

1. Pilih sprite kucing.
2. Susun `when green flag clicked`.
3. Sambungkan `move (50) steps`.
4. Klik bendera hijau.
5. Amati gerakannya.

Lalu coba angka negatif. Apa yang berubah?

### Bedanya `change x` dan `set x`

- `change x by (10)` = posisi sekarang ditambah 10.
- `set x to (10)` = posisi X langsung menjadi 10.

Contoh sehari-hari:
- Change = “maju 10 langkah lagi.”
- Set = “berdiri tepat di tanda nomor 10.”

### Bedanya `go to` dan `glide`

- `go to` = langsung pindah, seperti teleport.
- `glide` = pindah perlahan selama waktu tertentu.

### Kesalahan umum Motion

- Mengira angka X positif berarti ke kiri. Padahal ke kanan.
- Mengira `set x to 10` sama dengan `change x by 10`.
- Sprite berputar terbalik karena rotation style tidak sesuai.
- Sprite terus bergerak karena blok gerak diletakkan di dalam `forever`.

**Pola ingatan:** Motion = gerak, tempat, dan arah.

---

## 6.2 Looks — mengatur penampilan

**Warna:** ungu.  
**Pertanyaan:** “Bagaimana cara membuat tokoh terlihat berbeda atau berbicara?”

Looks mengatur tampilan sprite dan Stage.

Contoh:
- Berbicara.
- Berpikir.
- Berganti costume.
- Membesar atau mengecil.
- Muncul atau menghilang.
- Mengubah efek visual.
- Mengatur sprite berada di depan atau belakang.

### Contoh percobaan

```text
when green flag clicked
say [Halo! Aku sedang belajar Scratch.] for (2) seconds
```

Sprite menampilkan balon percakapan selama dua detik.

### Animasi berjalan sederhana

```text
when green flag clicked
forever
    next costume
    wait (0.2) seconds
```

Jika sprite punya dua costume gerakan, pergantian costume membuat ilusi berjalan.

### Bedanya `say` dan `say for seconds`

- `say [Halo!]` = tulisan tetap terlihat sampai diganti atau dikosongkan.
- `say [Halo!] for (2) seconds` = tulisan hilang otomatis setelah dua detik.

### Bedanya `change size` dan `set size`

- `change size by (10)` = ukuran sekarang ditambah 10.
- `set size to (100)%` = ukuran dibuat tepat 100%.

### Kesalahan umum Looks

- Menggunakan `hide`, lalu lupa `show`, sehingga sprite tidak terlihat.
- Mengira mengganti costume sama dengan mengganti sprite.
- Menumpuk efek visual tanpa membersihkannya.
- Mengira backdrop adalah costume. Backdrop milik Stage.

**Pola ingatan:** Looks = apa yang dilihat pemain.

---

## 6.3 Sound — mengatur suara

**Warna:** merah muda / magenta.  
**Pertanyaan:** “Bagaimana cara membuat project mengeluarkan suara?”

Sound digunakan untuk memutar suara dan mengatur efek audio.

### Dua blok yang sering tertukar

`start sound [pop]`
- Memulai suara.
- Program langsung lanjut ke blok berikutnya.
- Cocok untuk efek singkat yang tidak perlu ditunggu.

`play sound [pop] until done`
- Memutar suara.
- Skrip menunggu sampai suara selesai.
- Cocok jika aksi berikutnya harus menunggu suara.

Contoh:

```text
when this sprite clicked
start sound [pop]
say [Kamu mengeklik aku!]
```

### Mengatur volume

- `set volume to (100)%` = atur volume ke nilai tertentu.
- `change volume by (-10)` = kurangi volume dari nilai sekarang.
- `volume` = membaca nilai volume saat ini.

### Efek suara

Scratch menyediakan efek seperti pitch dan pan kiri/kanan. Pilihan efek dapat berbeda menurut target dan versi.

- Pitch mengubah tinggi-rendah suara.
- Pan mengatur keseimbangan suara kiri dan kanan.

### Kesalahan umum Sound

- Suara tidak terdengar karena belum ditambahkan ke sprite atau Stage yang dipilih.
- Menggunakan `play sound until done` untuk suara panjang sehingga skrip terasa tertahan.
- Memulai suara berkali-kali dalam `forever`, sehingga suara bertumpuk.
- Volume dibuat 0 lalu lupa dikembalikan.

**Pola ingatan:** Sound = apa yang didengar pemain.

---

## 6.4 Events — pemicu kejadian

**Warna:** kuning.  
**Pertanyaan:** “Kapan program harus mulai melakukan sesuatu?”

Events adalah pemicu. Ibarat bel sekolah: ketika bel berbunyi, orang mulai melakukan sesuatu.

Contoh pemicu:
- Bendera hijau diklik.
- Tombol keyboard ditekan.
- Sprite diklik.
- Stage diklik.
- Backdrop berubah.
- Pesan diterima.

### Contoh: bergerak saat tombol ditekan

```text
when [right arrow] key pressed
change x by (10)
```

### Contoh: mulai saat sprite diklik

```text
when this sprite clicked
say [Hai!] for (2) seconds
```

### Broadcast — mengirim pesan ke sprite lain

Broadcast seperti pengumuman melalui pengeras suara.

Sprite A:

```text
when green flag clicked
broadcast [mulai permainan]
```

Sprite B:

```text
when I receive [mulai permainan]
show
```

Sprite A mengirim pesan. Sprite B mendengarnya lalu menjalankan skripnya.

Ada juga `broadcast [message] and wait`, yang menunggu skrip penerima menyelesaikan responsnya sebelum lanjut.

### Kesalahan umum Events

- Tidak ada blok pemicu di atas skrip.
- Mengira `broadcast` otomatis menjalankan semua kode. Hanya skrip yang memiliki pemicu `when I receive` yang merespons pesan itu.
- Nama pesan tidak sesuai dengan yang dipilih pada penerima.
- Membuat dua skrip yang sama-sama memulai aksi sehingga gerakan bertumpuk.

**Pola ingatan:** Events = kapan sesuatu dimulai.

---

## 6.5 Control — mengatur alur program

**Warna:** kuning-oranye.  
**Pertanyaan:** “Apakah perintah perlu diulang, menunggu, atau memilih kondisi?”

Control adalah pengatur alur. Kategori ini sangat penting karena membuat program terasa pintar.

### A. `wait (1) seconds`

Tunggu satu detik sebelum lanjut.

```text
say [Halo]
wait (1) seconds
say [Apa kabar?]
```

### B. `repeat (10)`

Ulangi isi blok sebanyak jumlah tertentu.

```text
repeat (5)
    move (10) steps
```

Sprite bergerak 10 langkah sebanyak lima kali.

### C. `forever`

Ulangi terus selama skrip berjalan.

```text
forever
    move (5) steps
```

Hati-hati: jika tidak ada kondisi berhenti, gerakan terus berlangsung sampai skrip dihentikan atau program dihentikan.

### D. `if <> then`

Jika kondisi benar, jalankan isi blok. Jika salah, lewati.

```text
if <touching [edge]?> then
    say [Aku menyentuh pinggir!]
```

### E. `if <> then else`

Jika kondisi benar, jalankan bagian pertama. Jika salah, jalankan bagian `else`.

```text
if <(score) > (5)> then
    say [Hebat!]
else
    say [Ayo coba lagi!]
```

### F. `wait until <>`

Diam dan tunggu sampai kondisi benar.

```text
wait until <key [space] pressed?>
say [Spasi ditekan!]
```

### G. `repeat until <>`

Ulangi sampai kondisi benar.

```text
repeat until <touching [edge]?>
    move (5) steps
```

### H. `stop`

Menghentikan skrip atau program sesuai pilihan pada menu blok.

Pilihan yang umum:
- `all`
- `this script`
- `other scripts in sprite`

### I. `create clone` dan blok clone

Clone adalah salinan sementara dari sprite. Bayangkan satu karakter membuat banyak salinan dirinya.

Blok yang berkaitan:
- `create clone of [myself]`
- `when I start as a clone`
- `delete this clone`

Contoh ide: membuat banyak bintang jatuh tanpa harus membuat sprite bintang satu per satu.

### J. `when I start as a clone`

Skrip ini berjalan ketika sebuah clone mulai dibuat.

### Kesalahan umum Control

- Menggunakan `forever` padahal hanya perlu mengulang lima kali.
- Lupa memberi jeda pada loop yang terus berjalan.
- Kondisi `repeat until` tidak pernah menjadi benar, sehingga loop terus berlangsung.
- Menaruh blok di luar area C block, sehingga tidak ikut diulang.
- Menaruh `stop all` terlalu awal, sehingga semua aksi berhenti.

**Pola ingatan:** Control = berapa kali, kapan menunggu, dan kapan memilih.

---

## 6.6 Sensing — mendeteksi keadaan

**Warna:** biru muda / cyan.  
**Pertanyaan:** “Bagaimana sprite tahu apa yang sedang terjadi?”

Sensing adalah indra sprite. Sprite dapat memeriksa:
- Apakah menyentuh objek?
- Apakah tombol ditekan?
- Di mana posisi mouse?
- Berapa jarak ke sprite lain?
- Apa jawaban pemain?
- Berapa lama timer berjalan?

### Contoh: mendeteksi sentuhan

```text
forever
    if <touching [Apple]?> then
        say [Dapat apel!]
```

Sprite memeriksa terus apakah sedang menyentuh Apple.

### Contoh: bertanya kepada pemain

```text
ask [Siapa namamu?] and wait
say (answer)
```

Scratch menampilkan pertanyaan dan menunggu jawaban. Jawaban disimpan sementara di reporter `answer`.

### Contoh: tombol ditekan

```text
if <key [space] pressed?> then
    change y by (10)
```

### Contoh: mouse

Reporter seperti `mouse x` dan `mouse y` memberi tahu posisi mouse. Blok `mouse down?` memeriksa apakah tombol mouse sedang ditekan.

### Kesalahan umum Sensing

- Menggunakan `touching` tanpa mengulang pemeriksaan, padahal ingin mendeteksi sentuhan kapan pun terjadi.
- Memilih nama sprite yang salah pada dropdown.
- Mengira `ask and wait` otomatis membuat jawaban tampil. Untuk menampilkan jawaban, gunakan reporter `answer`.
- Menguji tombol keyboard saat Stage tidak aktif atau fokus input sedang berada di tempat lain.

**Pola ingatan:** Sensing = apa yang diketahui atau dirasakan program.

---

## 6.7 Operators — mengolah angka, teks, dan kondisi

**Warna:** hijau.  
**Pertanyaan:** “Bagaimana cara menghitung, membandingkan, atau menggabungkan informasi?”

Operators adalah alat berpikir dan berhitung.

### A. Matematika

- `+` tambah.
- `-` kurang.
- `*` kali.
- `/` bagi.
- `pick random (1) to (10)` memilih angka acak.
- `mod` mencari sisa pembagian.
- `round` membulatkan angka.
- `([abs] of (number))` menghitung nilai fungsi matematika yang dipilih.

Contoh:

```text
say ((5) + (3))
```

Hasilnya 8.

### B. Perbandingan

- `<` lebih kecil.
- `=` sama dengan.
- `>` lebih besar.

Contoh:

```text
<(score) > (10)>
```

Hasilnya benar jika score lebih dari 10.

### C. Logika

- `and` = dua kondisi harus benar.
- `or` = minimal satu kondisi benar.
- `not` = membalik benar menjadi salah, atau sebaliknya.

Contoh:

```text
if <<(score) > (5)> and <(lives) > (0)>> then
    say [Kamu masih bermain!]
```

Artinya skor harus lebih dari 5 DAN nyawa harus lebih dari 0.

### D. Teks

- `join [Halo ] [Dunia]` menggabungkan teks.
- `letter (1) of [Scratch]` mengambil huruf pada posisi tertentu.
- `length of [Scratch]` menghitung jumlah karakter.
- `([ ] contains [ ]?)` memeriksa apakah teks memuat bagian tertentu.

Contoh:

```text
say (join [Halo, ] (answer))
```

### E. Operator lain

- `not` membalik kondisi.
- `pick random` membuat nilai acak.
- `round` membulatkan.
- `mod` berguna untuk pola berulang, misalnya memeriksa angka genap/ganjil.
- Blok fungsi matematika menyediakan pilihan seperti akar, absolut, logaritma, dan trigonometri.

### Kesalahan umum Operators

- Menggunakan `=` ketika maksudnya “lebih besar dari”.
- Mengira `and` sama dengan `or`.
- Membandingkan angka dengan teks yang tidak sesuai.
- Salah menempatkan blok Boolean ke input angka.
- Lupa bahwa `pick random` bisa menghasilkan angka berbeda setiap kali dipanggil.

**Pola ingatan:** Operators = hitung, bandingkan, gabungkan, dan putuskan.

---

## 6.8 Variables — menyimpan informasi

**Warna:** oranye.  
**Pertanyaan:** “Bagaimana program mengingat sesuatu?”

Variable adalah kotak penyimpanan yang punya nama.

Bayangkan ada kotak bernama `score`. Di dalamnya tersimpan angka 0. Ketika pemain mendapat poin, isi kotak berubah menjadi 1, 2, 3, dan seterusnya.

### Membuat variable

1. Pilih kategori Variables.
2. Klik **Make a Variable**.
3. Beri nama, misalnya `score`.
4. Pilih apakah variable berlaku untuk semua sprite atau hanya sprite ini.
5. Klik OK.

### Blok variable utama

- `set [score] to (0)` = isi score dengan 0.
- `change [score] by (1)` = tambahkan score sebesar 1.
- `show variable [score]` = tampilkan monitor variable.
- `hide variable [score]` = sembunyikan monitor variable.

### Kapan pakai `set` dan `change`?

Misalnya skor dimulai dari nol:

```text
when green flag clicked
set [score] to (0)
```

Saat apel tertangkap:

```text
change [score] by (1)
```

**Pola yang sangat penting:**
- `set` = tentukan isi dari awal.
- `change` = ubah isi yang sudah ada.

### Variable untuk semua sprite atau satu sprite?

- **For all sprites:** semua sprite dapat mengakses variable yang sama.
- **For this sprite only:** setiap sprite punya nilai sendiri.

Contoh:
- `score` biasanya berlaku untuk semua sprite.
- `kecepatanMusuh` bisa saja hanya untuk sprite musuh.

### List — daftar isi

Di kategori Variables juga terdapat fitur List. List seperti buku catatan yang punya banyak baris.

Contoh list `DaftarNama`:
1. Ani
2. Budi
3. Cici

Blok list yang umum:
- `add [item] to [list]`
- `delete (1) of [list]`
- `insert [item] at (1) of [list]`
- `replace item (1) of [list] with [item]`
- `item (1) of [list]`
- `item # of [item] in [list]`
- `length of [list]`
- `[list] contains [item]?`
- `show list [list]`
- `hide list [list]`

**Variable vs List:**
- Variable = satu kotak untuk satu nilai.
- List = satu daftar yang dapat menyimpan banyak nilai.

### Kesalahan umum Variables

- Lupa mengatur skor kembali ke 0 saat game dimulai.
- Menggunakan `change` untuk reset, padahal lebih jelas memakai `set`.
- Membuat variable hanya untuk satu sprite padahal sprite lain perlu mengaksesnya.
- Membuat variable untuk semua sprite padahal seharusnya tiap clone punya nilai sendiri.
- Mengira menghapus monitor dari Stage berarti variable terhapus. Menyembunyikan monitor berbeda dari menghapus variable.

**Pola ingatan:** Variables = ingatan program.

---

## 6.9 My Blocks — membuat blok sendiri

**Warna:** ungu.  
**Pertanyaan:** “Bagaimana kalau ada rangkaian perintah yang ingin kupakai berkali-kali?”

My Blocks memungkinkan kamu membuat blok khusus sesuai kebutuhan.

Bayangkan kamu sering menyuruh karakter melakukan gerakan “menari”. Daripada menyusun 10 perintah yang sama berkali-kali, kamu bisa membuat satu blok bernama `menari`.

### Cara membuat My Block

1. Pilih kategori **My Blocks**.
2. Klik **Make a Block**.
3. Beri nama, misalnya `menari`.
4. Tambahkan input jika memang diperlukan.
5. Setelah definisi blok dibuat, letakkan perintah-perintah di bawah blok definisinya.
6. Gunakan blok `menari` di skrip lain.

### Contoh sederhana

Definisi:

```text
define menari
repeat (4)
    turn right (90) degrees
    move (20) steps
```

Pemakaian:

```text
when green flag clicked
menari
```

Saat `menari` dipanggil, semua instruksi di definisinya dijalankan.

### My Blocks dengan input

Kamu dapat membuat blok yang menerima nilai, misalnya `jalan (berapa langkah)`.

Definisi:

```text
define jalan (jumlah)
move (jumlah) steps
```

Pemakaian:

```text
jalan (20)
jalan (50)
```

Satu blok dapat dipakai dengan nilai berbeda.

### Kapan My Blocks berguna?

- Ada rangkaian perintah yang sering dipakai.
- Kode terlalu panjang dan ingin dirapikan.
- Ingin memberi nama pada satu aksi.
- Ingin membuat program lebih mudah dibaca.

**Pola ingatan:** My Blocks = membuat perintah sendiri agar tidak mengulang susunan yang sama.

---

# 7. Daftar blok inti berdasarkan kategori

Bagian ini adalah referensi ringkas. Nama blok dapat sedikit berbeda karena bahasa editor atau perubahan versi. Beberapa blok hanya muncul untuk target tertentu, misalnya Stage atau sprite.

> Scratch memiliki blok inti dalam beberapa kategori, ditambah blok dari Extensions. Daftar ini merangkum keluarga blok standar yang umum di Scratch 3.0. Ini bukan daftar setiap variasi dropdown, setiap ekstensi, atau blok internal yang tidak tampil di editor biasa.

## 7.1 Motion

| Blok | Makna sederhana |
|---|---|
| `move (10) steps` | Bergerak maju sesuai arah sprite |
| `turn right (15) degrees` | Putar ke kanan |
| `turn left (15) degrees` | Putar ke kiri |
| `go to [random position]` | Pindah langsung ke lokasi pilihan |
| `go to x: (0) y: (0)` | Pindah ke koordinat tertentu |
| `glide (1) secs to [random position]` | Meluncur ke lokasi pilihan |
| `glide (1) secs to x: (0) y: (0)` | Meluncur ke koordinat tertentu |
| `point in direction (90)` | Menghadap ke arah tertentu |
| `point towards [mouse-pointer]` | Menghadap ke target |
| `change x by (10)` | Geser X relatif |
| `set x to (0)` | Atur X secara langsung |
| `change y by (10)` | Geser Y relatif |
| `set y to (0)` | Atur Y secara langsung |
| `if on edge, bounce` | Memantul saat menyentuh pinggir |
| `set rotation style [left-right]` | Atur cara sprite berputar |
| `x position` | Membaca posisi X |
| `y position` | Membaca posisi Y |
| `direction` | Membaca arah sprite |

## 7.2 Looks

| Blok | Makna sederhana |
|---|---|
| `say [Hello!] for (2) seconds` | Bicara sementara |
| `say [Hello!]` | Bicara sampai diganti/dikosongkan |
| `think [Hmm...] for (2) seconds` | Menampilkan pikiran sementara |
| `think [Hmm...]` | Menampilkan pikiran |
| `switch costume to [costume2]` | Pilih costume tertentu |
| `next costume` | Ke costume berikutnya |
| `switch backdrop to [backdrop2]` | Ganti backdrop |
| `next backdrop` | Ke backdrop berikutnya |
| `change size by (10)` | Tambah/kurangi ukuran |
| `set size to (100)%` | Tetapkan ukuran |
| `change [color] effect by (25)` | Ubah efek visual relatif |
| `set [color] effect to (0)` | Tetapkan efek visual |
| `clear graphic effects` | Bersihkan efek visual |
| `show` | Tampilkan sprite |
| `hide` | Sembunyikan sprite |
| `go to [front] layer` | Pindah ke depan/belakang |
| `go forward (1) layers` | Geser urutan layer |
| `costume [number]` | Baca nama/nomor costume |
| `backdrop [number]` | Baca nama/nomor backdrop |
| `size` | Baca ukuran sprite |

## 7.3 Sound

| Blok | Makna sederhana |
|---|---|
| `play sound [pop] until done` | Putar suara dan tunggu selesai |
| `start sound [pop]` | Mulai suara lalu lanjut |
| `stop all sounds` | Hentikan semua suara |
| `change [pitch] effect by (10)` | Ubah efek audio relatif |
| `set [pitch] effect to (0)` | Tetapkan efek audio |
| `clear sound effects` | Bersihkan efek audio |
| `change volume by (-10)` | Ubah volume relatif |
| `set volume to (100)%` | Tetapkan volume |
| `volume` | Baca volume |

## 7.4 Events

| Blok | Makna sederhana |
|---|---|
| `when green flag clicked` | Mulai saat bendera hijau diklik |
| `when [space] key pressed` | Mulai saat tombol dipencet |
| `when this sprite clicked` | Mulai saat sprite diklik |
| `when stage clicked` | Mulai saat Stage diklik |
| `when backdrop switches to [backdrop2]` | Mulai saat backdrop tertentu aktif |
| `when [loudness] > (10)` | Mulai saat nilai sensor melewati batas |
| `when I receive [message1]` | Mulai saat pesan diterima |
| `broadcast [message1]` | Kirim pesan |
| `broadcast [message1] and wait` | Kirim pesan lalu tunggu respons skrip penerima |

## 7.5 Control

| Blok | Makna sederhana |
|---|---|
| `wait (1) seconds` | Tunggu |
| `repeat (10)` | Ulangi beberapa kali |
| `forever` | Ulangi terus |
| `if <> then` | Jika benar, lakukan |
| `if <> then else` | Jika benar lakukan A, jika salah lakukan B |
| `wait until <>` | Tunggu sampai kondisi benar |
| `repeat until <>` | Ulangi sampai kondisi benar |
| `stop [all]` | Hentikan sesuai pilihan |
| `when I start as a clone` | Mulai saat menjadi clone |
| `create clone of [myself]` | Buat clone |
| `delete this clone` | Hapus clone ini |

## 7.6 Sensing

| Blok | Makna sederhana |
|---|---|
| `touching [mouse-pointer]?` | Apakah menyentuh target? |
| `touching color [color]?` | Apakah menyentuh warna? |
| `color [color] is touching [color]?` | Apakah dua warna bersentuhan? |
| `distance to [mouse-pointer]` | Jarak ke target |
| `ask [question] and wait` | Tanya pemain dan tunggu |
| `answer` | Jawaban pemain |
| `key [space] pressed?` | Apakah tombol ditekan? |
| `mouse down?` | Apakah mouse ditekan? |
| `mouse x` | Posisi X mouse |
| `mouse y` | Posisi Y mouse |
| `set drag mode [draggable]` | Atur apakah sprite dapat diseret |
| `loudness` | Nilai keras suara yang terdeteksi |
| `timer` | Waktu sejak timer berjalan/reset |
| `reset timer` | Mulai hitung timer dari nol |
| `([attribute] of [Sprite])` | Baca properti target tertentu |
| `current [year]` | Baca bagian tanggal/waktu saat ini |
| `days since 2000` | Hitung hari sejak tanggal acuan Scratch |
| `username` | Nama pengguna Scratch jika tersedia |

## 7.7 Operators

| Blok | Makna sederhana |
|---|---|
| `( ) + ( )` | Penjumlahan |
| `( ) - ( )` | Pengurangan |
| `( ) * ( )` | Perkalian |
| `( ) / ( )` | Pembagian |
| `pick random (1) to (10)` | Pilih angka acak |
| `< ( ) < ( ) >` | Lebih kecil dari |
| `< ( ) = ( ) >` | Sama dengan |
| `< ( ) > ( ) >` | Lebih besar dari |
| `<condition> and <condition>` | Keduanya harus benar |
| `<condition> or <condition>` | Salah satu benar |
| `not <condition>` | Kebalikan kondisi |
| `join [hello] [world]` | Gabungkan teks |
| `letter (1) of [word]` | Ambil huruf tertentu |
| `length of [word]` | Hitung panjang teks |
| `[word] contains [text]?` | Cek apakah teks terkandung |
| `( ) mod ( )` | Sisa pembagian |
| `round ( )` | Bulatkan angka |
| `[abs] of ( )` | Hitung fungsi matematika terpilih |

## 7.8 Variables dan Lists

Variable:
- `Make a Variable`
- `set [variable] to (0)`
- `change [variable] by (1)`
- `show variable [variable]`
- `hide variable [variable]`

List:
- `Make a List`
- `add [thing] to [list]`
- `delete (1) of [list]`
- `insert [thing] at (1) of [list]`
- `replace item (1) of [list] with [thing]`
- `item (1) of [list]`
- `item # of [thing] in [list]`
- `length of [list]`
- `[list] contains [thing]?`
- `show list [list]`
- `hide list [list]`

## 7.9 My Blocks

My Blocks tidak memiliki daftar perintah tetap seperti Motion. Kamu membuat blok sesuai kebutuhanmu sendiri melalui **Make a Block**. Setelah dibuat, blok definisi dan blok pemanggilnya akan tersedia.

---

# 8. Extensions: fitur tambahan

Extensions adalah tambahan kemampuan yang dapat dipasang melalui tombol **Add Extension**. Extension menambahkan kategori blok baru. Ketersediaan dapat berbeda antara editor, perangkat, dan versi.

Contoh extension yang umum:

| Extension | Kegunaan sederhana |
|---|---|
| Pen | Menggambar garis saat sprite bergerak |
| Music | Membuat nada dan alat musik sederhana |
| Text to Speech | Mengubah teks menjadi suara |
| Translate | Menerjemahkan teks dengan layanan yang tersedia |
| Video Sensing | Merespons gerakan yang tertangkap kamera |
| Makey Makey | Menghubungkan input dari perangkat Makey Makey |
| micro:bit | Berkomunikasi dengan perangkat micro:bit |
| LEGO Education | Mengendalikan perangkat LEGO yang didukung |

**Catatan:** beberapa extension membutuhkan perangkat, izin browser, koneksi internet, atau aplikasi pendukung. Jangan heran jika extension tertentu tidak bekerja di semua perangkat.

## 8.1 Extension Pen

Pen membuat sprite dapat menggambar di Stage.

Konsep umum:
- Clear = bersihkan gambar.
- Stamp = cap gambar sprite.
- Pen down = mulai menggambar saat bergerak.
- Pen up = berhenti menggambar.
- Set/change pen color = atur warna.
- Set/change pen size = atur ketebalan.

Contoh ide: membuat pola kotak atau spiral.

## 8.2 Extension Music

Music menyediakan blok untuk memainkan nada dan instrumen sederhana. Cocok untuk proyek musik interaktif.

## 8.3 Extension Text to Speech

Text to Speech dapat membacakan teks dengan suara sintetis. Pilihan bahasa dan suara bergantung pada layanan yang tersedia.

## 8.4 Extension Video Sensing

Video Sensing memungkinkan proyek bereaksi terhadap gerakan yang terlihat kamera. Gunakan izin kamera secara sadar dan ikuti aturan privasi perangkat.

---

# 9. Pola berpikir yang sering dipakai

Bagian ini penting. Programmer berpengalaman sering menggunakan pola yang sama berulang kali.

## 9.1 Pola memulai project: RESET → START

Setiap kali game dimulai, kembalikan keadaan ke awal.

Contoh:

```text
when green flag clicked
go to x: (0) y: (0)
set size to (100)%
show
set [score] to (0)
```

Mengapa? Karena nilai dan posisi dari percobaan sebelumnya bisa tertinggal.

## 9.2 Pola kontrol pemain: EVENT → ACTION

```text
when [right arrow] key pressed
change x by (10)
```

Tombol ditekan → karakter bergerak.

## 9.3 Pola game: CHECK → REACT

```text
forever
    if <touching [Apple]?> then
        change [score] by (1)
        play sound [pop]
```

Periksa kondisi → jika benar, lakukan respons.

Catatan: contoh ini perlu mekanisme agar satu sentuhan tidak menambah skor berkali-kali. Misalnya apel dipindah setelah tertangkap, atau gunakan pengaturan status.

## 9.4 Pola animasi: CHANGE → WAIT → REPEAT

```text
forever
    next costume
    wait (0.2) seconds
```

Ganti gambar → tunggu sebentar → ulangi.

## 9.5 Pola menang dan kalah: CONDITION → RESULT

```text
if <(score) >= (10)> then
    say [Kamu menang!]
else
    say [Kumpulkan 10 poin dulu.]
```

## 9.6 Pola komunikasi sprite: BROADCAST → RECEIVE

```text
broadcast [game over]
```

Lalu sprite lain:

```text
when I receive [game over]
hide
```

## 9.7 Pola membuat benda jatuh

Ide umumnya:
1. Atur posisi awal benda di atas.
2. Gerakkan Y ke bawah secara berulang.
3. Periksa apakah menyentuh pemain atau dasar.
4. Jika tertangkap, tambah skor.
5. Jika lolos, lakukan respons yang sesuai.
6. Kembalikan benda ke atas.

## 9.8 Pola “kalau ini DAN itu”

Gunakan `and` jika semua syarat wajib terpenuhi.

Contoh: pemain menang jika skor minimal 10 DAN waktu belum habis.

## 9.9 Pola “kalau ini ATAU itu”

Gunakan `or` jika salah satu kondisi sudah cukup.

Contoh: pintu terbuka jika pemain punya kunci ATAU sudah menyelesaikan teka-teki.

---

# 10. Kesalahan pemula dan cara memperbaikinya

| Kesalahan | Kenapa terjadi | Cara memperbaiki |
|---|---|---|
| Sprite tidak bergerak | Tidak ada event pemicu atau skrip belum dijalankan | Periksa blok paling atas dan jalankan event yang benar |
| Sprite bergerak terus | Gerakan ada di dalam `forever` | Tambahkan kondisi berhenti atau gunakan `repeat` |
| Sprite hilang | Ada blok `hide` | Tambahkan `show` pada waktu yang tepat |
| Skor tidak kembali nol | Tidak ada reset di awal | Tambahkan `set [score] to (0)` |
| Skor bertambah terlalu cepat | Kondisi sentuhan diperiksa terus | Pindahkan objek, beri jeda, atau buat status tertangkap |
| Suara bertumpuk | Suara dimulai berkali-kali | Gunakan kontrol agar suara tidak dipicu terus |
| Sprite tidak menyentuh objek menurut program | Target dropdown salah atau bentuk gambar tidak sesuai dugaan | Periksa target dan uji dengan blok sensing |
| Tombol tidak berfungsi | Skrip event salah atau fokus keyboard tidak di Stage | Klik Stage lalu coba lagi |
| `if` tidak berjalan | Kondisinya ternyata false | Tampilkan nilai yang diperiksa untuk mencari sebab |
| `repeat until` tidak selesai | Kondisi tidak pernah menjadi true | Pastikan ada tindakan yang bisa mengubah kondisi |
| Kode terlalu panjang | Perintah berulang ditulis berkali-kali | Buat My Block |
| Perintah berjalan dua kali | Ada dua skrip aktif yang mengerjakan hal sama | Periksa semua skrip sprite tersebut |
| Posisi awal berubah-ubah | Tidak ada reset posisi | Gunakan `go to x y` di awal |
| Clone menumpuk | Clone tidak dihapus | Gunakan `delete this clone` saat selesai |
| Backdrop tidak berubah | Blok ditaruh pada sprite atau event yang tidak tepat | Periksa Stage dan target kode |

## 10.1 Tiga kebiasaan yang membantu

1. **Uji sedikit demi sedikit.** Jangan menyusun 40 blok baru dites sekali.
2. **Baca skrip dari atas ke bawah.** Cari pemicu, aksi, kondisi, dan pengulangan.
3. **Ubah satu hal setiap percobaan.** Kalau mengubah lima hal sekaligus, sulit tahu perubahan mana yang memperbaiki atau merusak program.

---

# 11. Latihan proyek bertahap

Urutan ini dibuat dari yang sangat mudah ke yang lebih menantang.

## Proyek 1 — Kucing menyapa

**Tujuan:** mengenal Events dan Looks.

Langkah:
1. Pilih sprite kucing.
2. Tambahkan `when green flag clicked`.
3. Sambungkan `say [Halo!] for (2) seconds`.
4. Klik bendera hijau.

Tantangan:
- Ganti kalimat.
- Buat kucing berpikir.
- Tambahkan suara.

## Proyek 2 — Kucing bergerak dengan tombol

**Tujuan:** mengenal Motion dan Events.

Skrip:

```text
when [right arrow] key pressed
change x by (10)

when [left arrow] key pressed
change x by (-10)

when [up arrow] key pressed
change y by (10)

when [down arrow] key pressed
change y by (-10)
```

Tantangan:
- Ubah kecepatan menjadi 5.
- Tambahkan suara saat bergerak.
- Buat sprite tidak keluar dari area Stage.

## Proyek 3 — Animasi berjalan

**Tujuan:** mengenal Costume, Looks, Control.

```text
when green flag clicked
forever
    next costume
    wait (0.2) seconds
```

Tantangan:
- Coba waktu 0.1 detik.
- Coba waktu 0.5 detik.
- Bandingkan animasinya.

## Proyek 4 — Klik untuk mendapatkan poin

**Tujuan:** mengenal Events dan Variables.

Buat variable `score`.

```text
when green flag clicked
set [score] to (0)

when this sprite clicked
change [score] by (1)
```

Tantangan:
- Tambahkan suara.
- Tampilkan pesan saat skor mencapai 10.
- Buat tombol reset.

## Proyek 5 — Game menangkap apel

**Tujuan:** Motion, Sensing, Control, Variables, Operators.

Objek:
- Keranjang sebagai pemain.
- Apel sebagai benda yang ditangkap.

Rencana:
1. Keranjang bergerak dengan tombol kiri dan kanan.
2. Apel muncul di bagian atas.
3. Apel bergerak turun.
4. Jika apel menyentuh keranjang, skor bertambah.
5. Apel kembali ke atas.
6. Jika apel menyentuh bagian bawah, benda kembali ke atas atau nyawa berkurang.

Contoh logika:

```text
when green flag clicked
set [score] to (0)
go to x: (0) y: (-140)

when [right arrow] key pressed
change x by (15)

when [left arrow] key pressed
change x by (-15)
```

Pada sprite apel, buat skrip yang mengatur jatuh dan memeriksa sentuhan. Pastikan setelah tertangkap, apel dipindahkan ke posisi baru supaya skor tidak bertambah terus-menerus hanya karena masih bersentuhan.

Tantangan:
- Tambahkan timer.
- Tambahkan suara.
- Tambahkan layar menang.
- Buat apel jatuh dengan kecepatan acak.

## Proyek 6 — Kuis sederhana

**Tujuan:** Sensing, Operators, Variables, Control.

Rencana:
1. Tampilkan pertanyaan.
2. Gunakan `ask and wait`.
3. Periksa `answer`.
4. Jika benar, tambah skor.
5. Jika salah, tampilkan pesan.

Contoh:

```text
when green flag clicked
set [score] to (0)
ask [Berapa hasil 2 + 3?] and wait
if <(answer) = [5]> then
    change [score] by (1)
    say [Benar!]
else
    say [Belum tepat. Coba lagi!]
```

Tantangan:
- Tambahkan tiga pertanyaan.
- Buat nilai akhir.
- Tampilkan pesan sesuai nilai.

## Proyek 7 — Game labirin

**Tujuan:** menggabungkan banyak kategori.

Rencana:
1. Buat backdrop labirin.
2. Buat sprite pemain.
3. Gerakkan pemain dengan tombol.
4. Gunakan sensing untuk mendeteksi warna dinding.
5. Jika menyentuh dinding, kembalikan ke posisi awal.
6. Jika menyentuh tujuan, tampilkan pesan menang.

Tantangan:
- Tambahkan timer.
- Tambahkan suara saat menang.
- Tambahkan beberapa level dengan backdrop berbeda.

---

# 12. Cara mencari bug / debugging

**Bug** adalah masalah yang membuat program berjalan tidak sesuai harapan. **Debugging** adalah proses mencari dan memperbaikinya.

Gunakan urutan ini:

1. **Apa yang seharusnya terjadi?**  
   Tulis hasil yang kamu harapkan.

2. **Apa yang benar-benar terjadi?**  
   Misalnya sprite diam, bergerak terlalu cepat, atau skor bertambah terus.

3. **Di bagian mana masalah mulai terlihat?**  
   Periksa skrip yang berhubungan dengan kejadian tersebut.

4. **Periksa pemicunya.**  
   Apakah bendera, tombol, klik, atau broadcast benar-benar dijalankan?

5. **Periksa nilai.**  
   Tampilkan variable, posisi, timer, atau jawaban sementara.

6. **Uji satu perubahan.**  
   Ubah satu hal, lalu jalankan lagi.

### Contoh debugging

Masalah: skor naik terus saat apel menyentuh keranjang.

Penyebab: program memeriksa sentuhan berkali-kali selama apel masih menempel pada keranjang.

Solusi konseptual:
- Setelah tertangkap, segera pindahkan apel.
- Atau ubah status apel menjadi “sudah tertangkap” dan pastikan hanya satu poin diberikan per tangkapan.

### Teknik sederhana: tampilkan nilai

Kalau tidak tahu mengapa kondisi tidak berjalan, gunakan `say` atau tampilkan monitor variable untuk melihat nilai yang sedang dibaca.

Contoh:

```text
say (x position)
```

Dengan begitu kamu tidak perlu menebak posisi sprite.

---

# 13. Kamus istilah sederhana

| Istilah | Arti versi gampang |
|---|---|
| Coding | Memberi instruksi kepada komputer |
| Programming | Proses merancang dan membuat program |
| Program | Kumpulan instruksi |
| Algorithm | Urutan langkah untuk mencapai tujuan |
| Logic | Cara berpikir untuk menentukan tindakan |
| Sprite | Tokoh atau objek di Stage |
| Stage | Panggung tempat project tampil |
| Backdrop | Latar belakang |
| Costume | Tampilan alternatif sprite |
| Block | Balok perintah |
| Script | Rangkaian blok yang tersambung |
| Event | Kejadian pemicu |
| Loop | Pengulangan |
| Condition | Syarat atau kondisi |
| Boolean | Nilai benar atau salah |
| Operator | Alat hitung atau pembanding |
| Variable | Tempat menyimpan nilai |
| List | Daftar yang menyimpan banyak item |
| Broadcast | Mengirim pesan ke skrip lain |
| Clone | Salinan sementara sprite |
| Function / procedure | Kumpulan instruksi dengan nama |
| Debugging | Mencari dan memperbaiki kesalahan |
| Coordinate | Angka posisi X dan Y |
| Extension | Fitur tambahan |
| Input | Informasi yang dimasukkan |
| Output | Hasil yang ditampilkan |

---

# 14. Rencana belajar 14 hari

Belajar 20–40 menit per hari sudah cukup untuk memulai. Jika satu hari belum paham, ulangi saja. Tidak perlu mengejar jadwal secara kaku.

| Hari | Materi | Target praktik |
|---|---|---|
| 1 | Mengenal Scratch dan editor | Buka editor, pilih sprite, ganti backdrop |
| 2 | Sprite, costume, sound | Buat karakter menyapa |
| 3 | Motion | Gerakkan sprite dengan tombol |
| 4 | Looks | Buat animasi dua costume |
| 5 | Sound dan Events | Klik sprite untuk memutar suara |
| 6 | Control: wait, repeat, forever | Buat gerakan berulang |
| 7 | Control: if, if-else | Buat keputusan sederhana |
| 8 | Sensing | Deteksi sentuhan dan tombol |
| 9 | Operators | Buat perbandingan angka |
| 10 | Variables | Buat penghitung skor |
| 11 | Lists dan Broadcast | Buat daftar sederhana dan pesan antar-sprite |
| 12 | My Blocks dan Clone | Buat perintah sendiri atau salinan sprite |
| 13 | Extensions dan debugging | Coba Pen atau extension lain yang tersedia |
| 14 | Proyek akhir | Buat game kecil dan jelaskan cara kerjanya |

## Cara belajar setiap sesi

Gunakan pola 4 langkah:

1. **Baca:** pahami satu konsep.
2. **Tiru:** buat contoh yang sama.
3. **Ubah:** ganti angka, teks, sprite, atau kondisi.
4. **Jelaskan:** ceritakan dengan kata-katamu sendiri apa yang terjadi.

Kalau kamu bisa menjelaskan kenapa blok bekerja, berarti kamu mulai memahami konsepnya—bukan sekadar meniru.

---

# 15. Checklist kemampuan

Tandai setelah kamu benar-benar bisa melakukannya tanpa hanya menyalin.

## Dasar editor
- [ ] Saya bisa membuka Scratch dan membuat project.
- [ ] Saya bisa memilih, menambah, dan menghapus sprite.
- [ ] Saya bisa mengganti costume.
- [ ] Saya bisa mengganti backdrop.
- [ ] Saya bisa menambahkan sound.
- [ ] Saya tahu perbedaan Code, Costumes, dan Sounds.

## Blok dan logika
- [ ] Saya tahu perbedaan hat, stack, C, cap, reporter, dan Boolean block.
- [ ] Saya bisa membuat skrip dengan event.
- [ ] Saya bisa menggerakkan sprite dengan Motion.
- [ ] Saya bisa membuat animasi dengan Looks.
- [ ] Saya bisa menggunakan Sound.
- [ ] Saya bisa menggunakan repeat dan forever.
- [ ] Saya bisa membuat if dan if-else.
- [ ] Saya bisa mendeteksi sentuhan dengan Sensing.
- [ ] Saya bisa menggunakan Operators untuk membandingkan nilai.
- [ ] Saya bisa membuat dan mengubah Variable.
- [ ] Saya bisa membuat List sederhana.
- [ ] Saya bisa mengirim Broadcast.
- [ ] Saya bisa membuat My Block.
- [ ] Saya memahami dasar Clone.

## Membuat project
- [ ] Saya bisa membuat animasi sederhana.
- [ ] Saya bisa membuat sprite bergerak dengan keyboard.
- [ ] Saya bisa membuat skor.
- [ ] Saya bisa mendeteksi kondisi menang.
- [ ] Saya bisa mencari penyebab bug sederhana.
- [ ] Saya bisa menjelaskan alur program saya sendiri.

---

# 16. Sumber belajar

Gunakan sumber ini untuk melihat tutorial, mencoba editor, dan memeriksa blok.

1. **Scratch — editor dan komunitas:** <https://scratch.mit.edu/>
2. **Scratch Tips / tutorial resmi:** <https://scratch.mit.edu/help/studio/tips/home/>
3. **CS50's Introduction to Programming with Scratch (Harvard):** <https://cs50.harvard.edu/scratch/>
4. **Introduction to Scratch (Kansas State University):** <https://textbooks.cs.ksu.edu/intro-scratch/>
5. **Scratch block reference (daftar blok inti):** <https://github.com/dmccreary/scratch-textbook/blob/main/docs/appendices/list-of-scratch-blocks.md>

Catatan: tampilan, terjemahan, dan daftar extension dapat berubah. Jika nama blok berbeda, cari berdasarkan fungsi atau bentuk bloknya.

---

# Penutup: cara berpikir yang ingin kamu bawa

Jangan berpikir:

> “Aku harus hafal semua blok Scratch.”

Ganti dengan:

> “Aku ingin membuat sesuatu. Apa yang harus terjadi dulu? Apa yang harus dilakukan? Bagaimana program tahu kapan harus melakukannya?”

Setiap program sederhana bisa dibangun dari pertanyaan berikut:

1. **Pemicu:** kapan program mulai?
2. **Aksi:** apa yang harus dilakukan?
3. **Kondisi:** kapan aksi dilakukan?
4. **Pengulangan:** apakah aksi perlu diulang?
5. **Data:** informasi apa yang perlu diingat?
6. **Hasil:** apa yang harus dilihat atau didengar pemain?

Kalau kamu sudah terbiasa menjawab enam pertanyaan itu, kamu sedang belajar cara berpikir seorang programmer.

**Target pertama bukan membuat game yang keren. Target pertama adalah membuat satu hal kecil bekerja, memahami alasannya, lalu menambahkan satu hal kecil lagi.**
