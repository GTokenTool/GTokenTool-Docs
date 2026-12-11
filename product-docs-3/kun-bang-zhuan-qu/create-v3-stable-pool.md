---
description: "Membuat pool pasangan stablecoin di PancakeSwap V3 dengan satu token: pilih koin base pool, isi harga dan jumlah, pool dibuat dalam satu langkah on-chain."
---

# Membuat stable pool V3

Stable pool V3 GTokenTool hanya menyetor token proyek, lalu menempatkan likuiditas pada satu sisi rentang sempit "token proyek × stablecoin" sesuai harga yang Anda isi. Alat ini dioptimalkan untuk PancakeSwap V3 dengan tingkat fee tetap 0,01%, cocok untuk stablecoin dan aset sejenis yang fluktuasi harganya kecil.

Stable pool hanya mendukung **token standar**; token dengan pajak atau mekanisme lain harus memakai tambah pool V2.

## Persiapan

1. Satu komputer atau ponsel.
2. Dompet BSC ([Cara memasang dompet MetaMask](../fu-zhu-xin-xi/metamask-installation.md)).
3. Alamat token proyek yang akan dibuatkan pool, dan token tersebut harus token standar (tanpa pajak/mekanisme transfer).
4. Di dompet siapkan: token proyek + biaya 0,02 BNB + gas.
5. Koin base pool: stablecoin seperti USDT / USDC / DAI sesuai dropdown halaman.

## Langkah operasi

### 1. Hubungkan dompet dan pastikan jaringan

Buka [https://www.gtokentool.com/stableSwap?chainId=56](https://www.gtokentool.com/stableSwap?chainId=56), klik "Hubungkan dompet" di kanan atas, pilih dompet browser (misalnya Injected / MetaMask), dan beralih ke **BNB Chain**.

Setelah berhasil, alamat dompet Anda tampil di kanan atas.

<figure><img src="../.gitbook/assets/en-bz-stable-page.png" alt=""><figcaption><p>Halaman buat stable pool V3</p></figcaption></figure>

<figure><img src="../.gitbook/assets/en-bz-stable-connect-modal.png" alt=""><figcaption><p>Hubungkan dompet: pilih dompet browser dan beralih ke BNB Chain</p></figcaption></figure>

### 2. Pilih koin base pool

"Pilih bursa" terkunci ke **PancakeSwap V3**; di "Pilih koin base pool" pilih USDT, USDC, atau DAI (sesuai dropdown halaman).

Koin base pool adalah stablecoin di sisi lain pool; harga yang diisi nanti dihitung dalam koin ini.

<figure><img src="../.gitbook/assets/en-bz-stable-base-asset.png" alt=""><figcaption><p>Pilih bursa dan koin base pool</p></figcaption></figure>

### 3. Masukkan alamat token proyek

Isi alamat kontrak token proyek di "Alamat token". Setelah kontrak terbaca, di bawahnya tampil "simbol token · desimal" dan saldo dompet.

{% hint style="info" %}
Stable pool hanya mendukung token standar. Token dengan pajak, potongan transfer, atau mekanisme lain harus memakai pool likuiditas V2, bukan stable pool.
{% endhint %}

<figure><img src="../.gitbook/assets/en-bz-stable-token-address.png" alt=""><figcaption><p>Masukkan alamat token proyek, cek simbol, desimal, dan saldo</p></figcaption></figure>

### 4. Isi harga transaksi dan jumlah penambahan pool

* **Harga transaksi**: `1 token proyek = ? koin base pool`. Misalnya isi 1 berarti 1 token proyek = 1 USDT.
* **Jumlah penambahan pool**: jumlah token proyek yang dimasukkan ke pool; klik "Semua" untuk mengisi sesuai saldo saat ini.

Dengan fee 0,01%, halaman hanya menempatkan likuiditas di sisi token proyek: jika token proyek adalah token0, rentang dibuka di atas harga saat ini; jika token1, rentang dibuka di bawah harga saat ini. Sebelum mengisi harga, pastikan urutan token proyek dan koin base pool agar rentang tidak terbalik.

<figure><img src="../.gitbook/assets/en-bz-stable-full-card.png" alt=""><figcaption><p>Pilih koin base pool, isi alamat token, harga, dan jumlah penambahan pool</p></figcaption></figure>

### 5. Klik "Tambah pool sekarang"

Pastikan "Biaya : 0,02 BNB" dan jumlah penambahan pool, lalu klik "Tambah pool sekarang".

Penggunaan pertama token ini memerlukan otorisasi ke rute pembuatan pool; dompet akan menampilkan dua konfirmasi: **otorisasi** dan **buat pool**. Setelah transaksi berhasil, halaman menampilkan "Pool berhasil dibuat" dan hash transaksi.

<figure><img src="../.gitbook/assets/en-bz-stable-pool-created.png" alt=""><figcaption><p>Pool berhasil dibuat: hash transaksi ditampilkan</p></figcaption></figure>

## Hasil dan catatan

* Setelah berhasil, Anda memperoleh posisi V3 dengan harga di rentang sempit yang Anda atur; urutan token proyek dan stablecoin menentukan arah rentang.
* Stable pool hanya mendukung token standar. Token dengan pajak atau mekanisme lain harus memakai V2 — jangan paksakan stable pool.
* Harga yang salah membuat rentang terbuka di sisi berlawanan dari harga saat ini dan harus ditarik lalu diulang; periksa arah dan jumlah sekali lagi sebelum mengirim.
* Fee tetap 0,01%; setelah harga keluar dari rentang, posisi berhenti menghasilkan biaya — hanya cocok untuk aset dengan fluktuasi kecil.
* Biaya platform 0,02 BNB, ditambah gas otorisasi dan pembuatan pool; baris "Biaya" di halaman menampilkan biaya saat ini.

## FAQ

### Q: Apa itu stable pool satu token V3?

**A:** Pool likuiditas terpusat PancakeSwap V3 yang memungkinkan Anda hanya menyetor sisi token proyek, memusatkan likuiditas pada rentang harga sempit pasangan stablecoin. Pemanfaatan modal lebih tinggi daripada V2 dan slippage lebih rendah.

### Q: Apakah hanya untuk stablecoin?

**A:** Stable pool cocok untuk pasangan aset terikat yang harganya mendekati 1:1; token berfluktuasi besar lebih cocok untuk V2 atau pool rentang V3 biasa.

### Q: Apakah perlu dua token untuk membuat pool?

**A:** Tidak. Halaman hanya meminta setoran token proyek dan mengonversi sisi lain sesuai harga yang Anda isi; koin base pool hanya menjadi acuan harga dan pasangan trading.

### Q: Apakah token berpajak bisa membuat stable pool?

**A:** Tidak. Stable pool hanya mendukung token standar; token dengan pajak atau mekanisme lain harus membuat pool likuiditas V2.

### Q: Apa arti mengisi harga 1?

**A:** Berarti 1 token proyek = 1 koin base pool. Harga menentukan posisi rentang likuiditas; salah arah membuat rentang terbuka di sisi berlawanan dan harus ditarik lalu diulang.

### Q: Berapa biayanya?

**A:** Biaya pembuatan pool 0,02 BNB, ditambah gas otorisasi dan pembuatan pool. Baris "Biaya" di halaman langsung menampilkan biaya saat ini.

## Terhubung dengan GTokenTool

* **Komunitas Telegram**: [klik untuk masuk grup resmi](https://t.me/gtokentool)
* **Twitter (X)**: [ikuti kami untuk kabar terbaru](https://x.com/gtokentool)
* **Dokumentasi resmi**: [buka dokumentasi GitBook](https://docs.gtokentool.com/)
* **Kode open source**: [kunjungi repositori GitHub](https://github.com/GTokenTool/GTokenTool-Docs)
* **Tutorial video**: [berlangganan kanal YouTube](https://www.youtube.com/@GTokenTool)

> **Peringatan risiko dan penafian**
>
> GTokenTool berhak mengubah, memodifikasi, atau membatalkan pengumuman ini kapan saja dengan alasan apa pun tanpa pemberitahuan sebelumnya.
>
> Informasi di atas hanya untuk referensi. GTokenTool tidak merekomendasikan atau menjamin aset virtual, produk, atau promosi apa pun di platform ini. Harga aset virtual sangat fluktuatif, dan investasi serta perdagangan aset virtual mengandung risiko besar. **Berinvestasilah dengan hati-hati.**
