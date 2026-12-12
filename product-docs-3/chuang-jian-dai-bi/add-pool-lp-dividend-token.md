---
description: "Token tambah pool (dividen LP): pajak transaksi dibagikan sesuai bobot LP kepada penyedia likuiditas, biaya deploy BSC 0,05 BNB"
---

# Token dividen LP (tambah pool)

Token tambah pool (dividen LP) membagikan sebagian biaya beli dan jual sesuai bobot LP kepada penyedia likuiditas nyata: alamat yang pernah menambah likuiditas ke pool dan memegang LP mendapat dividen sesuai porsinya. Jenis ini cocok untuk proyek yang ingin memperdalam pool, menurunkan slippage, dan mendorong market making jangka panjang.

## Tutorial video

{% embed url="https://youtu.be/WJdb8kRyzGc" %}

Dividen hanya diberikan kepada LP, jadi likuiditas harus ada lebih dulu; "Jumlah tambah pool minimum" di halaman berfungsi menahan transaksi tambah pool di bawah ambang tersebut.

## Persiapan

1. Satu dompet EVM: MetaMask atau dompet ekstensi browser apa pun yang mendukung jaringan tujuan. Langkah pemasangan ada di [Cara memasang dompet MetaMask](../fu-zhu-xin-xi/metamask-installation.md).
2. Biaya: biaya deploy platform token dividen LP di BSC adalah **0,05 BNB**; jaringan lain mengikuti halaman pembuatan. Gas on-chain dibayar terpisah.
3. Informasi token: nama, simbol, desimal (default 18), dan total supply. Desimal dan total supply tidak bisa diubah setelah on-chain.
4. Dompet marketing: alamat penerima pajak marketing; klik "Pakai dompet saat ini" untuk mengisi cepat.
5. Pengaturan dividen: jumlah tambah pool minimum, bursa/rute, koin base pool, dan koin dividen.

## Langkah operasi

### 1. Pilih jaringan dan hubungkan dompet

Buka halaman penerbitan [https://www.gtokentool.com/tokenfactory?chainId=56](https://www.gtokentool.com/tokenfactory?chainId=56), pilih jaringan di menu atas, klik "Hubungkan dompet" di kanan atas, lalu pilih **Injected** (dompet ekstensi browser seperti MetaMask).

<figure><img src="../.gitbook/assets/en-bsc-network-2026-12.png" alt=""><figcaption><p>Pilih jaringan di menu jaringan bagian atas</p></figcaption></figure>

<figure><img src="../.gitbook/assets/en-bsc-connect-2026-12.png" alt=""><figcaption><p>Pilih Injected saat menghubungkan dompet</p></figcaption></figure>

### 2. Pilih tambah pool (dividen LP) dan isi informasi dasar

Di "Pilih jenis token" klik **Tambah pool (token dividen LP)**, lalu isi nama token, simbol, desimal, total supply, dan alamat dompet marketing.

<figure><img src="../.gitbook/assets/en-lp-form1-2026-12.png" alt=""><figcaption><p>Pilih tambah pool (dividen LP) dan isi informasi dasar</p></figcaption></figure>

### 3. Isi pasangan trading dan pengaturan dividen

Isi "Jumlah tambah pool minimum" sesuai jumlah koin pasangan yang benar-benar masuk ke Pair, misalnya USDT diisi 5, BNB diisi jumlah setara; transaksi tambah pool di bawah jumlah ini akan langsung di-revert.

Lalu pilih bursa/rute, koin base pool, dan koin dividen. Setelah membuka "Pengaturan biaya beli/jual", atur pajak beli/jual dan rasio dividen LP.

<figure><img src="../.gitbook/assets/en-lp-form2-2026-12.png" alt=""><figcaption><p>Isi jumlah tambah pool minimum dan pilih pasangan trading</p></figcaption></figure>

### 4. Periksa biaya lalu deploy

Pastikan "Biaya layanan deploy platform kali ini" **0,05 BNB**, dan biaya jaringan dompet dihitung terpisah. Klik "Buat token", periksa jaringan, biaya platform, dan gas di dompet, konfirmasi transaksi, lalu tunggu on-chain.

<figure><img src="../.gitbook/assets/en-lp-fee-2026-12.png" alt=""><figcaption><p>Periksa biaya platform lalu klik "Buat token"</p></figcaption></figure>

### 5. Setelah deploy selesai

Halaman menampilkan alamat kontrak dan pintu masuk "Manajemen token". Agar token bisa diperdagangkan, buat pool dan tambahkan likuiditas sendiri; dividen baru muncul setelah ada LP dan volume transaksi.

## Hasil dan catatan

* Dividen hanya diberikan kepada pemegang LP; alamat yang tidak menambah pool tidak mendapat dividen LP.
* Transaksi tambah pool di bawah jumlah minimum akan di-revert — pastikan jumlah koin pasangan yang sebenarnya sebelum mengisi.
* Dividen berasal dari biaya beli/jual; jika volume transaksi rendah, dividennya sedikit.
* Default hanya transaksi DEX yang dikenai pajak; jika biaya transfer dinyalakan, transfer antar-dompet juga dikenai.

## FAQ

### Q: Apa arti jumlah tambah pool minimum?

**A:** Dihitung dari jumlah koin pasangan yang benar-benar masuk ke Pair; transaksi tambah pool di bawah jumlah tersebut akan langsung gagal dan di-revert.

### Q: Siapa yang mendapat dividen LP?

**A:** Alamat yang pernah menambah likuiditas di pool terkait dan memegang LP, dibagikan sesuai porsi LP.

### Q: Apakah ada dividen tanpa menambah pool?

**A:** Tidak ada. Dividen LP hanya diberikan kepada penyedia likuiditas.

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

