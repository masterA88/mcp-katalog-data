# Katalog data yang bisa diajari

Proyek bersama study club untuk membuat katalog berisi arti data agar asisten AI bisa menjawab pertanyaan tentang data tanpa menebak.

> **Status per 31 Desember 2026: rencana.** Belum ada program yang bisa dipasang. Semua isi di sini masih usulan, dan keputusan akhirnya diambil bersama pada pertemuan pertama.

Penulis: Hilmi, https://master-hilmi.vercel.app/

Halaman ini bisa dibaca tanpa latar belakang IT dan sudah cukup untuk memahami proyeknya. Istilah yang asing dijelaskan di [daftar istilah](docs/07-istilah.md).

## Masalahnya

Sebuah toko menyimpan data barang yang dikembalikan pembeli. Di tabelnya ada kolom bernama `sts`, dan isinya kode seperti `R2`. Orang gudang tahu artinya: barang sudah diterima gudang. Asisten AI tidak tahu karena arti kode itu tidak pernah ditulis di mana pun.

Ketika seseorang bertanya, "Berapa barang yang sudah diterima gudang?", asisten AI akan menebak atau menjawab "maaf, saya tidak tahu". Seseorang bisa menjelaskan arti `R2` di obrolan itu, tetapi penjelasannya biasanya hilang ketika obrolan baru dimulai. Besoknya, orang lain menemui masalah yang sama.

## Yang akan kita buat

Kita akan membuat sebuah katalog, yaitu kumpulan penjelasan singkat tentang arti tabel dan kolom. Asisten AI membacanya sebelum menjawab, dan siapa pun boleh mengusulkan penjelasan baru.

<img src="docs/gambar/alur-katalog.png" width="620" alt="Alur katalog. Orang bertanya, lalu asisten AI mencari di katalog. Jika penjelasannya ada, ia menjawab. Jika belum ada, pertanyaannya dicatat, orang yang tahu menjelaskan, orang lain memeriksa, lalu penjelasan itu masuk ke katalog.">

1. Seseorang bertanya tentang data kepada asisten AI.
2. Asisten AI mencari penjelasannya di katalog. Jika ada, ia menjawab.
3. Jika belum ada, ia menyebutkan apa yang kurang dan mencatat pertanyaannya.
4. Orang yang tahu menuliskan penjelasannya. Penjelasan itu disimpan sebagai draf.
5. Orang lain memeriksa draf itu. Jika disetujui, penjelasannya masuk ke katalog dan dipakai di obrolan berikutnya, siapa pun yang bertanya.

Hasilnya kira-kira seperti ini. Contoh toko dan obrolan ini karangan.

Sebelum diajari:

> **Kamu:** Berapa retur yang sudah diterima gudang?
>
> **Asisten AI:** Ada tabel `retur` dengan kolom `sts`, tetapi arti kodenya belum dijelaskan. Pertanyaan ini saya catat. Jika kamu tahu artinya, tuliskan di sini.

Setelah penjelasannya disetujui:

> **Kamu:** Berapa retur yang sudah diterima gudang?
>
> **Asisten AI:** Ada 12 retur. Saya menghitung yang berkode `R2`. Menurut katalog, `R2` berarti retur sudah diterima gudang.

Di antara asisten AI dan data ada sebuah program kecil yang menjadi perantara. Program itu berjalan di laptopmu dan disebut *MCP server*. MCP, singkatan dari *Model Context Protocol*, adalah aturan bersama agar bermacam-macam aplikasi AI bisa memakai perantara yang sama. Program perantara dan katalognya kita buat bersama. Untuk asisten AI-nya, rencana ini memakai GitHub Copilot di aplikasi VS Code di laptop, bukan aplikasi ChatGPT di HP.

## Siapa yang bisa ikut

Semua orang. Tiga peran pertama tidak menuntut kemampuan membuat program.

| Peran | Yang dikerjakan | Yang perlu kamu bisa |
|---|---|---|
| Penjelasan dan data | Menulis arti tabel dan kolom dengan bahasa yang mudah dipahami | Membaca tabel seperti di Google Sheets atau Excel |
| Soal uji | Menyusun pertanyaan beserta jawaban yang benar untuk menilai asisten AI | Menghitung dari tabel, misalnya di Google Sheets atau Excel. Di kelompok tiga orang, peran ini juga memasang aplikasinya |
| Pemasangan dan petunjuk | Mencoba memasang di Windows atau Mac, lalu menulis petunjuknya | Memasang aplikasi di laptop |
| Akses | Mengatur agar data hanya bisa dibaca dan tidak bisa diubah | SQL, bahasa untuk bertanya kepada data |
| *Server* | Membuat program perantaranya | Python, bahasa pemrograman |

Semua peserta juga bergiliran memeriksa penjelasan yang ditulis orang lain. Tidak ada orang yang memeriksa tulisannya sendiri, dan penulis soal uji baru ikut memeriksa setelah semua soalnya selesai.

Yang perlu disiapkan:

- **Waktu:** dua malam seminggu, dua jam tiap malam, selama empat sampai enam minggu, ditambah satu malam pembuka. Jumlahnya 9 sampai 13 malam. Ikut sebagian juga boleh.
- **Perangkat:** laptop. Peran penjelasan dan soal uji cukup dengan Google Sheets, yang gratis, atau Excel. Memasang programnya hanya perlu dilakukan peran lain, dan jangan di laptop yang menyimpan data penting, misalnya data kantor, pelanggan, atau murid. Mengisi formulir dan memberi masukan bisa dari HP.
- **Biaya:** Rp0 untuk semua alat wajibnya, dan tidak ada yang meminta kartu pembayaran. Internetnya memakai kuota masing-masing. Rinciannya ada di [Biaya](docs/09-biaya.md).

Tiga orang sudah cukup untuk memulai.

## Rencana singkat

| Minggu | Hasil di akhir minggu |
|---|---|
| 0, satu malam | Rencana disetujui atau diganti, peran terbagi, dan setiap orang membawa tiga pertanyaan |
| 1 | Asisten AI bisa memakai program perantara yang paling sederhana, di Windows dan di Mac |
| 2 | Percobaan pertama (versi 0.1): asisten AI mencari di katalog, membaca data contoh, dan mencatat pertanyaan yang belum terjawab |
| 3 | Katalog bisa diajari, dan penjelasan baru harus disetujui orang lain |
| 4 | Percobaan kedua (versi 0.2): jawaban asisten AI dibandingkan sebelum dan sesudah katalog diisi, dengan 30 soal uji |
| 5 dan 6 | Jika orangnya cukup: pertanyaan yang sering muncul disiapkan cara menjawabnya, lalu programnya dibagikan untuk umum |

Rinciannya, termasuk [pekerjaan minggu demi minggu untuk orang non-IT](docs/03-rencana-kerja.md#jika-kamu-bukan-orang-it), ada di rencana kerja.

## Aturan sejak hari pertama

Halaman ini terbuka untuk umum. Semua yang ditulis di sini bisa dibaca siapa saja, termasuk komentar dan jawaban formulir, dan salinannya mungkin tetap ada walaupun sudah dihapus. Karena itu:

- Jangan menulis nama kantor, nama tabel di kantor, angka asli, atau data orang.
- Jangan menulis kata sandi atau kunci akses.
- Pakai hanya [data contoh](docs/02-cara-kerja.md#data-contohnya) yang disediakan proyek ini.

## Cara ikut

1. Jika belum punya akun GitHub, buat di [github.com/signup](https://github.com/signup). Akunnya gratis dan halamannya berbahasa Inggris. Nama akunmu akan terlihat umum, jadi pakai nama samaran jika mau.
2. Buka [formulir "Saya mau ikut"](https://github.com/masterA88/mcp-katalog-data/issues/new?template=1-mau-ikut.yml). Jika GitHub memintamu masuk, masuk dulu, lalu buka lagi tautan ini.
3. Jawab pertanyaannya, lalu tekan tombol hijau di bawah formulir.

Tidak ingin membuat akun? Balas "ikut" di grup tempat kamu menerima tautan ini, atau kepada orang yang mengirimkannya. Tanpa akun, kamu bisa berdiskusi dan menitipkan penjelasan atau soal lewat orang lain. Akun tetap diperlukan untuk mengusulkan dan memeriksa penjelasan sendiri.

Jika ada bagian yang tidak jelas atau keliru, tulis di [formulir masukan](https://github.com/masterA88/mcp-katalog-data/issues/new?template=2-masukan.yml). Cara lain untuk membantu ada di [panduan ikut](CONTRIBUTING.md).

## Dokumen lain

Buka jika kamu ingin tahu rinciannya.

| Dokumen | Isinya | Untuk |
|---|---|---|
| [06. Tanya jawab](docs/06-tanya-jawab.md) | Pertanyaan yang mungkin kamu punya sebelum ikut | Semua orang |
| [07. Istilah](docs/07-istilah.md) | Arti istilah | Semua orang |
| [03. Rencana kerja](docs/03-rencana-kerja.md) | Siapa mengerjakan apa, minggu demi minggu | Semua orang |
| [09. Biaya](docs/09-biaya.md) | Harga setiap alat, dan aturan agar proyek ini tetap gratis | Semua orang |
| [05. Keamanan dan data](docs/05-keamanan-dan-data.md) | Cara data, laptop, dan persetujuan dijaga | Semua orang yang ikut |
| [01. Kenapa proyek ini](docs/01-kenapa-proyek-ini.md) | Pilihan lain yang dibandingkan, dan bukti bahwa caranya berguna | Yang ingin tahu alasannya |
| [02. Cara kerja](docs/02-cara-kerja.md) | Bagian-bagiannya dan perjalanan satu penjelasan | Yang ingin tahu cara kerjanya |
| [04. Standar dan daftar selesai](docs/04-standar-dan-daftar-selesai.md) | Standar industri, dan kapan proyek ini boleh disebut selesai | Pembuat program |
| [08. Sumber](docs/08-sumber.md) | Asal setiap angka dan aturan | Yang ingin memeriksa |

## Lisensi

Isi repositori ini memakai [lisensi MIT](LICENSE). Siapa pun boleh memakai, menyalin, dan mengubahnya asalkan menyertakan pemberitahuan hak cipta dan teks lisensinya. Tulisan yang kamu sumbangkan memakai lisensi yang sama. Data contoh punya lisensi sendiri dan belum disertakan di sini.
