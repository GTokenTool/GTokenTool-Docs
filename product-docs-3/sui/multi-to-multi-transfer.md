---
description: "Transfer banyak ke banyak Sui: dompet pengirim dan alamat penerima dikombinasikan bebas."
---

# Sui: transfer banyak ke banyak

Mode "transfer banyak ke banyak" pada distribusi massal GTokenTool mendukung **kombinasi bebas beberapa dompet pengirim dan beberapa alamat penerima**: nominal seragam, nominal kustom per alamat penerima, atau setiap dompet pengirim mengirim seluruh saldo tersedia. Cocok untuk proyek yang mengelola beberapa batch dompet dan alamat sekaligus.

Biaya layanan mengikuti halaman, gas jaringan terpisah.

## Tutorial video

{% embed url="https://www.youtube.com/watch?v=DC1uqo8N6UU" %}

## Persiapan

1. Pasang dompet Sui Wallet (kini Slush): [Tutorial memasang dan memakai dompet Sui Wallet](sui-wallet-qian-bao-an-zhuang-shi-yong-jiao-cheng.md).
2. Private key dompet pengirim (satu per baris, hanya private key Sui Ed25519).
3. Daftar alamat penerima (satu per baris, otomatis dihapus duplikatnya).
4. Setiap dompet pengirim menyisakan sedikit SUI untuk gas.

## Langkah operasi

### 1. Buka halaman banyak ke banyak

Transfer banyak ke banyak: [https://sui.gtokentool.com/zh-CN/batchTool/batchTransfer/manyToMany](https://sui.gtokentool.com/zh-CN/batchTool/batchTransfer/manyToMany)

Pastikan jaringan "Mainnet" di kanan atas; bisa juga beralih dari "Modul ini" di kanan. Halaman berjalan dalam tiga langkah "Persiapan → Konfirmasi → Kirim massal".

<figure><img src="../.gitbook/assets/en-sui3-sui-header.png" alt="Hubungkan dompet di kanan atas"><figcaption><p>Pastikan mainnet di kanan atas dan klik "Hubungkan dompet"</p></figcaption></figure>

### 2. Pilih token dan mode nominal

* **Token**: pilih SUI atau token tertentu yang akan dikirim;
* **Mode nominal**:
  * **Nominal tetap**: setiap alamat penerima mendapat jumlah sama;
  * **Nominal kustom**: atur jumlah untuk setiap alamat penerima;
  * **Gunakan seluruh saldo**: seluruh saldo tersedia dompet pengirim dikirim.

### 3. Isi dompet pengirim dan alamat penerima

* **Dompet pengirim (private key)**: tempel satu private key per baris, atau unggah file; hanya private key Sui Ed25519;
* **Alamat penerima**: satu alamat per baris, atau unggah file; alamat otomatis dihapus duplikatnya.

<figure><img src="../.gitbook/assets/en-sui3-multisender-setup.png" alt="Pengaturan banyak ke banyak"><figcaption><p>Mode nominal, dompet pengirim, dan alamat penerima</p></figcaption></figure>

<figure><img src="../.gitbook/assets/en-sui3-multisender-amounts.png" alt="Jumlah dan kirim"><figcaption><p>Jumlah per alamat penerima, cek saldo, dan pemetaan kirim-terima</p></figcaption></figure>

### 4. Atur jumlah setiap alamat penerima

Isi jumlah yang dikirim dompet pengirim ke setiap alamat penerima di "Jumlah per alamat penerima" (mode nominal tetap).

### 5. Cek saldo dan kirim

Klik "Cek saldo" untuk memeriksa saldo dompet pengirim dan rincian kirim-terima; setelah yakin, masuk "Konfirmasi → Kirim massal" dan konfirmasi satu per satu di dompet.

## Hasil dan catatan

* Setelah terkirim, bisa diperiksa satu per satu di Suiscan; halaman menampilkan pemetaan kirim-terima dan hasil.
* Private key hanya dipakai di browser ini untuk tanda tangan lokal dan tidak diunggah; ekspor dan cadangkan sebelum mulai.
* Jika saldo dompet pengirim tidak cukup untuk gas, transaksi dompet tersebut bisa gagal; tambahkan saldo lalu coba lagi.
* Biaya layanan dan cara pengemasan mengikuti halaman, gas jaringan terpisah.

## FAQ

### Q: Apakah jumlah dompet pengirim dan alamat penerima harus sama?

**A:** Tidak. Keduanya bisa dikombinasikan bebas; hubungan pengiriman ditentukan mode nominal dan "Jumlah per alamat penerima".

### Q: Format private key apa yang didukung?

**A:** Hanya private key Sui Ed25519 (satu per baris), bisa diekspor dari dompet lalu ditempel atau diunggah.

### Q: Apakah alamat bisa duplikat?

**A:** Alamat penerima otomatis dihapus duplikatnya; saat mengisi tidak perlu menanganinya manual.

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
