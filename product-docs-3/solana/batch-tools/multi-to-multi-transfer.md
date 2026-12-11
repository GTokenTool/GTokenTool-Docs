---
description: "Transfer banyak ke banyak Solana: beberapa dompet pengirim berpasangan per baris dengan beberapa alamat penerima."
---

# Solana: transfer banyak ke banyak

Transfer banyak ke banyak GTokenTool dipakai untuk transfer terarah massal **beberapa dompet pengirim → beberapa alamat penerima**: private key pengirim baris ke-N untuk alamat penerima baris ke-N. Setiap pasangan ditandatangani dan dibayar oleh dompet pengirimnya sendiri, cocok untuk distribusi dana antar-banyak akun. Bisa dipakai bersama [transfer massal](transfer-token.md) (satu ke banyak), lalu [kumpulkan aset massal](batch-collection.md) sesuai kebutuhan.

Biaya layanan platform **0,001 SOL / pasangan**, dibayar oleh **dompet pengirim pasangan tersebut** (ditambah biaya jaringan).

## Tutorial video

{% embed url="https://youtu.be/vBxTNOHb1wE" %}

## Persiapan

1. Dompet Solana ([Cara memasang dompet Phantom](https://docs.gtokentool.com/solana/auxiliary-tutorial/phantom-wallet-installation)) untuk menghubungkan halaman (jika diperlukan).
2. **Private key setiap dompet pengirim**, dan **alamat penerima** yang berpasangan satu per satu (urutan baris harus sesuai: private key baris ke-N → alamat penerima baris ke-N).
3. Setiap dompet pengirim menyisakan SOL cukup untuk biaya layanan **0,001 SOL**, biaya jaringan, dan aset yang akan dikirim.
4. Pilih jaringan **Mainnet (Main)**. Tangkapan layar demo mungkin menampilkan "Connect" tanpa terhubung; untuk operasi nyata pilih mainnet.
5. Private key impor hanya ditandatangani di frontend dan tidak diunggah; tetap disarankan memakai dompet kecil khusus dan memastikan URL resmi.

## Langkah operasi

Halaman dibagi tiga langkah: **Persiapan → Konfirmasi → Kirim**. Langkah 1 menyertakan tangkapan layar platform baru; antarmuka langkah 2 dan 3 tidak memiliki tangkapan baru, penjelasan disusun dari teks halaman saat ini; saat operasi ikuti formulir online.

### 1. Buka halaman dan selesaikan "Persiapan"

Buka halaman: [https://sol.gtokentool.com/zh-CN/batchTool/batchTransfer/ManyToManyTransfer](https://sol.gtokentool.com/zh-CN/batchTool/batchTransfer/ManyToManyTransfer)

Pilih **Solana Mainnet** di kanan atas. Di "Persiapan" isi:

* **Alamat token**: Mint token yang akan dikirim; **kosong berarti kirim SOL**
* **Alamat pengirim (private key)**: satu private key per baris; bisa unggah file atau kosongkan lalu isi ulang
* **Alamat penerima**: satu alamat publik per baris, berpasangan per baris dengan private key di kiri

Setelah memastikan jumlah baris sama dan alamat benar, klik "Berikutnya". Di bawah halaman tampil biaya sekitar **0,001 SOL** (per pasangan).

<figure><img src="../../.gitbook/assets/en-solliq-m2m-prepare.png" alt="Langkah persiapan transfer banyak ke banyak"><figcaption><p>Transfer banyak ke banyak · langkah 1 persiapan</p></figcaption></figure>

### 2. "Konfirmasi": atur jumlah dan interval

Setelah masuk "Konfirmasi", halaman merangkum info token, jumlah pasangan alamat, dan estimasi biaya. Atur di sini:

**Jumlah transfer (pilih salah satu):**

* **Nominal tetap**: setiap pasangan mengirim jumlah sama
* **Seluruh saldo**: mengirim seluruh saldo tersedia token (atau SOL)
* **Sisakan nominal tetap**: menyisakan jumlah tertentu, sisanya dikirim
* **Rentang acak**: acak antara minimum / maksimum
* **Nominal kustom**: menentukan jumlah untuk setiap pasangan

**Interval waktu (opsional):**

* **Tanpa interval**: kirim paralel sebisa mungkin
* **Interval tetap / acak**: kirim **berurutan** sesuai interval, mengurangi permintaan padat dalam waktu singkat

Refresh saldo, pastikan aset setiap dompet pengirim cukup, lalu klik tombol kirim untuk masuk langkah berikutnya.

{% hint style="warning" %}
Transfer on-chain tidak dapat dibatalkan. Alamat penerima yang salah membuat aset tidak bisa dipulihkan; periksa baris demi baris sebelum mengirim.
{% endhint %}

### 3. "Kirim" dan lihat hasil

Eksekusi transaksi di langkah "Kirim". Semakin banyak pasangan alamat, semakin lama; jangan refresh halaman saat berjalan. Setelah selesai, lihat status dan hash setiap transaksi, lalu salin ke [Solscan](https://solscan.io) untuk memeriksa.

{% hint style="info" %}
Private key hanya dipakai lokal untuk tanda tangan; platform tidak mengumpulkan atau mengunggahnya. Pihak resmi tidak akan meminta private key Anda. Disarankan memakai dompet kecil khusus; perhatikan keamanan lingkungan saat menyalin private key.
{% endhint %}

## Hasil dan catatan

* Pasangan sudah on-chain jika status berhasil dan hash bisa dicari di block explorer.
* Biaya **0,001 SOL / pasangan**, dibayar dompet pengirim terkait; jika SOL dompet pengirim kurang, pasangan tersebut bisa gagal.
* Tanpa interval berarti paralel; dengan interval berarti berurutan. Teks kontrol spesifik mengikuti halaman (langkah 2 dan 3 tidak dilampirkan tangkapan baru).

## FAQ

### Q: Bagaimana private key dan alamat penerima dipasangkan?

**A:** Berdasarkan baris: private key baris ke-N mengirim ke alamat penerima baris ke-N. Jumlah baris kedua sisi harus sama.

### Q: Apakah nominal setiap pasangan bisa berbeda?

**A:** Bisa. Pilih "Nominal kustom", atau gunakan "Rentang acak" untuk menghasilkan jumlah berbeda.

### Q: Apakah private key aman?

**A:** Private key hanya ditandatangani di frontend dan tidak disimpan ke server. Tetap disarankan dompet kecil khusus dan memastikan situs resmi.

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
