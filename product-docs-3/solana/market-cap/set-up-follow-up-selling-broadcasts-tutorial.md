---
description: Mengirim hasil eksekusi bot copy-sell ke grup Telegram.
---

# Mengatur siaran copy-sell

Bot copy-sell bisa mengirim order beli yang tertangkap dan hasil penjualan ke grup Telegram yang Anda tentukan. Untuk memakai fitur ini, dapatkan ID grup lebih dulu, masukkan bot siaran ke grup, lalu kembali ke halaman copy-sell dan isi ID grup.

## Persiapan

1. Akun Telegram yang bisa dipakai, dan satu grup untuk menerima siaran (disarankan memakai grup uji dulu).
2. ID grup. Bisa didapat dengan bot; caranya di langkah berikut. ID grup supergroup umumnya diawali `-100`.
3. Halaman bot copy-sell sudah terbuka dan siap diisi "ID grup". Cara pengaturan ada di [Bot copy-sell Solana](solana-follow-up-robot-tutorial.md).

## Langkah operasi

### 1. Dapatkan ID grup Telegram

Undang <mark style="color:purple;">@raw\_data\_bot</mark> ke grup, lalu kirim `/start`. Bot akan mengembalikan info lengkap grup, termasuk ID grup. Catat ID grup untuk diisi di halaman copy-sell.

Contoh (angka hanya placeholder; ganti dengan ID grup Anda):

```
P.S. Your ID: 123456789
This group ID: -100xxxxxxxxxx
```

`This group ID` adalah ID grup yang perlu diisi. Untuk supergroup, ID grup umumnya diawali `-100`.

### 2. Undang bot siaran copy-sell

Undang <mark style="color:purple;">@hdjfnmdbot</mark> ke grup yang sama. Setelah diundang, Anda tetap perlu menyalakan notifikasi di halaman copy-sell dan mengisi ID grup agar siaran berjalan.

### 3. Isi ID grup di halaman copy-sell

Buka halaman bot copy-sell: [https://sol.gtokentool.com/zh-CN/market/followUpSell](https://sol.gtokentool.com/zh-CN/market/followUpSell)

Di bawah "Aturan jual" temukan "Notifikasi dan infrastruktur". Ini opsional; tanpa diisi, pemantauan tetap berjalan. Halaman copy-sell default menyalakan "Notifikasi Telegram". Isi ID grup yang disalin pada langkah sebelumnya di "ID grup"; placeholder-nya "Masukkan ID grup Telegram Anda".

<figure><img src="../../.gitbook/assets/a5-followupsell-telegram.png" alt="Notifikasi Telegram dan ID grup di notifikasi dan infrastruktur"><figcaption><p>Isi ID grup Telegram Anda di "ID grup"</p></figcaption></figure>

Setelah diisi, mulai pemantauan dan biarkan halaman tetap terbuka. Jika konfigurasi benar, grup akan menerima pesan terkait penjualan. Gambar berikut adalah contoh format siaran lama, hanya untuk membandingkan struktur pesan — bukan hasil operasi ini.

<figure><img src="../../.gitbook/assets/photo_2025-07-18_11-28-52.jpg" alt="Contoh pesan penjualan Telegram"><figcaption><p>Contoh format siaran Telegram (bukan hasil operasi ini)</p></figcaption></figure>

## Hasil dan catatan

* ID grup salah, <mark style="color:purple;">@hdjfnmdbot</mark> tidak diundang, atau "Notifikasi Telegram" tidak dinyalakan, semuanya bisa membuat pesan tidak diterima.
* "Notifikasi dan infrastruktur" bersifat opsional: pemantauan tetap berjalan tanpa ID grup, hanya tidak ada siaran ke Telegram.
* Selama copy-sell berjalan, biarkan halaman copy-sell terbuka; jika tidak, pemantauan dan siaran bisa terhenti.
* Jangan membagikan ID pribadi atau ID grup asli di tempat publik.

## FAQ

### Q: Mengapa siaran tetap tidak diterima?

**A:** Pastikan berurutan: <mark style="color:purple;">@hdjfnmdbot</mark> sudah diundang ke grup; halaman copy-sell sudah menyalakan "Notifikasi Telegram" dan ID grup benar; pemantauan copy-sell sudah dimulai dan halaman tetap terbuka.

### Q: Apakah bisa copy-sell tanpa mengisi ID grup?

**A:** Bisa. Halaman menyatakan "pengaturan opsional; tanpa diisi pemantauan tetap berjalan". ID grup hanya memengaruhi apakah siaran dikirim ke Telegram.

### Q: Di mana ID grup diisi di halaman copy-sell?

**A:** Di halaman yang dijelaskan [Bot copy-sell Solana](solana-follow-up-robot-tutorial.md), buka "Notifikasi dan infrastruktur" dan gunakan "Notifikasi Telegram" serta "ID grup".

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
