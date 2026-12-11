---
description: Memilih Raydium AMM V4 di halaman buat likuiditas terpadu; OpenBook market dibuat otomatis dan likuiditas ditambahkan; biaya layanan 0,08 SOL/pool.
---

# Raydium AMM: buat likuiditas (tambah pool)

Alat **buat pool likuiditas** GTokenTool menggabungkan pembuatan pool banyak platform dalam satu halaman: setelah menghubungkan dompet, pilih jenis pool **AMM V4**, isi pasangan token dan jumlah (atau harga), lalu tanda tangani. Pintu masuk resmi terpadu di [CreatePool](https://sol.gtokentool.com/zh-CN/liquidityManagement/CreatePool); artikel ini hanya menjelaskan alur **AMM V4**.

Biaya layanan platform **0,08 SOL / pool** (dipungut sekali saat membuat pool). On-chain ada biaya pembuatan pool/sewa akun platform: di mainnet di luar likuiditas acuan biasanya total sekitar **0,80 SOL** (termasuk pembuatan market otomatis); di testnet karena biaya Raydium lebih tinggi bisa sekitar **1,65 SOL**.

Raydium **AMM V4** (sering disebut AMM V2/V4/pool standar; dasarnya adalah jenis AMM standar yang sama).

## Tutorial video

{% embed url="https://youtu.be/N6rQNz1uoxw" %}

{% embed url="https://youtu.be/pGsl0PbSzCY" %}

## Persiapan

1. Dompet Solana ([Cara memasang dompet Phantom](https://docs.gtokentool.com/solana/auxiliary-tutorial/phantom-wallet-installation)), terhubung ke **Solana Mainnet**.
2. Siapkan biaya layanan **0,08 SOL / pool** dan biaya on-chain yang dijelaskan di bawah; sisakan sedikit SOL untuk biaya jaringan.
3. Siapkan **token tujuan** (fugible SPL atau Token-2022; NFT tidak bisa dibuatkan pool) dan saldo koin acuan.
4. AMM V4 di luar likuiditas acuan perlu sekitar **0,65 SOL** (sewa akun OpenBook/pool, biaya platform, dan gas); di mainnet total umumnya sekitar **0,80 SOL** (ditambah koin acuan yang Anda masukkan), ikuti halaman.
5. Jaringan lancar (gunakan VPN/akselerator jika perlu).

## Langkah operasi

### 1. Buka halaman buat likuiditas dan hubungkan dompet

Buka halaman: [https://sol.gtokentool.com/zh-CN/liquidityManagement/CreatePool](https://sol.gtokentool.com/zh-CN/liquidityManagement/CreatePool)

Pastikan bahasa Mandarin dan jaringan **Solana Mainnet**, klik "Connect" untuk menghubungkan dompet yang memegang token.

<figure><img src="../../.gitbook/assets/en-solliq-createpool-amm-v4.png" alt="CreatePool AMM V4 kosong"><figcaption><p>Buat pool likuiditas · Raydium AMM V4 (biaya: 0,08 SOL setiap pembuatan pool)</p></figcaption></figure>

### 2. Pilih jenis pool "AMM V4"

Di opsi jenis pool di atas halaman pilih **AMM V4**. Opsi berbeda mewakili DEX / kontrak pool berbeda dan posisinya tidak saling kompatibel.

AMM V4 **otomatis membuat OpenBook market** selama pembuatan pool; tidak perlu membuat atau mengisi Market ID terpisah.

### 3. Pilih pasangan token dan isi parameter

* **Jumlah token dasar**: jumlah token tujuan, jangan melebihi saldo
* **Jumlah koin acuan**: jumlah sisi acuan seperti SOL/USDC, jangan melebihi saldo
* **Harga awal**: diperkirakan otomatis dari rasio kedua jumlah; periksa sebelum tanda tangan

### 4. Periksa biaya, buat, dan tanda tangani

Baris biaya halaman menampilkan biaya layanan platform (**0,08 SOL / pool**). Setelah memastikan harga awal dan jumlah, klik tombol buat/konfirmasi dan tanda tangani di dompet.

{% hint style="warning" %}
Pembuatan pool langsung membentuk pool yang bisa diperdagangkan. Untuk pertama kali, gunakan hanya dana yang siap rugi; jika Token-2022 membawa ekstensi yang tidak didukung platform, halaman akan menahan sebelum tanda tangan.
{% endhint %}

### 5. Simpan info pool

Setelah berhasil, simpan **alamat pool** dan signature transaksi, pastikan dompet menerima token LP atau NFT posisi, lalu pertimbangkan menambah likuiditas, mengunci, atau membakar.

## Hasil dan catatan

* Biaya layanan platform **0,08 SOL** / pool, ditambah biaya pembuatan pool on-chain dan biaya jaringan.
* Membuat pool bukan mengunci permanen: nanti bisa ditarik dengan [hapus likuiditas](remove-liquidity.md); untuk membuktikan "tidak bisa ditarik", gunakan [bakar likuiditas](burn-liquidity.md) atau [buat kunci](../lock/create-lock.md).
* Posisi yang dibuat di platform A tidak bisa ditemukan di pintu masuk platform B.

## FAQ

### Q: Berapa biaya membuat pool likuiditas?

**A:** Platform memungut biaya layanan **0,08 SOL / pool** sekali. Ditambah biaya pembuatan pool/sewa DEX terpilih dan biaya jaringan; lihat "Persiapan" dan penjelasan halaman.

### Q: Apakah Token-2022 didukung?

**A:** Fugible SPL dan Token-2022 didukung, tetapi setiap bursa hanya menerima ekstensi whitelist; ekstensi yang tidak didukung ditolak sebelum pembuatan pool. NFT (desimal 0, supply 1) tidak bisa dibuatkan pool.

### Q: Apakah perlu membuat OpenBook market ID dulu?

**A:** Saat memilih **AMM V4**, pembuatan market dilakukan otomatis oleh alur pembuatan pool; tidak perlu mengisi Market ID. CPMM / CLMM / DLMM / DAMM V2 / PumpSwap / Orca tidak memakai market OpenBook.

### Q: Apakah pembuatan pool mengunci token permanen?

**A:** Tidak. Anda memperoleh LP atau NFT posisi yang bisa dihapus likuiditasnya nanti. Hanya membakar LP atau memakai alat kunci yang membatasi penarikan.

### Q: Apakah Raydium AMM mendukung Token-2022?

**A:** AMM V4 tradisional terutama untuk SPL standar; untuk Token-2022 utamakan **CPMM** atau jenis pool lain yang mendukung.

### Q: Apa yang terjadi jika likuiditas awal terlalu kecil?

**A:** Sisi acuan terlalu kecil bisa ditolak Raydium (misalnya error 0x39); tambah jumlah kedua sisi atau setidaknya sisi acuan.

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
