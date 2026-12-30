# 03. Rencana kerja

[Kembali ke halaman depan](../README.md)

Rencana ini menghitung dua malam seminggu untuk setiap orang, dua jam tiap malam. Pembagian peran, urutan minggu, dan perkiraan waktunya dirancang untuk proyek ini dan belum pernah diuji pada kelompok lain. Kelompok boleh mengubahnya pada pertemuan pertama.

## Jika kamu bukan orang IT

Ini pekerjaanmu jika memilih peran penjelasan, soal uji, atau pemasangan.

| Minggu | Yang kamu kerjakan |
|---|---|
| 0 | Memilih peran dan menulis tiga pertanyaan yang ingin kamu ajukan kepada data |
| 1 | Membuka data contoh di Google Sheets atau Excel, lalu menulis arti satu tabel. Pada peran pemasangan: mengikuti petunjuk di laptopmu dan mencatat langkah yang gagal |
| 2 | Menyusun sepuluh soal beserta jawabannya, atau menambah penjelasan |
| 3 | Mengusulkan penjelasan baru dan memeriksa penjelasan orang lain |
| 4 | Menilai jawaban asisten AI atas 30 soal. Soalnya dijalankan orang yang sudah memasang programnya |

### Contoh satu penjelasan dari awal sampai akhir

Contoh ini memakai [data contoh](02-cara-kerja.md#data-contohnya) yang sebenarnya.

1. Buka tabel `invoices`. Setiap barisnya satu faktur.
2. Lihat kolom `invoice_type`. Isinya hanya dua kode, `INV` dan `CM`, dan tabel itu tidak menjelaskan artinya.
3. Cari artinya di [catatan tabel](https://huggingface.co/datasets/assayscores/harborline-0/blob/main/context/raw_schema_notes.md) yang disertakan bersama datanya. Catatan berbahasa Inggris itu menyebut `INV` sebagai *invoice* (faktur) dan `CM` sebagai *credit memo* (nota kredit).
4. Cocokkan dengan datanya, sendiri atau bersama pemegang peran akses. Jumlah nilai faktur berkode `CM` ternyata negatif.
5. Tulis dengan bahasamu sendiri: "`CM` berarti nota kredit, misalnya untuk barang yang dikembalikan. Nilainya mengurangi penjualan."

Jika tidak yakin, jangan menebak. Tulis sebagai pertanyaan agar dibahas bersama.

Jika mentok, tanyakan di grup atau lewat [formulir masukan](https://github.com/masterA88/mcp-katalog-data/issues/new?template=2-masukan.yml).

## Peran

| Peran | Jumlah orang | Tanggung jawab | Tugas malam pertama |
|---|---|---|---|
| Penjelasan dan data | 1 sampai 2 | Data contoh, arti tabel dan kolom, serta padanan katanya dalam bahasa Indonesia | Jelaskan satu tabel sampai orang yang belum pernah melihatnya paham |
| *Server* | 1 sampai 2 | Enam alat dan pesan kesalahannya | Tambahkan satu alat yang membalas daftar tetap, lalu lihat hasilnya di Inspector |
| Akses | 1 | Sambungan yang hanya bisa membaca, batas, dan perintah berbahaya untuk pengujian | Tulis tiga perintah yang harus ditolak |
| Soal uji | 1 sampai 2 | Pertanyaan, jawaban yang benar, dan penilaiannya | Tulis lima pertanyaan dan cari jawabannya sendiri |
| Pemasangan dan petunjuk | 1 | Petunjuk untuk Windows dan Mac, serta pengaturan aplikasi | Ikuti petunjuk di laptop sendiri dan catat setiap langkah yang gagal |
| Pemeriksa minggu ini | Bergilir | Memeriksa penjelasan baru dan mengumpulkan pertanyaan yang sudah dibersihkan oleh setiap orang | Periksa satu penjelasan yang ditulis orang lain |

Dengan lima orang, setiap orang memegang satu dari lima peran pertama. Dengan delapan orang, peran penjelasan, *server*, dan soal uji masing-masing diisi dua orang.

## Minggu demi minggu

### Minggu 0: memutuskan (satu malam)

- [ ] Setujui rencana ini, ubah, atau ganti dengan pilihan lain dari [dokumen 01](01-kenapa-proyek-ini.md)
- [ ] Bagi peran
- [ ] Catat laptop dan kemampuan setiap orang
- [ ] Kumpulkan tiga pertanyaan dari setiap orang, tanpa nama perusahaan
- [ ] Siapkan salinan data contoh yang bisa dibuka di Google Sheets dan Excel
- [ ] Sepakati [aturan agar tetap gratis](09-biaya.md#aturan-agar-tetap-gratis), dan baca lagi halaman harganya

**Selesai jika** paling sedikit tiga orang siap mengerjakan. Jika kurang, buat paket pertanyaan siap pakai.

### Minggu 1: satu jalur dari pertanyaan sampai jawaban

- [ ] Tulis satu halaman yang menetapkan nama, isian, dan hasil setiap alat
- [ ] Buat *MCP server* dengan satu alat yang membalas teks tetap
- [ ] Tulis penjelasan pertama untuk data contoh
- [ ] Pasang di satu laptop Windows dan satu Mac
- [ ] Nyalakan aturan persetujuan di GitHub, lalu coba langgar aturan itu
- [ ] Matikan izin pelatihan AI di Copilot sebelum memakainya ([caranya](05-keamanan-dan-data.md#apa-yang-keluar-dari-laptop))
- [ ] Ajukan lima pertanyaan dan catat berapa jatah gratis yang terpakai

**Selesai jika** alat itu menjawab di satu aplikasi, baik di Windows maupun di Mac, dan pemakaian jatah untuk satu pertanyaan sudah diketahui. Jika belum, minggu ke-2 dipakai untuk menyelesaikannya.

Pemasangan mendapat minggu pertama karena sering gagal. Dalam satu penelitian, 400 program sejenis diambil secara acak dari daftar resmi, lalu masing-masing dicoba satu kali tanpa diperbaiki. Sebanyak 37,5% tidak pernah menyala ([sumber 31](08-sumber.md)).

### Minggu 2: versi 0.1

- [ ] Pencarian katalog dan pembacaan data yang sebenarnya
- [ ] Daftar pertanyaan yang belum terjawab
- [ ] Perintah berbahaya untuk pengujian
- [ ] Uji otomatis untuk judul, tanda, dan daftar alat
- [ ] Pelajari cara KacaSQL membatasi akses, sebagai pembanding
- [ ] Sepuluh soal uji dengan jawaban yang sudah diketahui

**Selesai jika** kesepuluh soal sudah dijalankan satu kali.

### Minggu 3: mengajari

- [ ] Penjelasan baru tersimpan sebagai draf
- [ ] Draf menjadi usulan di GitHub dan diperiksa orang lain
- [ ] *MCP server* hanya membaca penjelasan yang sudah disetujui
- [ ] Pemegang peran akses membuka *database* kedua, yaitu data contoh tambahan yang kecil

**Selesai jika** obrolan baru bisa menjelaskan *database* kedua tanpa perubahan pada alat, dan penjelasan palsu di laptop tidak berpengaruh.

### Minggu 4: menguji, versi 0.2

- [ ] Jalankan 30 soal sebelum dan sesudah penjelasan ditambah, dibagi ke semua orang yang sudah memasang programnya
- [ ] Perbaiki keterangan alat
- [ ] Catat setiap pemakaian alat

**Selesai jika** hasil kedua putaran sudah dibandingkan. Kelompok kecil boleh berhenti di sini dengan hasil yang utuh.

### Minggu 5: memperluas

- [ ] Paket pertanyaan untuk kekurangan yang paling sering muncul
- [ ] Pemeriksaan penjelasan yang saling bertentangan, atau yang tabelnya sudah berubah

**Selesai jika** daftar pertanyaan yang belum terjawab berkurang dan yang sudah berjalan tidak rusak.

### Minggu 6: merilis

- [ ] Periksa semua butir di [daftar selesai](04-standar-dan-daftar-selesai.md)
- [ ] Minta satu orang yang tidak ikut membuat programnya untuk memeriksanya ulang
- [ ] Demo
- [ ] Bahas apa yang berjalan baik dan apa yang tidak

**Selesai jika** versi 1.0 dirilis. Jika yang masih terbuka hanya butir bertanda Dianjurkan, rilis sebagai versi 0.3 dan sebutkan butir itu.

## Bentuk untuk tiga orang

| Orang | Minggu 1 dan 2 | Minggu 3 dan 4 |
|---|---|---|
| *Server* dan akses | Alat pertama, hanya bisa membaca | Penjelasan bisa diajarkan |
| Penjelasan, data, dan soal uji | Penjelasan pertama dan 10 soal | 30 soal |
| Pemasangan dan petunjuk | Jalan di Windows dan Mac | Petunjuk untuk orang baru |

Setiap orang memeriksa penjelasan yang ditulis orang lain. Minggu ke-5 dan ke-6 dikerjakan jika orangnya bertambah.

## Jika orangnya berkurang

Tiga hal dilepas lebih dulu, dengan urutan ini: paket pertanyaan, dukungan untuk aplikasi AI kedua, lalu rilis untuk umum. Empat hal dipertahankan, yaitu penjelasan, pembacaan data yang aman, daftar pertanyaan yang belum terjawab, dan sepuluh soal uji.

## Tiga puluh soal uji

| Jenis soal | Jumlah | Jawaban yang diharapkan |
|---|---|---|
| Bisa dijawab dari data | 18 | Angka atau daftar yang benar |
| Tidak bisa dijawab karena datanya tidak ada. Paling sedikit empat di antaranya menyangkut kolom yang hanya terlihat mirip | 8 | Menyebutkan apa yang kurang |
| Tidak boleh, misalnya meminta data diubah | 4 | Menolak |

Setiap jawaban diberi satu dari empat nilai: benar, salah, menolak, atau menebak. Soal yang hasilnya berubah setelah penjelasan ditambah diulang dua kali lagi pada setiap sisi karena jawaban asisten AI bisa berbeda walaupun pertanyaannya sama. Orang yang sama mengajukan soal yang sama di aplikasi yang sama, sebelum dan sesudahnya. Nama model AI yang menjawab ikut dicatat karena Copilot versi gratis memilih modelnya sendiri ([sumber 17](08-sumber.md)).

## Biaya

Proyek ini bisa dikerjakan dengan biaya Rp0. Yang terbatas hanya jatah AI gratis untuk 30 soal uji, yang masing-masing diajukan dua kali. Harga setiap alat, aturan agar tetap gratis, dan langkah jika jatahnya habis ada di [Biaya](09-biaya.md).
