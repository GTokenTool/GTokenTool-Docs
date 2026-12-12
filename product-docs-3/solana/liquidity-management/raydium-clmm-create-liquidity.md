---
description: Memilih Raydium CLMM likuiditas terpusat di halaman buat likuiditas terpadu; biaya layanan 0,08 SOL/pool.
---

# Solana: tambah likuiditas stablecoin (CLMM)

Alat **buat pool likuiditas** GTokenTool menggabungkan pembuatan pool banyak platform dalam satu halaman: setelah menghubungkan dompet, pilih jenis pool **CLMM stable pool**, isi pasangan token dan jumlah (atau harga), lalu tanda tangani. Pintu masuk resmi terpadu di [CreatePool](https://sol.gtokentool.com/zh-CN/liquidityManagement/CreatePool); artikel ini hanya menjelaskan alur **CLMM stable pool**.

## Tutorial video

{% embed url="https://youtu.be/cGobK9dgxZ4" %}

Biaya layanan platform **0,08 SOL / pool** (dipungut sekali saat membuat pool). On-chain ada biaya pembuatan pool/sewa akun: resmi sekitar **0,15 SOL**, disarankan menyiapkan sekitar **0,25 SOL**. Raydium **CLMM** (likuiditas terpusat), cocok untuk menyediakan likuiditas di rentang harga tertentu; mendukung pool satu token (hanya menyetor token tujuan).

## Persiapan

1. Dompet Solana ([Cara memasang dompet Phantom](https://docs.gtokentool.com/solana/auxiliary-tutorial/phantom-wallet-installation)), terhubung ke **Solana Mainnet**.
2. Siapkan biaya layanan **0,08 SOL / pool** dan biaya on-chain; sisakan sedikit SOL untuk biaya jaringan.
3. Siapkan **token tujuan** (fugible SPL atau Token-2022; NFT tidak bisa) dan saldo koin acuan.
4. Biaya resmi pembuatan pool CLMM sekitar **0,15 SOL**; disarankan total sekitar **0,25 SOL** + 0,08 biaya platform, ikuti halaman.
5. Jaringan lancar (gunakan VPN/akselerator jika perlu).

## Langkah operasi

### 1. Buka halaman buat likuiditas dan hubungkan dompet

Buka halaman: [https://sol.gtokentool.com/zh-CN/liquidityManagement/CreatePool](https://sol.gtokentool.com/zh-CN/liquidityManagement/CreatePool)

Pastikan Mandarin dan **Solana Mainnet**, klik "Connect".

<figure><img src="../../.gitbook/assets/en-solliq-createpool-clmm-stable.png" alt="CreatePool CLMM kosong"><figcaption><p>Buat pool likuiditas · Raydium CLMM stable pool (biaya: 0,08 SOL setiap pembuatan pool)</p></figcaption></figure>

### 2. Pilih jenis pool "CLMM stable pool"

Di opsi jenis pool di atas halaman pilih **CLMM stable pool**. Opsi berbeda mewakili DEX / kontrak pool berbeda dan posisinya tidak saling kompatibel.

CLMM memerlukan **harga awal** dan jumlah setoran, serta pemahaman rentang harga: hanya saat harga berada dalam rentang Anda, biaya terus diperoleh.

### 3. Pilih pasangan token dan isi parameter

* **Harga awal**: berapa koin acuan untuk 1 token tujuan
* **Jumlah setoran**: sesuai halaman; bisa memakai pool satu token yang hanya menyetor token tujuan
* **Tingkat fee**: pilih dari pilihan halaman

### 4. Periksa biaya, buat, dan tanda tangani

Baris biaya menampilkan biaya layanan platform (**0,08 SOL / pool**). Setelah memastikan harga awal dan jumlah, klik buat/konfirmasi dan tanda tangani di dompet.

{% hint style="warning" %}
Pembuatan pool langsung membentuk pool yang bisa diperdagangkan. Untuk pertama kali, gunakan dana yang siap rugi; jika Token-2022 membawa ekstensi tidak didukung, halaman menahan sebelum tanda tangan.
{% endhint %}

### 5. Simpan info pool

Setelah berhasil, simpan **alamat pool** dan signature transaksi, pastikan dompet menerima LP atau NFT posisi, lalu pertimbangkan menambah likuiditas, mengunci, atau membakar.

## Hasil dan catatan

* Biaya layanan platform **0,08 SOL** / pool, ditambah biaya on-chain dan biaya jaringan.
* Membuat pool bukan mengunci permanen: bisa ditarik dengan [hapus likuiditas](remove-liquidity.md); untuk membuktikan "tidak bisa ditarik", gunakan [bakar likuiditas](burn-liquidity.md) atau [buat kunci](../lock/create-lock.md).
* Posisi platform A tidak bisa ditemukan di pintu masuk platform B.

## FAQ

### Q: Berapa biaya membuat pool likuiditas?

**A:** Platform memungut **0,08 SOL / pool** sekali. Ditambah biaya pembuatan pool/sewa DEX terpilih dan biaya jaringan; lihat "Persiapan".

### Q: Apakah Token-2022 didukung?

**A:** Fugible SPL dan Token-2022 didukung, tetapi setiap bursa hanya menerima ekstensi whitelist; yang tidak didukung ditolak sebelum pembuatan pool. NFT (desimal 0, supply 1) tidak bisa.

### Q: Apakah perlu membuat OpenBook market ID dulu?

**A:** Saat memilih **AMM V4**, market dibuat otomatis; CPMM / CLMM / DLMM / DAMM V2 / PumpSwap / Orca tidak memakai market OpenBook.

### Q: Apakah pembuatan pool mengunci token permanen?

**A:** Tidak. Anda memperoleh LP atau NFT posisi yang bisa dihapus likuiditasnya. Hanya membakar LP atau memakai alat kunci yang membatasi penarikan.

### Q: Apa itu pool satu token?

**A:** Memungkinkan menyetor hanya token tujuan dengan rentang harga terbatas, sisi lain terbentuk selama transaksi; modal lebih sedikit, tetapi bergantung pada harga yang tetap dalam rentang.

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

