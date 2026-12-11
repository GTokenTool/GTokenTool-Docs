---
description: Jenis pool, otoritas, dan perbedaan pasar internal vs penerbitan sekali klik yang perlu dipahami pemula Solana sebelum menerbitkan token dan menambah pool.
---

# Hal dasar yang wajib diketahui pemula Solana

Sebelum membuat token dan likuiditas Solana, pahami dulu jenis pool, arti otoritas, serta perbedaan "pasar internal" dan "penerbitan sekali klik" agar tidak banyak tersandung.

## Persiapan

1. Dompet sudah terpasang (lihat [tutorial memasang Phantom](https://docs.gtokentool.com/solana/auxiliary-tutorial/phantom-wallet-installation)).
2. Sedikit SOL di dompet untuk biaya jaringan dan biaya layanan alat.
3. Jelas tujuan Anda: penerbitan standar + buat pool sendiri, atau permainan pasar internal seperti Pump.

## Poin penting

### Jenis pool umum (konteks Raydium)

* **AMM / AMM V4 (sering disebut pool standar V2)**: terkait market OpenBook; saat memilih AMM V4 di GTokenTool CreatePool, market bisa dibuat otomatis. Jalur tradisional lemah mendukung Token-2022.
* **CPMM**: pool constant product yang lebih baru, umumnya **tidak perlu** membuat OpenBook sendiri, lebih cocok untuk Token-2022.
* **CLMM**: likuiditas terpusat (mirip konsep Uniswap V3), bisa mengatur rentang harga, parameternya lebih kompleks, dan bisa dipakai untuk rentang market making yang lebih "stabil".

Di GTokenTool semua pintu ini ada di [CreatePool](https://sol.gtokentool.com/zh-CN/liquidityManagement/CreatePool).

### Fungsi masing-masing otoritas

* **Lepas otoritas update**: nama, logo, dan metadata lain tidak bisa diubah.
* **Lepas otoritas freeze**: akun token pemegang tidak bisa dibekukan; banyak DEX mensyaratkan freeze sudah dilepas saat membuat pool.
* **Lepas otoritas mint**: token baru tidak bisa dicetak; total supply tetap.

Setelah dilepas umumnya **tidak bisa dipulihkan**; rencanakan sebelum menerbitkan.

### Pasar internal vs penerbitan sekali klik

| Jenis | Pool | Kepemilikan token | Kendali |
| -------------- | -------------------- | --------------- | -------- |
| Penerbitan pasar internal (seperti Pump) | Biasanya ditangani kurva protokol/mekanisme internal | Proyek belum tentu memegang seluruh peredaran di awal | Banyak batasan mekanisme |
| Penerbitan sekali klik (SPL) | Perlu [CreatePool](https://sol.gtokentool.com/zh-CN/liquidityManagement/CreatePool) sendiri | Token umumnya masuk dompet Anda dulu | Otoritas dan tambah pool lebih mandiri |

### Apakah menambah pool harus menghabiskan seluruh supply?

Tidak. Setoran pertama bisa sebagian dari total supply; berapa yang disisakan Anda tentukan sendiri (jangan melebihi saldo dompet dan batas supply).

### Apakah pool bisa dibeli sampai 0?

Pada constant product, token di pool berkurang seiring pembelian dan harga naik, secara teori mendekati 0 dan tidak "habis dibeli". **Jangan** mentransfer token langsung ke alamat pool sebagai pengisian; transfer yang salah bisa menyebabkan kerugian.

### Uang pembeli masuk ke dompet siapa?

Dana pembelian masuk ke **cadangan pool**, bukan otomatis ke alamat proyek. Jika proyek ingin mencairkan lewat likuiditas, harus menariknya sesuai aturan dengan [hapus likuiditas](../liquidity-management/remove-liquidity.md) (selama punya LP dan belum dibakar/dikunci).

## FAQ

### Q: Bagaimana mencegah penarikan pool?

**A:** Bisa [membakar likuiditas](../liquidity-management/burn-liquidity.md) atau [mengunci LP](../lock/create-lock.md); keduanya berbeda: bakar melepaskan hak selamanya, kunci berarti tidak bisa disentuh sampai jatuh tempo.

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
