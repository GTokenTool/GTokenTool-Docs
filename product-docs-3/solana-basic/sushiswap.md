---
description: Menambah atau menghapus likuiditas di SushiSwap, termasuk memilih pasangan, fee, otorisasi, dan menarik pool.
---

# SushiSwap: tambah / hapus likuiditas

SushiSwap adalah bursa terdesentralisasi berbasis automated market maker (AMM); halaman Pools menjadi satu pintu untuk menambah dan menarik likuiditas. Artikel ini mengikuti alur posisi bergaya V2 dari awal sampai selesai.

## Persiapan

1. Satu dompet EVM ([Cara memasang dompet MetaMask](https://docs.gtokentool.com/fu-zhu-xin-xi/metamask-installation)).
2. Siapkan koin native di dompet untuk gas, serta dua token yang akan ditambahkan ke pool.
3. Pastikan jaringan dan pasangan trading. SushiSwap tersedia di banyak chain; salah jaringan membuat pool tidak ditemukan.
4. Alamat kontrak token dan koin base pool; hindari token palsu dengan nama sama.

## Langkah operasi

### 1. Buka Pools dan hubungkan dompet

Buka [https://www.sushi.com/pools](https://www.sushi.com/pools), klik `Create Position`, lalu hubungkan dompet.

<figure><img src="../.gitbook/assets/en-solb-sushi-pools-page.png" alt=""><figcaption><p>Buka Pools SushiSwap</p></figcaption></figure>

### 2. Pilih jaringan dan pasangan

Pastikan jaringan di kanan atas benar, lalu pilih dua token yang akan diberi likuiditas.

<figure><img src="../.gitbook/assets/en-solb-sushi-network-and-pair.png" alt=""><figcaption><p>Pilih jaringan dan pasangan</p></figcaption></figure>

### 3. Pilih fee dan rentang harga

Pilih fee sesuai jenis aset, lalu atur rentang harga.

<figure><img src="../.gitbook/assets/en-solb-sushi-fee-tier-and-range.png" alt=""><figcaption><p>Pilih fee dan rentang</p></figcaption></figure>

### 4. Masukkan jumlah likuiditas dan otorisasi

Isi jumlah kedua sisi dan selesaikan otorisasi sesuai petunjuk halaman.

<figure><img src="../.gitbook/assets/en-solb-sushi-amounts-and-approve.png" alt=""><figcaption><p>Masukkan jumlah dan otorisasi</p></figcaption></figure>

### 5. Pratinjau dan konfirmasi

Klik `Preview` untuk melihat rincian.

<figure><img src="../.gitbook/assets/en-solb-sushi-preview-button.png" alt=""><figcaption><p>Pratinjau</p></figcaption></figure>

Setelah yakin, klik `Add Liquidity` dan konfirmasi transaksi di dompet. Setelah selesai, token LP masuk ke dompet Anda.

<figure><img src="../.gitbook/assets/en-solb-sushi-preview-summary.png" alt=""><figcaption><p>Tambah likuiditas</p></figcaption></figure>

### 6. Menarik likuiditas

Klik `Pools` → `My Positions`, temukan posisi dan buka.

<figure><img src="../.gitbook/assets/en-solb-sushi-positions-panel.png" alt=""><figcaption><p>Posisi saya</p></figcaption></figure>

<figure><img src="../.gitbook/assets/en-solb-sushi-position-details.png" alt=""><figcaption><p>Detail posisi</p></figcaption></figure>

Klik `Decrease Liquidity`.

<figure><img src="../.gitbook/assets/en-solb-sushi-remove-form.png" alt=""><figcaption><p>Kurangi likuiditas</p></figcaption></figure>

Isi jumlah yang ditarik, klik `Remove`, lalu konfirmasi di dompet.

<figure><img src="../.gitbook/assets/en-solb-sushi-remove-max.png" alt=""><figcaption><p>Konfirmasi penarikan</p></figcaption></figure>

## Hasil dan catatan

* Setelah berhasil menambah pool, Anda memperoleh token LP dan mendapat bagian biaya transaksi pasangan tersebut.
* Penarikan pool hanya mengambil bagian Anda dan tidak bisa menarik likuiditas orang lain.
* Penambahan atau penarikan pool pertama umumnya memerlukan otorisasi; setelah itu biasanya tidak perlu berulang.
* Token dengan pajak transfer, dividen, atau callback harus ditambahkan dengan cara V2, bukan posisi rentang V3.
* Setiap langkah memerlukan gas; periksa jaringan dan alamat kontrak sebelum mengirim.

## FAQ

### Q: Chain mana yang didukung SushiSwap?

**A:** SushiSwap tersedia di banyak chain EVM. Sebelum menambah likuiditas, pastikan jaringan di kanan atas sama dengan chain token Anda.

### Q: Apakah jumlah yang kembali sama dengan saat disetor?

**A:** Tidak sama. Kedua token diambil sesuai rasio saat itu; jumlahnya berubah mengikuti harga dan pendapatan biaya, dan bisa terjadi impermanent loss.

### Q: Apakah bisa menarik kapan saja setelah menambah pool?

**A:** Bisa; penarikan pool tidak dikenakan biaya platform, hanya gas.

### Q: Mengapa posisi saya tidak ditemukan?

**A:** Pastikan alamat dompet, jaringan, dan halaman Pools sudah benar; salah jaringan atau salah dompet membuat posisi tidak terlihat.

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
