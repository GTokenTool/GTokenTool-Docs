---
description: "Kumpulkan aset massal Solana: mengumpulkan SOL atau token dari banyak dompet ke satu alamat penerima."
---

# Solana: kumpulkan aset massal

Alat kumpulkan aset massal GTokenTool dipakai untuk memindahkan SOL atau token SPL dari **banyak dompet** ke **satu alamat penerima**. Setelah mengimpor dompet, pilih cara "kirim semua / jumlah kumpulan / sisakan saldo", lalu jalankan massal untuk mengurangi operasi transfer satu per satu.

Biaya layanan platform **0,0005 SOL / alamat** (dihitung dari alamat yang benar-benar dikumpulkan). Menurut penjelasan halaman, sekitar **8** dompet SOL atau **5** dompet token dapat dikemas per transaksi; jumlah pasti mengikuti petunjuk halaman sebelum dikirim.

## Tutorial video

{% embed url="https://youtu.be/i-dLoyQJiQg" %}

## Persiapan

1. Dompet Solana ([Cara memasang dompet Phantom](https://docs.gtokentool.com/solana/auxiliary-tutorial/phantom-wallet-installation)) untuk menghubungkan halaman dan memeriksa hasil.
2. Private key dompet yang akan dikumpulkan (atau dompet yang sudah disimpan di "Asisten dompet lokal"), dan alamat penerima akhir.
3. Setiap dompet pengirim menyisakan sedikit SOL untuk biaya jaringan; biaya layanan dipungut per alamat kumpulan.
4. Pilih jaringan **Mainnet (Main)**. Tangkapan layar demo mungkin masih menampilkan "Connect"; untuk operasi nyata hubungkan dan pilih mainnet.
5. Sebelum mengimpor private key, disarankan memakai dompet saldo kecil khusus pengumpulan; private key hanya ditandatangani di frontend dan tidak diunggah ke server, tetapi tetap jaga keamanan perangkat dan lingkungan.

## Langkah operasi

### 1. Buka halaman kumpulkan aset massal

Buka halaman: [https://sol.gtokentool.com/zh-CN/batchTool/gather](https://sol.gtokentool.com/zh-CN/batchTool/gather)

Pilih **Solana Mainnet** di kanan atas; klik "Connect" jika perlu.

<figure><img src="../../.gitbook/assets/02-batch-gather-form-top.png" alt="Bagian atas halaman kumpulkan massal"><figcaption><p>Kumpulkan aset massal: pengaturan penerima dan daftar dompet</p></figcaption></figure>

### 2. Isi alamat penerima dan token kumpulan

* **Alamat penerima**: alamat tujuan aset setelah dikumpulkan, pastikan benar.
* **Mint token**: alamat token yang akan dikumpulkan; **kosong berarti kumpulkan SOL**. Mendukung Token-2022 (termasuk token berpajak), ikuti petunjuk halaman.

### 3. Impor dompet

Di daftar dompet klik "Impor dompet". Pilihan:

* **Asisten dompet lokal**: memakai dompet yang sudah disimpan di perangkat
* **Impor manual**: tempel atau unggah private key (satu per baris)

<figure><img src="../../.gitbook/assets/02-batch-gather-import-menu.png" alt="Menu impor dompet"><figcaption><p>Pintu masuk impor dompet</p></figcaption></figure>

Saat impor manual pertama, halaman menampilkan penjelasan keamanan: private key hanya dipakai lokal untuk tanda tangan, tidak disimpan platform; lingkungan Web3 tetap berisiko, disarankan dompet kecil khusus dan memastikan situs resmi.

<figure><img src="../../.gitbook/assets/02-batch-gather-import-security-warning.png" alt="Peringatan keamanan impor"><figcaption><p>Peringatan keamanan sebelum impor</p></figcaption></figure>

Di popup impor, tempel private key atau unggah file; Anda bisa memilih menyimpan juga ke asisten dompet lokal, lalu konfirmasi impor.

<figure><img src="../../.gitbook/assets/02-batch-gather-import-modal.png" alt="Popup impor dompet manual"><figcaption><p>Impor dompet manual</p></figcaption></figure>

Setelah impor, daftar menampilkan alamat, saldo SOL, dll. Gunakan "Refresh" untuk memperbarui saldo dan hapus dompet yang tidak diperlukan.

### 4. Pilih cara pengumpulan

Di "Pilih cara pengumpulan", pilih salah satu (jangan mengatur yang saling bertentangan):

* **Kirim semua / kumpulkan semua**: mengirim seluruh saldo tersedia token (atau SOL)
* **Jumlah kumpulan**: setiap dompet mengirim jumlah tetap
* **Sisakan saldo**: setiap dompet menyisakan jumlah tertentu, sisanya dikirim

<figure><img src="../../.gitbook/assets/02-batch-gather-mode-send-all.png" alt="Cara kumpulan kirim semua"><figcaption><p>Cara kumpulan: kirim semua</p></figcaption></figure>

<figure><img src="../../.gitbook/assets/02-batch-gather-mode-fixed-amount.png" alt="Cara kumpulan jumlah tetap atau sisakan saldo"><figcaption><p>Cara kumpulan: jumlah kumpulan / sisakan saldo (biaya 0,0005 SOL / alamat)</p></figcaption></figure>

### 5. Centang dompet dan jalankan pengumpulan

Centang dompet yang ikut, klik "Kumpulkan". Sistem meminta konfirmasi alamat penerima sekali lagi — **on-chain tidak dapat dibatalkan, periksa dengan teliti**. Setelah konfirmasi, tunggu eksekusi; gunakan refresh untuk melihat apakah saldo sudah masuk ke alamat penerima.

{% hint style="warning" %}
Pastikan alamat penerima benar sebelum eksekusi. Private key hanya dipakai di frontend untuk tanda tangan; jika khawatir keamanan, gunakan dompet baru dan uji nominal kecil sebelum operasi massal.
{% endhint %}

## Hasil dan catatan

* Pengumpulan berhasil jika saldo di daftar turun, saldo alamat penerima naik, dan transaksi terkait bisa dicari di Solscan.
* Biaya **0,0005 SOL / alamat**; skala pengemasan sekitar 8 dompet SOL atau 5 dompet token per transaksi, mengikuti halaman.
* Jika SOL dompet pengirim tidak cukup untuk biaya jaringan, alamat tersebut bisa gagal; tambahkan SOL lalu ulangi item yang gagal.

## FAQ

### Q: Mengapa sebagian alamat gagal dikumpulkan?

**A:** Penyebab umum: SOL dompet tidak cukup untuk biaya jaringan, atau jaringan sedang padat. Tambahkan sedikit SOL ke alamat gagal, refresh, lalu coba lagi.

### Q: Apakah private key disimpan platform?

**A:** Tidak. Tanda tangan dilakukan di frontend; platform tidak menyimpan private key. Tetap disarankan dompet kecil khusus dan memastikan URL resmi.

### Q: Apakah Token-2022 bisa dikumpulkan?

**A:** Bisa; halaman mendukung Token-2022 (termasuk token berpajak); penjelasan kompatibilitas spesifik mengikuti petunjuk di samping formulir.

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
