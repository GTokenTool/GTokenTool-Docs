---
description: Membuat alamat dan private key Solana secara massal di perangkat lokal, bisa diekspor ke Excel, tanpa biaya layanan.
---

# Solana: membuat alamat dompet massal

Alat **buat dompet massal** GTokenTool membuat banyak alamat dan private key Solana di browser lokal: isi jumlah lalu klik "Buat dompet", kemudian bisa "Ekspor Excel". Cocok untuk matriks alamat sementara, distribusi airdrop, dan sejenisnya.

Biaya layanan platform **tidak ada**. Seluruh proses pembuatan dilakukan lokal; platform tidak bisa memperoleh seed phrase atau private key.

## Tutorial video

{% embed url="https://www.youtube.com/watch?v=7WbdDzfv_20" %}

## Persiapan

1. Cukup satu komputer atau browser ponsel (alat ini **tidak perlu menghubungkan dompet**).
2. Setelah dibuat, segera ekspor dan cadangkan dengan baik; disarankan hanya sebagai dompet sementara, jangan menyimpan aset utama.
3. Pilih jaringan **Solana Mainnet**. Tangkapan layar demo mungkin menampilkan "Connect" tanpa benar-benar terhubung; alat ini sendiri tidak memerlukan koneksi.

## Langkah operasi

### 1. Buka halaman buat dompet massal

Buka halaman: [https://sol.gtokentool.com/zh-CN/walletManagement/batchCreateWallet](https://sol.gtokentool.com/zh-CN/walletManagement/batchCreateWallet)

Pastikan bahasa Mandarin dan jaringan **Solana Mainnet** di kanan atas. Halaman menjelaskan: proses pembuatan dompet sepenuhnya dilakukan di komputer lokal.

<figure><img src="../../.gitbook/assets/01-batch-create-wallet-form.png" alt="Formulir buat dompet massal"><figcaption><p>Buat alamat dompet SOL massal (masukkan jumlah / buat dompet / ekspor Excel)</p></figcaption></figure>

### 2. Masukkan jumlah dan buat

Isi jumlah dompet yang akan dibuat di "Masukkan jumlah", lalu klik "Buat dompet". Halaman menampilkan alamat dan private key (base58).

{% hint style="warning" %}
Hasil pembuatan berisi private key. Jangan menangkap layar dan menyebarkannya, dan jangan beroperasi di perangkat yang tidak dipercaya. Segera ekspor cadangan setelah selesai.
{% endhint %}

### 3. Ekspor Excel dan cadangkan

Klik "Ekspor Excel" untuk menyimpan alamat dan private key secara lokal. Pastikan file bisa dibuka normal sebelum menutup halaman.

{% hint style="info" %}
Private key dan pembuatan dilakukan lokal di frontend; platform tidak menyimpan private key Anda. Dompet yang dibuat disarankan hanya untuk penggunaan sementara, boleh dibuang setelah dipakai; jika akan dipakai jangka panjang, cadangkan sendiri dengan baik.
{% endhint %}

## Hasil dan catatan

* Pembuatan selesai jika halaman menampilkan alamat dan private key, dan Excel bisa dibuka untuk diperiksa.
* Biaya layanan tidak ada; operasi on-chain berikutnya tetap memerlukan SOL untuk biaya jaringan.
* Jangan memakai private key yang belum dicadangkan untuk menyimpan aset besar.

## FAQ

### Q: Apakah dompet yang dibuat membawa private key? Bagaimana mengekspornya?

**A:** Ya. Setiap dompet menghasilkan private key terkait; setelah dibuat klik "Ekspor Excel" untuk menyimpan.

### Q: Apakah private key diunggah ke platform?

**A:** Tidak. Pembuatan dan pemrosesan private key sepenuhnya di browser lokal; platform tidak mengunggah atau menyimpan private key.

### Q: Bisa dipakai menyimpan aset utama?

**A:** Tidak disarankan. Perlakukan sebagai dompet sementara; untuk jangka panjang, cadangkan private key/seed phrase secara offline dan pastikan cadangannya lengkap.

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
