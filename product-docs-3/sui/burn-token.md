---
description: "Burn token Sui: menghancurkan token yang dipegang di halaman manajemen token."
---

# Sui: burn token

Halaman manajemen token Sui GTokenTool memiliki fitur burn bawaan: buka "Manajemen token", cari atau pilih token, lalu beralih ke tab "Burn token" untuk menghancurkan token di dompet tanpa masuk halaman lain. Burn mengurangi total supply secara permanen dan seluruh proses on-chain.

Biaya layanan platform **1 SUI / transaksi**, gas jaringan terpisah.

## Tutorial video

{% embed url="https://www.youtube.com/watch?v=DC1uqo8N6UU" %}

## Persiapan

1. Pasang dompet Sui Wallet (kini Slush): [Tutorial memasang dan memakai dompet Sui Wallet](sui-wallet-qian-bao-an-zhuang-shi-yong-jiao-cheng.md).
2. Siapkan minimal **2 SUI** di dompet: biaya layanan 1 SUI, ditambah gas jaringan.
3. Token yang akan dibakar harus ada di dompet yang terhubung.

## Langkah operasi

### 1. Buka manajemen token dan hubungkan dompet

Manajemen token: [https://sui.gtokentool.com/zh-CN/Token/management](https://sui.gtokentool.com/zh-CN/Token/management)

Pastikan jaringan "Mainnet" di kanan atas, klik "Hubungkan dompet"; disarankan Sui Wallet (Slush).

<figure><img src="../.gitbook/assets/en-sui2-connect-mainnet.png" alt="Hubungkan dompet di kanan atas"><figcaption><p>Pastikan mainnet di kanan atas dan klik "Hubungkan dompet"</p></figcaption></figure>

### 2. Cari atau pilih token

Masukkan alamat token di "Cari token" lalu klik "Cari", atau langsung klik token yang akan dibakar di "Token saya".

<figure><img src="../.gitbook/assets/sui-manage-burn-pick.png" alt="Cari atau pilih token"><figcaption><p>Cari token atau pilih dari "Token saya"</p></figcaption></figure>

### 3. Beralih ke "Burn token" dan isi jumlah

Klik tab "Burn token" di atas halaman, lalu isi jumlah token yang akan dibakar di "Jumlah".

<figure><img src="../.gitbook/assets/en-sui2-manage-burn.png" alt="Operasi manajemen token"><figcaption><p>Manajemen token: area operasi tab terkait</p></figcaption></figure>

### 4. Klik "Burn" dan konfirmasi di dompet

Periksa jumlah lalu klik "Burn", konfirmasi transaksi di popup dompet. Halaman menampilkan biaya 1 SUI.

### 5. Lihat hasil

Setelah berhasil, halaman menampilkan hash transaksi; klik hash untuk melihat hasil burn di Suiscan.

## Hasil dan catatan

* Burn berhasil jika halaman menampilkan hash transaksi dan bisa dicari di Suiscan.
* Burn **mengurangi total supply secara permanen dan tidak bisa dibatalkan**; pastikan token dan jumlah sebelum tanda tangan.
* Perlu memegang otoritas token terkait (TreasuryCap) untuk burn; hanya bisa membakar bagian yang dipegang dompet saat ini.
* Biaya layanan **1 SUI / transaksi**, gas jaringan terpisah.

## FAQ

### Q: Di mana pintu masuk burn?

**A:** Buka "Manajemen token", cari atau pilih token, lalu klik tab "Burn token" di atas halaman.

### Q: Apakah burn bisa dibatalkan?

**A:** Tidak. Burn mengurangi supply permanen; setelah transaksi dikonfirmasi tidak bisa dipulihkan, periksa jumlah dengan teliti.

### Q: Mengapa muncul pesan tanpa otoritas?

**A:** Burn memerlukan TreasuryCap token (otoritas mint/burn). Jika otoritas sudah dipindahkan ke alamat lain atau dilepas, operasi tidak bisa dilanjutkan.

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
