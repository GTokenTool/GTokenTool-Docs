---
description: Tempel alamat kontrak dan ABI untuk membaca/menulis metode kontrak apa pun, sekali atau berulang.
---

# Alat panggil kontrak: baca/tulis kontrak dengan ABI

Tempel alamat kontrak dan ABI; halaman akan otomatis menampilkan semua metode baca dan tulis sesuai ABI. Metode baca cukup diisi parameter dan langsung dibaca tanpa tanda tangan; metode tulis bisa diatur jumlah eksekusi dan interval — isi 1 untuk sekali panggil, isi N untuk mengulang berurutan N kali.

## Persiapan

1. Buka alat panggil kontrak: [https://www.gtokentool.com/tool/call?chainId=56](https://www.gtokentool.com/tool/call?chainId=56), pilih jaringan kontrak di bar atas.
2. Siapkan alamat kontrak dan **ABI format JSON**: tab Contract di block explorer bisa disalin utuh; jangan mengubah formatnya manual.
3. Metode baca tidak perlu dompet; metode tulis perlu menghubungkan dompet (konfirmasi setiap transaksi) atau mengisi private key lokal (tanpa konfirmasi per transaksi), serta koin native cukup untuk gas.

## Langkah operasi

### 1. Isi alamat kontrak dan ABI, klik urai

Isi alamat dan tempel ABI di kartu "Kontrak dan ABI", lalu klik `Urai ABI`. Jika berhasil, di bawah tampil `Metode baca X · metode tulis Y`; kontrak yang sudah diurai disimpan di dropdown "Kontrak tersimpan" pada browser lokal untuk dipilih lain kali.

<figure><img src="../../.gitbook/assets/en-tool-call-abi.png" alt=""><figcaption><p>Tempel ABI untuk mengurai jumlah metode baca / tulis</p></figcaption></figure>

### 2. Pilih metode yang akan dipanggil

Kartu "Pilih metode" dibagi menjadi dua kelompok: baca dan tulis; tombolnya adalah signature lengkap, misalnya `balanceOf(address)` atau `transfer(address,uint256)`.

<figure><img src="../../.gitbook/assets/en-tool-call-methods.png" alt=""><figcaption><p>Metode baca dan tulis tercantum dalam dua kelompok</p></figcaption></figure>

### 3. Isi parameter dan baca

Setelah memilih metode baca, isi parameter sesuai petunjuk kolom (array dipisahkan koma), lalu klik `Baca`. Hasil muncul di kartu "Hasil eksekusi": `Total 1 kali: berhasil 1 · gagal 0`, di bawahnya urutan, status, dan nilai kembalian.

<figure><img src="../../.gitbook/assets/en-tool-call-read.png" alt=""><figcaption><p>Membaca balanceOf mengembalikan nilai uint256 mentah</p></figcaption></figure>

Nilai kembalian adalah nilai mentah on-chain, tidak dikonversi desimal: saldo ERC-20 harus dibagi `10^decimals` sendiri; nilai pada gambar dibagi 10^18 baru menjadi jumlah token.

### 4. Metode tulis: atur jumlah dan interval

Setelah memilih metode tulis, muncul kartu "Cara pemanggilan": `Jumlah panggilan` isi 1 untuk sekali, maksimal 50; `Interval per putaran (ms)` isi 0 berarti langsung mulai setelah putaran sebelumnya selesai, maksimal 60000 ms. Pilih salah satu cara tanda tangan — `Dompet terhubung (konfirmasi setiap transaksi)` atau `Private key lokal (tanpa konfirmasi per transaksi)`.

<figure><img src="../../.gitbook/assets/en-tool-call-loop.png" alt=""><figcaption><p>Metode tulis bisa diatur jumlah, interval, dan cara tanda tangan</p></figcaption></figure>

Sebelum menulis, klik `Panggilan statis (tanpa gas)` untuk mencoba sekali dan mendapatkan nilai kembalian atau alasan gagal; setelah yakin, klik `Kirim transaksi` atau `Ulangi transaksi N kali`. Klik `Berhenti` di tengah loop hanya memengaruhi putaran berikutnya; transaksi yang sudah terkirim tidak bisa ditarik.

## Hasil dan catatan

* Setiap putaran menunggu konfirmasi putaran sebelumnya sebelum mengirim berikutnya, urutannya sesuai on-chain; jika satu putaran gagal, default langsung berhenti — untuk tetap menjalankan semua putaran centang "Lanjutkan setelah satu putaran gagal".
* Jumlah panggilan maksimal 50 kali, interval maksimal 60000 ms; input di luar rentang ditahan saat tombol diklik.
* Private key hanya ditandatangani di memori halaman saat ini, tidak diunggah, tidak disimpan ke storage lokal, dan hilang saat refresh. Untuk skenario loop, isi hanya dompet sementara khusus operasi ini.
* Jika parameter adalah metode `payable`, `Koin native per putaran` dikirim bersama setiap transaksi; jumlah × nominal dipotong dari saldo.
* Metode baca selalu sekali baca, tanpa pengaturan jumlah dan interval, dan tidak memakai gas.

## FAQ

### Q: Apakah kontrak yang tidak open source/tidak terverifikasi bisa dipanggil?

**A:** Bisa. Alat ini hanya mengenal ABI dan tidak mensyaratkan kontrak terverifikasi; jika ABI tidak cocok dengan metode kontrak sebenarnya, panggilan akan gagal.

### Q: Mengapa hasil baca berupa deretan angka panjang?

**A:** Itu nilai mentah `uint256`. Nilai seperti saldo dan total supply harus dikonversi sesuai desimal token (umumnya 18) menjadi jumlah yang bisa dibaca manusia.

### Q: Apakah 50 kali loop dikirim bersamaan?

**A:** Tidak. Setiap putaran menunggu konfirmasi sebelumnya, mengikuti urutan nonce; interval mengatur waktu tunggu antarputaran.

### Q: Apakah private key yang diisi diunggah?

**A:** Tidak. Private key hanya ditandatangani lokal di browser, tidak diunggah dan tidak disimpan; hilang saat refresh atau halaman ditutup. Jangan memakai dompet berisi dana besar.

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
