---
description: "Buat pool likuiditas Cetus di Sui: pilih pasangan token, harga awal, dan jumlah setoran."
---

# Sui: membuat stable pool Cetus

Alat buat likuiditas GTokenTool bisa membuat pool likuiditas token di Cetus: hubungkan dompet, pilih koin dasar dan koin acuan, isi harga awal dan jumlah setoran, lalu setelah konfirmasi tanda tangani di dompet untuk membuat pool dan menyuntikkan likuiditas.

Biaya layanan platform **1 SUI / transaksi**, biaya pembuatan pool resmi Cetus dan gas jaringan dibayar terpisah.

## Tutorial video

{% embed url="https://www.youtube.com/watch?v=DC1uqo8N6UU" %}

## Persiapan

1. Pasang dompet Sui Wallet (kini Slush): [Tutorial memasang dan memakai dompet Sui Wallet](sui-wallet-qian-bao-an-zhuang-shi-yong-jiao-cheng.md).
2. Siapkan **dua token** (koin dasar dan koin acuan) serta SUI cukup di dompet.
3. Pastikan saldo kedua token cukup; jika tidak, penambahan gagal.

## Langkah operasi

### 1. Buka buat likuiditas dan hubungkan dompet

Buat likuiditas: [https://sui.gtokentool.com/zh-CN/LiquidityManagement/createPool](https://sui.gtokentool.com/zh-CN/LiquidityManagement/createPool)

Pastikan jaringan "Mainnet" di kanan atas, klik "Hubungkan dompet"; disarankan Sui Wallet (Slush).

<figure><img src="../.gitbook/assets/en-sui3-sui-header.png" alt="Hubungkan dompet di kanan atas"><figcaption><p>Pastikan mainnet di kanan atas dan klik "Hubungkan dompet"</p></figcaption></figure>

### 2. Pilih koin dasar dan koin acuan

* **Koin dasar**: pilih token yang Anda terbitkan atau akan ditambahkan ke pool (setelah dompet terhubung, pilih dari token dompet);
* **Koin acuan**: klik dropdown koin acuan dan pilih SUI, USDC, atau USDT.

<figure><img src="../.gitbook/assets/en-sui3-cetus-stable-pair.png" alt="Pilih pasangan token"><figcaption><p>Pasangan token: koin dasar dan koin acuan</p></figcaption></figure>

### 3. Atur harga awal

"Harga pembukaan" berarti berapa koin acuan untuk 1 koin dasar; misalnya isi `0,001` berarti 1 koin dasar dihargai 0,001 koin acuan.

<figure><img src="../.gitbook/assets/en-sui3-cetus-stable-price.png" alt="Atur harga awal"><figcaption><p>Harga pembukaan: jumlah koin acuan untuk 1 koin dasar</p></figcaption></figure>

### 4. Isi jumlah setoran

Isi jumlah koin acuan; jumlah koin dasar dihitung otomatis sesuai harga awal; bisa juga memakai rasio pintasan 20% / 50% / 80% / 100%.

<figure><img src="../.gitbook/assets/en-sui3-cetus-stable-amounts.png" alt="Isi jumlah setoran"><figcaption><p>Jumlah setoran: isi koin acuan, koin dasar dihitung otomatis</p></figcaption></figure>

### 5. Klik "Buat" dan tanda tangani

Periksa pasangan token, harga awal, jumlah, serta "Biaya 1 SUI" di halaman, klik tombol buat, lalu konfirmasi transaksi dan bayar biaya pembuatan pool di dompet.

<figure><img src="../.gitbook/assets/en-sui3-cetus-stable-create.png" alt="Buat dan biaya"><figcaption><p>Periksa biaya 1 SUI, klik tombol dan tanda tangani di dompet</p></figcaption></figure>

## Hasil dan catatan

* Pembuatan pool berhasil jika halaman menampilkan hash transaksi dan pool bisa dicari di Suiscan / Cetus.
* Harga awal menentukan harga pembukaan pool; periksa sebelum mengirim; setelah dibuat, harga ditentukan transaksi pool.
* Kedua token harus punya saldo cukup; jika salah satu kurang, proses gagal.
* Biaya layanan platform **1 SUI / transaksi**, biaya pembuatan pool resmi Cetus dan gas jaringan terpisah, mengikuti halaman.

## FAQ

### Q: Pool jenis apa yang dibuat?

**A:** Alat ini membuat pool likuiditas di Cetus; halaman menampilkan biaya saat ini dan pasangan token yang didukung.

### Q: Bagaimana mengisi harga awal?

**A:** Isi berapa koin acuan untuk 1 koin dasar. Misalnya 1 koin dasar dihargai 0,01 USDT, isi 0,01.

### Q: Pembuatan pool gagal, bagaimana?

**A:** Penyebab umum: saldo kedua token kurang, harga awal tidak wajar, atau jaringan padat; tambahkan saldo, periksa parameter, lalu coba lagi.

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
