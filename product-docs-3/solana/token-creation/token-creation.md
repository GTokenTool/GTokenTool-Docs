---
description: Tanpa menulis kode, menerbitkan token SPL di Solana sekali klik, mendukung pembuatan alamat kontrak vanity.
---

# Solana: terbitkan token sekali klik (bisa vanity)

Alat penerbitan sekali klik GTokenTool mengubah proses pembuatan token SPL menjadi formulir visual: isi nama, simbol, desimal, supply, dan unggah logo; setelah dikonfirmasi, token terbit di Solana tanpa menulis kode. Alat ini juga mendukung pembuatan alamat kontrak "vanity", serta pilihan melepas otoritas update, freeze, dan mint saat pembuatan.

Artikel ini membahas token SPL standar. Jika memerlukan token dengan pajak transfer, lihat [Solana: membuat token SPL Token-2022 berbiaya](token-2022-creation.md).

## Tutorial video

{% embed url="https://youtu.be/lWb8YsgsTTA?si=t8B6hd5b8YZ32Qix" %}

## Persiapan

1. Dompet Solana ([Cara memasang dompet Phantom](https://docs.gtokentool.com/solana/auxiliary-tutorial/phantom-wallet-installation)).
2. Biaya layanan platform 0,05 SOL. Ditambah sewa akun, biaya jaringan, dan lain-lain, dompet sebenarnya perlu menyiapkan lebih dari 0,05 SOL — bisa sekitar 0,07 SOL atau lebih; jumlah pastinya mengikuti tampilan halaman sebelum dikirim.
3. Siapkan VPN/akselerator agar jaringan lancar.
4. Logo token dan info terkait (nama, simbol, supply, deskripsi, tautan sosial, dll.).
5. Saat menerbitkan dari ponsel, gunakan Phantom atau OKX Web3 Wallet, jangan TokenPocket: TP Wallet tidak bisa mengunggah logo.

## Langkah operasi

### 1. Hubungkan dompet Phantom

Buka halaman penerbitan: [https://sol.gtokentool.com/zh-CN/Token/createToken](https://sol.gtokentool.com/zh-CN/Token/createToken)

Klik "Hubungkan dompet", konfirmasi di dompet, dan pilih node jaringan **Main** (mainnet). Setelah berhasil, alamat dompet tampil di kanan atas. Gambar di bawah memakai testnet untuk demo; untuk penerbitan nyata pilih Main.

<figure><img src="../../.gitbook/assets/en-soltokb-create-connect.png" alt=""><figcaption><p>Hubungkan dompet</p></figcaption></figure>

### 2. Pilih mode token, isi info token, dan unggah logo

Pilih mode penerbitan di "Mode token" (artikel ini membuat token SPL standar, pilih "Token standar"), lalu isi info token sesuai penjelasan:

<figure><img src="../../.gitbook/assets/en-soltokb-spl-details.png" alt=""><figcaption><p>Isi info token</p></figcaption></figure>

**Nama lengkap token**: nama token (misalnya GTokenTool), mendukung huruf Latin, Mandarin, atau campuran, maksimal 32 karakter.

**Simbol token**: singkatan token (misalnya GTT), mendukung huruf Latin, Mandarin, atau campuran, maksimal 10 karakter.

**Desimal token**: menentukan unit terkecil pembagian token. Desimal maksimum token SPL adalah 9; pengaturan umum 6 (token utilitas) dan 9 (aplikasi presisi tinggi); desimal 0 biasanya untuk NFT. Lihat tabel referensi:

<figure><img src="https://docs.slerf.tools/~gitbook/image?url=https%3A%2F%2F4224157678-files.gitbook.io%2F%7E%2Ffiles%2Fv0%2Fb%2Fgitbook-x-prod.appspot.com%2Fo%2Fspaces%252F4xjUClsdH3VznI0Aws3J%252Fuploads%252F60ZDrvO0VnA1jOtAwlvi%252Fimage.png%3Falt%3Dmedia%26token%3D6ea135ca-037f-4519-8741-7e33c7a8f773&#x26;width=768&#x26;dpr=4&#x26;quality=100&#x26;sign=f0232ea0&#x26;sv=2" alt=""><figcaption><p>Referensi parameter desimal</p></figcaption></figure>

**Total supply**: total penerbitan token; batas atas bergantung desimal: desimal 9 maksimal 10 miliar, desimal 8 maksimal 100 miliar, dan seterusnya.

**Deskripsi (opsional)**: deskripsi token.

**Logo**: avatar token yang tampil di dompet dan tempat lain; ukuran gambar maksimal 2M.

### 3. Tambahkan kontak (opsional)

Jika ingin menampilkan tautan sosial proyek, nyalakan sakelar "`Tambah kontak`" dan isi yang diperlukan; yang tidak perlu boleh dikosongkan.

<figure><img src="../../.gitbook/assets/en-soltokb-spl-social.png" alt=""><figcaption><p>Tambah kontak</p></figcaption></figure>

**Situs**: tautan situs proyek.

**Telegram**: tautan Telegram.

**Twitter**: tautan Twitter (X).

**Discord**: tautan Discord.

### 4. Pengaturan lanjutan (opsional)

**Kontrak vanity**: jika ingin menyesuaikan gaya alamat kontrak token, gunakan fitur kontrak vanity untuk menghasilkan alamat, lalu pakai alamat itu untuk membuat token.

<figure><img src="../../.gitbook/assets/en-soltokb-vanity-panel.png" alt=""><figcaption><p>Pembuatan kontrak vanity</p></figcaption></figure>

**Pengaturan otoritas**: tentukan apakah saat pembuatan melepas otoritas update, freeze, dan mint, serta apakah token dicetak ke alamat lain.

* **Lepas otoritas update**: setelah dilepas, metadata token (nama, simbol, logo, dll.) tidak bisa diubah lagi.
* **Lepas otoritas freeze**: setelah dilepas, token di dompet pemegang tidak bisa dibekukan.
* **Lepas otoritas mint**: setelah dilepas, token baru tidak bisa dicetak dan total supply tetap. Melepas otoritas mint umumnya membuat investor lebih tenang.
* **Cetak ke alamat tertentu**: token dicetak ke alamat yang Anda isi, bukan ke dompet penerbit.

<figure><img src="../../.gitbook/assets/en-soltokb-spl-advanced.png" alt=""><figcaption><p>Pengaturan lanjutan</p></figcaption></figure>

{% hint style="warning" %}
Pelepasan otoritas tidak bisa dibatalkan. Jika nanti ingin menambah likuiditas di Raydium, otoritas freeze dan mint harus dilepas; otoritas update bisa diputuskan sendiri — setelah dilepas metadata tidak bisa diubah.
{% endhint %}

### 5. Klik "Confirm", buat token

Setelah memeriksa semua info, klik tombol "`Confirm`". Dompet menampilkan konfirmasi transaksi; klik "`Confirm`" di dompet dan bayar biaya untuk menyelesaikan pembuatan.

<figure><img src="../../.gitbook/assets/en-soltokb-spl-deploy.png" alt=""><figcaption><p>Konfirmasi dompet</p></figcaption></figure>

### 6. Lihat info token

Setelah berhasil, halaman menampilkan popup berisi alamat token; salin dan simpan. Anda juga bisa mencari alamat tersebut di block explorer Solana [https://solscan.io](https://solscan.io) untuk melihat info token.

<figure><img src="../../.gitbook/assets/Snipaste_2025-08-25_11-08-47.png" alt=""><figcaption><p>Info token di block explorer</p></figcaption></figure>

## Hasil dan catatan

* Pembuatan selesai jika halaman menampilkan alamat token dan token bisa dicari di Solscan. Setelah itu Anda bisa membuat pool likuiditas agar token bisa diperdagangkan.
* Dompet sementara menampilkan "token tidak dikenal" atau tanpa logo adalah hal umum, biasanya karena keterlambatan pembaruan info dompet; lihat FAQ di bawah.
* Otoritas update, freeze, dan mint yang sudah dilepas tidak bisa dipulihkan. Jika masih perlu mint tambahan, pertahankan otoritas mint saat pembuatan.

## FAQ

### Q: Apakah token Solana perlu open source kontrak?

**A:** Tidak. Token di Solana adalah akun yang dibuat lewat kontrak resmi yang sudah dipublikasikan; semua token SPL memakai kontrak yang sama.

### Q: Mengapa setelah terbit dompet menampilkan token tidak dikenal atau tanpa logo?

**A:** Info di dompet Phantom kadang terlambat; perlu waktu agar logo dan nama token tampil. Anda bisa mencari alamat token di block explorer Solana lebih dulu.

### Q: Dalam kondisi apa otoritas perlu dilepas?

**A:** Token yang akan ditambahkan likuiditasnya di Raydium harus melepas otoritas freeze dan mint. Otoritas ubah metadata bisa dipilih sendiri; setelah dilepas metadata tidak bisa diubah.

### Q: Apakah unggah logo berbayar?

**A:** Tidak. Platform memakai penyimpanan IPFS dan unggahan gratis.

### Q: Logo token hilang, bagaimana?

**A:** Kemungkinan token tidak memenuhi syarat tampilan dompet. Agar pengguna melihat logo, token perlu terdaftar di CoinGecko atau Birdeye.so. Dompet Phantom demi efisiensi dan sumber daya tidak menampilkan logo semua token, terutama token baru, TVL rendah, atau kapitalisasi pasar kecil.

### Q: Apa itu simbol token?

**A:** Simbol token adalah penanda singkat token, biasanya beberapa huruf kapital seperti SOL atau USDC, dan sesuai dengan "Simbol token" di halaman pembuatan.

### Q: Apa itu desimal token dan bagaimana mengisinya?

**A:** Desimal menentukan seberapa kecil token bisa dibagi. Desimal maksimum SPL adalah 9; pengaturan umum 6 (token utilitas) dan 9 (aplikasi presisi tinggi); desimal 0 biasanya untuk NFT.

### Q: Mengapa melepas otoritas ubah metadata?

**A:** Setelah dilepas, atribut dasar token (nama, simbol, gambar, dll.) tidak bisa diubah lagi. Ini umum dipakai untuk meningkatkan transparansi proyek dan menunjukkan proyek tidak akan mengubah info token lagi.

### Q: Apa itu melepas otoritas freeze?

**A:** Setelah otoritas freeze dilepas, pembuat tidak bisa lagi membekukan atau membuka token pemegang mana pun, sehingga kepercayaan pengguna terhadap token lebih tinggi.

### Q: Apa itu melepas otoritas mint?

**A:** Setelah otoritas mint dilepas, token tidak bisa ditambah setelah penerbitan selesai; supply tetap dan mencegah inflasi.

### Q: Bagaimana memastikan token yang saya buat aman?

**A:** Alat pembuatan token GTokenTool mengikuti praktik keamanan standar jaringan Solana. Melindungi private key dan tidak membagikannya ke pihak ketiga yang tidak dipercaya adalah kunci keamanan token Anda.

### Q: Berapa lama membuat token?

**A:** Biasanya hanya beberapa menit. Setelah semua info dikirim dan biaya dibayar, token hampir langsung aktif di jaringan Solana.

### Q: Apakah token SPL Solana bisa ditambah supply-nya?

**A:** Bisa, asalkan otoritas mint dipertahankan saat pembuatan. Jika otoritas sudah dilepas, tidak bisa menambah lagi.

### Q: Bagaimana jika gas kurang?

**A:** Biaya layanan platform 0,05 SOL. Pembuatan token dan akun terkait juga memerlukan sewa akun dan biaya jaringan, totalnya bisa sekitar 0,13 SOL; pastikan saldo dompet cukup. Ini bukan harga total tetap — jumlah pastinya mengikuti tampilan halaman sebelum dikirim.

### Q: Token tidak bisa ditransfer, bagaimana?

**A:** Penerima perlu membuat Token Account terkait lebih dulu (bisa lewat `spl-token create-account`).

### Q: Bagaimana jika tidak sengaja melepas otoritas?

**A:** Otoritas yang sudah dilepas tidak bisa dipulihkan. Misalnya jika otoritas mint tidak sengaja dihancurkan, token tidak bisa ditambah lagi, jadi rencanakan sebelum operasi.

### Q: Ingin menampilkan ikon dan info di CoinMarketCap dan sejenisnya, apa yang diperlukan?

**A:** Perlu mengunggah metadata token lewat Metaplex.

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
