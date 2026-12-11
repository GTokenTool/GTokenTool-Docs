---
description: Membakar sejumlah token dari dompet saat ini untuk mengurangi total supply. Pembakaran tidak dapat dibatalkan.
---

# Solana: membakar token

Alat bakar token GTokenTool dipakai untuk membakar token di dompet Anda: setelah dibakar, token tersebut dihapus permanen dari dompet saat ini dan total supply berkurang. Tanpa menulis kontrak — pilih token, isi jumlah, konfirmasi di dompet.

Proyek sering memakainya untuk menjalankan rencana deflasi atau acara pembakaran sebagai bukti komitmen jangka panjang. Perlu diingat, pembakaran sendiri tidak menjamin harga naik.

## Persiapan

1. Dompet Solana, misalnya Phantom ([Cara memasang dompet Phantom](https://docs.gtokentool.com/solana/auxiliary-tutorial/phantom-wallet-installation)).
2. SOL cukup di dompet. Biaya pembakaran 0,01 SOL; biaya jaringan on-chain dibayar terpisah oleh dompet yang terhubung.
3. Alamat kontrak token yang akan dibakar dan jumlah yang direncanakan. Token harus ada di dompet yang terhubung.

## Langkah operasi

### 1. Hubungkan dompet

Buka halaman bakar token GTokenTool: [https://sol.gtokentool.com/zh-CN/Token/management/actions/burn-token](https://sol.gtokentool.com/zh-CN/Token/management/actions/burn-token)

Klik hubungkan dompet di kanan atas, pilih Phantom, dan pilih node jaringan **Main** (mainnet). Gambar memakai testnet; untuk operasi nyata pilih Main.

<figure><img src="../../.gitbook/assets/en-soltokb-burn-connect.png" alt=""><figcaption><p>Hubungkan dompet dan pilih jaringan</p></figcaption></figure>

### 2. Masukkan token yang akan dibakar

Isi alamat token yang akan dibakar di kotak alamat token. Setelah dimuat, halaman menampilkan info token tersebut; pastikan tokennya benar.

<figure><img src="../../.gitbook/assets/en-solburn-loaded.png" alt=""><figcaption><p>Masukkan token dan muat info</p></figcaption></figure>

### 3. Atur jumlah pembakaran

Isi jumlah langsung di "Jumlah pembakaran", atau klik 25%, 50%, 75%, semua untuk mengisi otomatis sesuai proporsi. Di bawah kotak input tampil saldo dompet yang bisa dibakar sebagai pembanding.

{% hint style="warning" %}
Pembakaran tidak dapat dibatalkan; token yang dibakar keluar dari peredaran permanen dan tidak bisa dipulihkan.
{% endhint %}

<figure><img src="../../.gitbook/assets/en-solburn-amount.png" alt=""><figcaption><p>Masukkan atau pilih jumlah pembakaran</p></figcaption></figure>

### 4. Kirim pembakaran

Setelah memeriksa jumlah lagi, klik "`Konfirmasi bakar`", lalu konfirmasi transaksi di jendela dompet. Setelah selesai, halaman menampilkan pembakaran berhasil.


<figure><img src="../../.gitbook/assets/en-solburn-confirm.png" alt=""><figcaption><p>Konfirmasi dompet</p></figcaption></figure>
<figure><img src="../../.gitbook/assets/en-solburn-success.png" alt=""><figcaption><p>Pemberitahuan pembakaran berhasil</p></figcaption></figure>

## Hasil dan catatan

* Setelah halaman menampilkan pembakaran berhasil, saldo token di dompet dan total supply token berkurang sesuai jumlah.
* Sebelum membakar, pastikan Anda memahami tujuan pembakaran dan dampaknya terhadap model ekonomi proyek.
* Pembakaran tidak dapat dibatalkan; setelah dieksekusi, token yang dibakar keluar dari peredaran permanen. Periksa jumlah dengan teliti sebelum mengirim — jumlah yang salah bisa menyebabkan kerugian ekonomi tak terduga.

## FAQ

### Q: Apa arti menutup akun?

**A:** Setiap kali menerima token baru, Solana otomatis membuat akun penyimpanan token terkait di alamat Anda. "Menutup akun" berarti membakar semua token di akun itu lalu menutup akunnya. Menutup akun tidak memengaruhi dompet Anda.

### Q: Apakah NFT bisa dibakar?

**A:** Yang dimaksud di sini adalah bukti LP dari menambah pool. LP dari Orca berupa NFT dan belum mendukung pembakaran (burn pool); saat ini yang bisa dibakar adalah LP Raydium dan Meteora.

### Q: Setelah burn pool, apakah likuiditas masih bisa ditarik?

**A:** Tidak. Setelah burn pool, likuiditas tidak bisa ditarik selamanya.

### Q: Apakah pembakaran bisa dibatalkan?

**A:** Tidak. Setelah dibakar, token dihapus permanen dan tidak bisa dipulihkan.

### Q: Apakah pembakaran langsung menaikkan harga?

**A:** Pembakaran sendiri tidak menjamin harga naik, tetapi pengurangan supply bisa menciptakan efek kelangkaan.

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
