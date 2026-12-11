---
description: Mode "Dump" di halaman manajemen kapitalisasi pasar, serta multi-thread di pengaturan lanjutan.
---

# Dump cepat multi-thread

"Dump" adalah salah satu mode berjalan di halaman "Manajemen kapitalisasi pasar"; "multi-thread" adalah opsi di "Pengaturan lanjutan" mode tersebut. Keduanya bukan alat terpisah. Langkah memilih pasangan token, mengimpor dompet, dan melihat log ada di [Bot volume Jupiter](jup-volume-bot.md). Anda juga bisa masuk dari [pintu Raydium](raydium-volume-bot.md) lalu memilih "Dump".

## Persiapan

1. Satu komputer atau ponsel dengan dompet Solana terpasang ([Cara memasang dompet Phantom](../auxiliary-tutorial/phantom-wallet-installation.md)).
2. Pilih token tujuan, koin dasar, dan DEX sesuai tutorial utama, lalu impor dompet. Dump adalah operasi jual; dompet harus berisi token tujuan cukup dan SOL untuk biaya.
3. Biaya sama dengan mode lain: setiap transaksi dompet dikenakan biaya layanan platform 0,001 SOL, harga anggota 0,0001 SOL; ditambah biaya jaringan, priority fee gas, biaya venue, dan slippage.
4. Selama berjalan, halaman ini harus tetap terbuka.
5. "Jual semua" di "Daftar dompet" adalah tombol lain untuk menjual token tujuan di dompet terpilih. Artikel ini membahas mode "Dump"; "Jual semua" tidak dijalankan.

## Langkah operasi

### 1. Masuk manajemen kapitalisasi pasar, pilih token dan dompet

Buka [https://sol.gtokentool.com/zh-CN/market/jupMarket](https://sol.gtokentool.com/zh-CN/market/jupMarket), atau gunakan [pintu Raydium](https://sol.gtokentool.com/zh-CN/market/jupMarket?dex=0). Klik **Connect** di kanan atas dan pastikan jaringan **Solana Mainnet**. Tangkapan layar artikel ini adalah status kosong sebelum dompet terhubung.

Pilih token tujuan dan koin dasar di "Pasangan token", pilih base pool di "Pilih DEX", lalu klik "Impor dompet" di "Daftar dompet". Langkah lengkap ada di [Bot volume Jupiter](jup-volume-bot.md).

### 2. Pilih "Dump" dan atur nominal

Di "Mode" pilih "Dump". Nominal default "Tetap" 1000 tanpa akhiran SOL pada tangkapan layar; bisa juga "Semua", "Acak", atau "Persentase acak". Isi sesuai jumlah yang akan dijual; jangan menganggap 1000 sebagai nominal default yang cocok untuk semua token.

Di sini tidak ada kolom "harga target", juga tidak ada RaydiumV2, RaydiumV3, atau kontrol "jenis pool" terpisah.

Interval eksekusi (detik) default 0 sampai 1, slippage (%) default 10, GAS default "Default" dengan nilai 500.000. Pengaturan lanjutan default mati: multi-thread, volume banyak koin bersamaan, jumlah putaran. Penjelasan pengaturan lanjutan: "Semua fitur opsional dikumpulkan di sini, default tertutup; jangan sentuh jika tidak perlu."

<figure><img src="../../.gitbook/assets/en-solmkt-raydium-dump.png" alt="Parameter default mode dump, multi-thread mati"><figcaption><p>Pilih "Dump". Nominal tetap default 1000; multi-thread default mati</p></figcaption></figure>

### 3. Saat perlu mengirim banyak transaksi bersamaan, nyalakan "Multi-thread"

Setelah menyalakan "Multi-thread", pengaturan lanjutan menampilkan "1 item aktif". Muncul "Multi-thread (beberapa transaksi bersamaan)" default 4; serta "Interval eksekusi tugas (detik)" default 3 sampai 4. Penjelasan halaman: setelah multi-thread aktif, beberapa worker masing-masing mengambil dompet secara acak dan menjalankan dengan interval acak.

Jika tidak perlu mengirim banyak transaksi bersamaan, biarkan "Multi-thread" mati.

<figure><img src="../../.gitbook/assets/en-solmkt-raydium-multithread.png" alt="Mode dump dengan multi-thread aktif, default 4, interval 3–4 detik"><figcaption><p>Setelah "Multi-thread" dinyalakan, tampil 1 item aktif, default 4 transaksi bersamaan, interval 3–4 detik</p></figcaption></figure>

### 4. Klik "Mulai", biarkan halaman terbuka

Di "Log berjalan" klik "Mulai"; klik "Berhenti" untuk mengakhiri. Jika token belum dipilih, "Harga saat ini" bisa tampil $ NaN. Di kanan tampil "Biaya: 0,001 SOL". Selama berjalan biarkan halaman terbuka. Artikel ini tidak menyertakan tangkapan hasil eksekusi.

<figure><img src="../../.gitbook/assets/en-solmkt-raydium-logs.png" alt="Log berjalan: mulai, berhenti, biaya 0,001 SOL"><figcaption><p>Klik "Mulai". Biaya 0,001 SOL</p></figcaption></figure>

## Hasil dan catatan

* "Dump" dan "Multi-thread" ada di halaman "Manajemen kapitalisasi pasar" yang sama, bukan alat terpisah.
* Mode dump saat ini tidak memiliki kolom "harga target", juga tidak ada RaydiumV2, RaydiumV3, atau kontrol "jenis pool" terpisah.
* Setiap transaksi dompet dikenakan biaya layanan platform 0,001 SOL, harga anggota 0,0001 SOL; ditambah biaya jaringan, priority fee gas, biaya venue, dan slippage.
* Selama berjalan, halaman ini harus tetap terbuka. Setelah tab ditutup, tidak ada server yang melanjutkan order.
* Setiap transaksi adalah transaksi on-chain nyata. Periksa jumlah jual, slippage, dan saldo dompet sebelum mulai.

## FAQ

### Q: Nominal default 1000 pada dump satuannya apa?

**A:** Default saat ini "Tetap" 1000, tanpa akhiran SOL pada kotak input. Isi sendiri sesuai jumlah yang akan dijual; jangan menganggap 1000 sebagai nilai default yang cocok untuk semua token. Bisa juga memilih "Semua", "Acak", atau "Persentase acak".

### Q: Multi-thread default berapa?

**A:** Setelah "Multi-thread" dinyalakan, default "Multi-thread (beberapa transaksi bersamaan)" 4, "Interval eksekusi tugas (detik)" 3 sampai 4. Jika tidak perlu mengirim banyak transaksi bersamaan, biarkan mati.

### Q: Apakah "Jual semua" dan "Dump" sama?

**A:** Bukan. "Jual semua" adalah tombol di "Daftar dompet" untuk menjual token tujuan di dompet terpilih. "Dump" adalah salah satu cara berjalan di "Mode" yang bisa mengatur nominal, interval, dan multi-thread.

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
