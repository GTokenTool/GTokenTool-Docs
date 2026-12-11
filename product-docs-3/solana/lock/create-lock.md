---
description: Mengunci SPL / Token-2022 atau LP di Solana sampai waktu tertentu; biaya pembuatan 0,02 SOL, pengambilan saat jatuh tempo 0,0001 SOL.
---

# Membuat kunci

Alat **buat kunci** GTokenTool memindahkan sejumlah token SPL atau Token-2022 (termasuk LP) ke akun kunci khusus sampai waktu buka yang Anda tetapkan. Selama masa kunci tidak bisa diambil lebih awal; ini **time lock**, bukan perlindungan harga.

Biaya layanan platform: **buat 0,02 SOL / transaksi** (halaman: `Biaya: 0,02 SOL`), ditambah biaya jaringan dan sewa akun kunci. Saat mengambil di **manajemen kunci** setelah jatuh tempo, dikenakan lagi **0,0001 SOL** + biaya jaringan.

{% hint style="info" %}
Pohon dokumentasi saat ini hanya memuat satu halaman "Membuat kunci". Artikel ini menjelaskan dua langkah: **buat kunci** dan **manajemen kunci**; pintu masuk manajemen kunci: https://sol.gtokentool.com/zh-CN/locks/managementLock
{% endhint %}

## Persiapan

1. Dompet Solana ([Cara memasang dompet Phantom](https://docs.gtokentool.com/solana/auxiliary-tutorial/phantom-wallet-installation)), jaringan **Solana Mainnet**.
2. Token atau LP yang akan dikunci, dengan **0,02 SOL** + sewa + biaya jaringan.
3. Tentukan nama kunci (ditulis ke metadata on-chain) dan **tanggal buka di masa depan** (ditampilkan menurut waktu lokal browser).
4. Pastikan Anda menerima: sebelum jatuh tempo **tidak bisa** dibatalkan, diperpendek, atau diambil lebih awal; pembukaan bersifat **sekali penuh**, bukan rilis harian.

## Langkah operasi

### A. Membuat kunci

### 1. Buka halaman buat kunci dan hubungkan dompet

Buka halaman: [https://sol.gtokentool.com/zh-CN/locks/createLock](https://sol.gtokentool.com/zh-CN/locks/createLock)

Pastikan Mandarin dan **Solana Mainnet**, klik "Connect".

<figure><img src="../../.gitbook/assets/en-solliq-lock-create.png" alt="Formulir buat kunci kosong"><figcaption><p>Buat kunci (belum terhubung / biaya: 0,02 SOL)</p></figcaption></figure>

### 2. Pilih token atau LP

Di "Token atau LP" pilih dari daftar, atau tempel alamat mint. Pastikan saldo tersedia sebelum mengisi jumlah.

### 3. Isi nama kunci, jumlah kunci, dan tanggal buka

* **Nama kunci**: memudahkan identifikasi nanti di manajemen kunci dan catatan on-chain.
* **Jumlah kunci**: isi jumlah token; bisa memakai pintasan **25% / 50% / 75% / 100%**, jangan melebihi saldo.
* **Tanggal buka**: pilih tanggal dan waktu di masa depan; sebelum jatuh tempo tidak bisa diambil.

{% hint style="warning" %}
Periksa waktu buka dalam zona waktu lokal Anda. Kunci tidak bisa diperpendek atau dibatalkan; sebelum operasi, periksa lagi jumlah dan jenis aset (token vs LP).
{% endhint %}

### 4. Tanda tangani deploy

Setelah memastikan baris biaya **Biaya: 0,02 SOL**, kirim dan bayar biaya layanan, biaya jaringan, dan sewa di dompet. Token/LP masuk ke akun kunci. Simpan signature transaksi.

### B. Manajemen kunci (ambil saat jatuh tempo)

### 5. Buka manajemen kunci dan hubungkan dompet pembuat **yang sama**

Buka halaman: [https://sol.gtokentool.com/zh-CN/locks/managementLock](https://sol.gtokentool.com/zh-CN/locks/managementLock)

<figure><img src="../../.gitbook/assets/en-solliq-lock-manage.png" alt="Daftar manajemen kunci kosong"><figcaption><p>Manajemen kunci (hubungkan dompet / biaya: gratis)</p></figcaption></figure>

Dompet lain tidak akan melihat catatan yang sama. Melihat dan memfilter **gratis**; status umumnya terkunci / bisa diambil / sudah diambil.

### 6. Cari kunci tujuan

Cari berdasarkan alamat token atau LP, filter berdasarkan kunci token, kunci LP, dan status. Periksa jumlah kunci dan tanggal buka; hanya saat status "bisa diambil" aset bisa diambil — jatuh tempo tidak otomatis mengembalikan aset ke dompet.

### 7. Ambil setelah jatuh tempo

Klik ambil dan konfirmasi di dompet. Transfer pengambilan dikenakan **0,0001 SOL** + biaya jaringan. Aset kembali ke dompet penerima terkait kunci; simpan signature transaksi baru dan refresh daftar untuk memastikan status menjadi sudah diambil.

## Hasil dan catatan

* Yang bisa dikunci: SPL / Token-2022 apa pun di dompet, **termasuk LP** (mengunci LP membuktikan pool tidak bisa ditarik sebelum jatuh tempo).
* Aturan pembukaan: cliff sekali penuh, bukan vesting linear.
* Transaksi gagal tidak memungut biaya layanan pembuatan (ikuti halaman dan hasil on-chain).
* Jika tujuannya melepaskan hak tarik pool permanen, bukan membuka terjadwal, gunakan [bakar likuiditas](../liquidity-management/burn-liquidity.md).

## FAQ

### Q: Apakah bisa diambil sebelum jatuh tempo?

**A:** Tidak. Kunci juga tidak bisa dibatalkan atau diperpendek.

### Q: Apakah pembukaan dirilis bertahap?

**A:** Tidak. Setelah waktunya tiba, seluruhnya dibuka sekali.

### Q: Apakah LP bisa dikunci?

**A:** Bisa. LP dikunci dengan alur SPL biasa.

### Q: Berapa biayanya?

**A:** Buat **0,02 SOL** + sewa dan biaya jaringan; ambil **0,0001 SOL** + biaya jaringan.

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
