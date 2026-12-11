---
description: "Perbarui info token Sui: ubah nama, simbol, dan logo di halaman manajemen token."
---

# Sui: memperbarui info token

Halaman manajemen token Sui GTokenTool memiliki fitur "Ubah info": buka "Manajemen token", cari atau pilih token, lalu beralih ke tab "Ubah info" untuk mengubah nama, simbol, logo, dan deskripsi tanpa masuk halaman lain. Kemampuan mengubah bergantung pada apakah otoritas ubah metadata token masih dipertahankan.

## Tutorial video

{% embed url="https://www.youtube.com/watch?v=DC1uqo8N6UU" %}

## Persiapan

1. Pasang dompet Sui Wallet (kini Slush): [Tutorial memasang dan memakai dompet Sui Wallet](sui-wallet-qian-bao-an-zhuang-shi-yong-jiao-cheng.md).
2. Siapkan sedikit SUI di dompet untuk gas jaringan.
3. Dompet saat ini harus memegang otoritas ubah metadata token.

## Langkah operasi

### 1. Buka manajemen token dan hubungkan dompet

Manajemen token: [https://sui.gtokentool.com/zh-CN/Token/management](https://sui.gtokentool.com/zh-CN/Token/management)

Pastikan jaringan "Mainnet" di kanan atas, klik "Hubungkan dompet"; disarankan Sui Wallet (Slush).

<figure><img src="../.gitbook/assets/en-sui3-sui-header.png" alt="Hubungkan dompet di kanan atas"><figcaption><p>Pastikan mainnet di kanan atas dan klik "Hubungkan dompet"</p></figcaption></figure>

### 2. Cari atau pilih token

Masukkan alamat token di "Cari token" dan klik "Cari", atau langsung klik token yang akan diubah di "Token saya". Setelah dipilih, area info dasar menampilkan nama token, alamat pembuat, total supply, dan berbagai otoritas.

<figure><img src="../.gitbook/assets/sui-manage-mint-pick.png" alt="Cari atau pilih token"><figcaption><p>Cari token atau pilih dari "Token saya"</p></figcaption></figure>

### 3. Beralih ke "Ubah info"

Klik tab "Ubah info" di atas halaman. Jika "Otoritas ubah metadata" token menunjukkan tidak dipegang, tab tidak muncul dan info tidak bisa diubah.

### 4. Ubah info dan konfirmasi

Di "Ubah info" ubah konten yang diperlukan (nama, simbol, logo, deskripsi, dll.), periksa lalu klik konfirmasi, tanda tangani dan bayar gas di popup dompet.

### 5. Lihat hasil

Setelah berhasil, halaman menampilkan hash transaksi; klik hash untuk melihat hasil pembaruan di Suiscan.

## Hasil dan catatan

* Pembaruan berhasil jika halaman menampilkan hash transaksi dan bisa dicari di Suiscan.
* Kemampuan mengubah bergantung otoritas metadata token; jika otoritas sudah dilepas atau dipindahkan, "Ubah info" tidak ditampilkan.
* Metadata seperti nama dan simbol disinkronkan ke tampilan dompet dan block explorer; setelah diubah mungkin perlu refresh cache.
* Perlu membayar gas jaringan; ikuti petunjuk halaman.

## FAQ

### Q: Di mana pintu masuk ubah info?

**A:** Buka "Manajemen token", pilih token, lalu klik tab "Ubah info"; jika tab tidak ada, dompet saat ini tidak memegang otoritas ubah metadata.

### Q: Info apa yang bisa diubah?

**A:** Umumnya nama, simbol, logo, dan deskripsi; ikuti kolom yang bisa diedit di formulir "Ubah info".

### Q: Setelah diubah, dompet tidak berubah?

**A:** Dompet dan browser mungkin menyimpan cache ikon atau nama lama; tunggu beberapa saat atau impor ulang token.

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
