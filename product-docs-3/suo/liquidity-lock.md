---
description: Mengunci token bukti likuiditas DEX (token LP), membuat komitmen likuiditas publik, lalu membukanya setelah jatuh tempo.
---

# Mengunci likuiditas (LP Lock)

Lock likuiditas mengunci token LP (bukti likuiditas) DEX. Setelah token LP terkunci, siapa pun tidak bisa menarik pool sebelum jatuh tempo; proyek bisa memakainya untuk membuat komitmen likuiditas publik kepada komunitas.

Yang dikunci adalah token LP itu sendiri, bukan dua aset di dalam pool; selama masa kunci pengguna tetap bisa jual-beli normal, hanya likuiditasnya yang tidak bisa ditarik.

## Persiapan

1. Satu dompet EVM ([Cara memasang dompet MetaMask](https://docs.gtokentool.com/fu-zhu-xin-xi/metamask-installation)), dengan koin native untuk gas.
2. Pool likuiditas yang sudah dibuat, beserta token LP-nya.
3. Waktu buka kunci di masa depan.

{% hint style="warning" %}
Jika token punya pajak transfer, dividen (termasuk dividen LP), atau batas kepemilikan maksimum per alamat, tambahkan alamat kontrak kunci jaringan saat ini ke whitelist atau exclusion list. Jika tidak, transfer kunci bisa dikenai pajak, dividen bisa bermasalah, atau kunci gagal karena melewati batas kepemilikan per alamat.
{% endhint %}

## Langkah operasi

### 1. Hubungkan dompet dan pilih jaringan

Buka [https://www.gtokentool.com/lplock?chainId=56](https://www.gtokentool.com/lplock?chainId=56), hubungkan dompet, dan pilih jaringan.

Jika Anda masuk dari pintu likuiditas di konsol token, halaman akan otomatis mengisi alamat token LP pool saat ini, dan Anda bisa langsung ke langkah 3.

<figure><img src="../.gitbook/assets/en-lock2-connect-2026-12.png" alt=""><figcaption><p>Pilih Injected saat menghubungkan dompet</p></figcaption></figure>

<figure><img src="../.gitbook/assets/en-mx-lplock-form.png" alt=""><figcaption><p>Pilih pasangan trading dan uraikan alamat token LP</p></figcaption></figure>

### 2. Uraikan alamat token LP

* **Rute DEX**: pilih DEX yang dipakai saat membuat likuiditas, misalnya PancakeSwap V2.
* **Alamat token / alamat token pasangan**: isi dua token pasangan. Anda bisa memilih koin base pool umum atau menempel alamat token apa pun.
* Klik `Uraikan alamat LP`; halaman akan menurunkan alamat token LP dari factory DEX yang dipilih dan menampilkan nama serta desimalnya.

Anda juga bisa beralih ke mode manual dan mengisi langsung alamat kontrak token LP.

### 3. Isi parameter kunci

* **Jumlah kunci (token LP)**: jumlah token LP yang dikunci, tidak boleh melebihi saldo dompet.
* **Waktu buka**: harus waktu di masa depan.
* **Nama kunci**: ditulis ke kontrak, boleh kosong, misalnya "Likuiditas dikunci 2 tahun".

<figure><img src="../.gitbook/assets/en-lock2-lp-form-2026-12.png" alt=""><figcaption><p>Pilih pasangan, uraikan alamat LP, dan isi parameter kunci</p></figcaption></figure>

### 4. Kirim

Kunci pertama memerlukan otorisasi token LP ke kontrak kunci; jika alokasi otorisasi cukup, langkah otorisasi dilewati.

Klik `Konfirmasi kunci likuiditas`, lalu selesaikan otorisasi dan transaksi kunci di dompet. Setelah berhasil, kunci LP ini terlihat di [Riwayat kunci saya](https://www.gtokentool.com/lockrecords?chainId=56).

<figure><img src="../.gitbook/assets/en-lock2-lp-submit-2026-12.png" alt=""><figcaption><p>Setelah yakin, klik "Kirim" dan selesaikan otorisasi serta kunci di dompet</p></figcaption></figure>

## Hasil dan catatan

* Di [Riwayat kunci saya](https://www.gtokentool.com/lockrecords?chainId=56), kunci token dan kunci LP tercantum bersama; Anda bisa melihat jumlah kunci, jumlah yang sudah dibuka, waktu buka, dan status.
* Setelah jatuh tempo, klik `Buka` untuk mengambil token LP.
* Sebelum jatuh tempo, Anda bisa `Tambah durasi kunci` atau `Tambah jumlah kunci`; kontrak tidak mendukung pengurangan jumlah kunci.
* Kunci tidak memengaruhi trading; pengguna tetap bisa jual-beli normal, hanya likuiditas pool yang tidak bisa ditarik sebelum jatuh tempo.

<figure><img src="../.gitbook/assets/en-lock2-records-2026-12.png" alt=""><figcaption><p>Setelah dibuat, lihat di "Riwayat kunci saya"</p></figcaption></figure>

## FAQ

### Q: Yang dikunci token atau BNB?

**A:** Yang dikunci adalah token LP. Token LP mewakili porsi Anda di pool; menguncinya sama dengan mengunci likuiditas dalam proporsi tersebut.

### Q: Apakah lock likuiditas memengaruhi trading pengguna?

**A:** Tidak. Pengguna tetap bisa jual-beli normal; proyek hanya tidak bisa menarik bagian likuiditas yang dikunci sebelum jatuh tempo.

### Q: Apakah bisa membuka lebih awal?

**A:** Tidak. Waktu buka tertulis di kontrak; sebelum jatuh tempo tidak bisa diambil lebih awal.

### Q: Apakah waktu kunci bisa diubah?

**A:** Bisa diperpanjang, tidak bisa dimajukan. Di "Riwayat kunci saya" klik "Tambah durasi kunci".

### Q: Mengapa alamat LP tidak bisa diuraikan?

**A:** Pastikan DEX yang dipilih benar, dua alamat token benar, dan pasangan tersebut memang pernah dibuatkan likuiditas di DEX itu. Jika gagal, Anda juga bisa mengisi alamat token LP secara manual.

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
