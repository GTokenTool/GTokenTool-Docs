---
description: "Token dividen pemegang: pajak transaksi ditukar menjadi koin dividen dan dibagikan sesuai kepemilikan, biaya deploy BSC 0,05 BNB"
---

# Token dividen pemegang

Token dividen pemegang menukar sebagian biaya beli dan jual menjadi koin dividen yang ditentukan, lalu membagikannya sesuai bobot kepemilikan kepada pemegang yang memenuhi syarat minimum. Semakin banyak dan semakin lama dipegang, semakin besar bagian dividennya.

## Tutorial video

{% embed url="https://youtu.be/iSrT1XM9Aco" %}

Dividen berasal dari transaksi nyata — volume transaksi menentukan besarnya. Logika kontraknya lebih kompleks daripada token standar dan gas transaksinya lebih tinggi.

## Persiapan

1. Satu dompet EVM: MetaMask atau dompet ekstensi browser apa pun yang mendukung jaringan tujuan. Langkah pemasangan ada di [Cara memasang dompet MetaMask](../fu-zhu-xin-xi/metamask-installation.md).
2. Biaya: biaya deploy platform token dividen pemegang di BSC adalah **0,05 BNB**; jaringan lain mengikuti halaman pembuatan. Gas on-chain dibayar terpisah.
3. Informasi token: nama, simbol, desimal (default 18), dan total supply. Desimal dan total supply tidak bisa diubah setelah on-chain.
4. Dompet marketing: alamat penerima pajak marketing; klik "Pakai dompet saat ini" untuk mengisi cepat.
5. Pengaturan dividen: bursa/rute, koin base pool, dan koin dividen. Gunakan ERC-20 standar tanpa pajak untuk koin base pool dan koin dividen.

## Langkah operasi

### 1. Pilih jaringan dan hubungkan dompet

Buka halaman penerbitan [https://www.gtokentool.com/tokenfactory?chainId=56](https://www.gtokentool.com/tokenfactory?chainId=56), pilih jaringan di menu atas, klik "Hubungkan dompet" di kanan atas, lalu pilih **Injected** (dompet ekstensi browser seperti MetaMask).

<figure><img src="../.gitbook/assets/en-bsc-network-2026-12.png" alt=""><figcaption><p>Pilih jaringan di menu jaringan bagian atas</p></figcaption></figure>

<figure><img src="../.gitbook/assets/en-bsc-connect-2026-12.png" alt=""><figcaption><p>Pilih Injected saat menghubungkan dompet</p></figcaption></figure>

### 2. Pilih dividen pemegang dan isi informasi dasar

Di "Pilih jenis token" klik **Dividen pemegang**, lalu isi nama token, simbol, desimal, total supply, dan alamat dompet marketing.

<figure><img src="../.gitbook/assets/en-holder-form1-2026-12.png" alt=""><figcaption><p>Pilih dividen pemegang dan isi informasi dasar</p></figcaption></figure>

### 3. Isi pasangan trading dan pengaturan dividen

Di "Pasangan trading dan dividen", pilih bursa/rute, koin base pool, dan koin dividen. Koin dividen adalah token yang akan dibagikan ke pemegang, misalnya BNB atau stablecoin.

Di "Opsi fitur", buka "Pengaturan biaya beli/jual" dan atur pajak beli/jual serta rasio dividen; detail seperti ambang dividen diisi di pengaturan yang terbuka. Untuk token dividen, setelah biaya dinyalakan, biaya dividen beli dan jual tidak boleh sama-sama 0, karena dividen tidak akan terbentuk.

<figure><img src="../.gitbook/assets/en-holder-form2-2026-12.png" alt=""><figcaption><p>Pilih koin dividen dan atur biaya</p></figcaption></figure>

### 4. Periksa biaya lalu deploy

Pastikan "Biaya layanan deploy platform kali ini" **0,05 BNB**, dan biaya jaringan dompet dihitung terpisah. Klik "Buat token", periksa jaringan, biaya platform, dan gas di dompet, konfirmasi transaksi, lalu tunggu on-chain.

<figure><img src="../.gitbook/assets/en-holder-fee-2026-12.png" alt=""><figcaption><p>Periksa biaya platform lalu klik "Buat token"</p></figcaption></figure>

### 5. Setelah deploy selesai

Halaman menampilkan alamat kontrak dan pintu masuk "Manajemen token". Agar token bisa diperdagangkan, tambahkan likuiditas lewat alat pembuatan pool; dividen baru muncul setelah ada volume transaksi.

## Hasil dan catatan

* Dividen dibagikan berdasarkan bobot kepemilikan; alamat yang belum memenuhi syarat minimum tidak mendapat dividen.
* Dividen berasal dari biaya beli/jual; jika volume transaksi rendah, dividennya sedikit.
* Biaya yang tidak terdistribusi atau gagal ditukar akan kembali ke dompet marketing.
* Default hanya transaksi DEX yang dikenai pajak; jika biaya transfer dinyalakan, transfer antar-dompet juga dikenai.
* Kontrak jenis dividen ber-gas lebih tinggi, sehingga tidak cocok untuk transaksi sering di chain ber-gas mahal.

## FAQ

### Q: Bagaimana cara mendapat dividen?

**A:** Pegang token dan penuhi syarat minimum kepemilikan yang diatur di halaman; setelah transaksi menghasilkan biaya, dividen dibagikan otomatis sesuai bobot kepemilikan.

### Q: Apakah koin dividen bisa diganti?

**A:** Koin dividen dipilih saat deploy; setelah itu, item yang bisa diubah mengikuti kontrak dan konsol.

### Q: Mengapa tidak ada dividen?

**A:** Pastikan token memiliki volume transaksi nyata, biaya dividen tidak diatur 0, dan kepemilikan Anda memenuhi syarat minimum.

### Q: Apakah token langsung bisa diperdagangkan setelah terbit?

**A:** Belum. Tambahkan likuiditas lewat alat pembuatan pool terlebih dahulu agar token bisa diperdagangkan.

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

