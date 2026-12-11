---
description: Di halaman manajemen kapitalisasi pasar, pilih pasangan token dan DEX, impor dompet, lalu jalankan pump, dump, volume trading, atau volume anti-MEV secara batch.
---

# Bot volume Jupiter

Manajemen kapitalisasi pasar bisa menetapkan dan menjalankan perintah trading otomatis, melakukan order batch di DEX yang dipilih. Tutorial volume anti-MEV, dump multi-thread, dan pintu Raydium di dokumentasi membuka halaman "Manajemen kapitalisasi pasar" yang sama; hanya DEX default atau mode yang dijelaskan berbeda.

Artikel ini masuk lewat pintu "Kapitalisasi pasar"; DEX default PumpFun AMM, dan memakai "Pump" sebagai contoh lengkap. Penjelasan volume anti-MEV, dump dan multi-thread, serta pintu Raydium ada di tautan akhir.

## Demo video

{% embed url="https://youtu.be/uO_NzeIGos8" %}

## Persiapan

1. Satu komputer atau ponsel dengan dompet Solana terpasang ([Cara memasang dompet Phantom](../auxiliary-tutorial/phantom-wallet-installation.md)).
2. Alamat token tujuan. Koin dasar (koin nilai) default SOL saat halaman dibuka.
3. Dompet yang akan mengeksekusi transaksi. Tambahkan lewat "Impor dompet" di "Daftar dompet". Jangan kirim private key ke siapa pun dan jangan menampilkannya di chat atau tangkapan layar.
4. Dompet yang diimpor harus menyiapkan SOL sendiri untuk biaya layanan platform, biaya jaringan, dan priority fee gas; saat membeli juga perlu koin dasar cukup.
5. Biaya: setiap transaksi dompet di manajemen kapitalisasi pasar dikenakan biaya layanan platform 0,001 SOL, harga anggota 0,0001 SOL; setiap transaksi tetap membayar biaya jaringan Solana, priority fee gas, biaya venue trading, dan slippage. Menghubungkan dompet dipakai untuk memverifikasi status anggota dan menampilkan saldo; transaksi sebenarnya ditandatangani dompet yang diimpor.
6. Selama berjalan, halaman ini harus tetap terbuka. Setelah tab ditutup, tidak ada server yang melanjutkan order.

## Langkah operasi

### 1. Masuk halaman manajemen kapitalisasi pasar dan pastikan jaringan

Buka halaman manajemen kapitalisasi pasar: [https://sol.gtokentool.com/zh-CN/market/jupMarket](https://sol.gtokentool.com/zh-CN/market/jupMarket)

Navigasi kiri "Kapitalisasi pasar", panel kanan "Modul ini · Manajemen kapitalisasi pasar". Judul halaman "Manajemen kapitalisasi pasar", DEX default PumpFun AMM. Alamat lama `https://sol.gtokentool.com/zh-CN/market/marketManagement` dialihkan ke halaman ini.

Klik **Connect** di kanan atas untuk menghubungkan dompet, pastikan jaringan **Solana Mainnet** dan bahasa Mandarin. Tangkapan layar artikel ini adalah status kosong sebelum dompet terhubung.

Di atas halaman ada dua tab "Manajemen kapitalisasi pasar" dan "Riwayat berjalan", serta "Layar penuh". Di bawahnya "Laporan data" (bertanda "data diperbarui otomatis setiap 40 detik") dan "Verifikasi saldo".

<figure><img src="../../.gitbook/assets/en-solmkt-jup-enter.png" alt="Halaman manajemen kapitalisasi pasar, kiri kapitalisasi pasar, DEX default PumpFun AMM"><figcaption><p>Masuk manajemen kapitalisasi pasar dari pintu "Kapitalisasi pasar", hubungkan dompet dan pastikan jaringan Solana Mainnet</p></figcaption></figure>

### 2. Pilih pasangan token dan DEX

Di "Pasangan token" (01), klik "Pilih token tujuan" dan isi token tujuan. "Koin dasar (koin nilai)" default SOL (alamat pada tangkapan layar tampil So11...1112). Setelah diklik muncul jendela "Pilih koin dasar" dengan daftar: SOL / Wrapped SOL, USDC / USD Coin, USDT / USDT, USD1 / USD1, ANTFUN / ANTFUN.

<figure><img src="../../.gitbook/assets/en-solmkt-jup-token-pair.png" alt="Pasangan token: pilih token tujuan, koin dasar SOL, DEX PumpFun AMM"><figcaption><p>Pilih token tujuan dan koin dasar. Pintu "Kapitalisasi pasar" default DEX PumpFun AMM</p></figcaption></figure>

<figure><img src="../../.gitbook/assets/en-solmkt-jup-base-token.png" alt="Jendela pilih koin dasar"><figcaption><p>Pilih koin dasar: SOL, USDC, USDT, USD1, ANTFUN</p></figcaption></figure>

"Pilih DEX" di pintu "Kapitalisasi pasar" default PumpFun AMM. Dropdown berisi 11 item, label berurutan: Raydium AMM, Raydium CPMM, Raydium CLMM, Bonk, PUMP, PumpFun AMM, BoopFun, Moonit, Meteora, Orca, Believe. Menu tidak memuat nama Letsbonk atau LetsBonk, juga tidak ada opsi bernama Raydium Auto, RaydiumV2, RaydiumV3, dan halaman tidak memiliki kontrol "jenis pool" terpisah.

Penjelasan halaman menyebut Raydium Auto akan memilih pool secara otomatis di AMM v4 / CPMM / CLMM; itu penjelasan di halaman, dropdown tidak memuat item "Raydium Auto". FAQ menyatakan: saat menjalankan beberapa token sekaligus, token tersebut harus memakai jenis pool yang sama.

Di bawah pasangan token ada peringatan "Wajib dibaca": slippage beli jangan terlalu tinggi, pembelian jangan terlalu cepat agar tidak diserang bot sandwich; jika ada beberapa base pool, pilih DEX yang sesuai. Kerugian ekonomi akibat pengaturan atau pemilihan pool yang salah bukan tanggung jawab platform. Ikuti petunjuk halaman.

<figure><img src="../../.gitbook/assets/en-solmkt-jup-dex-list-a.png" alt="Bagian awal dropdown pilih DEX"><figcaption><p>Bagian awal pilihan DEX: Raydium AMM, Raydium CPMM, Raydium CLMM, Bonk, PUMP, PumpFun AMM</p></figcaption></figure>

<figure><img src="../../.gitbook/assets/en-solmkt-jup-dex-list-b.png" alt="Bagian akhir dropdown pilih DEX"><figcaption><p>Bagian akhir pilihan DEX: PumpFun AMM, BoopFun, Moonit, Meteora, Orca, Believe</p></figcaption></figure>

### 3. Impor dompet

Di "Daftar dompet" (06), tombolnya "Impor dompet", "Muat ulang dompet", "Hapus semua", "Jual semua", serta "Transfer" dan "Kumpulkan". Kolom tabel: #, alamat, saldo SOL, operasi, beli, jual. Status kosong: belum ada dompet diimpor, klik "Impor dompet" untuk menambah. Di bawah tampil jumlah dompet diimpor dan dompet tercentang.

"Jual semua" dipakai untuk menjual token tujuan di dompet terpilih. Artikel ini hanya menjelaskan fungsi tombol; "Jual semua" tidak dijalankan. Disarankan klik "Muat ulang dompet" sebelum setiap penggunaan. Jangan menempel private key di tutorial atau chat.

<figure><img src="../../.gitbook/assets/en-solmkt-jup-wallet-list.png" alt="Status kosong daftar dompet"><figcaption><p>Klik "Impor dompet" untuk menambah. Daftar kosong jika belum diimpor</p></figcaption></figure>

### 4. Lihat empat mode, lalu atur parameter dengan contoh "Pump"

"Mode" (02) punya empat opsi: pump, dump, volume trading, volume anti-MEV. Pintu Raydium juga memakai empat mode ini.

* **Pump:** nominal default "Tetap" 0,01 SOL; bisa juga "Semua", "Acak", "Persentase acak". Interval eksekusi (detik) default 0 sampai 1, slippage (%) default 10, GAS default "Default" dengan nilai 500.000 (bukan "Cepat"). Pengaturan lanjutan default mati: multi-thread, volume banyak koin bersamaan, batas beli maksimum, jumlah putaran, beli lalu jual langsung. Tidak ada kolom "harga target".
* **Dump:** nominal default "Tetap" 1000 (tanpa akhiran SOL pada tangkapan layar). Interval eksekusi, slippage, dan GAS sama dengan pump. Pengaturan lanjutan default mati: multi-thread, volume banyak koin bersamaan, jumlah putaran. Langkah detail ada di [Dump cepat multi-thread](market-cap-multi-threaded-rapid-market-dumping.md).
* **Volume trading:** probabilitas beli (%) default 50, probabilitas jual (%) default 50, nominal beli (SOL) default 0,01 sampai 0,02, persentase nominal jual (%) default 40 sampai 60, ambang minimum token jual () default 1. Parameter eksekusi sama. Pengaturan lanjutan default mati: multi-thread, volume banyak koin bersamaan, jumlah putaran.
* **Volume anti-MEV:** opsi nominal sama dengan pump, default juga "Tetap" 0,01 SOL. Pengaturan lanjutan default mati: multi-thread, volume banyak koin bersamaan, token sebagai biaya, flash loan, jumlah putaran. Detail di [Volume anti-MEV](pump.fun-market-cap-anti-pinch-brush-amount.md).

Penjelasan pengaturan lanjutan: "Semua fitur opsional dikumpulkan di sini, default tertutup; jangan sentuh jika tidak perlu."

Artikel ini memakai "Pump" sebagai contoh: pastikan mode "Pump", periksa nominal, interval eksekusi, slippage, dan GAS, lalu buka pengaturan lanjutan sesuai kebutuhan.

<figure><img src="../../.gitbook/assets/en-solmkt-jup-mode-buy.png" alt="Nominal default, parameter eksekusi, dan pengaturan lanjutan mode pump"><figcaption><p>Contoh "Pump": default tetap 0,01 SOL, interval 0–1 detik, slippage 10%, GAS default 500.000</p></figcaption></figure>

<figure><img src="../../.gitbook/assets/en-solmkt-jup-mode-sell.png" alt="Parameter default mode dump"><figcaption><p>Ringkasan mode dump. Langkah lengkap ada di tutorial dump cepat multi-thread</p></figcaption></figure>

<figure><img src="../../.gitbook/assets/en-solmkt-jup-mode-wash.png" alt="Parameter default mode volume trading"><figcaption><p>Ringkasan mode volume: probabilitas beli/jual, rentang nominal beli, persentase nominal jual</p></figcaption></figure>

<figure><img src="../../.gitbook/assets/en-solmkt-jup-mode-snipe.png" alt="Parameter default mode volume anti-MEV"><figcaption><p>Ringkasan mode volume anti-MEV. Langkah lengkap ada di tutorial volume anti-MEV</p></figcaption></figure>

### 5. Klik "Mulai", lihat log berjalan

Di "Log berjalan" (07), tombolnya "Mulai" dan "Berhenti". Jika token belum dipilih, "Harga saat ini" bisa tampil $ NaN. Ada juga "Kosongkan log" dan "Cari pool likuiditas" (artikel ini hanya menyebut nama tombol; "Cari pool likuiditas" tidak diklik). Di kanan tampil "Biaya: 0,001 SOL".

Setelah klik "Mulai", biarkan halaman ini terbuka; klik "Berhenti" untuk mengakhiri. Hasil berjalan muncul di log. Artikel ini tidak menyertakan tangkapan hasil eksekusi.

<figure><img src="../../.gitbook/assets/en-solmkt-run-log-pool-check.png" alt="Log berjalan: mulai, berhenti, biaya 0,001 SOL"><figcaption><p>Klik "Mulai". Biaya 0,001 SOL. Jika token belum dipilih, harga saat ini bisa tampil $ NaN</p></figcaption></figure>

## Hasil dan catatan

* Pintu "Kapitalisasi pasar", pintu Raydium, serta tutorial volume anti-MEV dan dump memakai halaman "Manajemen kapitalisasi pasar" yang sama.
* Setiap transaksi dompet dikenakan biaya layanan platform 0,001 SOL, harga anggota 0,0001 SOL; ditambah biaya jaringan, priority fee gas, biaya venue, dan slippage.
* Slippage beli jangan terlalu tinggi dan pembelian jangan terlalu cepat agar tidak diserang bot sandwich. Jika token punya beberapa base pool, pilih DEX yang sesuai.
* Selama berjalan, halaman ini harus tetap terbuka. Setelah tab ditutup, tidak ada server yang melanjutkan order.
* Setiap transaksi dikirim dari dompet yang Anda impor sebagai transaksi on-chain nyata dan meninggalkan catatan publik.
* Formulir dan bantuan halaman saat ini tidak memuat teks tentang Token2022, Ultra, GMGN, RPC, atau slippage pintar; artikel ini tidak memakai istilah dari tutorial lama tersebut.

## FAQ

### Q: Apakah wajib menghubungkan dompet? Cukup impor private key?

**A:** Menghubungkan dompet dipakai untuk memverifikasi status anggota dan menampilkan saldo; transaksi sebenarnya ditandatangani dompet yang diimpor. Dompet yang diimpor tetap perlu SOL untuk biaya jaringan dan priority fee, serta koin dasar saat membeli. Jangan kirim private key ke siapa pun.

### Q: Berapa biaya satu putaran?

**A:** Setiap transaksi dompet dikenakan biaya layanan platform 0,001 SOL, harga anggota 0,0001 SOL, ditambah biaya jaringan, priority fee, biaya venue, dan slippage. Ikuti "Biaya: 0,001 SOL" di halaman dan penjelasan "Biaya dan pengiriman".

### Q: Mengapa dropdown tidak memuat Raydium Auto?

**A:** Penjelasan halaman menyebut Raydium Auto memilih pool otomatis di AMM v4 / CPMM / CLMM, tetapi dropdown "Pilih DEX" tidak memuat item "Raydium Auto". Pilih sesuai label menu, misalnya Raydium AMM, Raydium CPMM, atau Raydium CLMM.

### Q: Apa yang terjadi jika halaman di-refresh atau ditutup?

**A:** Loop berjalan di halaman saat ini. Meninggalkan halaman akan menghentikannya. Parameter dan riwayat berjalan bisa tersimpan lokal, tetapi setelah tab ditutup tidak ada server yang melanjutkan order. Biarkan tab terbuka selama seluruh tugas.

### Q: Apakah transaksi ini publik on-chain?

**A:** Ya. Setiap transaksi adalah swap on-chain nyata yang menimbulkan biaya nyata dan meninggalkan catatan publik.

### Q: Bagaimana memakai volume anti-MEV, dump, Bonk, dan pintu Raydium?

**A:** Semuanya ada di halaman "Manajemen kapitalisasi pasar" yang sama. Lihat [Volume anti-MEV](pump.fun-market-cap-anti-pinch-brush-amount.md), [Dump cepat multi-thread](market-cap-multi-threaded-rapid-market-dumping.md), dan [Bot volume Raydium](raydium-volume-bot.md). Bonk adalah salah satu opsi di "Pilih DEX"; tidak ada halaman Bonk terpisah.

## Terhubung dengan GTokenTool <a href="#lian-jie-gtokentool" id="lian-jie-gtokentool"></a>

* **Komunitas Telegram**: [masuk grup resmi](https://t.me/gtokentool)
* **Twitter (X)**: [ikuti kabar terbaru](https://x.com/gtokentool)
* **Dokumentasi resmi**: [buka dokumentasi GitBook](https://docs.gtokentool.com/)
* **Kode open source**: [kunjungi repositori GitHub](https://github.com/Gtokentool/docs/blob/master/SUMMARY.md)
* **Tutorial video**: [berlangganan kanal YouTube](https://www.youtube.com/@GTokenTool)

> **Peringatan risiko dan penafian**
>
> GTokenTool berhak mengubah, memodifikasi, atau membatalkan pengumuman ini kapan saja dengan alasan apa pun tanpa pemberitahuan sebelumnya.
>
> Informasi di atas hanya untuk referensi. GTokenTool tidak merekomendasikan atau menjamin aset virtual, produk, atau promosi apa pun di platform ini. Harga aset virtual sangat fluktuatif, dan investasi serta perdagangan aset virtual mengandung risiko besar. **Berinvestasilah dengan hati-hati.**
