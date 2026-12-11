---
description: Menarik likuiditas dari pool langsung Raydium / PumpSwap / Meteora; biaya layanan 0,005 SOL per operasi.
---

# Solana: menghapus likuiditas

Alat **hapus likuiditas** GTokenTool mencari posisi langsung Anda berdasarkan "kontrak token + koin acuan + jenis pool", lalu setelah tanda tangan menarik SOL dan token terkait kembali ke dompet.

Biaya layanan platform **0,005 SOL / operasi** (halaman: `Biaya 0,005 SOL`). Biaya jaringan dibayar terpisah.

Didukung: **Raydium AMM V4, CPMM, CLMM, PumpSwap, Meteora DAMM V2**.

## Persiapan

1. Dompet Solana yang memegang posisi ([Cara memasang dompet Phantom](https://docs.gtokentool.com/solana/auxiliary-tutorial/phantom-wallet-installation)), jaringan **Solana Mainnet**.
2. Siapkan **0,005 SOL** + biaya jaringan.
3. Jenis pool dan koin acuan (SOL / USDT / USDC) yang dipakai saat menambah pool.

## Langkah operasi

### 1. Buka halaman hapus likuiditas dan hubungkan dompet

Buka halaman: [https://sol.gtokentool.com/zh-CN/liquidityManagement/remove](https://sol.gtokentool.com/zh-CN/liquidityManagement/remove)

<figure><img src="../../.gitbook/assets/en-solliq-remove-liquidity.png" alt="Formulir hapus likuiditas kosong"><figcaption><p>Solana hapus likuiditas (belum terhubung / biaya 0,005 SOL)</p></figcaption></figure>

### 2. Isi token, koin acuan, dan jenis pool

Pilih **V4 / CP / CL / PS / D2** yang sama dengan saat menambah pool, masukkan kontrak token dan koin acuan. Alat hanya mengenali pool langsung dengan jenis yang sama.

### 3. Lihat posisi dan atur jumlah penarikan

Setelah menampilkan ID pool, total LP, dan saldo LP Anda:

* AMM / CPMM / PumpSwap: tarik berdasarkan **jumlah LP**, bisa memakai pintasan 25/50/75/100%.
* CLMM / DAMM V2: tarik berdasarkan **proporsi 0–100%**; 100% menutup position NFT.

### 4. Tanda tangani konfirmasi

Setelah memastikan biaya **0,005 SOL**, tanda tangani. Aset yang ditarik kembali ke dompet yang terhubung. Halaman tidak memberi perkiraan tepat jumlah yang diterima; ikuti penyelesaian on-chain.

## Hasil dan catatan

* Posisi tidak ditemukan: biasanya koin acuan atau jenis pool salah, atau posisi ada di DEX lain.
* Jika ingin melepaskan hak tarik pool secara permanen, gunakan [bakar likuiditas](burn-liquidity.md).
* Untuk banyak posisi PumpSwap, gunakan [hapus massal](batch-remove-liquidity.md).

## FAQ

### Q: Apakah bisa melihat jumlah yang kembali sebelum menarik?

**A:** Halaman menampilkan info pool dan LP; jumlah aktual diselesaikan sesuai rasio pool saat transaksi.

### Q: Selain 0,005 SOL, apa lagi yang dibayar?

**A:** Biaya jaringan dan priority fee Solana, dibayar dompet yang terhubung.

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
