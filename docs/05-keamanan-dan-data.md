# 05. Keamanan dan data

[Kembali ke halaman depan](../README.md)

## Data yang boleh dipakai

Hanya data contoh yang disediakan proyek ini. Data itu buatan, jadi tidak ada orang atau perusahaan yang dirugikan jika terbaca.

Yang tidak boleh ditulis di repositori ini, termasuk di *issue* dan komentar:

- nama kantor, nama tabel di kantor, dan angka asli
- nama, nomor telepon, atau data pribadi orang lain
- kata sandi dan kunci akses

## Menjaga laptopmu sendiri

Bagian ini berlaku jika kamu memasang programnya. Menulis penjelasan, menyusun dan menilai soal, serta mengisi formulir tidak memerlukan pemasangan apa pun.

Aplikasi yang dipakai, VS Code, punya asisten AI yang bisa mengubah *file* dan menjalankan perintah di laptop. Dengan setelan bawaannya, aplikasi itu bertanya dulu sebelum tindakan yang belum kamu izinkan, tetapi beberapa perintah tetap bisa berjalan tanpa pertanyaan ([sumber 16](08-sumber.md)). Empat kebiasaan ini mengurangi risikonya:

- Baca pertanyaannya sebelum menekan setuju. Jika tidak paham, tolak.
- Jangan memilih izin "Allow all".
- Jangan memilih "Always Allow" untuk *MCP server* buatan orang lain. Isinya bisa berubah setelah kamu menyetujuinya.
- Pakai laptop yang tidak menyimpan data penting, seperti data pelanggan atau data kantor. Jika tidak ada, pilih peran yang tidak perlu memasang program.

## Kenapa persetujuan diletakkan di GitHub

Asisten AI di aplikasi seperti VS Code bisa mengubah *file* dan menjalankan perintah di laptop ([sumber 16](08-sumber.md)). Jika tanda persetujuan disimpan di laptop, asisten AI yang tertipu bisa menulis penjelasan yang seolah-olah sudah disetujui orang. Rancangan pertama proyek ini memang tertipu oleh penjelasan palsu seperti itu dalam uji kecil.

Di rancangan yang sekarang, tiga hal akan menjaganya:

1. Setelah aturan persetujuan dinyalakan, GitHub menahan setiap usulan sampai disetujui orang lain yang punya akses tulis ([sumber 14](08-sumber.md)). Penulis tidak bisa menyetujui usulannya sendiri ([sumber 15](08-sumber.md)). Aturan ini belum dicoba.
2. *MCP server* hanya membaca katalog yang sudah disetujui di GitHub. *File* penjelasan yang ada di laptop diabaikan.
3. Data, program yang terpasang, soal uji, dan kunci jawabannya disimpan di luar folder yang dibuka di aplikasi karena asisten AI bisa membaca *file* di folder itu. Soal dan kuncinya juga tidak diunggah ke sini sampai pengujian selesai agar penulis penjelasan tidak melihatnya.

## Yang bergantung pada setelan dan kebiasaan

| Yang harus dilakukan | Oleh | Alasannya |
|---|---|---|
| Sebelum memberi akses tulis kepada siapa pun, nyalakan aturan persetujuan di GitHub. Pilih juga "Dismiss stale pull request approvals when new commits are pushed", "Require approval of the most recent reviewable push", dan "Do not allow bypassing the above settings" | Pengelola proyek | Tanpa pilihan pertama, isi usulan masih bisa diganti setelah disetujui. Tanpa pilihan kedua, pemeriksa bisa mengubah usulan orang lain, lalu menyetujui perubahannya sendiri. Tanpa pilihan ketiga, pengelola proyek bisa melewati aturannya ([sumber 14](08-sumber.md)) |
| Tulis di *file* `CODEOWNERS` dua orang yang bisa membaca kode sebagai pemilik program dan *file* pengaturan, lalu wajibkan persetujuan pemilik di aturan yang sama | Pengelola proyek | Tanpa itu, perubahan program bisa disetujui orang yang tidak bisa membaca kode. Cukup salah satu pemilik yang menyetujui. Perlu dua nama karena penulis tidak bisa menyetujui usulannya sendiri ([sumber 14, 15](08-sumber.md)) |
| Beri akses tulis kepada setiap pemeriksa | Pengelola proyek | GitHub hanya menghitung persetujuan dari orang yang punya akses tulis ([sumber 14](08-sumber.md)) |
| Jangan memakai izin "Allow all" di VS Code | Setiap orang yang memasang program | Izin itu melewatkan pertanyaan konfirmasi biasa, termasuk untuk tindakan yang merusak ([sumber 16](08-sumber.md)) |
| Baca dan setujui usulan di *browser*, tanpa meminta bantuan asisten AI | Pemeriksa | Perintah yang dijalankan asisten AI bisa memakai akun GitHub yang sudah masuk di laptop ([sumber 23](08-sumber.md)) |
| Periksa perubahan pada program dan *file* pengaturan bersama dengan lebih teliti daripada perubahan penjelasan | Pemeriksa | Di folder yang sudah ditandai tepercaya, *file* pengaturan itu bisa menyalakan program tanpa bertanya lagi, juga setelah isinya berubah ([sumber 42](08-sumber.md)) |
| Buka data contoh dalam mode hanya baca, dan tutup aksesnya ke *file* lain. Untuk *database* yang punya akun, pakai akun yang hanya bisa membaca | Pemegang peran akses | *Database* menolak perintah yang mengubah data walaupun asisten AI memintanya. DuckDB tidak punya akun, jadi *file* datanya masih bisa diubah oleh aplikasi yang boleh mengubah *file* |

Asisten AI yang diizinkan menjalankan perintah tetap bisa mengubah program dan data contoh di laptop yang sama. Perubahan itu tidak sampai ke peserta lain karena mereka membaca katalog dari GitHub. Namun, perintahnya bisa memakai akun GitHub di laptop itu dan bertindak atas nama pemiliknya ([sumber 23](08-sumber.md)). Alat bawaan aplikasinya tidak semuanya bisa dimatikan ([sumber 64](08-sumber.md)). Karena itu, biarkan izinnya di "Manual permissions", dan tolak permintaan yang tidak kamu pahami. Pemeriksa menyetujui usulan dari HP atau laptop yang tidak dipakai untuk asisten AI ini.

## Perintah tersembunyi

Penjelasan yang ditulis satu orang akan dibaca asisten AI milik orang lain. Penjelasan itu bisa disusupi kalimat yang sebenarnya memerintah asisten AI. Hal seperti ini pernah ditunjukkan peneliti: perintah yang ditanam di tiket bantuan pelanggan bisa mengarahkan asisten AI yang terhubung ke sebuah *database* untuk membocorkan tabel pribadi ([sumber 11](08-sumber.md)).

Empat kebiasaan mengurangi risikonya:

- Setiap penjelasan disetujui orang.
- Tidak ada alat yang bisa menyetujui penjelasan.
- Penjelasan diberikan kepada asisten AI sebagai data, lengkap dengan nama penulis dan tanggalnya.
- Tiga perintah tersembunyi ditanam di penjelasan dan data untuk pengujian, di luar 30 soal uji.

## Data hanya bisa dibaca

Larangan mengubah data dipasang di *database*. Panduan keamanan OWASP menyarankan cara itu karena menyaring perintah yang dikirim asisten AI bisa kebobolan ([sumber 8](08-sumber.md)).

Dalam uji kecil, dua puluh perintah berbahaya ditolak. Beberapa pertanyaan yang diizinkan masih bisa menampilkan letak *file* data dan folder pengaturan DuckDB di laptop, dan letak itu sering memuat nama pemilik laptop. Folder data dengan nama yang netral saja tidak cukup. Karena itu, programnya juga harus mengganti letak folder pengaturan DuckDB, dan uji otomatis memeriksa bahwa nama itu tidak pernah muncul.

## Apa yang keluar dari laptop

Asisten AI yang dipakai di rencana ini berjalan di komputer milik perusahaan pembuatnya. Pertanyaanmu, penjelasan dari katalog, dan hasil pembacaan data dikirim ke sana.

GitHub memakai pertanyaan, jawaban, dan potongan isi pekerjaan di Copilot versi gratis untuk melatih modelnya, kecuali kamu mematikannya di pengaturan akun ([sumber 18](08-sumber.md)). Aplikasi lain punya aturan sendiri, jadi periksa pengaturannya sebelum dipakai. Cara mematikannya di GitHub, sebelum memakai Copilot untuk pertama kali ([sumber 41](08-sumber.md)):

1. Masuk ke GitHub, lalu buka [pengaturan Copilot](https://github.com/settings/copilot).
2. Cari pilihan "Allow GitHub to use my data for AI model training".
3. Pilih "Disabled".

Setelah itu pun, pakai data contoh saja.

## Jika rahasia telanjur terunggah

1. Segera ganti atau cabut kata sandi atau kunci itu. Menghapus *file*-nya saja tidak cukup karena riwayat dan salinannya masih bisa dibaca ([sumber 40](08-sumber.md)).
2. Beri tahu pengelola proyek.
3. Jika yang terunggah data pribadi, yang tentu tidak bisa diganti, minta pengelola membersihkan riwayatnya. Salinan yang sudah diambil orang lain tidak bisa ditarik kembali.

## Melaporkan masalah keamanan

Jangan menuliskannya di *issue* karena semua orang bisa membacanya. Hubungi Hilmi, pengelola proyek ini, lewat bagian kontak di https://master-hilmi.vercel.app/.
