---
description: "Perbedaan mekanisme 7 jenis token GTokenTool dan saran memilihnya: standar, dividen black hole, buyback marketing, dividen pemegang, dividen LP, bunga pemegang, dividen NFT"
---

# Jenis token (7 jenis)

Pilih sekali di bagian "Pilih jenis token" pada halaman pembuatan; jenis menentukan mekanisme transaksi dan struktur biaya kontrak. Salah memilih jenis berarti harus deploy ulang, jadi cocokkan dulu kebutuhan Anda dengan tabel berikut.

## Tutorial video

{% embed url="https://youtu.be/ez5duspVQEc" %}

| Jenis | Mekanisme | Cocok untuk | Biaya BSC | Catatan |
| --- | --- | --- | --- | --- |
| [Token standar](../evm/start/duo-lian-zhi-chi.md) | Tanpa pajak transaksi, tanpa mekanisme tambahan, kontrak bersih | Proyek yang butuh kontrak umum dan akan mengoperasikannya sendiri | 0,05 BNB | Dikenali sebagai token standar oleh dompet, DEX, dan block explorer |
| [Dividen black hole](black-hole-dividends.md) | Pajak transaksi dikirim ke alamat black hole untuk dibakar, lalu menjadi bobot dividen pemegang | Ingin model deflasi dan memanfaatkan volume transaksi untuk pemegang | 0,01 BNB; dipotong 0,25% saat transaksi | Logika kompleks, gas transaksi lebih tinggi, tidak disarankan di chain ber-gas mahal |
| [Buyback marketing](liquidity-generator-token.md) | Pajak transaksi masuk ke dompet marketing dan otomatis buyback untuk menambah likuiditas | Punya anggaran promosi jangka panjang dan butuh dana operasional berkelanjutan | 0,05 BNB | Pajak beli dan jual bisa diatur terpisah |
| [Dividen pemegang](baby-token.md) | Pajak transaksi dibagikan ke pemegang dalam token utama sesuai porsi kepemilikan | Proyek berbasis komunitas, mendorong kepemilikan jangka panjang | 0,05 BNB | Bisa mengatur ambang pembagian dan minimum kepemilikan; gas lebih tinggi |
| [Tambah pool (dividen LP)](add-pool-lp-dividend-token.md) | Pajak transaksi dibagikan ke pemegang LP sesuai proporsi | Ingin memperdalam pool dan menurunkan slippage | 0,05 BNB | Pengguna harus menambah likuiditas lebih dulu agar punya LP untuk dibagikan |
| [Bunga pemegang (majemuk)](interest-bearing-token.md) | Cukup dipegang di dompet, saldo otomatis berbunga majemuk dan bertambah seiring waktu | Mendorong kepemilikan jangka panjang tanpa buru-buru menjual | 0,05 BNB | Parameter bisa diubah sebelum bunga berjalan, terkunci setelah dimulai; jika dimatikan tidak berbunga dan bisa dinyalakan lagi nanti |
| [Dividen NFT + dividen LP](nft-dividend-token.md) | Pajak transaksi dibagikan ke pemegang NFT dan LP sekaligus | Sudah punya komunitas NFT dan ingin mengikat NFT dengan token | 0,05 BNB | Perlu kontrak NFT lebih dulu; bobot dividen NFT dan LP bisa diatur |

Harga di tabel adalah token standar BSC. ETH, Base, dan Arbitrum 0,02 ETH; X Layer 0,2 OKB; Core 1 CORE; chain dan jenis lain mengikuti halaman pembuatan. Gas on-chain dihitung terpisah. Rentang jenis yang benar-benar tersedia di setiap chain mengikuti halaman pembuatan.

## Cara memilih: jawab tiga pertanyaan

1. **Butuh pajak transaksi?** Jika tidak, pilih token standar — kontrak lebih sederhana dan integrasi alat berikutnya lebih bebas.
2. **Pajak dibagikan ke siapa?** Ke pemegang → dividen pemegang; untuk promosi → buyback marketing; untuk memperdalam pool → dividen LP; untuk deflasi → dividen black hole.
3. **Punya aset lain?** Jika ada komunitas NFT, bisa ditambah dividen NFT; jika ingin efek bunga majemuk, pilih bunga pemegang.

## Pajak bukan potongan platform

Potongan 0,25% dari nilai transaksi pada dividen black hole dijalankan oleh kontrak token dan berbeda dari biaya layanan platform. Biaya layanan platform hanya dipungut sekali saat deploy; rinciannya di [Biaya layanan](../fu-wu-fei-yong.md).

## FAQ

### Q: Setelah memilih jenis berpajak, apakah tarif bisa diubah?

Tergantung apakah kontrak jenis tersebut menyediakan pintu masuk pengubahan; halaman pembuatan akan menandainya. Untuk jenis tanpa pintu pengubahan, tarif sudah tetap saat deploy.

### Q: Kapan parameter token bunga majemuk terkunci?

Parameter distribusi bisa diubah sebelum bunga berjalan; begitu bunga dimulai, parameter terkunci dan tidak bisa diubah. Mematikan bunga hanya menghentikan penambahan bunga, dan bisa dinyalakan lagi nanti.

### Q: Bisakah menerbitkan token standar dan token dividen di chain yang sama?

Bisa. Keduanya deploy terpisah, menghasilkan dua kontrak yang tidak saling terkait, dan masing-masing dikenakan biaya layanan sekali.

### Q: Bagaimana menggabungkan jenis dan chain?

Jenis berlaku di semua chain EVM dan alurnya sama. Pilih jenis di halaman ini, lalu pilih chain dan pintu masuk di [tutorial penerbitan per chain](biao-zhun-dai-bi/README.md).

