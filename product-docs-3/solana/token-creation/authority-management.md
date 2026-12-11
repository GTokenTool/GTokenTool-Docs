---
description: Melepas otoritas mint, freeze, dan update metadata token Solana. Setelah dilepas tidak bisa dipulihkan.
---

# Solana: manajemen otoritas (mint, freeze, lepas)

Tutorial ini menjelaskan cara melepas tiga otoritas token Solana lewat GTokenTool: mint, freeze, dan update metadata. Setelah dilepas, pengaturan tersebut tetap dan proyek pun tidak bisa mengubahnya lagi — langkah yang sering dilakukan proyek sebelum membuka trading atau membangun kepercayaan komunitas.

* **Lepas otoritas mint**: mengunci total supply; token baru tidak bisa dicetak.
* **Lepas otoritas freeze**: token pemegang mana pun tidak bisa dibekukan lagi.
* **Lepas otoritas update**: mengunci info token (nama, ikon, dll.); tidak bisa diubah lagi.

{% hint style="success" %}
Token yang diterbitkan di GTokenTool dan sudah mengunggah logo memiliki ketiga otoritas ini; token dari platform lain mungkin hanya membawa dua atau satu. Di mana pun token dibuat, otoritasnya bisa dilepas dengan GTokenTool.
{% endhint %}

## Tutorial video

{% embed url="https://www.youtube.com/watch?v=6J1c61mLBfI" %}

## Persiapan

1. Dompet Solana yang memegang otoritas terkait token tersebut. Hanya dompet yang memegang otoritas saat ini yang bisa menandatangani pelepasan.
2. SOL cukup di dompet untuk biaya (halaman menampilkan biaya layanan 0,05 SOL).
3. Alamat token yang akan dioperasikan.

## Langkah operasi

### 1. Buka halaman "Lepas otoritas" dan hubungkan dompet

Buka halaman manajemen otoritas: [https://sol.gtokentool.com/zh-CN/Token/management/actions/permission](https://sol.gtokentool.com/zh-CN/Token/management/actions/permission)

Hubungkan dompet dan pilih node jaringan **Main** (mainnet).

<figure><img src="../../.gitbook/assets/en-soltokb-auth-connect.png" alt=""><figcaption><p>Hubungkan dompet dan pilih mainnet</p></figcaption></figure>

### 2. Masukkan alamat token dan muat

Isi alamat token di "Alamat token" dan muat. Halaman menampilkan info token (nama, standar token, total supply), dan area "Kontrol otoritas" di bawah menampilkan tiga item: lepas otoritas freeze, lepas otoritas mint, lepas otoritas update.

<figure><img src="../../.gitbook/assets/en-soltokb-auth-loaded.png" alt=""><figcaption><p>Masukkan info token dan muat</p></figcaption></figure>

### 3. Tentukan apakah punya otoritas terkait

Jika suatu otoritas tampil sebagai sakelar yang bisa dioperasikan, dompet saat ini memiliki otoritas tersebut dan bisa dilepas.

<figure><img src="../../.gitbook/assets/image (506).png" alt=""><figcaption><p>Tampilan otoritas belum dilepas</p></figcaption></figure>

Jika suatu otoritas menampilkan "sudah dilepas", dompet saat ini tidak memilikinya dan tidak bisa dioperasikan. Anda hanya bisa mengoperasikan otoritas milik Anda.

<figure><img src="../../.gitbook/assets/en-soltokb-auth-revoked.png" alt=""><figcaption><p>Tampilan sudah dilepas</p></figcaption></figure>

### 4. Pilih otoritas yang akan dilepas dan konfirmasi

Nyalakan sakelar otoritas yang akan dilepas, lalu klik tombol konfirmasi (antarmuka saat ini "Konfirmasi dan tanda tangan"); dompet menampilkan konfirmasi transaksi. Setelah dikonfirmasi di dompet, halaman menampilkan operasi berhasil.

<figure><img src="../../.gitbook/assets/image (507).png" alt=""><figcaption><p>Konfirmasi dompet</p></figcaption></figure>

<figure><img src="../../.gitbook/assets/image (508).png" alt=""><figcaption><p>Pemberitahuan operasi berhasil</p></figcaption></figure>

{% hint style="warning" %}
Setidaknya satu sakelar otoritas harus dinyalakan agar tombol konfirmasi bisa diklik.
{% endhint %}

## Hasil dan catatan

* Setelah halaman menampilkan operasi berhasil, muat ulang token; otoritas terkait akan menampilkan "sudah dilepas".
* Pelepasan otoritas berlaku permanen dan tidak bisa dibatalkan. Pastikan tidak salah pilih sebelum operasi.
* Pelepasan otoritas tidak memengaruhi trading dan transfer token normal.

## FAQ

### Q: Apakah otoritas token bisa dipulihkan setelah dilepas?

**A:** Tidak. Setelah dilepas, operasi berlaku permanen dan tidak bisa dibatalkan.

### Q: Mengapa otoritas perlu dilepas?

**A:** Melepas otoritas meningkatkan transparansi proyek dan memperkuat kepercayaan komunitas.

### Q: Otoritas mana yang paling penting untuk dilepas?

**A:** Umumnya otoritas Mint (tambah supply) dan Freeze (bekukan), untuk memastikan supply token dan keamanan akun pemegang.

### Q: Apakah pelepasan otoritas memengaruhi trading token?

**A:** Tidak; trading dan transfer token normal tidak terpengaruh.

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
