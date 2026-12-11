---
description: Membeli domain di GoDaddy dan mengarahkannya ke situs IDO
---

# Tutorial resolusi domain

Artikel ini dibagi dua bagian: membeli domain di GoDaddy, lalu mengarahkan domain ke situs IDO GTokenTool, dan terakhir mengikat domain di konsol IDO.

## Persiapan

1. Akun GoDaddy dan metode pembayaran yang bisa dipakai.
2. Proyek IDO yang sudah dibuat (konsol bisa membuka "Pengaturan domain").
3. Domain yang direncanakan, misalnya `merekanda.com`.

## 1. Membeli domain di GoDaddy

### 1. Buka situs GoDaddy dan daftar akun

[Klik masuk situs GoDaddy](https://www.godaddy.com/)

### 2. Gulir ke paling bawah, pilih metode pembayaran

<figure><img src=".gitbook/assets/image (384).png" alt=""><figcaption><p>Pilih metode pembayaran</p></figcaption></figure>

### 3. Pilih domain yang diinginkan, masukkan ke keranjang

<figure><img src=".gitbook/assets/image (383).png" alt=""><figcaption><p>Pilih domain</p></figcaption></figure>

### 4. Klik lanjutkan, masuk keranjang

<figure><img src=".gitbook/assets/image (385).png" alt=""><figcaption><p>Masuk keranjang</p></figcaption></figure>

### 5. Klik "Saya siap membayar"

<figure><img src=".gitbook/assets/image (388).png" alt=""><figcaption><p>Siap membayar</p></figcaption></figure>

### 6. Selesaikan pembayaran

Ikuti petunjuk halaman untuk menyelesaikan pembayaran; domain muncul di "Produk saya".

## 2. Mengarahkan domain ke situs IDO

### 1. Buka halaman "Produk saya"

[Klik masuk halaman produk saya](https://account.godaddy.com/products?go_redirect=disabled)

<figure><img src=".gitbook/assets/image (389).png" alt=""><figcaption><p>Produk saya</p></figcaption></figure>

### 2. Pilih domain yang baru dibeli, klik DNS

<figure><img src=".gitbook/assets/image (390).png" alt=""><figcaption><p>Masuk pengaturan DNS</p></figcaption></figure>

### 3. Klik "Tambah record baru"

<figure><img src=".gitbook/assets/image (391).png" alt=""><figcaption><p>Tambah record baru</p></figcaption></figure>

### 4. Isi record sesuai gambar, klik simpan

* Tipe: `CNAME`
* Nama: `ido`
* Nilai: `dns.gtokentool.com`

<figure><img src=".gitbook/assets/image (393).png" alt=""><figcaption><p>Isi record CNAME</p></figcaption></figure>

### 5. Ikat domain di konsol IDO

Buka "Pengaturan domain" di konsol IDO, masukkan `ido.domainanda` (misalnya `ido.example.com`), klik konfirmasi.

<figure><img src=".gitbook/assets/image (394).png" alt=""><figcaption><p>Ikat domain di konsol</p></figcaption></figure>

### 6. Tunggu resolusi aktif

Domain baru mungkin perlu sekitar 1 jam untuk aktif, umumnya sekitar 10 menit. Setelah aktif, buka `ido.domainanda` untuk mengakses situs IDO.

## Hasil dan catatan

* Gunakan tipe record `CNAME`, jangan A record; nilainya tetap `dns.gtokentool.com`.
* Nama record hanya `ido`, tanpa akhiran domain; konsol mengikat alamat lengkap `ido.domainanda`.
* Resolusi domain baru perlu waktu, 10 menit sampai 1 jam normal; jangan mengubah record berulang saat belum bisa dibuka.
* Jika lebih dari 1 jam masih tidak bisa dibuka, periksa apakah CNAME tersimpan, lalu laporkan di grup Telegram resmi.

## FAQ

### Q: Berapa lama resolusi domain aktif?

**A:** Umumnya sekitar 10 menit; domain baru maksimal sekitar 1 jam.

### Q: Nilai CNAME diisi apa?

**A:** Tetap `dns.gtokentool.com`; nama record `ido`.

### Q: Mengapa masih tidak bisa dibuka setelah diikat?

**A:** Tunggu DNS aktif, lalu pastikan konsol mengikat `ido.domainanda` dan record CNAME tidak tertimpa record lain.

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
