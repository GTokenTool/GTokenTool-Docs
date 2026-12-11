---
description: Apa itu rent akun Solana, mengapa bisa dikembalikan, dan hubungannya dengan ATA serta biaya layanan alat.
---

# Rent di Solana

Solana memakai akun untuk menyimpan data. Memakai penyimpanan memerlukan jaminan **rent**, dihitung dalam SOL; besarnya tergantung ukuran data akun.

## Poin penting

* Saat pertama kali menerima mint baru, biasanya **ATA (associated token account)** dibuat otomatis dan mengunci rent sekitar **0,00204 SOL** (mengikuti jaringan dan jenis akun).
* Umumnya, **setelah akun ditutup, rent dikembalikan** kepada pemilik akun.
* Alat seperti [tarik rent](../wallet-management/rent-withdrawal.md) GTokenTool memindai dan menutup akun token yang tidak diperlukan untuk mengambil rent (biaya layanan platform terpisah).

## Bedanya dengan biaya layanan platform

* **Rent**: jaminan penyimpanan on-chain, bisa dikembalikan (setelah akun ditutup).
* **Biaya layanan platform**: harga layanan alat, dipungut sesuai halaman.
* **Biaya jaringan**: biaya per transaksi ke jaringan.

## FAQ

### Q: Mengapa membuat pool atau market sekaligus memerlukan banyak SOL?

**A:** Selain biaya platform, ada beberapa akun program yang harus dibuat dan dibayar rent-nya (misalnya antrean OpenBook, akun pool). Ini bukan "miner menaikkan harga seenaknya", melainkan biaya pembuatan akun.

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
