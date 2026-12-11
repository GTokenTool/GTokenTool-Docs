---
description: Membuat token di Flap dan melakukan pembelian pertama dari beberapa dompet dalam blok yang sama; mendukung bundling pasar internal saja atau langsung ke pasar luar, token standar/berpajak, vault, dan alamat vanity.
---

# Flap: buat token dan bundling buy

**Pasar internal Flap GTokenTool** mengemas "pembuatan token Flap" dan "pembelian pasar internal dari beberapa dompet" menjadi satu batch transaksi; pembuatan dan pembelian diusahakan masuk blok yang sama. Halaman menyediakan dua cara peluncuran:

* **Bundling pasar internal saja**: pembuatan dan pembelian pasar internal selesai di blok yang sama, tanpa beralih ke pasar luar;
* **Buat dan langsung ke pasar luar**: setelah pasar internal terisi penuh, lanjut pembelian pertama di PancakeSwap (minimal 3 dompet).

Seluruh proses **tidak memerlukan dompet browser**; pembayaran dan pembuatan dilakukan oleh dompet yang diimpor atau dibuat di halaman, dan private key hanya ditandatangani lokal.

## Tutorial video

{% embed url="https://youtu.be/_ojrVjQIZ9g" %}

## Persiapan

1. Satu komputer atau ponsel.
2. Dompet BSC ([Cara memasang dompet MetaMask](../fu-zhu-xin-xi/metamask-installation.md)).
3. Beberapa alamat dompet **baru**: dompet pertama membuat dan membayar; bundling pasar internal saja minimal 1 dompet, buat dan langsung ke pasar luar minimal 3 dompet (1 pembuat, 1 pasar internal, 1 pasar luar).
4. Dompet pertama harus punya BNB cukup: biaya layanan + biaya pembuatan + gas; dompet lain masing-masing menyisakan sekitar 0,001 BNB gas.
5. Nominal pembelian setiap dompet.

{% hint style="info" %}
Nama token, alamat, dan saldo pada tangkapan layar artikel ini hanya demonstrasi; saat operasi, ganti dengan token dan dompet Anda sendiri.
{% endhint %}

## Langkah operasi

### 1. Buka pasar internal Flap dan pilih cara peluncuran

Buka `https://www.gtokentool.com/flap`, pastikan jaringan di kanan atas **BNB Chain**.

Di "Cara peluncuran" pilih:

* **Bundling pasar internal saja**: hanya pembuatan + pembelian pasar internal, tanpa beralih ke pasar luar;
* **Buat dan langsung ke pasar luar**: setelah pasar internal terisi penuh, lanjut pembelian pertama di PancakeSwap — minimal 3 dompet (1 pembuat, 1 pasar internal, 1 pasar luar).

<figure><img src="../.gitbook/assets/en-bz-flap-page-top.png" alt=""><figcaption><p>Pasar internal Flap: pastikan jaringan dulu, lalu pilih cara peluncuran</p></figcaption></figure>

<figure><img src="../.gitbook/assets/en-bz-flap-launch-mode.png" alt=""><figcaption><p>Cara peluncuran: bundling pasar internal saja / buat dan langsung ke pasar luar</p></figcaption></figure>

### 2. Siapkan dompet

Di "Dompet massal" klik "Buat dompet" atau "Impor dompet":

* **Buat dompet**: isi jumlah lalu klik "Buat"; dompet disimpan terenkripsi di browser lokal. Segera ekspor private key setelah dibuat.
* **Impor dompet**: tempel satu private key per baris.

Dompet pertama membuat dan membayar seluruh biaya layanan; setiap dompet menyisakan sekitar 0,001 BNB gas. Setelah siap, klik "Berikutnya".

<figure><img src="../.gitbook/assets/en-bz-flap-wallets-step.png" alt=""><figcaption><p>01 Siapkan dompet: buat atau impor dompet; dompet pertama membuat dan membayar</p></figcaption></figure>

### 3. Isi info token

Di "Info token" isi:

* **Logo / URL media**: unggah gambar atau tempel tautan; mendukung JPG / PNG / GIF / SVG, disarankan tidak lebih dari 1M.
* **Nama token / simbol token / deskripsi**.
* **Koin base pool**: default BNB (koin native); Anda juga bisa memilih koin umum/token saham yang tercantum, atau menempel alamat kontrak token.
* **Situs / X / Telegram**: opsional.

Setelah terisi, "Berikutnya" menjadi aktif; jika gambar atau nama belum ada, bagian atas wizard akan menunjukkan apa yang kurang.

<figure><img src="../.gitbook/assets/en-bz-flap-token-details.png" alt=""><figcaption><p>02 Isi token: logo, nama, simbol, deskripsi, koin base pool, dan tautan sosial</p></figcaption></figure>

### 4. Atur pajak (opsional)

Jika tidak perlu pajak transaksi, lewati saja. Jika perlu token berpajak, centang "Aktifkan pajak", lalu isi:

* **Tarif beli / tarif jual**: 1%–10%;
* **Periode perlindungan anti "mine, withdraw, sell"**: 0–365 hari; 0 berarti tidak aktif;
* **Alokasi pajak**: bagian dompet, burn, dividen, likuiditas — **totalnya harus 100%**;
* **Dompet penerima**: wajib jika bagian dompet bukan 0;
* **Kepemilikan minimum untuk dividen**: default 10.000 token;
* **Mata uang dividen**: mengikuti koin penggalangan, token ini sendiri, atau token kustom.

Halaman menampilkan "total saat ini x%" secara real-time; hanya 100% yang bisa dilanjutkan.

<figure><img src="../.gitbook/assets/en-bz-flap-tax-allocation.png" alt=""><figcaption><p>Total empat alokasi pajak harus 100%</p></figcaption></figure>

### 5. Aktifkan vault (opsional)

Jika perlu mengatur pajak sesuai aturan vault, centang "Aktifkan vault" di bawah "Tampilkan pengaturan lainnya". Vault memerlukan pajak aktif dan koin base pool BNB.

Urutan: pilih pabrik vault (atau tempel alamat) → klik "Baca parameter vault" → isi kolom sesuai kebutuhan vault → lanjutkan. Jika tidak perlu vault, biarkan tidak dicentang.

<figure><img src="../.gitbook/assets/en-bz-flap-vault.png" alt=""><figcaption><p>Vault bersifat opsional; pajak harus aktif dan koin base pool BNB</p></figcaption></figure>

### 6. Atur pembelian

Setelah masuk "Atur pembelian", halaman membagi dompet menjadi kelompok pasar internal dan pasar luar (jika memilih "Bundling pasar internal saja", hanya ada pasar internal):

* Setiap dompet yang ikut wajib mengisi **nominal pembelian lebih dari 0**;
* Jika nominal sama, gunakan "Nominal pembelian seragam" + "Terapkan ke semua";
* Untuk membeli sesuai saldo, klik "Semua sesuai saldo maksimum";
* Token standar punya **batas kepemilikan per dompet (sekitar 2% total supply)**: jika ingin mengisi pasar internal sekaligus, halaman menunjukkan berapa dompet lagi yang kurang dan bisa membuatnya otomatis;
* Token berpajak tidak punya batas kepemilikan per dompet; pembelian terakhir mengisi pasar internal sampai penuh.

Dompet pertama membuat dan membayar seluruh biaya layanan, dan boleh ikut membeli; dompet lain dibagi untuk pembelian pasar internal dan pasar luar.

<figure><img src="../.gitbook/assets/en-bz-flap-buy-settings.png" alt=""><figcaption><p>03 Atur pembelian: isi nominal per baris; halaman merangkum biaya</p></figcaption></figure>

### 7. Periksa dan buat

Setelah masuk "Periksa dan buat", klik **Periksa konfigurasi**:

* Pemeriksaan akan menghasilkan alamat vanity untuk pembuatan ini (sufiks token berpajak 7777, token standar 8888, ditambang otomatis oleh alat);
* Seluruh batch disimulasikan; **pemeriksaan tidak mengirim transaksi dan tidak memotong biaya**;
* Setelah pemeriksaan lolos, "Konfirmasi buat" baru menjadi aktif.

Klik **Konfirmasi buat**; halaman menandatangani dan mengirim secara lokal: biaya layanan platform, pembuatan token, dan pembelian tiap dompet masuk ke bundle yang sama. Setelah berhasil, muncul "sudah mengirim x transaksi" dan alamat kontrak token hasil pembuatan.

<figure><img src="../.gitbook/assets/en-bz-flap-review-create.png" alt=""><figcaption><p>04 Periksa dan buat: periksa konfigurasi dulu, lalu konfirmasi pembuatan</p></figcaption></figure>

<figure><img src="../.gitbook/assets/en-bz-flap-check-passed.png" alt=""><figcaption><p>Pemeriksaan lolos: belum ada transaksi yang dikirim dan belum ada biaya</p></figcaption></figure>

<figure><img src="../.gitbook/assets/en-bz-flap-created.png" alt=""><figcaption><p>Pembuatan berhasil: alamat token dan langkah yang selesai ditampilkan</p></figcaption></figure>

## Hasil dan catatan

* "Bundling pasar internal saja" hanya membuat + membeli di pasar internal; "Buat dan langsung ke pasar luar" melanjutkan pembelian pertama di PancakeSwap dan memerlukan minimal 3 dompet.
* Token standar dibatasi sekitar 2% total supply per dompet; untuk mengisi pasar internal sampai penuh, perlu beberapa dompet berbagi. Token berpajak tidak punya batas ini.
* Sufiks vanity dihasilkan otomatis: berpajak 7777, standar 8888. Pemeriksaan konfigurasi hanya menghitung dan mensimulasikan, tidak mengirim transaksi dan tidak memotong biaya.
* Biaya layanan ≤10 alamat 0,03 BNB/alamat, >10 alamat 0,005 BNB/alamat, dibayar dompet pertama; gas dan nominal pembelian tiap dompet dihitung terpisah.
* Private key hanya ditandatangani lokal; gunakan dompet baru dan ganti setelah pembuatan selesai.

## FAQ

### Q: Bagaimana memilih dua cara peluncuran?

**A:** Jika hanya ingin membuat dan membeli pertama di pasar internal, pilih "Bundling pasar internal saja"; jika ingin setelah pasar internal penuh langsung ada pembelian pertama di PancakeSwap, pilih "Buat dan langsung ke pasar luar" dan siapkan minimal 3 dompet.

### Q: Mengapa token standar menampilkan "kurang berapa dompet"?

**A:** Token standar membatasi sekitar 2% total supply per dompet. Untuk mengisi pasar internal sekaligus, diperlukan cukup dompet untuk berbagi; halaman menunjukkan berapa yang kurang dan bisa membuatnya otomatis. Token berpajak tidak punya batas per dompet ini.

### Q: Bagaimana biaya layanan fitur ini?

**A:** Biaya bertingkat: 10 alamat atau kurang **0,03 BNB/alamat**, lebih dari 10 alamat semuanya **0,005 BNB/alamat**, dibayar dompet pertama. Biaya pembuatan, nominal pembelian, dan gas tiap dompet dihitung terpisah.

### Q: Apakah "Periksa konfigurasi" memotong biaya?

**A:** Tidak. Pemeriksaan hanya menghitung alamat vanity dan menyimulasikan seluruh batch, tanpa mengirim transaksi atau memotong biaya; biaya baru muncul saat menekan "Konfirmasi buat".

### Q: Apa itu alamat vanity?

**A:** Flap mewajibkan alamat token yang dibuat punya sufiks tetap: token berpajak 7777, token standar 8888. Alat menambang salt otomatis saat "Periksa konfigurasi", tanpa operasi manual.

### Q: Apakah vault wajib diaktifkan?

**A:** Tidak. Vault adalah fitur lanjutan untuk mengatur pajak sesuai aturan vault yang dipilih; pajak harus aktif dan koin base pool BNB. Untuk penerbitan biasa, biarkan tidak dicentang.

### Q: Apakah private key aman?

**A:** Private key hanya ditandatangani di browser lokal dan tidak diunggah ke server. Gunakan dompet baru khusus dan ganti setelah pembuatan selesai.

## Terhubung dengan GTokenTool <a href="#lian-jie-gtokentool" id="lian-jie-gtokentool"></a>

* **Komunitas Telegram**: [klik untuk masuk grup resmi](https://t.me/gtokentool)
* **Twitter (X)**: [ikuti kami untuk kabar terbaru](https://x.com/gtokentool)
* **Dokumentasi resmi**: [buka dokumentasi GitBook](https://docs.gtokentool.com/)
* **Kode open source**: [kunjungi repositori GitHub](https://github.com/GTokenTool/GTokenTool-Docs)
* **Tutorial video**: [berlangganan kanal YouTube](https://www.youtube.com/@GTokenTool)

> Peringatan risiko dan penafian
>
> GTokenTool berhak mengubah, memodifikasi, atau membatalkan pengumuman ini kapan saja dengan alasan apa pun tanpa pemberitahuan sebelumnya.
>
> Informasi di atas hanya untuk referensi. GTokenTool tidak merekomendasikan atau menjamin aset virtual, produk, atau promosi apa pun di platform ini. Harga aset virtual sangat fluktuatif, dan investasi serta perdagangan aset virtual mengandung risiko besar. **Berinvestasilah dengan hati-hati.**
