---
description: Mengirim token LP ke alamat black hole, membakar likuiditas tersebut secara permanen.
---

# TON: membakar likuiditas

Alat bakar likuiditas dipakai untuk mengirim token LP STON.fi di dompet ke alamat black hole dan menghapusnya dari peredaran secara permanen. Setelah dibakar, tidak ada yang bisa menebus LP tersebut; likuiditas terkait di pool terkunci permanen. Ini operasi **tidak dapat dibatalkan**.

Biaya layanan platform **2 TON/operasi dompet**, gas on-chain terpisah; mendukung dompet terhubung dan impor private key/seed phrase untuk tanda tangan lokal.

## Persiapan

1. Dompet yang memegang LP, atau private key/seed phrase yang akan diimpor.
2. Pastikan LP tersebut tidak perlu ditebus lagi; setelah dibakar tidak bisa dipulihkan.
3. Biaya layanan 2 TON/operasi dompet, gas on-chain terpisah.
4. Disarankan mencoba dengan sedikit LP dulu, pastikan operasi dan petunjuk halaman benar.

## Langkah operasi

### 1. Buka halaman bakar likuiditas

Buka halaman: [https://ton.gtokentool.com/fluidity/burn](https://ton.gtokentool.com/fluidity/burn)

Di atas halaman pilih mode operasi:

* **Operasi dompet**: memakai dompet terhubung; satu tanda tangan per langkah;
* **Operasi private key**: impor private key atau seed phrase; tanda tangan lokal.

<figure><img src="../.gitbook/assets/ton-liq-burn-open-2026-12.png" alt="Bakar likuiditas"><figcaption><p>Halaman bakar likuiditas</p></figcaption></figure>

### 2. Temukan dan pilih posisi LP

Setelah menghubungkan atau mengimpor dompet, klik "Refresh"; halaman menampilkan pool, saldo LP, dan porsi di "Likuiditas saya". Setelah memastikan pool, klik "Pilih".

<figure><img src="../.gitbook/assets/ton-liq-burn-list-2026-12.png" alt="Posisi LP"><figcaption><p>Kotak merah: pilih posisi LP yang akan dibakar</p></figcaption></figure>

### 3. Masukkan jumlah bakar dan konfirmasi sifat permanen

Pilih 25%, 50%, 75%, 100%, atau masukkan jumlah LP kustom. Halaman menampilkan LP yang akan dibakar, nilai yang dikunci permanen, dan peringatan "pembakaran mengirim LP ke alamat black hole; tidak ada yang bisa mengambilnya kembali".

<figure><img src="../.gitbook/assets/ton-liq-burn-percent-2026-12.png" alt="Jumlah bakar"><figcaption><p>Kotak merah: pilih 100% atau masukkan jumlah; di bawahnya peringatan tidak dapat dibatalkan</p></figcaption></figure>

### 4. Tanda tangan pembakaran

Setelah memeriksa pool, jumlah LP, dan peringatan impermanent loss, klik "Bakar LP dari N dompet" dan konfirmasi transaksi di dompet. Setelah selesai, periksa di block explorer TON; saldo LP berkurang.

<figure><img src="../.gitbook/assets/ton-liq-burn-submit-2026-12.png" alt="Tombol bakar"><figcaption><p>Kotak merah: periksa lalu klik "Bakar LP dari 1 dompet"</p></figcaption></figure>

## Hasil dan catatan

* Setelah transaksi berhasil, token LP dikirim ke alamat black hole; likuiditas tersebut tetap di pool secara permanen dan tidak bisa ditebus.
* Biaya layanan 2 TON/operasi dompet, gas on-chain terpisah; banyak dompet ditandatangani dan dihitung terpisah.
* Pembakaran tidak membakar token di pool, hanya membakar bukti LP terkait; aset di pool tetap ada, tetapi kendali atas porsi tersebut dilepas permanen.
* Pembakaran tidak dapat dibatalkan; periksa pool, jumlah LP, dan dampaknya sebelum tanda tangan.

## FAQ

### Q: Apakah membakar LP ikut membakar token di pool?

**A:** Tidak. Token tetap di pool, tetapi bukti LP atas porsi tersebut dibakar permanen, sehingga likuiditas itu tidak bisa ditebus lagi.

### Q: Apakah bisa dipulihkan setelah dibakar?

**A:** Tidak. LP dikirim ke alamat black hole dan tidak ada yang bisa mengambilnya; operasi tidak dapat dibatalkan.

### Q: Apa bedanya bakar dan hapus likuiditas?

**A:** Hapus likuiditas membakar LP dan menebus kedua aset; bakar likuiditas hanya membakar LP dan mengunci likuiditas terkait permanen di pool.

### Q: Berapa biaya bakarnya?

**A:** Biaya layanan platform 2 TON/operasi dompet, gas on-chain terpisah, mengikuti halaman konfirmasi dompet.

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
