---
description: "Token buyback marketing: pajak transaksi otomatis masuk dompet marketing dan kembali ke likuiditas, biaya deploy BSC 0,05 BNB"
---

# Token buyback marketing

Token buyback marketing memungut biaya dari transaksi beli dan jual, lalu otomatis memasukkan sebagian ke dompet marketing, mengembalikannya ke pool likuiditas, atau membakarnya. Dana marketing terakumulasi seiring transaksi nyata tanpa perlu menagih manual setiap kali — cocok untuk proyek yang butuh anggaran promosi jangka panjang.

## Tutorial video

{% embed url="https://youtu.be/St1s7sSG4ug" %}

Tarif beli dan jual bisa diatur terpisah; bagian buyback terus menambah isi pool sehingga likuiditas menebal seiring volume transaksi.

## Persiapan

1. Satu dompet EVM: MetaMask atau dompet ekstensi browser apa pun yang mendukung jaringan tujuan. Langkah pemasangan ada di [Cara memasang dompet MetaMask](../fu-zhu-xin-xi/metamask-installation.md).
2. Biaya: biaya deploy platform token buyback marketing di BSC adalah **0,05 BNB**; jaringan lain mengikuti halaman pembuatan. Gas on-chain dibayar terpisah.
3. Informasi token: nama, simbol, desimal (default 18), dan total supply. Desimal dan total supply tidak bisa diubah setelah on-chain.
4. Dompet marketing: alamat penerima pajak marketing; klik "Pakai dompet saat ini" untuk mengisi cepat.
5. Pasangan trading: bursa/rute dan koin base pool; disarankan memakai ERC-20 standar tanpa pajak.

## Langkah operasi

### 1. Pilih jaringan dan hubungkan dompet

Buka halaman penerbitan [https://www.gtokentool.com/tokenfactory?chainId=56](https://www.gtokentool.com/tokenfactory?chainId=56), pilih jaringan di menu atas, klik "Hubungkan dompet" di kanan atas, lalu pilih **Injected** (dompet ekstensi browser seperti MetaMask).

<figure><img src="../.gitbook/assets/en-bsc-network-2026-12.png" alt=""><figcaption><p>Pilih jaringan di menu jaringan bagian atas</p></figcaption></figure>

<figure><img src="../.gitbook/assets/en-bsc-connect-2026-12.png" alt=""><figcaption><p>Pilih Injected saat menghubungkan dompet</p></figcaption></figure>

### 2. Pilih buyback marketing dan isi informasi dasar

Di "Pilih jenis token" klik **Token buyback marketing**, lalu isi nama token, simbol, desimal, total supply, dan alamat dompet marketing.

<figure><img src="../.gitbook/assets/en-marketing-form1-2026-12.png" alt=""><figcaption><p>Pilih buyback marketing dan isi informasi dasar</p></figcaption></figure>

### 3. Isi pasangan trading dan opsi fitur

Di "Pasangan trading dan dividen", pilih bursa/rute dan koin base pool, misalnya PancakeSwap V2 + BNB. Biaya buyback otomatis ditambahkan kembali ke pool ini.

Buka "Opsi fitur" sesuai kebutuhan: pengaturan pembukaan, pengaturan biaya beli/jual (rasio marketing/buyback/burn), anti-bot, tambah alamat pemegang, batas pembelian, biaya transfer, dan bonus referral. Jika "Pengaturan biaya beli/jual" tidak dibuka, tidak ada pajak beli/jual dan opsi batas pembelian juga tidak berlaku.

<figure><img src="../.gitbook/assets/en-marketing-form2-2026-12.png" alt=""><figcaption><p>Pilih pasangan trading dan atur biaya serta fitur sesuai kebutuhan</p></figcaption></figure>

### 4. Periksa biaya lalu deploy

Pastikan "Biaya layanan deploy platform kali ini" **0,05 BNB**, dan biaya jaringan dompet dihitung terpisah. Klik "Buat token", periksa jaringan, biaya platform, dan gas di dompet, konfirmasi transaksi, lalu tunggu on-chain.

<figure><img src="../.gitbook/assets/en-marketing-fee-2026-12.png" alt=""><figcaption><p>Periksa biaya platform lalu klik "Buat token"</p></figcaption></figure>

### 5. Setelah deploy selesai

Halaman menampilkan alamat kontrak dan pintu masuk "Manajemen token". Agar token bisa diperdagangkan, tambahkan likuiditas lewat alat pembuatan pool.

## Hasil dan catatan

* Biaya penjualan masuk ke dompet marketing; bagian buyback otomatis menambah likuiditas; rasio burn ditentukan di pengaturan biaya.
* Tarif beli dan jual bisa berbeda; isi rasionya secara terpisah di pengaturan biaya beli/jual.
* Default hanya transaksi DEX yang dikenai pajak; jika biaya transfer dinyalakan, transfer antar-dompet juga dikenai.
* Parameter yang bisa diubah setelah deploy mengikuti tampilan konsol token.

## FAQ

### Q: Bagaimana pajak marketing dibagikan?

**A:** Atur rasio marketing, buyback, dan burn secara terpisah di "Pengaturan biaya beli/jual": bagian marketing masuk dompet marketing, bagian buyback ditambahkan ke base pool, dan bagian burn dikirim ke alamat black hole.

### Q: Apa yang terjadi jika biaya beli/jual tidak dibuka?

**A:** Tidak ada pajak beli/jual dan tidak ada buyback marketing; pengaturan seperti batas pembelian per transaksi juga tidak berlaku.

### Q: Apakah transfer dikenai pajak?

**A:** Default hanya transaksi DEX yang dikenai pajak; jika "Biaya transfer" dinyalakan, transfer antar-dompet juga dikenai.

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

