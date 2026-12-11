---
description: Menerbitkan peluncuran baru dengan harga satuan tetap; mendukung mint saat transfer, atau hanya dompet khusus Binance AI yang boleh ikut.
---

# Buat peluncuran baru (Rune / Inscription)

Peluncuran baru (sering disebut Rune atau Inscription) adalah cara penerbitan "transfer sekaligus mint": pengguna mentransfer sejumlah koin native ke alamat kontrak, dan kontrak langsung mengirim token ke alamat pengguna sesuai "harga satuan × jumlah bagian" — tanpa otorisasi, tanpa menunggu transaksi kedua.

Alat peluncuran baru GTokenTool mengubah proses ini menjadi satu formulir: isi alamat token, harga satuan, jumlah per bagian, dan alamat penerima lalu deploy. Mendukung dua cara partisipasi: **peluncuran biasa** dan **khusus Binance AI**, serta opsional batas total mint dan batas per alamat.

Mendukung dua cara partisipasi: **peluncuran biasa** bisa diikuti dompet apa pun; **khusus Binance AI** hanya menerima dompet yang memiliki Binance Agent ID, dan halaman hanya menyediakan perintah untuk disalin ke Binance AI, saat ini hanya mendukung mainnet dan testnet BNB Chain.

## Persiapan

1. Satu dompet EVM ([Cara memasang dompet MetaMask](https://docs.gtokentool.com/fu-zhu-xin-xi/metamask-installation)), dengan sedikit koin native untuk biaya deploy dan gas.
2. Token ERC-20 yang akan diterbitkan, dan dompet pembuat harus memegang jumlah yang cukup:
   * Peluncuran baru mengirim token ke pengguna sesuai jumlah bagian yang di-mint; pembuat perlu mengotorisasi token ke kontrak yang akan di-deploy lebih dulu.
   * Disarankan menyiapkan sesuai "total mint × jumlah per bagian"; jika total tidak diatur, setidaknya cukup untuk menutupi jumlah yang benar-benar dijual.
3. Trading token harus dimatikan. Jika tidak, pengguna bisa menambah token peluncuran ke pool untuk arbitrase lalu kembali ikut.
4. Kepemilikan token tidak boleh hilang, jika tidak kontrak mungkin tidak bisa mengirim normal.

## Langkah operasi

### 1. Hubungkan dompet dan pilih jaringan

Buka [https://www.gtokentool.com/createInscription?chainId=56](https://www.gtokentool.com/createInscription?chainId=56), hubungkan dompet di kanan atas. Jaringan di atas halaman adalah chain yang dipakai deploy kali ini; setelah berganti jaringan, biaya layanan dan fitur yang tersedia ikut berubah.

<figure><img src="../.gitbook/assets/en-mx-runes-form.png" alt=""><figcaption><p>Isi parameter peluncuran baru</p></figcaption></figure>

<figure><img src="../.gitbook/assets/en-mx-runes-ai.png" alt=""><figcaption><p>Pilih khusus Binance AI</p></figcaption></figure>

### 2. Isi parameter peluncuran

<figure><img src="../.gitbook/assets/en-mx-runes-form.png" alt=""><figcaption><p>Isi alamat token, harga satuan, jumlah per bagian, dan alamat penerima</p></figcaption></figure>

<figure><img src="../.gitbook/assets/en-mx-runes-ai.png" alt=""><figcaption><p>Peluncuran biasa atau khusus Binance AI</p></figcaption></figure>

Dengan contoh BNB Chain, isi:

* **Alamat token (harga BNB)**: alamat kontrak ERC-20 yang akan diterbitkan. Setelah diisi, halaman otomatis membaca nama, simbol, dan desimal.
* **Harga satuan**: berapa BNB yang harus dibayar pengguna untuk mint satu bagian.
* **Jumlah per bagian**: berapa token untuk satu bagian. Dihitung sesuai desimal token; misalnya desimal 18, isi `10000` berarti satu bagian 10.000 token.
* **Alamat penerima**: BNB yang dibayar pengguna saat mint langsung masuk ke alamat ini.

### 3. Pengaturan lanjutan (opsional)

Setelah membuka "Lanjutan: atur total mint dan batas per alamat", Anda bisa membatasi:

* **Total mint (bagian)**: total bagian yang bisa di-mint.
* **Batas mint per alamat (bagian)**: maksimal bagian per alamat, untuk mencegah satu alamat menghabiskan semuanya.

<figure><img src="../.gitbook/assets/en-mx-runes-advanced.png" alt=""><figcaption><p>Atur total dan batas per alamat</p></figcaption></figure>

### 4. Periksa biaya dan buat

Di bawah halaman ditampilkan:

* **Biaya layanan deploy**: dihitung sesuai chain saat ini, mengikuti tampilan halaman.
* **Biaya platform**: 2% dari nilai penjualan peluncuran.
* **Jumlah token yang perlu disiapkan**: dihitung dari total dan jumlah per bagian saat ini.

Setelah yakin, klik `Konfirmasi buat`, lalu bayar biaya deploy dan gas di dompet. Setelah deploy berhasil, mint langsung dibuka.

<figure><img src="../.gitbook/assets/en-mx2-runes-submit.png" alt=""><figcaption><p>Periksa biaya deploy lalu kirim dan konfirmasi di dompet</p></figcaption></figure>

## Hasil dan catatan

* Setiap peluncuran punya halaman detailnya sendiri; kirim tautannya langsung ke pengguna untuk berpartisipasi.
* Di [Peluncuran saya](https://www.gtokentool.com/createInscription/list?chainId=56) Anda bisa melihat progres penjualan dan kapan saja `Tutup mint` atau `Buka mint`. Setelah ditutup, mint baru tidak diterima; token yang sudah dikirim tidak terpengaruh.
* Semua proyek muncul di [Daftar peluncuran](https://www.gtokentool.com/fwlist); pengguna bisa mencari berdasarkan alamat token.

<figure><img src="../.gitbook/assets/en-mx-runes-mine.png" alt=""><figcaption><p>Kelola status mint di "Peluncuran saya"</p></figcaption></figure>

<figure><img src="../.gitbook/assets/en-mx-runes-list.png" alt=""><figcaption><p>Daftar peluncuran</p></figcaption></figure>

<figure><img src="../.gitbook/assets/en-mx-runes-detail.png" alt=""><figcaption><p>Halaman detail yang dilihat pengguna</p></figcaption></figure>

## FAQ

### Q: Apakah peluncuran baru, Rune, dan Inscription hal yang sama?

**A:** Di platform ini merujuk pada jenis produk yang sama: harga satuan tetap, transfer sekaligus mint. Halaman menamainya "peluncuran baru"; pengguna lama sering menyebut "Rune" atau "Inscription".

### Q: Apakah uang yang dibayar pengguna melewati platform?

**A:** Tidak. Koin native yang dibayar pengguna saat mint langsung masuk ke alamat penerima yang Anda isi; platform hanya memungut biaya 2% dari nilai penjualan.

### Q: Setelah dibuat, apakah harga satuan, jumlah per bagian, atau total bisa diubah?

**A:** Tidak. Parameter ini tertulis di kontrak; setelah dibuat hanya bisa membuka atau menutup mint. Untuk mengubah parameter, buat peluncuran baru.

### Q: Mengapa trading token harus dimatikan?

**A:** Kontrak peluncuran mengirim token dengan harga satuan tetap. Jika token sudah diperdagangkan di pool, pengguna bisa membeli di pool lalu ikut peluncuran, atau langsung menjual token hasil peluncuran kembali ke pool untuk arbitrase, sehingga harga peluncuran kehilangan makna.

### Q: Apa bedanya peluncuran biasa dan khusus Binance AI?

**A:** Peluncuran biasa bisa diikuti dompet apa pun dengan transfer langsung; khusus Binance AI di tingkat kontrak hanya menerima dompet yang memiliki Binance Agent ID, dan halaman hanya menyediakan perintah untuk disalin ke Binance AI, tanpa tombol mint langsung.

### Q: Apa penyebab umum pembuatan gagal?

**A:** Penyebab umum: koin native dompet tidak cukup untuk biaya deploy, saldo atau otorisasi token kurang, token masih bisa diperdagangkan, atau alamat yang diisi bukan kontrak ERC-20. Halaman mencantumkan alasannya sebelum mengirim.

## Terhubung dengan GTokenTool <a href="#lian-jie-gtokentool" id="lian-jie-gtokentool"></a>

* **Komunitas Telegram**: [klik untuk masuk grup resmi](https://t.me/gtokentool)
* **Twitter (X)**: [ikuti kami untuk kabar terbaru](https://x.com/gtokentool)
* **Dokumentasi resmi**: [buka dokumentasi GitBook](https://docs.gtokentool.com/)
* **Kode open source**: [kunjungi repositori GitHub](https://github.com/Gtokentool/docs/blob/master/SUMMARY.md)
* **Tutorial video**: [berlangganan kanal YouTube](https://www.youtube.com/@GTokenTool)

> Peringatan risiko dan penafian
>
> GTokenTool berhak mengubah, memodifikasi, atau membatalkan pengumuman ini kapan saja dengan alasan apa pun tanpa pemberitahuan sebelumnya.
>
> Informasi di atas hanya untuk referensi. GTokenTool tidak merekomendasikan atau menjamin aset virtual, produk, atau promosi apa pun di platform ini. Harga aset virtual sangat fluktuatif, dan investasi serta perdagangan aset virtual mengandung risiko besar. **Berinvestasilah dengan hati-hati.**
