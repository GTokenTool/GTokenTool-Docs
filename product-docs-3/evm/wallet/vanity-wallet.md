---
description: Memindai private key di browser lokal untuk menghasilkan dompet EVM biasa dengan akhiran mudah diingat seperti 8888.
---

# Dompet vanity

Dompet vanity terus membuat private key, menurunkan alamat, dan membandingkan sampai alamat memiliki awalan atau akhiran tertentu (akhiran 8888 paling umum), lalu berhenti. Hasilnya adalah dompet EVM biasa tanpa hak istimewa tambahan yang bisa langsung diimpor ke MetaMask.

## Persiapan

1. Halaman alat dompet EVM: [https://www.gtokentool.com/wallet/vanity?chainId=56](https://www.gtokentool.com/wallet/vanity?chainId=56).
2. Tentukan awalan atau akhiran. Heksadesimal hanya berisi `0-9` dan `a-f`, misalnya `8888`, `6666`, `abcd`.
3. Semakin banyak karakter, semakin lambat pemindaian: 3 karakter sekitar beberapa detik, 4 karakter sekitar setengah menit, 5 karakter bisa lebih dari sepuluh menit.

## Langkah operasi

### 1. Isi awalan atau akhiran

Buka halaman, isi karakter yang diinginkan di "Akhiran"; jika perlu awalan, isi "Awalan (opsional)" tanpa `0x`.

<figure><img src="../../.gitbook/assets/wallet-vanity-form.png" alt=""><figcaption><p>Isi awalan / akhiran lalu mulai pemindaian</p></figcaption></figure>

### 2. Mulai pemindaian

Klik `Mulai pindai`; browser akan terus membuat private key dan membandingkan alamat secara lokal. Selama pemindaian biarkan berjalan dan jangan tutup halaman.

### 3. Simpan alamat dan private key

Saat alamat yang cocok ditemukan, proses berhenti dan halaman menampilkan alamat serta private key. Klik `Salin private key` atau `Unduh cadangan` dan segera simpan secara offline.

<figure><img src="../../.gitbook/assets/wallet-vanity-result.png" alt=""><figcaption><p>Alamat dan private key ditampilkan setelah ditemukan</p></figcaption></figure>

## Hasil dan catatan

* Dompet vanity adalah dompet EVM biasa tanpa hak istimewa tambahan; hanya alamatnya yang mudah diingat dan dikenali.
* Private key hanya dibuat lokal dan tidak diunggah ke server; tetapi menyimpannya di perangkat ini berarti ada di perangkat ini.
* Jangan mengirim private key lewat aplikasi chat; bersihkan data browser setelah memakai komputer publik.
* Dompet vanity umumnya dipakai sebagai dompet bot atau dompet burner; untuk dana jangka panjang gunakan hardware wallet.

## FAQ

### Q: Apakah dompet vanity aman?

**A:** Private key dibuat lokal, sama seperti dompet yang Anda buat sendiri; ekspor dan simpan offline, lalu perlakukan sebagai hot wallet.

### Q: Berapa lama memindai akhiran 4 karakter?

**A:** Tergantung kombinasi karakter, bisa beberapa detik hingga puluhan menit. Setelah dimulai, biarkan berjalan dan jangan refresh berulang.

### Q: Apakah bisa dipakai sebagai dompet utama?

**A:** Bisa, tetapi dompet vanity umumnya dipakai untuk dompet bot atau saldo kecil; dana jangka panjang sebaiknya di hardware wallet.

### Q: Apakah bisa membuat beberapa sekaligus?

**A:** Bisa; gunakan "Membuat dompet massal" untuk menghasilkan sekumpulan alamat dan private key sekaligus.

## Terhubung dengan GTokenTool

* **Komunitas Telegram**: [klik untuk masuk grup resmi](https://t.me/gtokentool)
* **Twitter (X)**: [ikuti kami untuk kabar terbaru](https://x.com/gtokentool)
* **Dokumentasi resmi**: [buka dokumentasi GitBook](https://docs.gtokentool.com/)
* **Kode open source**: [kunjungi repositori GitHub](https://github.com/GTokenTool/GTokenTool-Docs)
* **Tutorial video**: [berlangganan kanal YouTube](https://www.youtube.com/@GTokenTool)

> **Peringatan risiko dan penafian**
>
> GTokenTool berhak mengubah, memodifikasi, atau membatalkan pengumuman ini kapan saja dengan alasan apa pun tanpa pemberitahuan sebelumnya.
>
> Informasi di atas hanya untuk referensi. GTokenTool tidak merekomendasikan atau menjamin aset virtual, produk, atau promosi apa pun di platform ini. Harga aset virtual sangat fluktuatif, dan investasi serta perdagangan aset virtual mengandung risiko besar. **Berinvestasilah dengan hati-hati.**
