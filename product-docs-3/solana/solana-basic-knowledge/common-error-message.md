---
description: Pesan Program Error umum saat memakai Solana / GTokenTool dan cara menanganinya.
---

# Kumpulan error umum di Solana

Error on-chain biasanya berasal dari satu instruksi yang gagal. `Instruction #N Failed` di dompet atau halaman berarti instruksi ke-N bermasalah; berikut beberapa arti yang sering muncul.

## Persiapan

1. Salin teks error lengkap (termasuk nomor Instruction).
2. Buka signature transaksi di [Solscan](https://solscan.io) untuk melihat log.
3. Pastikan jaringan Mainnet dan saldo dompet cukup.

## Error umum

### Account is frozen

**Arti:** akun token dibekukan. Selama otoritas freeze belum dilepas, pihak yang memegang otoritas bisa membekukan ATA sehingga transfer atau trading gagal.

**Penanganan:** jika Anda penerbit, periksa apakah salah membekukan; jika akun pihak lain dibekukan, transaksi tidak bisa terjadi. Setelah menerbitkan token dan ingin masuk DEX, umumnya otoritas freeze harus dilepas.

### Instruction #N Failed - InvalidInput / null

**Arti:** parameter instruksi ke-N tidak valid atau input kosong.

**Penanganan:** periksa alamat token, jumlah, jenis pool, slippage, waktu pembukaan, dll.; refresh halaman lalu coba lagi; jangan mengirim alamat testnet di mainnet.

### insufficient funds

**Arti:** saldo tidak cukup (SOL atau SPL tertentu).

**Penanganan:** tambahkan SOL (biaya layanan + rent + priority fee) atau jumlah token terkait, lalu kirim lagi.

### Urutan pemeriksaan lain

1. Ganti RPC resmi / coba lagi nanti (saat padat mudah timeout).
2. Bersihkan cache situs (lihat [tutorial bersihkan cache](../auxiliary-tutorial/gu-ge-liu-lan-qi-qing-chu-huan-cun-jiao-cheng.md)).
3. Pastikan jenis pool benar (salah DEX akan menampilkan tidak ada posisi).
4. Saat bertanya di grup Telegram, sertakan **signature transaksi** dan tangkapan layar.

## FAQ

### Q: Apakah #3, #5 di error punya arti tetap?

**A:** Nomor hanya menunjukkan urutan instruksi; penyebab pastinya lihat log program instruksi tersebut, tidak bisa dinilai hanya dari angkanya.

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
