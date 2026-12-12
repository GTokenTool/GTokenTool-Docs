---
description: "Token bunga majemuk pemegang: saldo bertambah dengan bunga harian majemuk dalam periode tertentu, biaya deploy BSC 0,05 BNB"
---

# Token bunga majemuk pemegang

Dalam periode yang ditentukan, token bunga majemuk pemegang membuat saldo pemegang terus bertambah dengan bunga harian majemuk: saldo otomatis naik seiring waktu, berhenti bertambah saat periode berakhir dan mempertahankan nilai akhir, tanpa turun kembali ke pokok.

## Tutorial video

{% embed url="https://youtu.be/i4z7KIMp0WI" %}

Jenis ini cocok untuk proyek dengan insentif kepemilikan jangka panjang yang jelas. Parameter bunga bisa diatur saat deploy, atau dibiarkan mati dulu lalu diatur kemudian di konsol token; setelah bunga berjalan, parameter terkunci.

## Persiapan

1. Satu dompet EVM: MetaMask atau dompet ekstensi browser apa pun yang mendukung jaringan tujuan. Langkah pemasangan ada di [Cara memasang dompet MetaMask](../fu-zhu-xin-xi/metamask-installation.md).
2. Biaya: biaya deploy platform token bunga pemegang di BSC adalah **0,05 BNB**; jaringan lain mengikuti halaman pembuatan. Gas on-chain dibayar terpisah.
3. Informasi token: nama, simbol, desimal (default 18), dan total supply. Desimal dan total supply tidak bisa diubah setelah on-chain.
4. Dompet marketing: alamat penerima pajak marketing; klik "Pakai dompet saat ini" untuk mengisi cepat.
5. Parameter bunga: bunga harian, waktu mulai berlaku, dan jumlah hari berlaku; jika tidak dinyalakan, tidak ada bunga setelah deploy.

## Langkah operasi

### 1. Pilih jaringan dan hubungkan dompet

Buka halaman penerbitan [https://www.gtokentool.com/tokenfactory?chainId=56](https://www.gtokentool.com/tokenfactory?chainId=56), pilih jaringan di menu atas, klik "Hubungkan dompet" di kanan atas, lalu pilih **Injected** (dompet ekstensi browser seperti MetaMask).

<figure><img src="../.gitbook/assets/en-bsc-network-2026-12.png" alt=""><figcaption><p>Pilih jaringan di menu jaringan bagian atas</p></figcaption></figure>

<figure><img src="../.gitbook/assets/en-bsc-connect-2026-12.png" alt=""><figcaption><p>Pilih Injected saat menghubungkan dompet</p></figcaption></figure>

### 2. Pilih bunga pemegang dan isi informasi dasar

Di "Pilih jenis token" klik **Bunga pemegang (majemuk)**, lalu isi nama token, simbol, desimal, total supply, dan alamat dompet marketing.

<figure><img src="../.gitbook/assets/en-interest-form1-2026-12.png" alt=""><figcaption><p>Pilih bunga pemegang dan isi informasi dasar</p></figcaption></figure>

### 3. Atur bunga dan biaya

Di "Opsi fitur", buka "Pengaturan bunga majemuk": isi bunga majemuk harian, waktu mulai berlaku, dan jumlah hari berlaku; setelah periode berakhir, saldo berhenti bertambah dan mempertahankan nilai akhir.

Selanjutnya atur pajak beli/jual dan buyback marketing sesuai kebutuhan. Logika transaksi token berbunga lebih kompleks dan gas-nya lebih tinggi daripada token standar.

<figure><img src="../.gitbook/assets/en-interest-form2-2026-12.png" alt=""><figcaption><p>Atur parameter bunga dan biaya</p></figcaption></figure>

### 4. Periksa biaya lalu deploy

Pastikan "Biaya layanan deploy platform kali ini" **0,05 BNB**, dan biaya jaringan dompet dihitung terpisah. Klik "Buat token", periksa jaringan, biaya platform, dan gas di dompet, konfirmasi transaksi, lalu tunggu on-chain.

<figure><img src="../.gitbook/assets/en-interest-fee-2026-12.png" alt=""><figcaption><p>Periksa biaya platform lalu klik "Buat token"</p></figcaption></figure>

### 5. Setelah deploy selesai

Halaman menampilkan alamat kontrak dan pintu masuk "Manajemen token". Agar token bisa diperdagangkan, tambahkan likuiditas lewat alat pembuatan pool.

## Hasil dan catatan

* Parameter bisa diubah sebelum bunga berjalan; begitu bunga dimulai, parameter terkunci dan tidak bisa diubah.
* Mematikan bunga hanya menghentikan penambahan bunga; setelah itu masih bisa dinyalakan kembali.
* Setelah periode berakhir, saldo berhenti bertambah dan mempertahankan nilai akhir, tidak turun ke pokok.
* Jika bunga tidak dinyalakan saat deploy, bisa diatur kemudian di konsol token.
* Kontrak berbunga ber-gas lebih tinggi, sehingga tidak cocok untuk transaksi sering di chain ber-gas mahal.

## FAQ

### Q: Apakah bunga bisa diubah setelah berjalan?

**A:** Tidak. Bunga bisa diubah sebelum dimulai; setelah berjalan, parameter terkunci.

### Q: Apa yang terjadi jika bunga dimatikan?

**A:** Hanya penambahan bunga yang berhenti; saldo mempertahankan nilai saat ini dan bunga bisa dinyalakan lagi nanti.

### Q: Apa yang terjadi saat periode berakhir?

**A:** Pertumbuhan berhenti, saldo mempertahankan nilai akhir, dan tidak turun kembali ke pokok.

### Q: Apakah token langsung bisa diperdagangkan setelah terbit?

**A:** Belum. Tambahkan likuiditas lewat alat pembuatan pool terlebih dahulu agar token bisa diperdagangkan.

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

