---
description: "Blokir dan buka blokir Sui: membekukan atau membuka akun di halaman manajemen token."
---

# Sui: blokir dan buka blokir

Halaman manajemen token Sui GTokenTool memiliki fitur freeze dan unfreeze bawaan: buka "Manajemen token", cari atau pilih token, beralih ke tab "Bekukan akun / Buka akun" untuk memasukkan atau mengeluarkan alamat dari blacklist; juga mendukung blokir global/buka blokir global, tanpa masuk halaman lain.

Prasyaratnya: token mengaktifkan fitur blacklist saat penerbitan dan dompet admin memegang otoritas freeze terkait. Biaya layanan platform **1 SUI / transaksi**, gas jaringan terpisah.

## Tutorial video

{% embed url="https://www.youtube.com/watch?v=DC1uqo8N6UU" %}

## Persiapan

1. Pasang dompet Sui Wallet (kini Slush): [Tutorial memasang dan memakai dompet Sui Wallet](sui-wallet-qian-bao-an-zhuang-shi-yong-jiao-cheng.md).
2. Siapkan minimal **2 SUI** di dompet: biaya layanan 1 SUI, ditambah gas jaringan.
3. Token harus mengaktifkan "Blacklist" saat penerbitan, dan dompet saat ini memegang otoritas freeze.

## Langkah operasi

### 1. Buka manajemen token dan hubungkan dompet

Manajemen token: [https://sui.gtokentool.com/zh-CN/Token/management](https://sui.gtokentool.com/zh-CN/Token/management)

Pastikan jaringan "Mainnet" di kanan atas, klik "Hubungkan dompet"; disarankan Sui Wallet (Slush).

<figure><img src="../.gitbook/assets/en-sui2-connect-mainnet.png" alt="Hubungkan dompet di kanan atas"><figcaption><p>Pastikan mainnet di kanan atas dan klik "Hubungkan dompet"</p></figcaption></figure>

### 2. Cari atau pilih token

Masukkan alamat token di "Cari token" dan klik "Cari", atau langsung klik token di "Token saya".

<figure><img src="../.gitbook/assets/sui-manage-freeze-pick.png" alt="Cari atau pilih token"><figcaption><p>Cari token atau pilih dari "Token saya"</p></figcaption></figure>

### 3. Bekukan akun (blokir alamat)

Klik tab "Bekukan akun", isi alamat yang akan diblokir di "Alamat":

* **Blokir**: memasukkan alamat ke blacklist
* **Blokir global**: membatasi semua transfer token ini sekaligus, cocok untuk penghentian darurat
* **Buka blokir global**: memulihkan transfer global

<figure><img src="../.gitbook/assets/en-sui2-manage-freeze.png" alt="Operasi manajemen token"><figcaption><p>Manajemen token: area operasi tab terkait</p></figcaption></figure>

Periksa alamat lalu klik tombol terkait, konfirmasi transaksi di popup dompet (biaya 1 SUI).

### 4. Buka akun (buka blokir)

Klik tab "Buka akun", masukkan alamat yang akan dibuka blokirnya, klik "Buka blokir", konfirmasi di dompet.

<figure><img src="../.gitbook/assets/en-sui2-manage-unfreeze.png" alt="Operasi manajemen token"><figcaption><p>Manajemen token: area operasi tab terkait</p></figcaption></figure>

### 5. Lihat hasil

Setelah berhasil, halaman menampilkan hash transaksi; klik hash untuk melihat hasil di Suiscan.

## Hasil dan catatan

* Operasi berhasil jika menampilkan hash transaksi dan transaksi bisa dicari di Suiscan.
* Alamat yang diblokir tidak bisa menerima atau mengirim token tersebut; setelah dibuka kembali normal.
* Hanya token yang mengaktifkan blacklist saat penerbitan dan dompet admin memegang otoritas freeze yang bisa dioperasikan.
* Biaya layanan **1 SUI / transaksi** (mengikuti halaman), gas jaringan terpisah; blokir global dan blokir biasa dihitung terpisah.

## FAQ

### Q: Di mana pintu masuk blokir?

**A:** Buka "Manajemen token", pilih token, lalu klik tab "Bekukan akun" atau "Buka akun"; tidak perlu halaman terpisah.

### Q: Mengapa muncul tidak bisa blokir?

**A:** Token harus mengaktifkan "Blacklist" saat penerbitan dan dompet saat ini memegang otoritas freeze; keduanya wajib.

### Q: Apakah blokir bisa dikembalikan?

**A:** Bisa. Beralih ke "Buka akun", masukkan alamat tersebut dan kirim sekali.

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
