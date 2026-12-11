# Tron: kirim token massal

Alat kirim massal GTokenTool dipakai untuk mengirim TRX atau token TRC-20 dari **satu dompet** ke banyak alamat: tempel atau unggah alamat dan jumlah, periksa, lalu satu kali tanda tangan per batch. Cocok untuk airdrop, pembagian reward, dan transfer ke banyak alamat.

Biaya layanan platform **30 TRX / batch**, maksimal **200** alamat per batch, tidak dihitung per alamat; energy jaringan dihitung terpisah. TRX dan token TRC-20 memakai alur yang sama.

## Tutorial video

{% embed url="https://youtu.be/DQ1YmRUB7MM" %}

## Persiapan

1. TronLink, atau dompet browser apa pun yang menginjeksi objek TRON.
2. TRX atau token TRC-20 yang akan dikirim, dan daftar penerima; daftar cukup dua kolom: alamat, jumlah.
3. TRX cukup di dompet: biaya layanan 30 TRX per batch, ditambah energy jaringan; daftar lebih dari 200 alamat dipecah menjadi beberapa batch.
4. Pilih jaringan "Mainnet". Kontrak kirim massal hanya di-deploy di mainnet; fitur ini mati di testnet.

## Langkah operasi

### 1. Buka kirim massal dan hubungkan dompet

Buka halaman: [https://tron.gtokentool.com/batchSender](https://tron.gtokentool.com/batchSender)

Klik "Hubungkan dompet" di kanan atas dan otorisasi TronLink; jaringan tetap di "Mainnet".

<figure><img src="../.gitbook/assets/en-tron2-batch-connect.png" alt="Hubungkan dompet"><figcaption><p>Pastikan jaringan di kanan atas dan hubungkan dompet</p></figcaption></figure>

### 2. Pilih aset airdrop

* **Alamat token kosong**: mengirim TRX native.
* **Isi alamat kontrak TRC-20**: mengirim token tersebut. Pada pengiriman pertama, total batch ini perlu diotorisasi ke kontrak massal lebih dulu; setelah itu satu pemanggilan mentransfer kuota Anda per alamat, tanpa tanda tangan per alamat.

<figure><img src="../.gitbook/assets/en-tron2-batch-asset.png" alt="Pilih aset airdrop"><figcaption><p>Kosong = kirim TRX; isi alamat kontrak = kirim TRC-20</p></figcaption></figure>

### 3. Siapkan daftar penerima

Dua cara:

* Tempel langsung di kotak input, satu alamat per baris.
* Unggah file CSV, TXT, atau XLSX. Tabel cukup dua kolom: alamat, jumlah; `.xls` lama tidak didukung, simpan sebagai `.xlsx` atau CSV.

Halaman menyediakan templat daftar. Sebelum menghitung total, alamat duplikat otomatis digabung menjadi satu dan dicantumkan di halaman.

<figure><img src="../.gitbook/assets/en-tron2-batch-address.png" alt="Siapkan daftar penerima"><figcaption><p>Tempel daftar atau unggah CSV / TXT / XLSX</p></figcaption></figure>

### 4. Atur jumlah

Setelah daftar diisi, atur jumlah dengan dua cara:

* **Nominal seragam**: semua alamat mendapat nominal sama; isi lalu klik "Terapkan ke semua".
* **Acak rentang**: beri minimum dan maksimum; dibagikan acak per baris, maksimal 6 angka desimal.

Jumlah harus sesuai desimal token.

<figure><img src="../.gitbook/assets/en-tron2-batch-amount.png" alt="Atur jumlah"><figcaption><p>Nominal seragam atau acak rentang</p></figcaption></figure>

### 5. Periksa pratinjau dan biaya

"Pratinjau pasangan" mencantumkan setiap baris alamat dan jumlah; periksa baris demi baris sebelum mengirim.

Biaya terdiri dari dua bagian:

* **Biaya layanan**: maksimal 200 alamat per batch, tetap 30 TRX.
* **Energy jaringan**: diperkirakan per baris melalui dry-run on-chain; jika tidak ada data, memakai cadangan 32.000 energy, ditambah margin 10%.

Daftar lebih dari 200 alamat otomatis dipotong menjadi batch berurutan, masing-masing 30 TRX.

<figure><img src="../.gitbook/assets/en-tron2-batch-fee.png" alt="Periksa pratinjau dan biaya"><figcaption><p>Periksa pratinjau pasangan dan biaya lalu klik "Mulai airdrop"</p></figcaption></figure>

### 6. Tanda tangan dan kirim

Satu daftar hanya perlu konfirmasi tanda tangan sekali. Klik "Mulai airdrop", konfirmasi di popup TronLink; kanan bawah halaman menampilkan progres pengiriman dan status transaksi; setelah selesai hasil bisa diperiksa baris demi baris.

{% hint style="info" %}
Saat mengirim TRC-20, hanya total batch ini yang diotorisasi ke kontrak massal; kuota lain di dompet tidak tersentuh.
{% endhint %}

## Hasil dan catatan

* Batch sudah on-chain jika halaman menampilkan berhasil dan bisa diperiksa di [TronScan](https://tronscan.org) memakai hash transaksi atau alamat penerima.
* Maksimal 200 alamat per batch; daftar lebih panjang dipecah menjadi beberapa batch, masing-masing 30 TRX.
* Alamat duplikat otomatis digabung sebelum menghitung total agar satu orang tidak menerima pembayaran ganda.
* Kirim massal hanya mendukung mainnet; testnet tidak membuka fitur ini.
* Energy jaringan diperkirakan dengan dry-run; konsumsi aktual mengikuti on-chain.

## FAQ

### Q: Apakah kirim massal dihitung per alamat?

**A:** Tidak. Satu batch maksimal 200 alamat dikenakan 30 TRX, ditambah energy jaringan batch tersebut; batch berikutnya dikenakan 30 TRX lagi.

### Q: Bagaimana alamat duplikat ditangani?

**A:** Digabung menjadi satu sebelum menghitung total, dan hasil penggabungan dicantumkan di halaman.

### Q: Berapa maksimal alamat sekali kirim?

**A:** 200 per batch. Daftar lebih panjang otomatis dipotong menjadi batch berurutan, masing-masing 30 TRX.

### Q: Mengapa testnet tidak bisa kirim massal?

**A:** Kontrak massal hanya di-deploy dan dikonfigurasi di mainnet; fitur ini mati di testnet.

### Q: Apakah private key harus diserahkan ke platform?

**A:** Tidak. Setelah menghubungkan dompet, tanda tangan dilakukan dompet Anda sendiri; platform tidak menyimpan private key.

## Terhubung dengan GTokenTool

* **Komunitas Telegram**: [masuk grup resmi](https://t.me/gtokentool)
* **Twitter (X)**: [ikuti kabar terbaru](https://x.com/gtokentool)
* **Dokumentasi resmi**: [buka dokumentasi GitBook](https://docs.gtokentool.com/)
* **Kode open source**: [kunjungi repositori GitHub](https://github.com/Gtokentool/docs/blob/master/SUMMARY.md)
* **Tutorial video**: [berlangganan kanal YouTube](https://www.youtube.com/@GTokenTool)

> **Peringatan risiko dan penafian**
>
> GTokenTool berhak mengubah, memodifikasi, atau membatalkan pengumuman ini kapan saja dengan alasan apa pun tanpa pemberitahuan sebelumnya.
>
> Informasi di atas hanya untuk referensi. GTokenTool tidak merekomendasikan atau menjamin aset virtual, produk, atau promosi apa pun di platform ini. Harga aset virtual sangat fluktuatif, dan investasi serta perdagangan aset virtual mengandung risiko besar. **Berinvestasilah dengan hati-hati.**
