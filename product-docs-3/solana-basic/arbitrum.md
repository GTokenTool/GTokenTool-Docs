---
description: Menambah likuiditas di Uniswap V3 pada Arbitrum, mengatur fee, rentang harga, dan mengonfirmasi posisi.
---

# Menambah likuiditas di Arbitrum

Arbitrum adalah Layer 2 Ethereum dengan gas lebih murah daripada mainnet. Uniswap di Arbitrum hanya tersedia dalam versi V3; artikel ini menambahkan satu posisi likuiditas terpusat memakai Uniswap V3.

## Persiapan

1. Satu dompet EVM ([Cara memasang dompet MetaMask](https://docs.gtokentool.com/fu-zhu-xin-xi/metamask-installation)), dan beralih ke Arbitrum One.
2. Siapkan ETH di dompet untuk gas di Arbitrum, serta dua token yang akan ditambahkan ke pool.
3. Pastikan pasangan trading, tingkat fee, dan rentang harga.
4. Token dengan dividen, pajak transfer, dan sejenisnya jangan ditambahkan ke Uniswap V3; gunakan SushiSwap V2.

## Langkah operasi

### 1. Hubungkan dompet dan buka Pools V3

Buka [halaman swap Uniswap](https://app.uniswap.org/swap?chain=arbitrum), beralih jaringan dompet ke Arbitrum, hubungkan dompet, lalu buka halaman Pools V3.

<figure><img src="../.gitbook/assets/en-solb-arbitrum-swap-page.png" alt=""><figcaption><p>Terhubung ke jaringan Arbitrum</p></figcaption></figure>

### 2. Buat posisi baru

Klik "New Position" dan pilih dua token yang ingin diberi likuiditas.

<figure><img src="../.gitbook/assets/en-solb-arbitrum-create-pair.png" alt=""><figcaption><p>Buat posisi baru</p></figcaption></figure>

### 3. Isi rentang harga

Atur Min Price dan Max Price. Semakin sempit rentang, semakin tinggi efisiensi modal, tetapi semakin mudah harga keluar dari rentang.

<figure><img src="../.gitbook/assets/en-solb-arbitrum-price-range.png" alt=""><figcaption><p>Atur rentang harga</p></figcaption></figure>

### 4. Pilih tingkat fee

0,05% cocok untuk pasangan stablecoin, 0,3% untuk aset umum, 1% untuk aset minor.

<figure><img src="../.gitbook/assets/en-solb-arbitrum-fee-tier.png" alt=""><figcaption><p>Pilih fee</p></figcaption></figure>

### 5. Masukkan jumlah kedua sisi

Isi jumlah kedua token sesuai petunjuk halaman, lalu periksa rasio dan estimasi info posisi.

<figure><img src="../.gitbook/assets/en-solb-arbitrum-deposit-amounts.png" alt=""><figcaption><p>Masukkan jumlah</p></figcaption></figure>

### 6. Otorisasi dan kirim

Penggunaan pertama suatu token memerlukan otorisasi, lalu konfirmasi penambahan di dompet. Setelah berhasil, NFT posisi tampil di halaman Pools.

<figure><img src="../.gitbook/assets/en-solb-arbitrum-review-deposit.png" alt=""><figcaption><p>Konfirmasi penambahan</p></figcaption></figure>

Penarikan likuiditas dilakukan di manajemen posisi pada halaman Pools yang sama.

## Hasil dan catatan

* Uniswap di Arbitrum hanya punya V3, tanpa V2; jika butuh mekanisme V2, gunakan SushiSwap V2.
* Posisi V3 adalah NFT; setelah harga keluar dari rentang, posisi berhenti menghasilkan biaya dan bisa hanya menyisakan aset satu sisi.
* Token dengan dividen, pajak transfer, dan sejenisnya jangan ditambahkan ke V3 karena bisa tidak berjalan normal.
* Menambah pool, otorisasi, dan menarik pool semuanya memerlukan gas di Arbitrum; periksa jaringan dan alamat kontrak sebelum mengirim.

## FAQ

### Q: Mengapa tidak ada Uniswap V2 di Arbitrum?

**A:** Uniswap hanya men-deploy V3 di Arbitrum. Jika perlu cara tambah pool V2, gunakan DEX yang mendukung V2 seperti SushiSwap V2.

### Q: Bagaimana mengatur rentang harga?

**A:** Sesuaikan dengan pandangan Anda terhadap harga. Rentang sempit memberi efisiensi modal lebih tinggi tetapi berhenti menghasilkan fee saat harga keluar; rentang lebar lebih tenang tetapi efisiensi modal rendah.

### Q: Apakah NFT tetap ada setelah menarik pool?

**A:** NFT posisi V3 bisa tetap ada, tetapi ditampilkan sebagai tidak aktif dan tidak lagi menghasilkan biaya.

### Q: Apakah token dividen bisa ditambahkan?

**A:** Tidak disarankan. Uniswap V3 hanya cocok untuk token standar; token berfitur harus memakai pool V2.

## Terhubung dengan GTokenTool

* **Komunitas Telegram**: [klik untuk masuk grup resmi](https://t.me/gtokentool)
* **Twitter (X)**: [ikuti kami untuk kabar terbaru](https://x.com/gtokentool)
* **Dokumentasi resmi**: [buka dokumentasi GitBook](https://docs.gtokentool.com/)
* **Kode open source**: [kunjungi repositori GitHub](https://github.com/GTokenTool/GTokenTool-Docs)
* **Tutorial video**: [berlangganan kanal YouTube](https://www.youtube.com/@GTokenTool)

> **Peringatan risiko dan penafian**
>
> GTokenTool berhak mengubah, memodifikasi, atau membatalkan pengumuman ini kapan saja dengan alasan apa pun tanpa pemberitahuan sebelumnya.
>
> Informasi di atas hanya untuk referensi. GTokenTool tidak merekomendasikan atau menjamin aset virtual, produk, atau promosi apa pun di platform ini. Harga aset virtual sangat fluktuatif, dan investasi serta perdagangan aset virtual mengandung risiko besar. **Berinvestasilah dengan hati-hati.**
