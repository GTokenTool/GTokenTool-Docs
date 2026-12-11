---
description: Praktik keamanan dompet dan private key saat memakai GTokenTool.
---

# Keamanan dompet

## Poin keamanan

1. **Private key hanya lokal**: jika GTokenTool menyediakan pembuatan atau tanda tangan lokal, kunci seharusnya hanya dipakai di perangkat Anda; jangan mengirim seed phrase ke "layanan pelanggan" mana pun.
2. **Isolasi dana besar**: untuk alat massal yang memerlukan tempel private key, gunakan **dompet kecil khusus**, jangan dompet penyimpan aset utama.
3. **Cegah clipboard**: saat menyalin private key, waspadai pembajakan clipboard; periksa bertahap dan bersihkan clipboard setelah dipakai.
4. **Pihak resmi tidak meminta private key**: siapa pun di Telegram / Twitter yang meminta seed phrase adalah penipu.
5. **Periksa domain**: gunakan hanya `sol.gtokentool.com` dan tautan yang tercantum di dokumentasi.
6. **Jika bocor, segera pindahkan**: setelah memastikan private key terekspos, segera pindahkan aset ke dompet baru dan hentikan pemakaian dompet lama untuk tanda tangan.

## FAQ

### Q: Apakah menghubungkan dompet berarti mentransfer token ke platform?

**A:** Menghubungkan hanya memberi otorisasi situs untuk meminta tanda tangan; setiap transfer/otorisasi tetap perlu Anda konfirmasi di dompet. Perhatikan instruksi spesifik di popup dompet.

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
