# Tron: terbitkan token sekali klik

Alat penerbitan Tron GTokenTool dipakai untuk menerbitkan token TRC-20 standar atau TRC-20 berpajak di TRON: isi nama, simbol, desimal, total supply, dan alamat admin, lalu tanda tangani dengan dompet untuk deploy, tanpa menulis kode.

Biaya deploy platform tetap **500 TRX**. Energy yang diperlukan untuk penerbitan disewa otomatis sesuai harga pasar saat tombol buat diklik, tanpa perlu staking lebih dulu: token standar memerlukan sekitar **720.000** energy, token berpajak sekitar **950.000** energy; halaman menampilkan perkiraan total sesuai harga real-time.

## Tutorial video

{% embed url="https://youtu.be/MRlMsS9LBxg" %}

## Persiapan

1. TronLink, atau dompet browser apa pun yang menginjeksi objek TRON.
2. TRX cukup di dompet: biaya platform 500 TRX + sewa energy + sedikit bandwidth; ikuti harga di halaman.
3. Tentukan nama, simbol, desimal, dan total supply; desimal mendukung bilangan bulat 0–18, default 6.
4. Pilih jaringan "Mainnet". Untuk mengenal alur bisa beralih ke testnet, tetapi token testnet tidak bernilai dan bukan buku besar yang sama dengan mainnet.

## Langkah operasi

### 1. Buka halaman penerbitan dan hubungkan dompet

Buka halaman: [https://tron.gtokentool.com/createToken](https://tron.gtokentool.com/createToken)

Pastikan jaringan di kanan atas "Mainnet", lalu klik "Hubungkan dompet" dan pilih TronLink di popup dompet, kemudian otorisasi. "Skema energy" di atas halaman menampilkan energy dan bandwidth alamat saat ini; jika tidak punya energy, tidak perlu staking lebih dulu — saat "Mulai buat" diklik, kekurangannya disewa otomatis sesuai harga pasar.

<figure><img src="../.gitbook/assets/en-tron2-create-connect.png" alt="Hubungkan dompet"><figcaption><p>Pastikan jaringan di kanan atas dan hubungkan dompet</p></figcaption></figure>

### 2. Pilih jenis token

Halaman menyediakan dua kontrak TRC-20:

* **Token standar**: TRC-20 biasa, transfer tanpa pajak, deploy memerlukan sekitar 720.000 energy.
* **Token berpajak**: setiap transfer memotong biaya pasar dan biaya burn; kedua rasio diisi saat deploy (masing-masing 0–100) dan tidak bisa diubah setelah deploy; bagian burn dikirim ke `0xdead`. Deploy memerlukan sekitar 950.000 energy.

Jika hanya ingin token biasa, pilih token standar.

<figure><img src="../.gitbook/assets/en-tron2-create-type.png" alt="Pilih jenis token"><figcaption><p>Pilih token standar atau token berpajak</p></figcaption></figure>

### 3. Isi info token

* **Nama lengkap token**: nama lengkap token, misalnya `GToken`.
* **Simbol token**: simbol yang tampil di dompet dan situs harga, misalnya `GT`.
* **Desimal token**: bilangan bulat 0 sampai 18, default 6.
* **Total supply**: dicetak sekaligus ke alamat admin saat deploy; kontrak tidak punya metode mint tambahan, sehingga total tidak berubah setelah deploy.
* **Alamat admin**: alamat dompet yang akan memegang token, umumnya dompet yang terhubung. Alamat ini dicatat sebagai owner kontrak dan hanya menyimpan dua otoritas: transferOwnership dan renounceOwnership; tidak ada pintu pause, blacklist, atau ubah pajak.

<figure><img src="../.gitbook/assets/en-tron2-create-fields.png" alt="Isi info token"><figcaption><p>Isi info token</p></figcaption></figure>

### 4. Periksa biaya dan buat

Di bawah formulir ditampilkan biaya deploy real-time:

* **Biaya deploy**: tetap 500 TRX, dipungut kontrak platform.
* **Sewa energy**: energy yang diperlukan untuk penerbitan disewa otomatis sesuai harga pasar real-time; token standar mulai sekitar 63 TRX, token berpajak lebih tinggi, ikuti penawaran halaman.
* **Bandwidth**: siapkan sedikit TRX tambahan untuk membayar bakar bandwidth.

Pastikan total "perkiraan kebutuhan" dalam saldo dompet, klik "Mulai buat", periksa transaksi di popup TronLink dan konfirmasi. Setelah terkonfirmasi on-chain, halaman menampilkan alamat kontrak token baru dan kode sumber kontrak yang dipakai deploy ini.

<figure><img src="../.gitbook/assets/en-tron2-create-fee.png" alt="Periksa biaya dan buat"><figcaption><p>Periksa biaya lalu klik "Mulai buat"</p></figcaption></figure>

### 5. Saat perlu open source (opsional)

Halaman menyediakan kode sumber Solidity yang dipakai saat deploy (Solidity v0.8.6, optimizer aktif, 200 putaran, lisensi MIT). Kirim kode sumber tersebut ke verifikasi TronScan agar kontrak ditandai open source; langkahnya ada di tutorial "Open source token".

{% hint style="info" %}
Sewa energy berubah mengikuti pasar; sebelum mengirim, ikuti total "perkiraan kebutuhan" yang ditampilkan halaman.
{% endhint %}

## Hasil dan catatan

* Deploy berhasil jika halaman menampilkan alamat kontrak dan alamat bisa dicari di [TronScan](https://tronscan.org).
* Total supply dicetak sekali saat deploy dan tidak bisa ditambah setelahnya.
* Biaya pasar dan biaya burn token berpajak ditetapkan saat deploy dan tidak bisa diubah; bagian burn dikirim ke `0xdead`.
* Owner hanya punya otoritas transfer dan lepas; tidak ada pintu pause, blacklist, atau ubah tarif.
* Testnet dan mainnet adalah dua chain terpisah; token testnet tidak muncul di mainnet.

## FAQ

### Q: Apakah penerbitan perlu staking energy lebih dulu?

**A:** Tidak. Saat "Mulai buat" diklik, energy yang kurang disewa otomatis sesuai harga pasar; dompet cukup menyisakan TRX untuk biaya platform, sewa, dan bandwidth.

### Q: Berapa TRX yang perlu disiapkan untuk menerbitkan token?

**A:** Biaya platform tetap 500 TRX, ditambah sewa energy dan sedikit bandwidth. Halaman menampilkan total "perkiraan kebutuhan"; tidak ada ambang TRX tetap.

### Q: Apakah bisa mint tambahan setelah deploy?

**A:** Tidak. Token standar dan berpajak hanya mencetak seluruh supply di konstruktor; kontrak tidak memiliki metode mint.

### Q: Bagaimana memilih token standar atau berpajak?

**A:** Jika tidak perlu pajak transfer, pilih token standar. Jika perlu biaya pasar dan biaya burn per transfer, pilih token berpajak; kedua rasio diisi saat deploy dan tidak bisa diubah.

### Q: Bagaimana membuat kontrak open source di TronScan?

**A:** Gunakan kode sumber Solidity dari halaman (v0.8.6, optimizer 200 putaran, lisensi MIT), kirim ke verifikasi TronScan; setelah lolos, kontrak ditampilkan sebagai open source.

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
