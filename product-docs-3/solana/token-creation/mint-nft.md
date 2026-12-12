---
description: "Membuat NFT di Solana: pilih mode NFT, unggah gambar, isi nama dan deskripsi, serta atur otoritas."
---

# Solana: tutorial membuat NFT

Fitur pembuatan NFT GTokenTool dipakai untuk mencetak NFT (non-fungible token) di Solana: unggah gambar, isi nama, simbol, dan deskripsi, lalu konfirmasi untuk menghasilkan aset digital unik on-chain. Alat ini mengikuti standar resmi Metaplex; Anda tidak perlu memahami detail protokol atau menulis kode.

Cocok untuk seniman digital yang merilis karya, proyek yang membuat tiket atau kartu anggota NFT, serta pengguna umum yang mencetak suvenir on-chain. Untuk versi dengan tangkapan layar per langkah, lihat [Cara membuat NFT di Solana](solana-mint-nft.md).

## Tutorial video

{% embed url="https://youtu.be/Ld5lywJEUQw?si=qwP-sdUb3izH-Psy" %}

## Persiapan

1. Dompet Solana ([Cara memasang dompet Phantom](https://docs.gtokentool.com/solana/auxiliary-tutorial/phantom-wallet-installation)).
2. Biaya layanan platform 0,05 SOL. Ditambah sewa akun, biaya jaringan, dan lain-lain, dompet perlu menyiapkan lebih dari 0,05 SOL — bisa sekitar 0,07 SOL; jumlah pastinya mengikuti tampilan halaman sebelum dikirim.
3. Siapkan VPN/akselerator agar jaringan lancar.
4. Gambar NFT (diunggah sebagai logo) dan info terkait.
5. Saat operasi di ponsel, gunakan Phantom atau OKX Web3 Wallet, jangan TokenPocket: TP Wallet tidak bisa mengunggah logo.

## Langkah operasi

### 1. Hubungkan dompet Phantom

Buka halaman penerbitan: [https://sol.gtokentool.com/zh-CN/Token/createToken](https://sol.gtokentool.com/zh-CN/Token/createToken)

Klik "Hubungkan dompet", konfirmasi di dompet, dan pilih node jaringan **Main** (mainnet). Gambar di bawah memakai testnet; untuk pembuatan nyata pilih Main.

<figure><img src="../../.gitbook/assets/en-soltokb-create-connect.png" alt=""><figcaption><p>Hubungkan dompet dan pilih mainnet</p></figcaption></figure>

### 2. Pilih mode NFT dan isi info NFT

Pilih "NFT" di "Mode token"; halaman beralih ke kolom pengisian NFT. Setelah mengunggah gambar NFT, isi info berikut:

<figure><img src="../../.gitbook/assets/en-soltokb-nft-mode.png" alt=""><figcaption><p>Pilih mode NFT</p></figcaption></figure>

**Nama lengkap NFT**: nama NFT, maksimal 32 karakter.

**Simbol NFT**: singkatan NFT, maksimal 10 karakter.

**Deskripsi NFT**: penjelasan NFT ini.

### 3. Tambahkan kontak (opsional)

Jika ingin menampilkan tautan sosial proyek, nyalakan sakelar "`Tambah kontak`" dan isi yang diperlukan.

<figure><img src="../../.gitbook/assets/en-soltokb-nft-social.png" alt=""><figcaption><p>Tambah kontak</p></figcaption></figure>

**Situs**: tautan situs proyek.

**Telegram**: tautan Telegram.

**Twitter**: tautan Twitter (X).

**Discord**: tautan Discord.

### 4. Atur opsi lanjutan (opsional)

Setelah opsi lanjutan dinyalakan, Anda bisa menentukan apakah saat pembuatan melepas otoritas berikut:

<figure><img src="../../.gitbook/assets/en-soltokb-nft-advanced.png" alt=""><figcaption><p>Pengaturan otoritas</p></figcaption></figure>

* **Lepas otoritas update**: setelah dilepas, metadata NFT (nama, simbol, gambar, dll.) tidak bisa diubah.
* **Lepas otoritas freeze**: setelah dilepas, token di dompet pemegang tidak bisa dibekukan.
* **Lepas otoritas mint**: setelah dilepas, supply tambahan tidak bisa dicetak.

### 5. Klik "Confirm", buat NFT

Setelah memeriksa semua info, klik tombol "`Confirm`". Dompet menampilkan konfirmasi transaksi; klik "`Confirm`" di dompet dan bayar biaya untuk menyelesaikan pembuatan.

<figure><img src="../../.gitbook/assets/en-soltokb-nft-deploy.png" alt=""><figcaption><p>Konfirmasi dompet</p></figcaption></figure>

### 6. Lihat info NFT

Setelah berhasil, halaman menampilkan alamat kontrak token NFT yang bisa disalin.

<figure><img src="../../.gitbook/assets/image (438).png" alt=""><figcaption><p>Tampilan alamat kontrak</p></figcaption></figure>

Selanjutnya masuk ke "`Kelola token`", temukan NFT yang baru dibuat di daftar NFT untuk pengelolaan berikutnya; Anda juga bisa mencari langsung dengan alamat kontrak di kotak pencarian atas. Alamat juga bisa dicari di block explorer Solana [https://solscan.io](https://solscan.io).

<figure><img src="../../.gitbook/assets/Snipaste_2025-08-25_13-07-10.png" alt=""><figcaption><p>Info token di block explorer</p></figcaption></figure>

## Hasil dan catatan

* Pembuatan selesai jika halaman menampilkan alamat kontrak dan NFT bisa ditemukan di daftar NFT "Kelola token" atau di Solscan.
* Otoritas yang sudah dilepas tidak bisa dipulihkan; pikirkan matang sebelum membuat.

## FAQ

### Q: Apakah membuat NFT di Solana perlu open source kontrak?

**A:** Tidak. Token di Solana adalah akun yang dibuat lewat kontrak resmi yang sudah dipublikasikan; semua token SPL memakai kontrak yang sama.

### Q: Mengapa setelah dibuat dompet menampilkan token tidak dikenal atau tanpa gambar?

**A:** Info di dompet Phantom kadang terlambat; perlu waktu agar logo dan nama tampil. Anda bisa mencari alamat kontrak di block explorer Solana lebih dulu.

### Q: Apakah unggah gambar berbayar?

**A:** Tidak. Platform memakai penyimpanan IPFS dan unggahan gratis.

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
