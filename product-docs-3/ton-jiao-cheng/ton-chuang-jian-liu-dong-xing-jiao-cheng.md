---
description: Membuat pool likuiditas di STON.fi untuk token TON dan menetapkan harga awal.
---

# TON: membuat likuiditas

Alat buat likuiditas dipakai untuk membuat pasangan trading TON dan suatu Jetton di STON.fi: pilih token, isi jumlah kedua sisi; rasio setoran pertama menentukan harga awal; setelah konfirmasi, tanda tangani di dompet untuk membuat pool dan memperoleh LP. Cocok untuk pembukaan pertama setelah token diterbitkan.

Biaya layanan platform **2 TON/operasi dompet**, gas on-chain terpisah; mendukung dompet terhubung dan impor private key/seed phrase untuk tanda tangan lokal.

## Persiapan

1. Dompet Tonkeeper ([Cara memasang dompet Tonkeeper](https://docs.gtokentool.com/ton-jiao-cheng/tonkeeper-qian-bao-an-zhuang-jiao-cheng)), atau private key/seed phrase yang akan diimpor.
2. TON dan Jetton pasangan cukup di dompet; nilai kedua sisi disiapkan sesuai rencana harga pembukaan.
3. Alamat kontrak utama Jetton tujuan.
4. Biaya layanan 2 TON/operasi dompet, gas on-chain terpisah; jika mengimpor banyak dompet, dihitung per dompet.

## Langkah operasi

### 1. Buka halaman buat likuiditas

Buka halaman: [https://ton.gtokentool.com/fluidity/create](https://ton.gtokentool.com/fluidity/create)

<figure><img src="../.gitbook/assets/ton-liq-create-open-2026-12.png" alt="Buat likuiditas"><figcaption><p>Halaman buat likuiditas</p></figcaption></figure>

### 2. Siapkan dompet

* **Dompet terhubung**: langsung memakai dompet yang terhubung di kanan atas; tidak perlu mengisi private key;
* **Private key/seed phrase**: impor di area dompet; kunci hanya untuk tanda tangan lokal dan tidak diunggah.

Setelah impor, halaman menampilkan alamat dompet dan saldo TON.

<figure><img src="../.gitbook/assets/ton-liq-create-wallet-2026-12.png" alt="Siapkan dompet"><figcaption><p>Hubungkan dompet atau impor private key/seed phrase di bawah</p></figcaption></figure>

### 3. Pilih DEX

Di "Pilih DEX" pastikan **STON.fi**. Saat ini hanya STON.fi yang didukung; DEX lain masih dalam proses integrasi.

<figure><img src="../.gitbook/assets/ton-liq-create-dex-2026-12.png" alt="Pilih DEX"><figcaption><p>Kotak merah: pilih STON.fi</p></figcaption></figure>

### 4. Atur Token A dan Token B

* **Token A**: default TON native; isi jumlah TON yang akan dimasukkan ke pool;
* **Token B**: cari atau tempel alamat kontrak utama Jetton; isi jumlah token yang akan dimasukkan ke pool;
* Halaman menghitung **perkiraan harga awal** dan **perkiraan LP** dari jumlah kedua sisi.

Rasio setoran pertama adalah harga awal pool. Contoh: memasukkan 100 TON dan 10.000 token berarti harga awal 1 TON = 100 token.

<figure><img src="../.gitbook/assets/ton-liq-create-tokens-2026-12.png" alt="Atur Token A/B"><figcaption><p>Kotak merah: pilih Token B, lalu isi jumlah kedua sisi</p></figcaption></figure>

### 5. Periksa slippage dan biaya

* **Slippage (%)**: default 1%; perkiraan LP dikurangi sesuai rasio ini sebagai LP minimum yang diterima;
* **Biaya layanan**: 2 TON per operasi dompet, ditambah gas on-chain;
* Pastikan saldo TON dan Jetton cukup.

<figure><img src="../.gitbook/assets/ton-liq-create-slippage-2026-12.png" alt="Slippage dan biaya"><figcaption><p>Kotak merah: slippage; di bawahnya penjelasan biaya layanan</p></figcaption></figure>

### 6. Buat likuiditas

Klik "Buat likuiditas" dan konfirmasi transaksi di dompet. Setelah on-chain, pool muncul di STON.fi dan LP masuk ke dompet Anda.

<figure><img src="../.gitbook/assets/ton-liq-create-submit-2026-12.png" alt="Tombol buat likuiditas"><figcaption><p>Kotak merah: buat likuiditas; tombol aktif setelah dompet terhubung dan info diisi</p></figcaption></figure>

## Hasil dan catatan

* Setelah dompet dikonfirmasi, pembuatan berhasil jika halaman menampilkan info pool dan jumlah LP; bisa diperiksa di STON.fi atau block explorer TON.
* Harga awal ditentukan rasio setoran pertama; setelah pool dibuat, rasio berubah lewat tambah/hapus likuiditas dan trading, tetapi harga tidak bisa diubah langsung.
* Biaya layanan 2 TON/operasi dompet, gas on-chain terpisah; impor banyak dompet dihitung per dompet.
* Sebelum membuat pool, pastikan alamat kontrak token dan jumlah; setelah dibuat, aset pool terkunci sesuai porsi dan penarikan harus lewat hapus likuiditas.

## FAQ

### Q: Bagaimana harga awal ditentukan?

**A:** Oleh rasio jumlah kedua sisi setoran pertama. 100 TON dan 10.000 token berarti harga awal 1 TON = 100 token.

### Q: Berapa biaya membuat pool?

**A:** Biaya layanan platform 2 TON/operasi dompet, gas on-chain terpisah, mengikuti halaman konfirmasi dompet.

### Q: Apa bedanya dengan membuat pool langsung di STON.fi?

**A:** Di sini pemilihan token, pengisian jumlah, perhitungan harga awal dan LP ada di satu halaman, serta mendukung impor dompet untuk operasi massal; platform memungut 2 TON/operasi dompet. Membuat langsung di STON.fi tidak memungut biaya ini, tetapi langkahnya lebih banyak.

### Q: Apakah harga awal bisa diubah setelah dibuat?

**A:** Tidak langsung. Harga ditentukan rasio aset saat ini di pool; selanjutnya hanya bisa berubah lewat tambah/hapus likuiditas dan trading.

### Q: Apakah DEX lain didukung?

**A:** Saat ini hanya STON.fi; DEX lain masih dalam proses integrasi.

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
