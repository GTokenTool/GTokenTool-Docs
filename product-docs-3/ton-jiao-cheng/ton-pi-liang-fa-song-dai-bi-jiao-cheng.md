---
description: Langkah lengkap transfer massal TON
---

# TON: kirim token massal

Dengan alat kirim massal, kirim TON native atau token Jetton ke banyak alamat sekaligus. Isi alamat token, tempel atau unggah daftar penerima, periksa pratinjau, lalu tanda tangani per batch di dompet. Maksimal 100 alamat per batch, biaya layanan 0,02 TON/alamat, gas on-chain terpisah.

## Tutorial video

{% embed url="https://youtu.be/4CttLC6Gg10" %}

## Persiapan

1. Dompet Tonkeeper ([Cara memasang dompet Tonkeeper](https://docs.gtokentool.com/ton-jiao-cheng/tonkeeper-qian-bao-an-zhuang-jiao-cheng)).
2. Saat mengirim TON, siapkan nominal transfer dan gas; saat mengirim Jetton, siapkan gas sesuai petunjuk halaman; sisa yang tidak terpakai otomatis dikembalikan.
3. Daftar penerima: kolom alamat dan jumlah; mendukung tempel langsung, CSV, TXT, XLSX, dan "Unduh templat".
4. Maksimal 100 alamat per batch, biaya layanan 0,02 TON/alamat.
5. Default memakai mainnet TON; testnet tambahkan `?testnet` di URL.

## Langkah operasi

### 1. Hubungkan dompet

Buka halaman kirim massal [https://ton.gtokentool.com/send](https://ton.gtokentool.com/send), klik "Hubungkan dompet" di kanan atas, pilih Tonkeeper, dan konfirmasi.

<figure><img src="../.gitbook/assets/ton-connect-wallet-2026-12.png" alt=""><figcaption><p>Klik "Hubungkan dompet" di kanan atas</p></figcaption></figure>

### 2. Pilih objek pengiriman

* Kirim **TON native**: alamat token dikosongkan.
* Kirim **token lain (Jetton)**: isi alamat kontrak utama token; halaman otomatis membaca nama, simbol, dan desimal.

<figure><img src="../.gitbook/assets/ton-send-object-2026-12.png" alt=""><figcaption><p>Alamat token kosong berarti mengirim TON native</p></figcaption></figure>

### 3. Isi alamat penerima

Tiga cara, pilih salah satu:

* **Tempel langsung:** satu alamat per baris; juga bisa dipisahkan koma atau spasi.
* **Unggah daftar:** CSV / TXT / XLSX, dua kolom "alamat, jumlah"; bisa klik "Unduh templat".
* **Isi alamat dulu, jumlah belakangan:** jika alamat banyak, isi alamat saja, lalu lengkapi dengan "Nominal seragam" di kanan.

Maksimal 100 alamat per batch; kelebihan otomatis dibagi per batch.

### 4. Isi jumlah

Alamat dan jumlah berpasangan per baris, jumlahnya harus sama:

* **Nominal seragam:** satu angka untuk seluruh batch; setelah diisi klik "Terapkan ke semua".
* **Acak rentang:** isi minimum dan maksimum; jumlah setiap alamat dibuat acak.

Di atas dua kolom tampil jumlah entri valid; alamat berformat salah dan baris tanpa jumlah ditandai merah; perbaiki dulu sebelum lanjut.

<figure><img src="../.gitbook/assets/ton-send-list-2026-12.png" alt=""><figcaption><p>Alamat dan jumlah berpasangan per baris; pratinjau pasangan di bawah</p></figcaption></figure>

### 5. Periksa pratinjau dan kirim

"Pratinjau pasangan" mencantumkan alamat, jumlah, dan status per baris. Sebelum tanda tangan, periksa:

* jumlah alamat valid dan total nominal sudah benar;
* biaya layanan sesuai jumlah alamat (0,02 TON/alamat).

Setelah yakin, klik "Kirim" dan konfirmasi per batch di dompet:

* Kirim TON: satu konfirmasi per batch, langsung terkirim.
* Kirim Jetton: dua konfirmasi per batch — otorisasi kontrak massal memakai kuota batch ini, lalu bagi-bagikan.

Kontrak massal menyiapkan gas; sisa yang tidak terpakai otomatis dikembalikan.

### 6. Penjelasan biaya

* **Biaya layanan platform:** 0,02 TON/alamat.
* **Gas on-chain:** mengikuti halaman konfirmasi dompet.
* **Contoh:** 100 alamat = 2 TON biaya layanan (di luar gas), otomatis dikirim sebagai satu batch.

## Hasil dan catatan

* Setelah setiap batch dikonfirmasi di dompet, halaman menampilkan hasil per batch; bisa diperiksa di block explorer TON memakai hash transaksi atau alamat penerima.
* Lebih dari 100 alamat otomatis dibagi per batch, masing-masing dikonfirmasi sekali; saat mengirim Jetton, setiap batch memerlukan dua konfirmasi (otorisasi dan kirim).
* Biaya layanan dihitung dari jumlah alamat aktual, 0,02 TON per alamat; gas yang disiapkan kontrak massal dan tidak terpakai otomatis dikembalikan.
* Alamat dan jumlah harus berpasangan per baris; baris dengan jumlah tidak sama atau format salah ditandai merah — jangan lewati perbaikan dan langsung mengirim.

## FAQ

### Q: Apakah alur kirim massal TON dan Jetton sama?

**A:** Daftar dan pratinjau sama, tetapi Jetton perlu otorisasi kontrak massal untuk kuota batch ini lebih dulu, baru dibagikan, sehingga setiap batch memiliki dua konfirmasi; TON langsung dikirim dengan satu konfirmasi.

### Q: Apa yang terjadi jika daftar lebih dari 100 alamat?

**A:** Alat otomatis memecah menjadi batch 100 alamat dan meminta tanda tangan per batch. Biaya layanan dihitung dari jumlah alamat aktual, 0,02 TON per alamat.

### Q: Mengapa biaya di dompet lebih tinggi dari biaya layanan?

**A:** Jumlah konfirmasi dompet juga mencakup gas on-chain dan saldo cadangan yang diperlukan kontrak massal. Biaya layanan platform hanya salah satu komponen; gas yang tidak terpakai biasanya otomatis dikembalikan.

### Q: Mengapa mengirim Jetton perlu dua konfirmasi?

**A:** Pertama otorisasi kontrak massal memakai kuota token batch ini; kedua membagikan token ke alamat sesuai daftar. Pengiriman selesai setelah kedua konfirmasi.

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
