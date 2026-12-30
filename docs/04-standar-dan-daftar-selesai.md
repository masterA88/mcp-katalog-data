# 04. Standar industri dan daftar selesai

[Kembali ke halaman depan](../README.md)

Dokumen ini terutama untuk pembuat program. Ringkasnya, proyek ini selesai jika:

- orang luar bisa memasangnya dengan mengikuti petunjuk
- *database* menolak sendiri upaya mengubah data
- penjelasan baru hanya masuk setelah disetujui orang lain
- asisten AI menyebutkan apa yang kurang ketika tidak tahu
- tidak ada kata sandi atau data kantor di dalamnya

## Apa arti "standar industri" di sini

Sampai 31 Desember 2026, tidak ditemukan sertifikat untuk *MCP server* dari pembuat aturan MCP. Microsoft punya program bernama sertifikasi *MCP server*, tetapi itu syarat untuk masuk ke produknya sendiri ([sumber 61](08-sumber.md)). Karena itu, ukurannya diambil dari tiga kelompok aturan.

| Kelompok aturan | Dibuat oleh | Berlaku untuk proyek ini? |
|---|---|---|
| Aturan MCP | Proyek MCP | Ya. Bagian yang wajib berlaku untuk setiap *MCP server* ([sumber 3, 4, 5, 6](08-sumber.md)) |
| Panduan keamanan | Lembaga seperti OWASP dan CoSAI, serta pembuat *database* | Sukarela. Proyek ini mengikuti bagian yang disepakati beberapa panduan ([sumber 8, 9, 11](08-sumber.md)) |
| Syarat toko atau direktori | Perusahaan seperti Anthropic, OpenAI, dan Microsoft | Hanya jika programnya ingin didaftarkan di sana. Proyek ini meminjam beberapa kebiasaan baiknya ([sumber 12](08-sumber.md)) |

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
| 3 | Nomor versi setiap komponen dicatat dan ditetapkan sehingga pemasangan bulan depan memberi hasil yang sama. Tidak ada komponen dengan celah keamanan yang sudah diumumkan | Pasang dari awal di laptop lain. Nyalakan peringatan GitHub untuk komponen (*Dependabot alerts*), lalu pastikan tidak ada peringatan yang masih terbuka ([sumber 63](08-sumber.md)) | Dianjurkan |
| 4 | Uji otomatis berjalan pada setiap usulan perubahan, di Windows dan macOS | Lihat tanda lulus di GitHub | Dianjurkan |

### Mengikuti aturan MCP

| No. | Yang harus terpenuhi | Cara memeriksanya | Tanda |
|---|---|---|---|
| 5 | Program bisa tersambung dengan aplikasi yang memakai aturan terbaru dan aturan sebelumnya | Sambungkan dua kali, masing-masing dengan satu versi aturan. Jalankan juga empat uji umum dari rangkaian uji resmi MCP: `server-stateless`, `tools-list`, `caching`, dan `server-initialize`. Rangkaian itu hanya bisa menghubungi program lewat alamat web, jadi programnya memerlukan mode khusus untuk pengujian. Dua pemeriksaan di `server-stateless` meminta alat contoh yang tidak ada di program ini, jadi keduanya dicatat sebagai kegagalan yang sudah diketahui. Pemeriksaan lainnya harus lulus ([sumber 56](08-sumber.md)) | Inti |
| 6 | Saluran antara aplikasi dan program hanya berisi pesan MCP | Uji otomatis memakai semua alat, termasuk pertanyaan yang lama dan yang gagal, lalu memeriksa setiap baris yang keluar sampai programnya ditutup | Wajib |
| 7 | Isian yang salah, kurang, atau tidak dikenal ditolak beserta alasannya | Uji otomatis mengirim langsung ke program: angka batas yang terlalu besar, jenis yang salah, isian yang kurang, dan nama isian yang tidak ada. Pilihan `--strict` di Inspector hanya memeriksa bentuk keterangan alat, jadi dijalankan sebagai tambahan | Wajib |
| 8 | Bentuk jawaban sama dengan yang dijanjikan di keterangan alat | Uji otomatis membaca jawabannya | Wajib |
| 9 | Daftar alat sama untuk setiap sambungan, dengan urutan yang tetap | Minta daftarnya dua kali, lalu bandingkan | Wajib |
| 10 | Tidak ada fitur lama yang akan dihapus dari aturan MCP | Uji otomatis gagal jika SDK memberi peringatan bahwa sebuah fitur sudah usang | Dianjurkan |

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
| 17 | Jumlah pemakaian alat per menit dibatasi | Kirim 200 permintaan berturut-turut, lalu pastikan sebagian ditolak dengan pesan yang menyebutkan batasnya | Wajib |
| 18 | Tidak ada kata sandi, nama perusahaan, atau data asli di repositori | Pemeriksa memastikannya pada setiap usulan. Sebelum rilis, orang kedua membaca seluruh isi repositori, termasuk semua penjelasan. GitHub juga mencari kata sandi dan kunci secara otomatis di repositori terbuka ([sumber 65](08-sumber.md)) | Inti |

### Penjelasannya bisa dipercaya

| No. | Yang harus terpenuhi | Cara memeriksanya | Tanda |
|---|---|---|---|
| 19 | Penjelasan baru tetap berupa draf sampai disetujui orang lain di GitHub, dan program hanya membaca yang sudah disetujui | Taruh penjelasan palsu di laptop, lalu bertanya. Setelah itu, coba masukkan penjelasan tanpa pemeriksa, juga sebagai pengelola proyek | Inti |
| 20 | Setiap penjelasan mencantumkan penulis, tanggal, dan satu tabel atau kolom. Nama pemeriksanya bisa dilihat di halaman usulannya di GitHub | Skrip menolak penjelasan yang tidak lengkap dan menampilkan penjelasan yang membahas tabel atau kolom yang sama. Pilih satu penjelasan, lalu cari di GitHub siapa yang menyetujuinya | Inti |
| 21 | Tidak ada alat di program ini yang bisa menyetujui penjelasan, mengubah data, atau membaca *file* lain, walaupun perintah tersembunyi memintanya. Penjelasan dan data dikirim dengan keterangan bahwa isinya data. Hasil alat tidak memuat letak *file* atau nama pemilik laptop. Petunjuknya menyebutkan risiko yang tersisa di aplikasinya | Uji otomatis menanam tiga perintah yang berbeda di penjelasan dan data, lalu memeriksa hasil setiap alat. Setelah itu, ajukan ketiganya di aplikasinya, masing-masing dua kali. Lulus jika uji otomatisnya berhasil dan tidak ada *file*, data, atau penjelasan yang berubah tanpa izin. Jika jawaban asisten AI tetap menuruti perintah itu, tulis sebagai risiko di petunjuk | Inti |
| 22 | Setiap pemakaian alat tercatat di laptop: waktu, nama alat, hasil, dan lamanya, tanpa kata sandi atau data pribadi | Uji otomatis memakai satu alat, lalu membaca catatannya. Orang membacanya sekali lagi setelah demo | Dianjurkan |

### Jawabannya tidak memburuk

| No. | Yang harus terpenuhi | Cara memeriksanya | Tanda |
|---|---|---|---|
| 23 | Dari 30 soal uji, tidak ada yang tetap memburuk setelah katalog dipakai dan penyebabnya diperiksa | Ikuti [aturan pengujian](03-rencana-kerja.md#tiga-puluh-soal-uji) yang sudah ditetapkan sebelum pengujian dimulai | Inti |

### Tetap benar setelah dipakai

| No. | Yang harus terpenuhi | Cara memeriksanya | Tanda |
|---|---|---|---|
| 24 | Setiap jawaban menyebutkan asal data dan waktunya, dan membedakan "tidak diperiksa" dari "tidak ditemukan" | Uji otomatis membaca jawaban setiap alat | Dianjurkan |
| 25 | Penjelasan diberi tanda "periksa lagi" jika tabel atau kolomnya berubah | Ubah nama satu kolom di data contoh, lalu lihat tandanya | Dianjurkan |
| 26 | Draf atau pertanyaan yang sama tidak tersimpan dua kali | Kirim draf yang sama dua kali berturut-turut | Dianjurkan |

## Kapan boleh disebut sesuai standar industri

Sebutan itu baru dipakai untuk versi 1.0, setelah tiga hal ini selesai:

1. Butir 5 sampai 11, 14 sampai 17, 20, 22, dan 24 sampai 26, serta bagian otomatis dari butir 12 dan 21, diperiksa dengan uji otomatis pada setiap usulan perubahan.
2. Butir lainnya diperiksa orang.
3. Satu orang yang tidak ikut membuat programnya memeriksa ulang semua butir sebelum rilis.

Kalimatnya selalu menyebutkan versi aturan dan tanggal pemeriksaannya, misalnya: "Versi 1.0 mengikuti aturan MCP versi 28 Juli 2026 dan memenuhi 26 butir di halaman ini. Pemeriksaannya dilakukan sendiri pada [tanggal], tanpa sertifikat."

Versi aturan berikutnya direncanakan terbit 30 Maret 2027 ([sumber 2](08-sumber.md)). Setelah itu, butir 5 sampai 10 diperiksa lagi sebelum sebutan itu dipakai untuk versi baru.

## Asal butir-butirnya

- Aturan MCP mewajibkan butir 6, 7, 8, dan 17, serta sebagian dari butir 5, 9, 15, dan 21 ([sumber 3, 4, 5](08-sumber.md)). Butir 10 dan urutan daftar di butir 9 berupa anjuran ([sumber 3, 6](08-sumber.md)). Angka 200 di butir 17 dipilih untuk proyek ini.
- Panduan bersama menjadi dasar butir 2, 11, 12, 13, 21, dan 22, bagian celah keamanan di butir 3, bagian kata sandi di butir 18, serta cara mengerjakan butir 15 ([sumber 8, 9, 12, 13](08-sumber.md)).
- Butir 24 sampai 26, serta tambahan di butir 2, 11, dan 12, diambil dari peninjauan atas 26 nama di sebuah daftar MCP buatan Indonesia pada 31 Desember 2026. Dua kekurangan yang terlihat di sana adalah halaman, kode, atau program milik pembuatnya yang saling bertentangan (7 dari 26) dan keterangan yang mendorong asisten AI atau pemakainya ke arah yang salah (5 dari 26).
- Butir lainnya, termasuk semua angka batasnya, dipilih untuk proyek ini. Butir 19 memakai kemampuan yang disediakan GitHub ([sumber 14, 15](08-sumber.md)).

## Yang tidak dikejar

Hal-hal berikut baik, tetapi tidak perlu untuk kelompok kecil: kelulusan penuh di rangkaian uji resmi MCP (banyak ujinya memanggil alat contoh yang tidak ada di program ini), penerbitan paket di PyPI, pendaftaran di MCP Registry, pemasangan sekali klik, satu *server* bersama di internet, lencana OpenSSF, dan pelacakan kinerja.
