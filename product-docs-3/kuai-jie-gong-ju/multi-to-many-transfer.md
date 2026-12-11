---
description: Alat transfer massal EVM di mana setiap dompet pengirim berpasangan dengan satu alamat penerima, ditandatangani lokal dan dikirim per pasangan.
---

# Transfer banyak ke banyak

Transfer banyak ke banyak bukan satu dompet mengirim ke seluruh daftar, melainkan "dompet pengirim ke-1 mengirim ke alamat ke-1, pengirim ke-2 ke alamat ke-2", berpasangan per baris. Setiap pasangan ditandatangani dan dikirim oleh dompet sumbernya sendiri; nominal bisa diseragamkan atau diatur per pasangan, begitu pula ritme pengiriman. Cocok untuk membagikan saldo dari beberapa dompet sesuai daftar.

## Persiapan

1. Halaman transfer banyak ke banyak: [https://www.gtokentool.com/sendertoken/many-to?chainId=56](https://www.gtokentool.com/sendertoken/many-to?chainId=56).
2. Private key dompet pengirim, satu per baris. Setiap dompet menyisakan cukup untuk "nominal transfer + biaya layanan + gas".
3. Alamat penerima, satu per baris; jumlah baris harus sama dengan jumlah private key: private key baris ke-1 untuk alamat baris ke-1.
4. Jika mengirim token, siapkan alamat kontrak ERC-20 / BEP-20; jika alamat token dikosongkan, yang dikirim adalah koin utama chain saat ini.
5. Alat ini tidak memerlukan koneksi dompet browser; tanda tangan memakai private key yang Anda isi.
6. Biaya layanan dipungut per "pasangan dompet"; di BNB Chain halaman menampilkan 0,0005 BNB per pasangan. Setelah ganti chain, dihitung dalam koin utama chain tersebut sesuai baris biaya di bawah halaman.

## Langkah operasi

### 1. Isi private key pengirim dan alamat penerima

Buka halaman, pastikan jaringan di kanan atas adalah BNB Chain (bisa juga langsung masuk dengan `?chainId=56`). Alamat token kosong berarti mengirim BNB; jika diisi alamat kontrak, mengirim token tersebut.

Di kiri "Alamat pengirim (private key)" isi satu private key per baris; di kanan "Alamat penerima" isi satu alamat per baris; keduanya dipasangkan per baris. Jika dompet banyak, klik "Unggah file pasangan"; CSV berisi satu pasangan "private key, alamat penerima" per baris, nominal opsional. Jika tidak tahu formatnya, klik "Unduh templat".

Saat keluar dari kotak input, duplikat otomatis dihapus; di bawah tampil "dompet pengirim: N / alamat penerima: N"; kedua angka harus sama untuk melanjutkan.

<figure><img src="../.gitbook/assets/en-mm-step1-pairs.png" alt=""><figcaption><p>Isi private key dan alamat penerima per baris lalu klik "Berikutnya" (private key pada gambar sudah disamarkan)</p></figcaption></figure>

### 2. Pilih mode nominal dan interval pengiriman

Klik "Berikutnya" untuk masuk halaman "Konfirmasi". Empat angka di atas memberi ringkasan: aset, jumlah pasangan, total transfer, dan perkiraan gas.

* **Nominal transfer**: nominal tetap, seluruh saldo, sisakan nominal tetap, acak dalam rentang, atau kustom per baris. Jika memilih "seluruh saldo", koin native akan dipotong biaya layanan dan gas lebih dulu; jika memilih "kustom per baris", isi kolom "Jumlah" di tabel bawah.
* **Interval pengiriman**: tanpa interval, interval tetap, atau interval acak. Tanpa interval, maksimal 5 dompet sumber dikirim bersamaan per batch; jika memakai interval, tunggu transaksi sebelumnya terkonfirmasi sebelum mengirim berikutnya.

Tabel mencantumkan "dompet pengirim / saldo / alamat penerima / jumlah" per pasangan; pasangan yang saldonya tidak cukup untuk transfer, biaya layanan, dan gas akan ditandai merah dengan alasan di bawah. Klik ikon muat ulang di samping "Saldo" untuk membaca ulang.

<figure><img src="../.gitbook/assets/en-mm-step2-confirm.png" alt=""><figcaption><p>Halaman konfirmasi: mode nominal, interval pengiriman, dan tabel pemeriksaan per pasangan</p></figcaption></figure>

### 3. Periksa biaya layanan lalu kirim

Di bawah halaman tertulis biaya layanan chain saat ini, misalnya di BNB Chain "Biaya: 0,0005 BNB / pasangan dompet"; 3 pasangan berarti 0,0015 BNB. Setelah yakin, klik "Kirim transaksi".

Saat mengirim, private key dompet sumber menandatangani secara lokal lalu menyiarkan langsung; tidak perlu mengonfirmasi satu per satu di dompet browser. Di tengah proses Anda bisa klik "Berhenti" — hanya pasangan berikutnya yang dihentikan; pasangan yang gagal bisa dicoba ulang satu per satu, dan hasilnya bisa diekspor ke CSV untuk rekonsiliasi.

<figure><img src="../.gitbook/assets/en-mm-fee.png" alt=""><figcaption><p>Biaya layanan per pasangan tertulis di bawah halaman; periksa sekali lagi sebelum mengirim</p></figcaption></figure>

## Hasil dan catatan

* Setiap pasangan mentransfer aset ke penerima lebih dulu, lalu membayar biaya layanan terpisah (jika biaya chain 0, hanya ada transaksi transfer); gas kedua transaksi ditanggung dompet sumber.
* Jika biaya layanan gagal dibayar tetapi token sudah terkirim, tabel hasil akan menandai "biaya layanan gagal terkirim"; cukup bayar transaksi itu, jangan mengulang seluruh pasangan.
* Dompet pengirim yang sama tidak boleh muncul dua kali karena akan bertabrakan nonce saat paralel. Jika satu dompet perlu mengirim ke banyak alamat, gunakan transfer massal biasa.
* Mengirim ERC-20 tidak perlu otorisasi (approve); token ditransfer langsung oleh dompet sumber ke penerima.
* Private key hanya tersimpan di memori tab saat ini untuk tanda tangan lokal, tidak diunggah dan tidak ditulis ke draf formulir.
* Jika koin native memilih "seluruh saldo", ruang untuk biaya layanan dan gas disisakan sehingga dompet tidak dikosongkan sampai tidak bisa mengirim transaksi.

## FAQ

### Q: Apa bedanya dengan transfer massal biasa?

**A:** Transfer massal biasa adalah satu dompet mengirim ke banyak alamat; transfer banyak ke banyak memasangkan setiap dompet pengirim dengan satu alamat penerima, sehingga sumber dana setiap transaksi berbeda.

### Q: Apakah private key diunggah atau disimpan?

**A:** Tidak. Private key hanya ada di memori tab saat ini untuk tanda tangan lokal, tidak diunggah ke server dan tidak disimpan ke draf formulir.

### Q: Apakah token seperti USDT perlu otorisasi dulu?

**A:** Tidak. Token ditransfer langsung oleh dompet sumber ke penerima tanpa otorisasi; setiap dompet sumber cukup menyisakan koin utama chain untuk biaya layanan dan gas.

### Q: Jika satu transaksi gagal, apakah memengaruhi dompet lain?

**A:** Tidak. Pasangan lain tetap dikirim; tabel hasil menampilkan berhasil, gagal, dan belum diproses secara terpisah. Klik coba ulang untuk mengirim pasangan yang belum selesai saja; yang sudah berhasil tidak dikirim ulang.

### Q: Bagaimana biaya layanannya dihitung?

**A:** Per pasangan, tanpa diskon massal: di BNB Chain 0,0005 BNB per pasangan dompet, ditambah gas dua transaksi per pasangan yang dibayar dompet sumber.

### Q: Chain mana yang didukung?

**A:** Semua chain EVM di menu jaringan kanan atas: BNB Chain, Ethereum, Base, Arbitrum, Polygon, opBNB, X Layer, dan lain-lain. Biaya layanan dihitung dalam koin utama chain tersebut; setelah ganti chain, ikuti baris biaya di bawah halaman.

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
