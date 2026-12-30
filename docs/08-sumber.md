# 08. Sumber

[Kembali ke halaman depan](../README.md)

Dokumen ini untuk pembaca yang ingin memeriksa asal sebuah angka atau aturan. Nomor sumber di dokumen lain menunjuk ke daftar ini. Halaman-halaman ini dibaca pada 30 Desember 2026, kecuali nomor 27 yang dibaca pada 22 Desember 2026 dan nomor 46 sampai 66 yang dibaca pada 31 Desember 2026. Sebagian besar berbahasa Inggris. Halaman tentang paket gratis dan pengaturan aplikasi sering berubah, jadi periksa lagi sebelum minggu pertama.

## Aturan dan standar

| No. | Sumber | Dipakai untuk |
|---|---|---|
| 1 | [MCP, Versioning](https://modelcontextprotocol.io/docs/2026-07-28/learn/versioning) | Versi aturan yang berlaku |
| 2 | [Blog MCP, A more predictable release cycle](https://blog.modelcontextprotocol.io/posts/mcp-release-cycle/), 11 November 2026 | Jadwal versi berikutnya |
| 3 | [Spesifikasi MCP, Tools](https://modelcontextprotocol.io/specification/2026-07-28/server/tools) | Kewajiban tentang alat, isian, akses, dan batas pemakaian |
| 4 | [Spesifikasi MCP, Discovery](https://modelcontextprotocol.io/specification/2026-07-28/server/discover) | Kewajiban saat aplikasi tersambung |
| 5 | [Spesifikasi MCP, stdio](https://modelcontextprotocol.io/specification/2026-07-28/basic/transports/stdio) | Saluran antara aplikasi dan program |
| 6 | [Spesifikasi MCP, Deprecated](https://modelcontextprotocol.io/specification/2026-07-28/deprecated) | Fitur lama yang sebaiknya tidak dipakai lagi |
| 7 | [Spesifikasi MCP, Architecture](https://modelcontextprotocol.io/specification/2026-07-28/architecture) | *MCP server* tidak membaca seluruh obrolan |
| 8 | [OWASP, MCP Security Cheat Sheet](https://cheatsheetseries.owasp.org/cheatsheets/MCP_Security_Cheat_Sheet.html) | Akses hanya baca dan pencatatan |
| 9 | [OWASP, A Practical Guide for Secure MCP Server Development](https://genai.owasp.org/download/52676/?tmstv=1771286427), Februari 2026 | Memperlakukan isian dan hasil sebagai data yang belum tentu aman |
| 10 | [OWASP, MCP Top 10](https://owasp.org/projects/mcp-top-10), masih versi beta | Bacaan tambahan tentang risiko MCP |
| 11 | [Coalition for Secure AI, MCP Security](https://www.coalitionforsecureai.org/wp-content/uploads/2026/03/model-context-protocol-security-1.pdf), Januari 2026 | Contoh perintah tersembunyi di tiket bantuan |
| 12 | [Anthropic, Connector pre-submission checklist](https://claude.com/docs/connectors/building/review-criteria) | Kebiasaan baik untuk nama, tanda, dan keterangan alat |
| 13 | [OpenSSF, Best Practices, kriteria dasar](https://www.bestpractices.dev/en/criteria/0) | Ciri proyek terbuka yang terawat |
| 56 | [MCP, rangkaian uji resmi](https://github.com/modelcontextprotocol/conformance) | Tolok ukur resmi untuk bagian umum aturan MCP |
| 61 | [Microsoft, MCP server certification](https://learn.microsoft.com/en-us/mcp-servers/mcp-certification) | Program sertifikasi untuk masuk ke produk Microsoft |

## GitHub dan aplikasi

| No. | Sumber | Dipakai untuk |
|---|---|---|
| 14 | [GitHub, About protected branches](https://docs.github.com/en/repositories/configuring-branches-and-merges-in-your-repository/managing-protected-branches/about-protected-branches) | Aturan persetujuan, dan pengecualian untuk pengelola |
| 15 | [GitHub, Approving a pull request with required reviews](https://docs.github.com/en/pull-requests/collaborating-with-pull-requests/reviewing-changes-in-pull-requests/approving-a-pull-request-with-required-reviews) | Penulis tidak bisa menyetujui usulannya sendiri |
| 16 | [VS Code, Manage approvals and permissions](https://code.visualstudio.com/docs/agents/run/approvals) | Kemampuan asisten AI di VS Code dan izin "Allow all" |
| 17 | [GitHub, Copilot plans](https://docs.github.com/en/copilot/get-started/plans) | Isi Copilot versi gratis |
| 18 | [GitHub, Copilot interaction data usage policy](https://github.blog/news-insights/company-news/updates-to-github-copilot-interaction-data-usage-policy/) | Percakapan dipakai untuk melatih model |
| 19 | [ClickHouse, Install on Windows](https://clickhouse.com/docs/install/windows) | Tidak ada versi asli untuk Windows |
| 20 | [LM Studio, System requirements](https://lmstudio.ai/docs/app/system-requirements) | Memori untuk menjalankan model AI di laptop |
| 21 | [Anthropic, Claude pricing](https://claude.com/pricing) | Isi Claude versi gratis |
| 22 | [OpenAI, Using Codex with your ChatGPT plan](https://help.openai.com/en/articles/11369540-using-codex-with-your-chatgpt-plan) dan [MCP in ChatGPT and Codex](https://learn.chatgpt.com/docs/extend/mcp) | Codex untuk pengguna ChatGPT versi gratis |
| 23 | [VS Code, Agent sandboxing](https://code.visualstudio.com/docs/agents/run/agent-sandboxing) | Perintah asisten AI bisa memakai akun GitHub di laptop |
| 40 | [GitHub, Removing sensitive data from a repository](https://docs.github.com/en/authentication/keeping-your-account-and-data-secure/removing-sensitive-data-from-a-repository) | Langkah ketika rahasia telanjur terunggah |
| 41 | [GitHub, Managing GitHub Copilot policies as an individual subscriber](https://docs.github.com/en/copilot/how-tos/manage-your-account/manage-policies) | Cara mematikan izin pelatihan AI |
| 42 | [VS Code, Manage and troubleshoot MCP servers](https://code.visualstudio.com/docs/agents/run/manage-mcp-servers) | *File* pengaturan bersama bisa menyalakan program tanpa bertanya lagi |
| 43 | [VS Code, MCP configuration reference](https://code.visualstudio.com/docs/agents/reference/mcp-configuration) | *File* pengaturan yang dipakai bersama |
| 44 | [VS Code, Use tools with agents](https://code.visualstudio.com/docs/agents/run/tools) | Bacaan tambahan tentang alat bawaan aplikasi |
| 57 | [GitHub, Getting started with a Copilot plan](https://docs.github.com/en/copilot/how-tos/manage-your-account/get-started-with-a-copilot-plan) | Tawaran paket berbayar ketika jatah habis |
| 58 | [GitHub and Trade Controls](https://docs.github.com/en/site-policy/other-site-policies/github-and-trade-controls) | Negara yang tidak boleh memakai Copilot |
| 59 | [VS Code, Optimize AI credit usage](https://code.visualstudio.com/docs/agents/guides/optimize-usage) | Cara melihat kredit dan persentase jatah yang terpakai |
| 62 | [GitHub, Blocking command line pushes that expose your personal email address](https://docs.github.com/en/account-and-profile/how-tos/email-preferences/blocking-command-line-pushes-that-expose-your-personal-email-address) | Menjaga alamat *email* ketika mengirim dari laptop |
| 63 | [GitHub, Dependabot alerts](https://docs.github.com/en/code-security/concepts/supply-chain-security/about-dependabot-alerts) | Peringatan untuk komponen yang punya celah keamanan |
| 64 | [VS Code, Security](https://code.visualstudio.com/docs/agents/run/security) | Tidak semua alat bawaan aplikasi bisa dimatikan |
| 65 | [GitHub, Secret scanning](https://docs.github.com/en/code-security/concepts/secret-security/about-secret-scanning) | Pencarian kata sandi dan kunci secara otomatis |
| 66 | [GitHub, GitHub Codespaces billing](https://docs.github.com/en/billing/concepts/product-billing/github-codespaces) | Pemakaian Codespaces di atas jatah gratis ditagih |

## Penelitian dan pengujian orang lain

Sebagian besar berupa *preprint*, yaitu naskah penelitian yang belum tentu sudah diperiksa peneliti lain.

| No. | Sumber | Dipakai untuk |
|---|---|---|
| 24 | [Semantic Layers for Reliable LLM-Powered Data Analytics](https://arxiv.org/abs/2604.25149), April 2026. Penulisnya bekerja di Cube | Satu dokumen penjelasan menaikkan jawaban benar |
| 25 | [Arming Data Agents with Tribal Knowledge](https://arxiv.org/abs/2602.13521), Februari 2026 | Penjelasan pendek dibandingkan dengan menyimpan obrolan |
| 26 | [Know Your Context Bank](https://arxiv.org/abs/2611.26775), November 2026 | Akibat contoh yang saling bertentangan |
| 27 | [nao, How to Make the Semantic Layer Work for Analytics Agents](https://getnao.io/blog/how-to-make-semantic-layer-work-for-analytics-agents/), April 2026. Tulisan perusahaan | Jawaban salah bisa bertambah ketika definisi ditambah |
| 28 | [AIRun](https://arxiv.org/abs/2612.21382), Desember 2026. Laporan tim eBay tentang alat mereka sendiri | Manfaat mencatat dan memperbaiki kegagalan |
| 29 | [When the database cannot answer](https://zenodo.org/records/25333637), Desember 2026. Satu penulis | Aturan di keterangan alat menaikkan penolakan yang tepat |
| 30 | [From SQL Generation to Tool Selection](https://arxiv.org/abs/2608.22063), Agustus 2026. Satu penulis | Paket pertanyaan siap pakai untuk model kecil |
| 31 | [What a Random Draw from the MCP Registry Contains](https://arxiv.org/abs/2609.10962), September 2026. Satu penulis | Banyak program sejenis yang gagal menyala |
| 60 | [Did My Change Break the Agent?](https://arxiv.org/abs/2612.45641), Desember 2026. Baru abstraknya yang dibaca. Selisih 2 poin sudah dihitung sebagai pengaruh | Perbandingan sekali sebelum dan sekali sesudah sering keliru |

## Proyek serupa dan data

| No. | Sumber | Dipakai untuk |
|---|---|---|
| 32 | [ochakai](https://github.com/na0fu3y/ochakai) | Proyek terdekat: draf, pemeriksaan, dan daftar pertanyaan |
| 33 | [amnesic](https://github.com/SurajKGoyal/amnesic) | Proyek serupa |
| 34 | nao: [Branches and changes](https://docs.getnao.io/nao-agent/chat/admin/branches-and-changes) dan [MCP connector](https://docs.getnao.io/nao-agent/connectors/mcp) | Persetujuan lewat GitHub |
| 35 | [DBHub](https://github.com/bytebase/dbhub) | Pilihan siap pakai untuk pekerjaan |
| 36 | [Microsoft, Q&A tooling to train Power BI Q&A](https://learn.microsoft.com/en-us/power-bi/natural-language/q-and-a-tooling-intro) | Fitur serupa yang akan dihentikan |
| 37 | [Harborline-0](https://huggingface.co/datasets/assayscores/harborline-0) dari Assay, lisensi CC BY 4.0 | Data contoh |
| 38 | [BMKG, Ketentuan penggunaan](https://www.bmkg.go.id/ketentuan-penggunaan), 11 Desember 2026 | Syarat memakai data BMKG |
| 39 | [BPS, WebAPI](https://webapi.bps.go.id/developer/) | Syarat memakai data BPS |
| 45 | NVD, [CVE-2026-61788](https://nvd.nist.gov/vuln/detail/CVE-2026-61788) dan [CVE-2026-147691](https://nvd.nist.gov/vuln/detail/CVE-2026-147691) | Pengaturan hanya baca di DBHub pernah bisa dilewati |
| 55 | [KacaSQL](https://github.com/halovina/kacasql) versi 2.0.0 dari Halovina, lisensi MIT | Proyek buatan Indonesia yang paling dekat dengan rencana ini |

## Harga dan lisensi

| No. | Sumber | Dipakai untuk |
|---|---|---|
| 46 | [GitHub, GitHub's plans](https://docs.github.com/en/get-started/learning-about-github/githubs-plans) | Yang gratis di repositori terbuka, dan yang berbayar di repositori tertutup |
| 47 | GitHub: [Choosing the runner for a job](https://docs.github.com/en/actions/how-tos/write-workflows/choose-where-workflows-run/choose-the-runner-for-a-job) dan [GitHub Actions billing](https://docs.github.com/en/billing/concepts/product-billing/github-actions) | Mesin uji standar gratis di repositori terbuka, dan mesin yang lebih besar ditagih |
| 48 | [VS Code, FAQ](https://code.visualstudio.com/docs/supporting/faq) | VS Code gratis |
| 49 | [GitHub, Copilot plans and pricing](https://github.com/features/copilot/plans) | Paket gratis tanpa kartu pembayaran dan tanpa pembelian kredit tambahan |
| 50 | Lisensi [SDK MCP](https://github.com/modelcontextprotocol/python-sdk/blob/main/LICENSE), [DuckDB](https://github.com/duckdb/duckdb/blob/main/LICENSE), [Inspector](https://github.com/modelcontextprotocol/inspector/blob/main/LICENSE), [uv](https://github.com/astral-sh/uv/blob/main/LICENSE-MIT), [Git](https://git-scm.com/about/free-and-open-source), [Node.js](https://github.com/nodejs/node/blob/main/LICENSE), dan [Python](https://docs.python.org/3/license.html) | Komponennya boleh dipakai tanpa biaya |
| 51 | [Google, ukuran file di Drive](https://support.google.com/drive/answer/37603) | Batas Google Sheets |
| 52 | [Google, batas waktu Meet](https://support.google.com/meet/answer/7317473) | Batas 60 menit |
| 53 | [GitHub, Usage-based billing for individuals](https://docs.github.com/en/copilot/concepts/billing/usage-based-billing-for-individuals) | Jatah Copilot kembali penuh setiap tanggal 1 |
| 54 | [Ollama](https://github.com/ollama/ollama), lisensi MIT | Menjalankan model AI di laptop |

## Yang diukur sendiri

Angka di bagian "Yang sudah dan belum dicoba" pada [dokumen 01](01-kenapa-proyek-ini.md) berasal dari contoh kecil untuk memeriksa rencana ini. Jumlah baris data contoh di [dokumen 02](02-cara-kerja.md) dan jumlah nilai faktur berkode `CM` di [dokumen 03](03-rencana-kerja.md) juga dihitung sendiri, begitu pula jumlah sel tabel terbesar di [dokumen 09](09-biaya.md). Dua hitungan tentang 26 nama di [dokumen 04](04-standar-dan-daftar-selesai.md) berasal dari peninjauan sendiri atas halaman, kode, dan alamat yang terbuka untuk umum. Angka 94 dan 72 dari 100 tentang pengujian di [dokumen 03](03-rencana-kerja.md) berasal dari simulasi komputer dengan angka buatan, bukan dari asisten AI sungguhan. Contoh itu dijalankan pada 30 Desember 2026 di satu Mac, dengan data buatan dan tanpa asisten AI. Programnya tidak disertakan di sini.
