---
description: Menjual token terpilih di dompet menjadi SOL sekali klik; biaya layanan 1% dari SOL yang diterima.
---

# Solana: jual semua token sekali klik

Alat **jual semua token** GTokenTool memindai kepemilikan dompet; setelah dicentang, token dijual menjadi SOL. Mendukung sumber **dompet** (terhubung) dan **private key**, serta "centang otomatis ≥ $" berdasarkan nilai dolar.

Biaya layanan platform: **1%** dari SOL yang diterima setiap transaksi, ditransfer bersama transaksi; **swap gagal tidak dikenakan biaya**. SOL native tetap di dompet; mendukung SPL dan Token-2022. Jual semua **tidak** otomatis menutup akun token kosong (sekitar 0,00204 SOL rent per akun; gunakan [tarik rent](rent-withdrawal.md) terpisah).

## Persiapan

1. Dompet Solana ([Cara memasang dompet Phantom](https://docs.gtokentool.com/solana/auxiliary-tutorial/phantom-wallet-installation)), atau private key dompet yang akan dijual semua.
2. SOL cukup di dompet untuk biaya jaringan dan biaya layanan.
3. Pastikan token yang akan dijual punya likuiditas; tanpa likuiditas swap bisa gagal.
4. Pilih jaringan **Solana Mainnet**. Tangkapan layar demo mungkin menampilkan "Connect" tanpa terhubung; untuk operasi nyata hubungkan dan pilih mainnet.

## Langkah operasi

### 1. Buka jual semua token dan pilih sumber

Buka halaman: [https://sol.gtokentool.com/zh-CN/walletManagement/swapWalletAllToken](https://sol.gtokentool.com/zh-CN/walletManagement/swapWalletAllToken)

Mode default "Dompet": setelah menghubungkan dompet, klik "Muat ulang daftar".

<figure><img src="../../.gitbook/assets/en-solwal-swap-source.png" alt="Mode dompet jual semua token"><figcaption><p>Dompet sumber: mode dompet / private key</p></figcaption></figure>

Jika memakai mode "Private key", impor private key sesuai petunjuk (jangan beroperasi di lingkungan yang tidak dipercaya).

<figure><img src="../../.gitbook/assets/en-solwal-swap-private-key.png" alt="Mode private key jual semua token"><figcaption><p>Mode private key: impor private key lalu muat ulang daftar</p></figcaption></figure>

### 2. Centang token yang akan dijual

Daftar menampilkan simbol token, alamat, nilai, dan saldo. Centang manual, atau atur "Centang otomatis ≥ $" lalu klik "Centang" (nilai demo umum 1; ubah sesuai kebutuhan). Halaman merangkum jumlah token terpilih, nilai terpilih, total nilai dompet, dll.

<figure><img src="../../.gitbook/assets/en-solwal-swap-list.png" alt="Daftar token dan centang otomatis"><figcaption><p>Daftar token, ambang centang otomatis, dan ringkasan</p></figcaption></figure>

{% hint style="warning" %}
Jual semua berarti menjual; ada slippage dan kemungkinan gagal eksekusi. Pastikan daftar benar sebelum mengirim; untuk nominal besar, uji dengan nominal kecil dulu.
{% endhint %}

### 3. Konfirmasi dan tanda tangan

Periksa baris biaya (**Biaya: 1%**) lalu kirim transaksi dan konfirmasi di dompet. Swap yang gagal tidak dikenakan biaya layanan, tetapi biaya jaringan mungkin sudah terjadi.

<figure><img src="../../.gitbook/assets/en-solwal-swap-submit.png" alt="Konfirmasi dan baris biaya"><figcaption><p>Ringkasan dan baris biaya: tanda tangan setelah Connect</p></figcaption></figure>

## Hasil dan catatan

* Halaman menampilkan berhasil dan saldo SOL bertambah; periksa di [Solscan](https://solscan.io).
* Biaya layanan 1% dari SOL yang diterima.
* Akun kosong tidak otomatis ditutup; gunakan tarik rent jika perlu.

## FAQ

### Q: Apakah semua token dipaksa terjual?

**A:** Tidak. Token dijual hanya setelah dicentang; bisa memakai ambang nilai untuk centang massal.

### Q: Mengapa perlu menyisakan SOL?

**A:** Untuk biaya jaringan dan biaya layanan 1%. Saldo terlalu kecil bisa membuat pengiriman gagal.

### Q: Daftar kosong, bagaimana?

**A:** Klik "Muat ulang daftar". Jika tetap kosong, mungkin tidak ada kepemilikan, node terlambat, atau token sementara tidak bisa diperdagangkan.

### Q: Apakah biaya layanan dipotong jika transaksi gagal?

**A:** Swap gagal tidak dikenakan biaya layanan platform; gas on-chain tetap mungkin terjadi.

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
