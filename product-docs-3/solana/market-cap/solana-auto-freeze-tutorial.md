---
description: Memantau order beli token sesuai aturan kustom, lalu mengirim pengingat Telegram atau menjalankan freeze otomatis.
---

# Auto-freeze Solana

Auto-freeze memantau token Solana yang Anda pilih dan memproses akun pemegang yang memenuhi aturan; bisa juga mengirim pengingat Telegram lebih dulu untuk Anda konfirmasi. Satu dompet bisa memantau seluruh antrean token, atau dompet dan token dipasangkan sesuai urutan. Setelah dimulai, biarkan halaman ini tetap terbuka.

## Persiapan

1. Satu komputer atau ponsel dengan dompet Solana terpasang ([Cara memasang dompet Phantom](../auxiliary-tutorial/phantom-wallet-installation.md)).
2. Alamat token yang akan dipantau.
3. Dompet untuk mengeksekusi freeze; impor di "Dompet eksekusi freeze". Jangan kirim private key ke siapa pun dan jangan menampilkannya di chat atau tangkapan layar.
4. SOL dan token cukup di dompet pelacak, serta sedikit USDC. "Penjelasan" halaman menyebut: saat ini mendukung penambahan dan pelacakan pool likuiditas USDC Raydium CLMM.
5. Jika ingin menerima pengingat Telegram, siapkan ID grup sesuai [Mengatur siaran auto-freeze](set-up-auto-freeze-broadcasts-tutorial.md). "Notifikasi Telegram" di halaman ini default mati dan perlu dinyalakan manual.
6. Halaman menampilkan biaya 5%; biaya jaringan dan priority fee Solana dipungut terpisah.

## Langkah operasi

### 1. Masuk halaman auto-freeze dan hubungkan dompet

Buka halaman auto-freeze: [https://sol.gtokentool.com/zh-CN/market/autoFreeze](https://sol.gtokentool.com/zh-CN/market/autoFreeze)

Klik **Connect** di kanan atas untuk menghubungkan dompet, pastikan jaringan **Solana Mainnet**.

<figure><img src="../../.gitbook/assets/autofreeze-enter.png" alt="Halaman auto-freeze, kanan atas Connect dan Solana Mainnet"><figcaption><p>Masuk halaman auto-freeze, hubungkan dompet dan pastikan jaringan Solana Mainnet</p></figcaption></figure>

### 2. Pilih mode pemantauan

Di "Pengaturan pemantauan" pilih mode. Halaman default "Pemantauan satu ke banyak" dan menjelaskan: cukup pilih satu dompet untuk memantau semua token terpilih. "Pemantauan banyak ke banyak" berarti dompet dan token dipasangkan, dompet ke-1 untuk token ke-1, dan seterusnya. Pilih "satu ke banyak" jika semua token memakai satu dompet penanda tangan; pilih "banyak ke banyak" jika setiap token perlu dompet independen.

<figure><img src="../../.gitbook/assets/b2-autofreeze-monitor-settings.png" alt="Pengaturan pemantauan: satu ke banyak, auto-freeze, pasang pemantauan otomatis, pengaturan lanjutan"><figcaption><p>Default "satu ke banyak". Auto-freeze dan pasang pemantauan otomatis default mati</p></figcaption></figure>

### 3. Nyalakan "Auto-freeze" dan "Pasang pemantauan otomatis" sesuai kebutuhan

"Auto-freeze" default mati; penjelasannya: default freeze semi-otomatis lewat bot TG.

"Pasang pemantauan otomatis" default mati; penjelasannya: perlu dipakai bersama market making otomatis; jika dinyalakan, info token otomatis disinkronkan dan pemantauan dipasang tanpa menjalankan manual; disarankan kosongkan daftar token sebelum memakai. Jika tidak memakai market making otomatis pendamping, biarkan mati.

Auto-freeze dan pengingat Telegram adalah dua sakelar terpisah; bisa menyalakan salah satu atau keduanya.

### 4. Buka "Pengaturan lanjutan" sesuai kebutuhan (opsional)

"Pengaturan lanjutan" bertanda opsional dan default tertutup. Setelah dibuka, Anda bisa mengatur notifikasi, kondisi pemicu, dan whitelist.

**Notifikasi Telegram:** default mati di halaman ini. Setelah dinyalakan muncul "ID grup" dengan placeholder "Masukkan ID grup Telegram Anda". Cara mendapatkan ID grup dan mengundang bot siaran ada di [Mengatur siaran auto-freeze](set-up-auto-freeze-broadcasts-tutorial.md).

<figure><img src="../../.gitbook/assets/b3-autofreeze-telegram.png" alt="Notifikasi Telegram dan ID grup setelah dibuka"><figcaption><p>Notifikasi Telegram halaman ini default mati; setelah dinyalakan isi "ID grup"</p></figcaption></figure>

**Kondisi pemicu:** default semua terpicu. "Filter berdasarkan ukuran order beli" default mati. Setelah dinyalakan muncul "Jumlah beli SOL ≥" dan "Jumlah beli TOKEN ≥"; placeholder "Kosongkan jika kondisi ini tidak diatur". Tidak ada kolom USDC di sini.

<figure><img src="../../.gitbook/assets/b4-autofreeze-trigger-fields.png" alt="Filter berdasarkan ukuran order beli: jumlah beli SOL dan TOKEN"><figcaption><p>Setelah "Filter berdasarkan ukuran order beli" dinyalakan, atur kondisi jumlah beli SOL atau TOKEN</p></figcaption></figure>

**Whitelist freeze:** alamat di whitelist tidak akan dibekukan. Setelah dibuka, isi dengan "satu alamat dompet per baris".

<figure><img src="../../.gitbook/assets/b5-autofreeze-whitelist-empty.png" alt="Whitelist freeze, placeholder satu alamat dompet per baris"><figcaption><p>Whitelist freeze: satu alamat dompet per baris</p></figcaption></figure>

**Pilih DEX / rute pool likuiditas:** default PumpFun Swap; opsi dropdown saat ini Raydium CLMM dan PumpFun Swap. Sementara itu "Penjelasan" halaman menulis: "Saat ini mendukung penambahan dan pelacakan pool likuiditas USDC Raydium CLMM; pastikan dompet pelacak memiliki SOL dan token cukup, serta sedikit USDC." Dan "Untuk menambah token, matikan pelacakan lebih dulu. Jika gagal dimatikan, refresh halaman." Dropdown memuat PumpFun Swap, tetapi penjelasan saat ini hanya menyebut Raydium CLMM. Ikuti pool yang benar-benar akan dipantau, pilih DEX yang sesuai di halaman, dan perhatikan petunjuk di "Penjelasan".

<figure><img src="../../.gitbook/assets/b6-autofreeze-dex-dropdown.png" alt="Dropdown pilih DEX: Raydium CLMM dan PumpFun Swap"><figcaption><p>Pilih DEX saat ini Raydium CLMM dan PumpFun Swap; default PumpFun Swap</p></figcaption></figure>

### 5. Tambahkan token ke antrean token

"Antrean token" menyediakan "Tambah token", "Hapus yang dipilih", "Jalankan yang dipilih", "Hentikan yang dipilih". Kolom tabel: alamat token, order beli tertangkap, status. Jika antrean kosong: belum ada token di antrean, tambahkan atau impor massal dulu; masukkan alamat token satu per baris.

Setelah klik "Tambah token" atau "+ Tambah token", jendela "Tambah pemantauan token" sama dengan halaman copy-sell: masukkan alamat token satu per baris, di bawah tampil jumlah setelah duplikat dihapus, bisa "Kosongkan" atau "OK".

<figure><img src="../../.gitbook/assets/a3-add-token-modal.png" alt="Jendela tambah pemantauan token"><figcaption><p>Tambahkan token ke antrean token, satu alamat per baris</p></figcaption></figure>

Untuk menambah token, matikan pelacakan lebih dulu. Jika gagal dimatikan, refresh halaman.

### 6. Impor dompet eksekusi freeze

Di "Dompet eksekusi freeze" klik "Impor dompet". Bisa juga memakai "Muat ulang dompet", "Hapus semua", serta "Transfer" dan "Kumpulkan". Kolom tabel: #, alamat, saldo SOL, koin dasar, operasi. Status kosong: belum ada dompet diimpor, klik "Impor dompet" untuk menambah. Penjelasan halaman: "Impor sesuai kebutuhan; dompet duplikat boleh diimpor."

Dalam mode satu ke banyak, semua token terpilih memakai satu dompet penanda tangan. Dalam mode banyak ke banyak, dompet ke-1 untuk token ke-1; jumlah dompet tercentang tidak boleh melebihi jumlah token terpilih; setelah token dibatalkan, dompet di atas batas otomatis tidak tercentang.

<figure><img src="../../.gitbook/assets/b8-autofreeze-wallets-empty.png" alt="Status kosong dompet eksekusi freeze"><figcaption><p>Impor dompet eksekusi freeze. Daftar kosong jika belum diimpor</p></figcaption></figure>

### 7. Klik "Jalankan yang dipilih", biarkan halaman terbuka

Centang token yang akan dipantau dan dompet terkait lebih dulu, periksa aturan pemantauan, lalu klik "Jalankan yang dipilih". Untuk berhenti, klik "Hentikan yang dipilih". Selama berjalan, biarkan halaman terbuka.

Log eksekusi saat tidak ada event menampilkan petunjuk bahwa order beli yang tertangkap dan hasilnya bisa dilihat setelah dimulai. Klik "Kosongkan log" untuk menghapus catatan. Di bawah log tertulis "Biaya: 5%".

<figure><img src="../../.gitbook/assets/b9-autofreeze-run-and-logs.png" alt="Antrean token dan log eksekusi, biaya 5%"><figcaption><p>Klik "Jalankan yang dipilih" di antrean token, lihat hasil di log eksekusi. Di bawah tampil biaya 5%</p></figcaption></figure>

Jika notifikasi Telegram sudah dinyalakan, grup juga menerima pengingat. Gambar berikut hanya untuk membandingkan format pesan, bukan hasil operasi ini.

<figure><img src="../../.gitbook/assets/Snipaste_2025-09-05_14-16-45.png" alt="Contoh pengingat auto-freeze Telegram"><figcaption><p>Contoh format pengingat Telegram (bukan hasil operasi ini)</p></figcaption></figure>

## Hasil dan catatan

* Selama berjalan, halaman ini harus tetap terbuka; jika tidak, pemantauan bisa terhenti.
* Auto-freeze dan pengingat Telegram saling independen; nyalakan salah satu atau keduanya sesuai kebutuhan.
* Halaman menampilkan biaya 5%; biaya jaringan dan priority fee Solana dipungut terpisah.
* "Pilih DEX" saat ini memuat PumpFun Swap dan Raydium CLMM, tetapi "Penjelasan" saat ini hanya menyebut pool likuiditas USDC Raydium CLMM. Baca keduanya, pilih sesuai pool yang akan dipantau, dan jangan abaikan petunjuk persiapan dana di "Penjelasan".
* Untuk menambah token, matikan pelacakan lebih dulu; jika gagal, refresh halaman.

## FAQ

### Q: Bagaimana biaya auto-freeze?

**A:** Halaman menampilkan biaya layanan 5%. Biaya jaringan dan priority fee Solana dipungut terpisah.

### Q: Pool apa yang didukung auto-freeze?

**A:** Opsi dropdown "Pilih DEX / rute pool likuiditas" saat ini Raydium CLMM dan PumpFun Swap, default PumpFun Swap. "Penjelasan" halaman juga menulis: saat ini mendukung penambahan dan pelacakan pool likuiditas USDC Raydium CLMM. Periksa keduanya.

### Q: Bagaimana mengatur pengingat Telegram?

**A:** Lihat [Mengatur siaran auto-freeze](set-up-auto-freeze-broadcasts-tutorial.md). Di halaman ini buka "Pengaturan lanjutan", nyalakan "Notifikasi Telegram", dan isi ID grup. Auto-freeze dan pengingat Telegram adalah dua sakelar terpisah.

### Q: Apa bedanya satu ke banyak dan banyak ke banyak?

**A:** Dalam mode satu ke banyak, satu dompet penanda tangan memantau semua token terpilih; dalam mode banyak ke banyak, dompet ke-1 untuk token ke-1, dan jumlah dompet tercentang tidak boleh melebihi jumlah token terpilih.

### Q: Apakah mode banyak ke banyak boleh mencentang dompet lebih banyak dari token?

**A:** Tidak. Centang dompet mengikuti jumlah token terpilih; setelah token dibatalkan, dompet di atas batas otomatis tidak tercentang.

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
