---
description: Membaca owner() on-chain, mentransfer kepemilikan kontrak ke alamat baru, atau melepaskannya secara permanen.
---

# Alat kepemilikan: transfer / lepas kepemilikan kontrak

Alat kepemilikan membaca `owner()` kontrak lebih dulu, menampilkan pemilik saat ini, lalu Anda memutuskan untuk mentransfer atau melepas sepenuhnya. Setelah dilepas, pengaturan seperti mengubah tarif, mint tambahan, dan blacklist tidak berlaku bagi siapa pun — termasuk Anda sendiri. Kedua operasi penulisan disimulasikan sekali sebelum tanda tangan.

## Persiapan

1. Buka alat kepemilikan: [https://www.gtokentool.com/tool/ownership?chainId=56](https://www.gtokentool.com/tool/ownership?chainId=56), lalu pilih jaringan token di bar atas.
2. Siapkan **dompet pemilik kontrak**: transfer dan pelepasan hanya bisa dimulai oleh pemilik saat ini; dompet lain tidak akan diizinkan halaman.
3. Sebelum transfer, tentukan alamat pemilik baru (harus dompet yang bisa dikelola jangka panjang); sebelum melepas, pastikan dompet marketing dan dividen sudah diterima normal.

## Langkah operasi

### 1. Isi alamat token, baca pemilik saat ini

Isi alamat token di kartu "Kontrak token", klik `Baca pemilik`. Di bawah kotak akan muncul nama, simbol, dan desimal on-chain untuk memastikan alamat tidak salah; baris berikutnya menampilkan `Pemilik saat ini: 0x…`. Jika kontrak tidak punya metode `owner()`, halaman menampilkan gagal membaca.

<figure><img src="../../.gitbook/assets/en-tool-own-read.png" alt=""><figcaption><p>Membaca owner(); info token dan pemilik saat ini tampil di bawah kotak</p></figcaption></figure>

Jika dompet saat ini bukan pemilik, di bawah kartu muncul "Dompet saat ini 0x… bukan pemilik kontrak ini (0x…), silakan beralih ke dompet kepemilikan lalu operasikan", dan kedua tombol operasi tetap abu-abu.

### 2. Transfer kepemilikan

Isi alamat pemilik baru di kartu "Transfer kepemilikan", klik `Transfer kepemilikan`, lalu konfirmasi di dompet. Status transaksi bergerak dari simulasi, menunggu tanda tangan, hingga terkonfirmasi. Pada contoh tangkapan layar, dompet yang terhubung bukan pemilik kontrak sehingga tombol abu-abu; setelah beralih ke dompet pemilik tombol baru bisa diklik.

<figure><img src="../../.gitbook/assets/en-tool-own-transfer.png" alt=""><figcaption><p>Isi alamat pemilik baru lalu kirim transfer</p></figcaption></figure>

### 3. Lepas kepemilikan

Kartu "Lepas kepemilikan" menampilkan konsekuensinya lebih dulu: pastikan dompet marketing dan dividen sudah diterima; biaya harus terakumulasi hingga "ambang pengaturan" baru otomatis ditukar, dan jika volume transaksi rendah, likuiditas terlalu kecil, atau terlalu banyak dibakar, ambang itu bisa lama tidak tercapai — setelah dilepas ambang tidak bisa diturunkan lagi. Centang `Saya paham pelepasan kepemilikan tidak dapat dibatalkan dan tidak bisa dipulihkan`, lalu klik tombol merah `Lepas kepemilikan` (juga hanya bisa diklik dompet pemilik).

<figure><img src="../../.gitbook/assets/en-tool-own-renounce.png" alt=""><figcaption><p>Centang konfirmasi sebelum mengirim pelepasan</p></figcaption></figure>

## Hasil dan catatan

* Setelah transfer berhasil, pemilik menjadi alamat baru; setelah pelepasan berhasil, pemilik adalah alamat nol, dan `Baca pemilik` lagi akan menampilkan "(kepemilikan sudah dilepas)".
* Pelepasan tidak dapat dibatalkan: tanpa pemilik, metode pengelolaan seperti ubah tarif, mint, batas, dan blacklist tidak berlaku bagi siapa pun.
* Hanya pemilik yang bisa mengirim kedua transaksi ini; dompet lain melihat pemberitahuan dan tombol abu-abu — ini perlindungan halaman, bukan kerusakan.
* Kedua operasi hanya memakai gas on-chain; halaman tidak memungut biaya layanan tambahan.
* Sebelum menulis, halaman menyimulasikan eksekusi sekali; jika simulasi gagal, Anda tidak membayar gas sia-sia.

## FAQ

### Q: Apakah pelepasan kepemilikan bisa dibatalkan?

**A:** Tidak. Setelah kontrak tanpa pemilik, tidak ada yang bisa memanggil metode pengelolaan, sehingga pembeli sering menganggapnya sebagai sinyal keamanan.

### Q: Muncul "bukan pemilik kontrak ini", bagaimana?

**A:** Dompet yang terhubung bukan owner. Beralih ke dompet yang men-deploy atau mengambil alih kontrak, baca ulang pemilik, lalu operasikan.

### Q: Mengapa gagal membaca pemilik?

**A:** Kontrak mungkin tidak punya metode `owner()`, atau memakai model izin lain (multisig, AccessControl, admin proxy). Kontrak seperti itu tidak bisa ditransfer atau dilepas dengan alat ini.

### Q: Sebaiknya transfer dulu atau lepas dulu?

**A:** Jika masih perlu dikelola manusia, transfer dulu; jika ingin semua orang tidak bisa mengubah apa pun, langsung lepas. Bisa transfer dulu lalu lepas nanti, tetapi tidak sebaliknya.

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
