---
description: Alat "beli dari alamat baru" yang sama; matikan "beli lalu kirim kembali ke dompet utama" agar token tetap di alamat baru dan menambah jumlah alamat pemegang.
---

# Pump: beli dari alamat baru (↑Holders)

Halaman ini menjelaskan penggunaan saat "Beli lalu kirim kembali ke dompet utama" **dimatikan**: token yang dibeli tetap di alamat baru, sehingga menambah aktivitas transaksi dan jumlah pembelian dari alamat independen sekaligus menambah jumlah alamat pemegang. Untuk penulisan dengan pengumpulan aktif (default ON), lihat tutorial Pump beli dari alamat baru (↑Makers). Buka [Beli dari alamat baru](https://sol.gtokentool.com/zh-CN/pump/pumpMakerBuyers). Biaya di bawah halaman **0,001 SOL**; panduan menulis biaya layanan **0,001 SOL / dompet baru**.

## Persiapan

1. Komputer atau ponsel dengan dompet Solana terpasang ([Cara memasang dompet Phantom](../auxiliary-tutorial/phantom-wallet-installation.md)).
2. Private key dompet dana (isi hanya di halaman resmi).
3. Alamat kontrak token yang akan dibeli.
4. Dompet dana menyisakan buffer pendanaan, nominal beli, tip, biaya layanan, dan biaya jaringan; saat pengumpulan mati, sistem juga menyisakan sedikit SOL di alamat baru.
5. **Biaya**: biaya **0,001 SOL**; panduan "biaya layanan 0,001 SOL / dompet baru". Tingkat tip bribe **0,0001 / 0,0003 / 0,0008** SOL.

## Langkah operasi

### 1. Buka beli dari alamat baru

Buka: [https://sol.gtokentool.com/zh-CN/pump/pumpMakerBuyers](https://sol.gtokentool.com/zh-CN/pump/pumpMakerBuyers)

Judul halaman "Beli dari alamat baru". Matikan "Beli lalu kirim kembali ke dompet utama" untuk masuk ke status yang dijelaskan halaman ini.

<figure><img src="https://content.gitbook.com/content/aUD1j15UCzdjC6ftyzSr/blobs/m47Sohms1gaeBwdw671p/pump-holders-01-full.png" alt="Halaman beli dari alamat baru (pengumpulan mati)"><figcaption><p>Di sini "Beli lalu kirim kembali ke dompet utama" sudah mati; token akan tetap di alamat baru</p></figcaption></figure>

### 2. Pilih token beli dan DEX

Di "01 Token beli" isi alamat token; pilihan DEX default **Pump**. Kontrol ini tidak berubah mengikuti sakelar pengumpulan.

<figure><img src="https://content.gitbook.com/content/aUD1j15UCzdjC6ftyzSr/blobs/nSB45G8xdPzbcFWhNYYq/pump-holders-02-token-dex.png" alt="Token beli dan DEX"><figcaption><p>Isi token beli; pilihan DEX tampil Pump</p></figcaption></figure>

### 3. Isi dompet dana

Di "02 Dompet" isi "Private key"; bisa memakai "Muat ulang saldo" untuk memeriksa.

{% hint style="warning" %}
Isi private key hanya di halaman resmi. Setelah pengumpulan dimatikan, alamat baru memegang token dan SOL cadangan, sehingga tabel yang mungkin diunduh pada klik "Mulai" pertama harus lebih dijaga.
{% endhint %}

<figure><img src="https://content.gitbook.com/content/aUD1j15UCzdjC6ftyzSr/blobs/DEx7WLKPTLKO5IcdOIp0/pump-holders-03-payer-empty.png" alt="Input dompet dana kosong"><figcaption><p>Area private key dompet dana; status kosong alamat dan saldo tampil --</p></figcaption></figure>

### 4. Matikan pengumpulan dan atur parameter

Di "03 Parameter beli" atur jumlah alamat beli, nominal beli, dan setel "Beli lalu kirim kembali ke dompet utama" ke **mati**. Penjelasan saat mati (asli): token yang dibeli tetap di alamat baru, menambah aktivitas transaksi dan jumlah pembelian dari alamat independen sekaligus menambah jumlah alamat pemegang; sistem menyisakan sedikit SOL untuk transaksi atau pengumpulan berikutnya. Pilih tingkat tip bribe.

<figure><img src="https://content.gitbook.com/content/aUD1j15UCzdjC6ftyzSr/blobs/oA8UZJeumhgIASGN5qC9/pump-holders-04-params.png" alt="Parameter beli saat pengumpulan mati"><figcaption><p>"Beli lalu kirim kembali ke dompet utama" mati; periksa nominal beli dan tip bribe</p></figcaption></figure>

### 5. Gunakan "Mulai" untuk membuat dan mengonfirmasi transaksi

Halaman saat ini **tidak memiliki** tombol "Buat dompet". Kontrol ekuivalennya adalah "Mulai" yang belum diklik. Catatan samping (asli): klik pertama membuat dompet baru dan mengunduh tabel, klik kedua setelah konfirmasi baru memulai transaksi. Biaya **0,001 SOL**.

FAQ halaman juga menulis: apakah private key dompet baru disimpan? / Tidak. Dompet baru dibuat langsung di halaman, log hanya menampilkan alamat dan hash, tidak mengekspor file private key. Penjelasan di samping tombol menulis klik pertama mengunduh tabel.

<figure><img src="https://content.gitbook.com/content/aUD1j15UCzdjC6ftyzSr/blobs/nDmjM8CZvI6D57fHuSVg/pump-holders-05-generate-btn.png" alt="Tombol mulai yang belum diklik dan penjelasan unduh tabel"><figcaption><p>Tombol "Mulai" yang belum diklik dan penjelasan "klik pertama membuat dompet baru dan mengunduh tabel"; tutorial ini tidak mengklik tombol tersebut</p></figcaption></figure>

## Hasil dan catatan

* Perbedaannya dari tutorial Makers ada pada sakelar "Beli lalu kirim kembali ke dompet utama".
* Mematikan pengumpulan menambah jumlah alamat pemegang; alamat baru perlu menyisakan sedikit SOL untuk transaksi atau pengumpulan berikutnya.
* FAQ halaman menulis tidak mengekspor file private key, sedangkan penjelasan tombol menulis klik pertama mengunduh tabel; simpan sendiri unduhan lokal.

## FAQ

### Q: Apa bedanya dengan tutorial Makers?

**A:** Hanya sakelar pengumpulan: Makers default aktif (token kembali ke dompet utama); halaman ini mati (token tetap di alamat baru). Biaya, DEX, dan logika tombol mulai sama. Detail ada di tutorial Makers.

### Q: Apakah ada "Buat dompet"?

**A:** Tidak ada. Gunakan "Mulai": klik pertama membuat dan mengunduh tabel, klik kedua setelah konfirmasi baru bertransaksi.

### Q: Apakah private key benar-benar diekspor?

**A:** FAQ menulis tidak mengekspor file private key; penjelasan tombol menulis klik pertama mengunduh tabel. Simpan sendiri file unduhan lokal.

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
