---
description: Menjual token di pool likuiditas terpusat PancakeSwap V3 dari banyak alamat secara sinkron, setiap alamat menentukan jumlah jual sendiri, dikemas dalam blok yang sama agar penjualan besar tidak menghantam harga.
---

# PancakeSwap V3: jual sekali klik

**Jual sekali klik GTokenTool** mendukung pool likuiditas terpusat PancakeSwap V3: setelah mengimpor beberapa dompet, setiap dompet mengisi jumlah jual sendiri, lalu otorisasi, penjualan, dan biaya layanan dikirim bersama, diusahakan masuk blok yang sama.

Perbedaan V3 dan V2: **satu pasangan token bisa punya beberapa tingkat fee** (0,01%, 0,05%, 0,25%, 1%), sehingga saat menjual Anda harus memilih Fee Tier yang sama dengan pool sebenarnya; jika tidak, harga tidak terbaca. Token yang masih di pasar internal FOUR.MEME gunakan [Tutorial jual sekali klik FOUR](four-sell.md); pool standar V2 gunakan [Tutorial jual sekali klik PancakeSwap V2](pancakeswap-v2-sell.md).

## Persiapan

1. Satu komputer atau ponsel.
2. Dompet BSC ([Cara memasang dompet MetaMask](../fu-zhu-xin-xi/metamask-installation.md)).
3. Alamat token yang akan dijual, koin base pool pasangannya, dan tingkat fee pool V3 token tersebut.
4. Private key dompet yang memegang token, serta BNB gas yang disisakan di setiap dompet.

## Langkah operasi

### 1. Buka halaman dan pastikan jaringan

Buka `https://www.gtokentool.com/FourSell?chainId=56`, pastikan jaringan di kanan atas **BNB Chain**. Halaman ini tidak memerlukan koneksi dompet.

<figure><img src="../.gitbook/assets/kunbang-sell-00-empty.png" alt=""><figcaption><p>Halaman jual sekali klik: pastikan BNB Chain di kanan atas</p></figcaption></figure>

### 2. Isi alamat token dan pilih SWAP(V3)

Isi alamat kontrak token, pastikan nama, simbol, dan desimalnya; klik **SWAP(V3)** di "Pilihan DEX".

<figure><img src="../.gitbook/assets/kunbang-v3-sell-01.png" alt=""><figcaption><p>Pilih SWAP(V3), pilih koin base pool dan Fee Tier</p></figcaption></figure>

### 3. Pilih koin base pool

"Pilih koin base pool" default WBNB; Anda juga bisa memilih koin umum dari dropdown atau menempel alamat koin base pool.

Koin base pool harus sama dengan pool V3 tempat token sebenarnya berada; jika salah, halaman menampilkan harga tidak terbaca.

### 4. Pilih Fee Tier

Di "Fee Tier", pilih tingkat fee pool: **0,01% / 0,05% / 0,25% / 1%**.

Satu pasangan token bisa punya pool di beberapa tingkat fee, tetapi likuiditas biasanya terkonsentrasi di salah satunya. Salah tingkat membuat harga tidak terbaca; jika muncul "Pool token ini ditemukan di SWAP(V3)", rute bisa dipakai.

Jika ragu tentang tingkat fee, buka halaman token di PancakeSwap dan lihat biaya pool-nya.

### 5. Atur slippage

"Pengaturan slippage" default 10%; harga setiap dompet didiskon sesuai jumlah jual sebagai nominal minimum. Harga di pool likuiditas terpusat V3 bisa bergerak lebih cepat; untuk pool tipis, longgarkan secukupnya, tetapi jangan menarik slippage terlalu tinggi hanya agar transaksi terjadi.

### 6. Impor atau buat dompet

Klik "Buat dompet" atau "Impor dompet":

* **Buat dompet**: isi jumlah lalu klik "Buat"; dompet disimpan terenkripsi di perangkat, segera ekspor private key setelah dibuat;
* **Impor dompet**: satu private key per baris.

Setiap dompet menyisakan minimal 0,001 BNB untuk gas.

<figure><img src="../.gitbook/assets/kunbang-v3-sell-02.png" alt=""><figcaption><p>Manajemen dompet: impor private key atau buat dompet baru</p></figcaption></figure>

### 7. Isi jumlah jual per baris

Di kolom "Jumlah jual (simbol token)", isi jumlah untuk setiap dompet; jika sama gunakan "Terapkan ke semua", dan untuk menjual semua klik "Maks" di baris tersebut. Setiap baris wajib diisi.

<figure><img src="../.gitbook/assets/kunbang-v3-sell-03.png" alt=""><figcaption><p>Tiga dompet mengisi jumlah jual masing-masing; biaya layanan bertingkat dirangkum</p></figcaption></figure>

### 8. Klik "Jual sekali klik"

Setelah diklik, halaman menjalankan **ambil harga → ambil nonce → simulasi seluruh batch → tanda tangan lokal → kirim bundle → tunggu dikemas**. Jika simulasi gagal, proses berhenti sebelum tanda tangan tanpa biaya.

Setelah berhasil, "Status" menampilkan **sudah on-chain**, dan di bawah tercantum otorisasi, penjualan setiap dompet, serta biaya layanan yang dibayar dompet pertama.

<figure><img src="../.gitbook/assets/kunbang-v3-sell-04.png" alt=""><figcaption><p>Penjualan berhasil: otorisasi, penjualan, dan biaya layanan sudah dikemas on-chain</p></figcaption></figure>

## Hasil dan catatan

* Penjualan dari banyak alamat dalam blok yang sama mengurangi dampak penjualan besar terhadap harga; bukan jaminan menjual di harga tertinggi.
* Biaya layanan 0,008 BNB/alamat (≤10 alamat), >10 alamat semuanya 0,005 BNB/alamat, dibayar oleh dompet pertama; setiap dompet menyisakan sekitar 0,001 BNB gas.
* V3 wajib memilih Fee Tier yang benar (0,01% / 0,05% / 0,25% / 1%); salah pilih membuat harga tidak terbaca.
* Jika simulasi gagal, transaksi tidak on-chain dan biaya layanan tidak dipotong; untuk pool tipis longgarkan slippage secukupnya, tetapi jangan terlalu tinggi.
* Private key hanya ditandatangani lokal; gunakan dompet baru khusus dan ganti setelah selesai.

## FAQ

### Q: Bagaimana menentukan Fee Tier?

**A:** Buka halaman pool token di PancakeSwap dan lihat tingkat biayanya (0,01%, 0,05%, 0,25%, atau 1%), lalu pilih tingkat yang sama di halaman. Salah tingkat biasanya membuat harga tidak terbaca.

### Q: Bagaimana memilih V3 atau V2?

**A:** Lihat di pool mana likuiditas token berada. V3 adalah pool likuiditas terpusat yang dibedakan per tingkat fee; V2 adalah pool standar dengan fee tetap. Salah memilih DEX membuat harga tidak terbaca.

### Q: Mengapa ada transaksi otorisasi?

**A:** Jika dompet belum mengotorisasi token ke rute V3, sistem akan otorisasi otomatis lebih dulu, lalu menjual; otorisasi dan penjualan sama-sama muncul di daftar hasil.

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
