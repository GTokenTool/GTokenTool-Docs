---
description: Membeli di kurva bonding pump.fun, memicu migrasi ke PumpSwap, lalu melanjutkan pembelian dari pool baru dalam Jito Bundle yang sama.
---

# Pump: migrasi dan beli

"Pump migrasi dan beli" membeli di kurva bonding pump.fun yang sudah selesai, memicu migrasi ke PumpSwap, lalu melanjutkan pembelian dari pool baru dalam Jito Bundle yang sama. Pasar internal dan pasar luar memakai dua tabel dompet terpisah. Peringatan kuning menjelaskan batas alamat dan pihak pembayar. Sebelum terhubung operasi utama **Connect**; tombol "Hasil simulasi transaksi" dan "Bundling buy" tidak muncul (teks tersebut ada di bilah kuning dan panduan). Biaya bawah halaman **0,005 SOL** (satuan); panduan menulis biaya layanan dihitung dari jumlah seluruh dompet, dibayar lunas oleh dompet pasar luar pertama. Formulir kosong tidak memiliki pemilih DEX / PumpFun.

## Persiapan

1. Komputer atau ponsel dengan dompet Solana terpasang ([Cara memasang dompet Phantom](../auxiliary-tutorial/phantom-wallet-installation.md)).
2. Alamat kontrak token yang sudah berada di kurva bonding dan siap dimigrasikan.
3. Dompet pembeli pasar internal dan pasar luar, serta nominal beli masing-masing; dompet pasar luar pertama harus bisa membayar tip Jito dan biaya layanan, serta menandatangani dan memulai migrasi.
4. **Biaya dan batas**:
   * Teks bilah kuning: pasar internal maksimal **12** dompet; batas pasar luar berkurang sesuai jumlah pasar internal (pasar internal 1–4 / 5–8 / 9–12 menghasilkan **6 / 4 / 2**). Tip Jito dan biaya layanan **0,005 SOL / dompet** dibayar oleh **dompet pasar luar pertama**; setiap dompet tetap menyiapkan nominal beli dan biaya jaringan.
   * Panduan: biaya layanan **0,005 SOL × jumlah seluruh dompet (pasar internal + pasar luar, VIP 0,001)**, dibayar lunas dompet pasar luar pertama dalam transaksi migrasi; Fee di bawah halaman adalah satuan.
   * Tingkat tip bribe **0,0001 / 0,0003 / 0,0008** SOL.

## Langkah operasi

### 1. Buka halaman Pump migrasi dan beli

Buka: [https://sol.gtokentool.com/zh-CN/pump/pumpMigrationAndBuy](https://sol.gtokentool.com/zh-CN/pump/pumpMigrationAndBuy)

Judul halaman "Pump migrasi dan beli". Sebelum terhubung terlihat **Connect**.

<figure><img src="https://content.gitbook.com/content/aUD1j15UCzdjC6ftyzSr/blobs/q6ESS53AShMsxehPNxs6/pump-migrate-01-full.png" alt="Halaman migrasi dan beli sebelum terhubung"><figcaption><p>Seluruh halaman sebelum terhubung: token beli, dompet pasar internal/luar, tip akselerasi, dan penjelasan bilah kuning; operasi utama Connect</p></figcaption></figure>

### 2. Masukkan token beli

Di "01 Token beli" isi alamat token. Formulir kosong halaman ini tidak memiliki pemilih DEX / PumpFun (alat ditujukan untuk Pump).

<figure><img src="https://content.gitbook.com/content/aUD1j15UCzdjC6ftyzSr/blobs/SOC15a3nKVHsGhVXB84q/pump-migrate-02-token-dex.png" alt="Input token beli kosong"><figcaption><p>Isi token yang akan dimigrasikan dan dibeli; tanpa dropdown DEX</p></figcaption></figure>

### 3. Konfigurasi dompet pembeli pasar internal

Di "02 Pengaturan dompet pembeli pasar internal" klik "Impor dompet" dan isi jumlah beli. Status kosong: belum ada dompet diimpor, klik "Impor dompet" untuk menambah. Bisa juga memakai muat ulang, hapus semua, transfer, kumpulkan.

<figure><img src="https://content.gitbook.com/content/aUD1j15UCzdjC6ftyzSr/blobs/KK5qDgU7d32iCCQTSHF6/pump-migrate-03-inner-empty.png" alt="Tabel dompet pembeli pasar internal kosong"><figcaption><p>Jika daftar dompet pasar internal kosong, impor dompet dan isi jumlah beli; batas lihat bilah kuning</p></figcaption></figure>

### 4. Konfigurasi dompet pembeli pasar luar

Di "03 Pengaturan dompet pembeli pasar luar" impor dompet dan isi jumlah beli dengan cara sama. Dompet pasar luar pertama akan membayar biaya layanan dan tip Jito, serta menandatangani dan memulai migrasi.

{% hint style="warning" %}
Pastikan dompet pasar luar pertama punya SOL cukup. Private key hanya diimpor di halaman resmi, jangan kirim ke orang lain.
{% endhint %}

<figure><img src="https://content.gitbook.com/content/aUD1j15UCzdjC6ftyzSr/blobs/bR9piXaiQ3FrEayj6A89/pump-migrate-04-outer-empty.png" alt="Tabel dompet pembeli pasar luar kosong"><figcaption><p>Daftar dompet pasar luar; dompet pasar luar pertama menanggung biaya layanan, tip, dan memulai migrasi</p></figcaption></figure>

### 5. Baca bilah kuning, atur tip

Di "04 Tip akselerasi" pilih tingkat. Baca penjelasan kuning secara lengkap (poin asli): pembelian pasar internal, migrasi, dan pembelian pasar luar ditandatangani ke dalam Jito Bundle yang sama, dieksekusi berurutan, seluruh paket on-chain bersama atau gagal bersama; pasar internal maksimal 12; pasar luar 6/4/2 tergantung jumlah pasar internal; tip Jito dan biaya layanan 0,005 SOL/dompet dibayar dompet pasar luar pertama; "Hasil simulasi transaksi" hanya mensimulasikan seluruh paket, tidak menyiarkan transaksi.

<figure><img src="https://content.gitbook.com/content/aUD1j15UCzdjC6ftyzSr/blobs/x2DxS1SRfSJoWYHV1CYT/pump-migrate-05-tip.png" alt="Tip akselerasi dan penjelasan kuning"><figcaption><p>Tingkat tip bribe serta penjelasan kuning tentang batas alamat dan pihak pembayar</p></figcaption></figure>

### 6. Setelah terhubung, simulasi dan bundling buy

Sebelum terhubung, operasi utama formulir adalah **Connect** yang belum diklik; "Hasil simulasi transaksi" atau "Bundling buy" tidak ditampilkan. Panduan "Cara melakukan" menulis: klik "Hasil simulasi transaksi" untuk simulasi seluruh paket di mainnet (tanpa siaran), setelah yakin klik "Bundling buy". Setelah dompet terhubung, operasikan sesuai tombol yang benar-benar muncul di layar dan konfirmasi di dompet. Biaya bawah halaman **0,005 SOL** (satuan).

<figure><img src="https://content.gitbook.com/content/aUD1j15UCzdjC6ftyzSr/blobs/WUJEkgLq9MaV8PWBqzL9/pump-migrate-06-actions.png" alt="Connect dan biaya sebelum terhubung"><figcaption><p>Sebelum terhubung hanya terlihat Connect dan biaya 0,005 SOL; tombol simulasi/bundling buy mengikuti tampilan halaman setelah terhubung</p></figcaption></figure>

## Hasil dan catatan

* Pembelian pasar internal → migrasi → pembelian pasar luar dalam satu Bundle, berhasil atau gagal semua.
* Batas alamat dan pihak pembayar mengikuti bilah kuning; Fee di bawah halaman adalah satuan, total mengikuti rumus panduan.
* Sebelum terhubung, tombol "Hasil simulasi transaksi" dan "Bundling buy" tidak muncul.
* Tutorial ini tidak menampilkan hasil yang sudah ditandatangani atau dikirim.

## FAQ

### Q: Berapa maksimal dompet pasar internal dan pasar luar?

**A:** Bilah kuning: pasar internal maksimal 12; pasar luar 6 / 4 / 2 saat pasar internal 1–4 / 5–8 / 9–12.

### Q: Siapa membayar biaya layanan dan bagaimana menghitungnya?

**A:** Bilah kuning: tip Jito dan biaya layanan 0,005 SOL/dompet dibayar dompet pasar luar pertama. Panduan: 0,005 SOL × jumlah seluruh dompet (pasar internal + pasar luar, VIP 0,001), dibayar lunas sekali dalam transaksi migrasi; Fee bawah adalah satuan.

### Q: Mengapa "Hasil simulasi transaksi" tidak terlihat?

**A:** Sebelum dompet terhubung formulir hanya menampilkan Connect. Teks simulasi dan bundling buy ada di bilah kuning/panduan; setelah terhubung, operasikan sesuai tombol aktual halaman.

### Q: Apakah ada pilihan DEX?

**A:** Formulir kosong tidak memiliki pemilih DEX / PumpFun.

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
