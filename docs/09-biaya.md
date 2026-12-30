# 09. Biaya

[Kembali ke halaman depan](../README.md)

**Proyek ini bisa dikerjakan dengan biaya Rp0.** Semua alat yang wajib dipakai gratis dan tidak meminta kartu pembayaran. Harga dan batasnya dicek ke halaman resmi pada 31 Desember 2026.

Satu hal belum pasti, yaitu cukup atau tidaknya jatah AI gratis untuk pengujian. Jika jatahnya habis, pengujiannya menunggu atau dikurangi, dan aplikasinya menawarkan paket berbayar. Tidak ada tagihan yang muncul selama tawaran itu tidak diterima dan [aturan di bawah](#aturan-agar-tetap-gratis) diikuti.

## Yang wajib dipakai

| Kebutuhan | Yang dipakai | Harga | Batas gratisnya |
|---|---|---|---|
| Menyimpan proyek, usulan, dan persetujuan | GitHub, akun gratis | Rp0 | Repositorinya harus terbuka untuk umum ([sumber 46](08-sumber.md)) |
| Uji otomatis di Windows dan Mac | GitHub Actions | Rp0 | Tidak dibatasi untuk mesin standar di repositori terbuka ([sumber 47](08-sumber.md)) |
| Menulis program | VS Code | Rp0 | Tidak ada ([sumber 48](08-sumber.md)) |
| Asisten AI | GitHub Copilot versi gratis, di dalam VS Code | Rp0, tanpa kartu pembayaran | Ada jatah bulanan yang angkanya tidak disebutkan. Kredit tambahan tidak bisa dibeli di paket ini ([sumber 49](08-sumber.md)) |
| Bahasa pemrograman dan komponennya | Python, SDK resmi MCP, DuckDB, uv, Git, Inspector, dan Node.js yang diperlukan Inspector | Rp0 | Tidak ada. Lisensinya mengizinkan siapa pun memakai dan mengubahnya ([sumber 50](08-sumber.md)) |
| Data contoh | Harborline-0 | Rp0 | Pembuatnya harus disebutkan, sesuai lisensi CC BY 4.0 ([sumber 37](08-sumber.md)) |
| Membaca dan menghitung tabel | Google Sheets | Rp0 | 20 juta sel untuk satu dokumen ([sumber 51](08-sumber.md)). Tabel contoh terbesar berisi sekitar 748 ribu sel |
| Rapat | Google Meet | Rp0 | Rapat dengan tiga orang atau lebih berhenti setelah 60 menit ([sumber 52](08-sumber.md)), jadi rapat dua jam perlu dimulai ulang |

Program yang kita buat berjalan di laptop masing-masing. Program itu tidak memanggil model AI dan tidak membutuhkan kunci API, jadi tidak ada sewa *server* dan tidak ada biaya setiap kali dipakai.

Copilot versi gratis memakai pertanyaan dan jawabanmu untuk melatih model AI, kecuali [kamu mematikannya](05-keamanan-dan-data.md#apa-yang-keluar-dari-laptop).

## Aturan agar tetap gratis

- Jangan memasukkan kartu pembayaran di GitHub atau di aplikasi AI untuk proyek ini, termasuk untuk masa percobaan paket berbayar.
- Jangan menekan "Upgrade" ketika jatah AI habis. Di aplikasi GitHub di HP, tawaran itu dibayar lewat toko aplikasi, jadi bisa tertagih walaupun GitHub tidak menyimpan kartumu ([sumber 57](08-sumber.md)).
- Jika GitHub sudah menyimpan kartumu, jangan mengerjakan proyek ini lewat Codespaces (komputer sewaan milik GitHub) atau di salinan proyek yang kamu jadikan privat (*private*) di GitHub. Pemakaian di atas jatah gratisnya ditagih ke kartu itu ([sumber 47, 66](08-sumber.md)).
- Jika kamu memakai Copilot berbayar, buka "Billing & licensing" di pengaturan GitHub, pilih "Budgets and alerts", lalu pastikan tidak ada anggaran tambahan untuk Copilot.
- Pakai akun GitHub pribadi. Copilot versi gratis tidak tersedia untuk akun yang sudah mendapat Copilot dari kantor ([sumber 17](08-sumber.md)).
- Biarkan repositori ini terbuka. Di repositori tertutup, aturan persetujuan memerlukan paket berbayar dan uji otomatisnya dibatasi ([sumber 46](08-sumber.md)).
- Pakai mesin uji standar. Mesin yang lebih besar selalu ditagih ([sumber 47](08-sumber.md)).
- Jangan memakai kunci API berbayar, baik di program maupun di pengujian.
- Periksa harga setiap alat baru sebelum menambahkannya. Jika tidak gratis, cari gantinya.

## Jika jatah AI habis

Sebagian besar pekerjaan tidak memakai asisten AI: membuat program, uji otomatis, mencoba alat dengan Inspector, menulis penjelasan, dan memeriksa usulan. Semua itu tetap berjalan walaupun jatahnya habis.

Asisten AI hanya diperlukan untuk percobaan singkat di minggu ke-1 sampai ke-3, 30 soal uji di minggu ke-4, sepuluh soal di minggu ke-5, dan demo. Agar jatahnya cukup, simpan untuk soal uji dan jangan dihabiskan untuk menulis program. Jika tetap tidak cukup, lakukan dengan urutan ini:

1. Bagi soal ke semua orang yang sudah memasang programnya. Setiap orang punya jatah sendiri.
2. Tunggu bulan berikutnya. Jatah Copilot kembali penuh setiap tanggal 1 ([sumber 53](08-sumber.md)).
3. Pindah ke aplikasi gratis lain, yaitu Claude Desktop atau Codex ([sumber 21, 22](08-sumber.md)). Soal yang sama harus dijalankan ulang di aplikasi itu, sebelum dan sesudah penjelasan ditambah.
4. Kurangi soal dari 30 menjadi 12. Jika ini dilakukan, butir 23 di [daftar selesai](04-standar-dan-daftar-selesai.md) belum terpenuhi, jadi versinya paling tinggi 0.2.
5. Jalankan model AI di laptop yang kuat dengan Ollama, yang gratis untuk model di laptop sendiri ([sumber 54](08-sumber.md)). Jangan memilih model *cloud* karena pemakaiannya dibayar.

## Yang masih harus dipastikan

- Indonesia tidak termasuk daftar negara yang tidak boleh memakai Copilot ([sumber 58](08-sumber.md)), tetapi pendaftarannya dari Indonesia belum dicoba. Itu diperiksa di minggu ke-0, dan penggantinya ada di langkah 3.
- Paket gratis bisa berubah, jadi halaman harganya dibaca lagi sebelum minggu ke-1.
- Laptop, listrik, dan internet memakai milik masing-masing. Unduhan pertamanya besar, misalnya sekitar 260 MB untuk VS Code di Windows dan 360 MB di Mac, jadi pakai Wi-Fi.
