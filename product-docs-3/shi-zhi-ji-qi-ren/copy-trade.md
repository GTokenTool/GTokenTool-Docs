---
description: "Copy trading: memantau pool V2/V3 sebuah token, lalu otomatis meniru transaksi on-chain sesuai whitelist, rentang nominal, rasio, dan arah"
---

# Copy trading

Copy trading tidak memantau akun seorang KOL, melainkan **seluruh pool V2/V3** sebuah token di berbagai bursa (PancakeSwap, Uniswap, dan deployment-nya di setiap chain). Ketika muncul transaksi beli/jual yang memenuhi aturan di pool, sistem meniru transaksi serupa sesuai rasio; bisa juga dibalik: orang lain beli Anda jual, orang lain jual Anda beli.

Beberapa pengaturan kunci: whitelist menentukan "siapa yang diikuti", rentang nominal menentukan "sebesar apa order yang diikuti", rasio menentukan "berapa banyak yang diikuti", dan arah menentukan "ikut beli atau ikut jual". Setelah aturan cocok, transaksi langsung dikirim tanpa konfirmasi kedua, sehingga nilai default dibuat konservatif — verifikasi dengan nominal kecil sebelum memperbesar.

Dompet eksekusi memakai langsung kumpulan dompet yang diimpor di [Bot kapitalisasi pasar](market-cap-robot.md), tidak dikelola terpisah; copy trading adalah halaman mandiri dan tidak berhenti saat pindah ke halaman lain di situs.

## Persiapan

1. Satu dompet browser, dengan jaringan yang didukung copy trading. Saat ini: BNB Chain, BSC testnet, Ethereum, Arbitrum, Polygon, Base, X Layer, Robinhood, Arc; chain lain langsung menampilkan "copy trading untuk chain ini belum didukung". Langkah pemasangan ada di [Cara memasang dompet MetaMask](../fu-zhu-xin-xi/metamask-installation.md).
2. Dompet eksekusi: buat / impor di panel dompet [Bot kapitalisasi pasar](market-cap-robot.md) atau "Kelola dompet" di halaman ini. Setiap dompet menyiapkan tiga hal: nominal copy trading ini, biaya layanan 5%, dan cadangan gas minimal 0,001 koin native.
3. Token sudah punya pool: token punya pool di bursa V2 atau V3 seperti PancakeSwap / Uniswap. Setelah alamat kontrak diisi, halaman otomatis mencari pool; tidak perlu mencari alamat pool manual.
4. Biaya: setiap transaksi dikenakan **5%** dari nilai transaksi, dalam koin acuan (pool koin native berarti BNB, pool USDT berarti USDT); order beli dipotong dari dompet, order jual dipotong dari hasil transaksi. Tidak ada biaya tetap per chain; tanpa keanggotaan pun bisa dipakai.

## Langkah operasi

### 1. Buka halaman copy trading dan hubungkan dompet

Buka [Copy trading](https://www.gtokentool.com/bot/follow?chainId=56), pastikan BNB Chain di menu jaringan atas, klik "Hubungkan dompet" di kanan atas, lalu pilih **Injected** (dompet ekstensi browser seperti MetaMask). Setelah terhubung, dompet eksekusi dan pengiriman transaksi baru bisa dilakukan.

<figure><img src="../.gitbook/assets/en-ct-01-connect-injected.png" alt=""><figcaption><p>Pilih Injected saat menghubungkan dompet</p></figcaption></figure>

### 2. Pilih DEX, isi alamat token, pilih tingkat fee

Di "Pengaturan copy trading" pilih DEX (di BNB Chain ada PancakeSwap V2/V3, Uniswap V2/V3), lalu tempel alamat kontrak token yang akan diikuti. Setelah alamat diisi, panel otomatis mencari pool dan menampilkan pasangan trading, harga referensi, dan pool yang dipantau di bilah ringkasan.

Jika memilih DEX V3, pilih juga tingkat fee: PancakeSwap V3 0,01% / 0,05% / 0,25% / 1%, Uniswap V3 0,01% / 0,05% / 0,3% / 1%; tingkat yang tidak punya pool di DEX tersebut akan abu-abu. Harga berbeda per tingkat, pilihan ada di Anda. "Koin acuan (base pool)" kosong berarti pool koin native (BNB); Anda juga bisa memilih USDT dan sejenisnya.

<figure><img src="../.gitbook/assets/en-ct-02-dex-token-pool.png" alt=""><figcaption><p>Pilih DEX dan isi alamat token; panel otomatis menemukan pasangan dan pool yang dipantau</p></figcaption></figure>

### 3. Atur whitelist, rentang nominal, dan arah

**Whitelist** satu alamat per baris, menentukan hanya transaksi dari alamat tersebut yang diikuti; kosong berarti tidak membatasi siapa yang diikuti, tetapi seluruh transaksi pool akan dihitung (halaman memberi peringatan merah). **Alamat pengecualian** tidak diikuti; dompet eksekusi otomatis dimasukkan agar tidak mengikuti diri sendiri.

**Rentang nominal pantau** diisi dalam koin acuan (pool koin native berarti BNB); order sumber di bawah batas bawah atau di atas batas atas tidak diikuti; batas atas kosong berarti tanpa batas. **Rasio copy** adalah persentase jumlah order sumber, rentang 1–500: untuk beli dihitung dari BNB yang dibelanjakan order sumber — order sumber membeli 1 BNB, rasio 100% berarti ikut 1 BNB, rasio 10% berarti 0,1 BNB; untuk jual dihitung dari jumlah token yang dijual order sumber. **Perlindungan slippage** dipakai untuk menghitung jumlah minimum yang diterima transaksi ini; default 10%.

Terakhir centang arah: order beli bisa "Ikut beli" atau "Balik jual"; order jual bisa "Ikut jual" atau "Balik beli"; kedua sakelar bisa dinyalakan salah satu saja. Perhatikan fakta penting di bawah bagian ini: setelah aturan cocok, transaksi langsung dikirim tanpa konfirmasi kedua, dan setiap transaksi dikenakan biaya layanan 5% dari nilai transaksi.

<figure><img src="../.gitbook/assets/en-ct-03-rules-whitelist-ratio.png" alt=""><figcaption><p>Whitelist, rentang nominal, rasio, slippage, dan arah beli/jual</p></figcaption></figure>

### 4. Siapkan dompet eksekusi

Buka kartu "Dompet eksekusi"; di sini tercantum kumpulan dompet yang sama dengan bot kapitalisasi pasar, dengan tabel alamat / saldo koin native / saldo token / urutan copy. Copy trading memakai dompet ini bergiliran sesuai urutan; setiap dompet harus cukup untuk "nominal ini + biaya layanan 5%", lalu menyisakan sedikit koin native untuk gas.

Jika dompet kurang atau ingin mengganti kumpulan, klik "Kelola dompet" di kanan kartu untuk membuka "Dompet bot", lalu impor private key atau buat dompet baru; kumpulan dompet tidak bisa diubah saat copy trading berjalan — hentikan dulu.

<figure><img src="../.gitbook/assets/en-ct-04-execution-wallets.png" alt=""><figcaption><p>Dompet eksekusi: alamat, saldo, dan urutan copy</p></figcaption></figure>

### 5. Mulai copy trading

Klik "Mulai copy trading" untuk memulai pemantauan. Selama berjalan, di atas panel muncul bilah merah "Copy trading berjalan" dengan empat penghitung: pindai / cocok / eksekusi / lewati; pengaturan terkunci, dan untuk mengubah konfigurasi klik "Hentikan copy trading" dulu. Pindah ke halaman lain di situs tidak menghentikannya; menutup atau refresh halaman, atau berganti chain, akan menghentikannya.

<figure><img src="../.gitbook/assets/en-ct-05-start-run.png" alt=""><figcaption><p>Klik "Mulai copy trading" untuk memantau transaksi pool</p></figcaption></figure>

## Hasil dan catatan

Setelah berjalan, log ditulis baris demi baris: pasangan trading dan jumlah pool yang dipantau, pengaturan yang benar-benar berlaku, dan alasan setiap copy atau lewati.

<figure><img src="../.gitbook/assets/en-ct-06-running-log.png" alt=""><figcaption><p>Log: pool yang dipantau, pengaturan berlaku, dan transaksi yang difilter</p></figcaption></figure>

* Hash yang ditandai "order sumber" adalah transaksi orang lain yang memicu copy; yang ditandai "transaksi" adalah transaksi yang Anda kirim. Hash bisa diklik untuk membuka block explorer.
* Lewat ada dua penulisan: filter seperti tidak ada di whitelist, kena alamat pengecualian, arah tidak dinyalakan digabung menjadi satu baris "filter 1 menit terakhir" beserta jumlahnya; nominal di luar rentang, saldo dompet kurang, cadangan gas tidak cukup langsung ditulis satu baris lewat. "Sembunyikan yang dilewati" bisa menyembunyikan baris lewat.
* Biaya layanan 5% hanya salah satu komponen; masih ada biaya pool (V2 sekitar 0,25%–0,3%, V3 sesuai tingkat), slippage, dan gas. Copy trading memindahkan transaksi orang lain sesuai aturan dan tidak menjamin transaksi ikut beli ini untung.
* Jika whitelist kosong, setiap order beli di pool yang masuk rentang nominal akan memicu; disarankan isi satu-dua alamat, rasio sekitar 10%, jalankan satu transaksi kecil dulu baru perbesar.
* Copy trading terbalik juga memakai uang nyata: orang lain beli Anda jual, dalam tren naik satu arah itu berarti short melawan tren; verifikasi dengan nominal kecil dulu.
* Berganti chain di bar atas langsung menghentikan copy trading (yang dipantau adalah pool chain lama); jika berganti token atau tingkat fee, konfirmasi lagi "Pool yang dipantau" di bilah ringkasan.
* Private key dompet eksekusi hanya ditandatangani di browser lokal; copy trading sendiri tidak menyimpan atau mengunggah private key tambahan; kumpulan dompet sama dengan bot kapitalisasi pasar.

## FAQ

### Q: Apakah copy trading memakai private key?

**A:** Dompet eksekusi dibuat atau diimpor di panel bot kapitalisasi pasar, tanda tangan dilakukan di browser lokal; copy trading sendiri tidak menyimpan atau mengunggah private key tambahan.

### Q: Chain mana yang didukung?

**A:** BNB Chain, BSC testnet, Ethereum, Arbitrum, Polygon, Base, X Layer, Robinhood, Arc. Chain lain setelah terhubung akan menampilkan "Copy trading untuk chain ini belum didukung: belum ada bursa V2/V3 yang bisa diikuti di chain ini".

### Q: Bolehkah whitelist dikosongkan?

**A:** Boleh, tetapi berarti mengikuti seluruh transaksi pool; setiap order beli dalam rentang nominal akan memicu. Jika hanya ingin mengikuti orang tertentu, isi whitelist satu per baris.

### Q: Mengapa sebagian transaksi tidak diikuti?

**A:** Rentang nominal, whitelist, alamat pengecualian, dan arah sudah memfilter sebagian; setelah cocok pun bisa dilewati karena saldo dompet kurang, cadangan gas tidak cukup, atau node terlambat. Log menulis alasan spesifik; alasan jenis tidak mengikuti digabung dengan penghitung.

### Q: Bagaimana biaya layanannya dihitung?

**A:** Setiap transaksi 5% dari nilai transaksi, dalam koin acuan. Contoh pool koin native, rasio 100% mengikuti order beli 1 BNB: transaksi ini memakai 1 BNB ditambah biaya layanan 0,05 BNB (gas terpisah); order jual dipotong 5% dari hasil transaksi.

### Q: Apa hubungan copy trading dengan bot kapitalisasi pasar?

**A:** Keduanya memakai kumpulan dompet eksekusi dan daftar node yang sama, tetapi copy trading adalah halaman mandiri /bot/follow yang memantau transaksi nyata di pool, bukan volume berkala; saat berganti chain copy trading berhenti.

### Q: Apa itu copy trading terbalik?

**A:** Membalik arah: order sumber beli, Anda jual; order sumber jual, Anda beli. Cocok untuk hedging atau menangkap rebound, tetapi tetap order nyata dan tetap bisa rugi; verifikasi dengan nominal kecil dulu.

## Terhubung dengan GTokenTool <a href="#lian-jie-gtokentool" id="lian-jie-gtokentool"></a>

* **Komunitas Telegram**: [klik untuk masuk grup resmi](https://t.me/gtokentool)
* **Twitter (X)**: [ikuti kami untuk kabar terbaru](https://x.com/gtokentool)
* **Dokumentasi resmi**: [buka dokumentasi GitBook](https://docs.gtokentool.com/)
* **Kode open source**: [kunjungi repositori GitHub](https://github.com/GTokenTool/GTokenTool-Docs/)
* **Tutorial video**: [berlangganan kanal YouTube](https://www.youtube.com/@GTokenTool)

> Peringatan risiko dan penafian
>
> GTokenTool berhak mengubah, memodifikasi, atau membatalkan pengumuman ini kapan saja dengan alasan apa pun tanpa pemberitahuan sebelumnya.
>
> Informasi di atas hanya untuk referensi. GTokenTool tidak merekomendasikan atau menjamin aset virtual, produk, atau promosi apa pun di platform ini. Harga aset virtual sangat fluktuatif, dan investasi serta perdagangan aset virtual mengandung risiko besar. **Berinvestasilah dengan hati-hati.**
