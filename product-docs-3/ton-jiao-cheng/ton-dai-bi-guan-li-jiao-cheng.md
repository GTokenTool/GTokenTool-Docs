---
description: Melihat info token, transfer, serta mint tambahan, burn, perbarui metadata, dan lepas kepemilikan.
---

# TON: kelola token (lihat, transfer, mint, burn, lepas kepemilikan)

Halaman kelola token mencantumkan Jetton yang dipegang atau dikelola dompet; buka detail token untuk melihat saldo, total supply, admin, dan metadata. Halaman detail juga menyediakan transfer, mint tambahan, burn, perbarui metadata, dan lepas kepemilikan; mint tambahan dan pelepasan kepemilikan masing-masing dikenakan biaya layanan 2 TON, gas terpisah.

## Persiapan

1. Dompet Tonkeeper ([Cara memasang dompet Tonkeeper](https://docs.gtokentool.com/ton-jiao-cheng/tonkeeper-qian-bao-an-zhuang-jiao-cheng)).
2. Dompet yang memegang atau mengelola token tujuan; untuk melihat info token saja tidak perlu menghubungkan dompet.
3. Nama, simbol, atau alamat kontrak utama Jetton tujuan.
4. Mint tambahan dan lepas kepemilikan masing-masing 2 TON biaya layanan; transfer, burn, dan perbarui metadata hanya memerlukan gas on-chain, mengikuti halaman konfirmasi dompet.

## Langkah operasi

### 1. Buka kelola token dan hubungkan dompet

Buka halaman: [https://ton.gtokentool.com/management](https://ton.gtokentool.com/management)

Klik "Hubungkan dompet" di kanan atas, pilih Tonkeeper, dan konfirmasi. Setelah terhubung, halaman mencantumkan Jetton yang dipegang atau dikelola dompet.

<figure><img src="../.gitbook/assets/ton-manage-list-2026-12.png" alt="Daftar kelola token"><figcaption><p>Kelola token: daftar, pencarian, dan buka token</p></figcaption></figure>

### 2. Temukan token

* **Dari daftar:** setelah dompet terhubung, temukan token berdasarkan nama, simbol, atau saldo di "Daftar token", lalu klik untuk masuk detail.
* **Buka berdasarkan alamat:** tempel alamat kontrak utama Jetton di kotak pencarian, klik "Buka"; tanpa menghubungkan dompet pun info token bisa dilihat.

### 3. Lihat info token

Halaman detail menampilkan nama, simbol, total supply, jumlah alamat pemegang, desimal, alamat admin, dan status metadata. Admin juga melihat pintu "Mint tambahan", "Edit token", "Lepas kepemilikan"; "Dompet saya" di kanan bisa langsung transfer.

<figure><img src="../.gitbook/assets/ton-manage-token-2026-12.png" alt="Halaman detail token"><figcaption><p>Kotak merah: mint tambahan, edit token, lepas kepemilikan</p></figcaption></figure>

### 4. Transfer

Di kartu "Dompet saya" di kanan isi:

* **Alamat dompet penerima**: alamat TON punya beberapa versi; pastikan alamat lengkap;
* **Jumlah transfer**: sesuai desimal token; halaman menampilkan saldo tersedia.

Klik "Transfer" dan konfirmasi di Tonkeeper. Transfer hanya memungut gas on-chain; platform tidak memungut biaya tambahan.

<figure><img src="../.gitbook/assets/ton-manage-transfer-2026-12.png" alt="Transfer token"><figcaption><p>Kotak merah: alamat penerima dan jumlah transfer; konfirmasi lalu klik "Transfer"</p></figcaption></figure>

### 5. Operasi admin

Halaman detail menampilkan pintu operasi sesuai otoritas dompet saat ini. Jika bukan admin, mint tambahan, edit token, dan lepas kepemilikan tidak muncul.

#### Mint tambahan

Klik "Mint tambahan" di atas, masukkan jumlah yang akan ditambah; halaman memberi tahu biaya layanan 2 TON, gas terpisah. Setelah klik "Kirim" dan konfirmasi di dompet, total supply bertambah.

<figure><img src="../.gitbook/assets/ton-manage-mint-2026-12.png" alt="Mint token tambahan"><figcaption><p>Mint tambahan: masukkan jumlah, biaya layanan 2 TON</p></figcaption></figure>

#### Perbarui metadata

Klik "Edit token" untuk mengganti logo, mengubah nama lengkap, simbol, dan deskripsi. Setelah yakin, klik "Simpan" dan konfirmasi transaksi di dompet.

<figure><img src="../.gitbook/assets/ton-manage-edit-2026-12.png" alt="Edit token"><figcaption><p>Edit token: ganti logo, ubah nama/simbol/deskripsi</p></figcaption></figure>

#### Lepas kepemilikan

Klik "Lepas kepemilikan" di samping alamat admin; popup mencantumkan hal yang tidak bisa dilakukan setelah dilepas: mengubah logo, mint tambahan, mengubah nama dan deskripsi. Setelah konfirmasi klik "Lepas"; biaya layanan 2 TON, gas terpisah, tidak dapat dibatalkan.

<figure><img src="../.gitbook/assets/ton-manage-revoke-2026-12.png" alt="Lepas kepemilikan"><figcaption><p>Lepas kepemilikan: setelah konfirmasi tidak dapat dibatalkan</p></figcaption></figure>

#### Burn

Burn mengurangi supply token dan hanya memerlukan gas on-chain; periksa jumlah dan kontrak token sebelum tanda tangan.

## Hasil dan catatan

* Setelah transfer atau operasi berhasil, saldo, total supply, dan status admin di halaman detail diperbarui; transaksi bisa diperiksa di block explorer TON.
* Mint tambahan dan lepas kepemilikan masing-masing 2 TON biaya layanan platform; operasi lain hanya gas on-chain, mengikuti halaman konfirmasi dompet.
* Setelah kepemilikan dilepas, admin menampilkan "kepemilikan sudah dilepas"; mint tambahan, ubah info, atau mengambil kembali otoritas tidak bisa lagi.
* Transfer, burn, dan lepas kepemilikan tidak dapat dibatalkan; periksa alamat, jumlah, dan kontrak token sebelum tanda tangan.

## FAQ

### Q: Token yang saya buat tidak terlihat di halaman kelola?

**A:** Pastikan dompet yang terhubung adalah dompet pembuat atau pemegang token; bisa juga tempel alamat kontrak utama Jetton, klik "Buka" untuk masuk detail.

### Q: Berapa biaya mint tambahan dan lepas kepemilikan?

**A:** Masing-masing 2 TON biaya layanan platform, gas on-chain terpisah, mengikuti halaman konfirmasi dompet.

### Q: Apakah info token masih bisa diubah setelah kepemilikan dilepas?

**A:** Tidak. Pelepasan tidak dapat dibatalkan; setelahnya mint tambahan atau ubah nama, simbol, deskripsi, dan logo tidak bisa dilakukan.

### Q: Apakah transfer dikenakan biaya layanan platform?

**A:** Tidak; platform hanya memungut gas on-chain. Setelah memastikan alamat penerima dan jumlah, konfirmasi di dompet.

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
