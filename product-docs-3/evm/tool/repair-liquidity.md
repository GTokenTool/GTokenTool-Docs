---
description: Masukkan total cadangan target; kontrak hanya menambah selisihnya untuk mengembalikan pool V2 ke target.
---

# Perbaiki likuiditas: menyesuaikan pool V2 ke cadangan target

Perbaiki likuiditas tidak mengisi "berapa yang mau ditambah", melainkan "berapa total yang seharusnya ada di pool". Kontrak membaca cadangan on-chain sekali, hanya menambah selisih "target − saat ini", dan LP lebihnya dicetak ke dompet saat ini; target yang lebih kecil dari cadangan saat ini akan langsung di-revert.

## Persiapan

1. Buka alat perbaiki likuiditas: [https://www.gtokentool.com/tool/liquidity?chainId=56](https://www.gtokentool.com/tool/liquidity?chainId=56), pilih jaringan pool di bar atas.
2. Siapkan alamat token dan pastikan factory serta mata uang sisi lain pool: `Factory V2` bisa dipilih PancakeSwap V2 / FistSwap, `Mata uang` bisa dipilih BNB (koin native), USDT, USD1, BUSD, U, DOGE, FIST.
3. Siapkan **token kedua sisi** (bagian selisih) dan gas di dompet; sisi koin native dibayar dengan `msg.value`, sisi token akan otorisasi otomatis sebelum transaksi dengan alokasi sesuai selisih kali ini.

## Langkah operasi

### 1. Pilih factory, mata uang, isi alamat token dan cadangan target

Pilih `Factory V2` dan `Mata uang (sisi lain pool)` lebih dulu, lalu isi alamat token lain di pool di "Alamat token (ERC-20)". Setelah diisi, di bawah kotak muncul nama, simbol, dan desimal token — alamat yang salah langsung terlihat.

Dua kolom `Cadangan target` diisi **total akhir** pool, bukan jumlah yang ditambahkan kali ini; "Saat ini …" di bawah kotak input adalah cadangan on-chain yang ada. Setelah diisi, klik `Baca pool dan hitung selisih` — langkah ini harus diklik lagi agar "Rincian perhitungan" di bawah menyegarkan sesuai target baru.

<figure><img src="../../.gitbook/assets/en-tool-fix-form.png" alt=""><figcaption><p>Pilih factory dan mata uang, isi total cadangan target</p></figcaption></figure>

### 2. Periksa rincian perhitungan

"Rincian perhitungan" mengunci selisih di sini: alamat pasangan, cadangan saat ini, cadangan target, jumlah yang perlu ditambah kali ini, perkiraan LP yang diperoleh, dan harga (harga tidak berubah jika rasio target dan saat ini hampir sama). Selisih berasal dari `calculateTokenAmount` on-chain; halaman juga menghitung sekali secara lokal sebagai pembanding, dan jika keduanya berbeda halaman akan meminta Anda memeriksa dulu dan tidak melanjutkan.

<figure><img src="../../.gitbook/assets/en-tool-fix-calc.png" alt=""><figcaption><p>Ringkasan cadangan saat ini, target, dan tambahan kali ini</p></figcaption></figure>

### 3. Eksekusi perbaikan likuiditas

Kartu "Eksekusi" menampilkan saldo kedua sisi; baris yang saldonya kurang ditandai merah. Klik `Eksekusi perbaikan likuiditas`, lalu ikuti progresnya: langkah 1 otorisasi token ke kontrak perbaikan, jika sisi lain juga token langkah 2 otorisasi mata uang, terakhir kirim transaksi perbaikan likuiditas. Sisi koin native dibayar dengan `msg.value`, tanpa otorisasi.

<figure><img src="../../.gitbook/assets/en-tool-fix-exec.png" alt=""><figcaption><p>Saldo kurang ditandai merah agar tidak gagal setelah diklik</p></figcaption></figure>

## Hasil dan catatan

* Setelah berhasil, halaman menampilkan "Perbaikan berhasil" dan hash transaksi, lalu otomatis membaca ulang pool; "Cadangan saat ini" yang baru seharusnya sama dengan target.
* `Perkiraan LP yang diperoleh` adalah estimasi; jumlah aktual dipengaruhi potongan biaya, ikuti penerimaan transaksi dan saldo LP.
* Target harus lebih besar dari cadangan saat ini, jika tidak kontrak akan revert; jika hanya ingin memeriksa pool, baca tanpa mengisi target dan selisih tidak dihitung.
* Rasio kedua sisi harus diisi pada harga yang sama; rasio yang miring berarti Anda sendiri menggeser harga.
* Chain yang belum men-deploy kontrak perbaikan akan menampilkan "Chain saat ini belum men-deploy kontrak perbaiki likuiditas"; pindah ke chain yang didukung lalu operasikan.

## FAQ

### Q: Apakah cadangan target adalah jumlah yang ditambahkan?

**A:** Bukan. Yang diisi adalah total setelah pool diperbaiki; halaman menghitung sendiri selisih "target − saat ini".

### Q: Apakah perbaikan mengubah harga pool?

**A:** Kedua sisi ditambah dengan rasio yang sama, sehingga harga hampir tidak berubah; jika rasio target kedua sisi tidak sesuai harga pasar, itu berarti sengaja menggeser harga.

### Q: Apakah perlu menarik likuiditas lalu menambah lagi?

**A:** Tidak. Kontrak hanya menambah selisih dan langsung mencetak LP yang sesuai kepada Anda, menghemat dua langkah tarik lalu buat ulang.

### Q: Mengapa tombolnya abu-abu?

**A:** Pool belum terbaca, selisih belum dihitung, atau cadangan target lebih kecil dari cadangan saat ini. Perbaiki target lalu klik `Baca pool dan hitung selisih` lagi.

## Terhubung dengan GTokenTool

* **Komunitas Telegram**: [klik untuk masuk grup resmi](https://t.me/gtokentool)
* **Twitter (X)**: [ikuti kami untuk kabar terbaru](https://x.com/gtokentool)
* **Dokumentasi resmi**: [buka dokumentasi GitBook](https://docs.gtokentool.com/)
* **Kode open source**: [kunjungi repositori GitHub](https://github.com/GTokenTool/GTokenTool-Docs)
* **Tutorial video**: [berlangganan kanal YouTube](https://www.youtube.com/@GTokenTool)

> **Peringatan risiko dan penafian**
>
> GTokenTool berhak mengubah, memodifikasi, atau membatalkan pengumuman ini kapan saja dengan alasan apa pun tanpa pemberitahuan sebelumnya.
>
> Informasi di atas hanya untuk referensi. GTokenTool tidak merekomendasikan atau menjamin aset virtual, produk, atau promosi apa pun di platform ini. Harga aset virtual sangat fluktuatif, dan investasi serta perdagangan aset virtual mengandung risiko besar. **Berinvestasilah dengan hati-hati.**
