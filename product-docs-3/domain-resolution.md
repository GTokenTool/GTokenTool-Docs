---
description: Beli domain di GoDaddy dan arahkan CNAME ke GTokenTool.
icon: globe
---

# Tutorial resolusi domain

## Beli domain di GoDaddy

### 1. Buka GoDaddy dan buat akun

[Ke GoDaddy](https://www.godaddy.com/id-id)

![Beranda GoDaddy Bahasa Indonesia dan pencarian domain](.gitbook/assets/domain-godaddy-home-id.png)

Beranda GoDaddy（Indonesia - Bahasa Indonesia）. Navigasi: Domain, Situs Web, Email, Hosting. Placeholder: “Ketik domain yang Anda inginkan”. Tombol: **Cari Domain**. Kanan atas: **Masuk**.

### 2. Periksa footer beranda（bahasa dan tautan hukum）

Footer publik saat ini menampilkan pemilih bahasa/mata uang dan tautan hukum. **Logo metode pembayaran tidak muncul** di footer publik（atau keranjang tanpa akun）. Jangan gulir mencari ikon pembayaran yang sudah tidak ada.

![Footer beranda GoDaddy（Bahasa Indonesia）](.gitbook/assets/domain-godaddy-footer-id.png)

Footer（Bahasa Indonesia）: “Indonesia - Bahasa Indonesia”, USD $, Legal, Kebijakan Privasi, Cookie, “Jangan jual informasi pribadi saya.” Tidak ada logo metode pembayaran.

### 3. Cari domain yang diinginkan

Ketik nama di kotak pencarian. Contoh di bawah hanya nama dummy untuk tutorial.

![Hasil pencarian domain GoDaddy（Bahasa Indonesia）](.gitbook/assets/domain-godaddy-search-id.png)

Pencarian nama domain（Bahasa Indonesia）. Tab: HASIL, RIWAYAT, FAVORIT, DOMAIN PREMIUM. “NAMA BESAR”, **Tambahkan ke Keranjang**. Harga di layar mengikuti penawaran live GoDaddy.

### 4. Buka keranjang

Setelah memilih domain, buka keranjang. Keranjang publik bisa dilihat tanpa masuk. **Berhenti sebelum pembayaran.**

![Keranjang GoDaddy（UI bahasa Inggris）](.gitbook/assets/domain-godaddy-cart-en.png)

Cuplikan keranjang publik berbahasa Inggris（Your Cart, Ready for Checkout）. Form pembayaran/kartu tidak dibuka. Keranjang juga tanpa logo metode pembayaran.

### 5. Selesaikan pembayaran di GoDaddy

Jika siap, lanjutkan checkout di GoDaddy dan bayar di sana. Tutorial ini tidak memandu entri kartu atau pembelian selesai.

## Arahkan domain ke GTokenTool

### 1. Produk Saya dan DNS memerlukan masuk

Membuka [Produk Saya](https://account.godaddy.com/products?go_redirect=disabled) tanpa akun menuju halaman masuk. **Produk Saya, editor DNS, tambah CNAME, dan simpan rekaman tidak dapat ditampilkan tanpa akun GoDaddy.** Jangan mengarang UI tersebut.

![Dinding masuk GoDaddy（Produk Saya）](.gitbook/assets/domain-godaddy-login-wall.png)

Sign In to Your Account - GoDaddy（Inggris）. Hanya mengonfirmasi dinding masuk — UI DNS tidak dibuka.

Setelah masuk dengan akun Anda: **My Products** → pilih domain → **DNS** → **Add New Record**.

### 2. Tambah CNAME（setelah masuk）

Di halaman DNS（wajib masuk）:

* **Type:** CNAME
* **Name:** `ido`
* **Value:** `dns.gtokentool.com`
* Simpan rekaman.

### 3. Konsol GTokenTool — pengaturan domain

Di konsol GTokenTool, buka pengaturan domain, masukkan `ido.domain-anda`, lalu konfirmasi. **Langkah konsol ini juga perlu sesi masuk/wallet di situs produk**, jadi tidak ada cuplikan publik.

### 4. Resolusi selesai

Domain baru dibeli bisa butuh sekitar satu jam untuk aktif（sering \~10 menit）. Setelah aktif, buka `ido.domain-anda` untuk situs IDO. Jika lebih dari satu jam masih gagal, hubungi dukungan.

### Terhubung dengan GTokenTool

* **💬 Komunitas Telegram**: [Gabung grup resmi](https://t.me/gtokentool)
* **🐦 X (Twitter)**: [Ikuti kabar terbaru](https://x.com/gtokentool)
* **📚 Dokumentasi**: [Baca docs](https://docs.gtokentool.com/id)
* **💻 Sumber terbuka**: [GitHub](https://github.com/Gtokentool/docs/blob/master/SUMMARY.md)
* **📺 Tutorial video**: [YouTube](https://www.youtube.com/@GTokenTool)

> ⚠️ Pengungkapan risiko
>
> GTokenTool dapat mengubah, memodifikasi, atau menarik pemberitahuan ini kapan saja, atas kebijakan sendiri dan untuk alasan apa pun, tanpa pemberitahuan sebelumnya.
>
> Informasi di atas hanya untuk referensi. GTokenTool tidak merekomendasikan atau menjamin aset virtual, produk, atau promosi apa pun di platform ini. Harga aset virtual sangat volatil, dan trading membawa risiko besar. **Berinvestasilah dengan hati-hati.**
