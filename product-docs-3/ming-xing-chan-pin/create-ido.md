---
description: "Membuat satu putaran IDO: atur waktu, kuota, kurs, dan bonus referral hingga 8 level, serta pilih templat situs proyek."
---

# Membuat IDO

IDO adalah cara proyek melakukan pembelian publik token on-chain: pengguna menukar koin tertentu dengan kurs tetap untuk token proyek, dana yang terkumpul langsung masuk ke alamat penerima yang Anda isi, dan setelah pembelian berhasil pengguna mengambil token di halaman IDO.

Saat membuat IDO Anda menyelesaikan pengaturan dasar seperti waktu, kuota, kurs, dan bonus referral; nama proyek, logo, banner, tautan media sosial, dan token proyek ditambahkan di konsol setelah dibuat. Platform memungut biaya 2% dari dana yang terkumpul.

## Persiapan

1. Satu dompet EVM ([Cara memasang dompet MetaMask](https://docs.gtokentool.com/fu-zhu-xin-xi/metamask-installation)), dengan koin native untuk biaya deploy dan gas.
2. Tentukan koin yang dipakai pengguna untuk berpartisipasi (BNB atau ERC-20 tertentu).
3. Jika bonus referral dinyalakan dan dibayar dengan token proyek, siapkan token proyek dan transfer ke konsol sebagai deposit.
4. Data proyek: nama, logo, banner, situs web, dan tautan media sosial. Bisa dilengkapi di konsol setelah dibuat.
5. Opsional: domain sendiri. Siapkan jika ingin menampilkan proyek dalam bentuk situs web; tidak memengaruhi pembuatan IDO.

## Langkah operasi

### 1. Hubungkan dompet dan pilih jaringan

Buka [https://www.gtokentool.com/idov2?chainId=56](https://www.gtokentool.com/idov2?chainId=56), hubungkan dompet, dan pilih jaringan. Biaya deploy dan biaya platform ditampilkan sesuai jaringan saat ini.

<figure><img src="../.gitbook/assets/en-mx-ido-form.png" alt=""><figcaption><p>Isi parameter IDO</p></figcaption></figure>

### 2. Atur waktu mulai dan selesai

<figure><img src="../.gitbook/assets/en-mx2-ido-1.png" alt=""><figcaption><p>Atur waktu mulai dan selesai pembelian</p></figcaption></figure>

* **Waktu mulai**: pengguna baru bisa membeli setelah waktu ini tiba.
* **Waktu selesai**: harus lebih lambat dari waktu mulai.

Setelah dibuat, kedua waktu ini bisa diubah di konsol.

### 3. Pilih koin pembayaran dan kurs

<figure><img src="../.gitbook/assets/en-mx-ido-form.png" alt=""><figcaption><p>Pilih koin pembayaran dan kurs</p></figcaption></figure>

* **Koin yang dibayar pengguna (koin penggalangan)**: menentukan apa yang dipakai pengguna untuk membeli; bisa BNB atau alamat ERC-20 apa pun. Ini bukan token proyek yang akhirnya diterima pengguna.
* **Pembelian minimum / maksimum**: batas bawah dan atas per alamat. Kosong berarti tanpa batas.
* **Kurs**: isi "1 koin partisipasi berapa token proyek", misalnya isi `10000` berarti 1 BNB = 10.000 token proyek. Kurs tidak bisa diubah setelah dibuat.
* **Alamat penerima**: koin yang disetor pengguna langsung masuk ke sini.

### 4. Atur bonus referral (opsional)

Setelah membuka "Bonus referral", Anda bisa mengatur hingga **8 level**; setiap level mengembalikan persentase dari nominal pembelian pengguna kepada pengundang pada level terkait, maksimal 100% per level.

Pilih salah satu mata pembayaran:

* **Bayar langsung dengan koin pembayaran**: bonus undangan dikirim langsung ke pengundang memakai koin partisipasi saat pengguna membeli, langsung masuk.
* **Bayar dengan token proyek**: bonus dikonversi ke token proyek dan diambil bersama bagian pembelian pengguna. Untuk opsi ini, ikat token proyek dan deposit dulu di konsol.

<figure><img src="../.gitbook/assets/en-mx-ido-referral.png" alt=""><figcaption><p>Atur tingkat bonus referral</p></figcaption></figure>

### 5. Alamat vanity (opsional)

Di "Alamat vanity" isi akhiran heksadesimal, klik `Mulai pindai`; halaman akan mencari alamat kontrak yang berakhiran karakter tersebut di latar belakang. Tidak memindai pun bisa langsung membuat; yang dipakai adalah alamat yang dihasilkan dari timestamp.

### 6. Pilih templat situs proyek

<figure><img src="../.gitbook/assets/en-mx2-ido-2.png" alt=""><figcaption><p>Pilih templat situs proyek</p></figcaption></figure>

Saat membuat, Anda bisa memilih satu templat situs proyek untuk putaran IDO ini; konsol akan memakai templat yang sama secara default:

* **#1 Klasik satu kolom**: hitam murni minimalis.
* **#2 Konsol deep space**: hitam-emas, poster di kiri dan konsol pembelian di kanan.
* **#3 Aurora**: gradien deep space dengan glassmorphism.
* **#4 Zen**: nuansa kertas krem, poster penuh dengan kartu pembelian di kanan.
* **#5 Vista**: nuansa kertas krim, tampilan yang terbuka saat scroll dengan panel pembelian di kanan.

<figure><img src="../.gitbook/assets/en-mx-ido-templates.png" alt=""><figcaption><p>Pilih templat situs proyek</p></figcaption></figure>

### 7. Periksa biaya dan buat

Di bawah halaman ditampilkan biaya layanan deploy dan "biaya platform 2% dari dana terkumpul". Setelah memastikan parameter, klik `Konfirmasi buat IDO`, lalu bayar biaya deploy dan gas di dompet.

Setelah berhasil, halaman memberikan domain sementara untuk IDO ini yang bisa langsung dibuka.

<figure><img src="../.gitbook/assets/en-mx2-ido-submit.png" alt=""><figcaption><p>Periksa biaya lalu buat IDO</p></figcaption></figure>

## Hasil dan catatan

Masuk ke [IDO saya](https://www.gtokentool.com/idov2/list?chainId=56), pilih IDO ini dan buka konsol untuk melanjutkan:

* **Lengkapi info proyek**: nama, deskripsi, logo, banner, situs web, Telegram, Twitter, dll., yang tampil di situs proyek.
* **Ubah waktu dan kuota**: waktu mulai/selesai, pembelian minimum/maksimum per alamat, dan alamat penerima bisa disesuaikan lagi.
* **Ikat token proyek dan deposit**: atur alamat token yang akhirnya diterima pengguna dan setorkan token ke prize pool; juga atur apakah pengguna bisa langsung mengambil.
* **Nyalakan berbagai sakelar**: apakah boleh membeli berulang, mode gratis (tetap dapat bonus referral tanpa ikut IDO), tampilkan total penggalangan, jumlah private sale virtual, dll.
* **Ubah bonus referral**: tingkat referral bisa terus disesuaikan.
* **Ikat domain sendiri**: beli domain di penyedia domain dan atur DNS sesuai petunjuk konsol; setelah terikat, situs proyek diakses lewat domain Anda. Jika tidak bisa mengatur DNS, hubungi admin untuk bantuan.

## FAQ

### Q: Apakah uang pengguna masuk ke platform dulu?

**A:** Tidak. Saat pengguna membayar, dana langsung masuk ke alamat penerima yang Anda isi; platform memungut biaya 2% dari dana terkumpul saat pembayaran.

### Q: Apakah kurs bisa diubah setelah dibuat?

**A:** Tidak. Kurs ditentukan saat pembuatan; untuk mengubahnya harus membuat putaran IDO baru. Waktu, kuota, dan alamat penerima bisa disesuaikan di konsol.

### Q: Kapan pengguna bisa mengambil token proyek?

**A:** Token proyek harus diikat dan disetor ke prize pool di konsol lebih dulu, lalu dibagikan sesuai pengaturan "bisa langsung diambil atau tidak". Jika belum diikat atau saldo prize pool kurang, pengguna tidak bisa mengambil.

### Q: Bonus referral maksimal berapa level? Dibayar dengan apa?

**A:** Maksimal 8 level. Bisa dibayar langsung dengan koin pembayaran, atau dikonversi ke token proyek dan dibagikan saat pengguna mengambil.

### Q: Apakah domain IDO bisa diganti?

**A:** Bisa. Setelah dibuat, Anda mendapat domain sementara; setelah mengikat domain sendiri, situs proyek bisa diakses lewat domain Anda. Domain harus dibeli dan diatur DNS sendiri di penyedia domain.

### Q: Apa penyebab umum pembuatan IDO gagal?

**A:** Penyebab umum: waktu selesai lebih awal dari waktu mulai, alamat koin partisipasi tidak terbaca, format kurs atau kuota salah, alamat penerima salah, atau koin native dompet tidak cukup. Halaman mencantumkan alasan spesifik sebelum mengirim.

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
