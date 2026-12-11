---
description: "Transfer massal Sui: satu dompet mendistribusikan SUI atau token ke banyak alamat."
---

# Sui: transfer massal

Alat distribusi massal GTokenTool memiliki empat mode: **satu ke banyak, banyak ke satu, banyak ke banyak, dan transfer relay**. Tutorial ini membahas "satu ke banyak" yang paling umum: mengirim SUI atau token dari satu dompet ke banyak alamat. Mendukung tempel alamat atau unggah daftar Excel / CSV / TXT, nominal seragam atau acak rentang.

Biaya layanan platform **2 SUI / transaksi** (mengikuti halaman), gas jaringan terpisah.

## Tutorial video

{% embed url="https://www.youtube.com/watch?v=DC1uqo8N6UU" %}

## Persiapan

1. Pasang dompet Sui Wallet (kini Slush): [Tutorial memasang dan memakai dompet Sui Wallet](sui-wallet-qian-bao-an-zhuang-shi-yong-jiao-cheng.md).
2. SUI cukup di dompet: selain nominal transfer, juga biaya layanan dan gas jaringan.
3. Siapkan daftar alamat penerima (satu per baris, boleh dengan jumlah).

## Langkah operasi

### 1. Buka halaman transfer massal

Transfer massal: [https://sui.gtokentool.com/zh-CN/batchTool/batchTransfer/Token](https://sui.gtokentool.com/zh-CN/batchTool/batchTransfer/Token)

Pastikan jaringan "Mainnet" di kanan atas, klik "Hubungkan dompet". "Modul ini" di kanan memungkinkan beralih antar empat mode; saat ini "satu ke banyak".

<figure><img src="../.gitbook/assets/en-sui3-sui-header.png" alt="Hubungkan dompet di kanan atas"><figcaption><p>Pastikan mainnet di kanan atas dan klik "Hubungkan dompet"</p></figcaption></figure>

### 2. Pilih token yang akan dikirim

Di "Objek airdrop" klik token untuk memilih SUI atau token tertentu; di kanan tampil tipe token, desimal, dan saldo dompet.

<figure><img src="../.gitbook/assets/en-sui3-batch-airdrop-token.png" alt="Pilih token airdrop"><figcaption><p>Objek airdrop: pilih token dan lihat saldo</p></figcaption></figure>

### 3. Isi alamat penerima

Di "Alamat penerima" isi alamat dan jumlah per baris (`alamat,jumlah`); bisa juga:

* **Unggah file**: impor Excel / CSV / TXT (tabel berisi kolom alamat dan jumlah);
* **Tempel langsung**: satu per baris, atau dipisahkan koma/spasi;
* Jika hanya mengisi alamat, lengkapi dengan "Nominal seragam" di kanan.

<figure><img src="../.gitbook/assets/en-sui3-batch-recipients.png" alt="Isi alamat penerima"><figcaption><p>Alamat penerima: unggah file atau isi alamat dan jumlah per baris</p></figcaption></figure>

### 4. Atur jumlah

Di area "Jumlah" pilih "Nominal seragam" atau "Acak rentang", masukkan jumlah lalu klik "Terapkan ke semua N":

* **Nominal seragam**: semua alamat mendapat jumlah sama;
* **Acak rentang**: jumlah acak antara minimum/maksimum untuk setiap alamat.

<figure><img src="../.gitbook/assets/en-sui3-batch-amounts.png" alt="Atur jumlah"><figcaption><p>Jumlah: nominal seragam atau acak rentang, terapkan ke semua</p></figcaption></figure>

### 5. Kirim dan konfirmasi di dompet

Periksa alamat penerima dan jumlah (jumlah harus berpasangan per baris dengan alamat di kiri), klik tombol kirim, dan konfirmasi transaksi di dompet.

<figure><img src="../.gitbook/assets/en-sui3-batch-fee.png" alt="Biaya dan kirim"><figcaption><p>Area biaya: periksa total dan biaya layanan lalu kirim</p></figcaption></figure>

## Hasil dan catatan

* Batch sudah terkirim jika halaman menampilkan berhasil dan transaksi bisa dicari di Suiscan.
* Biaya layanan **2 SUI / transaksi** (mengikuti halaman), gas jaringan terpisah.
* Alamat dan jumlah harus berpasangan per baris; jumlah tidak sama membuat validasi gagal.
* Mendukung unggah Excel / CSV / TXT atau tempel langsung; periksa alamat di halaman sebelum mengirim.
* Jika alamat banyak, diproses per batch dan perlu konfirmasi per batch di dompet.

## FAQ

### Q: Apakah setiap alamat bisa menerima jumlah berbeda?

**A:** Bisa. Isi `alamat,jumlah` per baris, atau gunakan "Acak rentang" untuk menghasilkan jumlah berbeda otomatis.

### Q: Format daftar apa yang didukung?

**A:** Tempel langsung, Excel, CSV, TXT; tabel harus berisi kolom alamat dan jumlah; halaman menyediakan unduhan templat.

### Q: Di mana tiga mode lainnya?

**A:** "Modul ini" di kanan halaman bisa beralih ke "banyak ke satu, banyak ke banyak, transfer relay".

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
