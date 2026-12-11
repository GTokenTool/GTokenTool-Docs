# ⏰ Membuat pre-sale Solana

## 📌 Ringkasan inti

* **Fungsi**: **alat konfigurasi peluncuran adil/pra-penjualan token** di Solana. Dipakai untuk mengatur aturan penjualan token dan menjalankan distribusi otomatis.
* **Logika parameter utama**:
  * **Harga**: atur "harga per bagian (SOL)" dan "jumlah per bagian (token)".
  * **Total**: atur "total bagian"; pastikan saldo dompet ≥ total bagian × jumlah per bagian.
  * **Batas beli**: atur "batas beli per alamat" bagian, untuk mencegah satu whale menguasai.
  * **Mode**: dikontrol sakelar. **Nyala** = mode spot (bayar langsung diterima); **Mati** = mode pra-penjualan (dibagikan manual/nanti).
* **Prasyarat**: punya alamat token, dompet berisi token cukup untuk distribusi, dan SOL untuk gas.

## Tutorial video

{% embed url="https://youtu.be/yozU3RQlW3I" %}

## Langkah membuat pre-sale

### 1. Hubungkan dompet

Tautan buat pra-penjualan SOL: [https://sol.gtokentool.com/zh-CN/presale](https://sol.gtokentool.com/zh-CN/presale)

Masuk ke halaman buat Rune, klik "`Connect`" di kanan atas untuk menghubungkan dompet, dan pilih node jaringan Main. Demo ini memakai testnet.

<figure><img src="../../.gitbook/assets/Snipaste_2025-08-23_15-04-35.png" alt=""><figcaption><p>Hubungkan dompet dan pilih jaringan</p></figcaption></figure>

### 2. Isi parameter

<figure><img src="../../.gitbook/assets/Snipaste_2025-08-23_15-10-27.png" alt=""><figcaption><p>Isi parameter</p></figcaption></figure>

**Nama:** atur nama tema yang akan dibuat.

**Alamat token:** masukkan alamat token yang akan dijadikan pra-penjualan; token berpajak tidak didukung.

**Harga per bagian (SOL):** atur harga setiap bagian; mendukung kelipatan.

**Jumlah per bagian:** atur berapa token yang didapat per bagian.

**Total bagian:** atur total bagian pra-penjualan; pastikan akun berisi token cukup (total bagian × jumlah per bagian), jika tidak pembuatan akan gagal dan kerugian ditanggung sendiri.

**Batas beli per alamat:** membatasi maksimal berapa bagian yang bisa dibeli setiap alamat.

**Dapat token real-time:** sakelar nyala = Rune, mati = pra-penjualan.

### 3. Klik "OK", buat pra-penjualan

<figure><img src="../../.gitbook/assets/Snipaste_2025-08-23_15-13-17.png" alt=""><figcaption><p>Konfirmasi dompet pertama</p></figcaption></figure>

<figure><img src="../../.gitbook/assets/Snipaste_2025-08-23_15-14-53.png" alt=""><figcaption><p>Konfirmasi dompet kedua</p></figcaption></figure>

Setelah berhasil, muncul pemberitahuan "Berhasil dibuat". Selanjutnya Anda bisa melihat kondisi pra-penjualan di "`Kelola Rune`".

<figure><img src="../../.gitbook/assets/Snipaste_2025-08-23_15-15-08.png" alt=""><figcaption><p>Pemberitahuan berhasil dibuat</p></figcaption></figure>

<figure><img src="../../.gitbook/assets/Snipaste_2025-08-23_15-16-41.png" alt=""><figcaption><p>Daftar Rune</p></figcaption></figure>

<figure><img src="../../.gitbook/assets/Snipaste_2025-08-23_15-17-20.png" alt=""><figcaption><p>Lihat Rune</p></figcaption></figure>

## ❓FAQ

### Q: Di mana melihat Rune yang sudah dibuat?

**A:** Di halaman [Kelola Rune](https://sol.gtokentool.com/zh-CN/presale/managementPresale); pastikan dompet yang terhubung sesuai.

### Q: Apakah nama dan supply Rune bisa diubah setelah dibuat?

**A:** Setelah on-chain, tidak bisa diubah.

### Q: Bagaimana biaya pembuatan Rune?

**A:** Pembuatan memerlukan sekitar 0,5 SOL untuk biaya eksekusi transaksi Solana; setiap bagian yang terjual dipungut 2% dari hasil.

### 🤝 Terhubung dengan GTokenTool <a href="#lian-jie-gtokentool" id="lian-jie-gtokentool"></a>

* **💬 Komunitas Telegram**: [klik untuk masuk grup resmi](https://t.me/gtokentool)
* **🐦 Twitter (X)**: [ikuti kami untuk kabar terbaru](https://x.com/gtokentool)
* **📚 Dokumentasi resmi**: [buka dokumentasi GitBook](https://docs.gtokentool.com/)
* **💻 Kode open source**: [kunjungi repositori GitHub](https://github.com/Gtokentool/docs/blob/master/SUMMARY.md)
* **📺 Tutorial video**: [berlangganan kanal YouTube](https://www.youtube.com/@GTokenTool)

> ⚠️ Peringatan risiko dan penafian
>
> GTokenTool berhak mengubah, memodifikasi, atau membatalkan pengumuman ini kapan saja dengan alasan apa pun tanpa pemberitahuan sebelumnya.
>
> Informasi di atas hanya untuk referensi. GTokenTool tidak merekomendasikan atau menjamin aset virtual, produk, atau promosi apa pun di platform ini. Harga aset virtual sangat fluktuatif, dan investasi serta perdagangan aset virtual mengandung risiko besar. **Berinvestasilah dengan hati-hati.**
