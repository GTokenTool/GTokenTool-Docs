---
description: Mengirim modal awal ke banyak dompet baru lewat beberapa dompet relay, dengan nominal dan interval acak untuk memutus kaitan transfer langsung.
---

# Transfer privat

Transfer privat mengirim modal awal dari satu alamat berisi dana ke sekumpulan dompet baru, tetapi tidak mentransfer langsung dari alamat yang sama ke setiap dompet: dana melewati beberapa alamat relay, nominal dan interval waktunya diacak, dan setiap alamat menerima transaksi terpisah, sehingga kaitan langsung "satu transfer langsung terlihat satu kelompok" berkurang.

Tiga langkah: buat dompet relay → kirim dana → pantau progres.

## Persiapan

1. Halaman alat dompet EVM: [https://www.gtokentool.com/wallet/distribute?chainId=56](https://www.gtokentool.com/wallet/distribute?chainId=56).
2. Private key dompet sumber dana, dengan BNB cukup untuk nominal transfer, biaya layanan, dan gas setiap lompatan.
3. Alamat yang akan menerima modal awal.
4. Jumlah relay: umumnya 1–5; jika nominal besar dan ingin lebih aman bisa ditambah, tetapi setiap relay menambah gas dan waktu tunggu.

## Langkah operasi

### 1. Buat dompet relay

Di STEP 01 isi jumlah relay, klik "Buat 1 relay" atau buat sesuai jumlah. Dompet relay dibuat lokal, tidak perlu disiapkan terpisah.

<figure><img src="../../.gitbook/assets/wallet-distribute-step1.png" alt=""><figcaption><p>STEP 01: isi jumlah relay dan buat dompet relay</p></figcaption></figure>

Setelah dibuat, halaman menampilkan seed phrase. Pastikan sudah disimpan offline, centang "Seed phrase sudah saya simpan", lalu klik berikutnya.

<figure><img src="../../.gitbook/assets/wallet-distribute-generated.png" alt=""><figcaption><p>Simpan seed phrase setelah dompet relay dibuat</p></figcaption></figure>

### 2. Kirim dana

Masuk STEP 02 dan isi:

* **Private key dompet sumber**: alamat yang saat ini memegang dana.
* **Nominal transfer**: berapa yang dikirim dari dompet ini; klik "Transfer semua" akan mengosongkan dompet.
* **Alamat tujuan**: dompet atau alamat deposit bursa yang akhirnya menerima dana.

Halaman menampilkan gas relay, biaya layanan, gas dompet sumber, dan perkiraan dana yang diterima.

<figure><img src="../../.gitbook/assets/wallet-distribute-step2.png" alt=""><figcaption><p>STEP 02: isi dompet sumber, nominal, dan alamat tujuan</p></figcaption></figure>

### 3. Pantau progres

Klik "Mulai kirim" dan konfirmasi transaksi sesuai petunjuk halaman. Di STEP 03 Anda bisa melihat progres dan status transaksi setiap lompatan.

## Hasil dan catatan

* Setiap tambahan alamat relay dikenakan 0,0001 BNB, gas setiap lompatan dihitung terpisah; di chain lain dikenakan 0,0001 koin utama.
* Semakin banyak relay, semakin sulit dirangkai, tetapi semakin lambat dan mahal; umumnya 1–5 sudah cukup.
* Alat ini hanya mengurangi kaitan "transfer langsung"; di on-chain tidak ada anonimitas mutlak, dan pola waktu serta nominal masih bisa dianalisis.
* Seed phrase relay wajib disimpan offline; jika hilang, proses yang terputus mungkin tidak bisa dilanjutkan dan dana bisa tertahan di alamat relay.

## FAQ

### Q: Apakah dijamin tidak bisa dilacak?

**A:** Tidak. Yang dikurangi adalah kaitan transfer langsung yang paling terlihat; analisis on-chain masih bisa mengelompokkan berdasarkan ciri lain.

### Q: Berapa lapis dompet relay yang diperlukan?

**A:** Satu lapis biasanya cukup: dana masuk ke relay, lalu disebarkan dari relay. Semakin banyak lapis, semakin lambat dan mahal.

### Q: Bagaimana biayanya?

**A:** Setiap tambahan alamat relay 0,0001 BNB, gas setiap lompatan dihitung terpisah; chain lain 0,0001 koin utama.

### Q: Bagaimana jika seed phrase hilang?

**A:** Proses yang terputus mungkin tidak bisa dilanjutkan dan dana bisa tertahan di alamat relay. Simpan offline segera setelah dibuat, jangan hanya di browser.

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
