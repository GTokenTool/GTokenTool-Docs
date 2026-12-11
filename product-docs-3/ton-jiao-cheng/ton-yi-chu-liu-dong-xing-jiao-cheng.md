---
description: Menarik likuiditas dari pool STON.fi dan menebus dua aset sesuai porsi LP.
---

# TON: menghapus likuiditas

Alat hapus likuiditas dipakai untuk menarik likuiditas dari pool STON.fi: pilih posisi LP di dompet, atur proporsi penarikan, dan setelah konfirmasi pool mengembalikan token dasar dan koin acuan sesuai porsi LP. Mendukung satu dompet dan impor banyak dompet untuk penarikan massal.

Biaya layanan platform **2 TON/operasi dompet**, gas on-chain terpisah.

## Persiapan

1. Dompet yang memegang LP, atau private key/seed phrase yang akan diimpor.
2. Pastikan pool dan jumlah LP yang akan ditarik; LP bisa dilihat di daftar token atau STON.fi.
3. Biaya layanan 2 TON/operasi dompet, gas on-chain terpisah.
4. Penarikan mengembalikan dua aset sesuai status pool saat eksekusi on-chain; jumlah aktual bisa sedikit berbeda dari pratinjau.

## Langkah operasi

### 1. Buka halaman hapus likuiditas

Buka halaman: [https://ton.gtokentool.com/fluidity/remove](https://ton.gtokentool.com/fluidity/remove)

Di atas halaman pilih mode operasi:

* **Operasi dompet**: memakai dompet terhubung; satu tanda tangan per langkah;
* **Operasi private key**: impor private key atau seed phrase, tanda tangan lokal; cocok untuk penarikan massal banyak dompet.

<figure><img src="../.gitbook/assets/ton-liq-remove-open-2026-12.png" alt="Hapus likuiditas"><figcaption><p>Halaman hapus likuiditas</p></figcaption></figure>

### 2. Temukan dan pilih posisi LP

Setelah menghubungkan atau mengimpor dompet, klik "Refresh"; halaman menampilkan pool, saldo LP, porsi LP, dan valuasi yang dipegang alamat di "Likuiditas saya". Setelah memastikan pool, klik "Pilih".

<figure><img src="../.gitbook/assets/ton-liq-remove-list-2026-12.png" alt="Posisi LP"><figcaption><p>Kotak merah: pilih posisi LP yang akan ditarik</p></figcaption></figure>

### 3. Atur proporsi penarikan

Pilih **25%, 50%, 75%, 100%**, atau masukkan jumlah LP kustom. Halaman menampilkan perkiraan jumlah token dasar dan koin acuan yang dikembalikan.

<figure><img src="../.gitbook/assets/ton-liq-remove-percent-2026-12.png" alt="Proporsi penarikan"><figcaption><p>Kotak merah: pilih 100% atau masukkan proporsi kustom</p></figcaption></figure>

### 4. Tanda tangan dan periksa

Klik "Tarik pool dari N dompet", konfirmasi transaksi di dompet. Setelah selesai, periksa saldo kedua token di dompet dan cocokkan hasil transaksi di block explorer TON.

<figure><img src="../.gitbook/assets/ton-liq-remove-submit-2026-12.png" alt="Tombol tarik pool"><figcaption><p>Kotak merah: periksa lalu klik "Tarik pool dari 1 dompet"</p></figcaption></figure>

## Hasil dan catatan

* Penarikan selesai jika setelah konfirmasi dompet LP dibakar dan pool mengembalikan dua aset sesuai cadangan dan porsi LP.
* Biaya layanan 2 TON/operasi dompet, gas on-chain terpisah; banyak dompet ditandatangani dan dihitung terpisah.
* Jumlah aktual ditentukan status pool saat eksekusi on-chain, bisa sedikit berbeda dari pratinjau, termasuk impermanent loss.
* Penarikan tidak dapat dibatalkan; periksa pool, jumlah LP, dan proporsi sebelum tanda tangan.

## FAQ

### Q: Apakah penarikan mengembalikan kedua token?

**A:** Ya. Setelah LP dibakar, pool mengembalikan token dasar dan koin acuan sesuai cadangan dan porsi LP; jumlah aktual mengikuti hasil on-chain.

### Q: Apakah penarikan punya risiko harga tambahan?

**A:** Ada. Rasio pool berubah mengikuti transaksi; saat ditarik diselesaikan sesuai rasio saat itu dan bisa mengandung impermanent loss; pratinjau hanya estimasi.

### Q: Bagaimana menarik dari banyak dompet?

**A:** Beralih ke "Operasi private key", impor private key atau seed phrase banyak dompet, pilih proporsi penarikan, lalu tanda tangani satu per satu; biaya dihitung per dompet.

### Q: Berapa biaya layanan penarikan?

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
