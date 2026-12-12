---
description: "Token dividen NFT + dividen LP: pajak transaksi dibagikan ke pemegang NFT dan LP sekaligus, biaya deploy BSC 0,05 BNB"
---

# Token dividen NFT + dividen LP

Token dividen NFT + dividen LP membagikan biaya beli dan jual kepada dua kelompok sekaligus: alamat yang memegang koleksi NFT tertentu, dan LP yang pernah menambah likuiditas ke pool. Jenis ini cocok untuk proyek yang sudah punya komunitas NFT dan ingin mengikat NFT dengan token.

## Tutorial video

{% embed url="https://youtu.be/QK8DcUxqw9k" %}

Kontrak NFT harus berupa koleksi terbitan platform yang tidak bisa dibakar; memakai ERC-721 lain bisa membuat kartu terlewat saat pemindaian atau dividen gagal dikirim.

## Persiapan

1. Satu dompet EVM: MetaMask atau dompet ekstensi browser apa pun yang mendukung jaringan tujuan. Langkah pemasangan ada di [Cara memasang dompet MetaMask](../fu-zhu-xin-xi/metamask-installation.md).
2. Biaya: biaya deploy platform token dividen NFT + LP di BSC adalah **0,05 BNB**; jaringan lain mengikuti halaman pembuatan. Gas on-chain dibayar terpisah.
3. Informasi token: nama, simbol, desimal (default 18), dan total supply. Desimal dan total supply tidak bisa diubah setelah on-chain.
4. Alamat kontrak NFT: hanya mendukung koleksi NFT terbitan platform yang tidak bisa dibakar.
5. Pengaturan dividen: dividen per NFT per pembagian (dalam koin dividen, default 0,005), jumlah tambah pool minimum, bursa/rute, koin base pool, dan koin dividen.

## Langkah operasi

### 1. Pilih jaringan dan hubungkan dompet

Buka halaman penerbitan [https://www.gtokentool.com/tokenfactory?chainId=56](https://www.gtokentool.com/tokenfactory?chainId=56), pilih jaringan di menu atas, klik "Hubungkan dompet" di kanan atas, lalu pilih **Injected** (dompet ekstensi browser seperti MetaMask).

<figure><img src="../.gitbook/assets/en-bsc-network-2026-12.png" alt=""><figcaption><p>Pilih jaringan di menu jaringan bagian atas</p></figcaption></figure>

<figure><img src="../.gitbook/assets/en-bsc-connect-2026-12.png" alt=""><figcaption><p>Pilih Injected saat menghubungkan dompet</p></figcaption></figure>

### 2. Pilih dividen NFT + LP dan isi informasi dasar

Di "Pilih jenis token" klik **Dividen NFT + dividen LP**, lalu isi nama token, simbol, desimal, total supply, dan alamat dompet marketing.

<figure><img src="../.gitbook/assets/en-nft-form1-2026-12.png" alt=""><figcaption><p>Pilih dividen NFT + LP dan isi informasi dasar</p></figcaption></figure>

### 3. Isi NFT, pasangan trading, dan pengaturan dividen

Isi secara berurutan:

* **Alamat kontrak NFT**: hanya mendukung koleksi NFT terbitan platform yang tidak bisa dibakar.
* **Dividen per NFT per pembagian**: dalam koin dividen, default 0,005; saat beli/jual atau transfer biasa, saldo rute dividen diperiksa dan dibagikan otomatis.
* **Jumlah tambah pool minimum**: diisi sesuai jumlah koin pasangan yang benar-benar masuk ke Pair; transaksi tambah pool di bawah jumlah itu akan di-revert.
* **Bursa/rute, koin base pool, koin dividen**.

<figure><img src="../.gitbook/assets/en-nft-form2-2026-12.png" alt=""><figcaption><p>Isi kontrak NFT, nominal dividen, dan pasangan trading</p></figcaption></figure>

### 4. Periksa biaya lalu deploy

Pastikan "Biaya layanan deploy platform kali ini" **0,05 BNB**, dan biaya jaringan dompet dihitung terpisah. Klik "Buat token", periksa jaringan, biaya platform, dan gas di dompet, konfirmasi transaksi, lalu tunggu on-chain.

<figure><img src="../.gitbook/assets/en-nft-fee-2026-12.png" alt=""><figcaption><p>Periksa biaya platform lalu klik "Buat token"</p></figcaption></figure>

### 5. Setelah deploy selesai

Halaman menampilkan alamat kontrak dan pintu masuk "Manajemen token". Agar token bisa diperdagangkan, tambahkan likuiditas lewat alat pembuatan pool; dividen NFT dan LP baru muncul setelah ada volume transaksi.

## Hasil dan catatan

* Kontrak NFT harus koleksi terbitan platform yang tidak bisa dibakar; jika tidak, pemindaian bisa terlewat atau dividen gagal dikirim.
* Dividen NFT dan dividen LP dibagikan bersamaan; rasio keduanya diatur di pengaturan biaya.
* Dividen berasal dari biaya beli/jual; jika volume transaksi rendah, dividennya sedikit.
* Default hanya transaksi DEX yang dikenai pajak; jika biaya transfer dinyalakan, transfer antar-dompet juga dikenai.

## FAQ

### Q: Bolehkah memakai kontrak NFT sendiri?

**A:** Tidak disarankan. Hanya koleksi NFT terbitan platform yang tidak bisa dibakar yang didukung; memakai ERC-721 lain bisa membuat kartu terlewat atau dividen gagal dibagikan.

### Q: Bagaimana dividen NFT dikirim?

**A:** Saat beli/jual atau transfer biasa, saldo rute dividen diperiksa, lalu nominal yang diatur per NFT dibagikan otomatis kepada pemegang NFT.

### Q: Apakah rasio dividen NFT dan LP bisa diatur?

**A:** Bisa, atur rasio dividen NFT dan dividen LP secara terpisah di "Pengaturan biaya beli/jual".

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

