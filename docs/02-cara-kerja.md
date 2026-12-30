# 02. Cara kerja

[Kembali ke halaman depan](../README.md)

## Bagian-bagiannya

Bayangkan sebuah loket arsip. Petugas di depan loket melayani orang, dan petugas arsip di belakang mengambil atau menyimpan berkas berdasarkan formulir yang ia terima.

| Bagian | Di loket arsip | Letaknya |
|---|---|---|
| Asisten AI | Petugas depan. Ia mengobrol dengan orang yang bertanya | Aplikasinya di laptop, sedangkan model AI-nya di komputer perusahaan pembuatnya |
| *MCP server* | Petugas arsip. Ia hanya bekerja jika menerima formulir | Program kecil di laptop yang sama |
| Alat (*tool*) | Jenis formulir yang tersedia | Bagian dari *MCP server* |
| Data contoh | Lemari berkas yang boleh dilihat tetapi tidak boleh diubah | Laptop |
| Katalog | Buku penjelasan yang sudah disetujui | GitHub |

<img src="gambar/letak-bagian.png" width="620" alt="Letak tiap bagian. Di laptop setiap peserta ada aplikasi asisten AI, MCP server, data contoh, draf, dan daftar pertanyaan. Di GitHub ada usulan yang diperiksa orang dan katalog yang sudah disetujui. MCP server hanya membaca katalog yang sudah disetujui.">

Satu hal tidak terlihat di gambar ini: pertanyaanmu, penjelasan dari katalog, dan hasil pembacaan data dikirim ke perusahaan pembuat asisten AI. Rinciannya ada di [Keamanan dan data](05-keamanan-dan-data.md#apa-yang-keluar-dari-laptop).

*MCP server* tidak membaca seluruh obrolan ([sumber 7](08-sumber.md)). Ia hanya menerima isian yang dikirim asisten AI ketika memakai sebuah alat. Akibatnya, penjelasan yang ditulis di obrolan tidak tersimpan dengan sendirinya. Asisten AI harus mengirimkannya lewat alat yang tepat.

## Enam alat

Nama-nama ini dipakai oleh asisten AI. Kamu tidak perlu mengetik atau menghafalnya.

| Nama alat | Gunanya | Jenis |
|---|---|---|
| `list_databases` | Menyebutkan data apa saja yang sudah dibuka | Membaca |
| `search_catalog` | Mencari tabel, kolom, dan penjelasan berdasarkan kata | Membaca |
| `describe_table` | Menampilkan isi satu tabel: nama kolom, jenisnya, dan penjelasannya | Membaca |
| `run_query` | Menjalankan satu pertanyaan ke data, dengan batas jumlah baris dan waktu. Hasilnya disertai penjelasan tentang tabel yang dipakai | Membaca |
| `propose_note` | Menyimpan penjelasan baru sebagai draf | Menulis draf |
| `report_gap` | Mencatat pertanyaan yang belum bisa dijawab | Menulis catatan |

*MCP server* tidak punya alat untuk menyetujui penjelasan. Persetujuan diberikan orang di GitHub, di luar obrolan. Asisten AI yang boleh menjalankan perintah mungkin masih bisa memakai akun GitHub di laptop itu, jadi pemeriksa mengikuti aturan di [Keamanan dan data](05-keamanan-dan-data.md#yang-bergantung-pada-setelan-dan-kebiasaan).

## Perjalanan satu penjelasan

1. Seseorang bertanya berapa retur yang sudah diterima gudang. Asisten AI memanggil `search_catalog` dan `describe_table`, lalu menemukan kolom `sts` tanpa penjelasan.
2. Asisten AI menyebutkan apa yang kurang dan memanggil `report_gap` untuk mencatat pertanyaannya.
3. Orang yang tahu menjawab di obrolan: "R2 artinya retur sudah diterima gudang." Asisten AI memanggil `propose_note`, dan penjelasan itu tersimpan sebagai draf di laptop orang tersebut.
4. Orang itu mengirim drafnya ke GitHub sebagai usulan perubahan (*pull request*), dengan skrip yang akan disediakan. Draf yang tidak dikirim tetap tinggal di laptopnya. Orang yang tidak memasang program bisa menulis usulannya langsung di halaman web GitHub.
5. Pemeriksa minggu itu membaca usulan tersebut, mencocokkannya dengan data dan penjelasan lama, lalu menyetujui atau menolaknya dengan alasan. Pemeriksa tidak boleh orang yang menulis usulan itu.
6. Ketika alatnya dipakai, *MCP server* memeriksa apakah ada katalog yang lebih baru di GitHub, lalu mengunduhnya. Obrolan berikutnya bisa membaca penjelasan baru itu setelah beberapa menit, dan programnya tidak berubah. Jika internet terputus, ia memakai katalog yang sudah dibaca sejak programnya dibuka dan menyebutkan waktunya. Jika belum ada yang dibaca, ia memberi tahu bahwa belum ada penjelasan yang bisa dipakai. Katalog itu tidak disimpan sebagai *file* di laptop karena *file* seperti itu bisa dipalsukan.

Satu penjelasan disimpan sebagai satu *file* teks kecil seperti di bawah ini. Untuk menulis penjelasan baru di GitHub, kamu cukup menyalin contoh yang sudah ada, lalu mengganti isinya. Petunjuk langkah demi langkahnya ditulis sebelum minggu ke-3, dan nama bagiannya masih bisa berubah.

```yaml
database: retur
bagian: retur.sts
penjelasan: R2 artinya retur sudah diterima gudang.
ditulis_oleh: anggota-1
tanggal: 2027-01-20
```

Nama pemeriksanya tidak ditulis di *file* itu. GitHub sudah mencatat siapa yang menyetujui dan kapan di halaman usulannya.

Daftar pertanyaan yang belum terjawab tetap di laptop dan tidak diunggah karena berisi kata-kata orang yang bertanya. Seminggu sekali, setiap orang memilih beberapa pertanyaan dari daftarnya sendiri, membersihkan isinya, lalu menuliskannya di GitHub untuk dipilih bersama.

## Ketika asisten AI tidak tahu

Jawaban yang diharapkan berisi tiga hal: data apa yang tersedia, apa yang kurang, dan tawaran untuk mencatat atau mempelajarinya. Asisten AI tidak boleh menebak dari kolom yang hanya terlihat mirip. Jawabannya juga membedakan "tidak diperiksa" dari "tidak ditemukan".

Kata-kata di keterangan alat ikut menentukan. Dalam satu pengujian dengan data contoh rumah sakit, empat model AI masing-masing diberi 195 pertanyaan yang memang tidak bisa dijawab, jadi ada 780 percakapan. Satu aturan tambahan di keterangan alat menaikkan penolakan yang tepat dari 375 menjadi 673. Jawaban benar untuk pertanyaan yang bisa dijawab tetap 292 dari 300 ([sumber 29](08-sumber.md)). Pengujian itu kecil: satu *database*, satu kali percobaan untuk setiap pertanyaan, dan tanpa model AI yang paling canggih. Penulisnya satu orang, dan ia sendiri yang menyusun pertanyaan serta aturannya.

## Yang tidak bisa diajarkan lewat obrolan

Izin membuka data tidak pernah diberikan lewat obrolan. Jika bisa, siapa pun yang bisa mengetik dapat membuka data apa pun. *Database* baru dibuka oleh orang yang berwenang, di luar obrolan, dengan akun yang hanya bisa membaca. Setelah itu barulah isinya bisa dijelaskan.

## Data contohnya

Rencananya kita memakai [Harborline-0](https://huggingface.co/datasets/assayscores/harborline-0), data buatan tentang sebuah perusahaan distributor yang tidak pernah ada. Isinya 12 tabel, antara lain pelanggan, produk, faktur, dan stok, dengan nama kolom berbahasa Inggris. Tabelnya disimpan dalam format khusus yang tidak bisa dibuka langsung di Google Sheets, Excel, atau halaman itu. Karena itu, salinan untuk Google Sheets dan Excel disiapkan sebelum minggu ke-1 ([sumber 37](08-sumber.md)).

Contoh retur dan kode `R2` di dokumen ini hanya karangan untuk menjelaskan cara kerjanya.

## Pilihan teknis (untuk pembuat program)

| Pilihan | Alasannya |
|---|---|
| Python dengan SDK resmi MCP | Dokumentasinya mencakup cara menguji dan cara menyambungkan ke aplikasi |
| DuckDB untuk data contoh | Cukup dipasang sebagai paket Python di Windows dan Mac. ClickHouse, yang dipakai sebagian kantor, tidak punya versi asli untuk Windows ([sumber 19](08-sumber.md)) |
| Data contoh Harborline-0 | Terbuka untuk umum dengan lisensi CC BY 4.0 ([sumber 37](08-sumber.md)). Menurut hitungan sendiri, 12 tabelnya berisi 206.539 baris. Paketnya juga memuat daftar istilah dan 50 pertanyaan beserta jawabannya, jadi keduanya tidak disalin ke folder proyek |
| VS Code dengan GitHub Copilot versi gratis | Satu *file* pengaturan bisa dipakai bersama ([sumber 43](08-sumber.md)). Jatah gratisnya tidak disebutkan dengan angka ([sumber 17](08-sumber.md)), jadi diukur di minggu ke-1 |
| Program berjalan di laptop masing-masing | Tidak perlu menyewa *server*, dan tidak perlu mengelola akun masuk |
| Katalog disimpan di GitHub | Riwayat perubahan, persetujuan, dan pembatalan sudah tersedia tanpa biaya |

Alasan persetujuan diletakkan di GitHub dijelaskan di [Keamanan dan data](05-keamanan-dan-data.md).
