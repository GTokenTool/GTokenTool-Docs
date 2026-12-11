---
description: Mengapa operasi GTokenTool wajib menyiapkan SOL, dan apa saja komponen biayanya.
---

# Menyiapkan SOL

## Apa itu SOL?

SOL adalah token native Solana, dipakai untuk membayar biaya transaksi jaringan dan juga untuk staking. **1 SOL = 10⁹ lamports** (0,000000001 SOL = 1 lamport).

## Mengapa perlu SOL?

Menerbitkan token, membuat pool, mengunci, dan transfer massal di GTokenTool hampir semuanya memakai:

* **Biaya jaringan / priority fee** (untuk validator)
* **Rent akun** (membuat ATA, market, akun kunci, dll.; sebagian bisa dikembalikan saat akun ditutup)
* **Biaya layanan platform** (harga berbeda per alat, misalnya buat pool 0,08 SOL, buat kunci 0,02 SOL, dll.)

Karena itu dompet harus menyisakan SOL cukup; tidak bisa "hanya ada token tanpa SOL".

## Saran operasi

1. Tarik SOL dari bursa patuh aturan ke alamat **Solana** Phantom Anda.
2. Jumlahkan biaya layanan yang tercantum di halaman alat yang akan dipakai + sedikit cadangan, lalu transfer.
3. Sebelum mengirim, lihat lagi baris biaya halaman dan perkiraan dompet.

## FAQ

### Q: Apakah biaya layanan tetap dipotong jika transaksi gagal?

**A:** Sebagian besar alat tidak memungut biaya layanan platform saat transaksi gagal, tetapi biaya jaringan kecil tetap mungkin terjadi; ikuti hasil on-chain.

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
