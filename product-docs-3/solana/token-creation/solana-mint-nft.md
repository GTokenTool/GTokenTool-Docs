---
description: "Demonstrasi langkah demi langkah membuat NFT di Solana mengikuti urutan antarmuka: hubungkan dompet, unggah gambar, isi info, atur otoritas, dan konfirmasi."
hidden: true
---

# Cara membuat NFT di Solana

Artikel ini mengikuti urutan halaman pembuatan untuk menjelaskan cara membuat NFT di Solana dengan GTokenTool: hubungkan dompet, pilih mode NFT, unggah gambar, isi info, atur otoritas, lalu konfirmasi. Setiap langkah dilengkapi tangkapan layar antarmuka, cocok untuk pengguna yang pertama kali mencoba.

Fitur ini sama dengan [Solana: tutorial membuat NFT](mint-nft.md); artikel tersebut menyertakan demo video.

## Persiapan

1. Dompet Solana ([Cara memasang dompet Phantom](https://docs.gtokentool.com/solana/auxiliary-tutorial/phantom-wallet-installation)).
2. Biaya layanan platform 0,05 SOL. Ditambah sewa akun, biaya jaringan, dan lain-lain, dompet perlu menyiapkan lebih dari 0,05 SOL; jumlah pastinya mengikuti tampilan halaman sebelum dikirim.
3. Siapkan VPN/akselerator agar jaringan lancar.
4. Gambar NFT (diunggah sebagai logo) dan info terkait.
5. Saat operasi di ponsel, gunakan Phantom atau OKX Web3 Wallet, jangan TokenPocket: TP Wallet tidak bisa mengunggah logo.

## Langkah operasi

### 1. Hubungkan dompet Phantom

Buka halaman penerbitan: [https://sol.gtokentool.com/zh-CN/Token/createToken](https://sol.gtokentool.com/zh-CN/Token/createToken), klik "Hubungkan dompet", dan pilih node jaringan **Main** (mainnet). Gambar di bawah memakai testnet; untuk pembuatan nyata pilih Main.

<figure><img src="../../.gitbook/assets/Snipaste_2025-04-15_14-36-13.png" alt=""><figcaption><p>Klik hubungkan dompet dan pilih jaringan</p></figcaption></figure>

Setelah klik "Hubungkan dompet", muncul jendela pilihan dompet; pilih Phantom dan konfirmasi di dompet. Dompet harus berisi SOL cukup untuk biaya layanan 0,05 SOL serta sewa akun dan biaya jaringan; jumlah pastinya mengikuti halaman sebelum dikirim.

<figure><img src="../../.gitbook/assets/Snipaste_2025-04-15_14-37-11.png" alt=""><figcaption><p>Pilih dompet Phantom</p></figcaption></figure>

Setelah berhasil, alamat dompet tampil di kanan atas.

<figure><img src="../../.gitbook/assets/Snipaste_2025-04-15_14-37-23.png" alt=""><figcaption><p>Alamat dompet tampil di kanan atas</p></figcaption></figure>

### 2. Pilih mode NFT

Klik dropdown "Mode token" dan pilih "NFT". Halaman beralih ke kolom pengisian NFT.

<figure><img src="../../.gitbook/assets/Snipaste_2025-04-15_14-39-09.png" alt=""><figcaption><p>Pilih mode NFT</p></figcaption></figure>

### 3. Unggah gambar NFT

Klik area Logo dan pilih gambar yang akan dijadikan NFT. Ukuran yang disarankan 1000×1000 piksel, mendukung png, jpg, gif. Jika gambar gagal diunggah, ganti jaringan lalu coba lagi. Setelah berhasil, gambar dan nama file tampil di area unggah.

<figure><img src="../../.gitbook/assets/Snipaste_2025-04-15_14-40-06.png" alt=""><figcaption><p>Unggah gambar NFT</p></figcaption></figure>

### 4. Isi info NFT

<figure><img src="../../.gitbook/assets/Snipaste_2025-04-15_14-41-36.png" alt=""><figcaption><p>Isi info NFT</p></figcaption></figure>

**Nama lengkap NFT**: nama NFT, maksimal 32 karakter.

**Simbol NFT**: singkatan NFT, maksimal 10 karakter.

**Deskripsi NFT**: penjelasan NFT ini.

### 5. Isi info opsional

Semua kolom berikut opsional; yang tidak perlu boleh dikosongkan:

<figure><img src="../../.gitbook/assets/Snipaste_2025-04-15_14-44-41.png" alt=""><figcaption><p>Isi info opsional</p></figcaption></figure>

**Situs**: tautan situs proyek.

**Telegram**: tautan Telegram.

**Twitter**: tautan Twitter (X).

**Discord**: tautan Discord.

**Tag**: maksimal 5. Masukkan konten tag lalu klik "Tambah"; tag yang tidak cocok bisa dihapus.

### 6. Atur opsi lanjutan (opsional)

Setelah menyalakan sakelar "Opsi lanjutan", Anda bisa menentukan apakah saat pembuatan melepas otoritas berikut:

<figure><img src="../../.gitbook/assets/Snipaste_2025-04-15_14-47-21.png" alt=""><figcaption><p>Opsi lanjutan</p></figcaption></figure>

**Lepas otoritas update**: setelah dilepas, metadata NFT (nama, simbol, gambar, dll.) tidak bisa diubah.

**Lepas otoritas freeze**: setelah dilepas, token di dompet pemegang tidak bisa dibekukan.

### 7. Klik "OK", selesaikan pembuatan

Setelah memeriksa semua info, klik "OK" dan konfirmasi pembayaran di jendela dompet. Setelah berhasil, halaman menampilkan jendela "Token berhasil dibuat" dengan alamat kontrak token yang bisa disalin.

<figure><img src="../../.gitbook/assets/Snipaste_2025-04-15_14-54-10.png" alt=""><figcaption><p>Pembuatan berhasil; alamat kontrak ditampilkan</p></figcaption></figure>

## Hasil dan catatan

* NFT sudah dibuat jika popup menampilkan "Token berhasil dibuat" dan alamat kontrak. Alamat bisa dicari di block explorer Solana [https://solscan.io](https://solscan.io).
* Otoritas yang sudah dilepas tidak bisa dipulihkan; pikirkan matang sebelum membuat.
* Jika gambar atau nama tidak langsung tampil di dompet, biasanya karena keterlambatan pembaruan info dompet; periksa dulu di block explorer.

## Terhubung dengan GTokenTool <a href="#lian-jie-gtokentool" id="lian-jie-gtokentool"></a>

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
