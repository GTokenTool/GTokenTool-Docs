---
description: "Keanggotaan market cap: dibuka di BNB Chain; setelah aktif, kuota bot kapitalisasi pasar lebih tinggi dan biaya per transaksi lebih murah"
---

# Keanggotaan market cap (khusus BNB)

Status keanggotaan market cap dicatat on-chain di BNB Chain: berganti perangkat atau browser, status tetap mengikuti dompet. Setelah aktif, [bot kapitalisasi pasar](market-cap-robot.md) mendapat kuota lebih tinggi, biaya layanan per transaksi lebih murah, dan saat memakai node publik tidak lagi dikenakan biaya per transaksi.

Halaman ini hanya menangani pembukaan dan pengecekan; bot itu sendiri ada di halaman "Bot kapitalisasi pasar". Keanggotaan hanya bisa dibuka di BNB Chain; biaya dibayar langsung oleh dompet yang terhubung ke kontrak, tanpa melewati backend apa pun.

## Persiapan

1. Satu dompet browser: MetaMask atau dompet EVM apa pun, beralih ke BNB Chain. Langkah pemasangan ada di [Cara memasang dompet MetaMask](../fu-zhu-xin-xi/metamask-installation.md).
2. Biaya pembukaan: harga dibaca real-time dari kontrak; saat ini keanggotaan bulanan 0,6 BNB (mengikuti tampilan halaman), dibayar dompet yang terhubung.
3. Alamat yang akan diaktifkan: default dompet saat ini; Anda juga bisa mengisi alamat orang lain untuk membantu mereka mengaktifkan.
4. Alamat referrer (opsional): isi alamat referrer yang valid; setelah aktif, Anda dan referrer masing-masing mendapat bonus waktu 20%. Anda juga bisa memakai tautan undangan.

## Langkah operasi

### 1. Hubungkan dompet dan pastikan di BNB Chain

Buka [Keanggotaan market cap](https://www.gtokentool.com/bot?chainId=56), hubungkan dompet di BNB Chain. Halaman menampilkan "Waktu kedaluwarsa" dan "Status transaksi"; alamat dompet default diisi dompet saat ini.

<figure><img src="../.gitbook/assets/en-vip-form-2026-12.png" alt=""><figcaption><p>Setelah dompet terhubung, isi alamat yang akan diaktifkan</p></figcaption></figure>

### 2. Pilih jenis pembukaan

Di "Jenis pembukaan" pilih keanggotaan bulanan; "Harga biaya" di kanan akan membaca biaya kali ini secara real-time dari kontrak.

<figure><img src="../.gitbook/assets/en-vip-type-2026-12.png" alt=""><figcaption><p>Pilih jenis pembukaan; harga dibaca real-time</p></figcaption></figure>

### 3. Opsional: isi referrer atau pakai tautan undangan

Jika mengisi alamat referrer yang valid, setelah aktif Anda dan referrer masing-masing mendapat bonus waktu 20%. "Tautan undangan saya" di bawah halaman otomatis dibuat setelah dompet terhubung; bagikan tautan tersebut, dan saat orang lain membukanya, alamat referrer otomatis terisi Anda.

<figure><img src="../.gitbook/assets/en-vip-invite-2026-12.png" alt=""><figcaption><p>Tautan undangan Anda dibuat setelah dompet terhubung</p></figcaption></figure>

### 4. Periksa harga dan aktifkan

Pastikan alamat dompet dan harga benar, klik "Aktifkan keanggotaan", lalu tanda tangani dan bayar di dompet. Setelah aktif, gunakan "Cek waktu kedaluwarsa keanggotaan" untuk melihat waktu kedaluwarsa; di bawah halaman tampil alamat bawahan dan waktu kedaluwarsa masing-masing.

## Hasil dan catatan

* Status keanggotaan tercatat on-chain di BNB Chain; berganti perangkat atau browser tetap terbaca.
* Pembukaan hanya dilakukan di BNB Chain; setelah aktif, bot kapitalisasi pasar di chain EVM lain juga bisa memakai node publik tanpa biaya per transaksi.
* Biaya dibayar dompet yang terhubung; mengisi alamat orang lain berarti membantu mereka mengaktifkan.
* Bonus referral berupa tambahan waktu 20% untuk kedua pihak; alamat referrer harus valid.
* Halaman ini hanya menangani pembukaan dan pengecekan; untuk menjalankan bot, buka [Bot kapitalisasi pasar](market-cap-robot.md).

## FAQ

### Q: Apakah bot bisa dipakai tanpa keanggotaan?

**A:** Bisa, tetapi kuota lebih rendah dan biaya layanan per transaksi lebih tinggi. Keanggotaan terutama membeli kuota dan biaya per transaksi yang lebih rendah.

### Q: Di mana status keanggotaan dicatat?

**A:** Di on-chain BNB Chain; bot juga hanya membaca info keanggotaan dari BNB Chain.

### Q: Apakah perlu mengaktifkan ulang setelah ganti browser?

**A:** Tidak. Keanggotaan ada on-chain; hubungkan dompet yang sama dan status terbaca, tidak bergantung pada browser.

### Q: Apakah bisa mengaktifkan untuk orang lain?

**A:** Bisa. Isi alamat mereka; biaya tetap dibayar dompet yang terhubung.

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
