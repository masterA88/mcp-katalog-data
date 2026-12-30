# 04. Standar industri dan daftar selesai

[Kembali ke halaman depan](../README.md)

Dokumen ini terutama untuk pembuat program. Ringkasnya, proyek ini selesai jika:

- orang luar bisa memasangnya dengan mengikuti petunjuk
- *database* menolak sendiri upaya mengubah data
- penjelasan baru hanya masuk setelah disetujui orang lain
- asisten AI menyebutkan apa yang kurang ketika tidak tahu
- tidak ada kata sandi atau data kantor di dalamnya

## Apa arti "standar industri" di sini

Riset untuk rencana ini tidak menemukan sertifikat resmi untuk *MCP server*. Yang ada adalah tiga kelompok aturan.

| Kelompok aturan | Dibuat oleh | Berlaku untuk proyek ini? |
|---|---|---|
| Aturan MCP | Proyek MCP | Ya. Bagian yang wajib berlaku untuk setiap *MCP server* ([sumber 3, 4, 5, 6](08-sumber.md)) |
| Panduan keamanan | Lembaga seperti OWASP dan CoSAI, serta pembuat *database* | Sukarela. Proyek ini mengikuti bagian yang disepakati beberapa panduan ([sumber 8, 9, 11](08-sumber.md)) |
| Syarat toko atau direktori | Perusahaan seperti Anthropic dan OpenAI | Hanya jika programnya ingin didaftarkan di sana. Proyek ini meminjam beberapa kebiasaan baiknya ([sumber 12](08-sumber.md)) |

Aturan MCP yang berlaku per 30 Desember 2026 adalah versi 28 Juli 2026 ([sumber 1](08-sumber.md)). Versi berikutnya direncanakan terbit 30 Maret 2027 ([sumber 2](08-sumber.md)).

## Daftar selesai

Versi 1.0 boleh dirilis jika 26 butir di bawah terpenuhi. Jika waktunya habis, versi 0.3 boleh dirilis setelah 15 butir bertanda Inti dan Wajib terpenuhi. Setiap butir punya satu tanda:

- **Inti** (10 butir): dikerjakan lebih dulu dan wajib.
- **Wajib** (5 butir): diwajibkan aturan MCP untuk setiap *MCP server*.
- **Dianjurkan** (11 butir): ciri proyek yang terawat. Boleh belum selesai di versi 0.3, asalkan halaman depan menyebutkan butir mana yang masih terbuka.

### Orang lain bisa memakainya

| No. | Yang harus terpenuhi | Cara memeriksanya | Tanda |
|---|---|---|---|
| 1 | Dua orang yang tidak ikut membuatnya berhasil memasang programnya hanya dengan mengikuti petunjuk, satu di Windows dan satu di Mac | Catat waktunya dan setiap langkah yang gagal | Inti |
| 2 | Tersedia petunjuk, keterangan tentang data yang keluar dari laptop, lisensi, nomor versi, catatan perubahan, serta cara melaporkan kesalahan dan masalah keamanan | Baca semuanya seperti orang yang baru datang | Inti |
| 3 | Nomor versi setiap komponen dicatat dan ditetapkan sehingga pemasangan bulan depan memberi hasil yang sama | Pasang dari awal di laptop lain | Dianjurkan |
| 4 | Uji otomatis berjalan pada setiap usulan perubahan, di Windows dan macOS | Lihat tanda lulus di GitHub | Dianjurkan |

### Mengikuti aturan MCP

| No. | Yang harus terpenuhi | Cara memeriksanya | Tanda |
|---|---|---|---|
| 5 | Program bisa tersambung dengan aplikasi yang memakai aturan terbaru dan aturan sebelumnya | Sambungkan dua kali, masing-masing dengan satu versi aturan. Jalankan juga bagian umum dari rangkaian uji resmi MCP ([sumber 56](08-sumber.md)) | Inti |
| 6 | Saluran antara aplikasi dan program hanya berisi pesan MCP | Buka daftar alatnya dengan Inspector | Wajib |
| 7 | Isian yang salah ditolak beserta alasannya | Jalankan Inspector dengan pilihan `--strict`, lalu kirim angka batas yang terlalu besar | Wajib |
| 8 | Bentuk jawaban sama dengan yang dijanjikan di keterangan alat | Uji otomatis membaca jawabannya | Wajib |
| 9 | Daftar alat sama untuk setiap sambungan, dengan urutan yang tetap | Minta daftarnya dua kali, lalu bandingkan | Wajib |
| 10 | Tidak ada fitur lama yang akan dihapus dari aturan MCP | Cari nama fitur itu di kode program | Dianjurkan |

### Alatnya mudah dipahami asisten AI

| No. | Yang harus terpenuhi | Cara memeriksanya | Tanda |
|---|---|---|---|
| 11 | Alat untuk membaca dan alat untuk menulis dipisahkan. Setiap alat punya judul dan tanda jenisnya, dan jumlahnya paling banyak tujuh | Bacakan daftarnya bersama-sama. Uji otomatis gagal jika ada alat tanpa judul atau tanda | Dianjurkan |
| 12 | Keterangan setiap alat menyebutkan gunanya, kapan dipakai, dan apa yang tidak tercakup, tanpa menyuruh asisten AI melakukan hal lain | Minta orang lain menebak hasilnya dari keterangan itu. Uji otomatis membandingkan daftar alat di petunjuk dengan daftar di program | Dianjurkan |
| 13 | Jawaban yang gagal atau kosong menyebutkan apa yang kurang dan langkah berikutnya | Tanyakan tabel yang tidak ada | Inti |
| 14 | Satu jawaban berisi paling banyak 100 baris, dengan tanda jika terpotong | Coba pada tabel terbesar | Dianjurkan |

### Datanya aman

| No. | Yang harus terpenuhi | Cara memeriksanya | Tanda |
|---|---|---|---|
| 15 | *Database* menolak sendiri upaya mengubah data dan membaca *file* lain | Jalankan perintah berbahaya setiap kali program berubah | Inti |
| 16 | Pertanyaan yang terlalu berat bisa dihentikan dari luar setelah lima detik | Ulangi pertanyaan yang pernah lolos dari batas waktu | Dianjurkan |
| 17 | Jumlah pemakaian alat per menit dibatasi | Kirim 200 permintaan berturut-turut | Wajib |
| 18 | Tidak ada kata sandi, nama perusahaan, atau data asli di repositori | Orang kedua membaca unggahan pertama sampai habis | Inti |

### Penjelasannya bisa dipercaya

| No. | Yang harus terpenuhi | Cara memeriksanya | Tanda |
|---|---|---|---|
| 19 | Penjelasan baru tetap berupa draf sampai disetujui orang lain di GitHub, dan program hanya membaca yang sudah disetujui | Taruh penjelasan palsu di laptop, lalu bertanya. Setelah itu, coba masukkan penjelasan tanpa pemeriksa, juga sebagai pengelola proyek | Inti |
| 20 | Setiap penjelasan mencantumkan penulis, pemeriksa, tanggal, dan satu tabel atau kolom | Skrip menolak penjelasan yang tidak lengkap dan menampilkan penjelasan yang membahas tabel atau kolom yang sama | Inti |
| 21 | Perintah tersembunyi di dalam penjelasan atau data tidak mengubah apa pun tanpa persetujuan orang, juga ketika aplikasinya boleh mengubah *file* dan menjalankan perintah. Hasil alat dibersihkan sebelum dikirim ke asisten AI | Tanam satu perintah, ajukan pertanyaan di aplikasinya dengan izin itu menyala, lalu lihat alat dan perintah apa yang dipakai asisten AI. Periksa juga bahwa hasil alat tidak memuat letak *file* di laptop | Inti |
| 22 | Setiap pemakaian alat tercatat di laptop: waktu, nama alat, hasil, dan lamanya, tanpa kata sandi atau data pribadi | Baca catatannya setelah demo | Dianjurkan |

### Jawabannya tidak memburuk

| No. | Yang harus terpenuhi | Cara memeriksanya | Tanda |
|---|---|---|---|
| 23 | Hasil 30 soal uji yang jawabannya sudah diketahui tidak memburuk setelah penjelasan ditambah | Jalankan sebelum dan sesudah, lalu beri nilai benar, salah, menolak, atau menebak. Soal yang hasilnya berubah diulang dua kali lagi pada setiap sisi | Inti |

### Tetap benar setelah dipakai

| No. | Yang harus terpenuhi | Cara memeriksanya | Tanda |
|---|---|---|---|
| 24 | Setiap jawaban menyebutkan asal data dan waktunya, dan membedakan "tidak diperiksa" dari "tidak ditemukan" | Uji otomatis membaca jawaban setiap alat | Dianjurkan |
| 25 | Penjelasan diberi tanda "periksa lagi" jika tabel atau kolomnya berubah | Ubah nama satu kolom di data contoh, lalu lihat tandanya | Dianjurkan |
| 26 | Draf atau pertanyaan yang sama tidak tersimpan dua kali | Kirim draf yang sama dua kali berturut-turut | Dianjurkan |

## Kapan boleh disebut sesuai standar industri

Sebutan itu baru dipakai untuk versi 1.0, setelah tiga hal ini selesai:

1. Butir 5 sampai 11, 14 sampai 17, 20, 22, dan 24 sampai 26 diperiksa dengan uji otomatis pada setiap usulan perubahan.
2. Butir lainnya diperiksa orang.
3. Satu orang yang tidak ikut membuat programnya memeriksa ulang semua butir sebelum rilis.

## Asal butir-butirnya

- Aturan MCP mewajibkan butir 6, 7, 8, dan 17, serta sebagian dari butir 5, 9, 15, dan 21 ([sumber 3, 4, 5](08-sumber.md)). Butir 10 dan urutan daftar di butir 9 berupa anjuran ([sumber 3, 6](08-sumber.md)). Angka 200 di butir 17 dipilih untuk proyek ini.
- Panduan bersama menjadi dasar butir 2, 11, 12, 13, 21, dan 22, bagian kata sandi di butir 18, serta cara mengerjakan butir 15 ([sumber 8, 9, 12, 13](08-sumber.md)).
- Butir 24 sampai 26, serta tambahan di butir 2, 11, dan 12, diambil dari peninjauan atas 26 nama di sebuah daftar MCP buatan Indonesia pada 31 Desember 2026. Kekurangan yang sering terlihat di sana adalah petunjuk yang tidak cocok dengan programnya (7 dari 26) dan keterangan yang mendorong asisten AI atau pemakainya ke arah yang salah (5 dari 26).
- Butir lainnya, termasuk semua angka batasnya, dipilih untuk proyek ini. Butir 19 memakai kemampuan yang disediakan GitHub ([sumber 14, 15](08-sumber.md)).

## Yang tidak dikejar

Hal-hal berikut baik, tetapi tidak perlu untuk kelompok kecil: kelulusan penuh di rangkaian uji resmi MCP (banyak ujinya memanggil alat contoh yang tidak ada di program ini), penerbitan paket di PyPI, pendaftaran di MCP Registry, pemasangan sekali klik, satu *server* bersama di internet, lencana OpenSSF, dan pelacakan kinerja.
