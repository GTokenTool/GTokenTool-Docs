---
description: "Men-deploy koleksi NFT ERC-721: atur nama, simbol, deskripsi, jumlah, dan sampul; setelah dibuat bisa terus mint."
---

# Membuat NFT

Membuat NFT berarti men-deploy koleksi ERC-721 on-chain. Setelah koleksi dibuat, Anda bisa terus mint ke alamat mana pun; nama, simbol, deskripsi, dan sampul bisa diubah nanti di konsol.

Halaman ini hanya membuat koleksi, tanpa penjualan berbayar dan bonus undangan. Untuk mint berbayar, lihat [Penjualan NFT](nft-sale.md).

## Persiapan

1. Satu dompet EVM ([Cara memasang dompet MetaMask](https://docs.gtokentool.com/fu-zhu-xin-xi/metamask-installation)), dengan koin native untuk biaya deploy dan gas.
2. Nama, simbol, dan deskripsi NFT.
3. Satu gambar sampul. Bisa diunggah, atau langsung isi tautan `ipfs://` atau `https://`.
4. Tentukan batas jumlah penerbitan; halaman mendukung maksimal 7000.

## Langkah operasi

### 1. Hubungkan dompet dan pilih jaringan

Buka [https://www.gtokentool.com/nft?chainId=56](https://www.gtokentool.com/nft?chainId=56), hubungkan dompet. Jaringan saat ini harus sudah men-deploy factory koleksi NFT; halaman akan langsung memberi tahu apakah didukung.

<figure><img src="../.gitbook/assets/en-ft-nft-collection-form.png" alt=""><figcaption><p>Isi info koleksi NFT</p></figcaption></figure>

### 2. Isi info koleksi

<figure><img src="../.gitbook/assets/en-ft-nft-fields.png" alt=""><figcaption><p>Isi nama, simbol, jumlah, alamat kepemilikan, dan sampul</p></figcaption></figure>

* **Nama NFT**: nama koleksi, misalnya `G Token Pass`.
* **Simbol NFT**: simbol koleksi, misalnya `GTP`.
* **Deskripsi NFT**: ditulis ke kontrak, boleh kosong.
* **Jumlah NFT**: jumlah penerbitan maksimum koleksi, tidak boleh lebih dari 7000.
* **Alamat kepemilikan**: default dompet saat ini, bisa diubah ke alamat lain.
* **Logo Url**: unggah gambar sampul, atau tempel tautan gambar.

Halaman menghitung alamat kontrak hasil deploy lebih dulu; bisa diperiksa sebelum membuat.

### 3. Buat

Periksa biaya deploy lalu klik `Buat NFT`, dan bayar biaya serta gas di dompet. Setelah berhasil, halaman menampilkan alamat kontrak NFT.

<figure><img src="../.gitbook/assets/en-ft-nft-submit.png" alt=""><figcaption><p>Periksa biaya deploy lalu klik "Buat NFT"</p></figcaption></figure>

## Hasil dan catatan

* Di [NFT saya](https://www.gtokentool.com/nft/mine?chainId=56) Anda bisa melihat semua koleksi yang pernah dibuat; klik "Konsol" untuk masuk manajemen.
* Di konsol Anda bisa mengubah nama dan sampul, serta terus mint ke alamat mana pun.
* Jika ingin harga, batas pembelian, dan bonus referral, gunakan [Penjualan NFT](nft-sale.md) untuk men-deploy kontrak penjualan terpisah.

## FAQ

### Q: Apa bedanya membuat NFT dan penjualan NFT?

**A:** Membuat NFT hanya men-deploy koleksi yang bisa di-mint sesuai kebutuhan; penjualan NFT men-deploy kontrak penjualan dengan harga, koin pembayaran, batas pembelian, dan bonus undangan, cocok untuk penjualan publik.

### Q: Berapa maksimal NFT dalam satu koleksi?

**A:** Halaman membatasi maksimal 7000.

### Q: Format gambar apa yang didukung?

**A:** JPG, PNG, GIF, SVG, dan format umum lain; Anda juga bisa langsung mengisi tautan `ipfs://` atau `https://`.

### Q: Apakah nama dan sampul bisa diubah setelah dibuat?

**A:** Bisa. Setelah koleksi dibuat, nama, simbol, deskripsi, dan sampul bisa diubah di konsol.

### Q: Di chain mana NFT dibuat?

**A:** Di jaringan yang Anda pilih saat ini. Setelah berganti jaringan, yang dibuat adalah kontrak di chain lain.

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
