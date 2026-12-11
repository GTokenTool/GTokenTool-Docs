---
description: Membuat alamat Solana baru secara massal dengan dompet dana dan membeli token berurutan; default "beli lalu kirim kembali ke dompet utama" aktif.
---

# Pump: beli dari alamat baru (↑Makers)

"Beli dari alamat baru" membuat alamat Solana baru secara massal; satu dompet dana mengisi dana setiap alamat dan membeli token. Pembelian dieksekusi berurutan per dompet. Saat "Beli lalu kirim kembali ke dompet utama" aktif (default), token yang dibeli otomatis dikirim kembali ke dompet utama, hanya menambah aktivitas transaksi dan jumlah pembelian dari alamat independen, tanpa menambah jumlah alamat pemegang. Biaya di bawah halaman **0,001 SOL**; panduan halaman juga menulis biaya layanan **0,001 SOL / dompet baru**.

## Persiapan

1. Komputer atau ponsel dengan dompet Solana terpasang ([Cara memasang dompet Phantom](../auxiliary-tutorial/phantom-wallet-installation.md)).
2. Private key dompet dana (isi hanya di "02 Dompet" halaman resmi; jangan kirim ke orang lain atau menempelnya di chat).
3. Alamat kontrak token yang akan dibeli.
4. Dompet dana menyisakan: buffer pendanaan tiap alamat baru, nominal beli, tip, biaya layanan, dan biaya jaringan; jika pengumpulan aktif, juga sewa ATA.
5. **Biaya**: bawah formulir menulis "Biaya 0,001 SOL"; panduan menulis "biaya layanan 0,001 SOL / dompet baru". Tingkat tip bribe **Default 0,0001** / **Cepat 0,0003** / **Sangat cepat 0,0008** SOL, bisa kustom.

## Langkah operasi

### 1. Buka halaman beli dari alamat baru

Buka: [https://sol.gtokentool.com/zh-CN/pump/pumpMakerBuyers](https://sol.gtokentool.com/zh-CN/pump/pumpMakerBuyers)

Judul halaman "Beli dari alamat baru". Pastikan **Solana Mainnet** di bar atas; sebelum terhubung terlihat **Connect**. "Beli lalu kirim kembali ke dompet utama" default aktif.

<figure><img src="https://content.gitbook.com/content/aUD1j15UCzdjC6ftyzSr/blobs/1Ccixdw5hMX4orVoRS6E/pump-makers-01-full.png" alt="Halaman beli dari alamat baru sebelum terhubung (pengumpulan aktif)"><figcaption><p>Seluruh halaman sebelum terhubung: token beli, dompet dana, parameter beli, dan parameter eksekusi; "Beli lalu kirim kembali ke dompet utama" default aktif</p></figcaption></figure>

### 2. Pilih token beli dan DEX

Di "01 Token beli", isi token sesuai placeholder "Pilih atau masukkan alamat token". Pilihan DEX default **Pump** (tutorial ini tidak mengubah dropdown tersebut).

<figure><img src="https://content.gitbook.com/content/aUD1j15UCzdjC6ftyzSr/blobs/Xg3KnKFY9ZJkZZjoIzR3/pump-makers-02-token-dex.png" alt="Formulir token beli dan DEX kosong"><figcaption><p>Pilih atau masukkan alamat di token beli; pilihan DEX tampil Pump</p></figcaption></figure>

### 3. Isi private key dompet dana

Di "02 Dompet", isi private key dompet dana di kotak "Private key" sesuai petunjuk "Masukkan private key". Klik "Muat ulang saldo" untuk memeriksa alamat dompet, saldo SOL, dan saldo TOKEN (status kosong tampil --).

{% hint style="warning" %}
Isi private key hanya di halaman resmi, jangan kirim ke orang lain atau menempelnya di chat. Setelah diisi, disarankan muat ulang saldo sebelum lanjut.
{% endhint %}

<figure><img src="https://content.gitbook.com/content/aUD1j15UCzdjC6ftyzSr/blobs/RW0jSBOJIGEu82kclPK5/pump-makers-03-payer-empty.png" alt="Input private key dompet dana kosong"><figcaption><p>Isi dompet dana di "Private key"; sebelum diisi alamat dan saldo tampil --</p></figcaption></figure>

### 4. Atur parameter beli dan tip

Di "03 Parameter beli" atur:

* Jumlah alamat beli: preset **4 / 40 / 100 / 500 / 1000**, atau jumlah dompet kustom.
* "Nominal beli · acak": jika mati, isi "Nominal beli" seragam (contoh default situs 0,00001 SOL).
* "Beli lalu kirim kembali ke dompet utama": tutorial ini tetap **aktif**. Penjelasan saat aktif: token yang dibeli otomatis dikirim kembali ke dompet utama; hanya menambah aktivitas transaksi dan jumlah pembelian dari alamat independen, tanpa menambah jumlah alamat pemegang. Jika ingin token tetap di alamat baru untuk menambah alamat pemegang, lihat tutorial Pump beli dari alamat baru (↑Holders) — alat sama, sakelar mati.
* Tip bribe: pilih **Default 0,0001** / **Cepat 0,0003** / **Sangat cepat 0,0008**, atau kustom.

### 5. Periksa biaya dan mulai

Di "04 Parameter eksekusi", tombol yang belum diklik adalah "Mulai". Penjelasan di bawah tombol (asli): klik pertama membuat dompet baru dan mengunduh tabel, klik kedua setelah konfirmasi baru memulai transaksi. Baris biaya menampilkan **0,001 SOL**. Halaman ini tidak punya tombol "Buat dompet" terpisah; operasi ekuivalennya adalah "Mulai".

Panduan halaman juga menulis: biaya layanan 0,001 SOL / dompet baru; pra-cek saldo "jumlah × (buffer pendanaan 0,009 atau 0,006 + nominal beli + tip + biaya layanan + 0,000005), ditambah sewa ATA jika pengumpulan aktif".

<figure><img src="https://content.gitbook.com/content/aUD1j15UCzdjC6ftyzSr/blobs/XrN2pcl9Ea4glDyIeKJi/pump-makers-04-params.png" alt="Parameter beli, tombol mulai, dan biaya"><figcaption><p>Atur jumlah alamat beli, nominal, sakelar pengumpulan, dan tip bribe; periksa penjelasan di samping "Mulai" dan biaya 0,001 SOL</p></figcaption></figure>

## Hasil dan catatan

* Pembelian dieksekusi **berurutan** per dompet baru, bukan bundling dalam blok yang sama.
* Saat pengumpulan aktif (default), token kembali ke dompet dana; jumlah alamat pemegang tidak bertambah karena alat ini.
* "Mulai" pertama membuat dompet baru dan mengunduh tabel; transaksi baru berjalan setelah konfirmasi kedua. Simpan unduhan dengan aman; tutorial ini tidak menampilkan kunci yang dihasilkan atau hasil yang dikirim.
* FAQ halaman menulis "tidak mengekspor file private key", sedangkan penjelasan di samping tombol menulis klik pertama mengunduh tabel. Simpan sendiri file yang diunduh di perangkat.

## FAQ

### Q: Apa bedanya "Beli lalu kirim kembali ke dompet utama" aktif dan mati?

**A:** Aktif (default halaman ini): token otomatis kembali ke dompet utama, terutama menambah aktivitas dan jumlah pembelian dari alamat independen. Mati: token tetap di alamat baru, menambah jumlah alamat pemegang; sistem menyisakan sedikit SOL. Langkah status mati ada di tutorial Holders.

### Q: Berapa biaya layanannya?

**A:** Bawah formulir menulis biaya 0,001 SOL; panduan menulis biaya layanan 0,001 SOL / dompet baru. Pastikan saldo dompet dana lolos pra-cek saldo halaman.

### Q: Mengapa tidak ada tombol "Buat dompet"?

**A:** Halaman saat ini tidak punya kontrol "Buat dompet" terpisah. Penjelasan di samping tombol "Mulai": klik pertama membuat dompet baru dan mengunduh tabel, klik kedua setelah konfirmasi baru memulai transaksi.

### Q: Apakah private key dompet baru diekspor?

**A:** FAQ halaman menulis tidak; dompet baru dibuat langsung di halaman, log hanya menampilkan alamat dan hash, tidak mengekspor file private key. Penjelasan di samping tombol menulis klik pertama mengunduh tabel. Simpan sendiri file yang diunduh.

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
