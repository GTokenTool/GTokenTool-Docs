---
description: Membuat token di Pump.fun dan menempatkan pembelian pertama dompet pembuat serta pembelian dari dompet impor dalam Jito Bundle yang sama.
---

# PUMP: terbitkan token dan bundling buy

Setelah membuka "Pump buka pasar dan beli", Anda bisa mengisi info token dan mengunggah logo, lalu menyelesaikan pembelian pertama dompet pembuat dan (opsional) pembelian dari beberapa dompet impor dalam Jito Bundle yang sama dengan pembuatan token pump.fun. Seluruh bundle dieksekusi atomik: semua berhasil atau semua gagal. Sebelum dompet terhubung, tombol operasi di bawah halaman tampil **Connect**; setelah terhubung baru muncul "Buat sekarang" dan pilihan tip bribe.

## Tutorial video

{% embed url="https://youtu.be/RXyiSEgt90o" %}

## Persiapan

1. Dompet Solana ([Cara memasang dompet Phantom](../auxiliary-tutorial/phantom-wallet-installation.md)). Pastikan jaringan di bar atas **Solana Mainnet**.
2. SOL cukup di dompet pembuat untuk: pembelian pertama "Jumlah beli", biaya layanan platform, tip Jito (diatur setelah terhubung), biaya jaringan, dan opsional "Buat kontrak token lebih awal" (0,08 SOL).
3. Nama, simbol, deskripsi token, dan logo (disarankan 256×256, png / jpg / jpeg / gif).
4. Jika mengaktifkan "Impor akun kecil untuk beli lebih awal", siapkan juga dompet impor dan nominal beli masing-masing; jangan menempel private key di chat atau dokumen.
5. **Biaya (mengikuti tampilan halaman saat ini)**: area penerbitan menulis **0,02 SOL** per alamat, dibayar dompet pembuat. Panduan di halaman juga menulis VIP 0,001; setelah "Buka pasar dan migrasi beli" diaktifkan menjadi 0,1 SOL harga tetap. "Batas alamat per sesi" di panduan menulis Pump maksimal 16 alamat impor, LetsBonk 12, sedangkan area penerbitan formulir menulis "maksimal 12 alamat" — jika berbeda, ikuti tampilan halaman saat Anda beroperasi.

## Langkah operasi

### 1. Buka halaman Pump buka pasar dan beli

Buka: [https://sol.gtokentool.com/zh-CN/pump/bundle](https://sol.gtokentool.com/zh-CN/pump/bundle)

Judul halaman "Pump buka pasar dan beli". Klik **Connect** di kanan atas dan pastikan jaringan **Solana Mainnet**. Pilihan bahasa tampil "Mandarin".

<figure><img src="../../.gitbook/assets/en-solpump-pump-bundle-01-full-unconnected.png" alt="Halaman Pump buka pasar dan beli sebelum terhubung"><figcaption><p>Seluruh halaman sebelum terhubung: info token, ikon token, opsi fitur, parameter pembelian dompet lain, kontrak token, dan area penerbitan; tombol penerbitan Connect</p></figcaption></figure>

### 2. Isi info token dan pilih koin penggalangan

Di "Info token" isi:

* **Nama lengkap token**
* **Simbol token**
* **Jumlah beli (SOL)**: nominal pembelian pertama dompet pembuat pada transaksi pembukaan. Penjelasan halaman: semua token pump yang terbit masuk ke likuiditas; Anda bisa membeli sebagian kecil lebih dulu, pastikan dompet penerbit punya saldo yang sesuai.
* **Deskripsi**
* **Koin penggalangan**: SOL atau USDC

<figure><img src="../../.gitbook/assets/en-solpump-pump-bundle-02-token-fields.png" alt="Kolom info token"><figcaption><p>Isi nama lengkap, simbol, jumlah beli, dan pilih koin penggalangan SOL atau USDC</p></figcaption></figure>

### 3. Unggah ikon token

Di "Ikon token", seret atau klik untuk mengunggah logo. Ukuran disarankan 256×256 piksel; mendukung png, jpg, jpeg, gif. Jika gagal unggah, coba ganti jaringan.

<figure><img src="../../.gitbook/assets/en-solpump-pump-bundle-03-logo-upload.png" alt="Area unggah ikon token kosong"><figcaption><p>Area unggah ikon token: seret atau klik; disarankan 256×256</p></figcaption></figure>

### 4. Buka opsi fitur sesuai kebutuhan

Di "Opsi fitur" bisa dinyalakan/dimatikan (default mati):

* **Tambah kontak (opsional)**
* **Mode chaos**
* **Reward pemegang**
* **Buka pasar dan migrasi beli**

Untuk penggunaan pertama, disarankan tiga opsi terakhir tetap mati dulu; pahami biaya dan syarat pembelian pertama sebelum menyalakan. Setelah "Tambah kontak" dibuka, kolom situs, Telegram, Twitter, dll. bisa diisi.

<figure><img src="../../.gitbook/assets/en-solpump-pump-bundle-04-options.png" alt="Semua sakelar opsi fitur mati"><figcaption><p>Opsi fitur: tambah kontak, mode chaos, reward pemegang, buka pasar dan migrasi beli</p></figcaption></figure>

<figure><img src="../../.gitbook/assets/en-solpump-pump-bundle-07-contacts-empty.png" alt="Kolom kontak kosong setelah dibuka"><figcaption><p>Setelah "Tambah kontak" dibuka, isi situs, Telegram, Twitter (opsional)</p></figcaption></figure>

### 5. (Opsional) impor akun kecil untuk beli lebih awal

Di "Pengaturan parameter pembelian dompet lain", nyalakan "Impor akun kecil untuk beli lebih awal", tambahkan dompet impor sesuai petunjuk halaman, dan isi nominal beli masing-masing. Biaya layanan dibayar dompet pembuat.

{% hint style="warning" %}
Private key impor hanya dipakai untuk tanda tangan lokal di browser. Jangan kirim private key ke siapa pun, dan jangan menampilkannya di tangkapan layar tutorial atau chat. Nominal beli setiap dompet impor jangan menghabiskan saldo; sisakan biaya jaringan.
{% endhint %}

<figure><img src="../../.gitbook/assets/en-solpump-pump-bundle-05-import-wallets-off.png" alt="Sakelar impor akun kecil mati"><figcaption><p>Area parameter saat "Impor akun kecil untuk beli lebih awal" mati; buka jika perlu dan impor sesuai petunjuk</p></figcaption></figure>

### 6. Periksa biaya dan opsi kontrak, buat setelah terhubung

"Kontrak token" bisa memilih "Buat kontrak token lebih awal (0,08 SOL)". Area penerbitan menulis: maksimal 12 alamat, semua biaya layanan dibayar dompet pembuat; biaya 0,02 SOL per alamat.

Sebelum terhubung, tombol penerbitan **Connect**. Setelah dompet terhubung, pilih tingkat tip bribe sesuai panduan "Cara melakukan" di halaman (contoh panduan: 0,0001 / 0,0003 / 0,0008 atau kustom), periksa semua konfigurasi, klik "Buat sekarang", dan konfirmasi tanda tangan di dompet. Popup hasil menampilkan alamat kontrak dan info lain (tutorial ini tidak menampilkan tangkapan hasil yang sudah ditandatangani).

Batas alamat di panduan halaman dan "maksimal 12 alamat" di formulir bisa berbeda; ikuti teks aktual di halaman sebelum mengirim.

<figure><img src="../../.gitbook/assets/en-solpump-pump-bundle-06-tip-and-fee.png" alt="Biaya area penerbitan dan panduan halaman"><figcaption><p>Penjelasan biaya di area penerbitan, serta batas alamat dan biaya layanan di panduan "Cara bundling buy di pump.fun" pada halaman yang sama</p></figcaption></figure>

## Hasil dan catatan

* Pembuatan dan pembelian dikirim sebagai satu Jito Bundle: berhasil semua atau gagal semua. Panduan menyatakan jika tidak on-chain, pembuatan, pembelian, biaya layanan, dan tip tidak terjadi.
* Simpan alamat kontrak token dari hasil; bisa diperiksa di Solscan atau Pump.fun.
* Metadata yang dilepas atau ditetapkan (nama, simbol, dll.) sulit diubah setelah dibuat; periksa lagi sebelum mengirim.
* "Mode chaos", "Reward pemegang", dan "Buka pasar dan migrasi beli" mengubah biaya dan syarat pembelian pertama; baca penjelasan halaman sebelum menyalakan.

## FAQ

### Q: Apakah dompet lain membeli bersamaan?

**A:** Ya. Pembuatan token, pembelian pertama dompet pembuat, biaya layanan, dan tip dikirim dalam bundle yang sama; grup order dompet impor menyusul. Penjelasan halaman: bundle dikirim bersamaan ke beberapa Jito block engine.

### Q: Berapa maksimal alamat dalam satu pembukaan?

**A:** Area penerbitan formulir menulis "maksimal 12 alamat". Panduan di halaman menulis Pump maksimal 16 alamat impor, LetsBonk 12. Ikuti tampilan halaman saat beroperasi dan jangan melebihi batas yang Anda lihat.

### Q: Bagaimana biaya layanan dan siapa yang membayar?

**A:** Area penerbitan menampilkan 0,02 SOL per alamat, dibayar dompet pembuat. FAQ halaman juga menulis VIP 0,001; setelah "Buka pasar dan migrasi beli" diaktifkan menjadi 0,1 SOL harga tetap; membuat kontrak lebih awal dikenakan 0,08 SOL.

### Q: Apa itu "Jumlah beli" saat membuat?

**A:** Nominal pembelian pertama dompet pembuat. Saldo dompet pembuat harus menutup pembelian pertama, biaya layanan, tip Jito, dan biaya jaringan.

### Q: Apakah biaya dipotong jika seluruh bundle gagal?

**A:** Menurut panduan halaman, bundle dieksekusi atomik: jika tidak on-chain, pembuatan, pembelian, biaya layanan, dan tip tidak terjadi.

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
