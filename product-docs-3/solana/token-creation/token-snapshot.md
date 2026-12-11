---
description: Ekspor alamat pemegang dan data kepemilikan token Solana secara gratis; bisa difilter berdasarkan peringkat kepemilikan atau kepemilikan minimum tanpa menghubungkan dompet.
---

# Solana: snapshot token

Alat snapshot token GTokenTool membaca distribusi kepemilikan sebuah token pada titik waktu saat ini, memfilter alamat pemegang sesuai kondisi yang Anda atur, lalu mengekspornya ke file xlsx. Alat gratis dan tidak perlu menghubungkan dompet.

Snapshot umum dipakai untuk distribusi airdrop, menentukan hak voting atau daftar reward, dan bisa juga untuk melihat konsentrasi kepemilikan atau mengidentifikasi whale.

## Tutorial video

{% embed url="https://youtu.be/_0CcJeQTcHs" %}

## Persiapan

1. Alamat kontrak token (Mint Address) yang akan di-snapshot.
2. Tidak perlu menghubungkan dompet dan tidak berbayar.

## Langkah operasi

### 1. Buka halaman snapshot dan pilih mainnet

Buka halaman [Snapshot token](https://sol.gtokentool.com/zh-CN/Token/Snapshot), lalu pilih node jaringan **Main** (mainnet). Fitur ini tidak perlu menghubungkan dompet.

<figure><img src="../../.gitbook/assets/en-soltokb-snapshot-page.png" alt=""><figcaption><p>Buka halaman snapshot token dan pilih mainnet</p></figcaption></figure>

### 2. Masukkan alamat token

Tempel alamat token yang akan di-snapshot di "Alamat token". Setelah dikenali, di bawah tampil nama dan ikon token; pastikan itu token yang Anda maksud.

<figure><img src="../../.gitbook/assets/en-soltokb-snapshot-token.png" alt=""><figcaption><p>Masukkan alamat token dan tampilkan info token</p></figcaption></figure>

### 3. Atur kondisi filter, klik "Snapshot sekarang"

Di "Filter data snapshot" atur cakupan ekspor:

* **Peringkat kepemilikan**: pilih TOP100, TOP500, TOP1000, TOP2000, atau isi jumlah alamat yang akan diekspor di "Jumlah".
* **Kepemilikan token minimum**: opsional. Jika diisi, hanya alamat dengan kepemilikan tidak kurang dari nilai tersebut yang dipertahankan.

Setelah diatur, klik "Snapshot sekarang".

### 4. Lihat dan unduh hasil snapshot

Setelah snapshot selesai, hasil bisa dilihat di halaman dan diunduh (file xlsx, nama default wallets.xlsx) untuk airdrop atau analisis berikutnya.

<figure><img src="../../.gitbook/assets/image (531).png" alt=""><figcaption><p>Unduh info snapshot</p></figcaption></figure>

## Hasil dan catatan

* Snapshot selesai jika halaman menampilkan unduhan berhasil dan Anda mendapat file xlsx.
* Data snapshot berdasarkan ketinggian blok atau titik waktu saat dibuat; perubahan kepemilikan setelahnya tidak tercermin di file yang sudah diekspor. Untuk data terbaru, lakukan snapshot ulang.

## FAQ

### Q: Jenis token apa yang didukung alat snapshot?

**A:** Semua token yang memenuhi standar SPL, termasuk token standar, Token-2022, dan token dividen pemegang.

### Q: Alamat apa yang bisa difilter?

**A:** Bisa memfilter alamat pemegang Top 100–10.000, atau menetapkan jumlah kepemilikan minimum untuk menyesuaikan target pengguna.

### Q: Apakah hasil snapshot bisa diekspor?

**A:** Bisa, diekspor sebagai file xlsx untuk memudahkan airdrop atau analisis pasar.

### Q: Apakah data snapshot akurat?

**A:** Data snapshot berdasarkan ketinggian blok atau titik waktu tertentu; setelah waktu itu, data kepemilikan bisa berubah.

### Q: Apakah alat snapshot token berbayar?

**A:** Tidak, gratis.

## Terhubung dengan GTokenTool <a href="#lian-jie-gtokentool" id="lian-jie-gtokentool"></a>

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
