---
description: Bagaimana Jito Bundle membuat banyak transaksi dieksekusi atomik, dan pemakaiannya di GTokenTool.
---

# Jito bundle

## Apa itu Jito Bundle?

Jito Bundle mengemas beberapa transaksi dan berusaha mengeksekusinya secara berurutan dan **atomik**: transaksi dalam paket berhasil on-chain bersama sesuai rencana, atau dalam skenario gagal menghindari "hanya separuh yang berhasil" (hasil akhir mengikuti builder/blok yang dikonfirmasi).

Contoh sederhana: jika "buat likuiditas + beli" dikemas dalam satu bundle, risiko diserang sandwich atau disela transaksi lain saat dua transaksi terpisah on-chain berkurang.

## Hubungannya dengan GTokenTool

1. **Tip untuk validator/builder**: meningkatkan prioritas pengemasan.
2. **Strategi multi-langkah**: pada alat pembuatan pool setelah terbit, pembelian, transfer relay, dll., jika halaman menyediakan opsi Jito, bisa dinyalakan sesuai petunjuk.
3. **Bukan obat mujarab**: parameter salah, saldo kurang, atau otoritas akun salah tetap membuat bundle gagal; saat gagal biasanya biaya layanan sukses tidak dipungut, tetapi biaya jaringan tetap mungkin ada.

## FAQ

### Q: Apakah semua operasi GTokenTool lewat Jito?

**A:** Tidak. Hanya sebagian alat/mode yang menyediakannya; lihat apakah halaman menampilkan tip bundling atau sakelar terkait Jito.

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
