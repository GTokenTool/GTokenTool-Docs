---
description: "Membuat token dividen pemegang berbasis Token-2022: memungut pajak transfer sesuai tarif dan membagikannya ke pemegang."
hidden: true
---

# Solana: membuat token dividen pemegang

Token dividen pemegang berbasis standar Token-2022: atur tarif pajak transfer saat pembuatan, lalu setiap transfer memungut pajak yang dibagikan otomatis ke pemegang sesuai proporsi — menciptakan model "transaksi sekaligus dividen". Seluruh proses dilakukan lewat antarmuka visual tanpa menulis smart contract.

Jika hanya ingin memungut pajak dan menariknya sendiri, lihat [Solana: membuat token SPL Token-2022 berbiaya](token-2022-creation.md).

## Tutorial video

{% embed url="https://youtu.be/VOwUVTgkgu8?si=HKuPSJwaLkg08YdT" %}

## Persiapan

1. Satu komputer atau ponsel.
2. Dompet Solana, misalnya Phantom ([Cara memasang dompet Phantom](https://docs.gtokentool.com/solana/auxiliary-tutorial/phantom-wallet-installation)).
3. Biaya layanan platform 0,05 SOL. Ditambah sewa akun, biaya jaringan, dan lain-lain, dompet perlu menyiapkan lebih dari 0,05 SOL; jumlah pastinya mengikuti tampilan halaman sebelum dikirim.
4. Siapkan VPN/akselerator agar koneksi ke mainnet Solana stabil.

## Langkah operasi

### 1. Hubungkan dompet Phantom

Buka halaman penerbitan: [https://sol.gtokentool.com/zh-CN/Token/createToken](https://sol.gtokentool.com/zh-CN/Token/createToken)

Klik "Hubungkan dompet", konfirmasi di dompet, dan pilih node jaringan **Main** (mainnet). Gambar di bawah memakai testnet; untuk pembuatan nyata pilih Main.

<figure><img src="../../.gitbook/assets/Snipaste_2025-08-23_15-20-20.png" alt=""><figcaption><p>Hubungkan dompet dan pilih jaringan</p></figcaption></figure>

### 2. Pilih mode token, isi info token dan pengaturan pajak

Pilih "Dividen pemegang" di "Mode token", lalu isi info dasar token:

{% hint style="warning" %}
Setelah memilih "Dividen pemegang", halaman akan memberi tahu: token ini hanya mendukung bursa Raydium V3 dan tidak didukung DApp lain — gunakan dengan hati-hati.
{% endhint %}

<figure><img src="../../.gitbook/assets/Snipaste_2025-08-25_11-13-14.png" alt=""><figcaption><p>Isi info dasar token</p></figcaption></figure>

**Nama token**: nama token (misalnya GTOKEN), mendukung huruf Latin, Mandarin, atau campuran, maksimal 32 karakter.

**Simbol token**: singkatan token (misalnya G), mendukung huruf Latin, Mandarin, atau campuran, maksimal 10 karakter.

**Desimal token**: jumlah angka desimal, default 9. Desimal menentukan batas atas total supply.

**Total supply**: total penerbitan token. Desimal 9 maksimal 10 miliar, desimal 8 maksimal 100 miliar, dan seterusnya.

**Deskripsi (opsional)**: deskripsi token.

**Logo**: avatar token yang tampil di dompet dan tempat lain; ukuran maksimal 2M.

Selanjutnya isi pengaturan pajak:

<figure><img src="../../.gitbook/assets/Snipaste_2025-08-25_11-18-30.png" alt=""><figcaption><p>Pengaturan tarif transfer</p></figcaption></figure>

**Tarif transfer**: persentase biaya yang dipungut setiap transaksi atau transfer.

**Biaya maksimum**: batas atas biaya per transfer atau transaksi.

**Alamat dompet otoritas**: alamat yang mengendalikan semua otoritas token; default dompet yang terhubung.

### 3. Tambahkan kontak (opsional)

Jika ingin menampilkan tautan sosial proyek, nyalakan sakelar "`Tambah kontak`" dan isi yang diperlukan.

<figure><img src="../../.gitbook/assets/Snipaste_2025-08-23_15-23-45.png" alt=""><figcaption><p>Tambah kontak</p></figcaption></figure>

**Situs**: tautan situs proyek.

**Telegram**: tautan Telegram.

**Twitter**: tautan Twitter (X).

**Discord**: tautan Discord.

### 4. Pengaturan lanjutan (opsional)

{% hint style="warning" %}
Jika tidak memahami fitur lanjutan berikut, jangan isi atau ubah; biarkan default.
{% endhint %}

<figure><img src="../../.gitbook/assets/Snipaste_2025-08-25_11-19-34.png" alt=""><figcaption><p>Pengaturan lanjutan</p></figcaption></figure>

**Delegasi otoritas**: mendelegasikan otoritas token ke alamat lain; alamat tersebut bisa membakar atau mentransfer token dalam jumlah berapa pun.

**Suku bunga % (0,00 - 100)**: menetapkan bunga token, meniru aset dunia nyata seperti obligasi; pemegang mendapat bunga selama memegang. Tarif transaksi harus diatur lebih dulu.

**Tidak dapat ditransfer (soulbound token)**: default mati. Jika dinyalakan, token tidak bisa ditransfer ke alamat lain, umum dipakai untuk proyek sertifikat pencapaian.

### 5. Opsi lanjutan: kontrak vanity dan pengaturan otoritas (opsional)

**Kontrak vanity**: jika ingin menyesuaikan gaya alamat kontrak token, gunakan fitur kontrak vanity untuk menghasilkan alamat, lalu pakai alamat itu untuk membuat token.

<figure><img src="../../.gitbook/assets/Snipaste_2025-08-23_15-24-43.png" alt=""><figcaption><p>Pembuatan kontrak vanity</p></figcaption></figure>

**Pengaturan otoritas**: menentukan apakah saat pembuatan melepas otoritas berikut:

* **Lepas otoritas update**: setelah dilepas, metadata token (nama, simbol, logo, dll.) tidak bisa diubah.
* **Lepas otoritas freeze**: setelah dilepas, token di dompet pemegang tidak bisa dibekukan.
* **Lepas otoritas mint**: setelah dilepas, token baru tidak bisa dicetak dan total supply tetap. Melepas otoritas mint umumnya membuat investor lebih tenang.

<figure><img src="../../.gitbook/assets/Snipaste_2025-08-25_10-49-34.png" alt=""><figcaption><p>Pengaturan otoritas</p></figcaption></figure>

### 6. Klik "Confirm", buat token

Setelah memeriksa semua info, klik tombol "`Confirm`". Dompet menampilkan konfirmasi transaksi; klik "`Confirm`" di dompet dan bayar biaya untuk menyelesaikan pembuatan.

<figure><img src="../../.gitbook/assets/Snipaste_2026-04-20_11-32-57.png" alt=""><figcaption><p>Konfirmasi dompet</p></figcaption></figure>

### 7. Lihat token

Setelah berhasil, halaman menampilkan jendela "Alamat dompet penarikan" lebih dulu, lalu alamat token.

<figure><img src="../../.gitbook/assets/Snipaste_2025-08-25_11-23-58.png" alt=""><figcaption><p>Tampilan private key dompet penarikan</p></figcaption></figure>

{% hint style="danger" %}
Jendela "Alamat dompet penarikan" menampilkan private key dompet penarikan dan hanya muncul sekali. Klik salin dan simpan dengan aman; jangan berikan ke siapa pun. Setelah tersimpan, klik "OK" untuk menutup jendela.
{% endhint %}

<figure><img src="../../.gitbook/assets/Snipaste_2025-08-25_11-24-18.png" alt=""><figcaption><p>Tampilan alamat kontrak token</p></figcaption></figure>

Selanjutnya masuk ke "`Kelola token`", temukan token yang baru dibuat di daftar token dividen untuk pengelolaan berikutnya; Anda juga bisa mencari langsung dengan alamat token di kotak pencarian atas.

<figure><img src="../../.gitbook/assets/Snipaste_2025-08-25_11-25-59.png" alt=""><figcaption><p>Daftar token</p></figcaption></figure>

<figure><img src="../../.gitbook/assets/Snipaste_2025-08-25_11-26-27.png" alt=""><figcaption><p>Hasil pencarian token</p></figcaption></figure>

Anda juga bisa mencari alamat token di block explorer Solana [https://solscan.io](https://solscan.io).

<figure><img src="../../.gitbook/assets/Snipaste_2025-08-25_11-32-03.png" alt=""><figcaption><p>Info token di block explorer</p></figcaption></figure>

## Hasil dan catatan

* Pembuatan selesai jika popup menampilkan alamat token dan token bisa ditemukan di daftar token dividen "Kelola token" atau di Solscan.
* Private key dompet penarikan hanya muncul sekali; simpan sebelum menutup popup.
* Token dividen pemegang hanya mendukung bursa Raydium V3; DApp lain tidak didukung.
* Otoritas update, freeze, dan mint yang sudah dilepas tidak bisa dipulihkan; pikirkan matang sebelum membuat.
* Jika ada yang kurang jelas, bergabunglah ke grup Telegram resmi: [https://t.me/gtokentool](https://t.me/gtokentool)

## FAQ

### Q: Apakah penerbitan token Solana perlu open source kontrak?

**A:** Tidak. Token di Solana adalah akun yang dibuat lewat kontrak resmi yang sudah dipublikasikan; semua token SPL memakai kontrak yang sama.

### Q: Mengapa setelah terbit dompet menampilkan token tidak dikenal atau tanpa logo?

**A:** Info di dompet Phantom kadang terlambat; perlu waktu agar logo dan nama token tampil. Anda bisa mencari alamat token di block explorer Solana lebih dulu.

### Q: Apakah unggah logo berbayar?

**A:** Tidak. Platform memakai penyimpanan IPFS dan unggahan gratis.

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
