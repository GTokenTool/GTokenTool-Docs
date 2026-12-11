---
description: Mengubah SOL ke WSOL dan sebaliknya 1:1; halaman menandai gratis sementara, unwrap hanya bisa penuh.
---

# Swap WSOL

Alat **swap WSOL** GTokenTool dipakai untuk mengubah SOL native dan Wrapped SOL (WSOL), rasio **1 SOL = 1 WSOL**, tanpa melewati AMM dan tanpa slippage. Cocok untuk kebutuhan WSOL di DeFi, market making, atau transaksi massal.

Biaya halaman ditandai **gratis sementara** (tanpa biaya layanan). Saat pertama kali membungkus SOL menjadi WSOL, akun token WSOL dibuat otomatis dan mengunci rent sekitar **0,00204 SOL**; dikembalikan saat unwrap dan akun ditutup. Karena keterbatasan mekanisme, **WSOL → SOL hanya bisa penuh**.

## Persiapan

1. Dompet Solana ([Cara memasang dompet Phantom](https://docs.gtokentool.com/solana/auxiliary-tutorial/phantom-wallet-installation)).
2. Saat membungkus, siapkan SOL cukup (jumlah yang dibungkus, rent, dan biaya jaringan); saat unwrap, dompet harus berisi WSOL.
3. Pilih jaringan **Solana Mainnet**. Tangkapan layar demo mungkin menampilkan "Connect" tanpa terhubung; untuk operasi nyata hubungkan dan pilih mainnet.

## Langkah operasi

### 1. Buka swap WSOL dan hubungkan dompet

Buka halaman: [https://sol.gtokentool.com/zh-CN/walletManagement/WSOL](https://sol.gtokentool.com/zh-CN/walletManagement/WSOL)

Arah default **SOL → WSOL**.

<figure><img src="../../.gitbook/assets/en-solwal-wsol-top.png" alt="Formulir wrap WSOL"><figcaption><p>Arah wrap: SOL di atas, WSOL di bawah</p></figcaption></figure>

### 2. Masukkan jumlah dan konfirmasi wrap

Masukkan nominal, atau gunakan **25% / 50% / 75% / MAX**. Setelah memastikan kurs 1:1, klik hubungkan/konfirmasi dan tanda tangani di dompet.

<figure><img src="../../.gitbook/assets/en-solwal-wsol-bottom.png" alt="Konfirmasi wrap"><figcaption><p>1 SOL = 1 WSOL; tanda tangan setelah konfirmasi</p></figcaption></figure>

### 3. Beralih ke unwrap (WSOL → SOL)

Klik panah "Tukar" di tengah untuk beralih ke WSOL → SOL. Tombol persentase disembunyikan; halaman selalu mengingatkan: WSOL ke SOL hanya bisa penuh.

<figure><img src="../../.gitbook/assets/en-solwal-wsol-unwrap.png" alt="Arah unwrap WSOL"><figcaption><p>Beralih ke WSOL → SOL (hanya penuh)</p></figcaption></figure>

{% hint style="warning" %}
Unwrap hanya bisa penuh. Jika hanya ingin mengirim sebagian WSOL, proses di alat lain dulu, atau bungkus hanya jumlah yang diperlukan.
{% endhint %}

### 4. Konfirmasi unwrap

Konfirmasi lalu tanda tangani. Jika unwrap berhasil dan akun WSOL ditutup, rent yang terkunci sebelumnya dikembalikan.

## Hasil dan catatan

* Saldo SOL/WSOL di dompet berubah sesuai harapan; periksa di [Solscan](https://solscan.io).
* Biaya mengikuti "gratis sementara" di halaman; biaya jaringan tetap dipungut on-chain.
* Rent sekitar 0,00204 SOL dari wrap pertama dikembalikan saat akun WSOL ditutup (unwrap penuh).

## FAQ

### Q: Apakah ada slippage?

**A:** Tidak. Ini wrap/unwrap 1:1 tanpa melewati AMM.

### Q: Mengapa unwrap tidak bisa sebagian?

**A:** Ditentukan mekanisme akun WSOL; halaman mensyaratkan swap penuh.

### Q: Mengapa SOL berkurang sedikit saat wrap?

**A:** Selain jumlah yang dibungkus, pembuatan akun WSOL pertama memerlukan rent sekitar 0,00204 SOL, ditambah biaya jaringan.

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
