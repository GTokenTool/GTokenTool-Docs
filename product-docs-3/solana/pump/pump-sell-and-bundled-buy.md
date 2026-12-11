---
description: Menjual dengan satu dompet dan membeli dengan beberapa dompet dalam Jito Bundle yang sama.
---

# Pump: jual dan bundling buy

"Jual dan beli ulang" memakai satu dompet untuk menjual token dan beberapa dompet lain untuk membeli dalam Jito Bundle yang sama; penjualan dan pembelian selesai di blok yang sama. Setiap dompet pembeli memakai dana dan jumlahnya sendiri. Biaya halaman **0,005 SOL**; penjelasan biaya formulir: biaya layanan **0,005 SOL per dompet pembeli yang dicentang** (anggota 0,001 SOL), dibayar sekaligus oleh **dompet penjual**; tip bribe dipungut sekali per putaran, juga dibayar dompet penjual. Formulir kosong tidak memiliki dropdown DEX.

## Persiapan

1. Komputer atau ponsel dengan dompet Solana terpasang ([Cara memasang dompet Phantom](../auxiliary-tutorial/phantom-wallet-installation.md)).
2. Alamat kontrak token; satu dompet penjual yang memegang token; satu atau beberapa dompet pembeli yang punya SOL.
3. Dompet penjual menyisakan: total biaya layanan, tip bribe putaran ini, dan biaya jaringan.
4. **Biaya**: bawah halaman "Biaya 0,005 SOL". Teks formulir: biaya layanan dipungut per dompet pembeli yang dicentang, 0,005 SOL masing-masing (anggota 0,001 SOL), total dibayar sekaligus dompet penjual; tip bribe dipungut sekali per putaran, dibayar dompet penjual, tidak bergantung jumlah dompet pembeli yang dicentang; biaya jaringan dipotong per transaksi. Panduan juga menulis: biaya layanan 0,005 SOL × jumlah alamat pembeli (VIP 0,001), dibayar lunas sekali oleh dompet penjual. Tingkat tip bribe **0,0001 / 0,0003 / 0,0008** SOL.

## Langkah operasi

### 1. Buka halaman jual dan beli ulang

Buka: [https://sol.gtokentool.com/zh-CN/pump/pumpSellAndBuy](https://sol.gtokentool.com/zh-CN/pump/pumpSellAndBuy)

Judul halaman "Jual dan beli ulang". Sebelum terhubung operasi utama **Connect**. Formulir kosong tidak memiliki pemilih DEX.

<figure><img src="https://content.gitbook.com/content/aUD1j15UCzdjC6ftyzSr/blobs/KQQZRWeUWTVAEiPiqi10/pump-sellbuy-01-full.png" alt="Halaman jual dan beli ulang sebelum terhubung"><figcaption><p>Seluruh halaman sebelum terhubung: alamat token, dompet penjual, dompet pembeli, dan tip akselerasi; operasi utama Connect</p></figcaption></figure>

### 2. Masukkan alamat token

Di "01 Alamat token" isi sesuai "Pilih atau masukkan alamat token".

<figure><img src="https://content.gitbook.com/content/aUD1j15UCzdjC6ftyzSr/blobs/SJGMG3AHJVlJa5PQI5ey/pump-sellbuy-02-token.png" alt="Input alamat token kosong"><figcaption><p>Isi alamat token yang akan dijual dan dibeli ulang</p></figcaption></figure>

### 3. Opsional: beli ke alamat tertentu

Jika perlu, buka atau isi "Beli token ke alamat tertentu (opsional)". Jika kosong, pembelian mengikuti logika default halaman ke masing-masing dompet pembeli.

<figure><img src="https://content.gitbook.com/content/aUD1j15UCzdjC6ftyzSr/blobs/mzGYbIeOUukin014wlXk/pump-sellbuy-03-recv.png" alt="Beli ke alamat tertentu opsional"><figcaption><p>"Beli token ke alamat tertentu (opsional)"</p></figcaption></figure>

### 4. Konfigurasi dompet penjual

Di "Pengaturan dompet penjual" isi "Private key" dompet penjual dan "Jumlah jual / TOKEN" (bisa MAX). Saat kosong, alamat dan saldo dompet tampil kosong.

{% hint style="warning" %}
Isi private key hanya di halaman resmi. Dompet penjual juga membayar biaya layanan putaran ini dan tip bribe; sisakan SOL cukup.
{% endhint %}

<figure><img src="https://content.gitbook.com/content/aUD1j15UCzdjC6ftyzSr/blobs/aruElbJKthW7q9DsqqQe/pump-sellbuy-04-sell-wallet-empty.png" alt="Formulir dompet penjual kosong"><figcaption><p>Private key dan jumlah jual dompet penjual; saldo kosong jika belum diisi</p></figcaption></figure>

### 5. Impor dompet pembeli

Di "02 Pengaturan dompet pembeli" klik "Impor dompet". Bisa juga memakai "Muat ulang dompet", "Hapus semua", "Transfer", "Kumpulkan". Status kosong: belum ada dompet diimpor, klik "Impor dompet" untuk menambah. Tabel memuat kolom centang, alamat, saldo SOL, jumlah beli, dll.

<figure><img src="https://content.gitbook.com/content/aUD1j15UCzdjC6ftyzSr/blobs/xrJTcqPam4YaE6p0RnfR/pump-sellbuy-05-buy-wallets-empty.png" alt="Daftar dompet pembeli kosong"><figcaption><p>Jika daftar dompet pembeli kosong, klik "Impor dompet" dan isi jumlah beli</p></figcaption></figure>

### 6. Periksa biaya dan tip akselerasi

Penjelasan biaya formulir (asli):

* Biaya layanan: dipungut per dompet pembeli yang dicentang, 0,005 SOL masing-masing (anggota 0,001 SOL), total dibayar sekaligus dompet penjual.
* Tip bribe: dipungut sekali per putaran, dibayar dompet penjual, tidak bergantung jumlah dompet pembeli yang dicentang.
* Biaya jaringan: dipotong per transaksi, dari dompet yang mengirim transaksi tersebut.

Di "03 Tip akselerasi" pilih tingkat atau kustom. Sebelum terhubung operasi utama **Connect**; biaya bawah **0,005 SOL**.

<figure><img src="https://content.gitbook.com/content/aUD1j15UCzdjC6ftyzSr/blobs/tBU9A72QOpY4xXF6J7W3/pump-sellbuy-06-tip-fee.png" alt="Penjelasan biaya dan tip akselerasi"><figcaption><p>Periksa penjelasan biaya layanan dan tip, pilih tip akselerasi; sebelum terhubung Connect, biaya 0,005 SOL</p></figcaption></figure>

## Hasil dan catatan

* Penjualan dan pembelian dikirim dalam Jito Bundle yang sama; berhasil atau gagal seluruh paket.
* Biaya layanan dihitung dari **dompet pembeli yang dicentang**, dibayar dompet penjual; pastikan SOL dompet penjual cukup.
* Formulir kosong tidak memiliki dropdown DEX.
* Tutorial ini tidak menampilkan hasil yang sudah ditandatangani atau dikirim.

## FAQ

### Q: Biaya layanan dihitung untuk siapa dan dibayar siapa?

**A:** Per dompet pembeli yang dicentang 0,005 SOL (anggota 0,001), dibayar sekaligus dompet penjual; tip bribe per putaran, juga dibayar dompet penjual. Panduan menulis "0,005 SOL × jumlah alamat pembeli (VIP 0,001), dibayar lunas dompet penjual".

### Q: Apakah formulir kosong punya dropdown DEX?

**A:** Tidak.

### Q: Apakah "Beli token ke alamat tertentu" wajib?

**A:** Tidak; ditandai opsional.

## Terhubung dengan GTokenTool <a href="#lian-jie-gtokentool" id="lian-jie-gtokentool"></a>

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
