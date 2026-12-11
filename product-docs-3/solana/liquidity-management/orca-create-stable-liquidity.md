---
description: Memilih Orca di halaman buat likuiditas terpadu; biaya layanan 0,08 SOL/pool.
---

# Orca: membuat stable pool

Alat **buat pool likuiditas** GTokenTool menggabungkan pembuatan pool banyak platform dalam satu halaman: setelah menghubungkan dompet, pilih platform **Orca** di bagian atas, isi pasangan token dan jumlah (atau harga), lalu tanda tangani. Pintu masuk resmi terpadu di [CreatePool](https://sol.gtokentool.com/zh-CN/liquidityManagement/CreatePool); artikel ini hanya menjelaskan alur **Orca**.

Biaya layanan platform **0,08 SOL / pool** (dipungut sekali saat membuat pool). On-chain ada biaya pembuatan pool/sewa akun: ikuti penjelasan di bawah opsi tersebut pada halaman CreatePool (biaya on-chain berbeda per jenis pool). **Orca** stable pool; setelah dibuat bisa dilihat di frontend Orca dan dirutekan setelah terdaftar di agregator.

## Persiapan

1. Dompet Solana ([Cara memasang dompet Phantom](https://docs.gtokentool.com/solana/auxiliary-tutorial/phantom-wallet-installation)), terhubung ke **Solana Mainnet**.
2. Siapkan biaya layanan **0,08 SOL / pool** dan biaya on-chain; sisakan sedikit SOL untuk biaya jaringan.
3. Siapkan **token tujuan** (fugible SPL atau Token-2022; NFT tidak bisa) dan saldo koin acuan.
4. Siapkan **0,08 SOL** platform + biaya akun/pembuatan pool sisi Orca sesuai halaman + biaya jaringan (ikuti tampilan sebelum dikirim).
5. Jaringan lancar (gunakan VPN/akselerator jika perlu).

## Langkah operasi

### 1. Buka halaman buat likuiditas dan hubungkan dompet

Buka halaman: [https://sol.gtokentool.com/zh-CN/liquidityManagement/CreatePool](https://sol.gtokentool.com/zh-CN/liquidityManagement/CreatePool)

Pastikan Mandarin dan **Solana Mainnet**, klik "Connect".

<figure><img src="../../.gitbook/assets/en-solliq-createpool-orca.png" alt="CreatePool Orca kosong"><figcaption><p>Buat pool likuiditas · Orca (biaya: 0,08 SOL setiap pembuatan pool)</p></figcaption></figure>

### 2. Pilih tab platform "Orca"

Di opsi jenis pool di atas halaman pilih platform **Orca** (teks chip saat ini Orca, bukan "Orca stable pool"; penjelasan formulir masih mungkin memuat kata "stable pool"). Platform berbeda mewakili DEX / kontrak pool berbeda dan posisinya tidak saling kompatibel.

Isi harga awal dan jumlah setoran sesuai formulir pool terpusat/stabil; periksa sebelum tanda tangan.

### 3. Pilih pasangan token dan isi parameter

* **Harga awal**: isi sesuai definisi halaman
* **Jumlah setoran**: sesuai halaman
* **Parameter pool lain**: mengikuti label formulir saat ini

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
