---
description: Penjelasan pendukung membuat/menarik likuiditas di Orca resmi atau GTokenTool.
---

# Orca: tambah / tarik likuiditas

Orca adalah salah satu DEX utama di Solana. Anda bisa menambah pool di UI resmi Orca, atau memakai [CreatePool](https://sol.gtokentool.com/zh-CN/liquidityManagement/CreatePool) GTokenTool dengan pilihan **Orca**.

## Persiapan

1. Dompet Solana; siapkan biaya platform (GTokenTool **0,08 SOL / pool**) dan biaya akun/jaringan sisi Orca.
2. Saldo token tujuan dan koin acuan; pahami arti parameter stable pool/likuiditas terpusat.

## Langkah operasi

### Rekomendasi: GTokenTool

1. Buka [https://sol.gtokentool.com/zh-CN/liquidityManagement/CreatePool](https://sol.gtokentool.com/zh-CN/liquidityManagement/CreatePool).
2. Pilih **Orca**.
3. Isi harga awal dan jumlah setoran sesuai halaman → tanda tangani. Detail di [tutorial buat pool Orca](../liquidity-management/orca-create-stable-liquidity.md).

### Antarmuka resmi (pendukung)

1. Buka pintu likuiditas/pool di [https://www.orca.so](https://www.orca.so) (dokumentasi lama umumnya `orca.so/create-pool`), hubungkan dompet. Isi info token:

<figure><img src="../../.gitbook/assets/en-solaux-orca-create-pool-types.png" alt=""><figcaption></figcaption></figure>

2. Pilih pasangan token dan jenis pool, masukkan jumlah atau rentang harga.

<figure><img src="../../.gitbook/assets/en-solaux-orca-concentrated-pool-range.png" alt=""><figcaption></figcaption></figure>

3. Konfirmasi transaksi; simpan info posisi. Bisa dilihat di Liquidity / Portfolio:

<figure><img src="../../.gitbook/assets/en-solaux-orca-liquidity-pools.png" alt=""><figcaption></figcaption></figure>

<figure><img src="../../.gitbook/assets/en-solaux-orca-portfolio-positions.png" alt=""><figcaption></figcaption></figure>

<figure><img src="../../.gitbook/assets/en-solaux-orca-create-position-panel.png" alt=""><figcaption></figcaption></figure>

4. Saat menarik, kurangi likuiditas atau tutup posisi di halaman posisi, lalu konfirmasi di dompet.

<figure><img src="../../.gitbook/assets/image (315).png" alt=""><figcaption></figcaption></figure>

<figure><img src="../../.gitbook/assets/image (316).png" alt=""><figcaption></figcaption></figure>

## FAQ

### Q: Apakah bisa dipakai bersama pool Raydium?

**A:** Tidak. Posisi antar-DEX tidak saling kompatibel; saat menarik, pilih platform yang benar.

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
