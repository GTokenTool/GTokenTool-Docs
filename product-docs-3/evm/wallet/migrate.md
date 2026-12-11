---
description: Memindahkan koin native dan token dari beberapa dompet lama ke alamat baru sekaligus; token dulu, koin utama terakhir.
---

# Migrasi aset dompet

Migrasi aset dompet memindahkan token dan koin utama dari dompet lama ke alamat baru: pindai aset, periksa daftar, lalu konfirmasi transfer. Koin utama dipindahkan terakhir dan disisakan cukup untuk gas.

## Persiapan

1. Halaman alat dompet EVM: [https://www.gtokentool.com/wallet/migrate?chainId=56](https://www.gtokentool.com/wallet/migrate?chainId=56).
2. Private key dompet sumber, satu per baris; beberapa dompet lama bisa dipindahkan sekaligus.
3. Alamat tujuan: semua aset dari dompet sumber dikumpulkan ke sini.
4. Jika dompet sumber hanya berisi token tanpa koin utama, siapkan dompet yang membayar gas untuknya.
5. Biaya layanan: 0,0001 BNB per token, ditambah gas on-chain.

## Langkah operasi

### 1. Isi private key dompet sumber dan alamat tujuan

Isi satu private key per baris di "Private key dompet sumber"; isi alamat dompet baru di "Alamat tujuan". Alamat yang disalin dari halaman penarikan Binance tanpa `0x` juga bisa ditempel langsung.

<figure><img src="../../.gitbook/assets/wallet-migrate-form.png" alt=""><figcaption><p>Isi private key dompet sumber dan alamat tujuan</p></figcaption></figure>

### 2. Aktifkan pembayaran gas pihak ketiga jika perlu

Jika dompet sumber hanya berisi token tanpa koin utama untuk gas, aktifkan "Dompet pembayar menalangi gas". Dompet pembayar hanya menalangi koin utama secukupnya ke dompet sumber; dompet sumber menandatangani transaksinya sendiri, dan private key tidak diserahkan ke pihak pembayar.

### 3. Atur kondisi pemindaian lalu pindai

* **Hanya pindahkan nilai ≥ (U)**: 0 berarti semua; token tanpa harga tidak ikut filter.
* **Sisakan berapa BNB di dompet sumber**: 0 berarti tidak disisakan; isi jika ingin menyisakan uang kecil.
* **Tambahan kontrak token**: token yang terlewat bisa ditambahkan manual dengan menempel alamat kontrak.
* **Sertakan token berisiko tinggi**: default tidak memindahkan token sampah airdrop dan honeypot; jika diaktifkan, semuanya ikut dipindahkan.

Klik "Pindai aset"; halaman mencantumkan token, saldo, desimal, dan biaya layanan.

<figure><img src="../../.gitbook/assets/wallet-migrate-scan.png" alt=""><figcaption><p>Periksa daftar aset setelah pemindaian</p></figcaption></figure>

### 4. Periksa daftar dan migrasi

Konfirmasi aset yang akan dipindahkan satu per satu; token berisiko tinggi dikecualikan secara default, centang kembali setelah yakin. Setelah konfirmasi, tanda tangani sesuai petunjuk halaman: token dipindahkan dulu, koin utama terakhir.

## Hasil dan catatan

* Setiap aset satu transaksi, biaya layanan dipungut per jumlah token; koin native ditransfer terakhir agar setiap transaksi sebelumnya sanggup membayar gas.
* Pemindaian mencantumkan token yang pernah berinteraksi dengan alamat, lalu daftarnya diverifikasi on-chain satu per satu; yang terlewat bisa ditambahkan manual dengan alamat kontrak.
* Private key hanya ditandatangani di browser lokal dan tidak diunggah; gunakan dompet khusus migrasi dan ganti setelah selesai.
* Token berisiko tinggi default tidak dipindahkan; token yang tidak pasti sebaiknya diuji dengan nominal kecil.

## FAQ

### Q: Bagaimana aset ditemukan?

**A:** Layanan indeks mengembalikan token yang pernah berinteraksi dengan alamat, lalu daftarnya diverifikasi on-chain satu per satu; yang terlewat bisa ditambahkan manual dengan alamat kontrak.

### Q: Apakah bisa memilih token mana yang dimigrasikan?

**A:** Bisa, setiap baris bisa dicentang; token berisiko tinggi dikecualikan default, centang kembali setelah yakin.

### Q: Satu transaksi atau banyak?

**A:** Satu transaksi per aset, biaya layanan dipungut per jumlah token; koin native ditransfer terakhir.

### Q: Bagaimana jika dompet sumber tidak punya BNB untuk gas?

**A:** Aktifkan "Dompet pembayar menalangi gas" agar dompet berisi dana menalangi koin utama secukupnya ke dompet sumber.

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
