---
description: "Transfer relay Sui: relay melalui banyak dompet baru untuk menyembunyikan jalur dana on-chain."
---

# Sui: transfer relay

Mode "transfer relay" pada distribusi massal GTokenTool memindahkan SUI dari dompet sumber melalui **banyak dompet baru bertingkat** hingga alamat penerima akhir, agar alamat akhir tidak langsung terkait dengan alamat sumber. Relay hanya mendukung SUI; jumlah lompatan bisa diatur 1–500.

Biaya layanan dihitung dari alamat relay dan jumlah lompatan (contoh halaman: setiap 100 alamat relay sekitar 10 SUI); setiap lompatan juga perlu cadangan gas jaringan; jumlah diterima lebih kecil dari jumlah input, mengikuti perkiraan halaman.

## Tutorial video

{% embed url="https://www.youtube.com/watch?v=DC1uqo8N6UU" %}

## Persiapan

1. Pasang dompet Sui Wallet (kini Slush): [Tutorial memasang dan memakai dompet Sui Wallet](sui-wallet-qian-bao-an-zhuang-shi-yong-jiao-cheng.md).
2. Dompet sumber (terhubung), atau private key dompet sumber.
3. SUI cukup: nominal + biaya layanan + gas per lompatan.
4. Alamat penerima akhir.

## Langkah operasi

### 1. Buka halaman transfer relay

Transfer relay: [https://sui.gtokentool.com/zh-CN/batchTool/batchTransfer/relay](https://sui.gtokentool.com/zh-CN/batchTool/batchTransfer/relay)

Pastikan jaringan "Mainnet" di kanan atas; bisa juga beralih dari "Modul ini" di kanan. Halaman berjalan dalam tiga langkah "Buat → Periksa → Relay".

<figure><img src="../.gitbook/assets/en-sui3-sui-header.png" alt="Hubungkan dompet di kanan atas"><figcaption><p>Pastikan mainnet di kanan atas dan klik "Hubungkan dompet"</p></figcaption></figure>

### 2. Pilih sumber dan token

* **Sumber**: pilih "Dompet" (dompet terhubung) atau "Private key";
* **Token**: relay hanya mendukung SUI.

### 3. Isi nominal dan jumlah lompatan

* **Nominal**: jumlah yang masuk ke dompet relay pertama;
* **Jumlah lompatan**: pilihan 10 / 50 / 100 / 200 / 500, atau kustom (1–500). Semakin banyak, semakin lama dan semakin tinggi gas.

### 4. Isi alamat penerima akhir dan lihat perkiraan

Masukkan alamat penerima akhir (alamat akhir yang menerima sisa SUI); halaman menampilkan perkiraan:

<figure><img src="../.gitbook/assets/en-sui3-relay-settings.png" alt="Pengaturan relay dan perkiraan"><figcaption><p>Pengaturan relay: sumber, nominal, jumlah, alamat penerima, dan perkiraan</p></figcaption></figure>

* **Biaya layanan**: dihitung dari alamat relay dan jumlah lompatan;
* **Potongan gas**: sesuai gas on-chain aktual;
* **Perkiraan jumlah diterima tertinggi**: jumlah diterima setelah gas aktual setiap relay dipotong.

### 5. Buat alamat relay dan relay bertingkat

Klik "Buat alamat relay"; browser membuat dompet relay bertingkat secara lokal. Sebelum mulai transfer, ekspor dan simpan private key dompet relay dengan baik; lalu tanda tangani bertahap sesuai petunjuk halaman.

## Hasil dan catatan

* Setiap lompatan relay memotong gas aktual, sehingga jumlah diterima lebih kecil dari input; semakin banyak lompatan, semakin tinggi gas.
* Dompet relay dibuat lokal; pastikan mengekspor dan menyimpan private key sebelum mulai, jika tidak tidak bisa dipulihkan.
* Biaya layanan dihitung dari alamat relay dan jumlah lompatan (contoh: setiap 100 alamat relay sekitar 10 SUI), mengikuti perkiraan halaman.
* Hanya mendukung SUI; saldo dompet sumber kurang bisa membuat proses gagal di tengah.

## FAQ

### Q: Bagaimana biaya relay?

**A:** Dihitung dari alamat relay dan jumlah lompatan (setiap 100 alamat relay sekitar 10 SUI); setiap lompatan juga perlu cadangan gas jaringan; jumlah akhir lebih kecil dari input.

### Q: Apakah private key dompet relay perlu disimpan?

**A:** Perlu. Dompet relay dibuat lokal di browser; ekspor dan simpan dengan baik sebelum mulai.

### Q: Apakah jumlah lompatan bisa diubah?

**A:** Bisa, mendukung 1–500 lompatan; semakin banyak, semakin lama dan semakin tinggi gas.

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
