---
description: "Token dividen black hole: sebagian pajak transaksi dibakar, sebagian diberikan ke pembakar, biaya deploy BSC 0,01 BNB"
---

# Tutorial token dividen black hole

Token dividen black hole memungut biaya dari transaksi beli dan jual: sebagian ditransfer ke alamat black hole untuk dibakar, sebagian diberikan sebagai hadiah kepada pemegang yang secara aktif mengirim token ke alamat black hole. Token apa yang dipakai untuk dividen dan bagaimana tarif dibagi ditentukan saat deploy; token dividen tidak bisa diubah setelah deploy.

Dividen bergantung pada volume transaksi nyata dan tindakan pembakaran pengguna — tidak muncul dari udara. Logika kontrak jenis ini kompleks, gas transaksi lebih tinggi, dan tidak disarankan dipakai di chain ber-gas mahal seperti ETH.

## Tutorial video

{% embed url="https://www.youtube.com/watch?v=N_6A1fiSdr8" %}

## Persiapan

1. Satu dompet EVM: MetaMask atau dompet ekstensi browser apa pun yang mendukung jaringan tujuan. Langkah pemasangan ada di [Cara memasang dompet MetaMask](../fu-zhu-xin-xi/metamask-installation.md).
2. Biaya: biaya deploy platform token dividen black hole di BSC adalah **0,01 BNB**; jaringan lain mengikuti halaman pembuatan. Gas on-chain dibayar terpisah.
3. Informasi token: nama, simbol, desimal (default 18), dan total supply. Desimal dan total supply tidak bisa diubah setelah on-chain.
4. Dompet marketing: alamat penerima pajak marketing; klik "Pakai dompet saat ini" untuk mengisi cepat.
5. Pengaturan dividen: bursa/rute, koin base pool, dan koin dividen. Gunakan ERC-20 standar tanpa pajak untuk koin base pool dan koin dividen; koin dividen tidak bisa diubah setelah deploy.

## Langkah operasi

### 1. Pilih jaringan dan hubungkan dompet

Buka halaman penerbitan [https://www.gtokentool.com/tokenfactory?chainId=56](https://www.gtokentool.com/tokenfactory?chainId=56), pilih jaringan di menu atas, klik "Hubungkan dompet" di kanan atas, lalu pilih **Injected** (dompet ekstensi browser seperti MetaMask).

<figure><img src="../.gitbook/assets/en-bsc-network-2026-12.png" alt=""><figcaption><p>Pilih jaringan di menu jaringan bagian atas</p></figcaption></figure>

<figure><img src="../.gitbook/assets/en-bsc-connect-2026-12.png" alt=""><figcaption><p>Pilih Injected saat menghubungkan dompet</p></figcaption></figure>

### 2. Pilih dividen black hole dan isi informasi dasar

Di "Pilih jenis token" klik **Dividen black hole**, lalu isi nama token, simbol, desimal, total supply, dan alamat dompet marketing.

<figure><img src="../.gitbook/assets/en-blackhole-form1-2026-12.png" alt=""><figcaption><p>Pilih dividen black hole dan isi informasi dasar</p></figcaption></figure>

### 3. Isi pasangan trading dan dividen

Di "Pasangan trading dan dividen", pilih bursa/rute, koin base pool, dan koin dividen, misalnya PancakeSwap V2 + BNB + BNB.

Buka "Opsi fitur" sesuai kebutuhan; setiap tombol membuka pengaturannya sendiri:

* **Pengaturan pembukaan**: buka sekarang atau jadwalkan waktu; jika tidak dibuka, trading tetap mati setelah penerbitan dan bisa dinyalakan nanti di konsol.
* **Pengaturan biaya beli/jual**: atur pajak beli dan jual terpisah, lalu bagi ke dompet marketing, black hole, pool likuiditas, dan dividen.
* **Anti-bot**: alamat yang bertransaksi dalam detik tertentu setelah pembukaan akan diblokir.
* **Tambah alamat pemegang**: setiap transaksi membagikan token unit terkecil ke beberapa alamat acak.
* **Aktifkan batas pembelian**: membatasi pembelian/penjualan per transaksi dan kepemilikan maksimum per alamat.
* **Biaya transfer**: transfer antar-dompet juga dikenai pajak (default hanya transaksi DEX).
* **Bonus referral**: pengguna mentransfer 1 token ini untuk mengikat atasan dan mendapat bonus per level.

<figure><img src="../.gitbook/assets/en-blackhole-form2-2026-12.png" alt=""><figcaption><p>Pilih pasangan trading dan koin dividen, buka opsi fitur sesuai kebutuhan</p></figcaption></figure>

### 4. Periksa biaya lalu deploy

Gulir ke area "Deploy", pastikan biaya layanan deploy platform **0,01 BNB**, dan biaya jaringan dompet dihitung terpisah. Klik "Buat token", periksa jaringan, biaya platform, dan gas di dompet, konfirmasi transaksi, lalu tunggu on-chain.

<figure><img src="../.gitbook/assets/en-blackhole-fee-2026-12.png" alt=""><figcaption><p>Periksa biaya platform lalu klik "Buat token"</p></figcaption></figure>

### 5. Setelah deploy selesai

Halaman menampilkan alamat kontrak dan pintu masuk "Manajemen token". Setelah dibuat, token hanya bisa ditransfer dan belum bisa diperdagangkan; tambahkan likuiditas lewat alat pembuatan pool terlebih dahulu.

## Hasil dan catatan

* Koin dividen ditetapkan saat deploy dan tidak bisa diubah setelahnya.
* Alamat black hole tidak punya private key (`0x000000000000000000000000000000000000dEaD`); pembakaran tidak bisa dibatalkan.
* Default hanya transaksi DEX yang dikenai pajak; jika biaya transfer dinyalakan, transfer antar-dompet juga dikenai.
* Dividen bergantung pada volume transaksi nyata dan tindakan pembakaran; jika volume rendah, dividennya sedikit.
* Logika kompleks membuat gas transaksi lebih tinggi daripada token standar; tidak disarankan di chain ber-gas mahal.

## FAQ

### Q: Bagaimana dividen dihitung?

**A:** Dihitung berdasarkan porsi jumlah yang dibakar pengguna terhadap total pembakaran seluruh jaringan — semakin banyak membakar, semakin besar porsinya. Koin dividen dan rasio distribusi ditetapkan saat deploy.

### Q: Apakah koin dividen bisa diganti?

**A:** Tidak. Koin dividen ditulis ke kontrak saat deploy dan tidak bisa diubah setelahnya.

### Q: Apakah transfer dikenai pajak?

**A:** Default hanya transaksi DEX yang dikenai pajak, transfer antar-dompet tidak. Jika "Biaya transfer" dinyalakan, transfer juga dikenai.

### Q: Apakah token langsung bisa diperdagangkan setelah terbit?

**A:** Belum. Tambahkan likuiditas lewat alat pembuatan pool terlebih dahulu agar token bisa diperdagangkan.

## Terhubung dengan GTokenTool <a href="#lian-jie-gtokentool" id="lian-jie-gtokentool"></a>

* **Komunitas Telegram**: [klik untuk masuk grup resmi](https://t.me/gtokentool)
* **Twitter (X)**: [ikuti kami untuk kabar terbaru](https://x.com/gtokentool)
* **Dokumentasi resmi**: [buka dokumentasi GitBook](https://docs.gtokentool.com/)
* **Kode open source**: [kunjungi repositori GitHub](https://github.com/Gtokentool/docs/blob/master/SUMMARY.md)
* **Tutorial video**: [berlangganan kanal YouTube](https://www.youtube.com/@GTokenTool)

> Peringatan risiko dan penafian
>
> GTokenTool berhak mengubah, memodifikasi, atau membatalkan pengumuman ini kapan saja dengan alasan apa pun tanpa pemberitahuan sebelumnya.
>
> Informasi di atas hanya untuk referensi. GTokenTool tidak merekomendasikan atau menjamin aset virtual, produk, atau promosi apa pun di platform ini. Harga aset virtual sangat fluktuatif, dan investasi serta perdagangan aset virtual mengandung risiko besar. **Berinvestasilah dengan hati-hati.**
