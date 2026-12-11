---
description: "Alat vanity kontrak: memindai salt CREATE2 agar alamat kontrak memiliki awalan/akhiran tertentu, hasilnya bisa dilihat sebelum deploy"
---

# Alat vanity kontrak

Tips: pasang ekstensi dompet MetaMask terlebih dahulu, tutorial: [https://docs.gtokentool.com/fu-zhu-xin-xi/metamask-installation](https://docs.gtokentool.com/fu-zhu-xin-xi/metamask-installation)

## Persiapan

* Siapkan alamat dompet yang akan dipakai men-deploy kontrak dan parameter factory (mengikuti tampilan halaman).
* Tentukan awalan atau akhiran alamat yang diinginkan.
* Pemindaian vanity dihitung secara lokal dan gratis.

## Langkah operasi

### 1. Masuk alat dan hubungkan dompet

Buka [Alat vanity kontrak](https://gtokentool.com/tool/vanity?chainId=56), hubungkan dompet, dan pastikan jaringan.

<figure><img src="../.gitbook/assets/batch2-vanity-top.png" alt=""><figcaption><p>Setelah dompet terhubung, masuk ke alat vanity kontrak</p></figcaption></figure>

### 2. Atur awalan/akhiran lalu pindai

Isi awalan atau akhiran alamat yang diinginkan, lalu klik mulai pindai; pemindaian dihitung lokal dan gratis.

<figure><img src="../.gitbook/assets/batch2-vanity-scan.png" alt=""><figcaption><p>undefined</p></figcaption></figure>

### 3. Salin Bytecode dan deploy

Setelah menemukan alamat yang cocok, salin Bytecode yang diberikan halaman dan pakai di alat deploy (deploy tetap memerlukan gas).

## Hasil dan catatan

* Alat memindai salt CREATE2 dan menghasilkan alamat kontrak dengan awalan/akhiran tertentu; hanya memengaruhi alamat, tidak mengubah logika kontrak.
* Pemindaian dihitung lokal dan tidak memungut biaya platform; semakin panjang syarat, semakin lama pemindaian.
* Setelah hasil ditemukan, isi salt / alamat kembali ke halaman pembuatan kontrak yang sesuai lalu deploy.
* Jika syarat terlalu panjang dan tidak ditemukan, pendekkan awalan/akhiran atau ganti kombinasi lalu coba lagi.

## FAQ

### Q: Apakah alat vanity berbayar?

**A:** Gratis, hanya memakai komputasi lokal.

### Q: Apakah awalan dan akhiran bisa diatur keduanya?

**A:** Mengikuti kolom yang didukung halaman; semakin panjang syarat, semakin lama pemindaian.

### Q: Bagaimana cara memakai hasilnya?

**A:** Isi salt / alamat hasil kembali ke halaman pembuatan kontrak yang sesuai.

### Q: Apakah pasti selalu ditemukan?

**A:** Semakin panjang syarat semakin sulit; jika tidak ditemukan, pendekkan awalan/akhiran atau ganti syarat.

## Terhubung dengan GTokenTool

* **Komunitas Telegram**: [klik untuk masuk grup resmi](https://t.me/gtokentool)
* **Twitter (X)**: [ikuti kami untuk kabar terbaru](https://x.com/gtokentool)
* **Dokumentasi resmi**: [buka dokumentasi GitBook](https://docs.gtokentool.com/)
* **Kode open source**: [kunjungi repositori GitHub](https://github.com/GTokenTool/GTokenTool-Docs)
* **Tutorial video**: [berlangganan kanal YouTube](https://www.youtube.com/@GTokenTool)

> Peringatan risiko dan penafian
>
> GTokenTool berhak mengubah, memodifikasi, atau membatalkan pengumuman ini kapan saja dengan alasan apa pun tanpa pemberitahuan sebelumnya.
>
> Informasi di atas hanya untuk referensi. GTokenTool tidak merekomendasikan atau menjamin aset virtual, produk, atau promosi apa pun di platform ini. Harga aset virtual sangat fluktuatif, dan investasi serta perdagangan aset virtual mengandung risiko besar. **Berinvestasilah dengan hati-hati.**
