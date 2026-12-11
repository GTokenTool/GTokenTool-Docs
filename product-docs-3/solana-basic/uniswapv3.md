---
description: Menambah atau menghapus posisi di likuiditas terpusat Uniswap V3, mengatur fee dan rentang harga.
---

# Uniswap V3: tambah / hapus likuiditas

Uniswap V3 memakai "likuiditas terpusat": Anda bisa menyediakan likuiditas hanya dalam rentang harga tertentu, sehingga efisiensi modal lebih tinggi daripada V2, tetapi ketika harga keluar dari rentang, posisi berhenti menghasilkan biaya. Token dengan dividen, pajak transfer, dan sejenisnya hanya boleh memakai V2, bukan V3.

## Persiapan

1. Satu dompet EVM ([Cara memasang dompet MetaMask](https://docs.gtokentool.com/fu-zhu-xin-xi/metamask-installation)), dan beralih ke jaringan terkait.
2. Siapkan koin native di dompet untuk gas, serta dua token yang akan ditambahkan ke pool.
3. Pastikan pasangan trading, tingkat fee, dan rentang harga.
4. Token berfitur (dividen, pajak transfer, dll.) jangan ditambahkan ke V3.

## Langkah operasi

### 1. Buka Pools dan buat posisi baru

Klik "Pools" → "+ New Position", lalu pilih dua token.

<figure><img src="../.gitbook/assets/en-solb-uniswap-v3-create-position.png" alt=""><figcaption><p>Buat posisi V3 baru</p></figcaption></figure>

### 2. Pilih tingkat fee

0,05% cocok untuk pasangan stablecoin, 0,3% untuk aset umum, 1% untuk aset minor. Semakin tinggi fee, semakin besar pendapatan per transaksi, tetapi transaksi bisa lebih sepi.

### 3. Atur rentang harga

Min Price adalah harga terendah, Max Price harga tertinggi, dan Current Price harga saat ini. Semakin sempit rentang, semakin tinggi efisiensi modal, tetapi semakin mudah harga keluar dari rentang dan berhenti menghasilkan fee.

<figure><img src="../.gitbook/assets/en-solb-uniswap-v3-price-range.png" alt=""><figcaption><p>Atur rentang harga</p></figcaption></figure>

### 4. Masukkan jumlah dan otorisasi

Penyediaan likuiditas pertama untuk suatu token memerlukan otorisasi. Contoh USDT: klik "Approve USDT", lalu setelah berhasil klik "Add".

<figure><img src="../.gitbook/assets/en-solb-uniswap-v3-deposit-amounts.png" alt=""><figcaption><p>Otorisasi dan masukkan jumlah</p></figcaption></figure>

### 5. Konfirmasi penambahan

Klik "Add" lagi untuk konfirmasi dan tunggu transaksi on-chain. Setelah berhasil, posisi terlihat di halaman Pools.

<figure><img src="../.gitbook/assets/en-solb-uniswap-v3-create-review.png" alt=""><figcaption><p>Konfirmasi penambahan likuiditas</p></figcaption></figure>

### 6. Lihat bukti posisi

Klik "In range" untuk melihat NFT yang mewakili posisi tersebut. NFT menampilkan pasangan, fee, ID, dan rentang harga.

<figure><img src="../.gitbook/assets/en-solb-uniswap-v3-position-nft.png" alt=""><figcaption><p>NFT posisi V3</p></figcaption></figure>

### 7. Hapus likuiditas

Di halaman Pools klik "Remove Liquidity", masukkan jumlah yang ingin ditarik; untuk menarik semua klik `Max`, lalu klik "Remove".

<figure><img src="../.gitbook/assets/en-solb-uniswap-v3-remove-modal.png" alt=""><figcaption><p>Hapus likuiditas</p></figcaption></figure>

Konfirmasi sekali lagi dan tunggu on-chain. Setelah ditarik, NFT posisi masih tersimpan, tetapi di Uniswap ditampilkan sebagai Inactive (tidak aktif).

<figure><img src="../.gitbook/assets/en-solb-uniswap-v3-remove-review.png" alt=""><figcaption><p>Konfirmasi penarikan</p></figcaption></figure>

## Hasil dan catatan

* Posisi V3 berupa NFT yang mewakili likuiditas Anda pada rentang harga tertentu; setelah ditarik, NFT bisa tetap ada tetapi statusnya tidak aktif.
* V3 tidak mendukung kontrak kompleks seperti dividen LP atau dividen pemegang — hanya token standar; token berfitur wajib memakai V2.
* Setelah harga keluar dari rentang, posisi berhenti menghasilkan fee dan bisa hanya menyisakan aset satu sisi; Anda perlu menyesuaikan rentang secara aktif.
* Pool V3 tidak semudah V2 untuk dikunci di platform lock pihak ketiga; pastikan dulu sebelum berkomitmen likuiditas jangka panjang.
* Uniswap di Arbitrum hanya punya V3; jika butuh mekanisme V2, gunakan SushiSwap V2.

## FAQ

### Q: Bagaimana memilih V3 atau V2?

**A:** Untuk token standar dan efisiensi modal lebih tinggi, gunakan V3; untuk token dengan dividen, pajak transfer, atau mekanisme lain, gunakan V2.

### Q: Apakah rentang harga lebih sempit selalu lebih baik?

**A:** Semakin sempit, efisiensi modal semakin tinggi, tetapi harga lebih mudah keluar dari rentang dan berhenti menghasilkan fee. Sesuaikan dengan pandangan harga Anda, jangan hanya mengejar hasil tertinggi.

### Q: Mengapa NFT posisi masih terlihat setelah ditarik?

**A:** Posisi V3 adalah NFT. Setelah likuiditas ditarik, NFT bisa tetap ada, tetapi di Uniswap ditandai tidak aktif dan tidak lagi menghasilkan biaya.

### Q: Apakah pool V3 bisa dikunci?

**A:** Dukungan platform lock pihak ketiga untuk V3 terbatas. Jika perlu komitmen penguncian jangka panjang, buat pool V2 dulu lalu gunakan alat kunci.

### Q: Mengapa token dividen tidak bisa masuk V3?

**A:** V3 hanya mendukung ERC-20 standar; mekanisme seperti dividen dan pajak transfer bisa tidak berjalan di pool V3, bahkan membuat transaksi gagal.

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
