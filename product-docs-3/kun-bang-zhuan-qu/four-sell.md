---
description: Menjual token pasar internal FOUR.MEME dari banyak alamat secara sinkron, setiap alamat menentukan jumlah jual sendiri, dikemas dalam blok yang sama agar penjualan besar tidak menghantam harga.
---

# Tutorial jual sekali klik FOUR

**Jual sekali klik GTokenTool** menempatkan token dari beberapa dompet ke dalam satu batch transaksi jual: setiap dompet mengisi jumlah jual sendiri, lalu otorisasi, penjualan, dan biaya layanan dikirim bersama, diusahakan masuk blok yang sama. Artikel ini memakai contoh token pasar internal FOUR.MEME; token yang sudah graduate ke PancakeSwap silakan memakai [Tutorial jual sekali klik PancakeSwap V2](pancakeswap-v2-sell.md) atau [Tutorial jual sekali klik PancakeSwap V3](pancakeswap-v3-sell.md).

## Persiapan

1. Satu komputer atau ponsel.
2. Dompet BSC ([Cara memasang dompet MetaMask](../fu-zhu-xin-xi/metamask-installation.md)).
3. Alamat token FOUR.MEME yang akan dijual, dan token masih diperdagangkan di pasar internal.
4. Private key dompet yang memegang token, serta BNB gas yang disisakan di setiap dompet.

## Langkah operasi

### 1. Buka halaman dan pastikan jaringan

Buka `https://www.gtokentool.com/FourSell?chainId=56`, pastikan jaringan di kanan atas **BNB Chain**.

Halaman ini **tidak memerlukan koneksi dompet**: dompet ditambahkan dengan impor private key atau pembuatan langsung, dan private key hanya dipakai di perangkat lokal.

<figure><img src="../.gitbook/assets/kunbang-sell-00-empty.png" alt=""><figcaption><p>Halaman jual sekali klik: pastikan BNB Chain di kanan atas</p></figcaption></figure>

### 2. Isi alamat token dan pilih FOUR.MEME

Isi alamat kontrak token yang akan dijual di "Alamat token". Setelah kontrak terbaca, di bawahnya tampil **nama token, simbol, dan desimal** untuk memastikan token yang benar.

Lalu klik **FOUR.MEME** di "Pilihan DEX". Halaman akan memeriksa apakah token ini punya pool pasar internal yang masih aktif di FOUR.MEME; jika muncul "Pool token ini ditemukan di FOUR.MEME", rute baru bisa dipakai.

Jika muncul "Token ini sudah graduate dari FOUR.MEME", pasar internal sudah ditutup — pilih **SWAP(V2)** atau **SWAP(V3)**.

<figure><img src="../.gitbook/assets/kunbang-four-sell-01.png" alt=""><figcaption><p>Isi alamat token, pilih FOUR.MEME, dan pastikan pool tersedia</p></figcaption></figure>

### 3. Atur slippage

"Pengaturan slippage" default 10%, yang menentukan nominal minimum yang bisa diterima setiap dompet: sistem memakai harga yang didiskon sebagai nominal minimum, dan transaksi tidak terjadi jika di bawah angka itu.

Harga meme coin sangat fluktuatif; slippage terlalu kecil mudah gagal, tetapi jangan menarik slippage mendekati 100% hanya agar transaksi terjadi — Anda bisa mendapat harga yang sangat buruk.

### 4. Impor atau buat dompet

Klik "Buat dompet" atau "Impor dompet" untuk membuka manajemen dompet.

* **Buat dompet**: isi jumlah lalu klik "Buat"; dompet baru disimpan terenkripsi di browser lokal. Segera "Ekspor private key" dan cadangkan — setelah cache dibersihkan, perangkat diganti, atau browser dipasang ulang, dompet tidak bisa dipulihkan.
* **Impor dompet**: satu private key per baris, tempel di kotak "Impor private key".

Setelah impor selesai, tutup popup dan dompet muncul di tabel. Setiap dompet harus menyisakan BNB untuk gas, disarankan minimal 0,001 BNB.

<figure><img src="../.gitbook/assets/kunbang-four-sell-02.png" alt=""><figcaption><p>Manajemen dompet: impor private key atau buat dompet baru</p></figcaption></figure>

### 5. Isi jumlah jual per baris

Di kolom "Jumlah jual (simbol token)", isi jumlah yang akan dijual untuk setiap dompet.

* Jika jumlahnya sama, isi satu angka di "Jumlah jual seragam", lalu klik "Terapkan ke semua".
* Untuk menjual seluruh isi dompet, klik "Maks" di baris tersebut — akan diisi sesuai saldo token saat ini.
* Setiap baris wajib diisi; baris kosong akan ditandai dompet mana yang belum diisi.

"Total jual" di atas tabel merangkum jumlah semua dompet; pastikan totalnya benar.

<figure><img src="../.gitbook/assets/kunbang-four-sell-03.png" alt=""><figcaption><p>Tiga dompet mengisi jumlah jual masing-masing; biaya layanan bertingkat dirangkum</p></figcaption></figure>

### 6. Klik "Jual sekali klik"

Setelah klik, halaman menjalankan secara berurutan:

1. **Ambil harga**: membaca harga saat ini untuk jumlah jual setiap dompet sebagai nominal minimum;
2. **Ambil nonce**: membaca nonce transaksi berikutnya setiap dompet;
3. **Simulasi seluruh batch**: disimulasikan dulu; jika ada yang gagal, berhenti tanpa biaya;
4. **Tanda tangan lokal**: menandatangani setiap transaksi di perangkat;
5. **Kirim bundle / tunggu dikemas**: menyerahkan batch ke node bundling dan menunggu masuk blok.

Setelah berhasil, "Status" berubah menjadi **sudah on-chain**, dan di bawah tercantum setiap transaksi dalam batch (otorisasi dan penjualan setiap dompet, serta biaya layanan yang dibayar dompet pertama); setiap hash bisa dibuka lewat "Block explorer".

<figure><img src="../.gitbook/assets/kunbang-four-sell-04.png" alt=""><figcaption><p>Penjualan berhasil: otorisasi, penjualan, dan biaya layanan sudah dikemas on-chain</p></figcaption></figure>

## Hasil dan catatan

* Penjualan dari banyak alamat dalam blok yang sama mengurangi dampak penjualan besar terhadap harga; bukan jaminan menjual di harga tertinggi.
* Biaya layanan 0,008 BNB/alamat (≤10 alamat), >10 alamat semuanya 0,005 BNB/alamat, dibayar oleh dompet pertama; setiap dompet menyisakan sekitar 0,001 BNB gas.
* Jika simulasi gagal, transaksi tidak on-chain dan biaya layanan tidak dipotong; perbaiki dulu saldo, otorisasi, atau masalah harga sesuai petunjuk halaman.
* Token pasar internal FOUR memakai halaman FOUR; setelah graduate ke PancakeSwap V2/V3, gunakan jual sekali klik V2/V3 yang sesuai.
* Private key hanya ditandatangani lokal; gunakan dompet baru khusus dan ganti setelah selesai.

## FAQ

### Q: Apakah perlu menghubungkan dompet dulu?

**A:** Tidak. Jual sekali klik memakai private key yang diimpor (atau dompet yang dibuat di perangkat), tidak bergantung pada koneksi dompet browser.

### Q: Mengapa ada "transaksi otorisasi" di daftar hasil?

**A:** Jika salah satu dompet belum mengotorisasi token ke kontrak penjualan, sistem akan mengirim otorisasi otomatis lebih dulu, lalu transaksi penjualan. Otorisasi dan penjualan sama-sama tercantum di hasil — ini alur normal.

### Q: Bagaimana biaya layanannya dihitung?

**A:** 10 alamat atau kurang 0,008 BNB/alamat; lebih dari 10 alamat semuanya 0,005 BNB/alamat, dibayar oleh dompet pertama. Setiap dompet juga menyisakan gas sekitar 0,001 BNB.

### Q: Apakah private key aman?

**A:** Private key hanya ditandatangani di browser lokal dan tidak diunggah ke server. Tetap disarankan memakai dompet baru khusus, menggantinya setelah selesai, dan tidak memakainya di dompet penyimpanan aset jangka panjang.

### Q: Apa yang harus dilakukan jika muncul "harga tidak terbaca"?

**A:** Pastikan DEX sudah benar: token FOUR yang masih di pasar internal memakai **FOUR.MEME**, yang sudah graduate memakai **SWAP(V2)/(V3)**. Jika DEX benar, kemungkinan pool terlalu tipis atau node sementara tidak bisa membaca; coba lagi nanti.

### Q: Berapa jumlah dompet maksimum?

**A:** Maksimal 46 dompet. Semakin banyak dompet, semakin banyak transaksi yang dikemas; disarankan mencoba dengan batch kecil dulu.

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
