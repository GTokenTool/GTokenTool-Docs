---
description: Memahami jenis alamat on-chain Solana yang umum, dan memakai browser/alat untuk memeriksa mint, ATA, pool, dan signature transaksi.
hidden: true
---

# Memetakan alamat on-chain Solana

Saat menerbitkan token, menambah pool, dan mengunci di Solana, Anda akan bertemu berbagai "alamat": alamat dompet, mint token, associated token account (ATA), pool likuiditas, Market ID, signature transaksi, dan lain-lain. Memahami pemetaannya mengurangi kesalahan mengirim ke akun yang salah atau mencari pool yang salah.

## Tutorial video

{% embed url="https://youtu.be/KfXJ33sZi3Y" %}

## Persiapan

1. Buka [Solscan](https://solscan.io) atau [Solana Explorer](https://explorer.solana.com) di browser.
2. Siapkan string yang akan diperiksa (salin dari popup sukses GTokenTool atau aktivitas dompet).
3. Pilih jaringan **Mainnet**.

## Langkah operasi

### 1. Bedakan jenis alamat umum

| Jenis | Apa itu | Kegunaan umum |
| ------------------ | ---------------- | ------------------------------------ |
| Alamat dompet | Akun pengguna | Menerima, menghubungkan DApp |
| Mint | Identitas "kontrak" token | Hasil penerbitan, pilih token saat menambah pool |
| ATA | Akun token mint tertentu di dompet | Kepemilikan, tarik rent |
| Pool / AMM ID | Akun pool likuiditas | Trading, tarik pool, bakar |
| OpenBook Market ID | Market order book (jika masih muncul) | AMM resmi lama; GTokenTool AMM V4 biasanya membuatnya otomatis |
| Signature transaksi | ID satu transaksi | Cek detail di block explorer |

### 2. Tempel di block explorer

Tempel alamat atau signature di kotak pencarian Solscan:

* Halaman Mint menampilkan supply, otoritas, pemegang.
* Halaman transaksi menampilkan daftar instruksi dan akun internal (sering menemukan market atau akun pool yang baru dibuat).
* Halaman akun menampilkan saldo token dan owner.

### 3. Cocokkan dengan halaman GTokenTool

* Penerbitan berhasil → simpan **mint**.
* CreatePool berhasil → simpan **alamat pool / LP** (jika akun Market muncul di detail transaksi, simpan juga).
* Kunci → periksa akun kunci di manajemen kunci dan detail transaksi.
* Tarik rent, migrasi, dan alat lain mengoperasikan **ATA / akun token**, bukan mint itu sendiri.

### 4. Asisten dompet lokal (opsional)

Jika memakai [asisten dompet lokal](https://sol.gtokentool.com/zh-CN/walletManagement/walletAssistant), simpan private key terenkripsi hanya di perangkat tepercaya agar mudah dipanggil banyak alat; tetap cadangkan sendiri.

## Hasil dan catatan

* Alamat Solana berformat Base58, panjang umumnya 32–44 karakter; **mengubah satu karakter bisa tetap "terlihat" valid tetapi tidak bisa dipulihkan**; periksa lengkap sebelum transfer. Lihat [hal yang perlu diperhatikan saat memakai alamat Solana](../solana-basic-knowledge/precautions-for-using-solana-addresses.md).
* Jangan mentransfer token sembarangan ke "alamat pool" sebagai pengisian; menambah pool harus lewat instruksi resmi/alat.

## FAQ

### Q: Mengapa pintu masuk di video berbeda dengan sekarang?

**A:** Setelah produk dirombak, sebagian alat digabung (misalnya pembuatan pool terpadu di CreatePool). Ikuti URL saat ini dan tabel halaman ini; video hanya referensi konsep.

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
