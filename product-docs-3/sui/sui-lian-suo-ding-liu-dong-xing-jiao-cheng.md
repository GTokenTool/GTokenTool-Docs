---
description: "Kunci likuiditas Sui: mengirim token LP ke alamat black hole untuk dikunci permanen."
---

# Sui: mengunci likuiditas

Cara mengunci likuiditas adalah mengirim token LP pool likuiditas ke alamat black hole agar tidak ada yang bisa mengambilnya kembali, sehingga membuktikan kepada komunitas bahwa likuiditas tidak akan ditarik. Tutorial ini memakai contoh pengiriman langsung dari dompet; sebelum operasi pastikan jaringan benar dan saldo cukup untuk gas.

## Tutorial video

{% embed url="https://www.youtube.com/watch?v=DC1uqo8N6UU" %}

## Persiapan

1. Pasang dan cadangkan dompet Sui Wallet (kini Slush): [Tutorial memasang dan memakai dompet Sui Wallet](sui-wallet-qian-bao-an-zhuang-shi-yong-jiao-cheng.md).
2. Dompet memegang token LP yang akan dikunci (token baru yang diterima setelah menambah likuiditas).
3. SUI cukup di dompet untuk gas.
4. Pastikan alamat black hole: `0x0000000000000000000000000000000000000000000000000000000000000000`

## Langkah operasi

### 1. Buka dompet dan pilih kirim

Buka dompet, klik `send`, temukan token LP yang diterima setelah menambah likuiditas.

<figure><img src="../.gitbook/assets/image (342).png" alt=""><figcaption></figcaption></figure>

### 2. Pilih token LP yang akan dikirim

Pilih token LP yang akan dikunci, klik `Next Step`.

<figure><img src="../.gitbook/assets/image (343).png" alt=""><figcaption></figcaption></figure>

### 3. Isi alamat black hole

Isi alamat tujuan dengan alamat black hole (lihat Persiapan), klik `Next Step`.

<figure><img src="../.gitbook/assets/image (344).png" alt=""><figcaption></figcaption></figure>

### 4. Pilih jumlah dan konfirmasi

Pilih jumlah yang akan dikirim (yaitu proporsi likuiditas yang dikunci), klik `confirm`, konfirmasi transaksi di dompet.

<figure><img src="../.gitbook/assets/image (346).png" alt=""><figcaption></figcaption></figure>

{% hint style="warning" %}
**Perhatian: operasi ini tidak dapat dibatalkan.** Token LP yang dikirim ke alamat black hole tidak bisa diambil kembali selamanya.
{% endhint %}

## Hasil dan catatan

* Setelah transaksi dikonfirmasi, token LP masuk ke alamat black hole dan likuiditas terkunci permanen.
* Penguncian **tidak dapat dibatalkan**; pastikan token dan jumlah sebelum tanda tangan.
* Alamat black hole adalah alamat semua nol yang tidak bisa dikendalikan private key mana pun; pastikan alamatnya benar.
* Penguncian hanya memengaruhi kepemilikan token LP, tidak mengubah fungsi trading pool.

## FAQ

### Q: Apakah bisa dibuka setelah dikunci?

**A:** Tidak. Alamat black hole tidak punya private key terkait; setelah dikirim tidak bisa diambil kembali.

### Q: Bagaimana mengatur proporsi kunci?

**A:** Dikendalikan jumlah kirim; mengirim semua token LP berarti 100% terkunci, mengirim sebagian mengunci proporsi tersebut.

### Q: Apakah pool masih bisa diperdagangkan setelah dikunci?

**A:** Bisa. Penguncian hanya membatasi penebusan token LP, tidak memengaruhi swap normal pool.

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
