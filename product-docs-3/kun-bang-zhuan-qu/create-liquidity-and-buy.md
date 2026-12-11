---
description: "Membuat pool likuiditas PancakeSwap V2 sekaligus melakukan pembelian pertama dari beberapa dompet: pembuatan pool dan pembelian dikemas dalam blok yang sama."
---

# Buat pool sekaligus snipe beli (khusus BNB)

Token yang baru terbit belum punya harga karena belum ada pasangan trading — harga hanya ada di liquidity pool. **Buat pool sekaligus snipe beli** mengemas "pembuatan pool likuiditas V2" dan "pembelian pertama dari beberapa dompet" menjadi satu batch transaksi; transaksi pembuatan pool dan pembelian tiap dompet diusahakan masuk ke blok yang sama untuk mengurangi celah waktu yang bisa disusupi bot.

Seluruh proses **tidak memerlukan dompet browser**: pembuatan pool dan biaya platform dikirim oleh dompet pembuat yang private key-nya Anda isi, dan dompet pembeli ditambahkan lewat impor private key atau pembuatan baru. Private key hanya dipakai untuk menandatangani secara lokal.

## Persiapan

1. Satu komputer atau ponsel.
2. Dompet BSC ([Cara memasang dompet MetaMask](../fu-zhu-xin-xi/metamask-installation.md)).
3. Private key dompet pembuat: membuat pool, membayar biaya platform, dan gas.
4. Alamat dan jumlah penambahan pool TokenA (koin acuan) dan TokenB (token proyek).
5. Private key dompet yang ikut pembelian pertama dan nominal pembelian masing-masing.
6. Biaya layanan platform 0,005 BNB/alamat, dibayar oleh dompet pembuat; setiap dompet pembeli juga menyisakan sekitar 0,001 BNB untuk gas.

## Langkah operasi

### 1. Buka halaman dan pastikan jaringan

Buka [https://www.gtokentool.com/createLiquidityAndBuy?chainId=56](https://www.gtokentool.com/createLiquidityAndBuy?chainId=56), pastikan jaringan di kanan atas adalah **BNB Chain**.

Halaman tidak memerlukan koneksi dompet; dompet pembuat pool diimpor lewat private key pada langkah 2.

<figure><img src="../.gitbook/assets/en-bz-liqbuy-page.png" alt=""><figcaption><p>Buat pool sekaligus snipe beli: pembuatan pool dan pembelian pertama banyak dompet dalam blok yang sama</p></figcaption></figure>

### 2. Masukkan private key dompet pembuat

Isi private key (64 karakter heksadesimal, boleh dengan 0x) di "Private key dompet pembuat likuiditas".

Di bawahnya tampil **alamat dompet** dan **saldo BNB** yang sesuai dengan private key tersebut. Pembuatan pool, biaya platform, dan gas pembelian dompet pembuat semuanya diambil dari saldo ini, jadi pastikan cukup.

{% hint style="danger" %}
Gunakan dompet pembuat pool yang benar-benar baru, jangan dompet yang menyimpan aset jangka panjang; private key hanya ditandatangani secara lokal dan tidak diunggah atau disimpan ke disk.
{% endhint %}

<figure><img src="../.gitbook/assets/en-bz-liqbuy-creator-key.png" alt=""><figcaption><p>Masukkan private key dompet pembuat; halaman menampilkan alamat dan saldo BNB</p></figcaption></figure>

### 3. Isi parameter likuiditas

* **TokenA**: koin acuan, default WBNB; pilih koin umum dari dropdown atau tempel alamat kontrak ERC-20.
* **Jumlah TokenA**: jumlah koin acuan yang dimasukkan ke pool.
* **Alamat TokenB**: alamat kontrak token yang Anda terbitkan.
* **Jumlah TokenB**: jumlah token proyek yang dimasukkan ke pool.

Kedua jumlah menentukan harga pembukaan: `jumlah TokenA ÷ jumlah TokenB` adalah harga awal. Setelah diisi, halaman menampilkan simbol token, desimal, dan saldo dompet.

<figure><img src="../.gitbook/assets/en-bz-liqbuy-liquidity-params.png" alt=""><figcaption><p>Isi alamat dan jumlah penambahan pool TokenA / TokenB</p></figcaption></figure>

### 4. Atur sakelar trading (opsional)

Jika kontrak TokenB punya metode tanpa parameter seperti "buka trading" (misalnya `openTrading`), centang "Sakelar trading" dan isi nama metodenya. Setelah pool dibuat, metode ini akan dipanggil agar Anda tidak perlu membuka trading secara manual.

Jika tidak yakin TokenB punya metode tersebut, biarkan tidak dicentang.

<figure><img src="../.gitbook/assets/en-bz-liqbuy-trading-switch.png" alt=""><figcaption><p>Sakelar trading: memanggil metode tanpa parameter TokenB setelah pool dibuat untuk membuka swap</p></figcaption></figure>

### 5. Impor atau buat dompet pembeli

Di "Pengaturan parameter pembelian · Kotak alat", klik "Buat dompet" atau "Impor dompet":

* Nominal pembelian setiap dompet diisi langsung di kolom "Nominal pembelian" pada tabel, setiap baris wajib diisi;
* Jika nominalnya sama, gunakan "Nominal pembelian seragam" + "Terapkan ke semua";
* Setiap dompet menyisakan sekitar 0,001 BNB untuk gas;
* Biaya layanan platform dan biaya pembuatan pool dibayar oleh dompet pembuat di atas; dompet di tabel hanya menanggung pembelian dan gas masing-masing.

<figure><img src="../.gitbook/assets/en-bz-liqbuy-buy-wallets.png" alt=""><figcaption><p>Buat 3 dompet pembeli, isi nominal pembelian per baris</p></figcaption></figure>

### 6. Klik "Konfirmasi"

Pastikan "Total biaya layanan" (0,005 BNB/alamat) dan total pembelian, lalu klik "Konfirmasi".

Halaman akan mensimulasikan seluruh batch terlebih dahulu; jika ada satu transaksi gagal, proses berhenti tanpa memotong biaya. Setelah simulasi lolos, transaksi ditandatangani secara lokal dan dikirim:

1. Biaya layanan platform;
2. Otorisasi TokenB (jika perlu);
3. Pembuatan pool likuiditas V2;
4. Pembelian pertama tiap dompet.

Setelah berhasil, "Status" menampilkan **sudah on-chain**, dan di bawahnya tercantum setiap transaksi dalam batch tersebut (contoh 3 dompet = 6 transaksi); hash bisa dibuka lewat "Block explorer".

<figure><img src="../.gitbook/assets/en-bz-liqbuy-on-chain.png" alt=""><figcaption><p>Pembuatan pool dan pembelian berhasil: biaya platform, pembuatan pool, dan pembelian tiap dompet dikemas dalam blok yang sama</p></figcaption></figure>

## Hasil dan catatan

* Pembuatan pool dan pembelian pertama tiap dompet diusahakan masuk blok yang sama untuk mendapat posisi beli lebih awal; ini mengurangi celah waktu, bukan jaminan mendapat harga terendah.
* Biaya layanan platform 0,005 BNB/alamat dibayar oleh dompet pembuat; setiap dompet pembeli menyisakan gas sendiri.
* Sebelum membuat pool, seluruh batch disimulasikan; jika ada yang gagal, proses berhenti tanpa biaya dan baru dikirim setelah simulasi lolos.
* Private key hanya ditandatangani secara lokal dan tidak diunggah ke server. Gunakan dompet baru dan ganti setelah selesai.
* Halaman mendukung mainnet dan testnet BNB Chain, tetapi testnet tidak punya layanan pengemasan blok yang sama; untuk penerbitan resmi, gunakan mainnet.

## FAQ

### Q: Mengapa buat pool sekaligus snipe beli bisa gagal?

**A:** Penyebab umum: BNB dompet pembuat tidak cukup untuk biaya platform, pembuatan pool, dan gas, atau salah satu dompet pembeli kekurangan BNB. Halaman akan menunjukkan transaksi ke berapa yang gagal; tahap simulasi tidak memotong biaya.

### Q: Bagaimana biaya layanannya dihitung?

**A:** Biaya layanan platform 0,005 BNB/alamat dibayar oleh dompet pembuat; gas pembuatan pool dan gas tiap dompet pembeli dihitung terpisah. Maksimal 46 dompet.

### Q: Apakah jumlah penambahan pool punya syarat rasio?

**A:** Tidak ada batas wajib. Jumlah TokenA ÷ jumlah TokenB adalah harga awal; sesuaikan dengan model ekonomi dan perkiraan harga pembukaan Anda.

### Q: Apakah sakelar trading wajib diisi?

**A:** Hanya perlu jika kontrak TokenB punya metode tanpa parameter seperti "buka trading"; jika tidak ada, biarkan kosong dan tidak memengaruhi pembuatan pool maupun pembelian.

### Q: Apakah halaman ini mendukung testnet?

**A:** Halaman mendukung mainnet dan testnet BNB Chain, tetapi untuk penerbitan resmi gunakan mainnet; testnet tidak punya layanan pengemasan blok yang sama sehingga hasilnya bisa berbeda.

### Q: Apakah private key aman?

**A:** Private key hanya ditandatangani secara lokal dan tidak diunggah ke server. Gunakan dompet baru khusus dan ganti setelah pembuatan pool selesai.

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
