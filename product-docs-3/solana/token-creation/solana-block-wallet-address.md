---
description: Memakai otoritas freeze token untuk membekukan atau membuka satu atau banyak akun pemegang.
---

# Solana: membekukan akun

Alat freeze account memungkinkan proyek yang memegang otoritas freeze (Freeze Authority) mengunci akun token pengguna tertentu. Setelah akun dibekukan, token tidak bisa masuk maupun keluar — setara "blokir" on-chain. Akun bisa dibuka kembali kapan saja. Mendukung token SPL dan Token-2022.

Penggunaan umum: membekukan aset yang dicuri saat peretasan atau pencurian token agar tidak dipindahkan lagi; membatasi operasi pengguna jahat atau bot terhadap token proyek. Alat mendukung operasi satu alamat, atau memfilter akun pemegang lalu menjalankan massal.

## Persiapan

1. Otoritas freeze dipertahankan saat pembuatan token, dan dompet yang terhubung adalah alamat otoritas freeze. Jika otoritas freeze sudah dilepas, fitur ini tidak bisa dipakai.
2. Alamat tujuan yang akan dibekukan (atau dibuka): bisa alamat dompet pemegang, atau alamat akun token.
3. SOL cukup di dompet untuk biaya dan biaya jaringan on-chain. "Ringkasan operasi" di kanan menampilkan biaya kali ini (pada tangkapan layar, freeze satu alamat 0,05 SOL, freeze massal 0,0001 SOL/alamat; mengikuti tampilan halaman).

## Langkah operasi

### 1. Buka halaman "Bekukan akun" dan hubungkan dompet

Buka halaman freeze account: [https://sol.gtokentool.com/zh-CN/Token/management/actions/freeze](https://sol.gtokentool.com/zh-CN/Token/management/actions/freeze)

Hubungkan dompet dan pilih node jaringan **Main** (mainnet).

<figure><img src="../../.gitbook/assets/en-soltok-freeze-connect-modal.png" alt=""><figcaption><p>Hubungkan dompet dan pilih jaringan</p></figcaption></figure>

### 2. Pilih cara operasi: satu akun / buka

Di atas halaman ada dua cara: "Bekukan / buka" untuk satu alamat; "Bekukan / buka massal" untuk memfilter alamat pemegang lalu memproses massal (lihat langkah 4).

Untuk operasi satu alamat, klik "Bekukan / buka". Fitur ini membekukan atau membuka satu dompet pemegang atau akun token. Akun yang dibekukan tidak bisa menerima maupun mengirim token tersebut.

<figure><img src="../../.gitbook/assets/en-soltok-freeze-single.png" alt=""><figcaption><p>Freeze satu alamat</p></figcaption></figure>

### 3. Isi alamat, jalankan "Bekukan" atau "Buka"

Isi alamat token di "Alamat token" lebih dulu. Setelah dimuat, "Ringkasan operasi" di kanan menampilkan alamat otoritas freeze dan apakah dompet saat ini punya otoritas (bisa lanjut jika menampilkan "Dompet saat ini memiliki otoritas").

<figure><img src="../../.gitbook/assets/en-soltok-freeze-token.png" alt=""><figcaption><p>Masukkan alamat token</p></figcaption></figure>

Lalu lengkapi di "Alamat operasi":

1. **Jenis alamat**: pilih "Alamat dompet pemegang" atau "Alamat akun token".
2. **Alamat**: masukkan alamat yang akan dioperasikan.
3. **Aksi**: pilih "Bekukan" atau "Buka".

Setelah terisi, ringkasan operasi di kanan menampilkan simbol token, jumlah kepemilikan alamat tujuan, dan status freeze. Setelah yakin, klik tombol di kanan dan konfirmasi transaksi di dompet.

<figure><img src="../../.gitbook/assets/en-soltok-freeze-target.png" alt=""><figcaption><p>Pilih jenis alamat, masukkan alamat, dan pilih aksi</p></figcaption></figure>

### 4. Bekukan / buka massal

Jika perlu memproses banyak alamat sekaligus, klik "Bekukan / buka massal". Fitur ini memfilter alamat pemegang lebih dulu, lalu menjalankan freeze atau buka pada akun yang dipilih secara seragam.

<figure><img src="../../.gitbook/assets/en-soltok-freeze-bulk.png" alt=""><figcaption><p>Freeze massal</p></figcaption></figure>

**① Masukkan alamat token**: sama seperti operasi tunggal, isi alamat token lebih dulu.

<figure><img src="../../.gitbook/assets/en-soltok-freeze-bulk-token.png" alt=""><figcaption><p>Masukkan alamat token</p></figcaption></figure>

**② Pilih jenis alamat dan aksi**: jenis alamat bisa "Alamat dompet pemegang" atau "Alamat akun pemegang"; aksi pilih "Bekukan" atau "Buka".

<figure><img src="../../.gitbook/assets/en-soltok-freeze-bulk-type.png" alt=""><figcaption><p>Pilih jenis alamat dan aksi</p></figcaption></figure>

**③ Atur kondisi filter (opsional)**: isi "Nilai kepemilikan" (≥ berapa SOL) dan "Saldo token" (≥ berapa). Nilai kepemilikan dikonversi ke jumlah token sesuai harga saat ini; jika keduanya diisi, alamat yang memenuhi salah satu kondisi akan dipertahankan.

<figure><img src="../../.gitbook/assets/en-soltok-freeze-bulk-filters.png" alt=""><figcaption><p>Nilai kepemilikan dan saldo token opsional</p></figcaption></figure>

**④ Isi whitelist (opsional)**: satu alamat dompet per baris. Alamat di whitelist tidak akan dibekukan.

<figure><img src="../../.gitbook/assets/en-soltok-freeze-bulk-allowlist.png" alt=""><figcaption><p>Whitelist (pengecualian)</p></figcaption></figure>

**⑤ Buat daftar freeze**: klik "Cari alamat dompet pemegang"; alamat yang memenuhi kondisi masuk ke "Blacklist" beserta jumlahnya. Periksa daftar satu per satu, lalu kirim operasi massal dan konfirmasi transaksi di dompet.

<figure><img src="../../.gitbook/assets/en-soltok-freeze-bulk-query.png" alt=""><figcaption><p>Cari alamat pemegang dan buat daftar freeze</p></figcaption></figure>

## Hasil dan catatan

* Setelah selesai, masukkan lagi alamat tersebut di operasi tunggal dan lihat "Status freeze" di kanan untuk memastikan hasil.
* Freeze hanya memengaruhi akun yang dibekukan, tidak memengaruhi peredaran token secara keseluruhan.
* Sebelum freeze massal, periksa blacklist dan whitelist dengan teliti agar pengguna normal tidak ikut dibekukan. Akun yang salah dibekukan bisa dipulihkan dengan "Buka".

## FAQ

### Q: Apa itu fitur blokir (freeze)?

**A:** Freeze account berarti membatasi sementara transfer masuk dan keluar token untuk akun tertentu. Setelah dibekukan, akun tidak bisa menerima token, mengirim, atau memperdagangkannya sampai dibuka.

### Q: Siapa yang berhak membekukan akun?

**A:** Hanya dompet yang memegang otoritas Freeze token tersebut yang bisa melakukan freeze.

### Q: Apakah akun yang dibekukan masih bisa menerima token?

**A:** Tidak. Setelah dibekukan, akun tidak bisa menerima maupun mengirim token tersebut.

### Q: Bagaimana membuka akun yang dibekukan?

**A:** Dompet yang memegang otoritas Freeze bisa kapan saja memulai pembukaan di halaman ini: pilih aksi "Buka".

### Q: Apakah freeze memengaruhi peredaran token normal?

**A:** Hanya memengaruhi akun yang dibekukan, bukan peredaran token secara keseluruhan.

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
