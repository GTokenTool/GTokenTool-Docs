---
description: Langkah lengkap bot volume Pump.fun
hidden: true
---

# Bot volume Pump.fun

Bot volume Pump.fun adalah sistem bot yang mendukung trading otomatis dan batch di pasar internal pump.fun, bisa membeli dan menjual sesuai harga target yang ditetapkan. Kelola banyak akun, eksekusi transaksi batch secara efisien, kurangi biaya dan waktu transaksi, serta optimalkan penggunaan dana.

## Demo video

{% embed url="https://youtu.be/wwexq1wDYP0" %}

Dengan alat transaksi batch bot volume Pump.fun, kelola banyak akun dengan mudah, eksekusi transaksi batch secara efisien, kurangi biaya dan waktu, serta optimalkan penggunaan dana.

## Persiapan

1. Satu komputer atau ponsel
2. Dompet Solana ([Cara memasang dompet Phantom](https://docs.gtokentool.com/solana/auxiliary-tutorial/phantom-wallet-installation))
3. Private key dompet yang akan melakukan transaksi batch
4. Token yang diperlukan untuk transaksi batch
5. Sedikit SOL untuk gas transaksi

## Catatan

1. Bot memakai mode `satu rute`: pool SOL hanya bisa ditransaksikan dengan SOL.
2. Bot saat ini mendukung pool pump.
3. Harga proyek yang baru dibuka tidak stabil; sering perlu `menaikkan slippage` agar transaksi berhasil.
4. Sebagian besar penyebab transaksi gagal: saldo kurang (periksa apakah parameter salah), transaksi kedaluwarsa (node lambat), tidak mengikuti alur (misalnya mulai trading tanpa mencari pool), biaya miner rendah (bisa dinaikkan).
5. Private key Anda tidak disimpan di platform; semua operasi dijalankan di frontend. Jika khawatir, gunakan dompet baru.

## Tutorial bot volume Pump.fun

### 1. Hubungkan dompet

Masuk ke halaman bot volume Pump.fun: [https://sol.gtokentool.com/zh-CN/market/pumpMarket](https://sol.gtokentool.com/zh-CN/market/pumpMarket), klik hubungkan dompet di kanan atas dan pilih jaringan Main.

<figure><img src="../../.gitbook/assets/Snipaste_2025-08-11_11-33-41.png" alt=""><figcaption></figcaption></figure>

### 2. Masukkan token yang akan ditransaksikan batch

Cari token dengan memasukkan kontrak token, lalu pilih token tujuan.

<figure><img src="../../.gitbook/assets/Snipaste_2025-08-11_11-36-33.png" alt=""><figcaption></figcaption></figure>

<figure><img src="../../.gitbook/assets/Snipaste_2025-08-11_11-37-03.png" alt=""><figcaption></figcaption></figure>

<figure><img src="../../.gitbook/assets/Snipaste_2025-08-11_11-37-13.png" alt=""><figcaption></figcaption></figure>

### 3. Lihat harga token pool saat ini

Setelah memilih token, gulir ke log paling bawah untuk melihat harga token pool saat ini. Klik `Kosongkan log` untuk menghapus info log; jika ingin memastikan harga pool lagi setelah log dihapus, klik tombol `Cari pool`.

<figure><img src="../../.gitbook/assets/Snipaste_2025-08-11_11-38-28.png" alt=""><figcaption></figcaption></figure>

### 4. Impor dompet batch

Impor dompet batch, cek saldo dompet, klik `Muat ulang dompet` untuk menyegarkan saldo. Klik `Hapus semua` untuk menghapus semua dompet. Setelah mencentang dompet, klik `Jual semua` untuk menjual semua token tujuan di dompet terpilih. Klik tombol `Hapus` untuk menghapus dompet satu per satu. Klik `Jual` untuk menjual semua token tujuan di dompet terkait. Klik ikon muat ulang di samping token tujuan untuk menyegarkan saldo token di dompet.

<figure><img src="../../.gitbook/assets/Snipaste_2025-08-11_11-39-42.png" alt=""><figcaption></figcaption></figure>

### 5. Atur parameter konfigurasi

**Mode trading:** pump → beli token; dump → jual token; volume trading → beli dan jual acak.

**Harga target:** pada mode pump, <mark style="color:purple;">harga target harus lebih tinggi dari harga token saat ini</mark>. Pada mode dump, <mark style="color:purple;">harga target harus lebih rendah dari harga token saat ini</mark>.

**Nominal:** pada mode pump, nominal di sini adalah jumlah SOL yang Anda belanjakan. Pada mode dump, nominal adalah jumlah token yang akan dijual.

* **Semua:** menjual semua token sekaligus, mengabaikan harga dan slippage.
* **Acak:** membeli/menjual token secara acak sesuai rentang nominal.
* **Tetap:** membeli dengan jumlah SOL tetap, atau menjual dengan jumlah token tetap.

**Probabilitas beli (%):** pada mode volume, probabilitas menjalankan pembelian token.

**Probabilitas jual (%):** pada mode volume, probabilitas menjalankan penjualan token.

**Nominal beli:** rentang nominal pembelian token.

**Persentase nominal jual (%):** persentase token yang dijual.

**Ambang minimum token jual:** jika token tujuan tersisa sebanyak ini, sistem tidak menjual dan hanya membeli.

**Interval eksekusi:** jeda antar pembelian atau penjualan, dalam detik.

**Slippage:** biaya kerugian maksimum yang bisa diterima per transaksi. Untuk token yang baru terbit, slippage sebaiknya lebih tinggi.

**Gas:** sampai batas tertentu menentukan kecepatan transaksi; semakin besar biaya miner, pada prinsipnya semakin cepat.

* Default: tambahan 500.000 gas, sekitar 0,000175 SOL.
* Cepat: tambahan 1.000.000 gas, sekitar 0,00035 SOL.
* Lainnya: masukkan biaya gas kustom sendiri.

**Jumlah putaran:** mengatur jumlah transaksi. <mark style="color:purple;">Jika diatur, trading berhenti otomatis setelah jumlah tercapai, tanpa berhenti manual.</mark> Semua dompet menjalankan sekali dihitung satu putaran.

**Multi-thread:** setelah dinyalakan, dompet saling bersaing; kegagalan transaksi dompet baru adalah hal normal, setelah satu putaran akan membaik.

{% hint style="warning" %}
Jika node kami tidak memenuhi kebutuhan thread Anda, beli node privat.

Jika klik berhenti thread tidak berhenti, klik berhenti beberapa kali; memilih semua dump akan berhenti otomatis.
{% endhint %}

**Tampilan parameter mode pump:**

<figure><img src="../../.gitbook/assets/Snipaste_2025-08-11_11-41-57.png" alt=""><figcaption></figcaption></figure>

**Tampilan parameter mode dump:**

<figure><img src="../../.gitbook/assets/Snipaste_2025-08-11_11-49-31.png" alt=""><figcaption></figcaption></figure>

**Tampilan parameter mode volume trading:**

<figure><img src="../../.gitbook/assets/Snipaste_2025-08-11_11-51-18.png" alt=""><figcaption></figcaption></figure>

### 6. Mulai transaksi batch

Setelah mencentang dompet, klik `Mulai` untuk memulai trading. Log transaksi bisa dilihat real-time. Setelah selesai, klik `Lihat hash` di log, salin hash ke [block explorer](https://solscan.io/) untuk melihat catatan transaksi, atau klik ikon muat ulang di samping token tujuan untuk melihat apakah transaksi berhasil.

**Contoh mode pump:**

<figure><img src="../../.gitbook/assets/Snipaste_2025-08-11_11-47-29.png" alt=""><figcaption></figcaption></figure>

<figure><img src="../../.gitbook/assets/Snipaste_2025-08-11_11-17-53.png" alt=""><figcaption></figcaption></figure>

{% hint style="warning" %}
**Catatan**: bot ini terutama memperdagangkan token pasar internal PUMP. Jika sudah terbit ke Raydium, gunakan bot lain dan pilih Raydium AMM.
{% endhint %}

## FAQ

### Q: Mengapa pool saya tidak ditemukan?

**A:** Bot saat ini tidak mendukung token Token2022; token jenis tersebut mungkin tidak bisa menemukan pool.

### Q: Saat mengimpor banyak alamat untuk volume anti-MEV, jumlahnya per alamat atau total?

**A:** Jumlahnya adalah total semua alamat. Setiap alamat membeli + menjual satu transaksi dihitung sekali. Semua dompet bergiliran melakukan volume hingga total mencapai nilai yang diatur.

### Q: Apakah bot ini bisa dipakai untuk mengejar token baru ("chong tugou")?

**A:** Bot kapitalisasi pasar ditujukan untuk proyek mengendalikan pasar, bukan untuk mengejar token baru saat pembukaan. Meskipun bisa dipakai trading, bot ini tidak membeli dan menjual secepat PEPE BOT di pasaran; fitur itu belum tersedia.

### Q: Berapa maksimal dompet yang bisa diimpor?

**A:** Untuk stabilitas dan kelancaran, sebaiknya jumlah dompet yang diimpor sekaligus di bawah 100.

### Q: Apakah platform bisa mendapatkan private key Anda?

**A:** Tidak mungkin. Private key Anda tidak disimpan di platform; semua operasi dijalankan di frontend. Jika khawatir, gunakan dompet baru.

[_**GTokenTool | Rangkaian alat Solana: buat token, airdrop massal, bot market making, dan lainnya**_](https://sol.gtokentool.com)

**Aman, open source, menghadirkan pengalaman satu atap paling praktis bagi pengguna Solana.**

Komunitas GTokenTool:

Telegram：[**https://t.me/gtokentool**](https://t.me/gtokentool)

Twitter: [**https://x.com/gtokentool**](https://x.com/gtokentool)

Gitbook：[**https://docs.gtokentool.com/**](https://docs.gtokentool.com/)

Github：[**https://github.com/Gtokentool/docs/blob/master/SUMMARY.md**](https://github.com/Gtokentool/docs/blob/master/SUMMARY.md)

YouTube：[**https://www.youtube.com/@GTokenTool**](https://www.youtube.com/@GTokenTool)

<mark style="color:purple;background-color:orange;">**GTokenTool**</mark>_<mark style="color:purple;background-color:orange;">berhak mengubah, memodifikasi, atau membatalkan pengumuman ini kapan saja dengan alasan apa pun tanpa pemberitahuan sebelumnya. Informasi di atas hanya untuk referensi; GTokenTool tidak merekomendasikan atau menjamin aset virtual, produk, atau promosi apa pun di platform ini. Harga aset virtual sangat fluktuatif, dan investasi serta perdagangan aset virtual mengandung risiko besar. Berinvestasilah dengan hati-hati.</mark>_
