---
description: "Bot kapitalisasi pasar (versi lama): antarmuka dan alur versi sebelumnya"
---

# Bot kapitalisasi pasar (versi lama)

> Ini tutorial bot kapitalisasi pasar versi lama. Versi baru sudah tersedia; untuk antarmuka dan fiturnya lihat [Bot kapitalisasi pasar](market-cap-robot.md).

## Tutorial video bot kapitalisasi pasar

{% embed url="https://www.youtube.com/watch?v=vPbpNPzt8qs" %}

## Chain dan Swap yang didukung bot kapitalisasi pasar

* ETH: Uniswap V2, Uniswap V3
* BSC: PancakeSwap V2, PancakeSwap V3, PancakeSwap V4 (CLAMM), FOUR, Flap
* ARB: Uniswap V2, Uniswap V3
* BASE: Uniswap V2, Uniswap V3
* Polygon: QuickSwap V2, Uniswap V2, Uniswap V3
* X Layer: PotatoSwap V2
* Robinhood: Uniswap V2, Uniswap V3, Flap

## Alur operasi bot kapitalisasi pasar

### 1. Hubungkan dompet

Bot kapitalisasi pasar: [https://robotv2.gtokentool.com/#/marketbot](https://robotv2.gtokentool.com/#/marketbot)

Masuk ke halaman bot kapitalisasi pasar, klik hubungkan dompet di kanan atas (pilih MetaMask), lalu pilih chain publik — demo ini memakai BSC testnet. Pastikan jaringan di dompet sama dengan chain yang dipilih agar tidak terjadi kerugian yang tidak perlu.

<mark style="color:purple;">Biaya non-anggota: 0,0001 BNB/transaksi; biaya berbeda per chain, mengikuti yang tertera.</mark> Klik "`Buka keanggotaan`" untuk menuju halaman pembukaan keanggotaan.

<figure><img src="../.gitbook/assets/Snipaste_2025-11-19_15-55-01.png" alt=""><figcaption><p>Hubungkan dompet</p></figcaption></figure>

<figure><img src="../.gitbook/assets/en-Snipaste_2025-11-19_15-56-14.png" alt=""><figcaption><p>Pilih chain publik</p></figcaption></figure>

### 2. Konfigurasi dasar

Pilih bursa, masukkan alamat token, lalu pilih atau masukkan jenis pool yang sesuai. Jika memilih PancakeSwap V3, pilih juga tingkat fee pool yang sesuai.

<figure><img src="../.gitbook/assets/Snipaste_2025-11-19_16-01-29.png" alt=""><figcaption><p>Konfigurasi info token</p></figcaption></figure>

Setelah dikonfigurasi, klik "`Cari pool`" untuk memastikan info pool benar. Jika gagal, periksa apakah info pool salah.

<figure><img src="../.gitbook/assets/Snipaste_2025-11-19_16-04-32.png" alt=""><figcaption><p>Cari pool</p></figcaption></figure>

### 3. Pilih mode trading dan atur parameter

Ada empat mode: pump (tarik harga naik), dump (jatuhkan harga), volume trading, dan beli rendah jual tinggi.

#### Mode pump:

* **Cara hitung beli:** nominal, jumlah (isi nilai sama di kedua sisi = nilai tetap)
* **Interval waktu:** default 8–15 detik, bisa diubah
* **Slippage:** wajib, atur sesuai kebutuhan
* **Pengaturan lanjutan:** opsional
* **Cara pakai dompet:** berurutan, acak
* **Harga target:** program berhenti saat harga target tercapai (<mark style="color:purple;">pada mode pump, harga target harus lebih tinggi dari harga saat ini</mark>)
* **gasLimit / gasPrice / transaksi dompet bersamaan:** banyak dompet beli/jual bersamaan (<mark style="color:purple;">mode pump hanya mendukung beli sekali klik; cara hitung beli harus memilih nominal</mark>), jumlah eksekusi bisa diatur (default sekali)

Jika memakai transaksi dompet bersamaan, klik "`Otorisasi`" dulu, lalu "`Beli sekali klik`".

<figure><img src="../.gitbook/assets/en-Snipaste_2025-11-19_16-28-52.png" alt=""><figcaption><p>Konfigurasi parameter mode pump</p></figcaption></figure>

#### Mode dump:

* **Cara hitung jual:** persentase, nominal, jumlah (isi nilai sama di kedua sisi = nilai tetap)
* **Interval waktu:** default 8–15 detik, bisa diubah
* **Slippage:** wajib, atur sesuai kebutuhan
* **Pengaturan lanjutan:** opsional
* **Cara pakai dompet:** berurutan, acak
* **Harga target:** program berhenti saat harga target tercapai (<mark style="color:purple;">pada mode dump, harga target harus lebih rendah dari harga saat ini</mark>)
* **gasLimit / gasPrice / transaksi dompet bersamaan:** banyak dompet beli/jual bersamaan (<mark style="color:purple;">mode dump hanya mendukung jual sekali klik; cara hitung jual harus memilih jumlah atau persentase</mark>), jumlah eksekusi bisa diatur (default sekali)

Jika memakai transaksi dompet bersamaan, klik "`Otorisasi`" dulu, lalu "`Jual sekali klik`".

<figure><img src="../.gitbook/assets/en-Snipaste_2025-11-19_16-36-20.png" alt=""><figcaption><p>Konfigurasi parameter mode dump</p></figcaption></figure>

#### Mode volume trading:

* **Probabilitas beli:** probabilitas jual dihitung otomatis (probabilitas beli 40% berarti jual 60%)
* **Cara hitung beli:** nominal, jumlah (isi nilai sama di kedua sisi = nilai tetap)
* **Cara hitung jual:** persentase, nominal, jumlah (isi nilai sama di kedua sisi = nilai tetap)
* **Interval waktu:** default 8–15 detik, bisa diubah
* **Harga minimum:** jika harga saat ini lebih rendah dari harga minimum saat eksekusi, eksekusi berhenti; default 0 (opsional)
* **Harga maksimum:** jika harga saat ini lebih tinggi dari harga maksimum saat eksekusi, eksekusi berhenti; default tak terhingga (opsional)
* **Slippage:** wajib, atur sesuai kebutuhan
* **Pengaturan lanjutan:** opsional
* **Cara pakai dompet:** berurutan, acak
* **gasLimit / gasPrice / transaksi dompet bersamaan:** banyak dompet beli/jual bersamaan (<mark style="color:purple;">tidak didukung mode volume</mark>), jumlah eksekusi bisa diatur (default sekali)

<figure><img src="../.gitbook/assets/en-Snipaste_2025-11-19_16-45-58.png" alt=""><figcaption><p>Konfigurasi parameter mode volume trading</p></figcaption></figure>

#### Mode beli rendah jual tinggi:

* **Cara hitung beli:** nominal, jumlah (isi nilai sama di kedua sisi = nilai tetap)
* **Cara hitung jual:** persentase, nominal, jumlah (isi nilai sama di kedua sisi = nilai tetap)
* **Interval waktu:** default 8–15 detik, bisa diubah
* **Harga minimum:** mulai membeli saat harga di bawah harga tertentu, untuk menopang harga dalam pengelolaan kapitalisasi pasar
* **Harga maksimum:** mulai menjual saat harga di atas harga tertentu, untuk membatasi harga tertinggi dalam pengelolaan kapitalisasi pasar
* **Slippage:** wajib, atur sesuai kebutuhan
* **Pengaturan lanjutan:** opsional
* **Cara pakai dompet:** berurutan, acak
* **gasLimit / gasPrice / transaksi dompet bersamaan:** banyak dompet beli/jual bersamaan (<mark style="color:purple;">tidak didukung mode beli rendah jual tinggi</mark>), jumlah eksekusi bisa diatur (default sekali)

<figure><img src="../.gitbook/assets/en-Snipaste_2025-11-19_18-07-57.png" alt=""><figcaption><p>Konfigurasi parameter mode beli rendah jual tinggi</p></figcaption></figure>

### 4. Impor dompet

Klik "`Impor dompet`", masukkan private key dompet, lalu klik "`Impor`".

<figure><img src="../.gitbook/assets/Snipaste_2025-11-19_18-12-47.png" alt=""><figcaption><p>Impor dompet</p></figcaption></figure>

Setelah impor berhasil, di bawah tampil saldo dompet, saldo koin base pool, dan saldo token. Jika tidak muncul, klik "Muat ulang" untuk mengambil saldo terbaru. <mark style="color:purple;">Disarankan muat ulang sebelum setiap transaksi agar tidak gagal karena saldo kurang.</mark>

<figure><img src="../.gitbook/assets/Snipaste_2025-11-19_18-16-03.png" alt=""><figcaption><p>Impor dompet berhasil</p></figcaption></figure>

### 5. Mulai trading

Klik "`Mulai`" untuk memulai eksekusi. Jika harga target tidak diatur atau transaksi dompet bersamaan dinyalakan, Anda perlu klik "`Berhenti`" manual untuk menghentikan. Setelah transaksi berhasil, hash transaksi ditampilkan; klik hash untuk membuka block explorer terkait.

#### Mode pump:

<figure><img src="../.gitbook/assets/Snipaste_2025-11-19_18-23-16.png" alt=""><figcaption><p>Log transaksi mode pump</p></figcaption></figure>

Klik "`Muat ulang`" untuk melihat apakah pembelian berhasil.

<figure><img src="../.gitbook/assets/Snipaste_2025-11-19_18-29-57.png" alt=""><figcaption><p>Hasil transaksi mode pump</p></figcaption></figure>

#### Mode dump:

<figure><img src="../.gitbook/assets/Snipaste_2025-11-19_18-31-34.png" alt=""><figcaption><p>Log transaksi mode dump</p></figcaption></figure>

Klik "`Muat ulang`" untuk melihat apakah penjualan berhasil.

<figure><img src="../.gitbook/assets/Snipaste_2025-11-19_18-32-22.png" alt=""><figcaption><p>Hasil transaksi mode dump</p></figcaption></figure>

#### Mode volume trading:

<figure><img src="../.gitbook/assets/Snipaste_2025-11-19_18-52-06.png" alt=""><figcaption><p>Log transaksi mode volume trading</p></figcaption></figure>

Klik "`Muat ulang`" untuk melihat apakah transaksi berhasil.

<figure><img src="../.gitbook/assets/Snipaste_2025-11-19_18-41-33.png" alt=""><figcaption><p>Hasil transaksi mode volume trading</p></figcaption></figure>

#### Mode beli rendah jual tinggi:

<figure><img src="../.gitbook/assets/Snipaste_2025-11-19_18-56-42.png" alt=""><figcaption><p>Log transaksi mode beli rendah jual tinggi</p></figcaption></figure>

Klik "`Muat ulang`" untuk melihat apakah transaksi berhasil.

<figure><img src="../.gitbook/assets/Snipaste_2025-11-19_18-56-57.png" alt=""><figcaption><p>Hasil transaksi mode beli rendah jual tinggi</p></figcaption></figure>

### 6. Fitur lain

#### Buat dompet:

Klik "`Buat dompet`", masukkan jumlah dompet, klik "`OK`". <mark style="color:purple;">Perhatian: membuat dompet akan menimpa dompet yang sudah ada dan tidak bisa dipulihkan. Pastikan private key dompet lama sudah disimpan.</mark> <mark style="color:purple;background-color:purple;">Gratis.</mark>

<figure><img src="../.gitbook/assets/Snipaste_2025-11-19_19-00-32.png" alt=""><figcaption><p>Buat dompet</p></figcaption></figure>

Setelah berhasil, klik "`Ekspor private key`". <mark style="color:purple;">Pastikan info dompet terunduh lengkap agar tidak terjadi kerugian.</mark>

<figure><img src="../.gitbook/assets/Snipaste_2025-11-19_19-08-04.png" alt=""><figcaption><p>Ekspor private key</p></figcaption></figure>

#### Transfer:

Klik tombol `Transfer` di samping token terkait untuk mentransfer token dari dompet terhubung ke setiap dompet. <mark style="color:purple;">Setiap transfer 0,02 BNB, dibayar dompet terhubung; anggota mendapat setengah harga.</mark>

<figure><img src="../.gitbook/assets/Snipaste_2025-11-19_19-10-37.png" alt=""><figcaption><p>Transfer massal</p></figcaption></figure>

Setelah transfer berhasil muncul pemberitahuan, dan Anda bisa klik "`Muat ulang`" untuk melihat status transfer.

<figure><img src="../.gitbook/assets/Snipaste_2025-11-19_19-15-05.png" alt=""><figcaption><p>Transfer massal berhasil</p></figcaption></figure>

#### Jual satu dompet:

Klik tombol `Jual` di belakang dompet terkait untuk menjual semua token di dompet tersebut. <mark style="color:purple;">Biaya sama dengan mode dump,</mark> <mark style="color:purple;background-color:purple;">gratis untuk anggota.</mark>

<figure><img src="../.gitbook/assets/Snipaste_2025-11-19_19-17-41.png" alt=""><figcaption><p>Jual satu dompet</p></figcaption></figure>

#### Jual semua:

Klik "`Jual semua`" untuk menjual semua token di semua dompet. <mark style="color:purple;">Biaya sama dengan mode dump,</mark> <mark style="color:purple;background-color:purple;">gratis untuk anggota.</mark>

<figure><img src="../.gitbook/assets/Snipaste_2025-11-19_19-20-45.png" alt=""><figcaption><p>Jual semua</p></figcaption></figure>

#### Kumpulkan:

Klik tombol kumpulkan di samping token terkait untuk mengumpulkan token dari semua dompet ke dompet tertentu. <mark style="color:purple;background-color:purple;">Gratis.</mark>

<figure><img src="../.gitbook/assets/Snipaste_2025-11-19_19-23-01.png" alt=""><figcaption><p>Kumpulkan massal</p></figcaption></figure>

## FAQ

### Q: Apakah dompet untuk beli/jual massal akan dianggap sandwich atau bot?

**A:** Tidak. Sandwich dan bot memanfaatkan prinsip front-running blok yang mudah dikenali. Semua transaksi sistem manajemen kapitalisasi pasar adalah transaksi normal dan tidak akan dikenali sebagai bot.

### Q: Apakah platform bisa mendapatkan private key Anda?

**A:** Tidak mungkin. Private key Anda tidak disimpan di platform; semua operasi dijalankan di frontend. Gunakan dengan tenang.

### Q: Berapa maksimal dompet yang bisa diimpor?

**A:** Untuk stabilitas dan kelancaran, sebaiknya jumlah dompet yang diimpor sekaligus di bawah 100.

### Q: Biaya transfer per chain (anggota setengah harga)?

**A:** Biaya transfer berbeda per chain, mengikuti tanda di halaman.

* Ethereum: 0,002 ETH
* BSC: 0,02 BNB
* Arbitrum: 0,002 ETH
* Base: 0,002 BASE
* Polygon: 0 POL
* X Layer: 0,05 OKB
* Robinhood: 0,002 ETH

### Q: Biaya non-anggota per chain?

**A:** Biaya non-anggota berbeda per chain, mengikuti tanda di halaman.

* Ethereum: 0,00003 ETH
* BSC: 0,0001 BNB
* Arbitrum: 0,00003 ETH
* Base: 0,00003 BASE
* Polygon: 0,2 POL
* X Layer: 0,001 OKB
* Robinhood: 0,00003 ETH

### Q: Apa error yang umum muncul?

* Ada gas tetapi koin base pool kurang

<figure><img src="../.gitbook/assets/Snipaste_2025-11-24_10-08-38.png" alt=""><figcaption></figcaption></figure>

* Koin base pool cukup tetapi gas kurang

<figure><img src="../.gitbook/assets/Snipaste_2025-11-24_10-13-20.png" alt=""><figcaption></figcaption></figure>

* Gas dan koin base pool sama-sama kurang

<figure><img src="../.gitbook/assets/Snipaste_2025-11-24_10-10-19.png" alt=""><figcaption></figcaption></figure>

### Terhubung dengan GTokenTool <a href="#lian-jie-gtokentool" id="lian-jie-gtokentool"></a>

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
