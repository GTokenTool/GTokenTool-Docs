---
description: Membuat atau menambah likuiditas di Uniswap V2, mengatur jumlah kedua sisi, otorisasi, dan konfirmasi.
---

# Uniswap V2: tambah / hapus likuiditas

Uniswap V2 memakai model automated market maker (AMM): dua token disetor ke pool sesuai rasio, lalu Anda memperoleh token LP dan mendapat biaya transaksi. Token dengan dividen, pajak transfer, dan sejenisnya umumnya harus memakai pool V2.

## Persiapan

1. Satu dompet EVM ([Cara memasang dompet MetaMask](https://docs.gtokentool.com/fu-zhu-xin-xi/metamask-installation)), dan beralih ke Ethereum.
2. Siapkan ETH di dompet untuk gas, serta dua token yang akan ditambahkan ke pool.
3. Alamat kontrak token dan koin base pool (ETH atau stablecoin seperti USDT).
4. Tentukan jumlah kedua sisi dan harga awal.

## Langkah operasi

### 1. Buka halaman tambah pool Uniswap dan hubungkan dompet

Buka: [https://app.uniswap.org/pool](https://app.uniswap.org/pool)

Klik "Pools", lalu hubungkan dompet.

<figure><img src="../.gitbook/assets/en-solb-uniswap-pools-page.png" alt=""><figcaption><p>Buka halaman Pools</p></figcaption></figure>

<figure><img src="../.gitbook/assets/en-solb-uniswap-choose-wallet.png" alt=""><figcaption><p>Hubungkan dompet</p></figcaption></figure>

### 2. Pilih pool V2

<figure><img src="../.gitbook/assets/en-solb-uniswap-select-v2.png" alt=""><figcaption><p>Pilih V2</p></figcaption></figure>

### 3. Buat pool atau tambah likuiditas V2

Setelah membuka halaman V2, likuiditas yang sudah ditambahkan akan terlihat; jika belum ada, muncul "Tidak ada likuiditas ditemukan".

<figure><img src="../.gitbook/assets/en-solb-uniswap-v2-add.png" alt=""><figcaption><p>Buat pasangan atau tambah likuiditas V2</p></figcaption></figure>

* **Buat pasangan**: membuat pasangan trading baru; pilih ini saat pertama kali menambah pool.
* **Impor pool**: mengimpor pool yang sudah ada.
* **Tambah likuiditas V2**: menambah likuiditas ke pool yang sudah ada.

### 4. Pilih token dan tetapkan rasio harga

Cari token lewat alamat kontrak, lalu pasangkan dengan ETH (atau koin base pool lain).

<figure><img src="../.gitbook/assets/en-solb-uniswap-token-address.png" alt=""><figcaption><p>Pilih token berdasarkan alamat kontrak</p></figcaption></figure>

Masukkan jumlah kedua sisi. Rasionya menentukan harga awal.

<figure><img src="../.gitbook/assets/en-solb-uniswap-v2-amounts.png" alt=""><figcaption><p>Masukkan jumlah kedua sisi</p></figcaption></figure>

### 5. Otorisasi dan konfirmasi

Klik "Approve" dan konfirmasi otorisasi di dompet; lalu klik "Supply" dan konfirmasi penambahan pool di dompet. Setelah kedua langkah selesai, token LP masuk ke dompet Anda.

## Hasil dan catatan

* Setelah berhasil menambah pool, Anda memperoleh token LP dan mendapat bagian biaya transaksi pasangan tersebut.
* Penambahan pool pertama untuk suatu token memerlukan otorisasi; penambahan berikutnya dengan token yang sama umumnya tidak perlu otorisasi ulang.
* Penarikan pool mengembalikan kedua token sesuai rasio saat itu; jumlahnya bisa berbeda dari saat disetor dan bisa terjadi impermanent loss.
* Jika pool belum ada, penambahan pertama akan membuat pasangan trading; periksa rasio dan harga awal sebelum mengirim.
* Setiap langkah memerlukan gas; periksa nominal dan alamat kontrak di dompet sebelum konfirmasi.

## FAQ

### Q: Apa itu liquidity pool?

**A:** Dua token yang dikunci di smart contract; trader memakainya untuk jual-beli, dan penyedia likuiditas mendapat biaya sesuai porsi.

### Q: Apa perbedaan Uniswap V2 dan V3?

**A:** V2 memakai seluruh rentang harga dan bisa dipakai semua token standar; V3 memakai likuiditas terpusat dan hanya cocok untuk token standar — token berfitur harus memakai V2.

### Q: Bagaimana aset berubah setelah menambah pool?

**A:** Kedua token masuk ke pool dan Anda memperoleh token LP. Nilainya berubah mengikuti harga; saat menarik, kedua aset diambil sesuai rasio dan bisa terjadi impermanent loss.

### Q: Bagaimana likuiditas pool dihitung?

**A:** V2 memakai `x × y = k`. Hasil kali cadangan kedua sisi dijaga konstan; transaksi mengubah rasio dan harga kedua sisi.

### Q: Apakah bisa keluar kapan saja setelah menambah pool?

**A:** Bisa. Penarikan pool tidak dikenakan biaya platform, hanya gas; kedua token diambil sesuai rasio saat itu.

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
