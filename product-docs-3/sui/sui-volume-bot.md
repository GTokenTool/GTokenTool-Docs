---
description: "Bot volume Sui: dompet massal otomatis membeli, menjual, dan membuat volume."
---

# Bot volume Sui

Bot volume Sui GTokenTool memakai dompet massal untuk otomatis membeli, menjual, atau membuat volume transaksi pada interval yang ditetapkan, mendukung mode pump, dump, dan volume trading. Impor dompet, pilih koin dasar dan token tujuan, atur parameter, lalu mulai.

Biaya layanan **0,02 SUI per transaksi on-chain**, gas jaringan terpisah.

## Tutorial video

{% embed url="https://www.youtube.com/watch?v=DC1uqo8N6UU" %}

## Persiapan

1. Satu komputer atau ponsel.
2. Pasang dompet Sui Wallet (kini Slush): [Tutorial memasang dan memakai dompet Sui Wallet](sui-wallet-qian-bao-an-zhuang-shi-yong-jiao-cheng.md).
3. Private key dompet yang akan melakukan transaksi massal.
4. Token yang diperlukan untuk transaksi massal.
5. SUI dan koin base pool cukup di dompet; jumlah kurang membuat transaksi gagal.

## Langkah operasi

### 1. Buka bot volume dan hubungkan dompet

Bot volume: [https://sui.gtokentool.com/zh-CN/market](https://sui.gtokentool.com/zh-CN/market)

Setelah masuk, pastikan jaringan "Mainnet" di kanan atas, klik "Hubungkan dompet"; disarankan Sui Wallet (Slush).

<figure><img src="../.gitbook/assets/en-sui3-sui-header.png" alt="Hubungkan dompet di kanan atas"><figcaption><p>Pastikan mainnet di kanan atas dan klik "Hubungkan dompet"</p></figcaption></figure>

### 2. Pilih pasangan token

<figure><img src="../.gitbook/assets/en-sui3-volume-pair.png" alt="Pasangan token"><figcaption><p>Pasangan token: koin dasar dan token tujuan</p></figcaption></figure>

**Koin dasar (koin nilai):** klik area koin dasar dan pilih SUI, USDC, atau USDT di popup:

<figure><img src="../.gitbook/assets/en-sui3-volume-base-token.png" alt="Pilih koin dasar"><figcaption><p>Koin dasar: SUI / USDC / USDT</p></figcaption></figure>

**Token tujuan:** klik area token tujuan, masukkan tipe token Sui lengkap di popup (format `0x…::module::SYMBOL`, misalnya `0x0eab…369c::echo::ECHO`), cari lalu pilih. Dompet harus terhubung untuk mencari token on-chain.

<figure><img src="../.gitbook/assets/en-sui3-volume-target-token.png" alt="Pilih token tujuan"><figcaption><p>Token tujuan: masukkan tipe token lengkap lalu cari</p></figcaption></figure>

### 3. Pilih mode dan atur parameter

* **Beli (pump):** harga target harus lebih tinggi dari harga saat ini; nominal adalah jumlah SUI yang dibelanjakan.
* **Jual (dump):** harga target harus lebih rendah dari harga saat ini; nominal adalah jumlah token yang dijual.
* **Volume trading:** beli dan jual acak, bisa mengatur probabilitas beli/jual, nominal, dan ambang minimum.

<figure><img src="../.gitbook/assets/en-sui3-volume-sell-mode.png" alt="Parameter mode jual"><figcaption><p>Parameter mode jual (dump)</p></figcaption></figure>

<figure><img src="../.gitbook/assets/en-sui3-volume-wash-mode.png" alt="Parameter mode volume"><figcaption><p>Parameter mode volume trading</p></figcaption></figure>

Penjelasan parameter eksekusi:

* **Interval eksekusi:** jeda detik antar pembelian atau penjualan.
* **Slippage:** kerugian maksimum yang bisa diterima per transaksi; untuk token yang baru terbit, naikkan secukupnya.
* **Pilih DEX:** pilih jenis pool yang sesuai, jika tidak transaksi bisa gagal.
* **GAS:** default sekitar 0,01 SUI, cepat sekitar 0,02 SUI, bisa kustom.
* **Pengaturan lanjutan:** multi-thread (dompet bersaing, bisa sedikit gagal), batas beli maksimum, jumlah putaran, dll.; buka sesuai kebutuhan.

### 4. Impor dompet bot

Klik tab "Dompet bot" di kanan (atau "Kelola dompet"), lalu "Impor dompet":

* Impor private key dompet yang ada, atau buat sekumpulan dompet baru;
* Setelah impor bisa "Muat ulang dompet" untuk memperbarui saldo, "Hapus semua" untuk mengosongkan;
* Hanya dompet yang dicentang yang ikut bertransaksi.

<figure><img src="../.gitbook/assets/en-sui3-volume-bot-wallets.png" alt="Dompet bot"><figcaption><p>Dompet bot: impor dan centang dompet yang ikut bertransaksi</p></figcaption></figure>

### 5. Mulai berjalan

Kembali ke tab "Bot volume", centang dompet lalu klik "Mulai"; log berjalan ditampilkan real-time; klik "Berhenti" untuk menghentikan. Setiap kali berjalan menyimpan satu catatan.

<figure><img src="../.gitbook/assets/en-sui3-volume-run-log.png" alt="Log berjalan"><figcaption><p>Log berjalan: mulai / berhenti, log, dan harga saat ini</p></figcaption></figure>

## Hasil dan catatan

* Transaksi sudah on-chain jika log menampilkan berhasil dan transaksi bisa dicari di Suiscan.
* Slippage, harga target, gas, dan multi-thread memengaruhi tingkat keberhasilan; untuk token baru disarankan uji dengan nominal kecil.
* Private key hanya ditandatangani di frontend; platform tidak menyimpan; setelah dipakai disarankan ganti dompet.
* Biaya layanan **0,02 SUI / transaksi**, gas jaringan terpisah, mengikuti halaman.
* Beralih tab browser lain, meminimalkan jendela, sleep, atau lock layar bisa menunda eksekusi; menutup halaman menghentikan transaksi berikutnya.

## FAQ

### Q: Mengapa token tujuan tidak ditemukan?

**A:** Masukkan tipe token Sui lengkap (`0x…::module::SYMBOL`), bukan hanya alamat; dompet juga harus terhubung untuk mencari.

### Q: Mengapa transaksi terus gagal?

**A:** Penyebab umum: slippage terlalu rendah, gas kurang, salah memilih pool DEX, atau saldo dompet kurang; naikkan slippage dan gas lalu coba lagi.

### Q: Apakah private key aman?

**A:** Private key hanya ditandatangani lokal dan platform tidak mengunggahnya; tetap disarankan dompet kecil khusus dan menggantinya setelah selesai.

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
