---
description: Membuat alamat dompet Solana vanity dengan awalan atau akhiran kustom secara lokal, tanpa biaya layanan.
---

# Generator dompet vanity Solana

Alat **generator alamat vanity** GTokenTool melakukan collision lokal untuk menghasilkan alamat Solana dengan awalan dan/atau akhiran tertentu. Anda bisa mengatur peka huruf besar/kecil dan jumlah thread; cocok untuk alamat penerima brand atau alamat yang mudah dikenali.

Biaya layanan platform **tidak ada**. Kumpulan karakter adalah Base58 (58 karakter), **tidak memuat** `0`, `O`, `I`, `l`.

## Tutorial video

{% embed url="https://youtu.be/2a9Cm-SX23U" %}

## Persiapan

1. Satu komputer (disarankan browser desktop; semakin tinggi jumlah thread, semakin besar penggunaan komputasi).
2. Opsional: dompet Solana ([Cara memasang dompet Phantom](https://docs.gtokentool.com/solana/auxiliary-tutorial/phantom-wallet-installation)) untuk mengimpor private key hasilnya nanti.
3. Alat ini **tidak perlu menghubungkan dompet**. Cukup pilih jaringan **Solana Mainnet**.
4. Awalan/akhiran disarankan pendek; semakin panjang, waktu yang dibutuhkan meningkat eksponensial.

## Langkah operasi

### 1. Buka halaman generator vanity

Buka halaman: [https://sol.gtokentool.com/zh-CN/walletManagement/LiangHao](https://sol.gtokentool.com/zh-CN/walletManagement/LiangHao)

Pastikan kanan atas Mandarin dan **Solana Mainnet**.

<figure><img src="../../.gitbook/assets/en-solwal-vanity-header.png" alt="Halaman generator alamat vanity"><figcaption><p>Generator alamat vanity (Base58, 58 karakter)</p></figcaption></figure>

### 2. Isi awalan, akhiran, dan opsi

* **Awalan vanity** / **Akhiran vanity**: isi sesuai kebutuhan; bisa salah satu saja atau keduanya (jika keduanya, awalan dan akhiran harus cocok).
* **Peka huruf besar/kecil**: default "Tidak"; jika butuh presisi besar/kecil, ubah ke "Ya".
* **Jumlah thread**: pilihan 1 / 4 / 8 / 16, default 1. Jika performa mesin memungkinkan, tingkatkan untuk mempercepat collision.

<figure><img src="../../.gitbook/assets/en-solwal-vanity-pattern.png" alt="Awalan dan akhiran"><figcaption><p>Isi awalan dan akhiran vanity</p></figcaption></figure>

<figure><img src="../../.gitbook/assets/en-solwal-vanity-case-sensitive.png" alt="Mengaktifkan peka huruf besar/kecil"><figcaption><p>Setel "Peka huruf besar/kecil" ke "Ya"</p></figcaption></figure>

{% hint style="warning" %}
Jangan memakai karakter terlarang Base58: `0`, `O`, `I`, `l`. Jumlah karakter kustom yang terlalu panjang bisa membuat tidak ditemukan dalam waktu lama.
{% endhint %}

### 3. Buat dan simpan private key

Klik "Buat"; halaman menampilkan jumlah yang sudah dibuat, kecepatan, tingkat kesulitan, dan perkiraan waktu. Setelah ditemukan, **segera simpan private key**, lalu impor ke Phantom atau dompet lain. Klik "Berhenti" jika perlu menghentikan.

<figure><img src="../../.gitbook/assets/en-solwal-vanity-generate.png" alt="Buat dan berhenti"><figcaption><p>Jumlah thread dan "Buat / Berhenti"</p></figcaption></figure>

{% hint style="danger" %}
Private key setara kendali aset. Cadangkan offline, jangan menangkap layar dan mengirim ke aplikasi chat; jika hilang tidak bisa dipulihkan. Alamat vanity lebih mencolok, sehingga perlu dijaga lebih ketat.
{% endhint %}

## Hasil dan catatan

* Pembuatan berhasil jika alamat target dan private key muncul setelah ditemukan.
* Biaya layanan tidak ada; operasi on-chain setelah impor dompet tetap memerlukan SOL.
* Keamanan dasarnya sama dengan dompet biasa, tetapi alamat vanity lebih mudah menjadi sasaran phishing/rekayasa sosial.

## FAQ

### Q: Apakah keamanan vanity sama dengan dompet biasa?

**A:** Algoritma enkripsinya sama. Alamat vanity lebih mencolok, jadi jaga private key lebih ketat.

### Q: Apakah berbayar?

**A:** Pembuatan lokal GTokenTool tidak memungut biaya layanan. Waspadai penipuan pembuatan alamat "langsung jadi" oleh pihak lain.

### Q: Apakah karakter bisa dikustom bebas?

**A:** Tidak. Harus sesuai Base58 dan tidak boleh memakai `0`, `O`, `I`, `l`.

### Q: Apakah private key yang hilang bisa dipulihkan?

**A:** Tidak. Tidak ada layanan terpusat yang menyimpan private key Anda; hilang berarti hilang permanen.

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
