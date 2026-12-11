---
description: Tutorial pendukung membuat dan menarik likuiditas DLMM / DAMM di antarmuka resmi Meteora atau GTokenTool.
---

# Meteora Swap: tambah / tarik pool

Meteora menyediakan infrastruktur likuiditas di Solana (termasuk pool dinamis, DLMM, dll.). Setelah pool dibuat, token berpeluang dirutekan oleh agregator seperti Jupiter (tampil atau tidak tergantung aturan Jupiter dan kualitas pool).

## Persiapan

1. Dompet Solana dengan token tujuan dan koin acuan cukup (SOL/USDC, dll.).
2. Jika ingin lebih mudah terdaftar di agregator, penuhi persyaratan ukuran likuiditas pihak terkait (ikuti dokumentasi Jupiter).
3. Bisa juga langsung memakai GTokenTool CreatePool dengan **DLMM** atau **DAMM V2**.

## Langkah operasi

### Rekomendasi: GTokenTool

Buka [https://sol.gtokentool.com/zh-CN/liquidityManagement/CreatePool](https://sol.gtokentool.com/zh-CN/liquidityManagement/CreatePool), pilih **DLMM** atau **DAMM V2**, isi sesuai tutorial terkait. Biaya platform **0,08 SOL / pool**.

### Antarmuka resmi (pendukung)

1. Buka aplikasi Meteora: [https://app.meteora.ag](https://app.meteora.ag) (pintu jenis pool mengikuti navigasi resmi). Temukan Create Pool / buat pool:

<figure><img src="../../.gitbook/assets/en-solaux-meteora-pools-page.png" alt=""><figcaption></figcaption></figure>

2. Pilih Create Pool / buat pool, pilih jenis pool sesuai proyek (pool volatil / stabil, dll.; sebagian opsi meme mungkin mengunci likuiditas permanen — baca penjelasannya).

<figure><img src="../../.gitbook/assets/en-solaux-meteora-choose-pool-type.png" alt=""><figcaption></figcaption></figure>

3. Pilih Base (token Anda) dan Quote (SOL/USDC, dll.), masukkan jumlah awal untuk menentukan harga.

<figure><img src="../../.gitbook/assets/en-solaux-meteora-create-pool-form.png" alt=""><figcaption></figcaption></figure>

4. Setelah konfirmasi dompet, masuk halaman pool; gunakan Deposit / Withdraw / Swap untuk mengelola.

<figure><img src="../../.gitbook/assets/en-solaux-meteora-pool-page.png" alt=""><figcaption></figcaption></figure>

### Tarik pool

Di halaman pool resmi pilih **Withdraw**, atau gunakan GTokenTool [hapus likuiditas](https://sol.gtokentool.com/zh-CN/liquidityManagement/remove) (untuk DAMM V2 dll. pilih jenis pool yang benar).

## FAQ

### Q: Apakah harus likuiditas 500 dolar?

**A:** Itu ambang pengalaman dari dokumentasi lama untuk "lebih mudah masuk Jupiter", bukan syarat on-chain pembuatan pool; ikuti persyaratan listing/routing Jupiter terbaru.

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
