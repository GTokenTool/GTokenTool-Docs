---
description: Pasang logo, tambah pool, kunci, operasional kapitalisasi pasar, serta pertanyaan umum setelah token online
---

# Peluncuran dan peredaran token

Pasang logo, tambah pool, kunci, operasional kapitalisasi pasar, serta pertanyaan umum setelah token online. Untuk langkah detail, lihat tutorial masing-masing fitur.

## Tutorial terkait

- [Likuiditas dan pembuatan pool](../evm/liquidity/README.md)
- [Kunci](../evm/lock/README.md)
- [Bot kapitalisasi pasar](../evm/market/README.md)

Token hanya bernilai setelah beredar — proses tidak berhenti saat "pembuatan selesai". Pengelolaan token, dukungan perdagangan, dan penanganan masalah setelahnya langsung menentukan apakah proyek berjalan lancar. Itulah inti bagian ini.

### 1. Setelah token diterbitkan, token ada di mana?

* Semua token masuk ke "alamat dompet yang terhubung saat membuat token".

### 2. Mengapa token tidak terlihat di dompet?

* Sebagian dompet tidak langsung menampilkan token; Anda perlu menambahkannya secara manual lewat opsi tambah token kustom.

<figure><img src="../.gitbook/assets/image (6) (1).png" alt=""><figcaption></figcaption></figure>

### 3. Bagaimana cara open source dan memverifikasi kode kontrak setelah penerbitan?

* Persyaratan verifikasi kontrak berbeda di setiap blockchain:
* Chain EVM (BSC, ETH, Base, dll.) open source secara default, tanpa tindakan tambahan;
* X Layer perlu di-open-source secara manual ([tutorial open source](https://docs.gtokentool.com/fu-zhu-xin-xi/x-layer-dai-bi-kai-yuan-yan-zheng-jiao-cheng));
* Solana, Sui, dan Ton untuk sementara tidak perlu open source;
* TRON perlu di-open-source secara manual ([tutorial open source](https://docs.gtokentool.com/tron/dai-bi-kai-yuan)).

### 4. Bagaimana cara agar token bisa diperdagangkan?

* Anda perlu membuat liquidity pool agar token bisa diperdagangkan. Cara menambah pool berbeda di setiap blockchain dan platform trading; baca tutorial berikut:
* [Raydium AMM: buat likuiditas (tambah pool) di Solana](https://docs.gtokentool.com/solana/liquidity-management/raydium-amm-create-liquidity)
* [Raydium CPMM: buat likuiditas (tambah pool) di Solana](https://docs.gtokentool.com/solana/liquidity-management/raydium-cpmm-create-liquidity)
* [Tambah likuiditas stablecoin (CLMM) di Solana](https://docs.gtokentool.com/solana/liquidity-management/raydium-clmm-create-liquidity)
* [PumpSwap: buat likuiditas dan beli di Solana](https://docs.gtokentool.com/solana/liquidity-management/pumpswap-create-liquidity-and-buy)
* [Meteora DLMM: buat likuiditas di Solana](https://docs.gtokentool.com/solana/liquidity-management/meteora-dlmm-create-liquidity)
* [BNB Chain (BSC): buat likuiditas dan beli 100% di awal](https://docs.gtokentool.com/kun-bang-zhuan-qu/create-liquidity-and-buy)
* [Sui: buat stable pool Cetus](https://docs.gtokentool.com/sui/create-cetus-stable-pool)

### 5. Apakah token bisa ditransfer tanpa pool?

* Bisa. Transfer antar-dompet tidak bergantung pada ada atau tidaknya pool, kapan saja bisa dilakukan.

### 6. Mengapa token saya terdeteksi berisiko tinggi?

* Token standar tidak memiliki risiko apa pun. Banyak platform manajemen risiko atau kustodian menilai risiko berdasarkan otoritas kontrak, ukuran pool, distribusi pemegang, dan berbagai aturan lain; logika setiap platform berbeda, sehingga fitur kompleks (misalnya mint tambahan atau blacklist) lebih mudah ditandai. Contohnya, token yang sama bisa lolos di OKX tetapi bermasalah di Binance. Jadi, jika Anda mementingkan risiko, sebaiknya buat **token standar** saja.

### 7. Mengapa logo token tidak terlihat?

* Aturan tampilan berbeda di setiap dompet, blockchain, dan platform:
* **Berbayar**: sebagian platform (misalnya Ave, dompet TP) perlu biaya agar logo tampil;
* **Otomatis**: sebagian platform (misalnya OKX Wallet) mungkin langsung menampilkan logo chain Solana;
* **Unggah manual**: sebagian blockchain (misalnya BSC, ETH) mengharuskan unggah logo manual beserta situs resmi dan media sosial untuk ditinjau;
* **Integrasi data**: sebagian platform (misalnya PancakeSwap, dompet Trust) mengambil data dari CMC dan CG.
* Untuk memasang logo, hubungi admin grup [@xuxugege](https://t.me/xuxugege).

<figure><img src="../.gitbook/assets/image (7) (1).png" alt="" width="291"><figcaption></figcaption></figure>

### 8. Mengapa token tidak punya harga?

* Tampilan harga ditentukan oleh platform:
* Mendukung: setelah pool dibuat dan terjadi transaksi, Ave, Dextool, GMGN, dan sejenisnya bisa menampilkan harga; OKX Wallet mungkin menampilkan harga;
* Tidak mendukung: platform seperti dompet TP baru mungkin menampilkan harga jika "volume trading tinggi, pemegang banyak, dan pool besar" — tidak ada standar seragam.

### 9. Perlukah membuat situs resmi dan whitepaper untuk token?

* Disarankan (jika dana dan kemampuan memungkinkan). Proyek token yang matang biasanya memiliki: situs resmi, whitepaper, grup Telegram, akun Twitter, blog Medium, dan Discord.
* Saran lanjutan:
* Hubungi perusahaan audit untuk mendapatkan laporan audit token;
* Ajukan pencatatan di CMC (CoinMarketCap);
* Ajukan pencatatan di CG (CoinGecko).

### 10. Apakah token saya bisa diintegrasikan dengan bisnis, perusahaan, atau aplikasi offline?

* Tergantung kompleksitas integrasinya; secara umum kemungkinannya kecil. Perlu tim teknis khusus untuk integrasi, dan token itu sendiri harus memenuhi aspek kepatuhan.

### 11. Apakah token saya bisa dipakai di blockchain lain?

* Secara teknis bisa, tetapi perlu membangun cross-chain bridge. Lewat bridge, token dipindahkan dari satu chain ke beberapa blockchain lain. Tanpa dukungan bridge, hal ini tidak bisa dilakukan.

### 12. Setelah menerbitkan token, saya belum punya dana untuk menambah pool atau memasang logo. Bolehkah melakukan pra-penjualan dulu?

* Boleh. Pra-penjualan memang memakai token Anda untuk mengumpulkan dana lebih dulu, lalu dana tersebut dipakai memasarkan token.
* [Pra-penjualan Rune](https://www.gtokentool.com/createInscription), [IDO private sale](https://www.gtokentool.com/idov2?chainId=56).

### 13. Siapa yang boleh membuat liquidity pool?

* Secara teori, alamat mana pun yang memiliki token bisa membuatnya, tetapi umumnya proyek sendiri yang membuat. Jika fitur "aktifkan trading manual" dinyalakan, pihak lain selain proyek tidak bisa membuat pool.

### 14. Setelah pool dibuat, bagaimana pengguna bertransaksi? Di mana?

* Umumnya, pengguna bertransaksi di tempat Anda membuat pool. Contoh: token di BSC bisa diperdagangkan di PancakeSwap, token di ETH di Uniswap, token di Solana di Raydium, dan seterusnya.

### 15. Apakah token bisa langsung ditukar di OKX Web3 Wallet atau fitur swap dompet TP?

* Belum tentu. Dompet memakai DEX agregator yang hanya mendukung token sesuai persyaratannya (misalnya swap TP dan Swap bawaan Phantom punya persyaratan jelas). Jika token Anda tidak bisa diperdagangkan di dompet tertentu, tanyakan ke layanan pelanggan dompet tersebut.

### 16. Berapa dana yang perlu dimasukkan untuk membuat pool? Apakah ada minimum?

* Tidak ada "ambang minimum" universal saat pertama kali membuat pool — secara teori Anda bisa memasukkan dana sangat sedikit. Jumlah dana (misalnya USDT, BNB, ETH) sepenuhnya bergantung pada anggaran dan tujuan proyek; tidak ada standar wajib.

### 17. Apakah jumlah dana yang saya masukkan berpengaruh?

* Secara umum, semakin banyak dana yang dimasukkan, semakin banyak token yang bisa diperdagangkan.

* Dengan 100 USDT, pengguna bisa membeli token senilai 100–200 USDT sekali transaksi;
* Dengan 10 USDT, pengguna hanya bisa membeli token senilai 10 USDT sekali transaksi.

### 18. Apakah ada cara memasukkan dana sedikit tetapi pengguna bisa membeli banyak?

* Normalnya pool harus berisi USDT dalam jumlah setara agar pengguna bisa membeli. Namun mode stable pool bisa mewujudkannya.
* Di Solana, Anda bisa memakai cara [membuat stable pool CLMM](https://docs.gtokentool.com/solana/liquidity-management/raydium-clmm-create-liquidity). Dengan "tambah pool satu token", Anda cukup menambahkan token yang Anda terbitkan tanpa perlu USDT, dan pengguna tetap bisa membeli — inilah cara trading "pool kecil, nominal besar".

### 19. Apakah semua token harus dimasukkan ke pool? Bisakah disisakan?

* Tentu boleh. Saat pertama kali membuat likuiditas, Anda bisa menambahkan jumlah token berapa pun ke pool (tidak melebihi total supply); tidak harus semuanya masuk. Berapa yang disisakan sepenuhnya keputusan Anda.

### 20. Apakah token di pool bisa habis dibeli? Bagaimana jika habis?

* Dari logika kontrak pool, kondisi "token di pool habis dibeli" tidak akan terjadi. Jumlah token di pool berkurang seiring pembelian, tetapi harganya naik bertahap. Dengan begitu, jumlah token mendekati nol secara tak terhingga dan harga terus naik mendekati tak terhingga. Jadi jumlah token di pool tidak akan benar-benar menjadi nol, hanya berkurang perlahan. Semakin tinggi harga, semakin sedikit token yang bisa dibeli. Jika ingin menambah jumlah token di pool, tambahkan likuiditas.

* <mark style="color:blue;">Penting:</mark> jangan mentransfer token langsung ke alamat pool, karena hal itu bisa menguras USDT di pool.

### 21. Apakah dana yang dimasukkan ke pool bisa ditarik kembali?

* Saat membuat pool, Anda memperoleh token LP (bukti likuiditas) yang mewakili bagian Anda di pool. Selama token LP tersebut belum dibakar, Anda bisa menarik token dari pool kapan saja. Namun jumlah yang bisa ditarik bergantung pada isi pool saat itu.

### 22. Saat orang lain membeli token saya, ke mana uangnya pergi? Langsung ke alamat saya?

* Tidak. Saat orang lain membeli token Anda, uangnya masuk ke pool, lalu pool memberikan token kepadanya. Sebaliknya saat menjual, token masuk ke pool dan pool memberikan uang. Seluruh proses berjalan di atas pool. Jika ingin menerima uang dari pembelian pengguna, Anda perlu menarik pool.

* Pengguna membeli: uang masuk ke pool, pool mengirim token ke pengguna;
* Pengguna menjual: token masuk ke pool, pool mengirim uang ke pengguna;
* Proyek menerima dana: perlu menarik pool untuk memperoleh dana pembelian pengguna.

### 23. Setelah orang lain membeli token saya, bisakah saya membekukan agar tidak bisa menjual?

* Jika token yang Anda terbitkan punya fitur blacklist, hal itu bisa dilakukan. Namun fitur ini sangat berisiko, dan token dengan fitur tersebut bisa terdeteksi sebagai token berisiko tinggi.

### 24. Bagaimana harga token ditentukan?

* Harga awal token ditentukan oleh rasio saat pertama kali menambah pool. Jika Anda menambahkan 100 U dan 100 token, harga awal token adalah 1 U. Jika menambahkan 100 U dan 10.000 token, harga awalnya 0,01 U, dan seterusnya.

* Tambah 100 USDT + 100 token → harga awal = 1 USDT/token;
* Tambah 100 USDT + 10.000 token → harga awal = 0,01 USDT/token.
* Naik turunnya harga hanya terkait jual beli. Saat tekanan beli lebih besar daripada jual, harga naik; sebaliknya turun. Sederhananya, semakin banyak yang membeli harga semakin naik, semakin banyak yang menjual harga semakin turun.

### 25. Apakah harga token bisa dibuat tetap?

* Dengan membuat stable pool, harga token bisa bergerak dalam rentang sempit sehingga relatif stabil.

* [Solana: buat stable pool CLMM](https://docs.gtokentool.com/solana/liquidity-management/raydium-clmm-create-liquidity)
* [Solana: Meteora DLMM buat likuiditas](https://docs.gtokentool.com/solana/liquidity-management/meteora-dlmm-create-liquidity)
* [Sui: buat stable pool Cetus](https://docs.gtokentool.com/sui/create-cetus-stable-pool)

### 26. Katanya membuat pool di Solana perlu market ID? Benarkah?

* Tidak sepenuhnya. Di Solana, platform menyediakan enam jenis pool: AMM, AMM V4, CPMM, CLMM, PumpSwap, dan DLMM stable pool. Dari keenamnya, hanya AMM yang memerlukan market ID (sebelum membuat AMM, market ID harus dibuat lebih dulu dan ada biayanya). Jika tidak ingin mengeluarkan biaya itu, pilih jenis lain. Lihat tutorial berikut:

* [Raydium AMM: buat likuiditas (tambah pool) di Solana](https://docs.gtokentool.com/solana/liquidity-management/raydium-amm-create-liquidity)
* [Raydium CPMM: buat likuiditas (tambah pool) di Solana](https://docs.gtokentool.com/solana/liquidity-management/raydium-cpmm-create-liquidity)
* [Tambah likuiditas stablecoin (CLMM) di Solana](https://docs.gtokentool.com/solana/liquidity-management/raydium-clmm-create-liquidity)
* [PumpSwap: buat likuiditas dan beli di Solana](https://docs.gtokentool.com/solana/liquidity-management/pumpswap-create-liquidity-and-buy)
* [Meteora DLMM: buat likuiditas di Solana](https://docs.gtokentool.com/solana/liquidity-management/meteora-dlmm-create-liquidity)

### 27. Jadi apa itu market ID?

* Openbook Market ID adalah ID unik yang memungkinkan token Anda diperdagangkan di platform DeFi. Lewat ID ini, berbagai platform trading bisa mengenali likuiditas Anda, sehingga satu ID hanya bisa dipakai untuk satu pasangan trading (misalnya USDT/SOL). Ini produk historis dan bukan langkah wajib.

* [Alat buat market ID](https://sol.gtokentool.com/zh-CN/liquidityManagement/createMarket), [tutorial buat market ID](https://docs.gtokentool.com/solana/liquidity-management/openbook-marketplace-id-creation).

### 28. Mengapa pool sudah saya buat, tetapi saat transaksi muncul pesan likuiditas tidak cukup?

* Umumnya ada dua penyebab:

* DEX tidak mendukung likuiditas tersebut (misalnya DEX agregator OKX Wallet tidak mendukung sebagian pool);
* Jumlah transaksi melebihi jumlah token di pool — tambahkan likuiditas atau kurangi nominal transaksi.

### 29. Likuiditas yang saya buat memakai pasangan BNB. Apakah bisa dibeli dengan USDT?

* Bisa. Pool otomatis menukar USDT menjadi BNB di dalam pool, jadi tidak perlu khawatir — tukar saja sesuai kebutuhan.
