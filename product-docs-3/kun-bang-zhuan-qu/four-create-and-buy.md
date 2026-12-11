---
description: Membuat token di Four.meme sekaligus melakukan pembelian pertama dari beberapa dompet dalam blok yang sama. Mendukung unggah logo, pajak kustom, dan nominal pembelian per dompet.
---

# FOUR: buat token dan bundling buy

**Zona Four GTokenTool** mengemas "pembuatan token Four.meme" dan "pembelian pertama beberapa dompet" menjadi satu batch transaksi: transaksi pembuatan dan pembelian tiap dompet diusahakan masuk blok yang sama untuk mengurangi celah front-running antara pembuatan token dan pembelian pertama.

Seluruh proses **tidak memerlukan dompet browser**; pembayaran dan pembuatan dilakukan oleh dompet yang Anda impor atau buat di halaman, dan private key hanya ditandatangani secara lokal.

## Tutorial video

{% embed url="https://youtu.be/Z6dwlMSAwb0?si=6PkKVAq0GoyS4xI9" %}

## Persiapan

1. Satu komputer atau ponsel.
2. Dompet BSC ([Cara memasang dompet MetaMask](../fu-zhu-xin-xi/metamask-installation.md)).
3. Beberapa alamat dompet **baru**: minimal 1 (untuk membuat dan membayar); jika ingin beberapa dompet ikut pembelian pertama, siapkan lebih banyak.
4. Dompet pertama harus punya BNB cukup: biaya layanan + biaya pembuatan + gas; dompet lain masing-masing menyisakan sekitar 0,001 BNB gas.
5. Nominal pembelian setiap dompet (BNB atau koin base pool yang dipilih).

{% hint style="info" %}
Nama token, alamat, dan saldo pada tangkapan layar artikel ini hanya demonstrasi; saat operasi, ganti dengan token dan dompet Anda sendiri.
{% endhint %}

## Langkah operasi

### 1. Buka Zona Four dan pastikan jaringan

Buka `https://www.gtokentool.com/bundle`, pastikan jaringan di kanan atas **BNB Chain**.

Zona Four hanya tersedia di mainnet BNB Chain; jika muncul pemberitahuan "hanya BNB Chain" di atas halaman, ganti jaringan dulu.

<figure><img src="../.gitbook/assets/en-kunbang-four-create-01.png" alt=""><figcaption><p>Zona Four: buat token Four.meme dan lakukan pembelian pertama banyak dompet dalam blok yang sama</p></figcaption></figure>

### 2. Isi info token dan unggah logo

Di "Info token" isi:

* **Logo URL**: tempel tautan gambar `static.four.meme` yang diperoleh setelah mengunggah di Four.meme; lihat [Tutorial unggah logo FOURMEME](fourmeme-upload-logo.md). Mendukung JPG / PNG / GIF / SVG, disarankan tidak lebih dari 1 MB.
* **Nama token**: misalnya `Token Demo Zona Four`.
* **Simbol token**: misalnya `FOURDEMO`.
* **Deskripsi**: satu kalimat tentang token ini.
* **Situs / X / Telegram**: opsional; jika diisi, akan ditulis ke parameter pembuatan.

<figure><img src="../.gitbook/assets/en-kunbang-four-create-02.png" alt=""><figcaption><p>Isi info token, unggah logo, tautan sosial opsional</p></figcaption></figure>

### 3. Pilih koin base pool

"Koin base pool" default **BNB**, langsung dibeli dengan BNB; Anda juga bisa memilih USDT, USD1, BUSD, U, DOGE, FIST dari dropdown, atau menempel alamat kontrak token.

Di sisi kanan ditampilkan total penggalangan, nominal tier pertama, dan tangga harga pool tersebut; parameter berbeda per pool dan mengikuti tampilan halaman.

<figure><img src="../.gitbook/assets/en-kunbang-four-create-03.png" alt=""><figcaption><p>Pilih koin base pool; total penggalangan dan tangga harga tampil di kanan</p></figcaption></figure>

### 4. Atur pajak (opsional)

Jika pajak tidak diaktifkan, token menjadi token standar tanpa potongan beli/jual. Jika perlu token berpajak, centang "Aktifkan pajak", lalu isi:

* **Tarif beli / tarif jual**: 1%–10%.
* **Tujuan pajak**: dompet (marketing/donasi), burn, dividen, dan buyback (tambah likuiditas) — **totalnya harus 100%**.
* **Alamat penerima bagian dompet**: wajib jika bagian dompet bukan 0.
* **Kepemilikan minimum dividen**: hanya pemegang di atas jumlah ini yang mendapat dividen, minimal 10.000 token.

Halaman menampilkan "total saat ini x%" secara real-time; hanya total 100% yang bisa dikirim.

<figure><img src="../.gitbook/assets/en-kunbang-four-create-04.png" alt=""><figcaption><p>Setelah pajak diaktifkan, total empat alokasi harus 100%</p></figcaption></figure>

### 5. Impor atau buat dompet

Di "Dompet massal" klik "Buat dompet" atau "Impor dompet":

* **Buat dompet**: isi jumlah lalu klik "Buat"; dompet disimpan terenkripsi di browser lokal. Segera ekspor private key setelah dibuat.
* **Impor dompet**: tempel satu private key per baris.

Catatan:

* Gunakan **alamat baru** untuk semua dompet;
* Dompet pertama bertanggung jawab membuat dan membayar seluruh biaya layanan, jadi saldonya harus cukup;
* Setiap dompet menyisakan sekitar 0,001 BNB untuk gas pembelian;
* Private key hanya ditandatangani lokal, tidak diunggah atau disimpan ke disk; ganti dompet setelah selesai.

<figure><img src="../.gitbook/assets/en-kunbang-four-create-05a.png" alt=""><figcaption><p>Manajemen dompet: impor private key atau buat dompet baru</p></figcaption></figure>

### 6. Atur nominal pembelian setiap dompet

Isi baris demi baris di kolom "Nominal pembelian (BNB)". Jika nominalnya sama, gunakan "Nominal pembelian seragam" + "Terapkan ke semua"; untuk membeli sesuai saldo, klik "Maks" di baris tersebut.

Halaman merangkum "total pembelian" dan biaya layanan. Contoh 3 dompet akan mengirim **5 transaksi**: pembuatan + biaya layanan + 3 pembelian.

<figure><img src="../.gitbook/assets/en-kunbang-four-create-05.png" alt=""><figcaption><p>Buat 3 dompet dan isi nominal pembelian per baris</p></figcaption></figure>

### 7. Klik "Buat dan beli pertama"

Setelah memastikan biaya layanan dan total pembelian, klik "Buat dan beli pertama". Halaman akan menjalankan:

1. Login tanda tangan ke API Four;
2. Unggah logo (jika memilih gambar lokal);
3. Menyiapkan parameter pembuatan;
4. Menghitung alamat token yang akan dihasilkan;
5. Simulasi seluruh batch: jika ada yang gagal, berhenti tanpa biaya;
6. Tanda tangan lokal dan kirim transaksi.

Setelah berhasil, di bawah ditampilkan **alamat kontrak token** hasil pembuatan; Anda bisa menyalinnya atau klik "Ke bot kapitalisasi pasar" dengan alamat tersebut.

<figure><img src="../.gitbook/assets/en-kunbang-four-create-06.png" alt=""><figcaption><p>Pastikan biaya layanan dan total pembelian, lalu klik buat dan beli pertama</p></figcaption></figure>

<figure><img src="../.gitbook/assets/en-bz-four-create-created.png" alt=""><figcaption><p>Pembuatan berhasil: alamat token dan langkah yang selesai ditampilkan</p></figcaption></figure>

## Hasil dan catatan

* Pembuatan, biaya layanan, dan pembelian pertama tiap dompet diusahakan masuk blok yang sama; umumnya terkonfirmasi dalam 1–2 menit, tetapi tidak menjamin harga terendah.
* Biaya layanan bertingkat per alamat: ≤10 alamat 0,03 BNB/alamat, >10 alamat 0,005 BNB/alamat, dibayar oleh dompet pertama; biaya pembuatan, nominal pembelian, dan gas tiap dompet dihitung terpisah.
* Jika simulasi seluruh batch gagal, proses berhenti tanpa biaya; setelah berhasil, simpan alamat kontrak token yang ditampilkan.
* Total empat alokasi pajak token berpajak harus 100%; setelah dibuat sulit diubah, periksa lagi sebelum mengirim.
* Private key hanya ditandatangani lokal; gunakan dompet baru dan ganti setelah pembuatan selesai.

## FAQ

### Q: Bagaimana biaya fitur ini?

**A:** Biaya bertingkat: 10 alamat atau kurang **0,03 BNB/alamat**, lebih dari 10 alamat semuanya **0,005 BNB/alamat**, dibayar oleh dompet pertama. Biaya pembuatan, nominal pembelian, dan gas tiap dompet dihitung terpisah.

### Q: Berapa BNB yang perlu disiapkan?

**A:** Dompet pertama harus menutup "seluruh biaya layanan + biaya pembuatan + nominal pembelian sendiri + gas"; dompet lain masing-masing menyiapkan "nominal pembelian + sekitar 0,001 BNB gas". "Total biaya layanan" dan "total pembelian" di halaman bisa langsung diperiksa.

### Q: Mengapa muncul "simulasi gagal"?

**A:** Penyebab umum: BNB salah satu dompet kurang, saldo koin base pool kurang, atau alokasi pajak tidak sama dengan 100%. Halaman menunjukkan transaksi ke berapa yang gagal; lengkapi sesuai petunjuk lalu coba lagi — tahap simulasi tidak memotong biaya.

### Q: Di mana melihat token setelah berhasil dibuat?

**A:** Halaman menampilkan alamat kontrak token; salin ke Four.meme atau block explorer untuk melihatnya. Setelah kurva bonding Four.meme mencapai 100%, token akan bermigrasi ke PancakeSwap; aturan detail mengikuti Four.meme resmi.

### Q: Bagaimana memilih token standar atau berpajak?

**A:** Jika tidak perlu pajak transaksi, biarkan "Aktifkan pajak" tidak dicentang; aktifkan jika perlu mekanisme marketing, dividen, burn, atau buyback. Total empat alokasi pajak harus 100%.

### Q: Apakah private key aman?

**A:** Private key hanya ditandatangani di browser lokal dan tidak diunggah ke server. Gunakan dompet baru khusus, ganti setelah pembuatan selesai, dan jangan memakainya di dompet penyimpanan aset jangka panjang.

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
