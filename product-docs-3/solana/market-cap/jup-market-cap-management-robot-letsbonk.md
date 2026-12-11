---
description: Memilih Bonk di DEX pada halaman manajemen kapitalisasi pasar. Tidak ada antarmuka Letsbonk terpisah.
hidden: true
---

# Bot volume Jupiter untuk token Letsbonk

Jika token yang akan ditransaksikan berada di venue Bonk, tetap gunakan halaman "Manajemen kapitalisasi pasar" yang sama. Cukup pilih "Bonk" di "Pilih DEX". Dropdown saat ini tidak memuat nama Letsbonk atau LetsBonk, dan tidak ada antarmuka Letsbonk terpisah.

Langkah lengkap (memilih pasangan token, mengimpor dompet, empat mode, biaya, dan log berjalan) ada di [Bot volume Jupiter](jup-volume-bot.md). Artikel ini hanya menjelaskan cara memilih Bonk.

## Demo video

{% embed url="https://youtu.be/uO_NzeIGos8" %}

## Persiapan

1. Satu komputer atau ponsel dengan dompet Solana terpasang ([Cara memasang dompet Phantom](../auxiliary-tutorial/phantom-wallet-installation.md)).
2. Alamat token tujuan dan dompet yang akan mengeksekusi transaksi. Pastikan base pool token berada di Bonk.
3. Biaya sama dengan opsi lain: setiap transaksi dompet dikenakan biaya layanan platform 0,001 SOL, harga anggota 0,0001 SOL; ditambah biaya jaringan, priority fee gas, biaya venue, dan slippage.
4. Selama berjalan, halaman ini harus tetap terbuka.

## Langkah operasi

### 1. Masuk halaman manajemen kapitalisasi pasar

Buka [https://sol.gtokentool.com/zh-CN/market/jupMarket](https://sol.gtokentool.com/zh-CN/market/jupMarket). Navigasi kiri "Kapitalisasi pasar", DEX default PumpFun AMM. Anda juga bisa masuk dari [pintu Raydium](raydium-volume-bot.md). Klik **Connect** di kanan atas dan pastikan jaringan **Solana Mainnet**. Tangkapan layar artikel ini adalah status kosong sebelum dompet terhubung.

<figure><img src="../../.gitbook/assets/en-solmkt-jup-enter.png" alt="Halaman manajemen kapitalisasi pasar, DEX default PumpFun AMM"><figcaption><p>Masuk halaman manajemen kapitalisasi pasar. Ini bukan antarmuka Letsbonk terpisah</p></figcaption></figure>

### 2. Pilih "Bonk" di "Pilih DEX"

Di "Pasangan token" buka "Pilih DEX". Dropdown berisi 11 item, termasuk "Bonk", tanpa Letsbonk atau LetsBonk. Daftar lengkap: Raydium AMM, Raydium CPMM, Raydium CLMM, Bonk, PUMP, PumpFun AMM, BoopFun, Moonit, Meteora, Orca, Believe.

Setelah memilih "Bonk", pilih token tujuan dan koin dasar, klik "Impor dompet" di "Daftar dompet", lalu atur pump, dump, volume trading, atau volume anti-MEV. Langkah ini sama dengan tutorial utama dan tidak diulang di sini.

<figure><img src="../../.gitbook/assets/en-solmkt-jup-dex-list-a.png" alt="Bonk terlihat di dropdown pilih DEX"><figcaption><p>Pilih "Bonk" di pilih DEX. Menu tidak memuat nama Letsbonk</p></figcaption></figure>

### 3. Mulai sesuai langkah standar manajemen kapitalisasi pasar

Setelah memeriksa parameter, klik "Mulai" di "Log berjalan" dan biarkan halaman terbuka. Contoh pump ada di [Bot volume Jupiter](jup-volume-bot.md), volume anti-MEV di [Volume anti-MEV](pump.fun-market-cap-anti-pinch-brush-amount.md), dump dan multi-thread di [Dump cepat multi-thread](market-cap-multi-threaded-rapid-market-dumping.md).

## Hasil dan catatan

* Bonk hanyalah salah satu opsi di "Pilih DEX" halaman yang sama, bukan produk Letsbonk terpisah atau antarmuka lain.
* Setiap transaksi dompet dikenakan biaya layanan platform 0,001 SOL, harga anggota 0,0001 SOL; ditambah biaya jaringan, priority fee gas, biaya venue, dan slippage.
* Jika token punya beberapa base pool, pilih DEX yang sesuai. Salah memilih venue bisa membuat transaksi gagal atau menimbulkan kerugian.
* Selama berjalan, halaman ini harus tetap terbuka. Setiap transaksi adalah transaksi on-chain nyata.

## FAQ

### Q: Apakah masih ada DEX bernama Letsbonk?

**A:** Nama di dropdown "Pilih DEX" adalah "Bonk", bukan Letsbonk atau LetsBonk. Pilih sesuai label menu.

### Q: Setelah memilih Bonk, apakah mode dan biaya berubah?

**A:** Tidak ada set parameter terpisah. Empat mode, daftar dompet, log berjalan, dan biaya sama dengan opsi DEX lain; lihat [Bot volume Jupiter](jup-volume-bot.md).

## Terhubung dengan GTokenTool <a href="#lian-jie-gtokentool" id="lian-jie-gtokentool"></a>

* **Komunitas Telegram**: [masuk grup resmi](https://t.me/gtokentool)
* **Twitter (X)**: [ikuti kabar terbaru](https://x.com/gtokentool)
* **Dokumentasi resmi**: [buka dokumentasi GitBook](https://docs.gtokentool.com/)
* **Kode open source**: [kunjungi repositori GitHub](https://github.com/Gtokentool/docs/blob/master/SUMMARY.md)
* **Tutorial video**: [berlangganan kanal YouTube](https://www.youtube.com/@GTokenTool)

> **Peringatan risiko dan penafian**
>
> GTokenTool berhak mengubah, memodifikasi, atau membatalkan pengumuman ini kapan saja dengan alasan apa pun tanpa pemberitahuan sebelumnya.
>
> Informasi di atas hanya untuk referensi. GTokenTool tidak merekomendasikan atau menjamin aset virtual, produk, atau promosi apa pun di platform ini. Harga aset virtual sangat fluktuatif, dan investasi serta perdagangan aset virtual mengandung risiko besar. **Berinvestasilah dengan hati-hati.**
