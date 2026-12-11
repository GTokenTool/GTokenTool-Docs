---
description: "Mint token Sui: menambah supply token yang sudah terbit di halaman manajemen token."
---

# Sui: mint token

Halaman manajemen token Sui GTokenTool memiliki fitur mint bawaan: buka "Manajemen token", cari atau pilih token, lalu beralih ke tab "Mint token" untuk menambah supply tanpa masuk halaman lain. Bisa mint ke banyak alamat sekaligus, cocok untuk pembagian reward dan menambah likuiditas.

Biaya layanan platform **1 SUI / transaksi** (mengikuti tampilan halaman), gas jaringan terpisah.

## Tutorial video

{% embed url="https://www.youtube.com/watch?v=DC1uqo8N6UU" %}

## Persiapan

1. Pasang dompet Sui Wallet (kini Slush): [Tutorial memasang dan memakai dompet Sui Wallet](sui-wallet-qian-bao-an-zhuang-shi-yong-jiao-cheng.md).
2. Siapkan minimal **2 SUI** di dompet: biaya layanan 1 SUI, ditambah gas jaringan.
3. Dompet saat ini harus memegang otoritas mint token tersebut (TreasuryCap).

## Langkah operasi

### 1. Buka manajemen token dan hubungkan dompet

Manajemen token: [https://sui.gtokentool.com/zh-CN/Token/management](https://sui.gtokentool.com/zh-CN/Token/management)

Pastikan jaringan "Mainnet" di kanan atas, klik "Hubungkan dompet"; disarankan Sui Wallet (Slush).

<figure><img src="../.gitbook/assets/en-sui2-connect-mainnet.png" alt="Hubungkan dompet di kanan atas"><figcaption><p>Pastikan mainnet di kanan atas dan klik "Hubungkan dompet"</p></figcaption></figure>

### 2. Cari atau pilih token

Masukkan alamat token di "Cari token", klik "Cari"; bisa juga langsung klik token di "Token saya".

<figure><img src="../.gitbook/assets/sui-manage-mint-pick.png" alt="Cari atau pilih token"><figcaption><p>Cari token atau pilih dari "Token saya"</p></figcaption></figure>

### 3. Beralih ke "Mint token" dan isi alamat serta jumlah

Setelah token dipilih, klik tab "Mint token" di atas halaman. Isi "alamat,jumlah" per baris di area edit; bisa juga klik "Unggah file" untuk impor; jumlah bisa dilengkapi dengan "Tambah jumlah otomatis".

<figure><img src="../.gitbook/assets/en-sui2-manage-mint.png" alt="Operasi manajemen token"><figcaption><p>Manajemen token: area operasi tab terkait</p></figcaption></figure>

### 4. Klik "Mint" dan konfirmasi di dompet

Periksa alamat dan jumlah (perhatikan desimal token), klik tombol mint, konfirmasi transaksi di popup dompet dan bayar biaya.

### 5. Lihat hasil

Setelah transaksi berhasil, halaman menampilkan hash transaksi; klik hash untuk melihat transaksi dan hasil mint di Suiscan.

## Hasil dan catatan

* Mint berhasil jika halaman menampilkan hash transaksi dan transaksi bisa dicari di Suiscan.
* Hanya dompet yang memegang otoritas mint (TreasuryCap) yang bisa mint; jika otoritas sudah dilepas atau dipindahkan, tidak bisa.
* Jumlah mint dikonversi sesuai desimal token; periksa desimal sebelum mengisi agar tidak kelebihan atau kekurangan.
* Biaya layanan mengikuti halaman (saat ini 1 SUI / transaksi), gas jaringan terpisah.

## FAQ

### Q: Di mana pintu masuk mint?

**A:** Buka "Manajemen token", cari atau pilih token, lalu klik tab "Mint token" di atas halaman; tidak perlu halaman terpisah.

### Q: Apakah bisa mint ke banyak alamat sekaligus?

**A:** Bisa. Isi "alamat,jumlah" per baris, satu alamat per baris, satu tanda tangan selesai.

### Q: Mengapa tombol mint tidak aktif?

**A:** Penyebab umum: token belum dipilih, dompet belum terhubung, atau dompet saat ini tidak memegang otoritas mint token tersebut.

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
