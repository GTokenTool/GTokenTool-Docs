---
description: Menjual posisi pump.fun dari beberapa dompet secara bundling dalam blok yang sama.
---

# Pump: jual sekali klik

"Jual massal banyak dompet" bisa menempatkan penjualan dari sekitar 34 alamat ke dalam satu eksekusi bundling, agar distribusi terkonsentrasi dalam satu blok. Halaman menampilkan biaya layanan **0,005 SOL per dompet** (anggota 0,001 SOL). Mengenai siapa yang membayar tip Jito/bribe, penjelasan biaya di formulir dan pengantar/panduan halaman tidak sepenuhnya sama; ikuti tampilan halaman sebelum mengirim (lihat langkah dan FAQ).

## Tutorial video

{% embed url="https://youtu.be/-DFzeK39Wek" %}

## Persiapan

1. Komputer atau ponsel dengan dompet Solana terpasang ([Cara memasang dompet Phantom](../auxiliary-tutorial/phantom-wallet-installation.md)).
2. Alamat kontrak token yang akan dijual, dan dompet yang memegang token tersebut.
3. Setiap dompet yang ikut menjual menyisakan sedikit SOL untuk biaya jaringan; biaya layanan menurut halaman dipotong sekaligus dari dompet pertama.
4. **Biaya (mengikuti tampilan halaman)**: biaya layanan **0,005 SOL per dompet** (anggota 0,001 SOL); tingkat tip bribe default **0,0001** / cepat **0,0003** / sangat cepat **0,0008** SOL, bisa kustom. Batas alamat per sesi menurut panduan maksimal **34**.

## Langkah operasi

### 1. Buka halaman jual massal banyak dompet

Buka: [https://sol.gtokentool.com/zh-CN/pump/pumpSell](https://sol.gtokentool.com/zh-CN/pump/pumpSell)

Judul halaman "Jual massal banyak dompet". Klik **Connect** dan pastikan **Solana Mainnet**. Halaman ini tidak memiliki dropdown DEX / jenis pool; PUMP / SEL di bar atas adalah label statis.

<figure><img src="../../.gitbook/assets/en-solpump-pump-sell-01-full.png" alt="Halaman jual massal banyak dompet sebelum terhubung"><figcaption><p>Seluruh halaman sebelum terhubung: alamat token, daftar dompet, dan tip akselerasi; tombol operasi Connect</p></figcaption></figure>

### 2. Masukkan alamat token

Di "01 Alamat token", isi token yang akan dijual sesuai placeholder "Pilih atau masukkan alamat token".

<figure><img src="../../.gitbook/assets/en-solpump-pump-sell-02-token-empty.png" alt="Input alamat token kosong"><figcaption><p>Pilih atau masukkan token yang akan dijual di alamat token</p></figcaption></figure>

### 3. Impor dompet penjual

Di "02 Daftar dompet" klik "Impor dompet". Bisa juga memakai "Muat ulang dompet", "Hapus semua", "Transfer", "Kumpulkan". Status kosong: belum ada dompet diimpor, klik "Impor dompet" untuk menambah. Kolom tabel: #, alamat, saldo SOL, operasi.

{% hint style="warning" %}
Lakukan hanya di pintu impor halaman resmi; jangan kirim private key ke orang lain atau menempelnya di chat. Setelah impor, disarankan klik "Muat ulang dompet" untuk memeriksa saldo sebelum lanjut.
{% endhint %}

<figure><img src="../../.gitbook/assets/en-solpump-pump-sell-03-wallets-empty.png" alt="Status kosong daftar dompet"><figcaption><p>Jika daftar dompet kosong, klik "Impor dompet" untuk menambah; tersedia muat ulang, hapus semua, transfer, kumpulkan</p></figcaption></figure>

### 4. Periksa biaya dan atur tip bribe

Penjelasan biaya di daftar dompet:

* Biaya layanan: 0,005 SOL per dompet (anggota 0,001 SOL), biaya seluruh dompet dipotong sekaligus dari **dompet pertama**.
* Tip bribe: hanya dipotong sekali per pengiriman, tidak bergantung jumlah dompet; penjelasan juga menyebut dipotong dari **dompet pertama**.
* Biaya jaringan: dipotong per transaksi, dari dompet yang mengirim transaksi tersebut.

Di "03 Tip akselerasi" pilih **Default 0,0001** / **Cepat 0,0003** / **Sangat cepat 0,0008**, atau isi tip kustom. Sebelum terhubung tombol bawah **Connect**; setelah terhubung dan mencentang dompet, jalankan penjualan sesuai tombol halaman dan konfirmasi di dompet (tutorial ini tidak menyertakan tangkapan hasil berhasil).

Pengantar halaman dan baris "Pihak yang menanggung biaya" di panduan juga menulis: alamat pertama membayar biaya layanan, **alamat terakhir membayar tip Jito**. Ini berbeda dari formulir yang menyebut "tip bribe juga dipotong dari dompet pertama". Baca kedua penjelasan dan ikuti teks aktual halaman sebelum mengirim.

<figure><img src="../../.gitbook/assets/en-solpump-pump-sell-04-tip-fees.png" alt="Penjelasan biaya dan tip akselerasi"><figcaption><p>Periksa biaya layanan, tip bribe, dan biaya jaringan, lalu pilih tingkat tip akselerasi</p></figcaption></figure>

## Hasil dan catatan

* Jual bundling bertujuan agar banyak order jual berbagi harga sebelum penjualan yang sama; tetap transaksi on-chain nyata, uji dengan nominal kecil dulu.
* Pastikan dompet pertama punya SOL cukup untuk biaya layanan (dan tip bribe yang ditulis formulir, jika dipotong menurut penjelasan tersebut).
* Setiap dompet tetap harus menyisakan SOL untuk biaya jaringan.
* Halaman tidak memiliki dropdown DEX; jika token sudah tidak berada di kurva bonding pump.fun, pastikan dulu alat ini masih berlaku.

## FAQ

### Q: Mengapa menjual secara bundling, bukan satu per satu?

**A:** Di kurva bonding, setiap penjualan menekan harga, sehingga menjual berurutan semakin buruk; jual bundling bertujuan membuat banyak order jual dieksekusi terkonsentrasi.

### Q: Siapa yang membayar biaya layanan dan tip?

**A:** Kotak biaya formulir menulis: biaya layanan dan tip bribe dipotong dari dompet pertama; biaya jaringan dibayar dompet yang mengirim transaksi. Pengantar dan panduan halaman juga menulis "alamat terakhir membayar tip Jito". Jika berbeda, ikuti tampilan halaman sebelum mengirim dan pastikan dompet terkait punya SOL cukup.

### Q: Berapa maksimal alamat?

**A:** Panduan halaman menulis maksimal 34 eksekusi bundling.

### Q: Apakah setiap dompet harus punya SOL?

**A:** Ya. Setiap alamat memakai saldo sendiri untuk biaya jaringan, meskipun biaya layanan ditanggung alamat pertama.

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
