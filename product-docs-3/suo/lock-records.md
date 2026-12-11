---
description: "Melihat kunci token dan kunci LP yang pernah dibuat dompet: buka kunci, perpanjang, dan tambah jumlah kunci."
---

# Riwayat kunci: buka, perpanjang, tambah

Setelah dibuat, kunci token dan kunci LP masuk ke "Riwayat kunci saya". Halaman ini merangkum semua catatan yang Anda buat berdasarkan dompet; jumlah kunci, jumlah yang sudah dibuka, waktu buka, dan status dibaca langsung dari kontrak on-chain.

## Persiapan

1. Satu dompet EVM ([Cara memasang dompet MetaMask](../fu-zhu-xin-xi/metamask-installation.md)).
2. Hubungkan dompet yang dipakai saat membuat kunci dan beralih ke jaringan terkait.
3. Catatan kunci dihitung per dompet dan per chain; berganti dompet atau jaringan membuat catatan tidak terlihat.

## Langkah operasi

### 1. Buka halaman dan hubungkan dompet

Buka [https://www.gtokentool.com/lockrecords?chainId=56](https://www.gtokentool.com/lockrecords?chainId=56), hubungkan dompet yang dipakai saat membuat kunci, dan pilih jaringan terkait.

<figure><img src="../.gitbook/assets/en-lock2-records-2026-12.png" alt=""><figcaption><p>Riwayat kunci saya: kunci token dan kunci LP tercantum bersama</p></figcaption></figure>

Daftar menampilkan kunci token dan kunci LP sekaligus, termasuk nomor catatan, jenis, alamat token atau LP, nama kunci, jumlah kunci, jumlah yang sudah dibuka, waktu buka, dan status.

Jika daftar kosong, pastikan dompet yang terhubung adalah dompet saat membuat kunci dan jaringan di kanan atas juga benar.

### 2. Cari catatan

Masukkan alamat token atau alamat LP lengkap di kotak pencarian, klik `Cari` untuk melihat catatan kunci satu token atau LP tertentu. Klik `Kembali ke semua` untuk mengembalikan daftar lengkap.

### 3. Buka kunci

Setelah waktu buka tiba, status catatan berubah menjadi bisa dibuka. Klik `Buka` di baris tersebut dan konfirmasi transaksi di dompet; token atau LP yang dikunci kembali ke dompet saat ini.

Sebelum jatuh tempo, pintu masuk buka tidak muncul, dan kontrak tidak mendukung pembukaan lebih awal.

### 4. Perpanjang durasi

<figure><img src="../.gitbook/assets/en-lock-records-extend.png" alt=""><figcaption><p>Klik "Tambah durasi kunci" lalu isi waktu buka yang lebih lambat</p></figcaption></figure>

Klik `Tambah durasi kunci` di sisi kanan catatan, lalu pilih waktu yang lebih lambat dari waktu buka saat ini. Setelah dikonfirmasi, jumlah kunci tetap dan hanya waktu buka yang dimundurkan.

### 5. Tambah jumlah kunci

Klik `Tambah jumlah kunci` di sisi kanan catatan, lalu isi total jumlah kunci setelah penambahan. Selisihnya perlu diotorisasi lebih dulu, lalu eksekusi penambahan. Setelah dikonfirmasi, waktu buka tetap dan hanya jumlah kunci yang bertambah.

Kontrak hanya mendukung penambahan, bukan pengurangan; jumlah yang lebih kecil dari kunci saat ini akan ditolak.

## Hasil dan catatan

* Setelah kunci token dibuka, token kembali ke dompet dan bisa ditransfer atau diperdagangkan normal.
* Setelah kunci LP dibuka, yang kembali adalah token LP; untuk menarik pool tetap perlu operasi di DEX terkait.
* Perpanjangan dan penambahan hanya bisa menambah, tidak bisa membuka lebih awal atau mengurangi jumlah kunci.
* Setiap langkah memerlukan gas; status dan jumlah catatan mengikuti pembacaan kontrak on-chain.

## FAQ

### Q: Mengapa token yang saya kunci tidak ada di daftar?

**A:** Pastikan dompet yang terhubung adalah dompet saat membuat kunci dan jaringan yang dipilih benar. Catatan kunci dihitung per dompet dan per chain; berganti dompet atau jaringan membuatnya tidak terlihat.

### Q: Apakah bisa membuka lebih awal?

**A:** Tidak. Waktu buka tertulis di kontrak kunci; sebelum jatuh tempo tidak bisa diambil lebih awal.

### Q: Apakah bisa langsung menjual setelah membuka kunci?

**A:** Setelah kunci token dibuka, token kembali ke dompet dan bisa ditransfer atau diperdagangkan normal; setelah kunci LP dibuka, yang kembali adalah token LP, dan penarikan pool tetap perlu dilakukan di DEX terkait.

### Q: Apakah jumlah kunci bisa dikurangi?

**A:** Tidak. Kontrak kunci hanya mendukung penambahan, bukan pengurangan; perpanjangan juga hanya bisa ke waktu yang lebih lambat.

### Q: Bagaimana membuktikan likuiditas terkunci kepada komunitas?

**A:** Bagikan alamat kontrak kunci atau hash transaksi ke komunitas; waktu buka dan jumlah kunci bisa diperiksa publik di block explorer.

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
