---
description: Tanpa menghubungkan dompet, masukkan alamat token untuk melihat otoritas, metadata, konsentrasi kepemilikan, dan pool likuiditas.
---

# Solana: analisis keamanan kontrak

Alat analisis keamanan kontrak membaca otoritas, konsentrasi kepemilikan, pool likuiditas, dan info dasar sebuah token Solana, lalu menandai item berisiko. Cocok sebagai pemeriksaan risiko putaran pertama sebelum membeli atau bekerja sama; kesimpulan penting tetap harus diverifikasi ulang on-chain atau dari sumber resmi proyek.

Fitur ini gratis dan tidak perlu menghubungkan dompet. Hasil analisis hanya untuk referensi dan bukan saran investasi.

## Persiapan

1. Alamat kontrak token yang akan dianalisis. Dapatkan dari kanal resmi proyek, dan pastikan alamat tidak salah sebelum melihat hasil.
2. Tidak perlu menghubungkan dompet dan tidak berbayar.

## Langkah operasi

### 1. Buka halaman analisis keamanan kontrak, pilih jaringan yang benar

Di alat Solana GTokenTool, buka "Analisis keamanan kontrak" (menu "Risiko keamanan kontrak" di manajemen token kanan). Pastikan jaringan di kanan atas adalah **Solana Mainnet**. Fitur ini bisa dipakai tanpa menghubungkan dompet.

<figure><img src="../../.gitbook/assets/en-soltokb-audit-page.png" alt=""><figcaption><p>Pilih jaringan yang benar</p></figcaption></figure>

### 2. Masukkan alamat token, klik "Analisis"

Tempel alamat kontrak token yang akan diperiksa di kotak "Alamat token", lalu klik "Analisis".

<figure><img src="../../.gitbook/assets/en-soltokb-audit-analyze.png" alt=""><figcaption><p>Masukkan token, klik analisis</p></figcaption></figure>

### 3. Lihat info dasar dan analisis risiko

Setelah analisis selesai, halaman menampilkan berurutan:

**Info dasar**: nama token, simbol, alamat kontrak, total supply, serta chain, desimal token, mode token (misalnya SPL Token 2022), alamat pembuat, dan deskripsi. Periksa dulu apakah nama, simbol, supply, desimal, dan jenis program token sesuai info resmi. Ikon yang sama saja tidak membuktikan token yang sama.

**Analisis risiko**: kanan atas merangkum jumlah item "aman" dan "berisiko"; di bawahnya hasil pemeriksaan per item, masing-masing ditandai "aman" atau "berisiko":

* **Kontrak open source**: program token di-deploy on-chain; setelah terbit, kontrak itu sendiri tidak bisa diubah.
* **Otoritas mint**: selama otoritas masih aktif, pembuat bisa menambah supply kapan saja.
* **Otoritas freeze**: selama otoritas masih aktif, pembuat bisa membekukan akun pemegang mana pun.
* **Metadata dapat diubah**: selama metadata masih bisa diubah, nama, simbol, atau ikon bisa diganti nanti.
* **Porsi 10 pemegang teratas**: total proporsi 10 alamat pemegang teratas. Proporsi tinggi berarti konsentrasi tinggi dan penjualan besar mudah menekan harga.

<figure><img src="../../.gitbook/assets/en-soltokb-audit-risk.png" alt=""><figcaption><p>Info dasar dan analisis risiko</p></figcaption></figure>

### 4. Lihat pool likuiditas dan distribusi kepemilikan

Lanjutkan ke bawah:

**Pool likuiditas**: mencantumkan pool likuiditas token dan jumlahnya. Jika tidak ada pool, tampil "belum ada data".

**Distribusi kepemilikan**: menampilkan jumlah alamat pemegang, porsi 10 teratas, serta peringkat, alamat, proporsi, dan jumlah kepemilikan 10 alamat teratas.

<figure><img src="../../.gitbook/assets/en-soltokb-audit-holders.png" alt=""><figcaption><p>Pool likuiditas dan distribusi kepemilikan</p></figcaption></figure>

## Cara membaca hasil

* Selama otoritas mint, freeze, dan metadata masih aktif, pemegang masih bisa mengubah supply, membekukan akun, atau mengubah metadata. Halaman juga mengingatkan: token yang bisa menambah supply dan mengubah tarif berisiko besar — misalnya tarif jual diubah menjadi 99% sehingga token tidak bisa dijual ("honeypot"); penambahan supply juga bisa menimbulkan kondisi serupa.
* Semakin tinggi porsi 10 pemegang teratas, semakin terkonsentrasi kepemilikan dan semakin besar dampak penjualan whale terhadap harga.
* Alat ini hanya pemeriksaan putaran pertama; hasilnya referensi dan bukan saran investasi. Verifikasi kesimpulan penting di block explorer atau sumber resmi proyek.

## FAQ

### Q: Apakah analisis keamanan kontrak perlu menghubungkan dompet?

**A:** Tidak. Cukup masukkan alamat token untuk menganalisis.

### Q: Apakah analisis keamanan kontrak berbayar?

**A:** Tidak; halaman menampilkan biaya layanan "gratis".

### Q: Jika hasilnya "aman", apakah aman untuk membeli?

**A:** Tidak bisa disimpulkan begitu. Hasil analisis hanya untuk pemeriksaan risiko putaran pertama dan bukan saran investasi; kesimpulan penting tetap perlu diverifikasi on-chain atau dari sumber resmi.

## Terhubung dengan GTokenTool <a href="#lian-jie-gtokentool" id="lian-jie-gtokentool"></a>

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
