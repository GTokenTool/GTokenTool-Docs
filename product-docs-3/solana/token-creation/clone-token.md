---
description: Masukkan alamat kontrak token yang sudah ada; informasinya dibaca otomatis, lalu ubah dan buat token independen baru sekali klik.
---

# Solana: mengkloning token

Alat kloning token GTokenTool membaca parameter token Solana yang sudah ada (nama, simbol, desimal, total supply, deskripsi, logo, dll.) dan mengisinya otomatis ke formulir pembuatan. Anda bisa mengubahnya di atas dasar itu, lalu membuat token baru sekali klik — tanpa menulis kode dan menghindari kesalahan pengisian manual.

Hasil kloning adalah token yang benar-benar baru dan independen; alamat kontraknya berbeda dari token asli dan keduanya tidak memiliki kaitan on-chain. Cocok untuk proyek dan developer yang perlu cepat menerbitkan token sejenis, membuat prototipe, atau pengujian.

## Tutorial video

{% embed url="https://youtu.be/MtE9KJR7yBw" %}

## Persiapan

1. Satu komputer atau ponsel.
2. Dompet Solana ([Cara memasang dompet Phantom](https://docs.gtokentool.com/solana/auxiliary-tutorial/phantom-wallet-installation)).
3. Biaya layanan platform 0,05 SOL. Ditambah sewa akun, biaya jaringan, dan lain-lain, dompet perlu menyiapkan lebih dari 0,05 SOL — bisa sekitar 0,15 SOL; jumlah pastinya mengikuti tampilan halaman sebelum dikirim.
4. Alamat kontrak token yang akan dikloning (alamat token Solana yang valid).
5. Koneksi jaringan stabil. Jika operasi gagal, coba jaringan yang lebih stabil atau nyalakan mode global VPN.

## Langkah operasi

### 1. Hubungkan dompet

Buka halaman kloning token: [https://sol.gtokentool.com/zh-CN/Token/cloneToken](https://sol.gtokentool.com/zh-CN/Token/cloneToken)

Bahasa bisa diganti di kanan atas. Pilih node jaringan **Main**, lalu klik hubungkan dompet dan konfirmasi di dompet. Gambar memakai testnet; untuk operasi nyata pilih Main.

<figure><img src="../../.gitbook/assets/Snipaste_2026-12-08_16-28-19.png" alt=""><figcaption><p>Hubungkan dompet dan pilih jaringan</p></figcaption></figure>

### 2. Masukkan alamat kontrak token yang akan dikloning

Tempel alamat kontrak token di kotak input.

<figure><img src="../../.gitbook/assets/Snipaste_2026-12-08_16-28-56.png" alt=""><figcaption><p>Masukkan alamat token</p></figcaption></figure>

Jika belum tahu alamat kontrak, cari di platform harga pihak ketiga atau on-chain. Berikut lokasi alamat kontrak di beberapa platform umum:

AVE ([https://ave.ai](https://ave.ai)):

<figure><img src="../../.gitbook/assets/1 (49).png" alt=""><figcaption><p>Halaman AVE</p></figcaption></figure>

Dexscreener ([https://dexscreener.com](https://dexscreener.com)):

<figure><img src="../../.gitbook/assets/2 (42).png" alt=""><figcaption><p>Halaman Dexscreener</p></figcaption></figure>

GMGN ([https://gmgn.ai](https://gmgn.ai)):

<figure><img src="../../.gitbook/assets/3 (38).png" alt=""><figcaption><p>Halaman GMGN</p></figcaption></figure>

PUMP ([https://pump.fun](https://pump.fun)):

<figure><img src="../../.gitbook/assets/4 (32).png" alt=""><figcaption><p>Halaman PUMP</p></figcaption></figure>

### 3. Lihat info token yang terbaca

Setelah alamat diisi, alat membaca info token asli dan mengisinya otomatis ke formulir, termasuk nama lengkap, simbol, desimal, total supply, deskripsi, dan logo. Periksa hasil bacaan dan pastikan itu token yang akan dikloning.

<figure><img src="../../.gitbook/assets/Snipaste_2026-12-08_16-29-44.png" alt=""><figcaption><p>Lihat info token</p></figcaption></figure>

### 4. Ubah info kloning dan konfigurasi otoritas

Ubah item sesuai kebutuhan, misalnya mengganti nama lengkap atau mengunggah logo baru (ukuran disarankan 1000×1000 piksel, mendukung png, jpg, gif; jika gagal unggah, ganti jaringan). Item yang tidak perlu diubah biarkan apa adanya.

Lalu di konfigurasi otoritas tentukan apakah melepas otoritas update, freeze, mint, dll. Arti setiap otoritas sama dengan penerbitan biasa; lihat "Pengaturan lanjutan" di [Solana: terbitkan token sekali klik](token-creation.md).

<figure><img src="../../.gitbook/assets/Snipaste_2026-12-08_16-29-44.png" alt=""><figcaption><p>Ubah info token</p></figcaption></figure>

### 5. Kirim, selesaikan kloning

Setelah memastikan info, kirim. Saat dompet menampilkan konfirmasi transaksi, klik "`Confirm`". Setelah selesai, halaman menampilkan popup berisi alamat token baru.

<figure><img src="../../.gitbook/assets/Snipaste_2026-12-08_16-30-59.png" alt=""><figcaption><p>Konfirmasi dompet</p></figcaption></figure>

<figure><img src="../../.gitbook/assets/Snipaste_2026-12-08_16-31-57.png" alt=""><figcaption><p>Tampilan alamat kontrak token</p></figcaption></figure>

## Hasil dan catatan

* Kloning selesai jika popup menampilkan alamat token baru dan token bisa ditemukan di halaman "Kelola token".
* Alamat kontrak token baru berbeda dari token asli; ini token yang sepenuhnya independen.
* Otoritas yang sudah dilepas tidak bisa dipulihkan; periksa konfigurasi otoritas sebelum mengirim.

## FAQ

### Q: Apakah alamat kontrak (CA) hasil kloning sama?

**A:** Tidak. Di Solana, alamat kontrak (Mint Address) setiap token dihasilkan dari pasangan kunci tertentu dan unik. Meskipun metadatanya sama persis, token kloningan punya alamat kontrak baru dan merupakan proyek independen tanpa kaitan aset on-chain dengan token asli.

### Q: Berapa biaya kloning token?

**A:** Tarifnya sama dengan pembuatan token biasa: biaya layanan platform 0,05 SOL. Ditambah biaya jaringan Solana dan sewa akun, dompet perlu menyiapkan lebih dari 0,05 SOL; jumlah pastinya mengikuti tampilan halaman sebelum dikirim.

### Q: Apakah token Token-2022 bisa dikloning?

**A:** Bisa. Alat kloning terutama menyalin metadata token SPL; token Token-2022 juga didukung.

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
