# Tron: buat dompet massal

Alat buat dompet massal GTokenTool dipakai untuk membuat banyak alamat dan private key dompet Tron sekaligus: isi jumlah, klik "Buat", pasangan kunci dibuat di browser lokal, tabel menampilkan alamat dan private key sekaligus, dan seluruhnya bisa diekspor XLSX. Cocok untuk menyiapkan dompet kecil sebelum kirim massal atau kumpulkan aset massal.

Jumlah sekali buat tidak dibatasi; semakin banyak, semakin lama. Saldo awal dompet baru **0 TRX, 0 energy**; perlu transfer TRX lebih dulu agar bisa mengirim transaksi.

## Persiapan

1. Disarankan memutus jaringan sebelum membuat dompet untuk mengurangi risiko private key terekspos di lingkungan online.
2. Tentukan jumlah yang akan dibuat; tidak ada batas sekali buat; semakin banyak semakin lama, jika halaman macet buat per batch.
3. Siapkan tempat penyimpanan offline (flash drive, komputer offline); file ekspor berupa teks polos.
4. Pahami bahwa file ekspor setara kendali dompet: siapa pun yang memegang file bisa memakai aset di alamat tersebut.

## Langkah operasi

### 1. Buka halaman buat dompet massal

Buka halaman: [https://tron.gtokentool.com/wallet](https://tron.gtokentool.com/wallet)

Halaman tidak perlu menghubungkan dompet; isi jumlah lalu buat.

<figure><img src="../.gitbook/assets/en-tron2-wallet-page.png" alt="Buat dompet massal"><figcaption><p>Buat dompet massal</p></figcaption></figure>

### 2. Isi jumlah pembuatan

Isi jumlah yang akan dibuat di "Jumlah dompet yang dibuat"; tidak ada batas sekali buat.

### 3. Klik buat

Klik "Buat"; pasangan kunci dibuat di halaman memakai angka acak lokal, melalui jalur secp256k1 yang sama dengan TronWeb, dan tidak diunggah ke server. Selama proses ditampilkan "Membuat… x / total" dan bilah progres; jika jumlah besar, bisa klik "Berhenti" kapan saja dan dompet yang sudah dibuat tetap disimpan. Setelah selesai, tabel mencantumkan alamat dan private key setiap dompet.

<figure><img src="../.gitbook/assets/en-tron2-wallet-result.png" alt="Hasil pembuatan"><figcaption><p>Hasil pembuatan (private key pada tangkapan layar disamarkan)</p></figcaption></figure>

### 4. Ekspor atau salin

* **Unduh**: klik "Unduh" untuk mengekspor seluruh hasil sebagai XLSX, berisi kolom alamat dan private key.
* **Salin satu alamat**: klik sel alamat pada baris tertentu untuk menyalin alamat itu saja.

### 5. Simpan offline

Isi ekspor berupa teks polos; simpan seperti uang tunai: letakkan di perangkat offline, jangan kirim ke aplikasi chat atau cloud; impor ke alat hanya dompet yang akan segera dipakai.

{% hint style="warning" %}
Server tidak menyimpan informasi apa pun terkait dompet ini. File ekspor yang hilang atau bocor tidak bisa dipulihkan atau ditarik kembali; pastikan mencadangkan sebelum memakai.
{% endhint %}

## Hasil dan catatan

* Alamat dan private key dibuat di browser Anda; platform tidak menerima private key.
* XLSX hasil ekspor berupa teks polos berisi kolom alamat dan private key; memegang file berarti menguasai aset alamat tersebut.
* Dompet baru awalnya 0 TRX, 0 energy; transfer TRX dulu agar bisa mengirim atau membayar biaya layanan.
* Tidak ada batas sekali buat; semakin banyak semakin lambat dan memakai memori lebih besar; jika halaman macet, buat per batch.
* Progres ditampilkan saat pembuatan dan bisa dihentikan kapan saja; dompet yang sudah dibuat tetap disimpan dan bisa diekspor.
* Disarankan memutus jaringan saat membuat dan segera menyimpan offline setelahnya.

## FAQ

### Q: Apakah dompet yang dibuat benar-benar milik saya?

**A:** Ya. Pasangan kunci dibuat di browser Anda dan tidak pernah dikirim keluar; siapa pun yang memegang file ekspor menguasai aset alamat tersebut.

### Q: Apakah file ekspor yang hilang bisa dipulihkan?

**A:** Tidak. Server tidak menyimpan informasi dompet ini; file hilang berarti dompet hilang.

### Q: Apakah dompet baru punya saldo?

**A:** Tidak. Dompet baru 0 TRX, 0 energy; perlu transfer TRX dulu untuk mengirim transaksi.

### Q: Berapa banyak yang bisa dibuat sekali?

**A:** Tidak ada batas. Semakin banyak semakin lambat dan memakai memori lebih besar; jika halaman macet, buat per batch.

### Q: Apakah private key diunggah ke server?

**A:** Tidak. Pasangan kunci dibuat lokal di halaman; server platform tidak terlibat dan tidak menyimpan private key.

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
