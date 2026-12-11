---
description: Menambah likuiditas pasangan trading token di Uniswap V2
---

# Tutorial menambah likuiditas Uniswap

Uniswap adalah bursa terdesentralisasi yang paling umum dipakai di Ethereum. Artikel ini mengikuti alur standar Uniswap V2: memadukan token dengan ETH (atau token lain) menjadi satu pasangan trading, lalu menambah likuiditas.

## Persiapan

1. Satu dompet EVM (misalnya MetaMask), dengan dua aset yang akan ditambahkan.
2. ETH yang cukup di dompet untuk membayar gas.
3. Alamat kontrak token yang benar; hindari token palsu dengan nama sama.
4. Halaman likuiditas Uniswap V2.

## Langkah operasi

### 1. Buka halaman buat likuiditas Uniswap dan hubungkan dompet

[Buka halaman tambah likuiditas Uniswap](https://app.uniswap.org/positions/create/v2)

Setelah terbuka, klik hubungkan dompet di kanan atas.

<figure><img src=".gitbook/assets/en-misc-uniswap-connect-modal.png" alt=""><figcaption><p>Buka Uniswap</p></figcaption></figure>

<figure><img src=".gitbook/assets/en-misc-uniswap-wallet-list.png" alt=""><figcaption><p>Hubungkan dompet</p></figcaption></figure>

### 2. Pilih V2

V2 adalah versi lama Uniswap dengan antarmuka dan operasi yang lebih sederhana; cocok untuk penambahan likuiditas pertama kali.

### 3. Masukkan alamat pasangan trading

Pilih atau tempel alamat kontrak kedua token untuk membentuk pasangan trading yang akan diberi likuiditas.

### 4. Masukkan jumlah yang akan ditambahkan

Isi jumlah kedua token sesuai petunjuk halaman; sistem menghitung kebutuhan sisi lain berdasarkan rasio pool saat ini.

### 5. Tinjau dan buat

Klik "Tinjau", setelah yakin klik "Buat", lalu konfirmasi transaksi di dompet.

<figure><img src=".gitbook/assets/en-misc-uniswap-amounts.png" alt="" width="375"><figcaption><p>Masukkan jumlah</p></figcaption></figure>

<figure><img src=".gitbook/assets/image (401).png" alt="" width="360"><figcaption><p>Konfirmasi dompet</p></figcaption></figure>

## Hasil dan catatan

* Setelah berhasil, Anda memperoleh LP Token dan mendapat bagian biaya transaksi pasangan tersebut.
* Penambahan likuiditas pertama untuk suatu token umumnya memerlukan otorisasi (Approve), lalu konfirmasi penambahan.
* Saat menarik, kedua token diambil sesuai rasio saat itu; jumlahnya bisa berbeda dari saat disetor — inilah impermanent loss.
* Setiap langkah memerlukan gas; periksa nominal dan alamat kontrak di dompet sebelum mengirim.

## FAQ

### Q: Bagaimana aset saya berubah setelah menambah likuiditas?

**A:** Anda memperoleh LP Token dan mendapat bagian biaya transaksi pasangan tersebut (umumnya 0,3%). Pendapatan terakumulasi di pool dan diambil bersama saat penarikan.

### Q: Mengapa tombol tambah likuiditas berwarna abu-abu?

**A:** Kemungkinan penyebab:

* Dompet belum terhubung (misalnya MetaMask).
* Saldo token tidak cukup.
* Kontrak belum diotorisasi untuk memakai token.
* Jumlah yang diisi 0 atau tidak valid.

### Q: Mengapa jumlah token yang kembali lebih sedikit daripada saat disetor?

**A:** Bisa karena impermanent loss atau perubahan harga token. Jika salah satu token naik tajam, saat penarikan Anda menerima lebih banyak token yang turun dan lebih sedikit token yang naik.

### Q: Apakah bisa keluar kapan saja setelah menambah likuiditas?

**A:** Bisa, tetapi perlu membayar gas. Saat keluar, kedua token diambil sesuai rasio saat itu (termasuk pendapatan biaya yang terakumulasi).

### Q: Mengapa salah satu token di pasangan tampil "-"?

**A:** Bisa karena token baru atau likuiditasnya minim. Berhati-hatilah — pool seperti ini bisa sangat berisiko.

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
