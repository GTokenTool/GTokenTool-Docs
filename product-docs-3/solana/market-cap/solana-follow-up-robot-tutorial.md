---
description: Memantau order beli token tertentu dan otomatis menjual sesuai aturan yang ditetapkan.
---

# Bot copy-sell Solana

Bot copy-sell memantau order beli token Solana yang Anda pilih dan menjalankan penjualan sesuai aturan jual. Satu dompet bisa memantau semua token terpilih, atau dompet dan token dipasangkan satu per satu sesuai urutan. Setelah dimulai, biarkan halaman ini tetap terbuka.

## Persiapan

1. Satu komputer atau ponsel dengan dompet Solana terpasang ([Cara memasang dompet Phantom](../auxiliary-tutorial/phantom-wallet-installation.md)).
2. Alamat token yang akan dipantau. Di "Aturan jual" halaman ini, rute pool likuiditas adalah RAYDIUM CLMM (didukung saat ini) dan koin dasar USDC.
3. Dompet untuk mengeksekusi penjualan. Impor di "Dompet eksekusi". Halaman menyatakan "sesi lokal · private key tidak dikustodikan". Jangan kirim private key ke siapa pun dan jangan menampilkannya di chat atau tangkapan layar.
4. SOL cukup di dompet eksekusi (untuk biaya jaringan dan priority fee), token yang akan dijual, dan sedikit USDC.
5. Jika ingin mengirim hasil penjualan ke Telegram, siapkan ID grup lebih dulu sesuai [Mengatur siaran copy-sell](set-up-follow-up-selling-broadcasts-tutorial.md).
6. Halaman menampilkan biaya penjualan 5%.

## Langkah operasi

### 1. Masuk halaman bot copy-sell dan hubungkan dompet

Buka halaman bot copy-sell: [https://sol.gtokentool.com/zh-CN/market/followUpSell](https://sol.gtokentool.com/zh-CN/market/followUpSell)

Klik **Connect** di kanan atas untuk menghubungkan dompet, dan pastikan jaringan **Solana Mainnet**.

<figure><img src="../../.gitbook/assets/followupsell-enter.png" alt="Halaman bot copy-sell, kanan atas Connect dan Solana Mainnet"><figcaption><p>Masuk halaman bot copy-sell, hubungkan dompet dan pastikan jaringan Solana Mainnet</p></figcaption></figure>

### 2. Pilih mode pemantauan dan tambahkan token

Di "Token pantau" pilih mode. Halaman default memilih "Pemantauan banyak ke banyak": dompet dan token dipasangkan, dompet ke-1 untuk token ke-1, dan seterusnya. "Pemantauan satu ke banyak" berarti cukup memilih satu dompet untuk memantau semua token terpilih.

Jika belum ada token, daftar menampilkan "Belum ada token. Tambahkan alamat token untuk membuat tugas pemantauan pertama."

<figure><img src="../../.gitbook/assets/a2-followupsell-token-list-empty.png" alt="Token pantau: satu ke banyak dan banyak ke banyak, daftar kosong"><figcaption><p>Pilih "Satu ke banyak" atau "Banyak ke banyak", lalu tambahkan token</p></figcaption></figure>

Klik "+ Tambah token", lalu di jendela "Tambah pemantauan token" isi sesuai "Masukkan alamat token, satu per baris". Di bawah jendela tampil jumlah alamat setelah duplikat dihapus. Klik "Kosongkan" untuk mengisi ulang, atau "OK" untuk menambah.

<figure><img src="../../.gitbook/assets/a3-add-token-modal.png" alt="Jendela tambah pemantauan token"><figcaption><p>Masukkan alamat token satu per baris, konfirmasi untuk menambah</p></figcaption></figure>

### 3. Atur aturan jual

Di "Aturan jual", rute pool likuiditas saat ini RAYDIUM CLMM dengan tanda "didukung saat ini"; koin dasar USDC.

"Filter berdasarkan ukuran order beli" dan "Jual semua lalu copy-sell" bisa dinyalakan sesuai kebutuhan. Setelah menyalakan "Filter berdasarkan ukuran order beli", isi "Nilai USDC minimal" dan "Jumlah token minimal"; kosong berarti tanpa batas. Setelah menyalakan "Jual semua lalu copy-sell", isi "Ambang USDC": saat ambang tercapai, seluruh posisi dijual sekali, lalu lanjut mengikuti order beli berikutnya. Jika filter tidak dinyalakan, setiap order beli yang tertangkap akan dipantau.

<figure><img src="../../.gitbook/assets/a4-followupsell-sell-rules.png" alt="Aturan jual: RAYDIUM CLMM, koin dasar USDC"><figcaption><p>Aturan jual: rute pool likuiditas RAYDIUM CLMM, koin dasar USDC</p></figcaption></figure>

### 4. Atur notifikasi Telegram (opsional)

"Notifikasi dan infrastruktur" bersifat opsional; tanpa diisi pemantauan tetap berjalan. Halaman copy-sell default menyalakan "Notifikasi Telegram". Isi ID grup Telegram Anda di "ID grup"; placeholder-nya "Masukkan ID grup Telegram Anda". Cara mendapatkan ID grup dan mengundang bot siaran ada di [Mengatur siaran copy-sell](set-up-follow-up-selling-broadcasts-tutorial.md).

<figure><img src="../../.gitbook/assets/a5-followupsell-telegram.png" alt="Notifikasi Telegram dan ID grup"><figcaption><p>Halaman copy-sell default menyalakan notifikasi Telegram; isi ID grup di "ID grup"</p></figcaption></figure>

### 5. Impor dompet eksekusi

Di "Dompet eksekusi" klik "Impor dompet". Anda juga bisa memakai "Muat ulang dompet", "Hapus semua", serta "Transfer" dan "Kumpulkan". Kolom tabel: #, alamat, saldo SOL, saldo USDC, operasi. Status kosong menampilkan: belum ada dompet diimpor, klik "Impor dompet" untuk menambah. Halaman menyatakan: "Impor sesuai kebutuhan; dompet duplikat boleh diimpor."

Disarankan klik "Muat ulang dompet" sebelum setiap penggunaan untuk melihat saldo terbaru. Jangan menempel private key di tutorial atau chat.

Dalam mode satu ke banyak, satu dompet memantau semua token terpilih. Dalam mode banyak ke banyak, dompet ke-1 untuk token ke-1; FAQ halaman mensyaratkan jumlah dompet tercentang harus sama dengan jumlah token terpilih, dan panduan menyebut jumlah centang tidak boleh melebihi jumlah token terpilih.

<figure><img src="../../.gitbook/assets/a6-followupsell-wallets-empty.png" alt="Status kosong dompet eksekusi"><figcaption><p>Impor dompet eksekusi. Daftar kosong jika belum diimpor</p></figcaption></figure>

### 6. Periksa pemeriksaan sebelum mulai, klik "Mulai token yang belum dipantau"

Di "Mulai pemantauan" lihat "Pemeriksaan sebelum mulai". Jika belum siap, akan muncul: token "pilih minimal satu", dompet "silakan impor dompet", sisi aturan jual "setiap order beli yang tertangkap". Setelah pemeriksaan lolos, klik "Mulai token yang belum dipantau". Untuk berhenti, klik "Hentikan yang dipilih".

Jika token dan dompet belum siap, "Mulai token yang belum dipantau" tidak aktif.

<figure><img src="../../.gitbook/assets/a7-followupsell-start-buttons.png" alt="Pemeriksaan sebelum mulai, mulai token, hentikan yang dipilih"><figcaption><p>Setelah pemeriksaan sebelum mulai lolos, klik "Mulai token yang belum dipantau"</p></figcaption></figure>

### 7. Biarkan halaman terbuka, lihat log eksekusi

Setelah dimulai, biarkan halaman ini terbuka. Log eksekusi saat tidak ada event menampilkan: "Belum ada event. Setelah pemantauan dimulai, order beli yang tertangkap, hasil penjualan, dan tautan transaksi akan tampil di sini." Klik "Kosongkan log" untuk menghapus catatan. Di bawah log tertulis "Biaya penjualan · 5%" dan "Sesi lokal · private key tidak dikustodikan".

<figure><img src="../../.gitbook/assets/a8-followupsell-logs-empty.png" alt="Log eksekusi kosong, bawah menampilkan biaya penjualan 5%"><figcaption><p>Log eksekusi. Di bawah tampil biaya penjualan 5% serta sesi lokal, private key tidak dikustodikan</p></figcaption></figure>

Jika siaran Telegram sudah diatur, grup juga akan menerima pesan terkait penjualan. Gambar berikut hanya untuk membandingkan format pesan, bukan hasil operasi ini.

<figure><img src="../../.gitbook/assets/photo_2025-07-18_11-28-52.jpg" alt="Contoh pesan penjualan Telegram"><figcaption><p>Contoh format siaran Telegram (bukan hasil operasi ini)</p></figcaption></figure>

## Hasil dan catatan

* Setiap penjualan adalah transaksi on-chain nyata. Sebelum mulai, periksa mode pemantauan, aturan jual, ambang, dan pasangan dompet.
* Selama berjalan, halaman ini harus tetap terbuka; jika tidak, pemantauan bisa terhenti.
* Biaya penjualan 5%.
* Cara pasangan dompet pada satu ke banyak dan banyak ke banyak berbeda; pastikan mode saat ini sebelum mengimpor atau mencentang dompet.

## FAQ

### Q: Bagaimana biaya bot copy-sell?

**A:** Halaman menampilkan biaya layanan 5% (biaya penjualan 5%).

### Q: Dompet mana yang dipakai bot copy-sell?

**A:** Dalam mode satu ke banyak, satu dompet memantau semua token terpilih; dalam mode banyak ke banyak, dompet ke-1 untuk token ke-1, dan jumlah dompet tercentang harus sama dengan jumlah token terpilih.

### Q: Apakah bot otomatis menjual?

**A:** Ya. Saat aturan jual saat ini terpicu, bot otomatis menjual. Setiap penjualan adalah transaksi on-chain nyata, jadi periksa kondisi pemicu, ambang, dan pasangan dompet sebelum mulai.

### Q: Pool apa yang didukung saat ini?

**A:** Di "Aturan jual" saat ini, rute pool likuiditas RAYDIUM CLMM (didukung saat ini), koin dasar USDC.

### Q: Bagaimana mengatur siaran Telegram?

**A:** Lihat [Mengatur siaran copy-sell](set-up-follow-up-selling-broadcasts-tutorial.md). Nyalakan "Notifikasi Telegram" di halaman ini dan isi ID grup.

### Q: Apakah platform menyimpan private key saya?

**A:** Halaman menyatakan "sesi lokal · private key tidak dikustodikan". Lakukan hanya di "Impor dompet" pada halaman resmi, dan jangan kirim private key ke siapa pun.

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
