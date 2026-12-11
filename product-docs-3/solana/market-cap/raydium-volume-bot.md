---
description: Masuk ke alat manajemen kapitalisasi pasar yang sama lewat pintu Raydium; DEX default Raydium AMM.
---

# Bot volume Raydium

Pintu Raydium membuka alat "Manajemen kapitalisasi pasar" yang sama; hanya navigasi kiri bertuliskan Raydium, panel kanan "Modul ini · Zona Raydium", dan DEX default Raydium AMM. Judul halaman tetap "Manajemen kapitalisasi pasar"; empat mode, daftar dompet, dan log berjalan sama dengan pintu Jupiter. Penjelasan lengkap pasangan token, mode, dan biaya ada di [Bot volume Jupiter](jup-volume-bot.md).

## Demo video

{% embed url="https://youtu.be/y7C-xqEpGKQ" %}

## Persiapan

1. Satu komputer atau ponsel dengan dompet Solana terpasang ([Cara memasang dompet Phantom](../auxiliary-tutorial/phantom-wallet-installation.md)).
2. Alamat token tujuan dan dompet yang akan mengeksekusi transaksi.
3. Dompet yang diimpor harus menyiapkan SOL sendiri untuk biaya layanan platform, biaya jaringan, dan priority fee gas; saat membeli juga perlu koin dasar cukup.
4. Biaya sama dengan pintu Jupiter: setiap transaksi dompet dikenakan biaya layanan platform 0,001 SOL, harga anggota 0,0001 SOL; ditambah biaya jaringan, priority fee gas, biaya venue trading, dan slippage.
5. Selama berjalan, halaman ini harus tetap terbuka.

## Langkah operasi

### 1. Masuk manajemen kapitalisasi pasar dari pintu Raydium

Buka pintu Raydium: [https://sol.gtokentool.com/zh-CN/market/jupMarket?dex=0](https://sol.gtokentool.com/zh-CN/market/jupMarket?dex=0)

Pastikan navigasi kiri adalah Raydium, panel kanan "Modul ini · Zona Raydium", dan "Pilih DEX" default Raydium AMM. Klik **Connect** di kanan atas, pastikan jaringan **Solana Mainnet** dan bahasa Mandarin. Tangkapan layar artikel ini adalah status kosong sebelum dompet terhubung.

<figure><img src="../../.gitbook/assets/en-solmkt-raydium-enter.png" alt="Masuk manajemen kapitalisasi pasar dari pintu Raydium, DEX default Raydium AMM"><figcaption><p>Judul halaman pintu Raydium tetap Manajemen kapitalisasi pasar; DEX default Raydium AMM</p></figcaption></figure>

<figure><img src="../../.gitbook/assets/en-solmkt-raydium-token-pair.png" alt="Pasangan token; pilihan DEX default Raydium AMM"><figcaption><p>Area pasangan token sama dengan pintu Jupiter; hanya DEX default Raydium AMM</p></figcaption></figure>

Halaman tidak memiliki RaydiumV2, RaydiumV3, atau kontrol "jenis pool" terpisah. Untuk mengganti pool dalam keluarga Raydium, ubah pilihan di "Pilih DEX" ke Raydium AMM, Raydium CPMM, atau Raydium CLMM. Daftar lengkap 11 item, serta ketidaksesuaian "Raydium Auto" di penjelasan halaman dengan dropdown, ada di [Bot volume Jupiter](jup-volume-bot.md).

### 2. Pilih pasangan token, impor dompet, atur mode

Sama seperti tutorial utama: pilih token tujuan dan koin dasar di "Pasangan token", klik "Impor dompet" di "Daftar dompet", lalu pilih pump, dump, volume trading, atau volume anti-MEV. Peringatan "Wajib dibaca" juga berlaku: slippage jangan terlalu tinggi, pembelian jangan terlalu cepat; jika ada beberapa base pool, pilih DEX yang sesuai.

### 3. Klik "Mulai", biarkan halaman terbuka

Tombol di "Log berjalan" juga "Mulai", "Berhenti", "Kosongkan log", "Cari pool likuiditas"; di kanan tampil "Biaya: 0,001 SOL". Setelah klik "Mulai", biarkan halaman ini terbuka; klik "Berhenti" untuk mengakhiri. Artikel ini tidak menyertakan tangkapan hasil eksekusi, dan tidak menekan "Cari pool likuiditas" atau "Jual semua".

<figure><img src="../../.gitbook/assets/en-solmkt-raydium-logs.png" alt="Log berjalan: mulai, berhenti, biaya 0,001 SOL"><figcaption><p>Log berjalan pintu Raydium sama dengan pintu Jupiter; biaya 0,001 SOL</p></figcaption></figure>

## Hasil dan catatan

* Ini adalah pintu Raydium dari alat "Manajemen kapitalisasi pasar" yang sama, bukan produk lain. DEX default Raydium AMM, bukan PumpFun AMM.
* Halaman tidak memiliki RaydiumV2, RaydiumV3, atau kontrol "jenis pool" terpisah.
* Setiap transaksi dompet dikenakan biaya layanan platform 0,001 SOL, harga anggota 0,0001 SOL; ditambah biaya jaringan, priority fee gas, biaya venue, dan slippage.
* Selama berjalan, halaman ini harus tetap terbuka. Setiap transaksi adalah transaksi on-chain nyata.

## FAQ

### Q: Ke mana alamat lama marketManagement diarahkan sekarang?

**A:** `https://sol.gtokentool.com/zh-CN/market/marketManagement` dialihkan ke pintu Jupiter `https://sol.gtokentool.com/zh-CN/market/jupMarket`. Untuk masuk lewat pintu Raydium dengan Raydium AMM terpilih default, gunakan `https://sol.gtokentool.com/zh-CN/market/jupMarket?dex=0`.

### Q: Apakah masih bisa memilih Raydium V2 atau V3?

**A:** Halaman saat ini tidak memiliki RaydiumV2, RaydiumV3, atau kontrol "jenis pool" terpisah. Pilih langsung Raydium AMM, Raydium CPMM, atau Raydium CLMM di "Pilih DEX".

### Q: Apakah biaya dan mode sama dengan tutorial Jupiter?

**A:** Sama. Empat mode, daftar dompet, log berjalan, dan biaya ada di halaman yang sama. Langkah lengkap ada di [Bot volume Jupiter](jup-volume-bot.md).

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
