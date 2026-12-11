---
description: Tanpa menulis kode, membuat token Token-2022 dengan pajak transfer; atur tarif, batas biaya, dan alamat penarikan.
---

# Solana: membuat token SPL Token-2022 berbiaya

Token-2022 adalah standar token generasi baru di Solana. Berbeda dari token SPL biasa, token ini bisa mengatur "pajak transfer" di tingkat kontrak: setiap transfer token otomatis memotong sebagian biaya sesuai tarif yang Anda atur, lalu ditarik oleh alamat penarikan untuk dividen proyek, buyback, atau marketing. GTokenTool mengubah konfigurasi ini menjadi formulir visual, tanpa menulis kode.

Jika hanya perlu token biasa tanpa pajak, lihat [Solana: terbitkan token sekali klik](token-creation.md); cara menarik pajak ada di [Solana: menarik biaya SPL Token-2022](solana-spl-token-2022-shui-fei-ti-qu-jiao-cheng.md).

## Tutorial video

{% embed url="https://youtu.be/_uG2YfnkbbM?si=LS8sMWPd410f9K1-" %}

## Persiapan

1. Satu komputer atau ponsel.
2. Dompet Solana ([Cara memasang dompet Phantom](https://docs.gtokentool.com/solana/auxiliary-tutorial/phantom-wallet-installation)).
3. Biaya layanan platform 0,05 SOL. Ditambah sewa akun, biaya jaringan, dan lain-lain, dompet perlu menyiapkan lebih dari 0,05 SOL — bisa sekitar 0,07 SOL; jumlah pastinya mengikuti tampilan halaman sebelum dikirim.
4. Siapkan VPN/akselerator agar jaringan lancar.

## Langkah operasi

### 1. Hubungkan dompet Phantom

Buka halaman penerbitan: [https://sol.gtokentool.com/zh-CN/Token/createToken](https://sol.gtokentool.com/zh-CN/Token/createToken)

Klik "Hubungkan dompet", konfirmasi di dompet, dan pilih node jaringan **Main** (mainnet). Gambar di bawah memakai testnet; untuk pembuatan nyata pilih Main.

<figure><img src="../../.gitbook/assets/en-soltokb-create-picker.png" alt=""><figcaption><p>Pilih dompet dan hubungkan ke mainnet</p></figcaption></figure>

### 2. Pilih mode token, isi info token dan pengaturan pajak

Pilih "Token pajak" di "Mode token", lalu isi info dasar token:

<figure><img src="../../.gitbook/assets/en-soltokb-fee-details.png" alt=""><figcaption><p>Isi info token</p></figcaption></figure>

**Nama token**: nama token (misalnya GTOKENTOOL), mendukung huruf Latin, Mandarin, atau campuran, maksimal 32 karakter.

**Simbol token**: singkatan token (misalnya GTOKEN), mendukung huruf Latin, Mandarin, atau campuran, maksimal 10 karakter.

**Desimal token**: jumlah angka desimal, default 9. Desimal menentukan batas atas total supply.

**Total supply**: total penerbitan token. Desimal 9 maksimal 10 miliar, desimal 8 maksimal 100 miliar, dan seterusnya.

<figure><img src="../../.gitbook/assets/image (500).png" alt=""><figcaption><p>Referensi parameter</p></figcaption></figure>

**Deskripsi (opsional)**: deskripsi token.

**Logo**: avatar token yang tampil di dompet dan tempat lain; ukuran maksimal 2M.

Selanjutnya isi pengaturan pajak:

<figure><img src="../../.gitbook/assets/en-soltokb-fee-rate.png" alt=""><figcaption><p>Pengaturan tarif transfer</p></figcaption></figure>

**Tarif transfer**: persentase biaya yang dipungut setiap transaksi atau transfer.

**Biaya maksimum**: batas atas biaya per transfer atau transaksi. Jika kosong, default supply.

**Alamat kepemilikan**: alamat yang mengendalikan semua otoritas token; default dompet yang terhubung.

**Alamat dompet penarikan**: alamat yang berhak menarik biaya yang dihasilkan token; default dompet yang terhubung.

### 3. Tambahkan kontak (opsional)

Jika ingin menampilkan tautan sosial proyek, nyalakan sakelar "`Tambah kontak`" dan isi yang diperlukan.

<figure><img src="../../.gitbook/assets/en-soltokb-spl-social.png" alt=""><figcaption><p>Tambah kontak</p></figcaption></figure>

**Situs**: tautan situs proyek.

**Telegram**: tautan Telegram.

**Twitter**: tautan Twitter (X).

**Discord**: tautan Discord.

### 4. Pengaturan lanjutan (opsional)

{% hint style="warning" %}
Jika tidak memahami fitur lanjutan berikut, jangan isi atau ubah; biarkan default.
{% endhint %}

<figure><img src="../../.gitbook/assets/en-soltokb-fee-advanced.png" alt=""><figcaption><p>Pengaturan lanjutan</p></figcaption></figure>

**Delegasi otoritas**: mendelegasikan otoritas token ke alamat lain; alamat tersebut bisa membakar atau mentransfer token dalam jumlah berapa pun.

**Suku bunga % (0,00 - 100)**: menetapkan bunga token, meniru aset dunia nyata seperti obligasi; pemegang mendapat bunga selama memegang. Tarif transaksi harus diatur lebih dulu.

**Tidak dapat ditransfer (soulbound token)**: default mati. Jika dinyalakan, token tidak bisa ditransfer ke alamat lain, umum dipakai untuk proyek sertifikat pencapaian.

### 5. Opsi lanjutan: kontrak vanity dan pengaturan otoritas (opsional)

**Kontrak vanity**: jika ingin menyesuaikan gaya alamat kontrak token, gunakan fitur kontrak vanity untuk menghasilkan alamat, lalu pakai alamat itu untuk membuat token.

<figure><img src="../../.gitbook/assets/en-soltokb-vanity-panel.png" alt=""><figcaption><p>Pembuatan kontrak vanity</p></figcaption></figure>

**Pengaturan otoritas**: menentukan apakah saat pembuatan melepas otoritas berikut:

* **Lepas otoritas update**: setelah dilepas, metadata token (nama, simbol, logo, dll.) tidak bisa diubah.
* **Lepas otoritas freeze**: setelah dilepas, token di dompet pemegang tidak bisa dibekukan.
* **Lepas otoritas mint**: setelah dilepas, token baru tidak bisa dicetak dan total supply tetap. Melepas otoritas mint umumnya membuat investor lebih tenang.

<figure><img src="../../.gitbook/assets/en-soltokb-spl-advanced.png" alt=""><figcaption><p>Pengaturan otoritas</p></figcaption></figure>

### 6. Klik "OK", buat token

Setelah memeriksa semua info, klik tombol "`OK`". Dompet menampilkan konfirmasi transaksi; klik "`Confirm`" di dompet dan bayar biaya untuk menyelesaikan pembuatan.

<figure><img src="../../.gitbook/assets/image (373).png" alt=""><figcaption><p>Konfirmasi dompet</p></figcaption></figure>

### 7. Lihat token

Setelah berhasil, halaman menampilkan popup berisi alamat token dan hash transaksi; salin dan simpan.

<figure><img src="../../.gitbook/assets/image (375).png" alt=""><figcaption><p>Tampilan alamat kontrak dan hash</p></figcaption></figure>

Anda juga bisa mencari alamat tersebut di block explorer Solana [https://solscan.io](https://solscan.io) untuk melihat info token.

<figure><img src="../../.gitbook/assets/Snipaste_2025-08-25_11-02-03.png" alt=""><figcaption><p>Info token di block explorer</p></figcaption></figure>

## Hasil dan catatan

* Pembuatan selesai jika halaman menampilkan alamat token dan token bisa dicari di Solscan.
* Biaya yang dihasilkan transfer tidak otomatis masuk; harus ditarik oleh alamat dompet penarikan. Caranya ada di [Solana: menarik biaya SPL Token-2022](solana-spl-token-2022-shui-fei-ti-qu-jiao-cheng.md).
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
