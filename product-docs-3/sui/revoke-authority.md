---
description: "Lepas otoritas Sui: melepas otoritas mint atau freeze di halaman manajemen token."
---

# Sui: melepas otoritas

Halaman manajemen token Sui GTokenTool memiliki fitur "Lepas otoritas": buka "Manajemen token", cari atau pilih token, beralih ke tab "Lepas otoritas", centang otoritas yang akan dilepas dan kirim, tanpa masuk halaman lain. Pelepasan otoritas tidak dapat dibatalkan; pastikan token dan jenis otoritas sebelum mengirim.

Operasi ini **tidak memungut biaya layanan (0 SUI)**, hanya gas jaringan.

## Tutorial video

{% embed url="https://www.youtube.com/watch?v=DC1uqo8N6UU" %}

## Persiapan

1. Pasang dompet Sui Wallet (kini Slush): [Tutorial memasang dan memakai dompet Sui Wallet](sui-wallet-qian-bao-an-zhuang-shi-yong-jiao-cheng.md).
2. Siapkan sedikit SUI di dompet untuk gas jaringan.
3. Dompet saat ini harus memegang otoritas yang akan dilepas (mint / freeze).

## Langkah operasi

### 1. Buka manajemen token dan hubungkan dompet

Manajemen token: [https://sui.gtokentool.com/zh-CN/Token/management](https://sui.gtokentool.com/zh-CN/Token/management)

Pastikan jaringan "Mainnet" di kanan atas, klik "Hubungkan dompet"; disarankan Sui Wallet (Slush).

<figure><img src="../.gitbook/assets/en-sui2-connect-mainnet.png" alt="Hubungkan dompet di kanan atas"><figcaption><p>Pastikan mainnet di kanan atas dan klik "Hubungkan dompet"</p></figcaption></figure>

### 2. Cari atau pilih token

Masukkan alamat token di "Cari token" dan klik "Cari", atau langsung klik token yang akan dioperasikan di "Token saya".

<figure><img src="../.gitbook/assets/sui-manage-revoke-pick.png" alt="Cari atau pilih token"><figcaption><p>Cari token atau pilih dari "Token saya"</p></figcaption></figure>

### 3. Beralih ke "Lepas otoritas" dan centang otoritas

Klik tab "Lepas otoritas" di atas halaman; halaman menampilkan alamat token saat ini dan dua sakelar:

* **Lepas otoritas freeze**
* **Lepas otoritas mint**

Centang sesuai kebutuhan, periksa lalu klik "Lepas otoritas terpilih". Halaman mengingatkan "operasi ini tidak dapat dibatalkan; lepas hanya otoritas yang benar-benar tidak diperlukan lagi".

<figure><img src="../.gitbook/assets/en-sui2-manage-revoke.png" alt="Operasi manajemen token"><figcaption><p>Manajemen token: area operasi tab terkait</p></figcaption></figure>

### 4. Konfirmasi di dompet

Konfirmasi transaksi di popup dompet. Biaya 0 SUI, hanya gas jaringan.

## Hasil dan catatan

* Pelepasan otoritas adalah **operasi tidak dapat dibatalkan**: setelah otoritas mint dilepas tidak bisa mint lagi; setelah otoritas freeze dilepas tidak bisa membekukan/membuka alamat.
* Hanya dompet yang memegang otoritas terkait yang bisa menjalankan; jika otoritas sudah dipindahkan, tidak bisa.
* Pastikan token dan jenis otoritas sebelum mengirim agar kesalahan tidak memengaruhi operasional berikutnya.
* Biaya layanan operasi ini 0 SUI, hanya gas jaringan.

## FAQ

### Q: Di mana pintu masuk lepas otoritas?

**A:** Buka "Manajemen token", pilih token, lalu klik tab "Lepas otoritas"; tidak perlu halaman terpisah.

### Q: Apakah otoritas bisa dipulihkan setelah dilepas?

**A:** Tidak. Otoritas on-chain yang dilepas tidak bisa dipulihkan; pastikan token dan jenis otoritas sebelum operasi.

### Q: Apa bedanya melepas otoritas mint dan freeze?

**A:** Setelah mint dilepas, token baru tidak bisa dicetak; setelah freeze dilepas, alamat tidak bisa dibekukan atau dibuka. Keduanya bisa dilepas terpisah.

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
