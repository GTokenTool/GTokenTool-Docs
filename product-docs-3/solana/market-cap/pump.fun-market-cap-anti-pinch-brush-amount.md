---
description: Penjelasan mode "Volume anti-MEV" di halaman manajemen kapitalisasi pasar, termasuk token sebagai biaya dan flash loan.
---

# Volume anti-MEV

"Volume anti-MEV" adalah salah satu mode berjalan di halaman "Manajemen kapitalisasi pasar", bukan URL terpisah. Langkah memilih pasangan token, mengimpor dompet, mengatur interval eksekusi, dan melihat log sama dengan [Bot volume Jupiter](jup-volume-bot.md). Artikel ini hanya melengkapi kolom tambahan pada mode ini.

Anda bisa masuk dari pintu Jupiter [https://sol.gtokentool.com/zh-CN/market/jupMarket](https://sol.gtokentool.com/zh-CN/market/jupMarket) atau [pintu Raydium](raydium-volume-bot.md), lalu pilih "Volume anti-MEV" di "Mode".

## Demo video

{% embed url="https://youtu.be/uO_NzeIGos8" %}

## Persiapan

1. Satu komputer atau ponsel dengan dompet Solana terpasang ([Cara memasang dompet Phantom](../auxiliary-tutorial/phantom-wallet-installation.md)).
2. Pilih token tujuan, koin dasar, dan DEX sesuai [Bot volume Jupiter](jup-volume-bot.md), lalu impor dompet.
3. Dompet yang diimpor harus menyiapkan SOL untuk biaya layanan platform, biaya jaringan, dan priority fee gas; saat membeli juga perlu koin dasar cukup.
4. Biaya sama dengan mode lain: setiap transaksi dompet dikenakan biaya layanan platform 0,001 SOL, harga anggota 0,0001 SOL; ditambah biaya jaringan, priority fee gas, biaya venue, dan slippage.
5. Selama berjalan, halaman ini harus tetap terbuka.

## Langkah operasi

### 1. Masuk manajemen kapitalisasi pasar, pilih token, DEX, dan dompet

Buka [https://sol.gtokentool.com/zh-CN/market/jupMarket](https://sol.gtokentool.com/zh-CN/market/jupMarket) (DEX default PumpFun AMM), atau gunakan [pintu Raydium](raydium-volume-bot.md). Klik **Connect** di kanan atas dan pastikan jaringan **Solana Mainnet**. Tangkapan layar artikel ini adalah status kosong sebelum dompet terhubung.

Pilih token tujuan dan koin dasar di "Pasangan token", pilih base pool di "Pilih DEX", lalu klik "Impor dompet" di "Daftar dompet". Tangkapan layar dan penjelasan lengkap langkah ini ada di tutorial utama.

### 2. Pilih "Volume anti-MEV" dan periksa kolom

Di "Mode" pilih "Volume anti-MEV". Opsi nominal sama dengan "Pump", default "Tetap" 0,01 SOL; bisa juga "Semua", "Acak", "Persentase acak". Interval eksekusi (detik) default 0 sampai 1, slippage (%) default 10, GAS default "Default" dengan nilai 500.000.

Halaman menyarankan menurunkan GAS saat "Volume anti-MEV"; jika sudah terkena sandwich, naikkan GAS ke 2–3 juta. Sesuaikan dengan kondisi aktual, jangan hanya memakai nilai default.

Pengaturan lanjutan default mati: multi-thread, volume banyak koin bersamaan, token sebagai biaya, flash loan, jumlah putaran. "Token sebagai biaya" dan "Flash loan" adalah opsi tambahan volume anti-MEV dibanding pump. Penjelasan pengaturan lanjutan: "Semua fitur opsional dikumpulkan di sini, default tertutup; jangan sentuh jika tidak perlu."

<figure><img src="../../.gitbook/assets/en-solmkt-jup-mode-snipe.png" alt="Mode volume anti-MEV: nominal, parameter eksekusi, serta token sebagai biaya dan flash loan"><figcaption><p>Pilih "Volume anti-MEV". Di pengaturan lanjutan terlihat "Token sebagai biaya" dan "Flash loan", default mati</p></figcaption></figure>

### 3. Klik "Mulai", biarkan halaman terbuka

Di "Log berjalan" klik "Mulai"; klik "Berhenti" untuk mengakhiri. Jika token belum dipilih, "Harga saat ini" bisa tampil $ NaN. Di kanan tampil "Biaya: 0,001 SOL". Selama berjalan biarkan halaman terbuka. Artikel ini tidak menyertakan tangkapan hasil eksekusi.

<figure><img src="../../.gitbook/assets/en-solmkt-run-log-pool-check.png" alt="Log berjalan: mulai, berhenti, biaya 0,001 SOL"><figcaption><p>Klik "Mulai". Biaya 0,001 SOL</p></figcaption></figure>

## Hasil dan catatan

* "Volume anti-MEV" adalah mode di halaman yang sama, bukan alat atau URL terpisah.
* Slippage beli jangan terlalu tinggi dan pembelian jangan terlalu cepat. Meskipun memakai "Token sebagai biaya" atau "Flash loan", risiko sebenarnya tetap bergantung pada slippage dan nominal per transaksi.
* Setiap transaksi dompet dikenakan biaya layanan platform 0,001 SOL, harga anggota 0,0001 SOL; ditambah biaya jaringan, priority fee gas, biaya venue, dan slippage.
* Selama berjalan, halaman ini harus tetap terbuka. Setiap transaksi adalah transaksi on-chain nyata.
* Formulir dan bantuan halaman saat ini tidak memuat teks tentang Token2022, Ultra, GMGN, RPC, atau slippage pintar. Artikel ini juga tidak memakai kalimat penutup seperti "terutama memperdagangkan PUMP internal" yang tidak ada di halaman saat ini.

## FAQ

### Q: Apa bedanya "Volume anti-MEV" dan "Volume trading"?

**A:** "Volume trading" melakukan order berdasarkan probabilitas beli dan jual, memakai rentang nominal beli, persentase nominal jual, dan "ambang minimum token jual ()". "Volume anti-MEV" memakai opsi nominal yang sama dengan "Pump" dan menambahkan "Token sebagai biaya" serta "Flash loan". Keduanya ada di halaman "Manajemen kapitalisasi pasar" yang sama.

### Q: Apakah volume anti-MEV hanya bisa dari pintu Jupiter?

**A:** Tidak. Pintu Raydium juga bisa memilih "Volume anti-MEV". Penjelasan halaman pernah menyebut volume anti-MEV hanya muncul di pintu agregator, tetapi saat ini kedua pintu menampilkan mode ini.

### Q: Berapa biayanya? Apa yang terjadi jika halaman ditutup?

**A:** Setiap transaksi dompet dikenakan biaya layanan platform 0,001 SOL, harga anggota 0,0001 SOL, ditambah biaya jaringan, priority fee, biaya venue, dan slippage. Setelah meninggalkan halaman, tugas berhenti; tidak ada server yang melanjutkan order.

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
