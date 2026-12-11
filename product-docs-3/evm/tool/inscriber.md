---
description: Menulis teks atau data heksadesimal ke calldata transaksi, satu dompet atau massal banyak dompet.
---

# Inscribe EVM: menulis string ke data transaksi

Inscribe tidak memanggil kontrak mint; ia menempatkan sepotong teks UTF-8 atau data heksadesimal apa adanya ke calldata transaksi, dikirim ke dompet sendiri dengan 0 koin native. Transaksi berhasil hanya berarti data sudah on-chain; keabsahan inscription ditentukan Indexer protokol terkait.

## Persiapan

1. Buka alat inscribe: [https://www.gtokentool.com/tool/inscriber?chainId=56](https://www.gtokentool.com/tool/inscriber?chainId=56), pilih jaringan tujuan di bar atas.
2. Siapkan konten yang akan ditulis: teks biasa, JSON bergaya BSC-20, atau calldata heksadesimal langsung. Batas satu entri 64 KB; semakin panjang konten, semakin besar gas.
3. Inscribe satu dompet cukup menghubungkan dompet; massal banyak dompet perlu mengimpor atau membuat dompet di vault dompet lokal. Biaya hanya gas on-chain, tanpa biaya layanan platform.

## Langkah operasi

### 1. Pilih templat atau isi konten langsung

Di kanan atas kartu "Data inscription" beralih antara `Mode teks` / `Heksadesimal`; di `Templat inscription` pilih "Teks umum · Raw", "Templat BSC-20 Mint", atau "JSON kustom", klik `Isi templat` untuk menulis ke kotak konten, lalu ubah sesuai kebutuhan. Di bawah kotak input tampil jumlah byte real-time, misalnya `59 bytes · batas satu entri 64 KB`.

<figure><img src="../../.gitbook/assets/en-tool-ins-data.png" alt=""><figcaption><p>Isi templat atau tulis manual; jumlah byte tampil di bawah</p></figcaption></figure>

Halaman mengodekan apa adanya dalam UTF-8, tidak mengubah urutan JSON, dan tidak menambahkan karakter otomatis — konten on-chain sama persis dengan yang terlihat.

### 2. Periksa pratinjau transaksi

"Pratinjau transaksi" di kanan mencantumkan semua info penting sebelum tanda tangan: dompet pengirim, alamat penerima (dompet sendiri), nominal `0 BNB`, saldo dompet, perkiraan gas dan pemakaian gas, serta Calldata akhir dan hash konten.

<figure><img src="../../.gitbook/assets/en-tool-ins-preview.png" alt=""><figcaption><p>Periksa calldata akhir dan perkiraan gas sebelum tanda tangan</p></figcaption></figure>

Klik `Salin` di kanan atas Calldata untuk menyimpan arsip; hash konten harus sama dengan data yang Anda verifikasi di tempat lain.

### 3. Buka pengaturan lanjutan jika perlu

Di "Pengaturan lanjutan" Anda bisa mengisi `Gas Price (Gwei)` (kosong = otomatis), `Gas Limit` (kosong = estimasi otomatis), `Jumlah eksekusi` (1–50 per dompet), delay minimum/maksimum (detik); mode massal juga bisa memilih `Jumlah dompet paralel` (1–5, default 1 = berurutan).

<figure><img src="../../.gitbook/assets/en-tool-ins-advanced.png" alt=""><figcaption><p>Pengaturan lanjutan: gas, jumlah eksekusi, delay, dan paralel</p></figcaption></figure>

### 4. Periksa dan inscribe

Klik `Periksa dan inscribe`; muncul jendela "Konfirmasi transaksi inscription": dompet, chain, alamat penerima, nominal, ukuran data, dan data lengkap yang akan ditulis semuanya ada di sini. Setelah yakin, klik `Tanda tangan dan kirim` dan konfirmasi di dompet.

<figure><img src="../../.gitbook/assets/en-tool-ins-confirm.png" alt=""><figcaption><p>Jendela konfirmasi mencantumkan dompet, chain, ukuran data, dan konten lengkap</p></figcaption></figure>

## Hasil dan catatan

* Setelah transaksi terkonfirmasi, data ada di calldata transaksi tersebut; "Riwayat eksekusi lokal" mencatat hash dan status, bisa klik `Salin catatan` untuk ekspor dan pemeriksaan.
* Inscribe berhasil tidak sama dengan Mint berhasil. Apakah ticker pertama kali muncul, total supply, dan saldo pemegang dihitung oleh Indexer protokol terkait; halaman tidak mengklaim status tersebut.
* Dompet yang sama membaca pending nonce lebih dulu, lalu menyiarkan berurutan nonce + 1, dan menunggu semua penerimaan transaksi setelah selesai; jika tab lain di browser yang sama sedang inscribe, halaman menahan eksekusi kedua.
* Massal banyak dompet menandatangani satu per satu dengan dompet di vault terenkripsi lokal; private key tidak diunggah; centang "Lanjutkan dompet lain setelah gagal" untuk melewati dompet gagal dan melanjutkan.
* Konten tidak bisa diubah setelah on-chain; cocokkan Calldata dan hash sebelum mengirim.

## FAQ

### Q: Mengapa alamat penerima adalah "dompet sendiri"?

**A:** Inscription jenis ini tidak punya kontrak mint; data itu sendiri adalah isi transaksi. Transaksi ke diri sendiri tidak membawa transfer, hanya menulis calldata ke on-chain.

### Q: Apakah perlu mengisi alamat kontrak?

**A:** Tidak. Alat membangun transaksi EVM biasa, jadi hanya perlu konten, dompet, dan jaringan.

### Q: Apakah massal banyak dompet perlu konfirmasi satu per satu?

**A:** Tidak. Mode massal memakai dompet di vault untuk tanda tangan lokal, lalu mengirim berurutan (atau sesuai paralel yang dipilih); private key hanya lokal dan tidak diunggah.

### Q: Berapa maksimal isi satu inscription?

**A:** Batas satu entri 64 KB. Semakin besar konten, semakin besar calldata dan gas; melebihi batas akan langsung diberitahukan di bawah kotak input.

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
