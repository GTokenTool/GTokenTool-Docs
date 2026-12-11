---
---

# Glosarium

{% hint style="success" %}
**Catatan**: contoh dalam dokumen ini memakai BNB Chain, tetapi berlaku juga untuk semua chain kompatibel EVM, termasuk Base, mainnet ETH, X Layer, Polygon, dan L2 lain.

Logika dasar dan cara interaksi jaringan tersebut hampir sama; Anda hanya perlu mengganti konfigurasi jaringan dan koin native sesuai chain yang dipakai.
{% endhint %}

### Konsep dasar

| Istilah | Deskripsi |
| --------------------------- | ----------------------------------- |
| Transaksi (Tx) | Operasi perubahan status on-chain (transfer/panggil kontrak). |
| **Hash transaksi (Tx Hash)** | **Nomor unik transaksi, untuk memeriksa status.** |
| Nonce | Jumlah transaksi akun; nonce sama + gas lebih tinggi bisa mengganti transaksi belum terkonfirmasi. |
| Gas / Gas Price / Gas Limit | Biaya eksekusi / batas harga satuan; satuan umum Gwei. |
| Satuan BNB | 1 BNB = 10^9 Gwei = 10^18 Wei. |
| Node RPC | Pintu interaksi dengan chain (HTTP/WS). |
| Jumlah konfirmasi | Jumlah blok berikutnya; semakin banyak semakin aman. |
| EOA / akun kontrak | Akun eksternal dikendalikan private key; akun kontrak dikendalikan kode. |

### Token dan standar

| Istilah | Deskripsi |
| ------------------ | ------------------------------------------------- |
| **BEP-20** | **Standar token fungible BSC (mirip ERC-20).** |
| **BEP-721 / 1155** | **Standar NFT dan campuran (mirip ERC-721/1155).** |
| BEP-2 (Beacon chain) | Standar token BNB Beacon Chain (non-EVM), tidak kompatibel dengan BEP-20, perlu bridge. |
| WBNB (Wrapped BNB) | Membungkus BNB native menjadi token BEP-20 agar mudah berinteraksi dengan kontrak. |
| Desimal | Presisi token, umumnya 18. |
| Mint / Burn | Menambah/menghancurkan jumlah token. |
| BEP-95 (bakar biaya) | Jaringan membakar sebagian biaya gas secara real-time, menciptakan deflasi BNB (tidak terkait kontrak token). |
| Tokenomics | Desain ekonomi token: pajak, alokasi, unlock, dll. |

### Trading dan otorisasi

| Istilah | Deskripsi |
| -------------------------- | --------------------------- |
| Approve / Allowance | Mengizinkan kontrak membelanjakan token Anda; bisa dicabut kapan saja. |
| Permit (EIP-2612) | Otorisasi lewat tanda tangan, menghemat satu approve on-chain. |
| Slippage | Rentang perubahan harga yang bisa ditoleransi. |
| Ganti transaksi (Speed Up/Cancel) | Menimpa transaksi belum terkonfirmasi dengan gas lebih tinggi dan nonce sama. |
| Revert | Eksekusi gagal tetapi tetap memakai gas. |
| Batch/Multicall | Menjalankan banyak langkah sekaligus. |

### DEX dan likuiditas (AMM)

| Istilah | Deskripsi |
| --------------------- | ------------------------------ |
| AMM | Model market maker otomatis (misalnya constant product), tanpa order book. |
| Pool likuiditas (LP Pool) | Dua aset disetor sesuai rasio untuk trading. |
| Token LP | Mewakili porsi pool dan hak pendapatan biaya. |
| Router/Factory | Pintu swap dan kontrak pembuatan pasangan. |
| Multi-Hop | Bertukar lewat beberapa pool untuk harga lebih baik. |
| Price impact | Dampak langsung ukuran order Anda terhadap harga pool; semakin besar, harga makin menyimpang. |
| Impermanent loss (IL) | Potensi kerugian market making dibanding hanya memegang aset. |

### Wajib dibaca soal keamanan

| Istilah | Deskripsi |
| ---------------------------- | --------------------------------------------- |
| **Seed phrase/private key** | **Bukti akar aset; jangan tangkap layar/tempel/unggah.** |
| **Risiko otorisasi unlimited** | **Otorisasi maksimum bisa disalahgunakan; gunakan nominal tetap dan cabut berkala.** |
| Batas transaksi/holding (MaxTx / MaxWallet) | Sebagian token membatasi transaksi per transaksi dan holding per alamat; melebihi batas bisa gagal atau tidak bisa dijual, periksa nilai batas sebelum order. |
| Rug pull | Menarik LP atau mint lalu menjual hingga harga ambruk. |
| Blacklist/pajak/sakelar trading | Admin bisa mengubah; periksa otoritas kontrak. |
| Proxy yang bisa di-upgrade | Logika kontrak bisa diganti; perlu multisig + timelock. |
| Alamat kontrak palsu | Percaya hanya sumber resmi dan pengumuman resmi. |
| MEV/sandwich | Diserang sebelum dan sesudah karena slippage terlalu besar. |
| Airdrop/dusting | Token asing masuk dalam jumlah kecil untuk memancing interaksi atau otorisasi; jangan berinteraksi atau memberi otorisasi ke token tak dikenal. |

{% hint style="info" %}
**Checklist pemeriksaan minimum:** * Apakah kontrak terverifikasi?

* Apakah otoritas bisa mengubah pajak/blacklist/pause/mint?
* Apakah LP terkunci?
* Apakah memakai multisig + timelock?
{% endhint %}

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
