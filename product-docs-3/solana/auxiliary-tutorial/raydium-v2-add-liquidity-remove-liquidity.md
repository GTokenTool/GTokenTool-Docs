---
description: Penjelasan pendukung membuat dan menarik likuiditas di antarmuka lama Raydium (V2 / AMM); disarankan memakai GTokenTool CreatePool.
---

# Raydium V2: tambah dan hapus likuiditas

Artikel ini menjelaskan alur umum menambah dan menarik pool di **antarmuka likuiditas lama resmi Raydium** (sering disebut V2 / AMM standar, bergantung pada market OpenBook). Jika Anda terutama memakai GTokenTool, lebih disarankan langsung memakai halaman buat pool platform; biaya dan langkah mengikuti situs saat ini.

## Persiapan

1. Dompet Solana seperti Phantom, jaringan mainnet.
2. Token tujuan umumnya harus sudah **melepas otoritas freeze** (jika tidak, pembuatan pool resmi bisa error `freeze authority enabled`). Bisa dilakukan di [manajemen token](https://sol.gtokentool.com/zh-CN/Token/management).
3. Jika memakai jalur V2 lama resmi, biasanya perlu **OpenBook Market ID** lebih dulu. Di GTokenTool, utamakan [CreatePool](https://sol.gtokentool.com/zh-CN/liquidityManagement/CreatePool) dengan **AMM V4** (prosesnya membuat market otomatis; tidak perlu lagi halaman "buat/cari market ID").
4. Siapkan biaya pembuatan pool resmi, sewa market, dan biaya jaringan (jumlah mengikuti konfigurasi Raydium/OpenBook dan halaman).

## Langkah operasi

### Rekomendasi: buat pool satu atap GTokenTool

Buka [https://sol.gtokentool.com/zh-CN/liquidityManagement/CreatePool](https://sol.gtokentool.com/zh-CN/liquidityManagement/CreatePool), pilih **AMM V4** (atau CPMM, dll.), dan ikuti tutorial terkait di [manajemen likuiditas](../liquidity-management/). Biaya layanan platform **0,08 SOL / pool**.

### Tambah pool di antarmuka V2 resmi (pendukung)

1. Setelah Market ID siap, buka halaman likuiditas Raydium (domain dan pintu masuk resmi bisa berubah; ikuti navigasi [raydium.io](https://raydium.io) saat ini; dokumentasi lama umumnya `v2.raydium.io/pools`). Jika Market ID tidak tersimpan, cari hash pembuatan di block explorer Solana dan temukan di detail transaksi:

<figure><img src="../../.gitbook/assets/en-solaux-raydium2-market-id-explorer.png" alt=""><figcaption></figcaption></figure>

2. Hubungkan dompet → buat pool → isi OpenBook market ID.

<figure><img src="../../.gitbook/assets/en-solaux-raydium2-pools-connect.png" alt=""><figcaption></figcaption></figure>

<figure><img src="../../.gitbook/assets/en-solaux-raydium2-create-pool-type.png" alt=""><figcaption></figcaption></figure>

3. Atur jumlah kedua sisi dan waktu pembukaan → konfirmasi inisialisasi. Biasanya perlu menyetujui **beberapa** transaksi di dompet; melewatkan satu tanda tangan membuat proses gagal.

<figure><img src="../../.gitbook/assets/en-solaux-raydium2-amm-amounts.png" alt=""><figcaption></figcaption></figure>

4. Simpan AMM / ID pool. Jika waktu pembukaan belum tiba, posisi mungkin belum terlihat.

### Hapus likuiditas di antarmuka resmi

1. Temukan posisi Anda di "Liquidity / Portfolio" Raydium.

<figure><img src="../../.gitbook/assets/en-solaux-raydium2-portfolio-positions.png" alt=""><figcaption></figcaption></figure>

2. Pilih hapus, masukkan jumlah atau proporsi LP (MAX = semua) → konfirmasi dompet.

<figure><img src="../../.gitbook/assets/en-solaux-raydium2-pool-position.png" alt=""><figcaption></figcaption></figure>

<figure><img src="../../.gitbook/assets/en-solaux-raydium2-remove-liquidity.png" alt=""><figcaption></figcaption></figure>

Bisa juga memakai GTokenTool [hapus likuiditas](https://sol.gtokentool.com/zh-CN/liquidityManagement/remove) (biaya layanan **0,005 SOL**).

## Hasil dan catatan

* UI resmi kadang lambat; jika lama tidak merespons, refresh, ganti node, atau gunakan GTokenTool.
* "Kunci pool" di Solana umumnya dilakukan dengan [membakar LP](../liquidity-management/burn-liquidity.md) atau [membuat kunci](../lock/create-lock.md), bukan platform kunci terpusat.

## FAQ

### Q: Muncul base token freeze authority enabled?

**A:** Lepas otoritas freeze dulu sebelum membuat pool.

### Q: Muncul base lot size is zero?

**A:** Saldo atau jumlah sisi acuan kurang; tambah jumlah koin acuan.

## Terhubung dengan GTokenTool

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
