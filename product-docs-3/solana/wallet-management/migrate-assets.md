---
description: Memindahkan token dari dompet saat ini atau dompet impor ke alamat tujuan; biaya layanan sekitar 0,001 SOL/dompet.
---

# Solana: migrasi aset

Alat **migrasi aset dompet** GTokenTool dipakai untuk memindahkan token dari dompet sumber ke alamat penerima tujuan. Mendukung **satu dompet** (dompet yang terhubung) dan **banyak dompet** (impor lalu migrasi massal). Cocok untuk ganti dompet, pengumpulan, atau isolasi risiko.

Biaya yang ditampilkan halaman: **sekitar 0,001 SOL / dompet** (bantuan menyebut 0,001 SOL per akun token yang dimigrasikan; halaman memperkirakan 0,001 SOL/dompet). Jika penerima belum punya akun token terkait, pengirim juga membayar sewa sekitar **0,00204 SOL** per akun. Alat ini **tidak menutup** akun token kosong dan **tidak mengembalikan** rent.

## Persiapan

1. Dompet Solana ([Cara memasang dompet Phantom](https://docs.gtokentool.com/solana/auxiliary-tutorial/phantom-wallet-installation)).
2. SOL cukup di dompet sumber: biaya layanan, biaya jaringan, dan sewa akun token baru penerima.
3. Alamat penerima yang akurat (periksa berulang; transfer on-chain tidak dapat dibatalkan).
4. Pilih jaringan **Solana Mainnet**. Tangkapan layar demo mungkin menampilkan "Connect" tanpa terhubung; untuk operasi nyata hubungkan dompet dan pilih mainnet.

## Langkah operasi

### 1. Buka halaman migrasi dan hubungkan dompet

Buka halaman: [https://sol.gtokentool.com/zh-CN/walletManagement/migrateAssets](https://sol.gtokentool.com/zh-CN/walletManagement/migrateAssets)

Pilih **Solana Mainnet** di kanan atas, klik "Connect" untuk menghubungkan dompet.

<figure><img src="../../.gitbook/assets/en-solwal-migrate-source.png" alt="Migrasi aset satu dompet"><figcaption><p>Dompet sumber: satu dompet / banyak dompet</p></figcaption></figure>

### 2. Satu dompet: centang aset dan isi alamat penerima

Mode "Satu dompet" default memindai dompet yang terhubung. Klik "Muat ulang daftar", gunakan "Pilih semua" atau centang item; buka "Sertakan transfer SOL" jika perlu.

Isi alamat tujuan di "Masukkan alamat penerima". Di bawah dirangkum jumlah dompet terpilih, jumlah token, dan perkiraan biaya.

<figure><img src="../../.gitbook/assets/en-solwal-migrate-list.png" alt="Daftar token"><figcaption><p>Muat ulang daftar, centang aset, dan "Sertakan transfer SOL"</p></figcaption></figure>

### 3. Banyak dompet: impor lalu migrasi (opsional)

Beralih ke "Banyak dompet", klik "Impor dompet", pilih:

* **Asisten dompet lokal**
* **Impor dompet manual**

Saat impor manual, tempel private key per baris atau unggah file; sistem menghapus duplikat. Anda juga bisa mencentang "Simpan juga ke asisten dompet lokal".

<figure><img src="../../.gitbook/assets/en-solwal-migrate-multi-wallet.png" alt="Mode banyak dompet"><figcaption><p>Mode banyak dompet: impor dompet lalu migrasi massal</p></figcaption></figure>

<figure><img src="../../.gitbook/assets/en-solwal-migrate-import-menu.png" alt="Menu impor dompet"><figcaption><p>Menu impor: asisten dompet lokal / impor manual</p></figcaption></figure>

<figure><img src="../../.gitbook/assets/en-solwal-migrate-import-modal.png" alt="Popup impor dompet"><figcaption><p>Impor manual: satu private key per baris, bisa unggah file</p></figcaption></figure>

{% hint style="warning" %}
Private key hanya dipakai lokal untuk tanda tangan. Setelah operasi yang melibatkan private key selesai, disarankan mengganti dompet; jangan menempel private key di lingkungan yang tidak dipercaya.
{% endhint %}

### 4. Periksa biaya dan konfirmasi migrasi

Setelah memastikan alamat penerima dan aset yang dicentang, klik tombol migrasi dan konfirmasi tanda tangan di dompet. Biaya jaringan aktual bisa sedikit berfluktuasi; ikuti hasil on-chain.

<figure><img src="../../.gitbook/assets/en-solwal-migrate-receive.png" alt="Alamat penerima dan biaya"><figcaption><p>Alamat penerima, ringkasan, dan biaya; tanda tangan setelah Connect</p></figcaption></figure>

## Hasil dan catatan

* Migrasi berhasil jika aset terkait terlihat masuk di alamat tujuan pada [Solscan](https://solscan.io).
* Biaya mengikuti petunjuk bawah halaman (sekitar 0,001 SOL/dompet; ATA baru penerima sekitar 0,00204 SOL/buah, dibayar pengirim).
* Migrasi hanya memindahkan aset dan tidak mengubah otorisasi kontrak token; juga tidak menutup akun kosong atau mengembalikan rent. Untuk memulihkan rent, gunakan [tarik rent](rent-withdrawal.md).

## FAQ

### Q: Apakah migrasi memengaruhi otorisasi token atau hak airdrop?

**A:** Umumnya tidak. Hanya memindahkan kepemilikan ke alamat baru; konfigurasi kontrak dan otorisasi tidak berubah. Selama belum dibakar/belum dijual, hak terkait kepemilikan tetap mengikuti alamat.

### Q: Mengapa perkiraan biaya dan aktual berbeda?

**A:** Penerima yang belum punya akun token membayar sewa tambahan; biaya jaringan juga berfluktuasi. Ikuti hasil setelah transaksi.

### Q: Apakah sekalian bisa menutup akun kosong dan mengambil rent?

**A:** Alat ini tidak menutup akun kosong. Gunakan halaman tarik rent.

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
