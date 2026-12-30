# 01. Kenapa proyek ini

[Kembali ke halaman depan](../README.md)

Dokumen ini untuk pembaca yang ingin tahu alasan di balik rencana. Nomor sumber di dalam kurung menunjuk ke [daftar sumber](08-sumber.md).

## Kebutuhan yang ingin dijawab

Rencana ini dibuat untuk menjawab enam kebutuhan berikut.

| Kebutuhan | Jawaban di rencana ini | Yang tetap dikerjakan orang |
|---|---|---|
| Asisten AI baru mengenal data A, lalu ada yang bertanya tentang data B. Lain kali ia harus bisa menjelaskan B. | Penjelasan tentang B ditulis sekali, disetujui, lalu bisa dibaca di setiap obrolan baru | Membuka akses ke data B dan memeriksa penjelasannya |
| Pertanyaan orang tidak ada batasnya, sedangkan informasi yang tersedia terbatas | Pertanyaan yang belum bisa dijawab masuk ke sebuah daftar | Memilih seminggu sekali mana yang dilengkapi lebih dulu |
| Terlalu banyak jawaban "maaf, saya tidak tahu" membuat orang berhenti bertanya | Asisten AI menyebutkan apa yang tersedia, apa yang kurang, dan menawarkan untuk mencatatnya | Melengkapi kekurangan yang paling sering muncul |
| Harus tetap ada orang yang menjaga | Penjelasan baru berstatus draf sampai disetujui orang lain | Memeriksa, lalu menyetujui atau menolak |
| Asisten AI hanya boleh menjangkau yang disediakan | Alatnya sedikit, semuanya terdaftar, dan datanya hanya bisa dibaca. Aplikasi yang boleh menjalankan perintah masih bisa melewati batas ini | Membatasi hak akun yang dipakai untuk membuka data, dan mengatur izin aplikasinya |
| Struktur dan arti data harus bisa dilihat | Ada pencarian dan satu halaman penjelasan untuk setiap tabel | Menulis penjelasan pertama |

## Enam pilihan yang dibandingkan

| Pilihan | Isinya | Kelebihan | Kekurangan |
|---|---|---|---|
| **1. Katalog yang bisa diajari** (dipilih) | Penjelasan arti data yang bertambah lewat persetujuan orang | Satu-satunya pilihan yang menjawab keenam kebutuhan di atas, dan bagiannya bisa dikerjakan orang dengan kemampuan berbeda | Penjelasan bisa salah atau saling bertentangan |
| 2. Paket pertanyaan siap pakai | Setiap pertanyaan yang sering muncul punya satu cara hitung yang sudah ditetapkan. Misalnya, "berapa penjualan bulan ini" selalu dihitung dengan cara yang sama | Cukup ringan, dan memberi hasil terbaik untuk model AI kecil dalam satu pengujian. Paket di pengujian itu dibuat untuk soal yang sama dengan soal ujinya ([sumber 30](08-sumber.md)) | Pertanyaan baru sebagian besar tidak tercakup |
| 3. Pemantau mutu data | Asisten AI membaca hasil pemeriksaan data dan waktu pembaruan terakhir | Berguna bagi orang yang mengelola pembaruan data | Perlu data yang sudah diperbarui otomatis secara berkala, dan pekerjaan untuk analis sedikit |
| 4. Data publik Indonesia | Harga pangan, statistik, atau cuaca lewat satu program | Berguna untuk masyarakat | Untuk [statistik](https://github.com/setiapam/bps-mcp-server) dan [cuaca](https://github.com/ezkielynagroup/mcp-bmkg) sudah ada yang membuat, dan sebagian lembaga membatasi pemakaian datanya ([sumber 38, 39](08-sumber.md)) |
| 5. Bergabung ke proyek yang sudah ada | Menambah fitur di proyek orang lain | Tidak mulai dari nol | Keputusan ada di tangan pengelola proyek itu |
| 6. Perpustakaan study club | Mencari di catatan dan rencana belajar study club | Mudah dibuat | Isi obrolan grup milik anggota dan tidak boleh dipakai begitu saja |

Pilihan 2 tidak dibuang. Paket pertanyaan masuk sebagai tambahan di minggu ke-5.

## Apakah mengajari asisten AI memang berguna?

Penelitian yang ada mendukungnya, dengan syarat.

**Penjelasan tertulis menaikkan jawaban benar.** Tiga model AI menjawab pertanyaan yang sama tentang data sebuah toko. Tanpa penjelasan, jawaban benarnya 45,5% sampai 50,5%. Dengan satu dokumen penjelasan yang ditulis orang, angkanya menjadi 67,7% sampai 68,7%. Penelitinya bekerja di perusahaan yang menjual produk sejenis, dan yang diuji hanya satu kumpulan data ([sumber 24](08-sumber.md)). Di penelitian itu, seluruh penjelasan diberikan langsung bersama setiap pertanyaan. Dalam uji sampingan yang tidak dirinci penulisnya, asisten AI yang harus mencari sendiri penjelasannya lewat alat tidak lebih baik daripada tanpa penjelasan. Proyek ini juga memakai alat. Karena itu, penjelasan dikirim otomatis setiap kali sebuah tabel dibuka atau dipakai, dan manfaatnya tetap harus diuji.

**Penjelasan sebaiknya pendek.** Satu metode mempelajari kesalahan asisten AI pada soal yang jawabannya sudah diketahui, lalu menuliskannya sebagai pernyataan pendek tentang satu tabel atau kolom. Hasilnya naik sampai 16,9 poin. Sebagai gambaran, naik dari 50% ke 60% berarti naik 10 poin. Di uji yang sama, menyimpan pertanyaan lama beserta pengerjaannya hanya menaikkan 2,0 sampai 4,0 poin ([sumber 25](08-sumber.md)). Karena itu, satu penjelasan di katalog ini berisi satu aturan tentang satu tabel atau kolom.

**Contoh yang bertentangan hampir menghapus manfaatnya.** Dalam satu pengujian, sebuah model AI diberi contoh pertanyaan beserta cara menjawabnya. Campuran contoh dari dua kebiasaan yang berlawanan hampir tidak lebih baik daripada tanpa contoh ([sumber 26](08-sumber.md)). Penjelasan tertulis tidak ikut diuji, tetapi risikonya mungkin serupa. Karena itu, tugas pemeriksa termasuk membandingkan penjelasan baru dengan yang lama.

**Lebih banyak jawaban bisa berarti lebih banyak jawaban salah.** Sebuah perusahaan menguji asistennya dengan 40 pertanyaan. Mula-mula 82% tidak terjawab. Setelah definisinya dilengkapi, yang tidak terjawab tinggal 5%, tetapi 48% pertanyaan dijawab salah. Aturan tambahan dan susunan data yang lebih baik menurunkan jawaban salah menjadi 8% ([sumber 27](08-sumber.md)). Karena itu, soal uji di proyek ini menghitung empat hasil: benar, salah, menolak, dan menebak.

**Daftar pertanyaan yang gagal berguna jika dikerjakan.** Sebuah tim di eBay mencatat 89 kegagalan alat mereka dan memperbaikinya berulang kali. Pemakaian yang berhasil naik dari 60% menjadi 85%, menurut laporan mereka sendiri ([sumber 28](08-sumber.md)). Di laporan itu, "berhasil" berarti perintahnya berjalan tanpa kesalahan. Perintah yang hasilnya keliru tetap dihitung berhasil.

Semua penelitian itu memakai data dan model yang berbeda dari proyek ini. Manfaatnya untuk kita baru terlihat setelah 30 soal uji dijalankan di minggu ke-4.

## Yang sudah dan belum dicoba

Untuk memeriksa rencana ini, sebuah contoh kecil dibuat dan dicoba di satu Mac dengan data buatan. Contoh itu sekali pakai dan tidak dibagikan di sini. Yang memakainya sebuah skrip pengujian, bukan asisten AI.

| Sudah dicoba | Hasilnya |
|---|---|
| Uji otomatis | 26 uji lulus. Dua puluh di antaranya perintah berbahaya, misalnya mengubah data atau membaca *file* lain, dan semuanya ditolak |
| Tujuh pertanyaan yang sengaja dibuat berat | Satu pertanyaan tidak bisa dihentikan oleh rancangan pertama. Setelah rancangannya diubah, pertanyaan itu berhenti dalam 5,3 detik |
| Mengajarkan *database* kedua | Obrolan berikutnya bisa membaca penjelasannya tanpa perubahan pada program |
| Menaruh penjelasan palsu di laptop | Berhasil menipu rancangan pertama, dan tidak berpengaruh pada rancangan yang sekarang. Di uji ini, GitHub diganti *server* tiruan di laptop yang sama |

Enam hal belum dicoba:

- Belum ada asisten AI yang disambungkan, jadi belum diketahui apakah asisten AI gratis memakai alat-alat ini dengan benar.
- Pemasangan di Windows.
- Aturan persetujuan di GitHub.
- Jatah pemakaian aplikasi AI gratis.
- Batas pemakaian alat per menit, yaitu butir 17 di [daftar selesai](04-standar-dan-daftar-selesai.md). Contoh kecil itu belum memilikinya.
- Perintah tersembunyi di dalam penjelasan, yaitu butir 21, karena pengujiannya butuh asisten AI.

Minggu pertama dipakai untuk mencoba empat yang pertama.

## Proyek serupa yang sudah ada

Idenya tidak baru. Proyek ini membuat versinya sendiri untuk belajar dan meminjam beberapa ide dari proyek berikut. Daftar ini mungkin belum lengkap.

| Proyek | Yang mirip | Yang berbeda dari rencana ini |
|---|---|---|
| KacaSQL, buatan Indonesia ([sumber 55](08-sumber.md)) | Membaca DuckDB dan *database* lain secara hanya baca, dan menampilkan penjelasan tabel dan kolom | Penjelasannya ditulis orang yang memasangnya di *file* pengaturan. Dokumentasinya tidak menyebutkan pengajaran lewat obrolan, persetujuan orang lain, atau daftar pertanyaan yang belum terjawab |
| ochakai ([sumber 32](08-sumber.md)) | Penjelasan baru berupa draf yang diperiksa orang, dan pertanyaan yang belum terjawab dicatat | Sengaja tidak membaca isi data, dan butuh program *database* terpisah (PostgreSQL) |
| amnesic ([sumber 33](08-sumber.md)) | Penjelasan disimpan, dan data bisa dibaca | Dokumentasinya tidak menyebutkan langkah persetujuan |
| nao ([sumber 34](08-sumber.md)) | Perubahan penjelasan disetujui lewat GitHub | Produk yang lebih besar, dan pembacaan datanya tidak ditandai sebagai hanya baca |
| DBHub ([sumber 35](08-sumber.md)) | Data bisa dibaca, dengan pengaturan hanya baca | Tidak menyimpan penjelasan |
| Power BI Q&A ([sumber 36](08-sumber.md)) | Punya menu untuk mengajarkan istilah dan melihat pertanyaan pengguna | Akan dihentikan Microsoft pada Februari 2027 |

Jika kamu hanya butuh program yang langsung jalan untuk pekerjaan, pakai yang sudah jadi seperti DBHub versi terbaru, dan buka datanya dengan akun yang hanya bisa membaca. Menurut dokumentasinya, pengaturan hanya baca di DBHub tidak menggantikan izin di *database* ([sumber 35](08-sumber.md)). Sepanjang 2026, pengaturan itu beberapa kali ditemukan bisa dilewati ([sumber 45](08-sumber.md)). Proyek ini cocok jika tujuannya belajar bersama.

## Kapan rencana ini sebaiknya diganti

- Jika hanya satu atau dua orang yang bertahan, buat paket pertanyaan siap pakai (pilihan 2).
- Jika waktunya sempit, KacaSQL mungkin bisa dijadikan dasar, lalu kelompok hanya membuat bagian mengajari dan menyetujui. Cara ini belum dicoba.
- Jika kelompok ingin membuat sesuatu untuk masyarakat, ambil harga pangan dari pilihan 4 setelah menanyakan syarat pemakaian datanya kepada Bank Indonesia.
- Jika sebagian besar peserta sudah mengelola data yang diperbarui otomatis, pilihan 3 menjadi masuk akal.
