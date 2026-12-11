---
description: Membuat beberapa dompet EVM baru (alamat + private key) sekaligus di browser lokal, bisa disalin atau diunduh sebagai CSV.
---

# Membuat dompet massal

Membuat dompet massal memberi Anda sekumpulan alamat baru sekaligus, masing-masing dengan private key + alamat independen; bisa disalin semua atau diunduh sebagai tabel untuk dipakai nanti. Seluruh proses berjalan di browser Anda: tanpa menghubungkan dompet, tanpa transaksi on-chain, dan gratis. Sebaliknya, private key hanya dibuat di perangkat ini, tidak ada opsi enkripsi di halaman, jadi segera ekspor dan simpan setelah dibuat.

## Persiapan

1. Halaman alat dompet: [https://www.gtokentool.com/wallet/generate?chainId=56](https://www.gtokentool.com/wallet/generate?chainId=56).
2. Tentukan jumlah yang akan dibuat: hanya bilangan bulat di atas 1; halaman tidak membatasi. Terlalu banyak sekaligus membuat tabel sangat panjang, jadi disarankan membuat per batch.
3. Siapkan tempat penyimpanan offline: folder lokal atau password manager. Jangan kirim private key lewat aplikasi chat.
4. Ini adalah hot wallet baru; hanya simpan dana yang sedang dipakai. Pembuatan gratis; mengirim koin ke alamat tersebut baru memerlukan gas.

## Langkah operasi

### 1. Isi jumlah pembuatan

Buka halaman, di kartu "Buat dompet massal" isi "Jumlah pembuatan". Kotak input hanya menerima bilangan bulat, minimal 1; kosong atau 0 akan ditandai merah dan tombol "Buat" diblokir.

<figure><img src="../../.gitbook/assets/en-ft-walletgen-form.png" alt=""><figcaption><p>Isi jumlah pembuatan; sebelum dibuat, "Salin semua" dan "Unduh tabel private key" berwarna abu-abu</p></figcaption></figure>

### 2. Klik buat, dapatkan alamat dan private key

Klik "Buat"; browser membuat sejumlah dompet secara lokal, setiap baris menampilkan alamat dan private key, dengan tombol "Salin private key" di kanan. Private key tidak melewati server, jadi kecepatan pembuatan hanya bergantung pada perangkat ini.

<figure><img src="../../.gitbook/assets/en-ft-walletgen-result.png" alt=""><figcaption><p>Hasil pembuatan: satu dompet per baris, alamat di atas dan private key di bawah (private key pada gambar disamarkan)</p></figcaption></figure>

### 3. Ekspor cadangan

Segera ekspor setelah dibuat, ada dua cara:

* **Salin semua**: menyalin semua dompet ke clipboard dengan format "private key,alamat" per baris.
* **Unduh tabel private key**: mengunduh `wallets-N.csv` dengan header "private key,alamat"; buka dengan Excel / WPS dan langsung menjadi dua kolom.

Setelah diklik, halaman menampilkan konfirmasi sudah disalin atau diunduh. Hasil pembuatan hanya ada di halaman saat ini; refresh atau tutup halaman akan mengosongkannya, jadi ekspor dulu sebelum melakukan hal lain.

<figure><img src="../../.gitbook/assets/en-ft-walletgen-toast.png" alt=""><figcaption><p>Pemberitahuan setelah klik "Salin semua"</p></figcaption></figure>

Di bawah halaman ada pengingat keamanan tentang hal ini: private key hanya dibuat lokal dan tidak diunggah, tetapi menyimpannya di perangkat ini berarti ada di perangkat ini.

<figure><img src="../../.gitbook/assets/en-ft-walletgen-security.png" alt=""><figcaption><p>Pengingat keamanan di bawah halaman</p></figcaption></figure>

## Hasil dan catatan

* Private key langsung diperoleh saat pembuatan dan tidak disimpan platform; setelah refresh atau halaman ditutup daftar kosong dan tidak bisa dipulihkan, wajib diekspor saat itu juga.
* Tidak ada kata sandi atau opsi enkripsi: teks yang disalin dan CSV yang diunduh berupa teks polos; jangan letakkan di drive sinkronisasi atau kirim lewat chat.
* Tidak menghubungkan dompet, gratis, tidak mengirim transaksi on-chain; gas hanya diperlukan saat mengirim koin ke alamat tersebut.
* Dompet yang dibuat adalah dompet EVM biasa: private key yang sama berlaku di BNB Chain, Ethereum, Base, Arbitrum, dan chain EVM lain, dan bisa langsung diimpor ke MetaMask.
* Jumlah tidak dibatasi, tetapi terlalu banyak sekaligus membuat tabel panjang; bertahap lebih aman.
* Jika alamat baru akan dipakai menerima koin atau menjalankan bot, uji dulu dengan nominal kecil dan pastikan impor serta cadangan private key benar sebelum memperbesar nominal.

## FAQ

### Q: Apakah membuat dompet dikenakan biaya?

**A:** Tidak. Prosesnya berjalan lokal di browser, tanpa transaksi on-chain dan tanpa biaya layanan platform.

### Q: Apakah private key diunggah ke server?

**A:** Tidak. Private key hanya dibuat dan ditampilkan di perangkat ini; file ekspor juga disimpan langsung oleh browser ke perangkat Anda.

### Q: Apakah dompet tetap ada setelah refresh?

**A:** Tidak. Hasil pembuatan hanya tersimpan di halaman saat ini; refresh atau tutup tab akan mengosongkannya, jadi segera "Salin semua" atau "Unduh tabel private key".

### Q: Apakah dompet bisa diimpor ke MetaMask?

**A:** Bisa. Ini dompet EVM biasa; impor dengan private key, tidak berbeda dari dompet yang dibuat manual.

### Q: Chain mana yang didukung?

**A:** Private key yang sama berlaku di semua chain EVM: BNB Chain, Ethereum, Base, Arbitrum, Polygon, dan lain-lain; tidak perlu membuat per chain.

### Q: Berapa banyak yang bisa dibuat sekaligus?

**A:** Kotak input hanya mensyaratkan minimal 1, tanpa batas atas. Secara praktis, tabel yang terlalu panjang sulit diperiksa; disarankan puluhan hingga ratusan per batch, ekspor satu batch lalu buat batch berikutnya.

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
