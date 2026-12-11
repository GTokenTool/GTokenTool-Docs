---
description: Rincian alur penerbitan token TON sekali klik
---

# TON: terbitkan token sekali klik

**Alat penerbitan token TON sekali klik** dirancang untuk proyek dan developer yang perlu menerbitkan aset dengan cepat di TON. Dengan **tanpa coding, konfirmasi on-chain cepat, serta aman dan patuh**, alat ini mendukung parameter token kustom dan deploy kontrak sekali klik.

Di situs TON GTokenTool, isi nama token, simbol, desimal, jumlah mint awal, deskripsi, dan logo; hubungkan dompet lalu tanda tangani transaksi deploy untuk menerbitkan token Jetton di TON tanpa menulis kode.

## Tutorial video

{% embed url="https://youtu.be/O-lJQJFjF0A" %}

## Persiapan

1. Dompet Tonkeeper ([Cara memasang dompet Tonkeeper](https://docs.gtokentool.com/ton-jiao-cheng/tonkeeper-qian-bao-an-zhuang-jiao-cheng)).
2. Biaya layanan platform **5 TON**; gas on-chain dibayar terpisah sesuai halaman konfirmasi dompet. Siapkan 5 TON untuk biaya layanan dan sedikit gas.
3. Logo token: gambar maksimal 1M, disarankan PNG 256×256 latar transparan; bisa juga memakai tautan gambar.
4. Info token: nama lengkap, simbol, desimal (default 9), jumlah mint awal, deskripsi (opsional).
5. Default memakai mainnet TON; testnet tambahkan `?testnet` di URL.

## Langkah operasi

### 1. Hubungkan dompet

Buka halaman penerbitan [https://ton.gtokentool.com/create](https://ton.gtokentool.com/create), klik "Hubungkan dompet" di kanan atas.

Di jendela popup pilih **Wallets**, lalu **Tonkeeper**, dan konfirmasi koneksi di dompet.

<figure><img src="../.gitbook/assets/en-ton2-connect-wallet.png" alt=""><figcaption><p>Klik "Hubungkan dompet" di kanan atas</p></figcaption></figure>

### 2. Isi info token

**Logo:** klik "Unggah gambar" untuk memilih gambar lokal (maks 1M), atau tempel tautan gambar langsung di kotak input. Disarankan PNG 256×256 latar transparan.

**Nama lengkap token:** nama token, misalnya `Contoh Tutorial GToken`, boleh memakai spasi, umumnya 1–3 kata.

**Simbol token:** simbol yang tampil di saldo dompet, misalnya `GTD`, umumnya 3–5 huruf kapital.

**Desimal token:** jumlah angka desimal, default 9 — juga desimal default TON.

**Jumlah token yang dibuat:** jumlah token awal yang dicetak sekaligus dan dikirim ke dompet pembuat saat deploy; mendukung desimal.

**Deskripsi:** opsional, satu kalimat tentang proyek.

<figure><img src="../.gitbook/assets/en-ton2-create-form.png" alt=""><figcaption><p>Isi info token</p></figcaption></figure>

### 3. Periksa biaya dan deploy

"Rincian biaya" di bawah halaman mencantumkan biaya layanan platform **5 TON**; gas on-chain mengikuti halaman konfirmasi dompet.

Setelah yakin, klik "Deploy", konfirmasi transaksi di Tonkeeper dan bayar biaya, lalu tunggu on-chain. (Judul popup dompet mungkin "Keeper" — dompet yang sama; sebelum dompet terhubung, tombol tampil "Hubungkan dompet", setelah terhubung baru menjadi "Deploy".)

<figure><img src="../.gitbook/assets/en-ton3-create-deploy.png" alt=""><figcaption><p>Konfirmasi transaksi di dompet</p></figcaption></figure>

### 4. Setelah deploy

Setelah berhasil, halaman otomatis beralih ke halaman detail token; alamat kontrak, pemegang, dan info token bisa dilihat di sana.

* Untuk mint tambahan, ubah nama/simbol/deskripsi, atau lepas otoritas admin, gunakan "Kelola token".
* Token baru tidak otomatis muncul di daftar aset Tonkeeper; buka "Pengaturan token" di dompet dan tampilkan secara manual.

## Hasil dan catatan

* Deploy selesai jika halaman beralih ke detail token dan alamat kontrak bisa dicari di block explorer TON.
* Biaya layanan platform 5 TON; gas on-chain dibayar terpisah; jumlah pastinya mengikuti halaman konfirmasi dompet.
* Dompet pembuat adalah admin token dan bisa mengubah nama, simbol, deskripsi, logo, serta mint tambahan; setelah yakin tidak akan mengubah, lepas otoritas admin (biaya layanan 2 TON, ditambah gas, tidak dapat dibatalkan).

## FAQ

### Q: Apa arti error 503?

**A:** Koneksi jaringan tidak stabil; refresh halaman dan coba lagi.

### Q: Mengapa token tidak terlihat di dompet Tonkeeper?

**A:** Pastikan alamat dompet benar — alamat TON punya beberapa versi; beralih ke alamat yang benar-benar dipakai menerbitkan. Lalu periksa "Pengaturan token" di dompet apakah token sudah ditampilkan.

### Q: Berapa TON yang perlu disiapkan dompet penerbit?

**A:** Biaya layanan platform 5 TON, gas on-chain dibayar terpisah. Siapkan 5 TON untuk biaya layanan dan sedikit gas.

### Q: Apakah nama dan simbol token dibatasi?

**A:** Ikuti petunjuk halaman: nama lengkap umumnya 1–3 kata, simbol umumnya 3–5 huruf kapital.

### Q: Apakah info token bisa diubah setelah deploy?

**A:** Bisa. Dompet pembuat adalah admin token; ubah nama, simbol, deskripsi, dan logo di "Kelola token", serta mint tambahan; setelah yakin tidak akan mengubah, lepas otoritas admin (biaya 2 TON, ditambah gas, tidak dapat dibatalkan).

## Terhubung dengan GTokenTool <a href="#lian-jie-gtokentool" id="lian-jie-gtokentool"></a>

* **Komunitas Telegram**: [klik untuk masuk grup resmi](https://t.me/gtokentool)
* **Twitter (X)**: [ikuti kami untuk kabar terbaru](https://x.com/gtokentool)
* **Dokumentasi resmi**: [buka dokumentasi GitBook](https://docs.gtokentool.com/)
* **Kode open source**: [kunjungi repositori GitHub](https://github.com/Gtokentool/docs/blob/master/SUMMARY.md)
* **Tutorial video**: [berlangganan kanal YouTube](https://www.youtube.com/@GTokenTool)

> Peringatan risiko dan penafian
>
> GTokenTool berhak mengubah, memodifikasi, atau membatalkan pengumuman ini kapan saja dengan alasan apa pun tanpa pemberitahuan sebelumnya.
>
> Informasi di atas hanya untuk referensi. GTokenTool tidak merekomendasikan atau menjamin aset virtual, produk, atau promosi apa pun di platform ini. Harga aset virtual sangat fluktuatif, dan investasi serta perdagangan aset virtual mengandung risiko besar. **Berinvestasilah dengan hati-hati.**
