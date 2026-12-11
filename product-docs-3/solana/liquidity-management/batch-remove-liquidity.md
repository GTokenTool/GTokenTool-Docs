---
description: Menghapus posisi LP PumpSwap di dompet secara massal; biaya layanan 0,001 SOL per posisi terpilih.
---

# Solana: menghapus likuiditas massal

Alat **hapus likuiditas massal** GTokenTool memindai posisi LP **PumpSwap** di dompet saat ini dan mendukung pemilihan banyak posisi untuk ditarik sekali klik. Bagian yang sudah dikunci tidak ikut dihapus massal; harus ditangani di manajemen kunci setelah jatuh tempo.

Biaya layanan platform **0,001 SOL per posisi terpilih** (ringkasan halaman: `Biaya layanan 0,001 SOL × N`). Biaya jaringan dibayar terpisah.

## Persiapan

1. Dompet yang memegang LP PumpSwap ([Cara memasang dompet Phantom](https://docs.gtokentool.com/solana/auxiliary-tutorial/phantom-wallet-installation)), **Solana Mainnet**.
2. Siapkan `0,001 SOL × jumlah posisi` + biaya jaringan.
3. Jika hanya perlu menarik satu pool non-PumpSwap, gunakan [hapus likuiditas](remove-liquidity.md).

## Langkah operasi

### 1. Buka halaman hapus massal dan hubungkan dompet

Buka halaman: [https://sol.gtokentool.com/zh-CN/liquidityManagement/batchRemove](https://sol.gtokentool.com/zh-CN/liquidityManagement/batchRemove)

<figure><img src="../../.gitbook/assets/liq-05-batch-remove-form.png" alt="Hapus likuiditas massal kosong"><figcaption><p>Hapus likuiditas massal (posisi 0 / biaya layanan 0,001 SOL × 0)</p></figcaption></figure>

### 2. Lihat ringkasan dan daftar posisi

Setelah terhubung, halaman mencantumkan posisi PumpSwap dengan saldo LP lebih dari 0, dan membedakan bisa dihapus / sebagian terkunci / seluruhnya terkunci. LP yang terkunci tidak masuk hapus massal.

### 3. Centang posisi yang akan dihapus

Setiap posisi bisa dicentang sendiri. Halaman massal menarik **seluruh** LP posisi terpilih, tidak bisa sebagian; untuk sebagian gunakan halaman hapus satu pool.

### 4. Konfirmasi ringkasan dan tanda tangan

Periksa "Terpilih" dan "Biaya layanan 0,001 SOL × N", lalu klik operasi dan konfirmasi di dompet. Setiap pool umumnya transaksi terpisah, sehingga dompet mungkin meminta tanda tangan berurutan.

## Hasil dan catatan

* SOL dan token yang ditarik kembali ke dompet saat ini.
* LP terkunci harus diambil/diproses setelah jatuh tempo di [manajemen kunci](https://sol.gtokentool.com/zh-CN/locks/managementLock).

## FAQ

### Q: Apakah bisa memilih sebagian posisi saja?

**A:** Bisa, centang beberapa posisi sesuai kebutuhan.

### Q: Mengapa ada beberapa transaksi?

**A:** Setiap pool on-chain terpisah; halaman mengirim satu per satu.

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
