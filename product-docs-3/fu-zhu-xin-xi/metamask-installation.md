---
description: Memasang dompet MetaMask dari situs resmi, membuat atau mengimpor dompet, mencadangkan seed phrase, dan menambahkan jaringan BNB Chain.
---

# Cara memasang dompet MetaMask

MetaMask adalah dompet ekstensi browser yang mendukung Chrome, Edge, Brave, dan Firefox, serta tersedia sebagai aplikasi ponsel. Private key dan seed phrase hanya disimpan di perangkat Anda sendiri — GTokenTool tidak menyimpan dan tidak bisa menyimpannya untuk Anda.

Artikel ini membahas pemasangan dari awal di browser desktop, lalu menambahkan jaringan **BNB Chain**. Catatan untuk aplikasi ponsel ada di bagian akhir.

## Tutorial video

{% embed url="https://youtu.be/LWRh4G8Bxkc" %}

## Persiapan

1. Satu komputer dengan browser Chrome, Edge, Brave, atau Firefox.
2. Waktu sekitar 10 menit, dan tempat **offline** untuk mencatat seed phrase (kertas dan pena sudah cukup).
3. Sedikit BNB untuk gas operasi on-chain berikutnya (memasang dompet sendiri tidak berbayar).

{% hint style="warning" %}
Pasang hanya dari situs resmi `metamask.io` atau toko aplikasi resmi browser. Hasil pencarian bisa menyisipkan ekstensi palsu dengan nama sama — sebelum memasang, pastikan penerbitnya **metamask.io**.
{% endhint %}

## Langkah operasi

### 1. Pasang ekstensi browser

Buka [halaman unduhan MetaMask](https://metamask.io/download/) dan pilih browser Anda; Anda juga bisa mencari **MetaMask** langsung di Chrome Web Store.

Pastikan ikon rubah dan penerbit `metamask.io`, klik "Add to Chrome" → "Tambahkan ekstensi". Setelah selesai, sematkan ikon di toolbar browser agar mudah dibuka lagi.

<figure><img src="../.gitbook/assets/en-aux-metamask-webstore-search.png" alt=""><figcaption><p>Cari MetaMask di Chrome Web Store, pastikan penerbitnya metamask.io</p></figcaption></figure>

<figure><img src="../.gitbook/assets/en-aux-metamask-download-chrome.png" alt=""><figcaption><p>Klik "Add to Chrome" untuk memasang ekstensi</p></figcaption></figure>

<figure><img src="../.gitbook/assets/3 (1).png" alt=""><figcaption><p>Klik "Tambahkan ekstensi" di popup browser</p></figcaption></figure>

<figure><img src="../.gitbook/assets/4 (1).png" alt=""><figcaption><p>Setelah selesai, sematkan ikon MetaMask di toolbar</p></figcaption></figure>

### 2. Buat dompet baru atau impor dompet yang sudah ada

Saat pertama kali membuka MetaMask, pilih:

* **Buat dompet baru**: membuat dompet yang benar-benar baru, cocok untuk penggunaan pertama.
* **Impor dompet**: pilih ini jika sudah punya seed phrase atau private key; masukkan 12 kata seed phrase sesuai petunjuk untuk memulihkan dompet lama.

Saat membuat dompet baru, Anda perlu mengatur **kata sandi login**. Kata sandi ini hanya untuk membuka MetaMask di perangkat ini — bukan seed phrase dan bukan kata sandi on-chain. Jika lupa, dompet bisa diimpor ulang dengan seed phrase.

### 3. Cadangkan seed phrase

Setelah dompet dibuat, MetaMask menampilkan 12 kata dalam bahasa Inggris — inilah **seed phrase (Secret Recovery Phrase)**. Ini satu-satunya kunci dompet Anda:

* Catat berurutan di kertas dan simpan di tempat yang hanya Anda bisa akses;
* Jangan tangkap layar, jangan simpan di cloud, jangan kirim lewat aplikasi chat;
* Siapa pun yang memiliki 12 kata ini bisa memindahkan seluruh aset di dompet;
* Klik kata-kata sesuai urutan untuk konfirmasi, lalu masuk ke halaman utama dompet.

{% hint style="danger" %}
Jika seed phrase hilang, dompet dan aset tidak bisa dipulihkan; jika bocor, sama saja menyerahkan dompet kepada orang lain. Layanan pelanggan GTokenTool tidak akan pernah meminta seed phrase atau private key Anda.
{% endhint %}

### 4. Tambahkan jaringan BNB Chain

MetaMask secara default menampilkan jaringan Ethereum. Klik pemilih jaringan di bagian atas dompet, lalu cari **Binance Smart Chain / BNB Chain** di daftar:

* Jika muncul "Tambahkan", klik, lalu klik "Setujui" di popup dompet;
* Jika sudah aktif, cukup pilih.

Setelah berhasil, beralih ke BNB Chain — alamat dompet tidak berubah, hanya satuan saldonya menjadi BNB.

<figure><img src="../.gitbook/assets/5 (30).png" alt=""><figcaption><p>Klik pemilih jaringan di bagian atas dompet</p></figcaption></figure>

<figure><img src="../.gitbook/assets/6 (29).png" alt=""><figcaption><p>Cari Binance Smart Chain di daftar, lalu klik "Tambahkan"</p></figcaption></figure>

<figure><img src="../.gitbook/assets/7 (22).png" alt=""><figcaption><p>Periksa info jaringan di popup dompet dan klik "Setujui"</p></figcaption></figure>

<figure><img src="../.gitbook/assets/8 (17).png" alt=""><figcaption><p>Beralih ke Binance Smart Chain</p></figcaption></figure>

<figure><img src="../.gitbook/assets/9 (15).png" alt=""><figcaption><p>Setelah beralih, alamat tetap sama dan saldo tampil dalam BNB</p></figcaption></figure>

{% hint style="info" %}
Jika BNB Chain tidak ada di daftar jaringan, klik "Tambahkan jaringan kustom" dan isi:

* Nama jaringan: BNB Chain
* RPC URL: `https://bsc-dataseed.binance.org/`
* Chain ID: `56`
* Simbol mata uang: `BNB`
* Block explorer: `https://bscscan.com`

Simpan, lalu beralih ke jaringan tersebut.
{% endhint %}

### 5. Aplikasi ponsel (opsional)

Di ponsel, cari **MetaMask** di App Store atau Google Play dan pastikan penerbitnya benar; Anda juga bisa memindai kode QR di halaman unduhan resmi.

Ponsel dan komputer bisa memakai dompet yang sama: di ponsel pilih "Impor dompet", masukkan 12 kata seed phrase yang sama, dan alamat serta aset akan sama. Jangan mengimpor seed phrase di ponsel orang lain atau perangkat yang tidak dipercaya.

## Hasil dan catatan

* Ikon rubah muncul di toolbar browser, jaringan sudah beralih ke **BNB Chain**, dan alamat diawali `0x`.
* Saat menarik BNB dari bursa ke alamat ini, pilih jaringan **BNB Chain (BEP-20)**; salah memilih jaringan bisa membuat aset tidak masuk.
* Simpan seed phrase hanya secara offline; jika curiga bocor, segera buat dompet baru dan pindahkan aset.
* Memasang dompet gratis; operasi on-chain-lah yang membutuhkan BNB sebagai gas.

## FAQ

### Q: Ikon rubah tidak ditemukan setelah pemasangan?

**A:** Klik ikon ekstensi di kanan atas browser, cari MetaMask di daftar, lalu klik tombol sematkan di sebelahnya. Anda juga bisa membuka `chrome://extensions` untuk memastikan ekstensi aktif.

### Q: Lupa kata sandi login, bagaimana?

**A:** Kata sandi login hanya untuk membuka dompet di perangkat ini. Di halaman login MetaMask pilih "Lupa kata sandi", impor ulang dompet dengan seed phrase, lalu buat kata sandi baru.

### Q: Apakah seed phrase yang hilang masih bisa dipulihkan?

**A:** Tidak bisa. Seed phrase adalah satu-satunya kunci dompet; MetaMask maupun GTokenTool tidak bisa memulihkannya. Pastikan mencadangkannya secara offline saat membuat dompet.

### Q: Mengapa dompet menampilkan 0 BNB?

**A:** Dompet baru memang tidak punya saldo. Saldo baru muncul setelah Anda mengirim BNB dari bursa atau dompet lain; saat mengirim, pilih jaringan BNB Chain.

### Q: Apakah wajib menambahkan BNB Chain?

**A:** Wajib jika memakai alat BSC GTokenTool. Versi MetaMask terbaru mungkin sudah menyertakan BNB Chain di daftar jaringan; cukup pilih atau klik "Tambahkan".

### Q: Apakah dompet komputer dan ponsel sama?

**A:** Jika diimpor dengan seed phrase yang sama, keduanya adalah dompet dan alamat yang sama; jika tidak diimpor, keduanya adalah dua dompet terpisah.

## Terhubung dengan GTokenTool <a href="#lian-jie-gtokentool" id="lian-jie-gtokentool"></a>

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
