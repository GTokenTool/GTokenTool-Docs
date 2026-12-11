---
description: Mengunci token ERC-20 sampai waktu tertentu, lalu membukanya untuk mengambil kembali; mendukung perpanjangan dan penambahan jumlah kunci.
---

# Membuat kunci token

Kunci token berarti memasukkan sejumlah token ke kontrak kunci; sebelum waktu buka, siapa pun tidak bisa mengambilnya lebih awal. Fitur ini umum dipakai untuk porsi tim, kas komunitas, kuota investor, dan skenario lain yang membutuhkan komitmen publik.

Catatan kunci ditulis on-chain dan bisa diperiksa komunitas di block explorer. Setelah jatuh tempo, buka [Riwayat kunci saya](https://www.gtokentool.com/lockrecords?chainId=56) untuk membuka dan mengambil token.

## Persiapan

1. Satu dompet EVM ([Cara memasang dompet MetaMask](https://docs.gtokentool.com/fu-zhu-xin-xi/metamask-installation)), dengan koin native untuk gas.
2. Token ERC-20 yang akan dikunci, dengan saldo cukup untuk jumlah kunci.
3. Waktu buka kunci di masa depan.

{% hint style="warning" %}
Jika token punya pajak transfer, dividen (termasuk dividen LP), atau batas kepemilikan maksimum per alamat, tambahkan alamat kontrak kunci jaringan saat ini ke whitelist atau exclusion list. Jika tidak, transfer kunci bisa dikenai pajak, dividen bisa bermasalah, atau kunci gagal karena melewati batas kepemilikan per alamat.
{% endhint %}

Halaman menampilkan alamat kontrak kunci untuk jaringan saat ini; alamatnya berbeda di setiap jaringan.

## Langkah operasi

### 1. Hubungkan dompet dan pilih jaringan

Buka [https://www.gtokentool.com/tokenlock?chainId=56](https://www.gtokentool.com/tokenlock?chainId=56), hubungkan dompet, dan pilih jaringan.

<figure><img src="../.gitbook/assets/en-lock2-connect-2026-12.png" alt=""><figcaption><p>Pilih Injected saat menghubungkan dompet</p></figcaption></figure>

<figure><img src="../.gitbook/assets/en-mx-tokenlock-form.png" alt=""><figcaption><p>Isi parameter kunci token</p></figcaption></figure>

### 2. Isi informasi kunci

* **Alamat token**: alamat kontrak ERC-20 yang akan dikunci. Setelah diisi, nama, simbol, desimal, dan saldo dompet akan terbaca.
* **Jumlah kunci**: jumlah token yang dikunci, tidak boleh melebihi saldo dompet. Tombol `Maks` di sebelahnya mengisi seluruh saldo.
* **Waktu buka**: harus waktu di masa depan; token baru bisa dibuka setelah jatuh tempo.
* **Nama kunci**: ditulis ke kontrak, boleh kosong, misalnya "Kunci tim", maksimal 200 karakter.

<figure><img src="../.gitbook/assets/en-lock2-token-form-2026-12.png" alt=""><figcaption><p>Isi alamat token, jumlah kunci, waktu buka, dan nama kunci</p></figcaption></figure>

### 3. Kirim

Kunci pertama memerlukan otorisasi token ke kontrak kunci; jika alokasi otorisasi sudah cukup, langkah otorisasi dilewati dan langsung mengunci.

<figure><img src="../.gitbook/assets/en-lock2-token-submit-2026-12.png" alt=""><figcaption><p>Klik "Konfirmasi kunci", lalu selesaikan otorisasi dan kunci di dompet</p></figcaption></figure>

Klik `Konfirmasi kunci`, lalu selesaikan otorisasi dan transaksi kunci di dompet. Setelah berhasil, kunci ini terlihat di [Riwayat kunci saya](https://www.gtokentool.com/lockrecords?chainId=56).

## Hasil dan catatan

* Di [Riwayat kunci saya](https://www.gtokentool.com/lockrecords?chainId=56) Anda bisa melihat jumlah terkunci, bisa dibuka, sudah dibuka, dan waktu buka.
* Setelah jatuh tempo, klik `Buka` untuk mengambil token.
* Sebelum jatuh tempo, Anda masih bisa:
  * `Tambah durasi kunci`: mengubah waktu buka ke yang lebih lambat;
  * `Tambah jumlah kunci`: menambah token. Kontrak hanya mendukung penambahan, bukan pengurangan.

Penjelasan lebih lengkap ada di [Riwayat kunci: buka, perpanjang, tambah](lock-records.md).

<figure><img src="../.gitbook/assets/en-lock2-records-2026-12.png" alt=""><figcaption><p>Setelah dibuat, lihat di "Riwayat kunci saya"</p></figcaption></figure>

## FAQ

### Q: Apakah bisa membuka kunci lebih awal?

**A:** Tidak. Waktu buka tertulis di kontrak kunci; sebelum jatuh tempo siapa pun tidak bisa mengambil lebih awal — inilah yang membuat kunci meyakinkan bagi komunitas.

### Q: Apakah waktu kunci bisa diubah?

**A:** Bisa diperpanjang, tidak bisa dimajukan. Di "Riwayat kunci saya" klik "Tambah durasi kunci" dan pilih waktu yang lebih lambat.

### Q: Apakah bisa mengunci beberapa kali?

**A:** Bisa. Setiap kunci menghasilkan satu catatan terpisah; Anda juga bisa menambah jumlah lewat "Tambah jumlah kunci" pada catatan yang sudah ada.

### Q: Apakah data kunci publik?

**A:** Publik. Alamat kontrak kunci, waktu buka, dan jumlahnya tertulis on-chain; komunitas bisa memeriksanya di block explorer.

### Q: Mengapa muncul peringatan token berpajak atau berdividen harus masuk whitelist dulu?

**A:** Kontrak kunci diperlakukan sebagai alamat biasa saat menerima token. Jika token memotong pajak, membagikan dividen, atau membatasi kepemilikan per alamat saat transfer, kunci bisa dikenai pajak, dividen bermasalah, atau langsung gagal. Tambahkan kontrak kunci ke whitelist atau exclusion list sebelum mengunci.

### Q: Lupa waktu buka, bagaimana?

**A:** Hubungkan dompet yang dipakai saat mengunci, buka [Riwayat kunci saya](https://www.gtokentool.com/lockrecords?chainId=56); setiap catatan menampilkan waktu buka dan status saat ini.

## Terhubung dengan GTokenTool <a href="#lian-jie-gtokentool" id="lian-jie-gtokentool"></a>

* **Komunitas Telegram**: [klik untuk masuk grup resmi](https://t.me/gtokentool)
* **Twitter (X)**: [ikuti kami untuk kabar terbaru](https://x.com/gtokentool)
* **Dokumentasi resmi**: [buka dokumentasi GitBook](https://docs.gtokentool.com/)
* **Kode open source**: [kunjungi repositori GitHub](https://github.com/Gtokentool/docs/blob/master/SUMMARY.md)
* **Tutorial video**: [berlangganan kanal YouTube](https://www.youtube.com/@GTokenTool)

> Peringatan risiko dan penafian
>
> GTokenTool berhak mengubah, memodifikasi, atau membatalkan pengumuman ini kapan saja dengan alasan apa pun tanpa pemberitahuan sebelumnya.
>
> Informasi di atas hanya untuk referensi. GTokenTool tidak merekomendasikan atau menjamin aset virtual, produk, atau promosi apa pun di platform ini. Harga aset virtual sangat fluktuatif, dan investasi serta perdagangan aset virtual mengandung risiko besar. **Berinvestasilah dengan hati-hati.**
