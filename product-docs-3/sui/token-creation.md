---
description: "Penerbitan token Sui sekali klik: hubungkan dompet, isi parameter, tanda tangani."
---

# Sui: membuat token

Alat penerbitan Sui GTokenTool tidak perlu menulis kode: hubungkan dompet, isi nama dan simbol, unggah logo, lalu satu tanda tangan untuk menerbitkan token ke chain Sui. Nama, simbol, dan desimal ditulis ke metadata on-chain dan tidak bisa diubah setelah terbit; total supply menentukan jumlah mint pertama.

Biaya layanan platform **10 SUI / transaksi**, gas jaringan terpisah.

## Tutorial video

{% embed url="https://www.youtube.com/watch?v=DC1uqo8N6UU" %}

## Persiapan

1. Pasang dompet Sui Wallet (kini bernama Slush): [Tutorial memasang dan memakai dompet Sui Wallet](sui-wallet-qian-bao-an-zhuang-shi-yong-jiao-cheng.md).
2. Jika kedua dompet tidak terpasang, OKX Web3 Wallet juga didukung.
3. Siapkan minimal **11 SUI** di dompet: biaya layanan 10 SUI, ditambah gas jaringan; saldo kurang membuat penerbitan gagal.
4. Untuk penerbitan dari ponsel, disarankan OKX Web3 Wallet, jangan TokenPocket — TP tidak bisa mengunggah logo.

## Langkah operasi

### 1. Buka halaman buat token dan hubungkan dompet

Buat token: [https://sui.gtokentool.com/zh-CN/Token/createToken](https://sui.gtokentool.com/zh-CN/Token/createToken)

Setelah masuk, pastikan jaringan **Mainnet** di kanan atas, klik "Hubungkan dompet", dan otorisasi di ekstensi dompet. Setelah berhasil, alamat dompet tampil di kanan atas.

<figure><img src="../.gitbook/assets/en-sui3-create-token-connect.png" alt="Hubungkan dompet di kanan atas"><figcaption><p>Pastikan mainnet di kanan atas dan klik "Hubungkan dompet"</p></figcaption></figure>

### 2. Isi informasi dasar

Area "Informasi dasar" memiliki empat kolom:

* **Nama token:** maksimal 32 karakter, hanya huruf Latin, angka, dan tanda baca Latin.
* **Simbol token:** maksimal 8 karakter, karakter pertama tidak boleh angka.
* **Desimal token:** disarankan 9; dengan desimal 9 batas total supply 10.000.000.000.
* **Total supply:** hanya bilangan bulat; semuanya dicetak ke dompet yang terhubung.

<figure><img src="../.gitbook/assets/en-sui3-create-token-base-info.png" alt="Isi informasi dasar"><figcaption><p>Informasi dasar: nama, simbol, desimal, total supply</p></figcaption></figure>

### 3. Unggah logo dan deskripsi (opsional)

* **Logo token (wajib):** mendukung PNG / JPG / GIF / WebP; unggah gambar atau tempel tautan; disarankan gambar persegi (1000×1000).
* **Deskripsi token (opsional):** satu paragraf tentang proyek, maksimal 320 karakter; ditulis ke metadata bersama logo.

### 4. Pilih opsi fitur

"Opsi fitur" mengubah kemampuan kontrak on-chain dan tidak bisa ditambahkan setelah terbit; pilih sesuai kebutuhan:

* **Aktifkan blacklist:** setelah terbit, alamat tertentu bisa dimasukkan blacklist di "Manajemen token → Blokir".
* **Akhiran kustom:** akhiran menjadi bagian nama modul di kontrak; hanya boleh huruf kecil.

<figure><img src="../.gitbook/assets/en-sui3-create-token-features.png" alt="Opsi fitur"><figcaption><p>Opsi fitur: blacklist, akhiran kustom</p></figcaption></figure>

### 5. Konfirmasi penerbitan dan tanda tangan

Periksa "Biaya deploy: **10 SUI**" (gas jaringan terpisah), klik "Terbitkan", lalu konfirmasi otorisasi dan bayar biaya di dompet:

<figure><img src="../.gitbook/assets/en-sui3-create-token-launch.png" alt="Tombol terbitkan dan biaya"><figcaption><p>Area penerbitan: biaya deploy 10 SUI</p></figcaption></figure>

Setelah deploy berhasil, transaksi dan info token bisa dilihat di [block explorer Sui](https://suiscan.xyz/):

<figure><img src="../.gitbook/assets/en-sui4-suiscan-coin-page.png" alt=""><figcaption><p>Halaman token di Suiscan</p></figcaption></figure>

<figure><img src="../.gitbook/assets/en-sui4-suiscan-token-info.png" alt="" width="497"><figcaption><p>Info token di Suiscan</p></figcaption></figure>

## Hasil dan catatan

* Penerbitan berhasil jika halaman menampilkan hash transaksi dan transaksi bisa dicari di Suiscan.
* Biaya layanan **10 SUI / transaksi**, gas jaringan terpisah; saldo kurang langsung gagal.
* Nama, simbol, desimal, dan opsi fitur ditulis ke kontrak on-chain dan **tidak bisa diubah atau ditambah setelah terbit**; periksa dengan teliti sebelum mengirim.
* Total awal dicetak seluruhnya ke dompet yang terhubung; setelah terbit, mint tambahan atau ubah metadata bisa dilakukan di "Manajemen token".
* Untuk penerbitan pertama, disarankan menguji dengan parameter kecil lalu menerbitkan versi resmi setelah yakin.

## FAQ

### Q: Apakah nama, simbol, atau total supply bisa diubah setelah terbit?

**A:** Nama, simbol, dan desimal tidak bisa diubah; total awal ditentukan saat penerbitan. Selanjutnya bisa mint tambahan lewat "Manajemen token → Mint token", tetapi perlu memegang otoritas mint.

### Q: Mengapa logo wajib diunggah?

**A:** Logo ditulis ke metadata on-chain; dompet dan block explorer membacanya untuk menampilkan ikon token; kosong membuat penerbitan gagal.

### Q: Apa gunanya blacklist dan akhiran kustom?

**A:** Blacklist memberi token kemampuan memblokir; setelah terbit dapat dioperasikan di "Manajemen token → Blokir"; akhiran kustom ditulis ke nama modul agar mudah dikenali di explorer. Keduanya tidak bisa ditambahkan setelah terbit.

### Q: Berapa biaya layanan pembuatan token?

**A:** Saat ini **10 SUI / transaksi**, ditambah gas jaringan; ikuti tampilan "Biaya deploy" di halaman.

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
