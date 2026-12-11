---
description: "Dari membuka halaman pembuatan hingga deploy berhasil: pertanyaan lengkap seputar menghubungkan dompet, mengisi parameter, dan memastikan biaya"
---

# Praktik penerbitan

Dari membuka halaman pembuatan hingga deploy berhasil: pertanyaan lengkap seputar menghubungkan dompet, mengisi parameter, dan memastikan biaya. Untuk langkah detail, lihat tutorial masing-masing fitur.

## Tutorial terkait

- [Token standar](../chuang-jian-dai-bi/standard-token.md)
- [Perbandingan jenis token](../chuang-jian-dai-bi/dai-bi-lei-xing.md)
- [Biaya layanan](../fu-wu-fei-yong.md)

Bagian ini membahas alur teknis penerbitan token, dari memilih chain hingga deploy, dengan bahasa sederhana. Pertanyaan intinya antara lain:

### 1. Pengaturan parameter dasar

* **Nama lengkap**: nama token, misalnya Bitcoin. Bisa memakai bahasa Indonesia, Inggris, atau gabungan.
* **Simbol**: singkatan token, misalnya BTC atau ETH. Bisa memakai bahasa Indonesia, Inggris, atau gabungan.
* **Total supply**: jumlah maksimum token. Disarankan di kisaran 1 miliar – 10 miliar. (Jumlah langsung masuk sekaligus, tidak bisa dicicil atau ditambang.)
* **Desimal**: unit pembagian terkecil token. Cukup gunakan nilai default.
* **Logo**: sebagian blockchain bisa mengunggah logo, misalnya Solana. Sebagian tidak, misalnya BSC. Logo yang diunggah pun belum tentu ditampilkan.

### 2. Penjelasan fitur lanjutan

* **Mint tambahan**: token bisa ditambah kapan saja sehingga jumlahnya tanpa batas.
* **Fitur blacklist**: setelah sebuah alamat masuk blacklist, alamat tersebut tidak bisa mengirim atau menjual token.
* **Fitur whitelist**: setelah sebuah alamat masuk whitelist, alamat tersebut mendapat pengecualian, misalnya bebas pajak atau bebas batas kepemilikan.
* **Biaya burn**: sebagian token dari setiap transaksi dimasukkan ke alamat black hole, sehingga menciptakan efek deflasi.
* **Biaya marketing**: sebagian token dari setiap transaksi otomatis ditransfer ke dompet marketing untuk kebutuhan promosi proyek.
* **Biaya buyback likuiditas**: sebagian token dari setiap transaksi otomatis ditambahkan ke pool agar perdagangan selalu punya likuiditas.
* **Biaya dividen pemegang**: sebagian token dari setiap transaksi dipakai membeli token dividen lalu dibagikan ke pemegang token.
* **Biaya dividen LP**: sebagian token dari setiap transaksi dipakai membeli token dividen lalu dibagikan ke pemegang LP.
* **Batas kepemilikan maksimum**: jumlah maksimum token yang bisa dipegang satu alamat dompet, untuk mencegah "whale" menguasai pasar.
* **Bonus referral**: pengguna bisa mengikat hubungan atasan-bawahan lewat airdrop; saat bawahan bertransaksi, atasan mendapat bonus referral. Bonus referral hanya bisa ditambahkan hingga 3 level; satuan pajak bonus referral adalah %.
* **Aktifkan trading manual**: setelah pool dibuat, fitur ini harus dinyalakan secara manual agar token bisa diperdagangkan; jika tidak, trading tidak akan berjalan.
* **Tambah alamat pemegang**: saat pengguna bertransaksi, token dalam unit terkecil dikirim ke alamat acak untuk menambah jumlah pemegang; maksimal 10.
* **Anti-bot**: saat trading diaktifkan, alamat yang membeli dalam waktu singkat bisa dianggap "bot" dan diblokir untuk mencegah bot menyerbu pasar.
* **Token standar**: tanpa fitur/pajak/otoritas apa pun — token murni, dan pemindaian risiko hijau semua.
* **Dividen pemegang**: cukup memegang token, pengguna mendapat dividen dalam token lain (misalnya USDT atau BNB).
* **Token buyback marketing**: mode ini memungkinkan pengaturan pajak yang otomatis menambah likuiditas sehingga pool tidak pernah kering. Pajak marketing juga bisa diatur untuk memberi pendapatan tambahan bagi proyek.
* **Token dividen LP**: alamat yang menambah likuiditas dan menjadi LP mendapat reward token tambahan (umumnya USDT atau BNB).
* **Token bunga majemuk pemegang**: cukup memegang token, saldo otomatis bertambah lewat mint bunga majemuk (dividen jenis sebelumnya berasal dari transaksi token, sedangkan bunga majemuk berasal dari mint token baru).
* **Dividen NFT + dividen LP**: token yang dibagikan sebagai dividen (token ini harus punya pool untuk pasangan trading yang dipilih, atau token yang sama dengan base pool; pool U membagikan U, pool BNB membagikan WBNB).
* **Dividen black hole**: pengguna yang mengirim token ke alamat black hole untuk dibakar memperoleh hak dividen.
* **Protokol 314**: kontrak token yang bisa bertransaksi tanpa Swap.
* **Rune**: pengguna mengirim BNB atau ETH ke alamat pra-penjualan untuk Mint dan memperoleh token (salah satu cara mengumpulkan dana di awal proyek).
* **Burn base pool**: sebagian token di pool dibakar secara berkala; dengan token pasangan (misalnya USDT atau BNB) yang tetap, harga token otomatis naik.
* **LP mining**: pengguna yang menambah likuiditas dan menjadi LP mendapat reward mining.

### 3. Perbedaan fitur antar blockchain

* **Chain EVM (BSC, ETH, Base, X Layer, dll.)**
  * Kelebihan: fitur paling kaya, cocok untuk logika kontrak yang kompleks.
  * Kekurangan: biaya dan kompleksitas operasi lebih tinggi.
  * Aturan khusus: umumnya tidak mendukung tampilan logo secara langsung.
* **Solana**
  * Kelebihan: sangat populer; bisa memasang logo; mendukung pembuatan token dengan harga stabil.
  * Kekurangan: fiturnya sederhana — hanya token standar, token pajak (Token-2022), dan dividen pemegang.
  * Aturan khusus: ada blacklist, mint tambahan, dan pembaruan data token.
* **Sui**
  * Kelebihan: bisa memasang logo; mendukung pembuatan token dengan harga stabil.
  * Kekurangan: hanya satu jenis token, tidak bisa mengatur pajak.
  * Aturan khusus: ada blacklist, mint tambahan, dan pembaruan data token.
* **TRON**
  * Kelebihan: bisa memasang dan mengubah logo, deskripsi, dan lainnya.
  * Kekurangan: biaya penerbitan tinggi; fitur terbatas — saat ini hanya token standar dan token pajak murni.
  * Aturan khusus: nama berupa URL, token tiruan, atau token berbahasa Mandarin lebih mudah diblokir.
* **TON**
  * Kelebihan: mendukung logo.
  * Kekurangan: fitur terbatas, hanya satu jenis token.
  * Aturan khusus: bisa mint tambahan dan memperbarui data token.
