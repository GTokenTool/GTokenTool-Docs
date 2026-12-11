---
description: "Cetus Sui: membuat pool CLMM dan menyuntikkan likuiditas awal."
---

# Cetus: membuat pool dan menambah likuiditas

Cetus adalah salah satu bursa terdesentralisasi (DEX) terbesar di ekosistem Sui, memakai mekanisme mirip Uniswap V3 dengan protokol inti CLMM (concentrated liquidity market maker). Artikel ini mendemonstrasikan alur lengkap membuat pool dan menyuntikkan likuiditas awal di Cetus.

Catatan: Cetus tidak bisa membuat pool AMM; hanya pool CLMM.

## Tutorial video

{% embed url="https://www.youtube.com/watch?v=DC1uqo8N6UU" %}

## Persiapan

1. Pasang dan cadangkan dompet Sui Wallet (kini Slush): [Tutorial memasang dan memakai dompet Sui Wallet](sui-wallet-qian-bao-an-zhuang-shi-yong-jiao-cheng.md).
2. SUI cukup di dompet untuk gas.
3. Siapkan dua token untuk pasangan dan pastikan saldo cukup untuk likuiditas awal.

<figure><img src="../.gitbook/assets/en-sui3-cetus-home.png" alt=""><figcaption></figcaption></figure>

## Langkah operasi

### 1. Hubungkan dompet

Buka situs resmi Cetus: [https://app.cetus.zone/](https://app.cetus.zone/), klik "Hubungkan dompet" di kanan atas.

<figure><img src="../.gitbook/assets/en-sui3-cetus-pools-connect.png" alt=""><figcaption></figcaption></figure>

Pilih aplikasi dompet yang Anda pakai:

<figure><img src="../.gitbook/assets/en-sui3-cetus-wallet-list.png" alt=""><figcaption></figcaption></figure>

Setelah terhubung, alamat dompet tampil di kanan atas. Klik **Earn** → **Pools** di kiri atas, atau langsung buka [https://app.cetus.zone/pools](https://app.cetus.zone/pools):

{% embed url="https://app.cetus.zone/pools" %}

<figure><img src="../.gitbook/assets/en-sui3-cetus-earn-menu.png" alt=""><figcaption></figcaption></figure>

### 2. Masuk halaman buat pool

<figure><img src="../.gitbook/assets/en-sui3-cetus-pools.png" alt=""><figcaption></figcaption></figure>

### 3. Pilih pasangan token

<figure><img src="../.gitbook/assets/en-sui3-cetus-create-pool.png" alt=""><figcaption></figcaption></figure>

Edit pasangan: klik token yang ingin diganti untuk memilih token lain; masukkan alamat token untuk mencari; contoh memilih SUI dan GToken (token buatan sendiri).

<figure><img src="../.gitbook/assets/en-sui3-cetus-token-search.png" alt=""><figcaption></figcaption></figure>

Setelah dipilih, klik continue untuk lanjut:

<figure><img src="../.gitbook/assets/en-sui3-cetus-fee-tier.png" alt=""><figcaption></figcaption></figure>

<figure><img src="../.gitbook/assets/en-sui3-cetus-price-range.png" alt=""><figcaption></figcaption></figure>

### 4. Pilih jumlah setoran dan masukkan token ke pool

Tentukan jumlah setoran; token ini masuk ke pool saat pembuatan selesai:

<figure><img src="../.gitbook/assets/en-sui3-cetus-deposit-amounts.png" alt=""><figcaption></figcaption></figure>

Klik buat:

<figure><img src="../.gitbook/assets/en-sui3-cetus-create-button.png" alt=""><figcaption></figcaption></figure>

Periksa info pool yang baru diatur; setelah yakin klik tombol:

<figure><img src="../.gitbook/assets/en-sui3-cetus-preview.png" alt=""><figcaption></figcaption></figure>

Setelah diklik, konfirmasi transaksi dompet muncul:

<figure><img src="../.gitbook/assets/image (462).png" alt=""><figcaption></figcaption></figure>

Setelah dikonfirmasi, pembuatan pool dan penambahan likuiditas selesai:

<figure><img src="../.gitbook/assets/image (463).png" alt=""><figcaption></figcaption></figure>

### 5. Cari pool baru

Kembali ke halaman langkah pertama, masukkan alamat token dan klik "Semua pool". Frontend Cetus umumnya perlu sekitar 3 menit untuk menampilkan pool baru:

<figure><img src="../.gitbook/assets/en-sui3-cetus-pool-search.png" alt=""><figcaption></figcaption></figure>

Info pool yang baru dibuat bisa ditemukan:

<figure><img src="../.gitbook/assets/en-sui3-cetus-pool-results.png" alt=""><figcaption></figcaption></figure>

## Hasil dan catatan

* Pool berhasil dibuat setelah transaksi dikonfirmasi; likuiditas disuntikkan saat transaksi dikonfirmasi.
* Cetus hanya bisa membuat pool CLMM; jika perlu pool AMM, gunakan platform lain.
* Pool baru mungkin tampil dengan delay sekitar 3 menit di frontend; ini normal.
* Proses ini selesai di platform pihak ketiga Cetus; gas dan aturan pembuatan pool mengikuti petunjuk halaman Cetus.

## FAQ

### Q: Mengapa tidak bisa membuat pool AMM?

**A:** Cetus hanya mendukung pool likuiditas terpusat CLMM, bukan pool AMM tradisional; untuk pool AMM gunakan platform yang mendukung AMM.

### Q: Setelah dibuat, pool tidak terlihat di frontend?

**A:** Frontend Cetus memiliki delay sekitar 3 menit; tunggu lalu cari ulang alamat token.

### Q: Apakah setoran langsung masuk pool?

**A:** Ya. Saat transaksi pembuatan dikonfirmasi, token dengan jumlah yang ditentukan ikut masuk pool.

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
