---
description: Langkah lengkap menambah likuiditas token TON di STON.fi dan menghasilkan LP Token.
---

# STON.fi: membuat token likuiditas

STON.fi adalah salah satu bursa terdesentralisasi AMM utama di TON, mendukung pembuatan pool, penambahan, dan penarikan likuiditas dengan TON dan Jetton apa pun. Setelah menambah likuiditas Anda memperoleh LP Token yang mewakili porsi di pool; biaya transaksi tercermin pada nilai LP Token.

Tutorial ini mengikuti urutan "hubungkan dompet → pilih token → masukkan jumlah → konfirmasi" untuk menjelaskan alur lengkap menambah likuiditas dan menghasilkan LP Token di STON.fi.

## Persiapan

1. Dompet TON: Tonkeeper ([tutorial pemasangan](https://docs.gtokentool.com/ton-jiao-cheng/tonkeeper-qian-bao-an-zhuang-jiao-cheng)), OpenMask, atau MyTonWallet.
2. TON mainnet untuk gas; disarankan menyiapkan minimal 5–10 TON.
3. Pasangan token yang akan diberi likuiditas; nilai kedua sisi kira-kira sama.
4. Pastikan alamat kontrak token dan jumlah; membuat pool termasuk gas biasanya memerlukan sekitar 1,7 TON tambahan, dompet minimal 2,7 TON untuk memulai transaksi.
5. Keamanan: unduh dompet dari kanal resmi, uji dengan nominal kecil sebelum dana besar; simpan seed phrase offline.

## Langkah operasi

### 1. Hubungkan dompet

Buka situs resmi STON.fi: [https://app.ston.fi/pools](https://app.ston.fi/pools), klik `Connect Wallet` di kanan atas untuk menghubungkan dompet.

<figure><img src="../.gitbook/assets/en-ton2-ston-pools.png" alt=""><figcaption></figcaption></figure>

Muncul daftar dompet; pilih Tonkeeper, lalu popup ekstensi dompet muncul; klik hubungkan dompet.

<figure><img src="../.gitbook/assets/en-ton2-ston-connect.png" alt=""><figcaption></figcaption></figure>

<figure><img src="../.gitbook/assets/en-ton2-ston-tonkeeper.png" alt=""><figcaption></figcaption></figure>

<figure><img src="../.gitbook/assets/4 (24).png" alt=""><figcaption></figcaption></figure>

### 2. Hasilkan likuiditas

Klik `Add liquidity` di halaman dan pilih token yang akan ditambahkan ke pool.

<figure><img src="../.gitbook/assets/en-ton3-ston-addliquidity.png" alt=""><figcaption></figcaption></figure>

Masukkan alamat kontrak token dan tentukan jumlah token yang akan ditambahkan.

<figure><img src="../.gitbook/assets/en-ton2-ston-addliquidity.png" alt=""><figcaption></figcaption></figure>

### 3. Konfirmasi transaksi

Setelah yakin, klik `Confirm`; dompet muncul dan konfirmasi di dompet.

## Hasil dan catatan

* Likuiditas berhasil ditambahkan jika setelah konfirmasi dompet LP Token terkait terlihat di halaman pool.
* Membuat pool termasuk gas biasanya memerlukan sekitar 1,7 TON tambahan; dompet minimal 2,7 TON untuk memulai transaksi.
* Nilai LP Token berubah mengikuti rasio aset di pool — fenomena normal pool AMM, termasuk impermanent loss; pendapatan biaya tercermin pada pertumbuhan nilai LP Token dan tidak ditampilkan terpisah oleh STON.fi.
* Jika tidak ingin mengoperasikan langsung di STON.fi, situs TON GTokenTool juga menyediakan alat likuiditas dengan biaya layanan 2 TON/operasi, gas on-chain terpisah: [buat likuiditas](https://ton.gtokentool.com/fluidity/create) · [tambah likuiditas](https://ton.gtokentool.com/fluidity/add) · [hapus likuiditas](https://ton.gtokentool.com/fluidity/remove) · [bakar likuiditas](https://ton.gtokentool.com/fluidity/burn)

## FAQ

### Q: Logo token tidak muncul di STON?

**A:** Perlu mengajukan permohonan di STON dan pool harus memiliki likuiditas lebih dari 10.000 U agar masuk daftar default STON dan memperoleh logo. Tautan pengajuan: [https://docs.google.com/forms/d/e/1FAIpQLScGTZjf5DVRutqykFKF477MHoFS9-qzPhkdbOKmo_hZn66FVA/viewform](https://docs.google.com/forms/d/e/1FAIpQLScGTZjf5DVRutqykFKF477MHoFS9-qzPhkdbOKmo_hZn66FVA/viewform)

### Q: Muncul saldo tidak cukup saat membuat likuiditas?

**A:** Membuat pool di STON termasuk gas memerlukan sekitar 1,7 TON tambahan; dompet minimal 2,7 TON untuk memulai transaksi.

### Q: Apakah trading di STON dikenakan biaya?

**A:** Setiap transaksi dikenakan biaya 0,3%: 0,2% menambah ukuran pool dan dibayarkan ke penyedia likuiditas, 0,1% dibayarkan ke protokol STON.fi.

### Q: Mengapa nilai LP Token saya berubah?

**A:** Ini fenomena normal pool AMM; nilainya berubah mengikuti rasio aset di pool, termasuk impermanent loss.

### Q: Mengapa pendapatan tidak terlihat setelah menambah likuiditas?

**A:** Pendapatan tercermin pada pertumbuhan nilai LP Token itu sendiri; STON.fi tidak menampilkan pendapatan biaya terpisah.

### Q: Berapa likuiditas minimum?

**A:** Secara teori tanpa batas minimum, tetapi jika porsi gas terlalu tinggi tidak ekonomis; disarankan minimal senilai 10 TON.

## Terhubung dengan GTokenTool <a href="#lian-jie-gtokentool" id="lian-jie-gtokentool"></a>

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
