---
description: "Membuat situs web: isi info proyek, pilih templat, teks dibuat otomatis, periksa kualitas lalu terbitkan"
---

# Membuat situs web

Di halaman [Membuat situs web](https://www.gtokentool.com/site/new?chainId=56), isi info proyek di kiri dan lihat pratinjau real-time di kanan. Jika alamat kontrak diisi, nama, simbol, dan desimal token terbaca otomatis; teks dibuat otomatis lebih dulu, ubah sampai puas, pastikan pemeriksaan kualitas hijau semua, lalu klik terbitkan untuk mendapatkan situs mandiri di `{prefix}.gtokensite.com`.

Saat ini penerbitan gratis; domain kustom harus dibeli dan diatur DNS sendiri.

## Persiapan

1. Satu dompet browser: MetaMask atau dompet EVM apa pun. Situs dimiliki berdasarkan alamat dompet; menyimpan draf, menerbitkan, dan menghapus semuanya perlu tanda tangan; dompet watch-only tidak bisa menandatangani.
2. Info proyek: nama proyek (maksimal 6 karakter) dan deskripsi satu kalimat; jika kosong, deskripsi diisi otomatis dari data on-chain.
3. Alamat kontrak (opsional): jika diisi, nama, simbol, dan desimal token terbaca otomatis; tanpa alamat pun situs bisa dibuat, hanya data token tidak ditampilkan.
4. Prefiks domain: hanya huruf Latin, angka, dan tanda hubung; siapa cepat dia dapat; alamat default `{prefix}.gtokensite.com`. Domain kustom harus dibeli sendiri dan tambahkan CNAME di DNS: host `www`, nilai `sites.gtokentool.com`.
5. Templat dan tema: 3 templat (Coral Chain, Cartoon Token, Field Journal), masing-masing 3 tema; logo opsional — jika kosong, dipakai inisial nama proyek sebagai kotak placeholder.

## Langkah operasi

### 1. Hubungkan dompet

Buka halaman penerbitan dan hubungkan dompet; setelah alamat dompet tampil di kanan atas, "Dompet kepemilikan" menampilkan alamat tersebut, dan semua penyimpanan serta penerbitan memakai dompet itu untuk tanda tangan.

<figure><img src="../../.gitbook/assets/en-ft-site-form.png" alt=""><figcaption><p>Isi info di kiri, pratinjau real-time di kanan</p></figcaption></figure>

### 2. Isi info proyek

Isi nama proyek, alamat kontrak (opsional), jaringan, jenis proyek, dan deskripsi satu kalimat; lalu isi prefiks domain atau klik "Isi sesuai nama proyek", dan unggah logo jika perlu.

### 3. Pilih templat dan tema

Di "Templat" klik satu templat, lalu pilih warna di "Tema". Daftar pemeriksaan kualitas di kanan ikut memeriksa templat, teks, nama proyek, kepatuhan, dan SEO.

<figure><img src="../../.gitbook/assets/en-ft-site-templates.png" alt=""><figcaption><p>3 templat, 3 tema; cukup klik untuk berganti</p></figcaption></figure>

### 4. Sesuaikan teks, SEO, dan kontak

"Teks", "SEO", dan "Kontak" sudah dibuat otomatis; buka untuk mengubah. Kontak boleh kosong saat terbit; jika diisi, tampil di footer situs. Pemeriksaan kepatuhan akan menahan kata berisiko seperti janji keuntungan.

### 5. Isi domain dan terbitkan

Di "Terbitkan" pastikan prefiks subdomain; jika ingin domain sendiri, isi domain kustom dan tambahkan CNAME di penyedia domain sesuai petunjuk.

Klik "Terbitkan situs" (atau "Simpan draf" dulu), lalu tanda tangani di dompet. Disarankan terbitkan setelah pemeriksaan kualitas hijau semua; setelah terbit, alamatnya `{prefix}.gtokensite.com`.

<figure><img src="../../.gitbook/assets/en-ft-site-publish.png" alt=""><figcaption><p>Subdomain, domain kustom, dan tombol terbitkan</p></figcaption></figure>

## Hasil dan catatan

* Alamat default adalah `{prefix}.gtokensite.com`; domain kustom menunggu DNS aktif, umumnya 10 menit, domain baru terdaftar maksimal sekitar 1 jam.
* Jika draf diubah lalu diterbitkan ulang, situs online diperbarui dari proyek yang sama, tanpa membuat ulang situs.
* Situs dimiliki berdasarkan dompet; berganti dompet membuat situs orang lain tidak terlihat; penghapusan juga perlu tanda tangan dompet.
* Penerbitan gratis; domain kustom dan perpanjangannya diurus sendiri.
* Jangan menulis janji keuntungan atau jaminan modal di teks; pemeriksaan kepatuhan akan menahannya.

## FAQ

### Q: Apakah perlu bisa menulis halaman web?

**A:** Tidak. Pilih templat, isi info proyek, halaman dibuat otomatis; teks bisa diubah sendiri.

### Q: Dari mana isi halaman berasal?

**A:** Nama, simbol, total supply, dan alamat kontrak dibaca on-chain, sehingga halaman tidak bisa berbeda dari kontrak.

### Q: Apakah akan diindeks mesin pencari?

**A:** Ya. Halaman menghasilkan HTML nyata dengan metadata sendiri, dan sebelum terbit menjalankan pemeriksaan SEO.

### Q: Apakah bisa diubah setelah terbit?

**A:** Bisa. Ubah draf lalu terbitkan ulang; situs online diperbarui dari proyek yang sama.

### Q: Bagaimana mengatur domain kustom?

**A:** Beli domain sendiri, tambahkan CNAME di DNS: host `www`, nilai `sites.gtokentool.com`; setelah DNS aktif, domain tersebut membuka situs.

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
