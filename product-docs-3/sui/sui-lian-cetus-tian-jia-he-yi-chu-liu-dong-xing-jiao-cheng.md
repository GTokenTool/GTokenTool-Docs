---
description: "Cetus Sui: menambah dan menghapus likuiditas di pool yang sudah ada."
---

# Cetus: menambah dan menghapus likuiditas

Artikel ini mendemonstrasikan menambah atau menghapus likuiditas di pool Cetus yang sudah ada. Sebelum operasi, pastikan dompet terhubung ke jaringan yang benar dan saldo cukup untuk gas.

## Tutorial video

{% embed url="https://www.youtube.com/watch?v=DC1uqo8N6UU" %}

## Persiapan

1. Pasang dan cadangkan dompet Sui Wallet (kini Slush): [Tutorial memasang dan memakai dompet Sui Wallet](sui-wallet-qian-bao-an-zhuang-shi-yong-jiao-cheng.md).
2. Beralih dompet ke mainnet dan siapkan SUI cukup untuk gas.
3. Siapkan token yang akan ditambahkan likuiditasnya, atau sudah memiliki posisi di pool.

## Langkah operasi

### 1. Lihat pool

Buka [https://app.cetus.zone/pools](https://app.cetus.zone/pools):

{% embed url="https://app.cetus.zone/pools" %}

Masukkan alamat token yang ditentukan dan klik "Semua pool":

<figure><img src="../.gitbook/assets/en-sui3-cetus-pool-search.png" alt=""><figcaption></figcaption></figure>

Info pool yang dibuat bisa ditemukan; klik entri tersebut untuk masuk detail pool:

<figure><img src="../.gitbook/assets/en-sui3-cetus-pool-results.png" alt=""><figcaption></figcaption></figure>

<figure><img src="../.gitbook/assets/en-sui3-cetus-pool-liquidity.png" alt=""><figcaption></figcaption></figure>

<figure><img src="../.gitbook/assets/image (468).png" alt=""><figcaption></figcaption></figure>

### 2. Menambah likuiditas

Umumnya cukup memakai slippage default. Pilih jumlah likuiditas yang akan ditambahkan, klik tambah likuiditas, dan konfirmasi transaksi di dompet.

<figure><img src="../.gitbook/assets/en-sui3-cetus-add-amounts.png" alt=""><figcaption></figcaption></figure>

<figure><img src="../.gitbook/assets/image (470).png" alt=""><figcaption></figcaption></figure>

### 3. Menghapus likuiditas

Umumnya cukup memakai slippage default; bisa memilih jumlah tertentu yang akan dihapus (jumlah token yang ingin diambil kembali), atau menghapus berdasarkan persentase.

Setelah dipilih, klik tombol di bawah dan konfirmasi transaksi di dompet untuk menyelesaikan penarikan.

<figure><img src="../.gitbook/assets/image (471).png" alt=""><figcaption></figcaption></figure>

<figure><img src="../.gitbook/assets/image (472).png" alt=""><figcaption></figcaption></figure>

## Hasil dan catatan

* Setelah dompet mengonfirmasi transaksi, penambahan atau penarikan langsung on-chain; perubahan posisi bisa dilihat di halaman pool Cetus.
* Pastikan jaringan dompet sama dengan jaringan pool dan saldo cukup untuk gas.
* Proses ini selesai di platform pihak ketiga Cetus; slippage, tingkat fee, dan aturan mengikuti petunjuk halaman Cetus.
* Sebelum menghapus likuiditas, pastikan jumlah dan persentase; transaksi on-chain tidak bisa dibatalkan setelah konfirmasi.

## FAQ

### Q: Penambahan likuiditas gagal, bagaimana?

**A:** Penyebab umum: saldo kurang, jaringan tidak sesuai, atau slippage terlalu rendah; tambahkan saldo, ganti jaringan, atau naikkan slippage lalu coba lagi.

### Q: Apakah bisa menghapus sebagian likuiditas?

**A:** Bisa. Mendukung penarikan berdasarkan jumlah atau persentase tertentu.

### Q: Mengapa jumlah token yang diterima berbeda dari perkiraan?

**A:** Dipengaruhi harga pool dan slippage; hasil aktual mengikuti transaksi on-chain.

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
