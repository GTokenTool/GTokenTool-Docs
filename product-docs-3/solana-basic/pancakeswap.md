---
description: Menambah atau menarik likuiditas V2 di PancakeSwap, termasuk menghubungkan dompet, memilih pasangan, otorisasi, dan menarik pool.
---

# PancakeSwap: tambah / hapus likuiditas

PancakeSwap adalah DEX yang paling umum dipakai di BSC. Artikel ini mengikuti alur standar V2: memadukan token Anda dengan koin base pool seperti BNB atau USDT menjadi satu pasangan trading, lalu menambah likuiditas; penarikan pool juga dilakukan di halaman likuiditas yang sama.

## Persiapan

1. Satu dompet EVM ([Cara memasang dompet MetaMask](https://docs.gtokentool.com/fu-zhu-xin-xi/metamask-installation)), dan beralih ke BSC.
2. Siapkan sedikit BNB di dompet untuk gas, serta dua token yang akan ditambahkan ke pool.
3. Alamat kontrak token. Hindari memilih token palsu dengan nama sama.
4. Tentukan harga awal: pool V2 menetapkan harga berdasarkan rasio jumlah yang disetor di kedua sisi.
5. Token dengan pajak transfer, dividen, atau batas per alamat hanya boleh masuk pool V2, bukan V3.

## Langkah operasi

### 1. Hubungkan dompet

Buka PancakeSwap: [https://pancakeswap.finance/?chain=bsc](https://pancakeswap.finance/?chain=bsc), lalu klik hubungkan dompet di kanan atas.

<figure><img src="../.gitbook/assets/en-solb-pancake-home.png" alt=""><figcaption><p>Buka PancakeSwap</p></figcaption></figure>

Pilih MetaMask dan konfirmasi di dompet.

<figure><img src="../.gitbook/assets/en-solb-pancake-connect-wallet.png" alt=""><figcaption><p>Pilih dompet</p></figcaption></figure>

<figure><img src="../.gitbook/assets/en-solb-pancake-wallet-connected.png" alt=""><figcaption><p>Berhasil terhubung</p></figcaption></figure>

### 2. Buka halaman likuiditas dan pilih V2

Di menu, cari "Earn" → "Farms / Liquidity", atau langsung buka [halaman posisi likuiditas](https://pancakeswap.finance/liquidity/positions).

<figure><img src="../.gitbook/assets/en-solb-pancake-liquidity-pools.png" alt=""><figcaption><p>Masuk ke likuiditas</p></figcaption></figure>

<figure><img src="../.gitbook/assets/en-solb-pancake-positions.png" alt=""><figcaption><p>Halaman posisi likuiditas</p></figcaption></figure>

Klik "Tambah likuiditas".

<figure><img src="../.gitbook/assets/en-solb-pancake-add-liquidity.png" alt=""><figcaption><p>Tambah likuiditas</p></figcaption></figure>

### 3. Pilih pasangan trading

Pilih dua token: umumnya BNB atau USDT di sisi kiri, dan token Anda sendiri di sisi kanan.

<figure><img src="../.gitbook/assets/en-solb-pancake-choose-pair.png" alt=""><figcaption><p>Pilih pasangan trading</p></figcaption></figure>

<figure><img src="../.gitbook/assets/en-solb-pancake-token-search.png" alt=""><figcaption><p>Cari token Anda</p></figcaption></figure>

Setelah memilih pasangan, pastikan memilih "Tambah likuiditas V2". V3 hanya cocok untuk token standar; token berfitur wajib memakai V2.

<figure><img src="../.gitbook/assets/en-solb-pancake-choose-v2.png" alt=""><figcaption><p>Pilih V2</p></figcaption></figure>

### 4. Masukkan jumlah, otorisasi, lalu tambah

Isi jumlah kedua token sesuai rencana Anda. Rasio kedua jumlah adalah harga awal: misalnya 1000 USDT + 1000 token berarti harga pembukaan 1U.

<figure><img src="../.gitbook/assets/en-solb-pancake-enter-amounts.png" alt=""><figcaption><p>Masukkan jumlah kedua sisi</p></figcaption></figure>

Otorisasi USDT dan token Anda satu per satu.

<figure><img src="../.gitbook/assets/en-solb-pancake-enable-usdt.png" alt=""><figcaption><p>Otorisasi token</p></figcaption></figure>

Setelah otorisasi berhasil, klik "Tambah" dan konfirmasi di dompet. Setelah selesai, kembali ke halaman likuiditas untuk melihat info pool.

<figure><img src="../.gitbook/assets/14.jpg" alt=""><figcaption><p>Penambahan selesai</p></figcaption></figure>

### 5. Menarik likuiditas (tarik pool)

Di halaman likuiditas, temukan posisi Anda dan klik "Kelola pasangan ini".

<figure><img src="../.gitbook/assets/en-solb-pancake-position-actions.png" alt=""><figcaption><p>Kelola posisi</p></figcaption></figure>

Klik "Hapus".

<figure><img src="../.gitbook/assets/en-solb-pancake-remove-form.png" alt=""><figcaption><p>Hapus likuiditas</p></figcaption></figure>

Pilih persentase penarikan: 50% menarik setengah, `Maks` menarik 100%.

<figure><img src="../.gitbook/assets/en-solb-pancake-remove-percentage.png" alt=""><figcaption><p>Pilih persentase penarikan</p></figcaption></figure>

Klik otorisasi dan setujui di dompet.

<figure><img src="../.gitbook/assets/en-solb-pancake-remove-enable.png" alt=""><figcaption><p>Otorisasi</p></figcaption></figure>

<figure><img src="../.gitbook/assets/19.jpg" alt=""><figcaption><p>Konfirmasi dompet</p></figcaption></figure>

Klik "Hapus" lagi dan konfirmasi transaksi bertahap untuk menarik likuiditas. Setelah kembali ke halaman likuiditas, posisi akan hilang.

<figure><img src="../.gitbook/assets/en-solb-pancake-remove-confirm.png" alt=""><figcaption><p>Konfirmasi penarikan</p></figcaption></figure>

<figure><img src="../.gitbook/assets/21.jpg" alt=""><figcaption><p>Menunggu on-chain</p></figcaption></figure>

<figure><img src="../.gitbook/assets/22.jpg" alt=""><figcaption><p>Selesai</p></figcaption></figure>

<figure><img src="../.gitbook/assets/23.jpg" alt=""><figcaption><p>Konfirmasi dompet</p></figcaption></figure>

<figure><img src="../.gitbook/assets/24.jpg" alt=""><figcaption><p>Posisi sudah ditarik</p></figcaption></figure>

## Hasil dan catatan

* Setelah berhasil menambah pool, Anda memperoleh token LP dan mendapat bagian biaya transaksi pasangan tersebut.
* Penarikan pool hanya mengambil bagian Anda; likuiditas yang ditambahkan orang lain tidak tersentuh.
* Jangan mentransfer token langsung ke alamat pool — untuk menambah pool, gunakan hanya "Tambah likuiditas".
* Semakin besar pool, semakin lancar transaksi. Satu transaksi di PancakeSwap umumnya tidak boleh melebihi 25% cadangan pool; jika pool terlalu kecil, sering muncul "likuiditas tidak cukup".
* Token dengan pajak transfer, dividen, atau callback hanya boleh memakai V2; menambahkannya ke V3 bisa membuat pool tidak berjalan normal.

## FAQ

### Q: Berapa token yang harus ditambahkan saat pertama kali membuat pool?

**A:** Tidak ada angka wajib; tentukan berdasarkan tokenomika dan rencana harga. Umumnya disarankan pool minimal setara 300U atau 1 BNB agar transaksi lebih lancar.

### Q: Apa arti pesan "likuiditas tidak cukup"?

**A:** Pool terlalu kecil sehingga jumlah satu transaksi melebihi proporsi yang bisa ditanggung pool. Kurangi nominal atau tambah likuiditas agar pool lebih besar.

### Q: Apakah menarik pool bisa ikut menarik likuiditas orang lain?

**A:** Tidak. Anda hanya bisa menarik bagian LP milik Anda; bagian orang lain di pool tidak terpengaruh.

### Q: Bolehkah mentransfer token langsung ke alamat pool?

**A:** Tidak. Transfer langsung bisa dimanfaatkan bot arbitrase; cara yang benar adalah "Tambah likuiditas" di PancakeSwap.

### Q: Bagaimana memilih V2 atau V3?

**A:** Token dengan pajak transfer, dividen, atau mekanisme lain hanya bisa memakai V2; V3 saat ini hanya cocok untuk token standar.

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
