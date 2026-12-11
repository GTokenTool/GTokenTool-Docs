---
description: "Transfer massal Solana: kirim SOL atau token SPL ke banyak alamat dengan satu tanda tangan per batch."
---

# Solana: transfer massal

Alat transfer massal GTokenTool dipakai untuk mengirim SOL atau token SPL dari **satu dompet** ke banyak alamat: isi token, tempel atau unggah alamat penerima dan jumlah, lalu konfirmasi dan tanda tangani per batch. Cocok untuk airdrop, pembagian reward, dan distribusi ke banyak alamat.

Biaya layanan platform **0,004 SOL / transaksi**. SOL maksimal **19** alamat per transaksi, token SPL maksimal **8** alamat per transaksi; jika alamat banyak, transaksi dipecah menjadi beberapa dan perlu tanda tangan beberapa kali.

## Tutorial video

{% embed url="https://youtu.be/ohBvBowS-yQ" %}

## Persiapan

1. Dompet Solana ([Cara memasang dompet Phantom](https://docs.gtokentool.com/solana/auxiliary-tutorial/phantom-wallet-installation)).
2. SOL atau token SPL yang akan dikirim, dan daftar alamat penerima.
3. SOL cukup di dompet: selain biaya layanan, juga biaya jaringan; jika alamat penerima baru, mengirim SOL memakai sekitar **0,001 SOL** sewa akun.
4. Pilih jaringan **Mainnet (Main)**. Tangkapan layar demo mungkin menampilkan "Connect" tanpa benar-benar terhubung; operasi nyata hubungkan dompet dan pilih mainnet.

## Langkah operasi

### 1. Buka transfer massal dan hubungkan dompet

Buka halaman: [https://sol.gtokentool.com/zh-CN/batchTool/batchTransfer](https://sol.gtokentool.com/zh-CN/batchTool/batchTransfer)

Pilih **Solana Mainnet** di kanan atas, klik "Connect" untuk menghubungkan dompet. Setelah berhasil, saldo dan info lain tampil di area konfirmasi.

<figure><img src="../../.gitbook/assets/en-solliq-batch-transfer-form.png" alt="Formulir transfer massal"><figcaption><p>Formulir transfer massal (aset transfer / alamat penerima / konfirmasi)</p></figcaption></figure>

### 2. Pilih aset yang akan dikirim

Isi alamat Mint token di "Aset transfer"; **kosong berarti transfer SOL massal**. Setelah diisi, saldo terkait tampil. Token pajak SPL Token-2022 didukung.

Halaman memberi tahu: alamat baru yang pertama kali menerima SOL memerlukan sewa sekitar **0,001 SOL**; saat mengirim SOL ke alamat baru, disarankan nominal lebih dari **0,002 SOL** agar saldo tidak terlalu kecil untuk penggunaan berikutnya.

### 3. Isi alamat penerima dan jumlah

Di area edit "Alamat penerima", isi per baris dengan format:

```
alamat,jumlah
```

Bisa juga hanya mengisi alamat, lalu klik "Isi jumlah otomatis" untuk menambahkan nominal seragam. Mendukung:

* **Unggah file**: impor daftar alamat atau "alamat,jumlah"
* **Kosongkan**: menghapus area edit saat ini
* **+ Alamat acak**: membuat alamat acak untuk contoh (untuk transfer nyata, ganti dengan alamat penerima sebenarnya)

Sistem menghapus duplikat dan menampilkan jumlah alamat unik. Area "Konfirmasi" di kanan merangkum total yang dibutuhkan, saldo, dan jumlah alamat.

### 4. Isi jumlah otomatis (opsional)

Klik "Isi jumlah otomatis", lalu pilih:

* **Nominal seragam**: semua alamat memakai jumlah sama
* **Acak sesuai rentang**: mengisi jumlah acak antara minimum / maksimum untuk setiap alamat

<figure><img src="../../.gitbook/assets/en-solliq-batch-transfer-fill-same.png" alt="Isi otomatis nominal seragam"><figcaption><p>Isi otomatis: nominal seragam</p></figcaption></figure>

<figure><img src="../../.gitbook/assets/en-solliq-batch-transfer-fill-range.png" alt="Isi otomatis acak sesuai rentang"><figcaption><p>Isi otomatis: acak sesuai rentang</p></figcaption></figure>

### 5. Periksa dan kirim transaksi

Setelah ringkasan kanan benar, klik tombol kirim di samping "Connect" (saat terhubung menjadi kirim transaksi). Dompet menampilkan konfirmasi; tanda tangani per batch.

* SOL: maksimal 19 alamat per transaksi
* SPL: maksimal 8 alamat per transaksi

Jika alamat melebihi batas per transaksi, perlu tanda tangan beberapa kali. Setelah selesai, halaman menampilkan hasil transfer.

{% hint style="info" %}
Private key dan tanda tangan dilakukan di frontend; platform tidak menyimpan private key Anda. Jika masih khawatir, gunakan dompet baru dengan saldo kecil.
{% endhint %}

## Hasil dan catatan

* Batch sudah on-chain jika halaman menampilkan berhasil dan bisa diperiksa di [Solscan](https://solscan.io) memakai hash transaksi atau alamat penerima.
* Biaya dan batas mengikuti petunjuk di bawah halaman (saat ini 0,004 SOL / transaksi; SOL 19 alamat, SPL 8 alamat).
* Alamat penerima baru yang menerima SOL memakai sewa; nominal terlalu kecil bisa membuat alamat tersebut hampir tidak bisa mengirim transaksi.

## FAQ

### Q: Apakah setiap alamat bisa menerima jumlah berbeda?

**A:** Bisa. Isi per baris `alamat,jumlah`, atau gunakan "Acak sesuai rentang" untuk mengisi jumlah berbeda otomatis.

### Q: Bagaimana mengimpor alamat penerima?

**A:** Bisa ditempel manual, atau klik "Unggah file". Mendukung daftar alamat saja, atau format "alamat,jumlah".

### Q: Alamat dan saldo sudah benar, mengapa gagal?

**A:** Biasanya karena node atau jaringan tidak stabil. Ganti node, refresh lalu coba lagi; pastikan saldo SOL cukup untuk biaya layanan dan biaya jaringan.

## Terhubung dengan GTokenTool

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
