---
description: Apa itu penerbitan token, chain mana yang dipilih, perlukah coding — konsep yang harus dipahami sebelum menerbitkan token pertama
---

# Konsep dasar

Apa itu penerbitan token, chain mana yang dipilih, dan apakah perlu coding — konsep yang harus dipahami sebelum menerbitkan token pertama. Untuk langkah detail, lihat tutorial masing-masing fitur.

## Tutorial terkait

- [Ringkasan fitur](../functions.md)
- [Dukungan multi-chain](../evm/start/duo-lian-zhi-chi.md)
- [Perbandingan jenis token](../chuang-jian-dai-bi/dai-bi-lei-xing.md)

Bagian ini membahas konsep inti dan logika dasar penerbitan token agar pemula punya pemahaman yang benar dan tidak tersandung karena salah paham. Pertanyaan intinya antara lain:

### 1. Apa sebenarnya yang dimaksud "menerbitkan token"?

* **Menerbitkan token**: membuat sebuah Token di suatu blockchain. Nama dan jumlah token sepenuhnya Anda tentukan sendiri — Anda adalah pendiri token tersebut.

### 2. Pemula sebaiknya menerbitkan token di chain mana?

* **Kesesuaian teknis untuk pemula**: dilihat dari hambatan teknis dan biaya, **BNB Smart Chain (BSC) dan Solana** lebih cocok untuk pemula. GTokenTool mendukung banyak chain utama.

### 3. Bagaimana cara menerbitkan token?

* Normalnya, menerbitkan token membutuhkan programmer untuk menulis kode lalu men-deploy-nya ke blockchain. Jika Anda tidak bisa coding, gunakan platform sekali klik seperti GTokenTool. Cukup bayar biaya layanan kecil, token pun dibuat.

### 4. Apakah platform penerbitan punya backdoor?

* Platform penerbitan memperoleh pendapatan dari biaya layanan, yaitu biaya pembuatan. Setiap pembuatan token, GTokenTool mengenakan biaya sesuai ketentuan. Kontrak GTokenTool bersifat open source dan bisa diverifikasi di block explorer. Jika ada kekhawatiran, Anda bisa mengaudit kode kontraknya sendiri.

### 5. Berapa biaya layanan penerbitan token?

* Biaya berbeda di setiap blockchain dan umumnya dibayar memakai token native chain tersebut. Misalnya, di BNB Chain kami menerima BNB; di Solana kami menerima SOL. Rincian per chain bisa dilihat di [dokumen biaya](https://docs.gtokentool.com/fu-wu-fei-yong).

### 6. Setelah token diterbitkan, apakah bisa diperdagangkan?

* Bisa, selama Anda membuat liquidity pool untuk token tersebut.

### 7. Apakah token yang saya terbitkan bisa masuk Binance atau OKX?

* Secara teori tidak bisa; perlu dukungan dari bursa tersebut.

### 8. Apakah token yang saya terbitkan bisa menampilkan harga?

* Sebagian platform mendukung (misalnya Ave, GMGN, Dextool), sebagian tidak. Silakan tanyakan ke layanan pelanggan platform terkait.

### 9. Apakah logo dan deskripsi token akan terlihat?

* Aturannya berbeda di setiap platform dan dompet — sebagian langsung menampilkan, sebagian berbayar, sebagian tidak mendukung.

### 10. Apakah token saya bisa muncul di GMGN atau DexScreener?

* Tentu. Setelah likuiditas dibuat dan terjadi transaksi, token dapat ditemukan di GMGN, Ave, Dextool, DexScreener, dan platform sejenis.

### 11. Apakah hasil pemindaian risiko token saya akan hijau semua? Apakah berisiko tinggi?

* Risiko berbeda tergantung blockchain dan fitur token. Jika Anda sangat mementingkan risiko, jangan buat token berfitur — buatlah token standar agar pemindaian risiko hijau semua. Sebab, selama ada fitur tambahan, selalu ada potensi risiko.

### 12. Apa itu pasar internal? Apa bedanya dengan penerbitan sekali klik?

<table><thead><tr><th width="101.99996948242188">Jenis</th><th>Syarat pool</th><th>Kepemilikan token</th><th>Mekanisme fitur</th><th>Kendali proyek</th></tr></thead><tbody><tr><td>Penerbitan pasar internal</td><td>Tidak perlu membuat pool</td><td>Harus dibeli, tidak ada token awal</td><td>Tanpa fitur apa pun</td><td>Hampir tanpa kendali</td></tr><tr><td>Penerbitan sekali klik</td><td>Pool dibuat manual</td><td>Semua masuk ke dompet sendiri</td><td>Bisa membuat banyak fitur</td><td>Kendali lebih besar</td></tr></tbody></table>

* Penerbitan pasar internal: setelah token dibuat, Anda tidak perlu membuat pool, tetapi Anda tidak memegang token dan harus membelinya. Token pasar internal tidak punya mekanisme fitur, dan kendali proyek hampir tidak ada.
* Penerbitan sekali klik: seluruh token masuk ke alamat Anda, tetapi pool harus dibuat manual. Kendali proyek lebih besar dan Anda bisa membuat token dengan berbagai fitur.

Saat ini GTokenTool tidak hanya mendukung [penerbitan sekali klik](https://sol.gtokentool.com/zh-CN/Token/createToken), tetapi juga [penerbitan pasar internal Pump](https://sol.gtokentool.com/zh-CN/pump/bundle) dan [penerbitan LetsBonk](https://sol.gtokentool.com/zh-CN/LetsBonk/createToken), lengkap dengan beberapa alat bundling agar transaksi lebih efisien.

### 13. Siapa yang memegang otoritas token? Bagaimana cara mengubah fiturnya?

* Sebagian token punya otoritas, sebagian tidak (misalnya token standar). Jika token yang Anda buat punya otoritas, otoritas itu secara default dipegang oleh alamat dompet yang membayar biaya penerbitan. Lewat konsol atau alat manajemen otoritas kami, Anda bisa memakai otoritas tersebut atau melepaskannya.
* [Manajemen token Solana](https://sol.gtokentool.com/), [konsol token multi-chain BSC](https://www.gtokentool.com/managetokens).

<figure><img src=".gitbook/assets/Snipaste_2026-12-01_14-17-34.png" alt=""><figcaption></figcaption></figure>

<figure><img src=".gitbook/assets/Snipaste_2026-12-01_14-20-46.png" alt=""><figcaption></figcaption></figure>

### 14. Dompet apa yang perlu disiapkan untuk menerbitkan token?

* **Dompet (aplikasi/ekstensi)**: jika memakai komputer, pasang Google Chrome dan ekstensi dompet. Kami merekomendasikan ekstensi MetaMask dan OKX Web3 Wallet. Jika memakai ponsel, kami merekomendasikan aplikasi OKX Wallet, TokenPocket, atau MetaMask.
* **Aset (token)**: aplikasi dompet akan membuat alamat dompet, dan alamat tersebut harus berisi aset terkait untuk membayar biaya penerbitan. Contoh: untuk menerbitkan token di BSC, dompet minimal harus berisi 0,05 BNB.
