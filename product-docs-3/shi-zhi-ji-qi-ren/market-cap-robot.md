---
description: "Bot kapitalisasi pasar: memakai dompet massal sendiri untuk volume, beli, jual, dan beli rendah jual tinggi; mendukung banyak chain EVM"
---

# Bot kapitalisasi pasar

Bot kapitalisasi pasar memakai sekumpulan dompet yang Anda buat atau impor untuk membeli dan menjual token Anda sendiri: volume transaksi dan aktivitas pemegang berasal dari dompet yang Anda kendalikan, bukan dompet sewaan. Strateginya mencakup beli, jual, volume trading, dan beli rendah jual tinggi (termasuk volume anti-MEV); rentang nominal, interval, dan slippage bisa diatur, dan setiap transaksi tercatat di log.

## Tutorial video

{% embed url="https://youtu.be/wogKatGN3Ls" %}

Bot berjalan di tab browser Anda sendiri, tidak diunggah ke server; jaringan mengikuti menu jaringan di atas halaman, dan semua chain EVM yang didukung situs utama bisa dipakai.

## Persiapan

1. Satu dompet browser: MetaMask atau dompet EVM apa pun untuk menghubungkan dompet utama halaman. Langkah pemasangan ada di [Cara memasang dompet MetaMask](../fu-zhu-xin-xi/metamask-installation.md).
2. Dompet operasional: buat sekumpulan di "Dompet bot", atau impor private key yang sudah ada. Private key hanya disimpan di browser lokal dan bisa diatur cara membukanya; setiap dompet perlu diisi terpisah: nominal beli per transaksi + sedikit gas.
3. Biaya: biaya layanan per transaksi berbeda per chain (di BSC 0,0001 BNB/transaksi, di Ethereum 0,00003 ETH/transaksi, mengikuti tampilan halaman); setelah keanggotaan market cap aktif, memakai node publik platform tidak dikenakan biaya per transaksi. **Keanggotaan market cap hanya bisa dibuka di BNB Chain**, setelah aktif berlaku juga di chain lain.
4. Token sudah punya pool: setelah alamat kontrak diisi, panel otomatis menampilkan pool yang bisa dipakai (jenis pool, koin acuan, tingkat fee).

## Langkah operasi

### 1. Pilih jaringan dan hubungkan dompet

Buka [Bot kapitalisasi pasar](https://www.gtokentool.com/bot/robot?chainId=56), pilih chain di menu jaringan atas, klik "Hubungkan dompet" di kanan atas, lalu pilih **Injected** (dompet ekstensi browser seperti MetaMask).

<figure><img src="../.gitbook/assets/en-bsc-connect-2026-12.png" alt=""><figcaption><p>Pilih Injected saat menghubungkan dompet</p></figcaption></figure>

### 2. Isi alamat token dan pilih pool

Di "1 · Aset trading" tempel alamat kontrak token; panel otomatis membaca pool yang bisa diperdagangkan. Node default adalah node platform (keanggotaan memakai node publik tanpa biaya); pool bisa dipilih "Otomatis sesuai likuiditas" atau "Tentukan manual".

<figure><img src="../.gitbook/assets/en-bot-target-2026-12.png" alt=""><figcaption><p>Isi alamat token, pilih node dan pool</p></figcaption></figure>

### 3. Pilih strategi dan atur parameter

Di "2 · Strategi berjalan" pilih salah satu: beli, jual, volume trading, beli rendah jual tinggi, atau volume anti-MEV. Lalu atur rentang nominal per transaksi, interval antar batch, dan slippage; di "Pengaturan lanjutan" Anda bisa mengatur harga target dan alokasi dompet.

<figure><img src="../.gitbook/assets/en-bot-strategy-2026-12.png" alt=""><figcaption><p>Pilih strategi dan atur nominal, interval, serta slippage</p></figcaption></figure>

### 4. Siapkan dompet dan mulai berjalan

Di "3 · Berjalan" klik "Kelola dompet", buat atau impor dompet operasional; lakukan "Persiapan dompet" (isi gas dan nominal beli setiap dompet), lalu klik "Otorisasi awal".

Pilih cara eksekusi "Aman" atau "Cepat", lalu atur jumlah dompet per putaran. Untuk percobaan pertama, disarankan 1 dompet per putaran dengan nominal kecil; setelah memastikan log transaksi dan alasan gagal normal, baru perbesar.

<figure><img src="../.gitbook/assets/en-bot-wallets-2026-12.png" alt=""><figcaption><p>Dompet bot: buat atau impor dompet massal</p></figcaption></figure>

<figure><img src="../.gitbook/assets/en-bot-run-2026-12.png" alt=""><figcaption><p>Atur cara eksekusi dan jumlah dompet per putaran, lalu mulai</p></figcaption></figure>

### 5. Lihat log dan berhenti

Log menampilkan per putaran dan per transaksi; hash transaksi bisa diklik untuk membuka block explorer. Berganti halaman tidak menghentikan bot; menutup atau refresh halaman akan menghentikannya. Setelah berhenti, kumpulkan token dan koin native ke satu alamat di halaman yang sama.

## Hasil dan catatan

* Kerugian tetap setiap putaran "beli + jual" adalah: pajak beli + pajak jual + biaya pool × 2 + price impact × 2 + gas × 2. Pool tanpa pajak sekitar 0,6%–1%; token berpajak 5%/5% sekali bolak-balik sudah lebih dari 10%.
* Terlalu cepat mudah terkena sandwich attack (MEV); disarankan mulai dengan 1 dompet per putaran dan interval lebih panjang.
* Private key hanya di browser lokal; simpan hasil ekspor dengan baik, siapa pun yang memilikinya bisa mengambil token di dalamnya.
* Bot berjalan mengikuti tab; menutup atau refresh halaman menghentikan tugas yang sedang berjalan.
* Keanggotaan market cap hanya bisa dibuka di BNB Chain; setelah aktif, bot di chain lain juga bisa memakai node publik tanpa biaya per transaksi.

## FAQ

### Q: Apakah wajib keanggotaan untuk memakai bot?

**A:** Tidak juga, tetapi kuota lebih rendah dan biaya per transaksi lebih tinggi; setelah keanggotaan aktif, node publik tidak dikenakan biaya per transaksi. Keanggotaan hanya bisa dibuka di BNB Chain dan berlaku di semua chain setelah aktif.

### Q: Di mana private key dompet disimpan?

**A:** Dompet yang dibuat disimpan di browser Anda, tidak hilang saat refresh, dan bisa diekspor kapan saja; bisa diatur cara membuka dengan enkripsi.

### Q: Chain mana yang didukung?

**A:** Mengikuti menu jaringan atas: semua chain EVM yang didukung situs utama (BNB Chain, Ethereum, Base, Arbitrum, Polygon, opBNB, Core, X Layer, Conflux eSpace, ApeChain, Morph, ARC, Robinhood, dll.).

### Q: Mengapa terkena sandwich?

**A:** Sandwich attack terjadi ketika orang lain melihat order beli Anda lalu menyisipkan transaksi sebelum dan sesudahnya untuk mengambil selisih. Pilih strategi "Volume anti-MEV", atau perpanjang interval dan kurangi jumlah dompet per putaran.

### Q: Berapa biaya untuk volume trading?

**A:** Kerugian tetap setiap putaran beli-jual ada di "Hasil dan catatan" di atas; tujuan volume trading adalah menekan kerugian bawaan seminimal mungkin, bukan mencari untung.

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

