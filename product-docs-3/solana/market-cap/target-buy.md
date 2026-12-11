---
description: Membeli token langsung ke alamat dompet yang ditentukan; token tidak singgah di dompet dana lebih dulu.
---

# Targeted buy

Targeted buy membeli token langsung ke alamat dompet yang Anda isi, satu per baris; token tidak singgah di dompet dana lebih dulu. Pembayaran bisa memakai SOL, USDC, atau USDT, dan venue trading dipilih sendiri. Setiap pembelian dikenakan biaya layanan 0,001 SOL yang ditulis di transaksi pembelian tersebut. Alamat dalam daftar mencoba sekali masing-masing lalu berhenti otomatis.

## Persiapan

1. Satu komputer atau ponsel dengan dompet Solana terpasang ([Cara memasang dompet Phantom](../auxiliary-tutorial/phantom-wallet-installation.md)).
2. Alamat token yang akan dibeli dan alamat dompet penerima token (satu per baris).
3. Satu dompet dana. Di halaman ini "Dompet dana" diimpor dengan "private key"; tidak ada tombol bernama "impor lokal". Jangan kirim private key ke siapa pun dan jangan menampilkannya di chat atau tangkapan layar. Artikel ini tidak menampilkan kolom private key yang sudah diisi.
4. Dompet dana harus berisi koin pembayaran cukup (default SOL saat halaman dibuka; bisa diganti USDC atau USDT), serta SOL cukup untuk biaya layanan 0,001 SOL, biaya jaringan, dan sewa pembuatan akun jika alamat penerima belum punya akun token.
5. Alamat lama `https://sol.gtokentool.com/zh-CN/airdropSection/buyToDesignatedAddress` dialihkan ke pintu masuk saat ini.

## Langkah operasi

### 1. Masuk halaman targeted buy dan pastikan jaringan

Buka halaman targeted buy: [https://sol.gtokentool.com/zh-CN/market/buyToDesignatedAddress](https://sol.gtokentool.com/zh-CN/market/buyToDesignatedAddress)

Klik **Connect** di kanan atas untuk menghubungkan dompet, pastikan jaringan **Solana Mainnet** dan bahasa Mandarin. Tangkapan layar artikel ini adalah status kosong sebelum dompet terhubung.

<figure><img src="../../.gitbook/assets/en-solal-tb-enter.png" alt="Halaman targeted buy, kanan atas Connect dan Solana Mainnet"><figcaption><p>Masuk halaman targeted buy, hubungkan dompet dan pastikan jaringan Solana Mainnet</p></figcaption></figure>

### 2. Isi "Token beli", pilih koin pembayaran dan DEX

Di "01 Token beli", isi alamat token di kolom "Token beli"; placeholder "Masukkan alamat token".

Koin pembayaran: SOL (koin native, default saat halaman dibuka), USDC (stablecoin), USDT (stablecoin).

"Pilih DEX" default Raydium CLMM saat halaman dibuka. Dropdown berisi 10 item, label berurutan: Raydium AMM, Raydium CPMM, Raydium CLMM, Bonk, Pump resmi, PumpFun Swap, BoopFun, Moonit, Meteora (Believe), Orca. Penjelasan halaman mungkin menulis Pump.fun, Boop.fun; langkah mengikuti label menu. Setelah memilih DEX, "Jalur transaksi saat ini" menampilkan jalur dari koin pembayaran ke "token tujuan" beserta lencana venue terkait.

Penjelasan halaman: slippage tetap 10% (1000 bps). Halaman ini tidak punya kotak input slippage yang bisa diubah.

<figure><img src="../../.gitbook/assets/en-solal-tb-pay-dex-top.png" alt="Koin pembayaran dan pilih DEX, bagian awal dropdown"><figcaption><p>Koin pembayaran default SOL; DEX default Raydium CLMM. Bagian awal dropdown: Raydium AMM, Raydium CPMM, Raydium CLMM, Bonk, Pump resmi</p></figcaption></figure>

<figure><img src="../../.gitbook/assets/en-solal-tb-pay-dex-bottom.png" alt="Bagian akhir dropdown pilih DEX"><figcaption><p>Bagian akhir dropdown juga memuat PumpFun Swap, BoopFun, Moonit, Meteora (Believe), Orca</p></figcaption></figure>

### 3. Impor dompet dana

Di "02 Dompet dana", nama kolomnya "Private key"; status kosong menampilkan lencana "belum diimpor", dengan placeholder "Masukkan private key format Base58". "Baca dompet" di kanan tidak aktif sebelum impor. Setelah berhasil, alamat dompet, saldo SOL, dan saldo TOKEN bisa dilihat.

Isi private key hanya di halaman resmi, jangan kirim ke siapa pun. Tangkapan layar artikel ini tetap dalam status belum diimpor dan tidak menampilkan private key yang diisi.

Semua biaya dibayar dompet dana: biaya layanan 0,001 SOL per pembelian, biaya jaringan, dan sewa jika alamat penerima belum punya akun token.

<figure><img src="../../.gitbook/assets/en-solal-tb-funding-wallet.png" alt="Dompet dana: private key, belum diimpor, baca dompet"><figcaption><p>Dompet dana diimpor dengan "private key". Sebelum impor tampil "belum diimpor" dan "Baca dompet" tidak aktif</p></figcaption></figure>

### 4. Isi alamat dompet yang akan menerima token

Di "03 Parameter beli", isi alamat penerima di "Alamat dompet yang akan menerima token"; placeholder "Satu alamat dompet per baris". Di bawah tampil "Satu alamat dompet per baris · jumlah alamat setelah duplikat dihapus"; status kosong 0.

<figure><img src="../../.gitbook/assets/en-solal-tb-receivers.png" alt="Alamat dompet penerima, status kosong"><figcaption><p>Isi satu alamat penerima per baris; jumlah setelah duplikat dihapus tampil di bawah</p></figcaption></figure>

### 5. Atur nominal pembelian

Secara default, "Nominal beli · acak" mati, dan kolom tunggal "Nominal beli" bernilai 0,00001 SOL (nilai tetap). Ubah nominal sesuai kebutuhan; jangan langsung memakai nilai default halaman kecuali memang ingin membeli sejumlah itu.

<figure><img src="../../.gitbook/assets/en-solal-tb-amount-default.png" alt="Nominal beli tetap default 0,00001 SOL"><figcaption><p>Default "Nominal beli · acak" mati, "Nominal beli" 0,00001 SOL</p></figcaption></figure>

Jika perlu nominal acak, nyalakan "Nominal beli · acak", lalu isi "Minimum" dan "Maksimum". Penjelasan halaman: nominal acak hanya diundi sekali, semua alamat pada putaran ini memakai angka yang sama; untuk jumlah presisi gunakan nominal tetap.

<figure><img src="../../.gitbook/assets/en-solal-tb-amount-random.png" alt="Minimum dan maksimum setelah nominal beli · acak dinyalakan"><figcaption><p>Setelah "Nominal beli · acak" dinyalakan, isi minimum dan maksimum</p></figcaption></figure>

### 6. Klik "Mulai", lihat log eksekusi

Di "04 Parameter eksekusi", saat idle tombolnya "Mulai", dengan "Biaya 0,001 SOL" di kanan. Kolom "Log eksekusi": #, waktu, alamat dompet, HASH. Status kosong: "Setiap eksekusi akan muncul di sini dengan dompet, waktu, dan hash transaksi."

Setelah klik "Mulai", alamat dibeli satu per satu sesuai urutan. Proses berhenti otomatis setelah alamat terakhir; penjelasan halaman menyebut bisa berhenti di tengah. Jika satu baris gagal, dicatat di log lalu lanjut ke alamat berikutnya. Biarkan halaman terbuka sampai tugas selesai. Artikel ini tidak menyertakan tangkapan hasil eksekusi.

<figure><img src="../../.gitbook/assets/en-solal-tb-execution.png" alt="Parameter eksekusi: mulai, biaya 0,001 SOL, log eksekusi kosong"><figcaption><p>Klik "Mulai". Biaya 0,001 SOL; log eksekusi menampilkan teks penjelasan saat kosong</p></figcaption></figure>

## Hasil dan catatan

* Token dibeli langsung ke alamat penerima yang Anda daftar, tidak ditransfer dulu ke dompet dana lalu dikirim keluar.
* Setiap pembelian dikenakan biaya layanan 0,001 SOL yang ditulis di transaksi pembelian; ditambah biaya jaringan Solana. Jika alamat penerima belum punya akun token, sewa pembuatan akun juga dibayar dompet dana.
* Slippage tetap 10% (1000 bps); halaman ini tidak bisa mengubah slippage.
* Jangan kirim private key dompet dana ke siapa pun dan jangan menampilkannya di tangkapan layar.
* Selama tugas berjalan, biarkan halaman terbuka. Setiap transaksi adalah transaksi on-chain nyata.

## FAQ

### Q: Bagaimana biaya targeted buy?

**A:** Setiap pembelian dikenakan biaya layanan 0,001 SOL yang ditulis di transaksi pembelian. Ditambah biaya jaringan Solana; jika alamat penerima belum punya akun token, sewa pembuatan akun dibayar dompet dana.

### Q: Koin apa yang bisa dipakai membayar? DEX apa yang didukung?

**A:** Koin pembayaran SOL, USDC, atau USDT; default SOL saat halaman dibuka. Label menu pilih DEX: Raydium AMM, Raydium CPMM, Raydium CLMM (default), Bonk, Pump resmi, PumpFun Swap, BoopFun, Moonit, Meteora (Believe), dan Orca. Slippage tetap 10%.

### Q: Apakah ada tombol "impor lokal" di halaman?

**A:** Tidak ada. Di area dompet dana terlihat "Private key", lencana "belum diimpor", placeholder "Masukkan private key format Base58", serta "Baca dompet" yang tidak aktif sebelum impor.

### Q: Setelah nominal acak dinyalakan, apakah nominal setiap alamat berbeda?

**A:** Tidak. Rentang hanya diundi sekali sebelum transaksi pertama; semua alamat pada putaran ini memakai angka tersebut. Untuk jumlah presisi gunakan nominal tetap.

### Q: Apa yang terjadi jika salah satu alamat gagal?

**A:** Baris tersebut ditandai gagal di log, lalu lanjut ke alamat berikutnya. Putaran berakhir setelah alamat terakhir atau saat Anda berhenti di tengah.

### Q: Apakah private key dompet dana diunggah?

**A:** Isi hanya di halaman resmi. Jangan kirim private key ke siapa pun. Artikel ini tidak menampilkan kolom private key yang diisi.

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
