---
---

# Pemecahan masalah error umum

Berikut masalah umum per skenario, masing-masing dengan langkah pemeriksaan cepat dan solusi. Untuk masalah mendesak, periksa halaman ini dulu; jika belum selesai, cari bantuan di [grup Telegram resmi](https://t.me/gtokentool).

{% hint style="warning" %}
Sebelum melakukan "Reset" atau "Remove" apa pun, pastikan Anda punya cadangan seed phrase/private key yang benar! Kesalahan operasi bisa membuat aset tidak bisa dipulihkan.
{% endhint %}

### 1. Masalah koneksi dompet

**Gejala:** DApp tidak bisa menghubungkan dompet / popup otorisasi tidak muncul.

**Langkah pemeriksaan:** 1. Pastikan dompet terbuka dan berjalan di browser (atau aplikasi) yang benar. 2. Periksa jaringan yang benar (lihat pemilih jaringan di atas MetaMask). 3. Tutup dan buka ulang ekstensi browser atau aplikasi; jika masih gagal, coba ganti RPC (node publik cadangan). 4. Jika memakai ekstensi, bersihkan cache halaman atau coba mode incognito/browser lain. 5. Periksa apakah ada pemblokir iklan atau ekstensi privasi yang memblokir popup (nonaktifkan lalu coba lagi).

### 2. Transaksi gagal / revert

**Gejala:** Transaksi masuk blok tetapi status gagal (reverted), dengan pesan revert atau error internal.

**Langkah pemeriksaan:** 1. Lihat alasan gagal detail tx di block explorer (kadang mengembalikan string revert). 2. Periksa parameter: alamat tujuan, jumlah, nama metode kontrak. 3. Untuk transfer ERC20: pastikan pengirim sudah approve kuota cukup ke kontrak. 4. Untuk pemanggilan kontrak, periksa logika kontrak (whitelist, minimum holding, sakelar pause, dll.). Hubungi developer kontrak atau baca dokumentasi publiknya. 5. Untuk kegagalan pembuatan/deploy token, periksa parameter inisialisasi dan constructor kontrak.

**Saran solusi:** * Reproduksi dulu di testnet (sangat disarankan).

* Jika masalah allowance, panggil approve dulu, lalu transfer/swap.
* Jika disebabkan logika kontrak, developer perlu memperbaiki atau operasikan sesuai syarat kontrak.

### 3. Gas kurang / estimasi gas gagal

**Gejala:** Pengiriman transaksi ditolak (insufficient funds), estimasi gas gagal, atau tertahan pending.

**Langkah pemeriksaan:** 1. Pastikan akun punya koin native cukup (koin gas chain, misalnya ETH/BNB/OKB/XPL), bukan saldo token. 2. Untuk chain yang mendukung pembayaran pihak ketiga atau stablecoin, pastikan kebutuhan koin native minimum. 3. Jika transaksi pending terlalu lama, gunakan "Speed up" (ganti dengan harga lebih tinggi) atau "Cancel" (kirim tx kosong dengan nonce sama dan gas lebih tinggi). 4. Jika dompet tidak bisa mengestimasi gas, ganti RPC (sementara ke Infura/Alchemy/node publik) dan kirim ulang. 5. Jika estimasi sering gagal, kemungkinan masalah node RPC atau komputasi kontrak terlalu besar; gunakan node berbayar atau panggil kontrak bertahap (kurangi kompleksitas sekali panggil).

### 4. Transaksi tertahan pending

**Gejala:** Transaksi terus pending, tidak gagal dan tidak terkonfirmasi.

**Langkah pemeriksaan:** 1. Periksa di block explorer apakah Gas Price transaksi lebih rendah dari rata-rata chain saat ini. 2. Jika lebih rendah, gunakan Speed Up dengan Gas Price lebih tinggi; atau "ganti transaksi" (nonce sama, fee lebih tinggi). 3. Untuk membatalkan, kirim transaksi "cancel" dengan nonce sama, Gas Price lebih tinggi, tanpa operasi nyata (perhatikan risiko, dan pastikan seed phrase sudah dicadangkan). 4. Jika node RPC bermasalah (tidak sinkron), ganti node lalu cek lagi.

### 5. Token terkirim tetapi saldo tidak tampil / kontrak belum terverifikasi

**Gejala:** Tx berhasil, tetapi dompet tidak menampilkan saldo token, atau kontrak belum terverifikasi di explorer.

**Langkah pemeriksaan:** 1. Pastikan melihat saldo di jaringan yang benar (kadang token terkirim ke chain lain). 2. Untuk token baru, tambahkan token manual di dompet (pakai alamat kontrak dan standar token chain). 3. Kontrak belum terverifikasi: cari alamat di explorer (Etherscan / BaseScan / BscScan / PlasmaScan); jika belum, hubungi penerbit atau ajukan verifikasi kode sumber sesuai panduan explorer. 4. Jika alamat kontrak 0x... dan transaksi berhasil dengan log Transfer, berarti transfer on-chain sudah terjadi; hanya dompet belum menampilkan metadata token.

**Saran solusi:** * Tambahkan kontrak token dan desimal secara manual.

* Disarankan proyek mempublikasikan dan memverifikasi kode kontrak on-chain untuk meningkatkan kepercayaan pengguna.

### 6. Otorisasi (approve) dan risiko pencurian

**Gejala:** Setelah memberi otorisasi ke kontrak tidak bisa menariknya, atau khawatir dicuri.

**Langkah pemeriksaan dan saran:** 1. Gunakan Revoke.cash / Etherscan Token Approvals untuk melihat dan mencabut otorisasi besar atau yang tidak dipakai. 2. Jangan memberi otorisasi unlimited ke kontrak yang tidak dikenal; utamakan nominal minimum atau otorisasi sekali pakai. 3. Periksa daftar otorisasi secara berkala dan cabut yang berisiko tinggi bila perlu.

### 7. Dompet menampilkan "jaringan tidak cocok" atau parameter chain salah

**Gejala:** MetaMask error "terhubung ke jaringan yang salah" atau transaksi gagal karena chain ID tidak cocok.

**Langkah pemeriksaan:** 1. Periksa RPC URL dan Chain ID di pengaturan dompet sesuai chain yang akan dioperasikan. 2. Jika memakai RPC kustom, pastikan RPC, Chain ID, dan Symbol cocok. 3. Untuk chain baru (seperti Plasma, X Layer), pastikan kebutuhan koin gas tambahan (OKB, XPL, dll.).

### 8. Masalah umum hardware wallet (Ledger/Trezor)

**Gejala:** Tanda tangan terus menunggu / perangkat tidak mendeteksi permintaan tanda tangan.

**Langkah pemeriksaan:** 1. Pastikan firmware hardware wallet dan aplikasi manajemen (Ledger Live) sudah versi terbaru. 2. Saat menghubungkan hardware wallet, gunakan perangkat lunak jembatan resmi (Ledger Live atau ekstensi browser terkait). 3. Jika tanda tangan ditolak, periksa apakah detail transaksi (jumlah, alamat penerima, chain) tampil benar di perangkat. 4. Sebagian pemanggilan kontrak kompleks memerlukan konfirmasi data tambahan di hardware wallet; baca dan konfirmasi dengan teliti.

### 9. Perintah penyelamatan cepat (pengguna lanjutan)

* Ganti RPC: tambahkan/beralih ke node stabil di pengaturan jaringan dompet (Infura/Alchemy/QuickNode).
* Reset akun MetaMask (hanya menghapus riwayat transaksi lokal, tidak menghapus aset): "Settings → Advanced → Reset Account". Pastikan seed phrase sudah dicadangkan sebelum reset.
* Lihat nonce dan ganti transaksi: lihat nonce terbaru di block explorer dan kirim transaksi baru dengan nonce sama untuk menimpa yang lama.

**Catatan: saat memakai GTokenTool, 90% masalah berasal dari **konfigurasi dompet** atau **masalah jaringan**.**

{% hint style="success" %}
1. Refresh halaman + ganti jaringan.
2. Bersihkan cache dompet (MetaMask: Settings > Advanced > Reset).
3. Periksa status Tx Hash di explorer.
{% endhint %}

### Daftar error dan solusi ringkas

| Pesan error | Penyebab | Solusi |
| :-------------------------------: | :----------: | :-------------------------------------: |
| **Out of Gas** | Gas Limit terlalu rendah | Naikkan Gas Limit manual ke 500k+. Nilai default GTokenTool aman. |
| **Nonce Too Low/High** | Konflik nonce | Dompet menunggu konfirmasi sebelumnya, atau set nonce berikutnya manual (cek explorer). |
| **Insufficient Funds** | Saldo kurang | Pastikan koin gas (BNB/ETH/OKB), sisakan 0,1 unit. |
| **Replacement Transaction** | Tanda tangan duplikat | Batalkan transaksi sebelumnya, atau percepat (naikkan Priority Fee). |
| **RPC Error / Network Not Found** | RPC tidak berfungsi | Beralih ke daftar RPC cadangan. |
| **User Rejected** | Tanda tangan ditolak | Pastikan popup benar, hubungkan ulang dompet. |
| **Contract Deployment Failed** | Masalah kode kontrak | Periksa parameter (total supply >0, tanpa karakter khusus). Verifikasi di testnet. |
| **Low Gas Price** | Tip terlalu rendah | Naikkan Priority Fee ke 1 Gwei+. |
| **Execution Reverted** | Logika kontrak salah | Lihat detail tx; sering karena pool LP tidak ada. |
| **MetaMask Stuck** | Bug estimasi gas | Aktifkan "Advanced Gas", atur manual. |

**Masih belum selesai?** Bergabung ke [grup Telegram resmi](https://t.me/gtokentool) dan kirim tangkapan layar.

### Terhubung dengan GTokenTool <a href="#lian-jie-gtokentool" id="lian-jie-gtokentool"></a>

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
