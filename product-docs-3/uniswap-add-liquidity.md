---
description: Tambahkan likuiditas ke pool Uniswap V2.
icon: droplet
---

# Menambah likuiditas di Uniswap

Uniswap adalah bursa terdesentralisasi yang paling banyak digunakan di Ethereum. Berikut langkah standar menambah likuiditas V2. Tangkapan layar di halaman ini memakai antarmuka Uniswap berbahasa Indonesia (id-ID); saat diambil, wallet tidak dihubungkan dan tidak ada transaksi yang ditandatangani/dikirim.

## Langkah menambah likuiditas di Uniswap

### **1. Buka halaman buat posisi Uniswap dan klik Mulai di pojok kanan atas**

Buka halaman tambah likuiditas Uniswap: [Uniswap](https://app.uniswap.org/positions/create/v2)

![connect](.gitbook/assets/uniswap-connect-id.png)

Tombol pojok kanan atas adalah **Mulai**.

![wallet](.gitbook/assets/uniswap-wallet-picker-id.png)

Judul panel adalah **Hubungkan wallet**.

### **2. Pilih Posisi v2 (versi lama, lebih mudah digunakan)**

![v2](.gitbook/assets/uniswap-v2-create-id.png)

Layar menampilkan pembuatan pool dan **Posisi v2**.

### **3. Masukkan alamat pasangan token**

![pair](.gitbook/assets/uniswap-pair-id.png)

**Pilih pasangan** (ETH sudah dipilih; token kedua masih **Pilih token**).

### **4. Masukkan jumlah yang ingin didepositkan**

![amounts](.gitbook/assets/uniswap-amounts-id.png)

Contoh jumlah deposit (100 USDC / 0,067174930171934817 ETH).

### **5. Setelah jumlah diisi, tombol utama adalah Hubungkan wallet**

Tanpa wallet tersambung, tombol Review/Create tidak muncul. Setelah menghubungkan wallet, tinjau posisi lalu konfirmasi di wallet.

![review](.gitbook/assets/uniswap-review-id.png)

Setelah jumlah diisi, tombol utama adalah **Hubungkan wallet** (tidak ada layar Review/Create tanpa wallet).

## FAQ

### **Q: What happens to my assets after I add liquidity?**

**A:** You receive LP tokens and earn a share of the trading fees on that pair (typically 0.3%). Fees accrue in the pool and are included when you withdraw.

### **Q: Why is the add-liquidity button greyed out?**

**A:** Common causes:

* The wallet is not connected (for example, MetaMask).
* The token balance is too low.
* The contract has not been approved to spend the tokens.
* The amount is 0 or invalid.

### **Q: Why did I receive fewer tokens than I deposited when I withdrew?**

**A:** Impermanent loss or price movement can change the ratio. If one token has risen sharply, you typically withdraw more of the token that lagged and less of the token that outperformed.

### **Q: Can I exit at any time after adding liquidity?**

**A:** Yes, but you will pay gas. You withdraw both tokens at the current pool ratio (including any accrued fees).

### **Q: Why does one token in the pair show “-”?**

**A:** It may be a new token or a pool with little liquidity. Be careful — pools like this can be very risky.

## Terhubung dengan GTokenTool

* **Telegram**: [https://t.me/gtokentool](https://t.me/gtokentool)
* **Twitter (X)**: [https://x.com/gtokentool](https://x.com/gtokentool)
* **Docs**: [https://docs.gtokentool.com/id](https://docs.gtokentool.com/id)
* **GitHub**: [https://github.com/Gtokentool/docs/blob/master/SUMMARY.md](https://github.com/Gtokentool/docs/blob/master/SUMMARY.md)
* **YouTube**: [https://www.youtube.com/@GTokenTool](https://www.youtube.com/@GTokenTool)

> **Peringatan risiko dan penafian**
>
> GTokenTool dapat mengubah, menyesuaikan, atau menarik pemberitahuan ini kapan saja atas kebijakannya sendiri dan karena alasan apa pun, tanpa pemberitahuan sebelumnya.
>
> Informasi di atas hanya untuk referensi. GTokenTool tidak merekomendasikan atau menjamin aset virtual, produk, atau promosi apa pun di platform ini. Harga aset virtual sangat fluktuatif; perdagangan mengandung risiko signifikan. **Berinvestasilah dengan hati-hati.**
