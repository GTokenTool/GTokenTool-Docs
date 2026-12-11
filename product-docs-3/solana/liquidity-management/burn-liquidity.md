---
description: Membakar LP atau NFT posisi pool Raydium / PumpSwap / Meteora, melepaskan hak tarik pool selamanya; biaya layanan 0,01 SOL.
---

# Solana: membakar pool likuiditas

Alat **bakar likuiditas** GTokenTool dipakai untuk membakar token LP atau NFT posisi di pool yang didukung, menghapus hak likuiditas terkait secara permanen. Cadangan pool tetap di dalam pool untuk trading, tetapi bagian yang dibakar tidak bisa ditarik lagi.

Biaya layanan platform **0,01 SOL** (halaman: `Biaya 0,01 SOL`). Ditambah biaya jaringan Solana.

Jenis pool yang didukung: **Raydium AMM V4, CPMM, CLMM, PumpSwap, Meteora DAMM V2**.

## Persiapan

1. Dompet Solana ([Cara memasang dompet Phantom](https://docs.gtokentool.com/solana/auxiliary-tutorial/phantom-wallet-installation)) yang memegang LP / posisi yang akan dibakar.
2. Siapkan **0,01 SOL** biaya layanan + biaya jaringan.
3. Ketahui **jenis pool** dan **koin acuan** (SOL / USDT / USDC) yang dipakai saat menambah pool.
4. Pastikan benar-benar ingin melepaskan hak tarik pool secara permanen — operasi tidak dapat dibatalkan.

## Langkah operasi

### 1. Buka halaman bakar likuiditas dan hubungkan dompet

Buka halaman: [https://sol.gtokentool.com/zh-CN/liquidityManagement/burnToken](https://sol.gtokentool.com/zh-CN/liquidityManagement/burnToken)

Pastikan Mandarin dan **Solana Mainnet**, klik "Connect".

<figure><img src="../../.gitbook/assets/en-solliq-burn-liquidity.png" alt="Formulir bakar likuiditas kosong"><figcaption><p>Bakar likuiditas (belum terhubung / biaya 0,01 SOL)</p></figcaption></figure>

### 2. Isi token, pilih koin acuan dan jenis pool

* Masukkan **kontrak token** (bisa juga alamat LP atau pool; halaman mendukung pengenalan otomatis).
* Pilih koin acuan: **SOL / USDT / USDC**.
* Pilih jenis pool: **V4 / CP / CL / PS / D2** (harus sama dengan saat menambah pool).

### 3. Periksa detail posisi

Setelah cocok, halaman menampilkan ID pool, info LP, dan saldo Anda. Jika muncul tidak ada posisi, periksa apakah jenis dan koin acuan salah.

### 4. Atur jumlah bakar dan konfirmasi

* AMM V4 / CPMM / PumpSwap: masukkan jumlah LP tidak melebihi saldo, atau gunakan pintasan **25% / 50% / 75% / 100%**.
* CLMM / DAMM V2: posisi berupa NFT, dibakar **seluruh posisi**; tidak ada kolom jumlah sebagian.

Setelah memastikan biaya **0,01 SOL**, kirim dan tanda tangani di dompet.

{% hint style="danger" %}
Pembakaran tidak dapat dibatalkan: setelah LP dibakar atau NFT posisi dikirim ke alamat burn, likuiditas terkait tidak bisa diambil kembali dan tidak lagi memperoleh biaya.
{% endhint %}

## Hasil dan catatan

* Bakar ≠ tarik pool: cadangan tetap di pool dan kurva harga pasar tidak berubah; yang hilang adalah hak LP Anda.
* Jika hanya ingin mengambil token kembali, gunakan [hapus likuiditas](remove-liquidity.md), jangan dibakar.

## FAQ

### Q: Apa bedanya bakar dan hapus?

**A:** Hapus mengembalikan SOL/token ke dompet sesuai proporsi; bakar menghancurkan hak LP dan tidak mengembalikan pokok, dipakai untuk membuktikan likuiditas "tidak bisa ditarik".

### Q: Apakah bisa membakar sebagian?

**A:** Untuk pool LP biasa bisa; CLMM / DAMM V2 hanya seluruh posisi.

### Q: Berapa biayanya?

**A:** **0,01 SOL** biaya layanan per operasi + biaya jaringan.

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
