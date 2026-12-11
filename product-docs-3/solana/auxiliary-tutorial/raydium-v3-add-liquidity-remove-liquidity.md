---
description: Penjelasan pendukung menambah/menarik pool di antarmuka resmi Raydium standar/CPMM, dibandingkan dengan GTokenTool CreatePool.
---

# Raydium V3: tambah dan hapus likuiditas

"Raydium V3" dalam dokumentasi komunitas sering merujuk pada **jalur pool standar tanpa membuat OpenBook sendiri dan biaya lebih rendah (CPMM, dll.)**. Teks tombol pastinya mengikuti UI Raydium saat ini; di GTokenTool ini setara dengan opsi **CPMM** (serta CLMM) di CreatePool.

## Tutorial video

{% embed url="https://youtu.be/AEkgk44asBI" %}

## Persiapan

1. Dompet Solana; tangani otoritas freeze/mint token sesuai persyaratan Raydium (umumnya perlu melepas freeze).
2. Siapkan biaya pembuatan pool (CPMM resmi umumnya sekitar **0,2 SOL**) dan biaya jaringan; GTokenTool memungut tambahan **0,08 SOL / pool**.
3. Ketahui: sebagian alat sniper/dashboard pihak ketiga belum sepenuhnya mendukung CPMM/CLMM.

## Langkah operasi

### Rekomendasi: GTokenTool

1. Buka [https://sol.gtokentool.com/zh-CN/liquidityManagement/CreatePool](https://sol.gtokentool.com/zh-CN/liquidityManagement/CreatePool).
2. Pilih **CPMM** (constant product standar) atau **CLMM**.
3. Isi pasangan token dan jumlah/harga → tanda tangani. Detail di [tutorial Raydium CPMM](../liquidity-management/raydium-cpmm-create-liquidity.md) dan [tutorial CLMM](../liquidity-management/raydium-clmm-create-liquidity.md).

### Tambah pool di antarmuka resmi (pendukung)

1. Buka [https://raydium.io/liquidity-pools/](https://raydium.io/liquidity-pools/) (atau pintu likuiditas di navigasi resmi), hubungkan dompet. Bahasa bisa diganti lewat pengaturan kanan atas:

<figure><img src="../../.gitbook/assets/en-solaux-raydium-settings-language.png" alt=""><figcaption></figcaption></figure>

2. Pilih buat → AMM standar / CPMM (untuk likuiditas terpusat pilih CLMM, operasinya lebih kompleks).

<figure><img src="../../.gitbook/assets/en-solaux-raydium-v3-pools-page.png" alt=""><figcaption></figcaption></figure>

<figure><img src="../../.gitbook/assets/en-solaux-raydium-v3-create-pool-type.png" alt=""><figcaption></figcaption></figure>

3. Isi jumlah token, jumlah acuan, waktu pembukaan, dan harga awal → inisialisasi dan konfirmasi dompet.

<figure><img src="../../.gitbook/assets/en-solaux-raydium-v3-initial-liquidity.png" alt=""><figcaption></figcaption></figure>

<figure><img src="../../.gitbook/assets/en-solaux-raydium-v3-start-time.png" alt=""><figcaption></figcaption></figure>

Raydium biasanya menyediakan perbandingan UTC dan zona waktu lokal untuk waktu pembukaan:

<figure><img src="../../.gitbook/assets/en-solaux-raydium-v3-start-time-calendar.png" alt=""><figcaption></figcaption></figure>

<figure><img src="../../.gitbook/assets/en-solaux-raydium-v3-clmm-price-range.png" alt=""><figcaption></figcaption></figure>

4. Simpan info pool dari pemberitahuan berhasil.

<figure><img src="../../.gitbook/assets/en-solaux-raydium-v3-clmm-deposit-amount.png" alt=""><figcaption></figcaption></figure>

### Hapus likuiditas

* Resmi: temukan pool standar di Portfolio / posisi saya, lalu hapus sesuai proporsi.

<figure><img src="../../.gitbook/assets/en-solaux-raydium-v3-portfolio-positions.png" alt=""><figcaption></figcaption></figure>

<figure><img src="../../.gitbook/assets/image (325).png" alt=""><figcaption></figcaption></figure>

* Atau gunakan GTokenTool [hapus likuiditas](https://sol.gtokentool.com/zh-CN/liquidityManagement/remove).

Jika waktu pembukaan diatur di masa depan, posisi mungkin tidak terlihat sebelum pembukaan.

## FAQ

### Q: Apa kelebihan V3/CPMM dibanding V2 lama?

**A:** Umumnya tidak perlu membuat Market ID manual, biaya pembuatan pool lebih rendah, dan lebih mudah mendukung Token-2022. Kekurangannya, sebagian toolchain lama belum beradaptasi.

### Q: Belum menutup otoritas freeze?

**A:** Buka [manajemen token](https://sol.gtokentool.com/zh-CN/Token/management), lepas otoritas freeze, lalu coba lagi; jika tetap gagal, bersihkan cache atau ganti jaringan.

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
