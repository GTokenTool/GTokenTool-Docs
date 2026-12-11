---
description: Alamat Solana nyaris tidak punya checksum; periksa lengkap sebelum transfer agar tidak masuk "black hole".
---

# Hal yang perlu diperhatikan saat memakai alamat Solana

Alamat dompet Solana dienkode Base58, panjang umumnya 43 atau 44 karakter; kedua panjang bisa menjadi alamat yang valid.

Berbeda dari sebagian chain dengan checksum kuat: alamat Solana **sulit dikenali dari format jika "kurang menyalin satu karakter"** — string yang diubah sering masih "berbentuk valid", tetapi tidak terkait private key asli, dan aset yang masuk biasanya **tidak bisa dipulihkan** (setara black hole).

## Saran operasi

1. Sebelum transfer, bandingkan 4–6 karakter awal dan akhir, atau gunakan address book dompet.
2. Uji transfer nominal kecil dulu, baru nominal besar.
3. Saat menarik dari bursa, pilih jaringan **Solana** dan alamat dengan teliti.
4. Jangan menambah atau menghapus karakter alamat manual untuk "memperbaiki" panjangnya.

## FAQ

### Q: 43 atau 44 karakter yang benar?

**A:** Keduanya mungkin benar, tergantung hasil enkode alamat; ikuti alamat lengkap yang ditampilkan dompet, jangan menambah atau menghapus karakter sendiri.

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
