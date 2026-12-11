---
description: "Komponen chain Sui: blockchain, token, konsensus, dan jaringan."
---

# Komponen jaringan Sui

Sui diucapkan `swē`, berasal dari kata Jepang untuk elemen air; pengaruh ini terlihat pada nama blockchain, token (SUI dan MIST), serta citra merek. Artikel ini menjelaskan beberapa komponen inti platform Sui agar pemula cepat membangun pemahaman menyeluruh.

## Tutorial video

{% embed url="https://www.youtube.com/watch?v=DC1uqo8N6UU" %}

## Isi utama

Dalam dokumen ini, Sui merujuk pada seluruh bagian sistem blockchain: blockchain itu sendiri, berbagai jaringan (misalnya Mainnet), aktivitas on-chain (transaksi dan objek), entitas terdistribusi yang memvalidasi aktivitas (validator), serta full node yang mengeksekusi transaksi.

### Blockchain Sui

Sui adalah blockchain Layer 1 yang memakai token native SUI di jaringannya sendiri untuk memvalidasi konsistensi transaksi. Ethereum (ETH) dan Bitcoin (BTC) juga Layer 1; Polygon (MATIC) yang bergantung pada infrastruktur Layer 1 termasuk Layer 2.

### Token SUI

Token native Sui adalah SUI. Transaksi on-chain biasanya melibatkan bagian kecil SUI; untuk memudahkan perhitungan, Sui menyediakan MIST: **1 SUI = 100.000.000 MIST**. Pemrosesan dan penyimpanan transaksi memerlukan gas, dibayar dengan SUI (atau MIST).

### Konsensus delegated proof of stake

Sui memakai delegated proof of stake (DPoS) untuk memvalidasi transaksi. Validator perlu memegang sejumlah SUI di mainnet (dana sendiri atau kerja sama dengan Sui Foundation) sebagai bukti tanggung jawab keamanan jaringan, sekaligus menghindari konsumsi energi besar seperti blockchain awal.

### Jaringan Sui

Sui memiliki beberapa jaringan dengan kegunaan berbeda:

* **Mainnet:** jaringan untuk transaksi produksi; transaksi dan aset nyata ada di mainnet.
* **Testnet:** jaringan bertahap untuk jaminan kualitas; developer menguji kode sebelum rilis resmi.
* **Devnet:** jaringan pengembangan yang lebih tidak stabil untuk mencoba fitur terbaru.
* **Localnet:** menjalankan jaringan Sui di komputer lokal, cocok untuk pengembangan dan debugging di lingkungan terkendali.

## Ringkasan poin

* Sui adalah chain publik Layer 1 dengan token native SUI dan unit terkecil MIST (1 SUI = 100 juta MIST).
* Operasi on-chain memerlukan gas; untuk pengujian gunakan Testnet / Devnet; aset nyata hanya di Mainnet.
* Untuk penerbitan token, transfer massal, dan operasi nyata, lihat tutorial terkait; halaman ini hanya penjelasan konsep.

## FAQ

### Q: Apa hubungan SUI dan MIST?

**A:** MIST adalah unit terkecil SUI; 1 SUI sama dengan 100.000.000 MIST.

### Q: Apakah SUI testnet bernilai?

**A:** Tidak. SUI di Testnet / Devnet hanya untuk pengujian dan tidak bisa dipakai di mainnet.

### Q: Pemula sebaiknya memakai jaringan mana?

**A:** Operasi nyata memakai Mainnet; belajar dan menguji memakai Testnet atau Devnet agar tidak salah operasi di mainnet.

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
