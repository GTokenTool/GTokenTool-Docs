---
description: Menjual token di pool PancakeSwap V2 dari banyak alamat secara sinkron, setiap alamat menentukan jumlah jual sendiri, dikemas dalam blok yang sama agar penjualan besar tidak menghantam harga.
---

# PancakeSwap V2: jual sekali klik

**Jual sekali klik GTokenTool** mendukung pool likuiditas PancakeSwap V2: setelah mengimpor beberapa dompet, setiap dompet mengisi jumlah jual sendiri, lalu otorisasi, penjualan, dan biaya layanan dikirim bersama, diusahakan masuk blok yang sama.

Cocok untuk token yang sudah graduate ke PancakeSwap V2 atau memang diperdagangkan di pool V2. Token yang masih di pasar internal FOUR.MEME gunakan [Tutorial jual sekali klik FOUR](four-sell.md); pool likuiditas terpusat PancakeSwap V3 gunakan [Tutorial jual sekali klik PancakeSwap V3](pancakeswap-v3-sell.md).

## Persiapan

1. Satu komputer atau ponsel.
2. Dompet BSC ([Cara memasang dompet MetaMask](../fu-zhu-xin-xi/metamask-installation.md)).
3. Alamat token yang akan dijual, serta koin base pool pasangannya di PancakeSwap V2 (umumnya WBNB atau USDT).
4. Private key dompet yang memegang token, serta BNB gas yang disisakan di setiap dompet.

## Langkah operasi

### 1. Buka halaman dan pastikan jaringan

Buka `https://www.gtokentool.com/FourSell?chainId=56`, pastikan jaringan di kanan atas **BNB Chain**.

Halaman tidak memerlukan koneksi dompet: dompet ditambahkan dengan impor private key atau pembuatan langsung.

<figure><img src="../.gitbook/assets/kunbang-sell-00-empty.png" alt=""><figcaption><p>Halaman jual sekali klik: pastikan BNB Chain di kanan atas</p></figcaption></figure>

### 2. Isi alamat token dan pilih SWAP(V2)

Isi alamat kontrak token, pastikan nama, simbol, dan desimal yang tampil di bawahnya benar, lalu klik **SWAP(V2)** di "Pilihan DEX".

<figure><img src="../.gitbook/assets/kunbang-v2-sell-01.png" alt=""><figcaption><p>Pilih SWAP(V2), isi alamat token dan koin base pool</p></figcaption></figure>

### 3. Pilih koin base pool

"Pilih koin base pool" default WBNB; Anda juga bisa memilih koin umum dari dropdown atau menempel alamat kontrak koin base pool.

Salah memilih koin base pool membuat pool tidak terbaca: halaman akan menampilkan "harga tidak terbaca". Pastikan token ini benar-benar berpasangan dengan koin apa di PancakeSwap V2 (WBNB, USDT, BUSD, dll.), lalu ganti ke koin base pool yang tepat. Jika muncul "Pool token ini ditemukan di SWAP(V2)", rute bisa dipakai.

### 4. Atur slippage

"Pengaturan slippage" default 10%; harga setiap dompet didiskon sesuai jumlah jual sebagai nominal minimum. Slippage terlalu kecil mudah gagal, terlalu besar bisa menerima harga buruk.

### 5. Impor atau buat dompet

Klik "Buat dompet" atau "Impor dompet" untuk membuka manajemen dompet:

* **Buat dompet**: isi jumlah lalu klik "Buat"; dompet disimpan terenkripsi di browser lokal. Segera ekspor private key setelah dibuat.
* **Impor dompet**: tempel satu private key per baris.

Setiap dompet menyisakan minimal 0,001 BNB untuk gas.

<figure><img src="../.gitbook/assets/kunbang-v2-sell-02.png" alt=""><figcaption><p>Manajemen dompet: impor private key atau buat dompet baru</p></figcaption></figure>

### 6. Isi jumlah jual per baris

Di kolom "Jumlah jual (simbol token)", isi jumlah untuk setiap dompet:

* Jika sama, isi satu angka di "Jumlah jual seragam", lalu klik "Terapkan ke semua";
* Untuk menjual semua, klik "Maks" di baris tersebut;
* Setiap baris wajib diisi; baris kosong akan ditandai.

<figure><img src="../.gitbook/assets/kunbang-v2-sell-03.png" alt=""><figcaption><p>Tiga dompet mengisi jumlah jual masing-masing; biaya layanan bertingkat dirangkum</p></figcaption></figure>

### 7. Klik "Jual sekali klik"

Setelah diklik, halaman menjalankan **ambil harga → ambil nonce → simulasi seluruh batch → tanda tangan lokal → kirim bundle → tunggu dikemas**. Jika ada simulasi gagal, proses berhenti sebelum tanda tangan tanpa biaya.

Setelah berhasil, "Status" menampilkan **sudah on-chain**, dan di bawah tercantum otorisasi, penjualan setiap dompet, serta biaya layanan yang dibayar dompet pertama; hash bisa dibuka lewat "Block explorer".

<figure><img src="../.gitbook/assets/kunbang-v2-sell-04.png" alt=""><figcaption><p>Penjualan berhasil: otorisasi, penjualan, dan biaya layanan sudah dikemas on-chain</p></figcaption></figure>

## Hasil dan catatan

* Penjualan dari banyak alamat dalam blok yang sama mengurangi dampak penjualan besar terhadap harga; bukan jaminan menjual di harga tertinggi.
* Biaya layanan 0,008 BNB/alamat (≤10 alamat), >10 alamat semuanya 0,005 BNB/alamat, dibayar oleh dompet pertama; setiap dompet menyisakan sekitar 0,001 BNB gas.
* Koin base pool harus sama dengan pool V2 token tersebut, jika tidak harga tidak terbaca; V2 adalah pool standar dengan fee tetap.
* Jika simulasi gagal, transaksi tidak on-chain dan biaya layanan tidak dipotong; perbaiki dulu saldo, otorisasi, atau masalah harga.
* Private key hanya ditandatangani lokal; gunakan dompet baru khusus dan ganti setelah selesai.

## FAQ

### Q: Bagaimana memilih V2 atau V3?

**A:** Lihat di pool mana likuiditas token berada. PancakeSwap V2 adalah pool standar dengan fee tetap, sedangkan V3 adalah pool likuiditas terpusat yang dibedakan per tingkat fee; salah memilih DEX membuat harga tidak terbaca.

### Q: Koin base pool diisi apa?

**A:** Isi koin pasangan token tersebut di pool V2. Paling umum WBNB, tetapi bisa juga USDT, BUSD, dan lain-lain; jika ragu, lihat pasangan trading di halaman token PancakeSwap.

### Q: Mengapa ada transaksi otorisasi?

**A:** Jika dompet belum mengotorisasi token ke rute V2, sistem akan otorisasi otomatis lebih dulu, lalu menjual; otorisasi dan penjualan sama-sama muncul di daftar hasil.

### Q: Bagaimana biaya layanannya dihitung?

**A:** 10 alamat atau kurang 0,008 BNB/alamat; lebih dari 10 alamat semuanya 0,005 BNB/alamat, dibayar oleh dompet pertama; setiap dompet menyisakan sekitar 0,001 BNB gas.

### Q: Apakah private key aman?

**A:** Private key hanya ditandatangani lokal dan tidak diunggah ke server. Gunakan dompet baru khusus dan ganti setelah selesai.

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
