---
description: "Membuat token di chain EVM mana pun: bytecode langsung di-deploy oleh dompet, cocok untuk chain baru dan chain jarang yang belum terhubung ke situs utama"
---

# Membuat token di chain apa pun

Halaman pembuatan situs utama hanya terhubung ke jaringan umum. Jika chain tujuan tidak ada di daftar situs utama, gunakan [token.gtokentool.com](https://token.gtokentool.com/): tanpa melewati kontrak platform, bytecode langsung diserahkan ke dompet Anda, dan semua chain EVM yang bisa dipilih dompet bisa dipakai.

## Perbedaan dengan halaman pembuatan situs utama

| | Membuat token di chain apa pun | Halaman pembuatan situs utama |
| --- | --- | --- |
| Jaringan yang didukung | Chain EVM apa pun yang bisa dipilih dompet | Chain umum yang sudah terhubung ke situs utama |
| Mode token | Token standar, token pajak murni | 7 jenis token |
| Cara deploy | Bytecode langsung di-deploy dompet | Deploy lewat halaman platform |
| Cocok untuk | Chain baru, chain jarang, jaringan uji | Proyek umum di chain populer |

## Persiapan

1. Satu dompet EVM, dan tambahkan RPC serta chainId jaringan tujuan di dompet.
2. Koin native jaringan tujuan untuk membayar biaya deploy dan gas on-chain. FEE di bagian atas halaman menampilkan biaya deploy kali ini setelah dompet terhubung.
3. Informasi token: nama, simbol, desimal (default 18), total supply, dan alamat admin.

## Langkah operasi

### 1. Buka halaman dan hubungkan dompet

Buka [token.gtokentool.com](https://token.gtokentool.com/), klik "Hubungkan dompet" di kanan atas, lalu pilih jaringan yang ingin dipakai di dompet. "Jaringan saat ini" di bagian atas halaman akan menampilkan jaringan dompet.
<figure><img src="../.gitbook/assets/en-any-connect-2026-12.png" alt=""><figcaption><p>Setelah dompet terhubung, alamat tampil di atas; FEE dan jaringan saat ini ada di atas area pembuatan</p></figcaption></figure>


### 2. Pilih mode token

- **Token standar**: hanya nama, simbol, desimal, total supply, dan pemilik — kontrak bersih.
- **Token pajak murni**: menambahkan pajak marketing, pajak burn, dan dompet marketing di atas token standar.
<figure><img src="../.gitbook/assets/en-any-mode-2026-12.png" alt=""><figcaption><p>Memilih "Token pajak murni" memunculkan pajak marketing, pajak burn, dan dompet marketing</p></figcaption></figure>


### 3. Isi informasi token

Isi nama token, simbol, desimal, total supply, dan alamat admin secara berurutan. Jika memilih token pajak murni, isi juga pajak marketing, pajak burn, dan dompet marketing penerima pajak.

"Parameter open source" tertutup secara default; buka dan isi jika ingin mengaturnya sekaligus.
<figure><img src="../.gitbook/assets/en-any-form-2026-12.png" alt=""><figcaption><p>Isi nama token, simbol, desimal, total supply, dan alamat admin</p></figcaption></figure>


### 4. Periksa biaya lalu deploy

Halaman menampilkan biaya deploy kali ini di area FEE; gas on-chain dibayar terpisah. Setelah memastikan informasi, klik "Buat token", periksa jaringan dan nominal di popup dompet, lalu konfirmasi transaksi.
<figure><img src="../.gitbook/assets/en-any-tools-2026-12.png" alt=""><figcaption><p>Setelah deploy, kepemilikan kontrak bisa dilepas di "Alat token"</p></figcaption></figure>


## Setelah deploy selesai

1. Salin alamat kontrak dan cek nama serta total supply token di block explorer jaringan tujuan.
2. Di dompet, buka "Impor token" dan tempel alamat kontrak agar saldo tampil.
3. Jika ingin ikon tampil di alat harga, ajukan data sesuai [Cara menambahkan logo token](../dai-bi-zen-me-shang-tou-xiang-logo.md).
4. Masukkan alamat token di "Alat token" bagian bawah halaman untuk melepas kepemilikan kontrak tersebut.
5. Untuk trading, buat likuiditas lebih dulu; lihat [Likuiditas dan pembuatan pool](../evm/liquidity/README.md).

## Hasil dan catatan

* Deploy selesai jika halaman memberi transaksi dan alamat kontrak bisa dicari di block explorer jaringan tujuan.
* FEE adalah biaya deploy platform; gas on-chain dipungut terpisah oleh jaringan. FEE di setiap chain mengikuti tampilan halaman.
* Nama, simbol, desimal, dan total supply tidak bisa diubah setelah ditulis ke kontrak.
* Pelepasan kepemilikan tidak bisa dibatalkan; lakukan setelah yakin tidak akan mengubah apa pun lagi.
* Menerbitkan token hanyalah langkah pertama; sebelum trading, Anda tetap perlu membuat pool dan menambah likuiditas.

## FAQ

### Q: Chain mana saja yang bisa dipakai?

Semua jaringan EVM yang bisa ditambahkan dan dipilih dompet, termasuk chain baru dan chain jarang yang belum terhubung ke situs utama. Chain non-EVM (Solana, TON, Sui, Tron) tidak ada di halaman ini; gunakan situs masing-masing.

### Q: Apa bedanya dengan halaman pembuatan situs utama?

Situs utama disusun berdasarkan jaringan yang sudah terhubung dan 7 jenis token, dengan deploy dilakukan lewat halaman platform. Halaman chain apa pun hanya punya dua mode — token standar dan token pajak murni — dan bytecode langsung di-deploy dompet, sehingga lebih cocok untuk chain baru.

### Q: Berapa biayanya?

Area FEE di halaman menampilkan biaya deploy kali ini setelah dompet terhubung; gas on-chain dipungut jaringan dan dihitung terpisah.

### Q: Setelah deploy, apakah nama atau total supply bisa diubah?

Tidak. Nama, simbol, desimal, dan total supply tidak bisa diubah setelah ditulis ke kontrak — pastikan sebelum mengirim.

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
