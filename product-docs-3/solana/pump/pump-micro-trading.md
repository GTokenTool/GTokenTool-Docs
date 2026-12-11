---
description: Terus mengirim order beli kecil ke token pump.fun dari dompet impor; atur rentang nominal, urutan, dan interval sendiri.
---

# Pump: micro volume trading

"Micro volume trading" memakai dompet impor untuk berulang kali mengirim order beli kecil pada token terpilih. Anda bisa mengatur rentang nominal beli per transaksi, interval eksekusi, urutan dompet, dan apakah membatasi jumlah putaran. Apakah token muncul di halaman utama Pump ditentukan aturan platform; alat tidak menjamin hasil eksposur. Selama berjalan, biarkan halaman terbuka.

## Tutorial video

{% embed url="https://youtu.be/0AH0olcxezI" %}

## Persiapan

1. Dompet Solana ([Cara memasang dompet Phantom](../auxiliary-tutorial/phantom-wallet-installation.md)), jaringan **Solana Mainnet**.
2. Alamat token yang masih bisa diperdagangkan di platform trading terpilih (platform default halaman **Pump**; dropdown juga memuat Raydium, PumpSwap, BonkFun, dll.).
3. Dompet impor untuk volume trading; setiap dompet menyiapkan nominal beli, biaya jaringan, dan biaya layanan per transaksi.
4. **Biaya (mengikuti tampilan halaman)**: biaya **0,001 SOL / transaksi**, dipotong bersama pembelian tersebut, dibayar dompet pelaksana.

## Langkah operasi

### 1. Buka halaman micro volume trading

Buka: [https://sol.gtokentool.com/zh-CN/pump/pumpMicroTrade](https://sol.gtokentool.com/zh-CN/pump/pumpMicroTrade)

Judul halaman "Micro volume trading". Klik **Connect** untuk menghubungkan dompet.

<figure><img src="../../.gitbook/assets/en-solpump-pump-micro-01-full.png" alt="Halaman micro volume trading sebelum terhubung"><figcaption><p>Seluruh halaman sebelum terhubung: token volume, daftar dompet, pengaturan volume, dan log eksekusi kosong</p></figcaption></figure>

### 2. Pilih token dan platform trading

Di "01 Token volume" isi token sesuai "Pilih atau masukkan alamat token", dan pastikan platform trading (pada tangkapan layar **Pump**). Opsi dropdown meliputi Raydium, Pump, PumpSwap, BonkFun, BoopFun, Moonit, Meteora, Orca, dll. Jika token sudah keluar dari kurva bonding, halaman mungkin tidak bisa lanjut; pilih platform tempat token sebenarnya berada.

<figure><img src="../../.gitbook/assets/en-solpump-pump-micro-02-token.png" alt="Input token volume kosong dan platform"><figcaption><p>Isi alamat token volume dan pastikan platform trading (contoh Pump)</p></figcaption></figure>

### 3. Impor dompet volume

Di "02 Daftar dompet" klik "Impor dompet". Status kosong: belum ada dompet diimpor, klik "Impor dompet" untuk menambah. Kolom tabel: #, alamat, saldo SOL, jumlah volume, operasi. Total menampilkan jumlah alamat, saldo SOL, dan saldo GTOKENTOOL.

{% hint style="warning" %}
Jangan menempel private key di chat. Setelah impor, gunakan muat ulang untuk memeriksa saldo; jika saldo di bawah nominal sekali transaksi ditambah cadangan biaya, dompet tersebut bisa dilewati.
{% endhint %}

<figure><img src="../../.gitbook/assets/en-solpump-pump-micro-03-wallets-empty.png" alt="Status kosong daftar dompet micro volume"><figcaption><p>Impor dompet untuk volume trading; daftar kosong jika belum diimpor</p></figcaption></figure>

### 4. Atur parameter volume trading

Di "03 Pengaturan volume" konfigurasikan (tugas belum dimulai):

* **Nominal beli per transaksi**: bisa diatur sebagai rentang (contoh default halaman sekitar 0,01–0,02); jika keduanya sama berarti nominal tetap. Sakelar "Acak" bisa dinyalakan.
* **Interval eksekusi (detik)**
* **Urutan eksekusi dompet**: "Berurutan" atau "Acak"
* **Tambah biaya miner (Gas)**: "Default" atau "Cepat", dll.
* **Jumlah putaran**: jika mati, berjalan terus sampai dihentikan manual; jika dinyalakan, isi jumlah putaran dan berhenti otomatis

Sebelum terhubung tombol **Connect**; setelah terhubung dan mencentang dompet, mulai sesuai tombol halaman. Biaya tampil **0,001 SOL / transaksi**. Untuk mengubah parameter, hentikan dulu lalu mulai lagi.

<figure><img src="../../.gitbook/assets/en-solpump-pump-micro-04-settings.png" alt="Pengaturan volume dan biaya"><figcaption><p>Atur nominal beli per transaksi, interval, urutan dompet, gas, dan jumlah putaran; biaya 0,001 SOL / transaksi</p></figcaption></figure>

### 5. Lihat log eksekusi

"Log eksekusi" bernilai 0 saat belum berjalan. Tabel kosong: setiap eksekusi akan muncul di sini dengan dompet, waktu, dan hash transaksi. Tutorial ini hanya menampilkan log kosong, tidak menangkap hash nyata.

<figure><img src="../../.gitbook/assets/en-solpump-pump-micro-05-log-empty.png" alt="Log eksekusi kosong"><figcaption><p>Log eksekusi kosong sebelum mulai; setelah mulai menampilkan waktu, dompet, dan hash per transaksi</p></figcaption></figure>

## Hasil dan catatan

* Setiap transaksi adalah perdagangan on-chain nyata; menutup atau refresh halaman menghentikan loop.
* Halaman menyarankan order mulai sekitar 0,01 SOL agar lebih mungkin tampil di halaman utama Pump, dan tidak menjamin masuk halaman utama.
* Satu transaksi gagal biasanya hanya memengaruhi transaksi itu; loop lanjut setelah interval. Dompet dengan saldo kurang bisa dilewati.
* Dompet ini Anda danai sendiri; on-chain tetap bisa dianalisis sebagai satu kelompok.

## FAQ

### Q: Apakah micro volume menjamin muncul di halaman utama Pump?

**A:** Tidak. Urutan halaman utama dikendalikan Pump. Pembelian kecil berulang hanya menambah aktivitas transaksi publik, bukan jaminan hasil.

### Q: Berapa biaya nyata sekali transaksi?

**A:** Biaya layanan 0,001 SOL per transaksi, ditambah biaya jaringan dan priority fee; SOL yang dipakai membeli berubah menjadi token di dompet, yang benar-benar habis adalah biaya dan slippage.

### Q: Apa yang terjadi jika saldo dompet tidak cukup?

**A:** Panduan halaman: jika di bawah nominal sekali transaksi + cadangan biaya, dompet dilewati dan lanjut ke berikutnya; putaran tidak terhenti karenanya.

### Q: Apakah private key diunggah?

**A:** Menurut penjelasan halaman, dompet impor didekode dan ditandatangani di browser lokal; hanya transaksi yang sudah ditandatangani yang on-chain. Cadangkan sendiri dan jangan kirim private key ke orang lain.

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
