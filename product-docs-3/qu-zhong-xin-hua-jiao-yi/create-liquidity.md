---
description: Menambah atau menarik likuiditas V2 di GTokenTool; jika pool belum ada, pool dibuat sesuai rasio setoran.
---

# Tambah / tarik likuiditas V2

Alat tambah pool V2 GTokenTool menempatkan "buat pool" dan "tarik pool" di satu halaman: masukkan alamat token platform, koin base pool dan rute terbaca otomatis, lalu isi jumlah kedua sisi untuk menambah pool; LP juga bisa ditarik di halaman yang sama. Jika pool belum ada, penambahan pool akan membuat pasangan trading sesuai rasio yang Anda setor.

## Tutorial video

{% embed url="https://youtu.be/eJKsIdWNktY" %}

## Persiapan

1. Satu dompet EVM ([Cara memasang dompet MetaMask](https://docs.gtokentool.com/fu-zhu-xin-xi/metamask-installation)), dengan koin native untuk membayar biaya platform dan gas.
2. Alamat kontrak token yang sudah diterbitkan.
3. Koin base pool: utamakan token standar tanpa pajak seperti USDT, USDC, atau WBNB.
4. Jumlah kedua token. Pool V2 menetapkan harga berdasarkan rasio; saat penambahan pertama, rasio kedua token adalah harga awal.
5. Biaya platform (mengikuti tampilan halaman): tambah pool di BSC 0,01 BNB; tarik pool tidak dikenakan biaya platform, hanya gas.

{% hint style="warning" %}
Token dengan pajak transfer, callback, dividen, atau batas kepemilikan per alamat bisa membuat proses tambah pool, refund, atau dividen gagal. Jangan pilih token seperti itu sebagai koin base pool; jika token platform sendiri berfitur, uji dulu dengan nominal kecil.
{% endhint %}

## Langkah operasi

### 1. Buka halaman dan hubungkan dompet

Buka: [https://www.gtokentool.com/addliquidity?chainId=56](https://www.gtokentool.com/addliquidity?chainId=56)

Hubungkan dompet di kanan atas dan pastikan jaringan adalah chain tempat Anda ingin menambah pool. Di atas halaman ada dua tab: "Tambah likuiditas" dan "Tarik likuiditas".

### 2. Isi alamat token dan baca base pool / rute

Tempel alamat token ERC-20 Anda di "Alamat token", lalu klik `Baca base pool / rute`.

* Token standar yang dibuat platform dan menyimpan koin base pool akan otomatis mengisi koin base pool dan rute.
* Jika koin base pool tidak tercatat, halaman akan meminta Anda memilih koin base pool dan rute sendiri.
* Pasangan trading yang sudah ada akan langsung menampilkan alamat pasangan; jika belum ada, pool dibuat sesuai rasio saat menambah.

<figure><img src="../.gitbook/assets/en-evm-addliquidity-form.png" alt=""><figcaption><p>Tambah likuiditas V2: alamat token, rute, jumlah kedua sisi, dan biaya platform</p></figcaption></figure>

### 3. Pilih koin base pool, isi jumlah dan slippage

* **Alamat koin base pool**: pilih koin umum dari dropdown, atau isi langsung alamat kontrak ERC-20.
* **Jumlah token / jumlah koin base pool**: isi jumlah kedua sisi yang akan disetor. Jika pool sudah ada, mengubah satu sisi akan otomatis menghitung sisi lain sesuai rasio cadangan on-chain.
* **Slippage (%)**: kosongkan atau isi 0 untuk tanpa jumlah minimum; umumnya cukup 1.

Halaman menampilkan harga saat ini dan estimasi LP yang diperoleh.

### 4. Otorisasi dan tambah likuiditas

Penambahan pool pertama untuk suatu ERC-20 memerlukan otorisasi; sisi koin native tidak perlu otorisasi dan langsung dibayar bersama transaksi. Setelah otorisasi selesai, klik `Tambah likuiditas` dan konfirmasi di dompet. Token LP masuk ke dompet Anda setelah berhasil.

### 5. Tarik likuiditas (opsional)

Beralih ke tab "Tarik likuiditas":

1. Isi alamat LP (pasangan trading), klik `Baca pool`; halaman akan membaca kedua token, saldo LP Anda, dan jumlah yang bisa diambil sesuai porsi.
2. Isi jumlah LP yang ditarik; klik `Semua` untuk menarik seluruhnya.
3. Penarikan pertama memerlukan otorisasi token LP, lalu klik `Tarik likuiditas` dan konfirmasi di dompet.

Sisi koin native akan diurai oleh rute menjadi BNB dan dikembalikan ke Anda.

<figure><img src="../.gitbook/assets/en-evm-removeliquidity-form.png" alt=""><figcaption><p>Tarik likuiditas V2: setelah LP dibaca, kedua aset diambil sesuai rasio</p></figcaption></figure>

## Hasil dan catatan

* Setelah berhasil menambah pool, Anda memperoleh token LP yang mewakili porsi Anda; saat menarik pool, LP dibakar dan kedua token diambil sesuai rasio saat itu.
* Jika pool belum ada, penambahan pool akan membuat pasangan trading; rasio setoran pertama menentukan harga awal — periksa sekali lagi sebelum mengirim.
* Biaya platform tambah pool di BSC 0,01 BNB; chain lain mengikuti halaman, dan penarikan pool tidak dikenakan biaya platform.
* Jumlah yang kembali saat menarik pool berubah mengikuti harga dan biaya pool; nilainya kira-kira tetap, tetapi bisa terjadi impermanent loss.
* Setiap langkah memerlukan gas; untuk token berpajak atau berdividen, pastikan koin base pool adalah token standar agar penambahan pool dan dividen tidak bermasalah.

## FAQ

### Q: Berapa jumlah kedua token yang perlu disiapkan?

**A:** Jika pool sudah ada, kedua sisi disesuaikan dengan rasio cadangan on-chain; jika pool baru, dibuat sesuai rasio yang Anda isi. Halaman menampilkan jumlah yang diharapkan — isi sesuai perhitungan halaman.

### Q: Apakah bisa langsung menarik setelah menambah pool?

**A:** Bisa; penarikan pool tidak dikenakan biaya platform, hanya gas. Yang kembali adalah kedua token pada rasio saat itu, jumlahnya bisa berbeda dari saat disetor.

### Q: Mengapa koin base pool disarankan USDT, USDC, WBNB?

**A:** Itu token standar tanpa pajak, paling stabil untuk penambahan pool dan swap berikutnya. Token dengan pajak transfer, callback, atau batas per alamat bisa membuat penambahan pool, refund, atau dividen gagal.

### Q: Apakah token otomatis punya harga setelah menambah pool?

**A:** Ya. Pool V2 menetapkan harga berdasarkan rasio cadangan kedua token; rasio penambahan pertama adalah harga pembukaan. Semakin dalam pool, semakin kecil slippage.

### Q: Apakah biaya platform dan gas sama?

**A:** Berbeda. Biaya platform adalah biaya layanan tambah pool dari GTokenTool, sedangkan gas adalah biaya jaringan untuk mengemas transaksi; keduanya perlu disiapkan.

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

