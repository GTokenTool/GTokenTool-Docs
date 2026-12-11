---
description: Snapshot cepat pemegang token untuk referensi data, mempermudah pengelolaan kapitalisasi pasar atau airdrop massal
---

# Snapshot token

**Alat snapshot token GTokenTool** dirancang untuk proyek, developer, dan pengelola komunitas guna mengekstrak alamat pemegang dan saldo secara akurat pada ketinggian blok tertentu. Alat ini **efisien dan stabil, mudah dipakai, dan transparan**, mendukung ekspor rincian on-chain sekali klik. Sangat berguna untuk airdrop token, filter whitelist, dividen pemegang, dan voting tata kelola komunitas.

## Persiapan

* Siapkan alamat kontrak token.
* Pastikan blok atau titik waktu snapshot (mengikuti tampilan halaman).
* Alat ini hanya membaca; tidak perlu menghubungkan dompet.

## Langkah operasi

### 1. Hubungkan mainnet dan isi token

Buka [Snapshot token](https://gtokentool.com/tool/snapshot?chainId=56), hubungkan dompet, dan isi alamat kontrak token yang akan di-snapshot; jika perlu snapshot pada blok historis, isi juga nomor blok.

<figure><img src="../.gitbook/assets/batch2-snap-token.png" alt=""><figcaption><p>Isi alamat token; nomor blok opsional</p></figcaption></figure>

### 2. Klik "Cari"

Pencarian membaca alamat pemegang dan saldo, lalu hasilnya tampil di daftar bawah.

<figure><img src="../.gitbook/assets/batch2-snap-result.png" alt=""><figcaption><p>Hasil pencarian: alamat pemegang dan saldo</p></figcaption></figure>

### 3. Filter daftar

Filter berdasarkan jumlah kepemilikan, alamat, dan kondisi lain untuk membuang alamat yang tidak diperlukan.

<figure><img src="../.gitbook/assets/batch2-snap-table.png" alt=""><figcaption><p>Filter daftar pemegang</p></figcaption></figure>

### 4. Snapshot sekarang dan ekspor

Setelah daftar dipastikan, klik "Snapshot sekarang"; tabel bisa diekspor untuk airdrop atau dividen berikutnya.

<figure><img src="../.gitbook/assets/batch2-snap-bottom.png" alt=""><figcaption><p>Snapshot sekarang dan ekspor daftar</p></figcaption></figure>

## Hasil dan catatan

* Snapshot mengekspor alamat pemegang dan saldo pada suatu blok; umum dipakai untuk daftar airdrop.
* Hasilnya adalah data on-chain; hanya baca dan gratis.
* Periksa alamat token dan blok snapshot sebelum mengekspor.

## FAQ

### Q: Apa fungsi snapshot token?

**A:** Mengambil gambar saldo semua alamat pemegang pada ketinggian blok tertentu, untuk airdrop, dividen, statistik whitelist, dan sejenisnya.

### Q: Token apa yang didukung?

**A:** Semua token standar BEP-20 di BSC; masukkan alamat kontrak untuk snapshot.

### Q: Apakah snapshot perlu otorisasi atau gas?

**A:** Tidak. Ini kueri baca on-chain; tidak mentransfer, tidak on-chain, dan tanpa biaya.

### Q: Apakah hasil snapshot akurat?

**A:** Data dibaca langsung dari informasi blok on-chain, akurat, dan bisa dicocokkan dengan BscScan.

### Q: Apakah hasil bisa diekspor?

**A:** Bisa diekspor sebagai tabel Excel berisi alamat dompet, saldo, jumlah kepemilikan, dan rincian lain.

### Terhubung dengan GTokenTool <a href="#lian-jie-gtokentool" id="lian-jie-gtokentool"></a>

* **Komunitas Telegram**: [klik untuk masuk grup resmi](https://t.me/gtokentool)
* **Twitter (X)**: [ikuti kami untuk kabar terbaru](https://x.com/gtokentool)
* **Dokumentasi resmi**: [buka dokumentasi GitBook](https://docs.gtokentool.com/)
* **Kode open source**: [kunjungi repositori GitHub](https://github.com/GTokenTool/GTokenTool-Docs)
* **Tutorial video**: [berlangganan kanal YouTube](https://www.youtube.com/@GTokenTool)

> Peringatan risiko dan penafian
>
> GTokenTool berhak mengubah, memodifikasi, atau membatalkan pengumuman ini kapan saja dengan alasan apa pun tanpa pemberitahuan sebelumnya.
>
> Informasi di atas hanya untuk referensi. GTokenTool tidak merekomendasikan atau menjamin aset virtual, produk, atau promosi apa pun di platform ini. Harga aset virtual sangat fluktuatif, dan investasi serta perdagangan aset virtual mengandung risiko besar. **Berinvestasilah dengan hati-hati.**
