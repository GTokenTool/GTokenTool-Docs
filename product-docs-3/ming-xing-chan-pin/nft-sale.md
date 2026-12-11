---
description: Men-deploy kontrak penjualan NFT dengan mint berbayar dan bonus undangan hingga 8 level; atur harga, koin pembayaran, dan batas per alamat.
---

# Penjualan NFT

Penjualan NFT men-deploy kontrak dengan mint berbayar on-chain: pengguna melakukan mint sesuai harga dan koin pembayaran yang Anda atur, dan referrer mendapat bonus sesuai level. Harga, koin pembayaran, jumlah maksimum, dan batas per alamat diatur saat pembuatan, lalu bisa disesuaikan di konsol.

Jika hanya ingin koleksi NFT yang bisa terus di-mint tanpa harga dan bonus, gunakan [Membuat NFT](nft-minting.md).

## Persiapan

1. Satu dompet EVM ([Cara memasang dompet MetaMask](https://docs.gtokentool.com/fu-zhu-xin-xi/metamask-installation)), dengan koin native untuk biaya deploy dan gas.
2. Nama, simbol, dan deskripsi penjualan.
3. Satu gambar NFT; bisa diunggah atau diisi tautan `ipfs://` / `https://`.
4. Tentukan harga mint, koin pembayaran, jumlah mint maksimum, dan batas per alamat.
5. Jika mengaktifkan bonus undangan, rencanakan rasio hingga 8 level.

## Langkah operasi

### 1. Hubungkan dompet dan pilih jaringan

Buka [https://www.gtokentool.com/nft/sale?chainId=56](https://www.gtokentool.com/nft/sale?chainId=56), hubungkan dompet. Halaman akan memeriksa apakah jaringan saat ini sudah men-deploy factory penjualan NFT.

<figure><img src="../.gitbook/assets/en-ft-sale-form.png" alt=""><figcaption><p>Isi parameter penjualan NFT</p></figcaption></figure>

### 2. Isi info dasar

<figure><img src="../.gitbook/assets/en-ft-sale-basics.png" alt=""><figcaption><p>Isi nama penjualan, kontrak NFT, dan koin pembayaran</p></figcaption></figure>

* **Nama penjualan**: misalnya `G Token Pass`.
* **Simbol penjualan**: misalnya `GTP`.
* **Deskripsi penjualan**: ditampilkan di halaman mint.

### 3. Isi materi tampilan

<figure><img src="../.gitbook/assets/en-ft-sale-artwork.png" alt=""><figcaption><p>Unggah sampul dan materi tampilan</p></figcaption></figure>

* **Gambar NFT**: gambar yang tampil di halaman mint; bisa diunggah atau ditempel tautannya.
* **Tautan grup**: tautan grup Telegram, misalnya `https://t.me/gtoken`, yang ditampilkan ke peserta.

### 4. Atur aturan penjualan

<figure><img src="../.gitbook/assets/en-ft-sale-rules.png" alt=""><figcaption><p>Atur harga, batas pembelian, dan waktu</p></figcaption></figure>

* **Harga mint**: berapa yang dibayar pengguna untuk mint satu NFT.
* **Koin pembayaran**: pilih koin pembayaran umum di chain tersebut, atau isi alamat ERC-20 manual.
* **Jumlah mint maksimum**: berapa NFT maksimum yang dijual pada putaran ini.
* **Alamat penerima**: dana yang dibayar pengguna langsung masuk ke sini; default dompet saat ini.
* **Batas mint per alamat**: maksimal mint per alamat; kosong berarti tanpa batas.

### 5. Atur bonus undangan (opsional)

Maksimal 8 level; setiap level mengembalikan persentase dari nilai mint kepada referrer pada level terkait. Klik `Tambah satu level` untuk menambah, klik `✕` di kanan untuk menghapus.

### 6. Periksa biaya dan buat

Di bawah halaman ditampilkan:

* **Biaya layanan deploy**: dihitung sesuai chain saat ini, mengikuti tampilan halaman.
* **Biaya platform**: 2% dari nilai penjualan NFT.

Setelah yakin, klik `Buat penjualan NFT`, lalu bayar biaya dan gas di dompet. Setelah berhasil, halaman menampilkan alamat kontrak penjualan.

<figure><img src="../.gitbook/assets/en-ft-sale-submit.png" alt=""><figcaption><p>Periksa biaya lalu buat penjualan</p></figcaption></figure>

## Hasil dan catatan

* Di [Penjualan NFT saya](https://www.gtokentool.com/nft/sales?chainId=56) Anda bisa melihat semua kontrak penjualan yang pernah dibuat; klik "Konsol" untuk masuk manajemen.
* Di konsol Anda bisa mengubah harga mint, bonus undangan, dan kuota mint, serta terus melakukan mint.
* Kirim tautan penjualan ke pengguna agar mereka bisa ikut mint sesuai aturan yang Anda atur.

## FAQ

### Q: Apa bedanya penjualan NFT dan membuat NFT?

**A:** Membuat NFT hanya men-deploy koleksi; penjualan NFT men-deploy kontrak penjualan dengan harga, koin pembayaran, batas pembelian, dan bonus undangan, cocok untuk penjualan publik.

### Q: Apakah bisa menerima pembayaran dengan token sendiri?

**A:** Bisa. Koin pembayaran mendukung koin umum di chain tersebut, dan Anda juga bisa mengisi alamat token ERC-20 apa pun secara manual.

### Q: Bonus undangan maksimal berapa level?

**A:** Maksimal 8 level; setiap level mengembalikan persentase dari nilai mint kepada referrer pada level terkait.

### Q: Setelah dibuat, apakah harga dan batas bisa diubah?

**A:** Bisa. Harga mint, bonus undangan, dan kuota mint bisa disesuaikan di konsol.

### Q: Bagaimana biaya platform dipungut?

**A:** 2% dari nilai penjualan NFT, diselesaikan saat pengguna membayar mint; saat deploy dikenakan biaya layanan deploy terpisah.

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
