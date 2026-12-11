---
description: Bagaimana priority fee Solana memengaruhi kecepatan on-chain, dan konsep tingkatannya di GTokenTool.
---

# Priority fee Solana

Priority fee adalah SOL tambahan yang Anda bayarkan ke validator untuk **meningkatkan prioritas pengemasan transaksi**. Saat jaringan padat, menaikkan priority fee biasanya mengurangi kemungkinan pending lama.

## Poin penting

* Mirip "tip untuk miner/validator" di chain lain, tetapi modelnya berbeda dari lelang Gas Ethereum.
* Sebagian alat GTokenTool menyediakan tingkat priority fee atau opsi tip Jito; batas dan nilai default mengikuti **halaman saat ini**.
* Dokumentasi lama memberi ilustrasi: tingkat rendah sekitar **0,00015 SOL** per transaksi, tingkat tinggi bisa sekitar **0,003 SOL** — hanya referensi urutan besaran; ikuti harga sebelum dikirim.

## Saran operasi

1. Jaringan normal cukup memakai tingkat default.
2. Untuk rebutan pembukaan, bundling buy, dan sejenisnya, baru naikkan tip/priority fee.
3. Setinggi apa pun priority fee, jika instruksi memang gagal tetap gagal; pastikan parameter benar dulu.

## FAQ

### Q: Apakah priority fee sama dengan biaya layanan?

**A:** Bukan. Biaya layanan adalah biaya platform; priority fee/tip Jito adalah biaya akselerasi untuk jaringan atau pihak pembangun blok.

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
