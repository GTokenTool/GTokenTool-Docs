---
description: Mengirim NFT dari satu alamat ke banyak penerima sekaligus. Mendukung impor CSV dan banyak transfer dalam satu batch transaksi.
---

# Kirim NFT massal

Alat kirim NFT massal GTokenTool adalah alat distribusi on-chain yang efisien untuk mengatasi ribuan operasi transfer NFT. Alat ini mendukung **impor banyak alamat sekaligus, eksekusi otomatis, dan pelacakan status pengiriman real-time**. Keunggulannya adalah menghemat gas dan waktu operasi sekaligus memastikan aset sampai dengan tepat. Sangat cocok untuk **proyek NFT, seniman digital, dan pengelola komunitas** yang perlu menjalankan airdrop pemasaran atau insentif komunitas.

## Persiapan

* Hubungkan dompet dan pastikan jaringan; siapkan koin native untuk gas.
* Siapkan alamat kontrak NFT.
* Susun alamat penerima dan tokenId, satu baris satu entri.
* Pastikan dompet saat ini memegang NFT tersebut.

## Langkah operasi

### 1. Hubungkan dompet dan isi kontrak NFT

Buka [Kirim NFT massal](https://gtokentool.com/sendernft?chainId=56), hubungkan dompet, lalu isi alamat kontrak ERC-721 yang akan dikirim.

<figure><img src="../.gitbook/assets/en-batch2-nft-contract.png" alt=""><figcaption><p>Isi alamat kontrak NFT</p></figcaption></figure>

### 2. Otorisasi dan isi alamat penerima

Otorisasi dulu hak transfer kontrak NFT tersebut ke kontrak alat massal (cukup sekali), lalu isi "alamat penerima,TokenID" per baris; satu batch maksimal 200 entri.

<figure><img src="../.gitbook/assets/en-batch2-nft-list.png" alt=""><figcaption><p>Isi alamat penerima dan TokenID</p></figcaption></figure>

### 3. Periksa lalu kirim

Periksa biaya layanan lalu klik kirim dan konfirmasi transaksi di dompet.

<figure><img src="../.gitbook/assets/en-batch2-nft-submit.png" alt=""><figcaption><p>Periksa lalu kirim</p></figcaption></figure>

## Hasil dan catatan

* Kirim NFT massal tidak dikenakan biaya platform, hanya gas.
* Setiap tokenId hanya bisa ditransfer sekali; jumlah alamat dan tokenId harus sesuai.
* Sebelum mengirim, uji dengan jumlah kecil untuk memastikan kontrak dan tokenId benar.

## FAQ

### Q: Bagaimana biayanya?

**A:** Gratis; hanya perlu membayar gas.

### Q: Apakah bisa dibatalkan jika salah kirim?

**A:** Transaksi on-chain tidak bisa dibatalkan; periksa sebelum mengirim.

### Q: Apakah NFT kembali jika pengiriman gagal?

**A:** NFT yang gagal otomatis dikembalikan ke dompet asal.

### Terhubung dengan GTokenTool <a href="#lian-jie-gtokentool" id="lian-jie-gtokentool"></a>

* **Komunitas Telegram**: [klik untuk masuk grup resmi](https://t.me/gtokentool)
* **Twitter (X)**: [ikuti kami untuk kabar terbaru](https://x.com/gtokentool)
* **Dokumentasi resmi**: [buka dokumentasi GitBook](https://docs.gtokentool.com/)
* **Kode open source**: [kunjungi repositori GitHub](https://github.com/GTokenTool/GTokenTool-Docs)
* **Tutorial video**: [berlangganan kanal YouTube](https://www.youtube.com/@GTokenTool)

> Peringatan risiko dan penafian
>
> GTokenTool berhak mengubah, memodifikasi, atau membatalkan pengumuman ini kapan saja dengan alasan apa pun tanpa pemberitahuan sebelumnya.
>
> Informasi di atas hanya untuk referensi. GTokenTool tidak merekomendasikan atau menjamin aset virtual, produk, atau promosi apa pun di platform ini. Harga aset virtual sangat fluktuatif, dan investasi serta perdagangan aset virtual mengandung risiko besar. **Berinvestasilah dengan hati-hati.**
