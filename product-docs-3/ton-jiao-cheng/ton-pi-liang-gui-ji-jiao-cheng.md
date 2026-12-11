---
description: Mengumpulkan TON atau Jetton dari banyak dompet TON ke satu alamat.
---

# TON: kumpulkan aset massal

Alat kumpulkan aset massal dipakai untuk memindahkan TON atau Jetton dari banyak dompet ke satu alamat penerima: tempel seed phrase atau private key dompet sumber, atur tujuan dan jumlah, alat menandatangani dan mengirim per dompet secara lokal. Cocok untuk menarik saldo dari dompet kecil ke dompet utama.

Satu halaman maksimal **200** dompet; setiap dompet yang berhasil dikumpulkan dikenakan biaya layanan **0,02 TON**, anggaran biaya jaringan sekitar **0,001 TON/dompet**. Private key hanya dipakai di memori halaman untuk tanda tangan lokal dan tidak diunggah.

## Persiapan

1. Satu alamat TON penerima aset.
2. Seed phrase atau private key dompet sumber, satu per baris; disarankan hanya memakai dompet sementara khusus pengumpulan, jangan menempel private key dompet utama.
3. Setiap dompet sumber menyisakan sedikit TON untuk biaya jaringan; saat mengumpulkan TON, alat otomatis menyisakan sedikit gas.
4. Saat mengumpulkan Jetton, siapkan alamat kontrak utama token; saat mengumpulkan TON biarkan kosong.

## Langkah operasi

### 1. Buka halaman kumpulkan massal

Buka halaman: [https://ton.gtokentool.com/collection](https://ton.gtokentool.com/collection)

Pengumpulan massal tidak perlu menghubungkan dompet utama: aset berasal dari dompet yang ditempel di bawah, alamat tujuan diisi terpisah.

<figure><img src="../.gitbook/assets/ton-batch-collect-open-2026-12.png" alt="Pengaturan pengumpulan"><figcaption><p>Pintu masuk pengaturan pengumpulan</p></figcaption></figure>

### 2. Atur tujuan pengumpulan

* **Alamat kontrak token**: kosong berarti mengumpulkan TON; isi alamat kontrak utama Jetton berarti mengumpulkan token tersebut.
* **Kumpulkan ke**: alamat penerima; semua dompet sumber terpilih dikirim ke alamat ini.
* **Berapa per dompet**: kosong berarti mengumpulkan **seluruh saldo** aset tersebut; bisa juga diisi jumlah tetap.
* **Aset kumpulan**: halaman menampilkan pilihan saat ini TON atau Jetton tertentu, serta perkiraan biaya layanan.

Saat mengumpulkan TON, biaya layanan platform dan gas jaringan dipotong dari dompet sumber; pada pengumpulan penuh, transaksi terakhir membawa sisa saldo sehingga saldo akhir dompet sumber menjadi 0.

<figure><img src="../.gitbook/assets/ton-batch-collect-target-2026-12.png" alt="Atur tujuan pengumpulan"><figcaption><p>Kotak merah: isi alamat pengumpulan</p></figcaption></figure>

### 3. Impor dompet sumber

Tempel seed phrase atau private key di "Impor dompet sumber", satu per baris. Kunci hanya disimpan di memori halaman saat ini untuk tanda tangan lokal; tidak diunggah, tidak disimpan ke disk, tidak dikirim ke server mana pun.

Setelah impor, halaman menampilkan "N dompet dikenali" dan "N dompet bisa dieksekusi", lalu mencantumkan alamat, versi dompet, dan saldo satu per satu. Tangkapan layar hanya menampilkan hasil pengenalan dan daftar dompet, bukan seed phrase.

Dompet yang baru dibuat mungkin menampilkan "belum aktif": pengumpulan pertama otomatis men-deploy dan mengaktifkan dompet; dompet perlu TON cukup untuk deploy pertama dan gas, halaman menampilkan saldo minimum.

<figure><img src="../.gitbook/assets/ton-batch-collect-wallets-2026-12.png" alt="Impor dompet sumber"><figcaption><p>Kotak merah: jumlah dikenali/bisa dieksekusi; di bawahnya daftar dompet</p></figcaption></figure>

### 4. Periksa biaya dan mulai pengumpulan

* **Biaya layanan**: 0,02 TON/dompet yang berhasil dikumpulkan;
* **Anggaran biaya jaringan**: sekitar 0,001 TON/dompet;
* Hanya dompet yang berhasil dikumpulkan yang dikenakan biaya layanan; alamat anomali tidak dikenakan.

Setelah memastikan alamat tujuan, jumlah dompet yang bisa dieksekusi, dan total biaya layanan, klik "Mulai kumpulkan". Alat menandatangani dan mengirim per dompet; setelah selesai halaman menampilkan hasil setiap dompet.

<figure><img src="../.gitbook/assets/ton-batch-collect-ready-2026-12.png" alt="Mulai pengumpulan"><figcaption><p>Kotak merah: periksa biaya di atas lalu klik "Mulai kumpulkan"</p></figcaption></figure>

## Hasil dan catatan

* Pengumpulan dompet selesai jika halaman menampilkan berhasil dan saldo alamat tujuan bertambah.
* Satu halaman maksimal 200 dompet; lebih dari itu lakukan per batch.
* Setiap dompet yang berhasil dikumpulkan dikenakan biaya layanan 0,02 TON; gas jaringan terpisah; dompet yang gagal tidak dikenakan biaya layanan.
* Setelah pengumpulan penuh TON, saldo dompet sumber menjadi 0; jika ingin menyisakan gas, isi jumlah tetap di "Berapa per dompet".
* Private key hanya dipakai lokal; tetap disarankan memakai dompet sementara khusus dan menguji pada beberapa dompet dulu.

## FAQ

### Q: Apakah private key diunggah?

**A:** Tidak. Kunci hanya disimpan di memori halaman saat ini untuk tanda tangan lokal; tidak diunggah, tidak disimpan ke disk, dan tidak dikirim ke server.

### Q: Mengapa sebagian dompet gagal dikumpulkan?

**A:** Penyebab umum: saldo tidak cukup untuk biaya layanan dan gas, format alamat atau kunci salah, jaringan padat. Perbaiki alamat anomali lalu jalankan lagi.

### Q: 0,02 TON untuk apa?

**A:** Itu biaya layanan platform per dompet yang berhasil dikumpulkan; gas jaringan terpisah; dompet yang gagal tidak dikenakan biaya layanan.

### Q: Apakah bisa menyisakan sedikit saldo di dompet sumber?

**A:** Bisa. Isi jumlah tetap di "Berapa per dompet"; alat hanya memindahkan jumlah tersebut dan sisanya tetap di dompet sumber.

### Q: Apakah mengumpulkan Jetton ikut memindahkan TON?

**A:** Aset TON tidak dipindahkan, tetapi setiap dompet sumber tetap memerlukan TON untuk gas jaringan.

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
