---
description: "Alur pembuatan token standar: pilih jaringan, hubungkan dompet, isi nama dan total supply, deploy — kontrak tanpa pajak transaksi"
---

# Token standar

Token standar adalah jenis yang paling umum dipakai: kontraknya bersih, tanpa pajak transaksi dan mekanisme tambahan, sehingga setelah deploy bisa langsung dipakai di dompet, DEX, dan block explorer. Jenis ini mendukung 14 jaringan EVM; formulir dan langkahnya identik di semua jaringan, yang berbeda hanya standar token dan biaya deploy platform.

## Tutorial video

{% embed url="https://youtu.be/vVjm0lt3CGU" %}

Jika butuh pajak transaksi atau pembagian dividen, lihat dulu [Perbandingan jenis token](dai-bi-lei-xing.md); daftar jaringan dan biaya ada di [Dukungan multi-chain](../evm/start/duo-lian-zhi-chi.md).

## Persiapan

1. Satu dompet EVM: MetaMask atau dompet ekstensi browser apa pun yang mendukung jaringan tujuan. Langkah pemasangan ada di [Cara memasang dompet MetaMask](../fu-zhu-xin-xi/metamask-installation.md).
2. Koin native jaringan tujuan: untuk membayar biaya deploy platform dan gas on-chain. BSC memakai BNB, Ethereum / Base / Arbitrum memakai ETH, jaringan lain memakai koin native masing-masing.
3. Informasi token: nama, simbol, desimal (0–18, default 18), dan total supply. Desimal dan total supply tidak bisa diubah setelah tercatat on-chain.
4. Alamat pemilik: default-nya dompet yang sedang terhubung, bisa diganti ke alamat lain. Alamat ini akan menjadi pemilik token.
5. Alamat kontrak: sebelum deploy, halaman sudah menampilkan alamat kontrak default; jika ingin alamat yang lebih mudah diingat, ganti dengan alamat vanity sebelum deploy.

## Langkah operasi

### 1. Pilih jaringan dan hubungkan dompet

Buka [halaman buat token](https://www.gtokentool.com/tokenfactory?chainId=56), pilih jaringan yang ingin dipakai di menu jaringan bagian atas, atau tambahkan `?chainId=` di alamat untuk langsung membuka jaringan terkait.

Klik "Hubungkan dompet" di kanan atas, pilih **Injected** (dompet ekstensi browser seperti MetaMask) di popup, lalu pastikan jaringan dompet sama dengan halaman.

<figure><img src="../.gitbook/assets/en-bsc-network-2026-12.png" alt=""><figcaption><p>Pilih jaringan di menu jaringan bagian atas</p></figcaption></figure>

<figure><img src="../.gitbook/assets/en-bsc-connect-2026-12.png" alt=""><figcaption><p>Pilih Injected saat menghubungkan dompet</p></figcaption></figure>

### 2. Pilih token standar dan isi informasi

Di "Pilih jenis token" klik **Token standar**, lalu isi informasi dasar:

* **Nama token**: nama lengkap yang tampil di dompet dan situs harga, misalnya `Contoh GToken`.
* **Simbol token**: singkatan, misalnya `GTD`, umumnya 3–5 huruf kapital.
* **Desimal**: jumlah angka di belakang koma, default 18; nilai 18 paling kompatibel.
* **Total supply**: jumlah yang dicetak sekaligus ke alamat pemilik saat deploy.
* **Alamat pemilik**: default dompet yang sedang terhubung, bisa diisi alamat lain.

<figure><img src="../.gitbook/assets/en-bsc-form-2026-12.png" alt=""><figcaption><p>Isi informasi token</p></figcaption></figure>

### 3. Periksa biaya lalu deploy

Gulir ke area "Deploy":

* **Alamat kontrak** sudah dibuat secara default dan bisa langsung dipakai; jika ingin alamat yang lebih mudah diingat, klik "Ingin alamat vanity?" lalu ganti.
* Pastikan "Biaya layanan deploy platform kali ini" sesuai dengan jaringan yang dipilih. Biaya jaringan dompet dihitung terpisah dan mengikuti saat tanda tangan.

Klik "Buat token", periksa jaringan, biaya platform, dan gas di dompet, konfirmasi transaksi, lalu tunggu hingga on-chain. Jika dompet belum terhubung, tombol akan menampilkan saran untuk menghubungkan lebih dulu.

<figure><img src="../.gitbook/assets/en-bsc-fee-2026-12.png" alt=""><figcaption><p>Periksa biaya platform lalu klik "Buat token"</p></figcaption></figure>

### 4. Setelah deploy selesai

Setelah transaksi dikonfirmasi, halaman menampilkan alamat kontrak token baru dan pintu masuk "Manajemen token"; operasi seperti ganti nama dan mint tambahan dilakukan di sana.

Salin alamat kontrak dan cari di block explorer jaringan terkait untuk melihat token dan transaksi deploy. Token baru tidak otomatis muncul di daftar aset dompet; di dompet, buka "Tambah token / Impor token" dan tempel alamat kontrak.

## Hasil dan catatan

* Deploy selesai jika halaman menampilkan alamat kontrak dan alamat tersebut bisa dicari di block explorer jaringan terkait.
* Biaya deploy platform dipungut sesuai jaringan dan jenis token; gas on-chain dibayar terpisah. Jumlah pastinya mengikuti halaman konfirmasi dompet.
* Nama, simbol, desimal, total supply, dan alamat kontrak tidak bisa diubah setelah on-chain — periksa sebelum mengisi.
* Jika deploy gagal, biaya platform tidak dipotong: parameter bermasalah akan diberitahukan sebelum tanda tangan dompet, dan transaksi tidak akan dibuat.
* Menerbitkan token hanyalah langkah pertama. Agar token bisa diperdagangkan, Anda tetap perlu membuat pool dan menambah likuiditas sendiri.

## FAQ

### Q: Berapa biaya menerbitkan satu token standar di BSC?

**A:** Biaya deploy platform 0,05 BNB, ditambah gas on-chain terpisah; totalnya mengikuti halaman konfirmasi dompet. Biaya jaringan lain ada di [Dukungan multi-chain](../evm/start/duo-lian-zhi-chi.md).

### Q: Bagaimana mengisi desimal dan total supply?

**A:** Untuk hampir semua token, isi desimal 18 agar kompatibel dengan dompet, DEX, dan bursa; isi total supply sesuai rencana. Keduanya tidak bisa diubah setelah deploy.

### Q: Apakah biaya platform dipotong jika deploy gagal?

**A:** Tidak. Parameter bermasalah akan diberitahukan sebelum tanda tangan dompet, dan transaksi tidak dibuat.

### Q: Apakah token langsung bisa diperdagangkan setelah dibuat?

**A:** Belum. Token standar hanya selesai di-deploy; untuk trading, Anda perlu membuat liquidity pool di DEX.

### Q: Bagaimana memasang logo atau melakukan open source?

**A:** Untuk logo, lihat [Cara menambahkan logo token](../dai-bi-zen-me-shang-tou-xiang-logo.md); untuk verifikasi open source, lihat [Open source kontrak](open-source.md).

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

