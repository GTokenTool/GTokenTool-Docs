---
description: Menutup akun token dompet saat ini untuk memulihkan rent; biaya layanan 5% dari jumlah yang dipulihkan.
---

# Solana: menarik rent

Di Solana, setiap akun token mengunci rent sekitar **0,00204 SOL**. Alat **tarik rent** GTokenTool memindai dan menutup akun token yang kosong atau tidak diperlukan, lalu mengembalikan rent ke dompet. Mendukung Token-2022. Halaman menyediakan dua mode: "Dompet saat ini" dan "Impor dompet massal"; penggunaan massal ada di [tutorial tarik rent massal](rent-bulk-withdrawal.md).

Biaya layanan **5%** dari jumlah yang dipulihkan (sekitar **0,0001 SOL** per akun). Saldo dompet harus lebih dari **0,001 SOL** untuk memulihkan (untuk biaya jaringan).

## Tutorial video

{% embed url="https://www.youtube.com/watch?v=uTVSuehvnR8" %}

## Persiapan

1. Dompet Solana ([Cara memasang dompet Phantom](https://docs.gtokentool.com/solana/auxiliary-tutorial/phantom-wallet-installation)).
2. Dompet yang pernah menerima token dan memiliki akun kosong atau akun yang bisa ditutup.
3. Dompet menyisakan minimal sekitar **0,001 SOL** untuk biaya jaringan.
4. Pilih jaringan **Solana Mainnet**. Tangkapan layar demo mungkin menampilkan "Connect" tanpa terhubung; untuk operasi nyata hubungkan dan pilih mainnet.

## Langkah operasi

### 1. Buka tarik rent dan hubungkan dompet

Buka halaman: [https://sol.gtokentool.com/zh-CN/walletManagement/rentRecovery](https://sol.gtokentool.com/zh-CN/walletManagement/rentRecovery)

Pilih **Solana Mainnet**, klik "Connect". Default di tab "Dompet saat ini".

<figure><img src="../../.gitbook/assets/en-solwal-reclaim-top.png" alt="Tarik rent dompet saat ini"><figcaption><p>Tutup akun - pulihkan Solana (dompet saat ini)</p></figcaption></figure>

### 2. Baca pengingat keamanan dan filter akun

Pastikan membuka "Pengingat keamanan, baca dulu":

1. Memulihkan akun kosong umumnya tidak berdampak; rent terkait bisa diambil dengan aman.
2. Memulihkan **akun tidak kosong** akan membakar Token atau NFT lebih dulu lalu menutup akun; pastikan sudah tidak bernilai.
3. Jumlah pemulihan berasal dari akun yang ditutup, tidak terkait jumlah token di akun (memegang 1 atau 100.000 token, rent sama).
4. Perkiraan jumlah bisa sedikit berbeda dari aktual; ikuti hasil transaksi.

<figure><img src="../../.gitbook/assets/en-solwal-reclaim-safety-notice.png" alt="Pengingat keamanan"><figcaption><p>Lapisan pengingat keamanan</p></figcaption></figure>

Gunakan filter "Semua / Akun kosong", lalu "Pilih semua" atau centang item. Buka "Pulihkan akun kosong" untuk sekaligus menutup akun kosong.

### 3. Konfirmasi dan tanda tangani pemulihan

Periksa "Perkiraan pemulihan" dan jumlah akun yang akan ditutup, lalu jalankan pemulihan sesuai tombol halaman dan konfirmasi di dompet. Baris biaya menampilkan biaya layanan 5% untuk transaksi ini.

<figure><img src="../../.gitbook/assets/en-solwal-reclaim-list.png" alt="Daftar token dan pulihkan akun kosong"><figcaption><p>Daftar token dan sakelar "Pulihkan akun kosong"</p></figcaption></figure>

{% hint style="danger" %}
Akun tidak kosong yang sudah dibakar tidak dapat dikembalikan. Pastikan lagi daftar tidak memuat token atau NFT yang masih bernilai.
{% endhint %}

### 4. Saat perlu banyak private key

Beralih ke tab "Impor dompet massal" (URL berubah menjadi `rentRecovery?mode=batch`); alurnya ada di tutorial massal. Anda juga bisa masuk lewat [pintu massal](https://sol.gtokentool.com/zh-CN/walletManagement/batchRentRecovery) (diarahkan ke mode massal halaman yang sama).

<figure><img src="../../.gitbook/assets/en-solwal-reclaim-batch-mode.png" alt="Tab impor dompet massal"><figcaption><p>Mode "Impor dompet massal" di halaman yang sama</p></figcaption></figure>

## Hasil dan catatan

* Pemulihan berhasil jika halaman menampilkan berhasil dan SOL dompet bertambah; periksa transaksi di [Solscan](https://solscan.io).
* Setiap akun yang ditutup mengembalikan sekitar **0,00204 SOL**, dengan sekitar 5% sebagai biaya layanan.
* Aturan untuk USDC dll. mengikuti petunjuk mode massal; untuk mode dompet saat ini ikuti akun yang bisa dipilih di daftar.

## FAQ

### Q: Apa itu rent akun Solana?

**A:** Setiap akun token perlu mengunci sejumlah SOL agar tetap ada; setelah akun ditutup, rent tersebut bisa dikembalikan.

### Q: Apa bedanya akun kosong dan tidak kosong?

**A:** Akun kosong bersaldo 0; menutupnya langsung memulihkan rent. Akun tidak kosong akan membakar saldo dulu lalu ditutup, dan prosesnya tidak dapat dibatalkan.

### Q: Mengapa muncul saldo tidak cukup?

**A:** Dompet perlu lebih dari sekitar 0,001 SOL untuk biaya jaringan. Transfer sedikit SOL dulu lalu coba lagi.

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
