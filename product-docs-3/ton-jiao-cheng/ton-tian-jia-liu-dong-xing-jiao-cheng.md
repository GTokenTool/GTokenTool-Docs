---
description: Menambah likuiditas ke pool STON.fi yang sudah ada; sisi lain dicocokkan otomatis sesuai rasio pool.
---

# TON: menambah likuiditas

Alat tambah likuiditas dipakai untuk menambah ke pool STON.fi yang **sudah ada**: pilih pasangan trading, masukkan jumlah salah satu sisi, halaman otomatis mencocokkan sisi lain sesuai rasio pool saat ini, lalu konfirmasi untuk memperoleh LP. Cocok untuk menambah posisi setelah pool dibuat.

Biaya layanan platform **2 TON/operasi dompet**, gas on-chain terpisah; mendukung dompet terhubung dan impor private key/seed phrase untuk tanda tangan lokal.

## Persiapan

1. Dompet Tonkeeper ([Cara memasang dompet Tonkeeper](https://docs.gtokentool.com/ton-jiao-cheng/tonkeeper-qian-bao-an-zhuang-jiao-cheng)), atau private key/seed phrase yang akan diimpor.
2. Pool tujuan sudah ada, dan Anda tahu pasangan trading yang akan ditambah (misalnya TON / USD₮).
3. TON dan Jetton terkait cukup di dompet; siapkan kedua sisi sesuai rasio pool.
4. Biaya layanan 2 TON/operasi dompet, gas on-chain terpisah.

## Langkah operasi

### 1. Buka halaman tambah likuiditas

Buka halaman: [https://ton.gtokentool.com/fluidity/add](https://ton.gtokentool.com/fluidity/add)

<figure><img src="../.gitbook/assets/ton-liq-add-open-2026-12.png" alt="Tambah likuiditas"><figcaption><p>Halaman tambah likuiditas</p></figcaption></figure>

### 2. Pilih pasangan trading

Di "Pilih pasangan trading" pastikan token dasar dan koin acuan, lalu pilih pool STON.fi terkait.

<figure><img src="../.gitbook/assets/ton-liq-add-pair-2026-12.png" alt="Pilih pasangan trading"><figcaption><p>Kotak merah: pastikan pasangan TON / USD₮, dll.</p></figcaption></figure>

### 3. Atur jumlah setoran

Di "Atur jumlah setoran" isi jumlah salah satu sisi:

* **Hitung otomatis**: isi satu sisi; sisi lain dicocokkan otomatis sesuai rasio pool saat ini;
* **Input manual**: isi kedua sisi; jika rasio menyimpang jauh dari pool, halaman akan memberi tahu.

Setelah menambah pool, Anda memperoleh token LP sesuai porsi LP.

<figure><img src="../.gitbook/assets/ton-liq-add-amount-2026-12.png" alt="Atur jumlah setoran"><figcaption><p>Kotak merah: isi jumlah di sisi TON atau USD₮</p></figcaption></figure>

### 4. Periksa pratinjau transaksi

"Pratinjau transaksi" di kanan menampilkan jumlah kedua sisi, perkiraan LP, porsi LP setelah penambahan, slippage, biaya layanan, dan gas jaringan.

<figure><img src="../.gitbook/assets/ton-liq-add-preview-2026-12.png" alt="Pratinjau transaksi"><figcaption><p>Pratinjau: jumlah setoran, perkiraan LP, slippage, dan biaya layanan</p></figcaption></figure>

### 5. Tambah likuiditas

Klik "Tambah likuiditas" dan konfirmasi transaksi di dompet. Setelah on-chain, LP masuk ke dompet dan cadangan kedua sisi pool bertambah.

<figure><img src="../.gitbook/assets/ton-liq-add-submit-2026-12.png" alt="Tombol tambah likuiditas"><figcaption><p>Kotak merah: setelah dompet terhubung klik "Tambah likuiditas"</p></figcaption></figure>

## Hasil dan catatan

* Penambahan selesai jika setelah konfirmasi dompet halaman menampilkan transaksi berhasil dan jumlah LP; bisa diperiksa di STON.fi atau block explorer TON.
* Kedua aset dicocokkan sesuai rasio pool saat ini; jika hanya mengisi satu sisi, sisi lain dihitung otomatis.
* Biaya layanan 2 TON/operasi dompet, gas on-chain terpisah; ikuti halaman dan konfirmasi dompet.
* Nilai LP berubah mengikuti rasio aset di pool, termasuk impermanent loss; pendapatan biaya tercermin pada nilai LP.

## FAQ

### Q: Apakah nilai kedua sisi harus sama?

**A:** Halaman mencocokkan sisi lain sesuai rasio pool saat ini agar nilai kedua sisi kira-kira sama; jika input manual menyimpang jauh, halaman memberi tahu.

### Q: Berapa biaya layanan menambah likuiditas?

**A:** Biaya layanan platform 2 TON/operasi dompet, gas on-chain terpisah, mengikuti halaman konfirmasi dompet.

### Q: Bagaimana menarik setelah menambah pool?

**A:** Gunakan [TON: menghapus likuiditas](https://docs.gtokentool.com/ton-jiao-cheng/ton-yi-chu-liu-dong-xing-jiao-cheng), pilih posisi LP dan proporsi penarikan untuk menebus kedua aset.

### Q: Dari mana pendapatannya?

**A:** Dari biaya transaksi pool, tercermin pada pertumbuhan nilai token LP; halaman tidak menampilkan pendapatan harian terpisah.

### Q: Apakah bisa menambah pool ke banyak dompet?

**A:** Bisa. Halaman mendukung operasi dompet dan private key; jika mengimpor banyak dompet, setiap dompet ditandatangani dan dihitung biayanya terpisah.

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
