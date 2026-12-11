---
description: Menghapus data situs satu domain di Chrome untuk mengatasi cache GTokenTool atau ekstensi dompet.
---

# Menghapus cache Google Chrome

Saat halaman kosong, UI lama, atau koneksi dompet bermasalah, bersihkan dulu data situs **sol.gtokentool.com** (atau domain terkait), lalu hard refresh. Tidak perlu menghapus seluruh riwayat browser.

## Persiapan

1. Gunakan Google Chrome (langkah Edge serupa).
2. Pastikan domain yang akan dibersihkan (misalnya `sol.gtokentool.com`).
3. Cadangkan isi formulir yang belum disimpan; data dompet ekstensi biasanya tidak terpengaruh pembersihan "data satu situs", tetapi pastikan dompet sudah dicadangkan.

## Langkah operasi

### 1. Buka Pengaturan → Privasi dan keamanan

Menu Chrome → **Pengaturan** → **Privasi dan keamanan**.

<figure><img src="../../.gitbook/assets/Snipaste_2025-05-15_13-27-55.png" alt="" width="238"><figcaption></figcaption></figure>

### 2. Masuk pengaturan situs / Cookie

Buka **Pengaturan situs** (atau "Cookie dan data situs").

<figure><img src="../../.gitbook/assets/en-solaux-chrome-settings-sidebar.png" alt="" width="218"><figcaption></figcaption></figure>

### 3. Lihat izin dan data situs

Masuk ke daftar "Lihat izin dan data yang disimpan di perangkat Anda untuk setiap situs".

<figure><img src="../../.gitbook/assets/en-solaux-chrome-privacy-and-security.png" alt=""><figcaption></figcaption></figure>

### 4. Cari dan hapus situs tujuan

Cari `gtokentool` atau domain spesifik → buka situs tersebut → **Hapus data** / bersihkan.

<figure><img src="../../.gitbook/assets/en-solaux-chrome-site-settings.png" alt=""><figcaption></figcaption></figure>

### 5. Kembali ke situs dan hard refresh

Buka GTokenTool lagi, gunakan `Ctrl+Shift+R` (macOS: `Cmd+Shift+R`) untuk memaksa refresh, lalu hubungkan dompet dan coba lagi.

<figure><img src="../../.gitbook/assets/en-solaux-chrome-all-sites-gtokentool.png" alt=""><figcaption></figcaption></figure>

## Hasil dan catatan

* Bisa juga lewat ikon gembok di address bar → pengaturan situs → hapus data; jalurnya sedikit berbeda tergantung versi Chrome.
* Jika masalah ada di ekstensi dompet, buka `chrome://extensions` dan pastikan Phantom aktif dan merupakan ekstensi resmi; jika perlu, hanya reset otorisasi situs tersebut, jangan sembarangan "reset dompet".

## FAQ

### Q: Apakah membersihkan cache menghilangkan seed phrase?

**A:** Membersihkan Cookie/local storage situs umumnya tidak menghapus dompet di ekstensi Phantom; seed phrase tetap mengacu pada cadangan offline Anda. Jika pernah memakai sinkronisasi browser, pertimbangkan risikonya secara terpisah.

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
