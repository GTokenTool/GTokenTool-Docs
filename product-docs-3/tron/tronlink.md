---
description: Tutorial pemasangan dompet TronLink paling lengkap
---

# Memasang dompet TronLink

TronLink adalah dompet aset digital berbasis TRON yang menyediakan penyimpanan aset aman. TronLink menyatakan memakai langkah keamanan canggih untuk melindungi aset digital pengguna dari akses tidak sah, dengan pemrosesan transaksi cepat dan andal. Dompet ini mendukung banyak aset, termasuk TRX, TRC10, dan TRC20 berbasis TRON.

Dompet TronLink:

* Dompet self-custody terdesentralisasi yang aman, transparan, dan stabil
* Dukungan penuh jaringan TRON, termasuk mekanisme staking
* Ekstensi mendukung jaringan EVM (Ethereum, BSC, dan BTTC)
* Mendukung berbagai skenario Web3, mudah menghubungkan DApp dan interaksi on-chain

## 1. Memasang ekstensi dompet TronLink

TronLink tersedia sebagai App dan ekstensi browser; App bisa diunduh di toko aplikasi. Berikut cara memasang ekstensi TronLink.

Buka situs resmi TronLink: [https://www.tronlink.org/cn/](https://www.tronlink.org/cn/), klik ikon Google Chrome untuk menuju alamat pemasangan ekstensi.

<figure><img src="../.gitbook/assets/en-tron2-tronlink-site.png" alt=""><figcaption><p>Klik ikon Google Chrome</p></figcaption></figure>

Atau lewat tautan berikut untuk masuk halaman pemasangan ekstensi:

[https://chromewebstore.google.com/detail/tronlink/ibnejdfjmmkpcnlpebklmnkoeoihofec?utm\_source=ext\_app\_menu](https://chromewebstore.google.com/detail/tronlink/ibnejdfjmmkpcnlpebklmnkoeoihofec?utm_source=ext_app_menu) — masuk halaman pemasangan, klik Add To Chrome.

<figure><img src="../.gitbook/assets/en-tron2-tronlink-store.png" alt=""><figcaption><p>Tambahkan ke Chrome</p></figcaption></figure>

Muncul popup; klik tambahkan ekstensi.

<figure><img src="../.gitbook/assets/3 (9).png" alt=""><figcaption><p>Klik tambahkan ekstensi</p></figcaption></figure>

Tunggu sebentar; ekstensi terpasang. Di kanan atas Google Chrome, dompet TronLink yang terpasang bisa ditemukan.

<figure><img src="../.gitbook/assets/4 (7).png" alt="" width="414"><figcaption><p>Dompet TronLink</p></figcaption></figure>

## 2. Membuat dompet Tron

Satu hal yang perlu diperhatikan: saat membuka ekstensi TronLink, bahasa bisa diganti, misalnya "Mandarin", agar lebih mudah dioperasikan.

<figure><img src="../.gitbook/assets/5 (7).png" alt=""><figcaption><p>Ganti bahasa</p></figcaption></figure>

### 1. Membuat dompet Tron

Setelah membuka ekstensi, klik buat dompet; halaman ketentuan muncul, klik setuju, lalu atur nama dan kata sandi dompet sesuai petunjuk (kata sandi cukup kompleks, memuat huruf besar, kecil, dan angka), kemudian klik buat dompet.

<figure><img src="../.gitbook/assets/6 (6).png" alt=""><figcaption></figcaption></figure>

Di sini seed phrase dompet perlu dicadangkan agar dompet tidak hilang. Klik "Cadangkan dompet", masukkan kata sandi, klik "Mulai cadangkan", dan lanjut.

<figure><img src="../.gitbook/assets/7 (3).png" alt=""><figcaption><p>Cadangkan dompet</p></figcaption></figure>

Dompet meminta Anda melihat dan menyalin seed phrase yang ditampilkan.

<figure><img src="../.gitbook/assets/8 (2).png" alt=""><figcaption><p>Salin seed phrase</p></figcaption></figure>

Selanjutnya verifikasi seed phrase.

<figure><img src="../.gitbook/assets/9 (2).png" alt=""><figcaption><p>Masukkan 3 kali verifikasi</p></figcaption></figure>

Setelah konfirmasi tiga kali, dompet menganggap seed phrase benar-benar dicadangkan dan verifikasi berhasil.

Masuk ke halaman utama dompet seperti gambar berikut:

<figure><img src="../.gitbook/assets/10 (1).png" alt="" width="449"><figcaption><p>Antarmuka dompet Tron</p></figcaption></figure>

### 2. Mengimpor dompet Tron

Pilih impor dompet.

<figure><img src="../.gitbook/assets/11 (38).png" alt="" width="458"><figcaption></figcaption></figure>

Masuk halaman ketentuan, gulir ke bawah, setuju, masukkan seed phrase atau private key dompet, lalu atur nama dan kata sandi dompet.

<figure><img src="../.gitbook/assets/12 (3).png" alt=""><figcaption></figcaption></figure>

Setelah selesai, klik berikutnya; Anda diminta mencentang jaringan dompet. TronLink mendukung chain TRON serta chain EVM seperti ETH dan BSC, jadi centang yang diperlukan.

<figure><img src="../.gitbook/assets/13 (1).png" alt=""><figcaption></figcaption></figure>

Demo ini memilih TRON; setelah impor selesai, masuk ke halaman utama dompet.

<figure><img src="../.gitbook/assets/10 (1).png" alt="" width="449"><figcaption></figcaption></figure>

## 3. Tanya jawab terkait

### 1. Biaya

TRON punya model sumber daya sendiri, yaitu energy dan bandwidth — dua sumber daya sistem penting jaringan TRON. Bandwidth mengukur ukuran byte transaksi yang disimpan di database blockchain; semakin besar transaksi, semakin banyak bandwidth. Energy mengukur komputasi yang diperlukan TVM untuk menjalankan operasi tertentu; karena transaksi smart contract memerlukan sumber daya komputasi, setiap transaksi smart contract dikenakan biaya.

### 2. Bandwidth

Semua jenis transaksi memerlukan bandwidth; transaksi dikirim dan disimpan di jaringan sebagai array byte, satu byte memerlukan satu bandwidth, sehingga bandwidth yang dipakai transaksi sama dengan jumlah byte transaksi. Jika bandwidth tersedia kurang, TRX dibakar untuk membayar bandwidth; saat ini harga satuan bandwidth 0,001 TRX.

### 3. Energy

Saat smart contract berjalan, setiap instruksi memerlukan energy, sehingga kontrak dengan kompleksitas berbeda memakai jumlah energy berbeda. Saat menjalankan kontrak, energy dihitung dan dipotong per instruksi. Jika energy tersedia kurang, TRX dibakar untuk membayar energy; saat ini harga satuan energy 0,00028 TRX.

### Terhubung dengan GTokenTool <a href="#lian-jie-gtokentool" id="lian-jie-gtokentool"></a>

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
