---
description: Selama otoritas update dipertahankan, mengubah nama, simbol, logo, deskripsi, dan tautan sosial token.
---

# Solana: mengubah info token

Tutorial ini menjelaskan cara mengubah info tampilan on-chain (metadata) token yang sudah terbit, termasuk nama, simbol, logo, deskripsi, situs, dan tautan media sosial. Penggunaan umum: rebranding proyek, mengganti logo, atau memperbaiki info yang salah saat pembuatan.

Kemampuan mengubah bergantung pada otoritas update (Update Authority): hanya bisa jika otoritas update tidak dilepas saat pembuatan dan dompet yang terhubung memegang otoritas tersebut. Setelah otoritas dilepas, info tidak bisa diubah lagi.

## Tutorial video

{% embed url="https://youtu.be/6J1c61mLBfI" %}

## Persiapan

1. Dompet Solana yang memegang otoritas update token tersebut.
2. SOL cukup untuk membayar biaya: mengubah info token memerlukan 0,05 SOL.
3. Alamat token yang akan diubah, serta nama, simbol, logo, dan data baru.

## Langkah operasi

### 1. Buka halaman update token dan hubungkan dompet

Buka halaman update token: [https://sol.gtokentool.com/zh-CN/Token/management/actions/update](https://sol.gtokentool.com/zh-CN/Token/management/actions/update)

Hubungkan dompet dan pilih node jaringan **Main** (mainnet).

<figure><img src="../../.gitbook/assets/en-soltokb-update-connect.png" alt=""><figcaption><p>Hubungkan dompet dan pilih mainnet</p></figcaption></figure>

### 2. Masukkan token, pastikan otoritas update

Masukkan alamat token; halaman memuat dan menampilkan info token saat ini.

<figure><img src="../../.gitbook/assets/en-soltokb-update-loaded.png" alt=""><figcaption><p>Masukkan token untuk memuat info</p></figcaption></figure>

Jika dompet saat ini tidak punya otoritas update, halaman menampilkan bahwa perubahan tidak bisa dilakukan. Beralihlah ke dompet yang memegang otoritas update; jika otoritas update sudah dilepas, info token tidak bisa diubah lagi.

<figure><img src="../../.gitbook/assets/en-soltokb-update-noperm.png" alt=""><figcaption><p>Tampilan tanpa otoritas</p></figcaption></figure>

### 3. Isi data token baru

Setelah memastikan punya otoritas update, isi info yang diperbarui sesuai kebutuhan:

**Nama token**: nama token (misalnya GTEST), mendukung huruf Latin, Mandarin, atau campuran, maksimal 32 karakter.

**Simbol token**: singkatan token (misalnya GTT), mendukung huruf Latin, Mandarin, atau campuran, maksimal 10 karakter.

**Logo**: avatar token yang tampil di dompet dan tempat lain; ukuran maksimal 2M.

Info opsional:

**Deskripsi (opsional)**: deskripsi token.

**Situs**: tautan situs proyek.

**Telegram**: tautan Telegram.

**Twitter**: tautan Twitter (X).

**Discord**: tautan Discord.

### 4. Klik "OK", kirim perubahan

Setelah memeriksa info, klik "OK"; saat dompet menampilkan konfirmasi transaksi, klik "`Confirm`".

<figure><img src="../../.gitbook/assets/image (455).png" alt=""><figcaption><p>Konfirmasi dompet</p></figcaption></figure>

{% hint style="warning" %}
Umumnya, biaya yang berhasil dipotong berarti info sudah berhasil diubah. Jika dompet sudah memotong biaya tetapi halaman menyatakan gagal, jangan klik berulang; cari alamat kontrak di block explorer Solana untuk memastikan info sudah berubah.
{% endhint %}

### 5. Periksa apakah berhasil

Anda bisa melihat info token di dompet, atau mencari alamat token di [block explorer Solana](https://solscan.io/).

<figure><img src="../../.gitbook/assets/image (460).png" alt=""><figcaption><p>Perbandingan info on-chain</p></figcaption></figure>

## Hasil dan catatan

* Perubahan berhasil jika block explorer Solana menampilkan info baru. Data on-chain langsung diperbarui; tampilan di dompet menunggu dompet mengambil data ulang.
* Selama otoritas update tidak dilepas, secara teori info bisa diubah tanpa batas. Namun demi kelangsungan proyek jangka panjang, lakukan dengan hati-hati.

## FAQ

### Q: Info token apa yang bisa diperbarui lewat GTokenTool?

**A:** Mendukung perubahan nama lengkap, simbol, logo, deskripsi, dan tautan terkait serta metadata lain.

### Q: Berapa biaya memperbarui info token?

**A:** Memperbarui info token memerlukan 0,05 SOL.

### Q: Apakah perubahan langsung berlaku?

**A:** Ya. Data on-chain langsung diperbarui; data di dompet baru berubah setelah dompet mengambil data ulang.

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
