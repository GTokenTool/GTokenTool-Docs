---
hidden: true
---

# 📤 Jual otomatis Solana

## Persiapan

1. Satu komputer atau ponsel
2. Dompet Solana ([Cara memasang dompet Phantom](https://docs.gtokentool.com/solana/auxiliary-tutorial/phantom-wallet-installation))
3. Private key dompet yang akan melakukan transaksi batch
4. Token yang diperlukan untuk transaksi batch
5. Sedikit SOL untuk gas transaksi

## Catatan

1. Bot memakai mode `satu rute`: pool SOL hanya bisa ditransaksikan dengan SOL.
2. Bot mendukung semua jenis pool.
3. Harga proyek yang baru dibuka tidak stabil; sering perlu `menaikkan slippage` agar transaksi berhasil.
4. Sebagian besar penyebab transaksi gagal: saldo kurang (periksa apakah parameter salah), transaksi kedaluwarsa (node lambat), tidak mengikuti alur (misalnya mulai trading tanpa mencari pool), biaya miner rendah (bisa dinaikkan).
5. Private key Anda tidak disimpan di platform; semua operasi dijalankan di frontend. Jika khawatir, gunakan dompet baru.

## Alur jual otomatis Solana

### 1. Hubungkan dompet

Masuk ke halaman jual otomatis Solana: [https://sol.gtokentool.com/zh-CN/market/AutoSell](https://sol.gtokentool.com/zh-CN/market/AutoSell), klik hubungkan dompet di kanan atas dan pilih jaringan Main.

<figure><img src="../../.gitbook/assets/Snipaste_2025-05-15_13-08-22.png" alt=""><figcaption></figcaption></figure>

### 2. Masukkan token yang akan ditransaksikan batch

Cari token dengan memasukkan kontrak token dan pilih token tujuan.

<figure><img src="../../.gitbook/assets/Snipaste_2025-05-15_13-07-00.png" alt=""><figcaption></figcaption></figure>

Lalu pilih koin dasar yang sesuai.

<figure><img src="../../.gitbook/assets/Snipaste_2025-05-15_13-06-19.png" alt=""><figcaption></figcaption></figure>

<figure><img src="../../.gitbook/assets/Snipaste_2025-05-15_11-11-26.png" alt=""><figcaption></figcaption></figure>

### 3. Lihat ID pool

Setelah memilih token, gulir ke log paling bawah untuk melihat ID pool saat ini dan harga saat ini. Klik `Kosongkan log` untuk menghapus info log; jika ingin memastikan ID pool lagi setelah log dihapus, klik tombol `Cari pool`.

<figure><img src="../../.gitbook/assets/Snipaste_2025-05-15_13-04-44.png" alt=""><figcaption></figcaption></figure>

### 4. Atur parameter konfigurasi

**Mode trading:** beli lalu jual; hanya jual tanpa beli.

**Nominal:** ada empat cara.

* Semua: membeli semua token sekaligus, mengabaikan harga dan slippage.
* Acak: membeli token secara acak sesuai rentang nominal.
* Tetap: membeli dengan jumlah SOL tetap.
* Persentase acak: membeli token secara acak sesuai rentang persentase.

**Jumlah jual (%):** persentase nominal yang dijual.

**Perubahan harga (%):** mengatur harga saat menjual. <mark style="color:purple;">Beli lalu jual</mark>: jika perubahan harga 2%, dibeli saat harga 100, maka dijual saat harga 102. <mark style="color:purple;">Hanya jual tanpa beli</mark>: jika perubahan harga 2% dan harga saat ini 100, harga saat menjual adalah 102; semua dompet menjual di 102. <mark style="color:purple;">Jika dalam waktu jual yang ditetapkan harga tersebut tidak tercapai, dijual pada harga saat waktu jual tiba.</mark>

**Waktu jual:** jeda eksekusi penjualan setelah setiap pembelian, dalam detik.

**Interval eksekusi:** jeda eksekusi antar dompet, dalam detik.

**Slippage:** biaya kerugian maksimum yang bisa diterima per transaksi. Untuk token yang baru terbit, slippage sebaiknya lebih tinggi.

**RPC:** node default bersifat publik dan kecepatan transaksi lebih lambat; jika perlu lebih cepat, masukkan node RPC sendiri.

**PUMP tidak bisa mencari pool**: nyalakan opsi ini jika PUMP tidak bisa mencari pool.

**Pilih DEX otomatis**: jika tahu DEX, pilih manual. Jika tidak tahu DEX, nyalakan opsi ini. <mark style="color:purple;">Jika memilih DEX manual tetapi transaksi gagal, beralih ke pilih DEX otomatis dan coba lagi.</mark>

**Gas:** sampai batas tertentu menentukan kecepatan transaksi; semakin besar biaya miner, pada prinsipnya semakin cepat.

* Default: tambahan 500.000 gas, sekitar 0,000175 SOL.
* Cepat: tambahan 1.000.000 gas, sekitar 0,00035 SOL.
* Lainnya: masukkan biaya gas kustom sendiri.

{% hint style="warning" %}
Jika node kami tidak memenuhi kebutuhan thread Anda, beli node khusus.

Jika klik "Berhenti" tetapi thread tidak berhenti, klik beberapa kali lagi. Jika memilih jual semua, proses akan berhenti otomatis.
{% endhint %}

<figure><img src="../../.gitbook/assets/Snipaste_2025-05-15_11-12-07.png" alt=""><figcaption></figcaption></figure>

### 5. Impor dompet batch, atur parameter

Impor dompet batch, cek saldo dompet, klik `Muat ulang dompet` untuk menyegarkan saldo, klik tombol `Hapus` untuk menghapus dompet, klik jual untuk menjual dari satu dompet. Isi `Perubahan harga` dan `Waktu jual`. <mark style="color:purple;">Jika sudah diatur di atas, boleh tidak diatur di sini; semua dompet mengikuti parameter di atas, atau atur parameter setiap dompet secara terpisah.</mark>

<figure><img src="../../.gitbook/assets/Snipaste_2025-05-15_11-12-23.png" alt=""><figcaption></figcaption></figure>

### 6. Mulai transaksi batch

Log transaksi bisa dilihat real-time.

<figure><img src="../../.gitbook/assets/Snipaste_2025-05-15_11-12-37.png" alt=""><figcaption></figcaption></figure>

[_**GTokenTool | Rangkaian alat Solana: buat token, airdrop massal, bot market making, dan lainnya**_](https://sol.gtokentool.com)

**Aman, open source, menghadirkan pengalaman satu atap paling praktis bagi pengguna Solana.**

Komunitas GTokenTool:

Telegram: [**https://t.me/gtokentool**](https://t.me/gtokentool)

Twitter: [**https://x.com/gtokentool**](https://x.com/gtokentool)

Gitbook: [**https://docs.gtokentool.com/**](https://docs.gtokentool.com/)

Github: [**https://github.com/Gtokentool/docs/blob/master/SUMMARY.md**](https://github.com/Gtokentool/docs/blob/master/SUMMARY.md)

YouTube: [**https://www.youtube.com/@GTokenTool**](https://www.youtube.com/@GTokenTool)

<mark style="color:purple;background-color:orange;">**GTokenTool**</mark>_<mark style="color:purple;background-color:orange;">berhak mengubah, memodifikasi, atau membatalkan pengumuman ini kapan saja dengan alasan apa pun tanpa pemberitahuan sebelumnya. Informasi di atas hanya untuk referensi; GTokenTool tidak merekomendasikan atau menjamin aset virtual, produk, atau promosi apa pun di platform ini. Harga aset virtual sangat fluktuatif, dan investasi serta perdagangan aset virtual mengandung risiko besar. Berinvestasilah dengan hati-hati.</mark>_
