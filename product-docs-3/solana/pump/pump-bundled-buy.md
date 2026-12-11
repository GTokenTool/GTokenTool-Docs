---
description: Membeli token pump.fun dari beberapa dompet impor dalam satu Jito Bundle.
---

# Pump: beli sekali klik

"Beli massal dompet impor" mendukung beberapa dompet membeli bersama lewat rute dalam satu Jito Bundle. Pengantar halaman menyatakan: pasar internal Pump dan PumpSwap maksimal sekitar **10** dompet, Raydium sekitar **15**; biaya layanan **0,005 SOL/dompet** (anggota 0,001 SOL), bersama tip Jito dibayar oleh **dompet impor pertama**; slippage tetap 100%.

## Tutorial video

{% embed url="https://youtu.be/XoTYUGJOiRI" %}

## Persiapan

1. Dompet Solana ([Cara memasang dompet Phantom](../auxiliary-tutorial/phantom-wallet-installation.md)), jaringan **Solana Mainnet**.
2. Alamat token yang akan dibeli, dan dompet impor untuk pembelian.
3. Setiap dompet menyisakan sesuai panduan halaman: nominal beli baris × 1,01, ditambah sekitar 0,007 SOL gas; dompet impor pertama juga harus menutup total biaya layanan dan tip Jito.
4. **Biaya (mengikuti tampilan halaman)**: biaya **0,005 SOL**; tingkat tip bribe default **0,0001** / cepat **0,0003** / sangat cepat **0,0008** SOL.

## Langkah operasi

### 1. Buka halaman beli massal dompet impor

Buka: [https://sol.gtokentool.com/zh-CN/pump/pumpBuy](https://sol.gtokentool.com/zh-CN/pump/pumpBuy)

Judul halaman "Beli massal dompet impor". Klik **Connect** untuk menghubungkan dompet.

<figure><img src="../../.gitbook/assets/en-solpump-pump-buy-01-full.png" alt="Halaman beli massal dompet impor sebelum terhubung"><figcaption><p>Seluruh halaman sebelum terhubung: token beli, daftar dompet, dan tip akselerasi</p></figcaption></figure>

### 2. Isi token beli

Di "01 Token beli", isi atau pilih token sesuai "Pilih atau masukkan alamat token".

<figure><img src="../../.gitbook/assets/en-solpump-pump-buy-02-token.png" alt="Input token beli kosong"><figcaption><p>Pilih atau masukkan alamat token yang akan dibeli</p></figcaption></figure>

### 3. (Opsional) beli ke alamat tertentu

"Beli token ke alamat tertentu (opsional)" — penjelasan placeholder: token yang dibeli dikirim ke alamat tertentu; jika kosong, dibeli ke akun terkait. Bisa memakai tombol "Dompet saat ini" (sesuai petunjuk halaman).

<figure><img src="../../.gitbook/assets/en-solpump-pump-buy-03-recv-optional.png" alt="Beli ke alamat tertentu opsional"><figcaption><p>Kolom alamat penerima opsional; jika kosong, dibeli ke akun impor terkait</p></figcaption></figure>

### 4. Impor dompet dan isi jumlah beli

Di "02 Daftar dompet" klik "Impor dompet". Status kosong: belum ada dompet diimpor, klik "Impor dompet" untuk menambah. Kolom tabel: #, alamat, saldo SOL, jumlah beli, operasi. Area total menampilkan jumlah alamat, saldo SOL, dan total jumlah beli.

{% hint style="warning" %}
Private key hanya dipakai lokal untuk tanda tangan. Jangan kirim ke orang lain. Setelah impor, gunakan "Muat ulang dompet" untuk memeriksa saldo, lalu isi jumlah beli setiap baris.
{% endhint %}

<figure><img src="../../.gitbook/assets/en-solpump-pump-buy-04-wallets-empty.png" alt="Status kosong daftar dompet beli massal"><figcaption><p>Isi jumlah beli setiap baris setelah impor dompet; daftar kosong jika belum diimpor</p></figcaption></figure>

### 5. Atur tip bribe dan kirim

Di "03 Tip akselerasi" pilih default / cepat / sangat cepat atau tip kustom. Sebelum terhubung tombol **Connect**; setelah terhubung dan memeriksa total jumlah beli, kirim sesuai tombol halaman dan konfirmasi di dompet. Jika bundle tidak on-chain, menurut panduan biaya layanan dan tip tidak terjadi (tutorial ini tidak menampilkan tangkapan hash berhasil).

<figure><img src="../../.gitbook/assets/en-solpump-pump-buy-05-tip-fee.png" alt="Tip akselerasi dan biaya 0,005 SOL"><figcaption><p>Pilih tingkat tip bribe; biaya tampil 0,005 SOL</p></figcaption></figure>

## Hasil dan catatan

* Semua order beli dikirim sebagai satu Jito Bundle: semua atau tidak sama sekali.
* Dompet impor pertama harus menutup biaya layanan × jumlah dompet, tip Jito, dan sewa akun token yang mungkin timbul saat mengisi alamat penerima.
* Nominal beli setiap dompet bisa berbeda; biasanya tidak bisa dikirim jika ada baris kosong.
* Halaman otomatis menentukan apakah token masih di kurva bonding atau sudah di PumpSwap; token yang sedang bermigrasi mungkin tidak bisa dibeli.

## FAQ

### Q: Berapa SOL yang perlu disiapkan setiap dompet?

**A:** Panduan halaman menulis: minimal nominal baris × 1,01 ditambah 0,007 SOL gas. Dompet impor pertama juga membayar biaya layanan dan tip Jito.

### Q: Apakah nominal beli semua dompet harus sama?

**A:** Tidak. Setiap alamat impor punya kolom jumlah beli sendiri.

### Q: Berapa maksimal dompet?

**A:** Pengantar dan panduan menulis: pasar internal Pump dan PumpSwap 10; Raydium 15. Ikuti penjelasan halaman saat ini.

### Q: Apakah biaya layanan dan tip tetap dipotong jika bundle gagal?

**A:** Menurut penjelasan halaman, biaya layanan dan tip ada di transaksi yang dikemas; jika bundle tidak on-chain, tidak dipotong. Hanya transaksi yang benar-benar on-chain yang membayar biaya jaringan masing-masing.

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
