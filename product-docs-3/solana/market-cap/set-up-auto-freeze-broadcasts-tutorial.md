---
description: Mengirim pengingat auto-freeze ke grup Telegram.
---

# Mengatur siaran auto-freeze

Auto-freeze bisa mengirim situasi yang terpantau ke grup Telegram yang Anda tentukan, agar bisa dikonfirmasi sebelum ditindaklanjuti; juga bisa dipakai bersama auto-freeze. Untuk memakai fitur ini, dapatkan ID grup lebih dulu, masukkan bot siaran ke grup, lalu kembali ke halaman auto-freeze, nyalakan notifikasi, dan isi ID grup.

## Persiapan

1. Akun Telegram yang bisa dipakai, dan satu grup untuk menerima pengingat (disarankan memakai grup uji dulu).
2. ID grup. Bisa didapat dengan bot; caranya di langkah berikut. ID grup supergroup umumnya diawali `-100`.
3. Halaman auto-freeze sudah terbuka dan siap diisi "ID grup". Cara pengaturan ada di [Auto-freeze Solana](solana-auto-freeze-tutorial.md).

## Langkah operasi

### 1. Dapatkan ID grup Telegram

Undang <mark style="color:purple;">@raw\_data\_bot</mark> ke grup, lalu kirim `/start`. Bot akan mengembalikan info lengkap grup, termasuk ID grup. Catat ID grup untuk diisi di halaman auto-freeze.

Contoh (angka hanya placeholder; ganti dengan ID grup Anda):

```
P.S. Your ID: 123456789
This group ID: -100xxxxxxxxxx
```

`This group ID` adalah ID grup yang perlu diisi. Untuk supergroup, ID grup umumnya diawali `-100`.

### 2. Undang bot siaran auto-freeze

Undang <mark style="color:purple;">@OfflineTxBot</mark> ke grup yang sama. Setelah diundang, Anda tetap perlu menyalakan "Notifikasi Telegram" di halaman auto-freeze dan mengisi ID grup agar pengingat berjalan.

### 3. Nyalakan notifikasi dan isi ID grup di halaman auto-freeze

Buka halaman auto-freeze: [https://sol.gtokentool.com/zh-CN/market/autoFreeze](https://sol.gtokentool.com/zh-CN/market/autoFreeze)

Di "Pengaturan pemantauan" buka "Pengaturan lanjutan" (opsional, default tertutup). "Notifikasi Telegram" di halaman ini default mati; nyalakan manual, lalu isi ID grup yang disalin pada langkah sebelumnya di "ID grup"; placeholder-nya "Masukkan ID grup Telegram Anda".

<figure><img src="../../.gitbook/assets/b3-autofreeze-telegram.png" alt="Nyalakan notifikasi Telegram dan isi ID grup"><figcaption><p>Halaman auto-freeze default mematikan notifikasi Telegram; nyalakan lalu isi "ID grup"</p></figcaption></figure>

Auto-freeze dan pengingat Telegram adalah dua sakelar terpisah: bisa hanya mengirim pengingat, hanya menyalakan auto-freeze, atau keduanya. Setelah diisi, biarkan halaman tetap terbuka. Gambar berikut adalah contoh format siaran lama, hanya untuk membandingkan struktur pesan — bukan hasil operasi ini.

<figure><img src="../../.gitbook/assets/Snipaste_2025-09-05_14-16-45.png" alt="Contoh pengingat auto-freeze Telegram"><figcaption><p>Contoh format pengingat Telegram (bukan hasil operasi ini)</p></figcaption></figure>

## Hasil dan catatan

* ID grup salah, <mark style="color:purple;">@OfflineTxBot</mark> tidak diundang, atau "Notifikasi Telegram" tidak dinyalakan, semuanya bisa membuat pesan tidak diterima.
* Notifikasi Telegram di halaman auto-freeze default mati — berbeda dari halaman copy-sell yang default menyala — jadi nyalakan sakelar dulu baru isi ID grup.
* Selama auto-freeze berjalan, biarkan halaman auto-freeze terbuka; jika tidak, pemantauan dan pengingat bisa terhenti.
* Jangan membagikan ID pribadi atau ID grup asli di tempat publik.

## FAQ

### Q: Mengapa pengingat tetap tidak diterima?

**A:** Pastikan berurutan: <mark style="color:purple;">@OfflineTxBot</mark> sudah diundang ke grup; halaman auto-freeze sudah membuka "Pengaturan lanjutan", menyalakan "Notifikasi Telegram", dan ID grup benar; pemantauan sudah dimulai dan halaman tetap terbuka.

### Q: Bolehkah hanya menyalakan notifikasi Telegram tanpa auto-freeze?

**A:** Boleh. Halaman menyatakan auto-freeze dan pengingat Telegram adalah dua sakelar terpisah; bisa hanya mengirim pengingat, atau keduanya.

### Q: Di mana ID grup diisi di halaman auto-freeze?

**A:** Di halaman yang dijelaskan [Auto-freeze Solana](solana-auto-freeze-tutorial.md), buka "Pengaturan lanjutan" dan gunakan "Notifikasi Telegram" serta "ID grup".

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
