---
description: "Ikhtisar jual sekali klik: cara memilih FOUR.MEME, PancakeSwap V2, atau PancakeSwap V3, biaya, dan keamanan private key."
---

# Jual sekali klik (FOUR / V2 / V3)

Jual sekali klik adalah satu pintu masuk dengan pilihan DEX: **pasar internal FOUR.MEME**, **SWAP(V2)**, dan **SWAP(V3)**. Setelah mengimpor beberapa dompet, isi jumlah jual setiap dompet; otorisasi, penjualan, dan biaya layanan dikirim bersama, diusahakan masuk blok yang sama agar penjualan besar dari satu transaksi tidak menghantam harga.

Pilihan DEX bergantung pada lokasi likuiditas token saat ini. Langkah detailnya dipecah menjadi tiga artikel berikut:

* [Tutorial jual sekali klik FOUR](../kun-bang-zhuan-qu/four-sell.md): token masih di pasar internal FOUR.MEME.
* [Tutorial jual sekali klik PancakeSwap V2](../kun-bang-zhuan-qu/pancakeswap-v2-sell.md): token berada di pool standar V2.
* [Tutorial jual sekali klik PancakeSwap V3](../kun-bang-zhuan-qu/pancakeswap-v3-sell.md): token berada di pool likuiditas terpusat V3 dan perlu memilih Fee Tier.

## Persiapan

1. Satu komputer atau ponsel.
2. Dompet BSC ([Cara memasang dompet MetaMask](../fu-zhu-xin-xi/metamask-installation.md)).
3. Alamat token yang akan dijual dan DEX-nya: FOUR, V2, atau V3.
4. V2/V3 perlu memastikan koin base pool; V3 juga perlu memastikan tingkat fee (0,01% / 0,05% / 0,25% / 1%).
5. Private key dompet yang memegang token, dan setiap dompet menyisakan sekitar 0,001 BNB untuk gas.
6. Biaya layanan: 10 alamat atau kurang 0,008 BNB/alamat; lebih dari 10 alamat semuanya 0,005 BNB/alamat, dibayar oleh dompet pertama.

## Langkah operasi

### 1. Pastikan dulu token ada di pool mana

* Masih di pasar internal FOUR.MEME: gunakan jual sekali klik FOUR.
* Sudah graduate ke PancakeSwap V2: gunakan SWAP(V2).
* Di pool likuiditas terpusat V3: gunakan SWAP(V3) dan pastikan Fee Tier.

Salah memilih DEX membuat harga tidak terbaca.

### 2. Buka halaman jual sekali klik dan pilih DEX

Buka [https://www.gtokentool.com/FourSell?chainId=56](https://www.gtokentool.com/FourSell?chainId=56), pastikan jaringan di kanan atas **BNB Chain**. Halaman tidak memerlukan koneksi dompet.

<figure><img src="../.gitbook/assets/en-kunbang-sell-00-empty.png" alt=""><figcaption><p>Halaman jual sekali klik: pastikan BNB Chain di kanan atas</p></figcaption></figure>

Di "Pilihan DEX", klik opsi yang sesuai: FOUR.MEME, SWAP(V2), atau SWAP(V3).

### 3. Isi token, koin base pool, dan slippage

* Isi alamat kontrak token, pastikan nama, simbol, dan desimalnya.
* V2/V3 pilih koin base pool; V3 pilih juga Fee Tier.
* Atur slippage: harga setiap dompet didiskon sesuai jumlah jual sebagai nominal minimum. Slippage terlalu kecil mudah gagal, terlalu besar bisa menerima harga buruk.

### 4. Impor atau buat dompet

Klik "Buat dompet" atau "Impor dompet":

* **Buat dompet**: isi jumlah lalu buat; dompet disimpan terenkripsi di browser lokal. Segera ekspor private key setelah dibuat untuk cadangan.
* **Impor dompet**: tempel satu private key per baris.

Setiap dompet menyisakan minimal 0,001 BNB untuk gas.

### 5. Isi jumlah jual per baris

Di kolom "Jumlah jual", isi jumlah untuk setiap dompet:

* Jumlah sama: isi satu angka di "Jumlah jual seragam", lalu klik "Terapkan ke semua".
* Jual semua: klik "Maks" di baris tersebut.
* Setiap baris wajib diisi; baris kosong akan ditandai.

### 6. Klik "Jual sekali klik"

Halaman akan mengambil harga → mengambil nonce → mensimulasikan seluruh batch → menandatangani lokal → mengirim bundle → menunggu dikemas. Jika ada simulasi gagal, proses berhenti sebelum tanda tangan tanpa biaya.

Setelah berhasil, status menampilkan **sudah on-chain**, dan di bawahnya tercantum otorisasi, penjualan, dan biaya layanan setiap dompet; hash bisa dibuka lewat "Block explorer".

## Hasil dan catatan

* Penjualan dari banyak alamat dalam blok yang sama mengurangi dampak penjualan besar terhadap harga; ini mengurangi dampak, bukan jaminan menjual di harga tertinggi.
* Biaya layanan bertingkat per alamat dan dibayar oleh dompet pertama; setiap dompet tetap menyisakan gas.
* Private key hanya ditandatangani secara lokal dan tidak diunggah ke server; gunakan dompet baru khusus dan ganti setelah selesai.
* Jika simulasi gagal, transaksi tidak on-chain dan biaya layanan tidak dipotong; perbaiki dulu saldo, otorisasi, atau masalah harga sesuai petunjuk halaman.
* Maksimal 46 dompet; halaman mendukung mainnet dan testnet, tetapi operasi resmi mengikuti mainnet.

## FAQ

### Q: Bagaimana memilih FOUR, V2, atau V3?

**A:** Lihat lokasi likuiditas token: masih di pasar internal FOUR → FOUR; sudah graduate ke PancakeSwap V2 → SWAP(V2); pool likuiditas terpusat V3 → SWAP(V3).

### Q: Bagaimana menentukan Fee Tier V3?

**A:** Buka pool token tersebut di PancakeSwap dan lihat tingkat biayanya (0,01% / 0,05% / 0,25% / 1%), lalu pilih tingkat yang sama di halaman. Salah pilih biasanya membuat harga tidak terbaca.

### Q: Bagaimana biaya layanannya dihitung?

**A:** 10 alamat atau kurang 0,008 BNB/alamat; lebih dari 10 alamat semuanya 0,005 BNB/alamat, dibayar oleh dompet pertama; setiap dompet juga menyisakan sekitar 0,001 BNB gas.

### Q: Apakah private key aman?

**A:** Private key hanya ditandatangani secara lokal dan tidak diunggah ke server. Gunakan dompet baru khusus dan ganti setelah selesai.

### Q: Mengapa ada transaksi otorisasi?

**A:** Jika dompet belum pernah mengotorisasi token ke rute terkait, sistem akan otorisasi otomatis lebih dulu, lalu menjual; otorisasi dan penjualan sama-sama muncul di daftar hasil.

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
