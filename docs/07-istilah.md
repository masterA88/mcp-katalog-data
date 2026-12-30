# 07. Istilah

[Kembali ke halaman depan](../README.md)

## Tentang asisten AI

| Istilah | Artinya |
|---|---|
| Asisten AI | Aplikasi yang bisa diajak mengobrol dan membantu mengerjakan sesuatu, misalnya ChatGPT, Claude, atau GitHub Copilot |
| Model AI | Mesin di balik asisten AI yang menyusun jawabannya. Satu aplikasi bisa memakai beberapa model |
| MCP | Singkatan dari *Model Context Protocol*, aturan terbuka tentang cara asisten AI memakai alat dan data dari luar |
| *MCP server* | Program yang menyediakan alat dan data untuk asisten AI menurut aturan MCP. Di proyek ini, programnya berjalan di laptop masing-masing |
| Alat (*tool*) | Satu kemampuan yang disediakan *MCP server*, misalnya mencari di katalog |
| Inspector | Aplikasi resmi untuk mencoba *MCP server* tanpa asisten AI |
| Perintah tersembunyi (*prompt injection*) | Kalimat di dalam data atau penjelasan yang sebenarnya ditujukan untuk memerintah asisten AI |
| Jatah gratis | Batas pemakaian aplikasi AI tanpa membayar |
| Menebak | Menjawab dari hal yang hanya terlihat mirip tanpa mengatakan bahwa datanya tidak ada |

## Tentang katalog

| Istilah | Artinya |
|---|---|
| Katalog | Kumpulan penjelasan tentang arti data yang sudah disetujui |
| Penjelasan | Satu catatan pendek tentang arti satu tabel atau satu kolom |
| Draf | Penjelasan yang belum disetujui. Obrolan lain belum memakainya |
| Pemeriksa | Orang yang membaca draf, lalu menyetujui atau menolaknya. Pemeriksa selalu orang lain, bukan penulisnya |
| Soal uji | Pertanyaan yang jawabannya sudah diketahui, dipakai untuk menilai asisten AI |
| Paket pertanyaan | Kumpulan pertanyaan yang sering muncul, masing-masing dengan cara hitung yang sudah ditetapkan |

## Tentang data

| Istilah | Artinya |
|---|---|
| *Database* | Tempat data disimpan secara teratur, biasanya berupa kumpulan tabel |
| Tabel, kolom, dan baris | Seperti di *spreadsheet*: satu tabel berisi baris data, dan setiap kolom menyimpan satu jenis keterangan |
| *Query* | Pertanyaan ke *database* yang ditulis dalam bahasa komputer |
| SQL | Bahasa yang umum dipakai untuk menulis *query* |
| Hanya baca (*read-only*) | Bisa dilihat, tetapi tidak bisa diubah |
| DuckDB | Program *database* kecil yang menyimpan data dalam satu *file* |
| Data contoh | Data buatan yang dipakai proyek ini untuk berlatih |
| Data buatan | Data yang dikarang untuk latihan, bukan milik orang atau perusahaan sungguhan |
| Retur | Barang yang dikembalikan pembeli |

## Istilah komputer sehari-hari

| Istilah | Artinya |
|---|---|
| *File* | Satu dokumen di komputer, misalnya satu foto atau satu lembar Excel |
| Folder | Tempat mengelompokkan *file* |
| *Browser* | Aplikasi untuk membuka situs, misalnya Chrome atau Safari |
| *Server* | Program atau komputer yang melayani permintaan program lain. Di proyek ini, artinya program kecil di laptopmu |
| Unduh dan unggah | Unduh: mengambil dari internet ke komputermu. Unggah: mengirim dari komputermu ke internet |

## Tentang GitHub dan pembuatan program

| Istilah | Artinya |
|---|---|
| GitHub | Situs untuk menyimpan *file* proyek, mencatat setiap perubahannya, dan bekerja bersama |
| Repositori | Satu proyek di GitHub, lengkap dengan riwayat perubahannya. Halaman ini bagian dari sebuah repositori |
| *Issue* | Catatan, pertanyaan, atau laporan di sebuah repositori yang bisa dibalas orang lain |
| *Pull request* | Usulan perubahan. Orang lain bisa membaca, mengomentari, dan menyetujuinya sebelum perubahan itu berlaku |
| Cabang utama (*main branch*) | Versi resmi isi repositori. Usulan yang disetujui masuk ke sini |
| Python | Bahasa pemrograman yang akan dipakai untuk membuat program ini |
| VS Code | Aplikasi gratis untuk menulis program. GitHub Copilot bisa dipakai di dalamnya |
| Versi 0.1, 0.2, dan 1.0 | Nomor rilis. Angka di bawah 1.0 berarti programnya masih percobaan |
| Rilis | Membagikan satu versi program agar bisa dipakai orang lain |
| Uji otomatis | Pemeriksaan yang dijalankan komputer setiap kali program berubah |
| Skrip | Program pendek untuk satu tugas |
| SDK | Kumpulan alat resmi untuk membuat program yang mengikuti satu aturan, misalnya MCP |
| *Commit* | Menyimpan satu perubahan di riwayat repositori |
| Lisensi | Izin tertulis tentang apa yang boleh dilakukan orang lain dengan isi repositori |
