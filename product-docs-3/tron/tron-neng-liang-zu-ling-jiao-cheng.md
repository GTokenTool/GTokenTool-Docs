# Tron: sewa energi

Alat sewa energy GTokenTool dipakai untuk membeli energy Tron per jam: pilih jumlah dan durasi, bayar dengan dompet, lalu energy didelegasikan ke alamat pembayar dan masuk sekitar **6 detik**. Satu transfer TRC-20 memakai sekitar 32.000 energy; menyewa energy biasanya lebih murah daripada membakar TRX langsung.

Jumlah sewa per transaksi mulai **65.000** hingga **2.000.000.000** energy; durasi mendukung 15 menit, 1 jam, 3 jam, dan 1 hari. Harga dihitung sesuai pasar dengan batas atas **100 sun / energy**; jika harga pasar melebihi batas, order berhenti.

## Persiapan

1. TronLink, atau dompet browser apa pun yang menginjeksi objek TRON.
2. TRX cukup di dompet untuk sewa dan biaya jaringan; delegasi energy ditujukan ke alamat pembayar.
3. Pastikan kebutuhan energy: satu transfer TRC-20 biasa sekitar 32.000 energy; sewa minimum 65.000.
4. Pilih jaringan "Mainnet".

## Langkah operasi

### 1. Buka halaman sewa energy

Buka halaman: [https://tron.gtokentool.com/energy](https://tron.gtokentool.com/energy)

Halaman menampilkan harga energy pasar saat ini, jumlah order minimum/maksimum, dan durasi yang didukung.

<figure><img src="../.gitbook/assets/en-tron2-energy-form.png" alt="Order sewa energy"><figcaption><p>Isi jumlah sewa dan durasi</p></figcaption></figure>

### 2. Hubungkan dompet

Klik "Hubungkan dompet" di kanan atas dan otorisasi TronLink. Energy didelegasikan ke alamat dompet pembayar; "tujuan pembayaran" di halaman adalah alamat penerima pasar, tidak perlu diisi.

### 3. Isi jumlah sewa

Isi jumlah energy yang diperlukan di "Jumlah sewa"; rentang per transaksi 65.000–2.000.000.000. Bisa juga memakai tombol pintasan untuk menambah 65.000, 100.000, atau 1.000.000 energy.

### 4. Pilih durasi

Durasi mendukung 15 menit, 1 jam, 3 jam, dan 1 hari. Semakin lama harganya hanya sedikit lebih tinggi; pilih sesuai kebutuhan aktual.

### 5. Periksa penawaran

Setelah diisi, di kanan tampil info order, jumlah yang harus dibayar, dan "perkiraan jumlah transfer". Penawaran dihitung dengan harga tetap; harga transaksi aktual mengikuti harga pasar saat order, dengan perlindungan batas 100 sun / energy.

Contoh: sewa 100.000 energy, 1 jam, penawaran halaman sekitar **8,75 TRX**, diperkirakan cukup untuk 3 transfer TRC-20 biasa.

<figure><img src="../.gitbook/assets/en-tron2-energy-quote.png" alt="Penawaran energy"><figcaption><p>Info order, jumlah bayar, dan perkiraan jumlah transfer</p></figcaption></figure>

### 6. Bayar dan pastikan masuk

Klik "Bayar sekarang" dan konfirmasi transaksi di dompet. Setelah pembayaran berhasil, energy biasanya masuk sekitar 6 detik; halaman melakukan polling hingga 90 detik. Setelah masuk, transaksi bisa dilanjutkan.

{% hint style="info" %}
Energy adalah hak pakai yang dibeli untuk durasi tetap, otomatis kedaluwarsa, tanpa perlu staking TRX dan tanpa masa tunggu pencairan.
{% endhint %}

## Hasil dan catatan

* Energy dibeli sesuai harga pasar, minimum 65.000 per transaksi, harga maksimum 100 sun / energy.
* Order hanya dibuat jika bisa dieksekusi pada harga penawaran; eksekusi sebagian tidak diterima; sewa yang gagal tidak memotong dana.
* Energy didelegasikan ke alamat dompet pembayar dan biasanya masuk sekitar 6 detik.
* Transfer TRC-20 memakai energy; bandwidth hanya menutup ukuran transaksi. Tetap disarankan menyisakan sedikit TRX di dompet.
* Energy kedaluwarsa saat durasi habis; buat order baru jika masih perlu.

## FAQ

### Q: Apakah biaya dipotong jika sewa gagal?

**A:** Tidak. Order hanya dibuat jika bisa dieksekusi; eksekusi sebagian tidak diterima; sewa yang tidak terjadi tidak menimbulkan biaya.

### Q: Apakah sewa energy perlu staking TRX?

**A:** Tidak. Anda membeli energy untuk durasi tetap, kedaluwarsa saat habis, tanpa staking dan tanpa masa tunggu pencairan.

### Q: Mengapa minimum 65.000?

**A:** Pasar menolak order 64.000 ke bawah, sehingga alat menetapkan batas 65.000 agar tidak membuat order yang pasti gagal.

### Q: Berapa lama energy masuk?

**A:** Biasanya sekitar 6 detik. Halaman melakukan polling hingga 90 detik; setelah masuk, langsung diberitahukan bahwa transaksi bisa dilanjutkan.

### Q: Perlu energy atau bandwidth?

**A:** Transfer TRC-20 memakai energy; bandwidth hanya menutup ukuran transaksi. Jika keduanya kurang, transaksi gagal, jadi tetap disarankan menyisakan TRX.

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
