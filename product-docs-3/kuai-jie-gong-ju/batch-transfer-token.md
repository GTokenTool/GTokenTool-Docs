---
description: Mengirim token dari satu alamat ke banyak penerima sekaligus. Mendukung impor CSV dan alokasi tetap atau berbeda-beda, dengan banyak transfer dalam satu batch transaksi.
---

# Transfer massal / airdrop

Alat transfer massal dirancang untuk developer dan proyek yang perlu mendistribusikan token dalam jumlah besar dan berulang. Dengan antarmuka sederhana, seluruh alur dari impor alamat hingga konfirmasi transfer bisa selesai dalam satu menit.

## Tutorial video

{% embed url="https://youtu.be/_h8hc6uVms8" %}

## Persiapan

* Hubungkan dompet dan pastikan jaringan; siapkan koin native untuk gas dan biaya layanan.
* Siapkan aset yang akan dikirim: kosongkan alamat token untuk koin native, atau isi alamat token ERC-20 / BEP-20.
* Susun alamat dan nominal: file CSV / TXT, atau tempel langsung "alamat,nominal" satu baris satu entri.
* Biaya layanan 0,01 koin native / 200 alamat per batch, dihitung per batch.

## Langkah operasi

### 1. Hubungkan dompet

Buka [Airdrop massal](https://gtokentool.com/sendertoken?chainId=56), hubungkan dompet, dan pastikan jaringan.

<figure><img src="../.gitbook/assets/en-batch2-send-connect.png" alt=""><figcaption><p>Hubungkan dompet dan pastikan jaringan</p></figcaption></figure>

### 2. Isi penerima dan daftar

Jika alamat token dikosongkan, yang dikirim adalah koin native; jika diisi alamat ERC-20, otorisasi dilakukan sekali sesuai total nominal. Alamat dan nominal bisa diunggah lewat CSV/TXT atau ditempel langsung, satu baris satu entri.

<figure><img src="../.gitbook/assets/en-batch2-send-list.png" alt=""><figcaption><p>Isi alamat dan nominal; jumlah entri valid tampil di kanan</p></figcaption></figure>

### 3. Periksa biaya layanan lalu kirim

Lebih dari 200 alamat akan otomatis dibagi per batch, dan biaya layanan dipungut per batch; periksa nominal lalu klik kirim dan konfirmasi setiap batch di dompet.

<figure><img src="../.gitbook/assets/en-batch2-send-submit.png" alt=""><figcaption><p>Periksa biaya layanan lalu kirim</p></figcaption></figure>

## Hasil dan catatan

* Setiap batch maksimal 200 alamat; kelebihan otomatis dipecah dan setiap batch dikonfirmasi sekali.
* ERC-20 hanya diotorisasi sekali di batch pertama, batch berikutnya memakai ulang; koin native tidak perlu otorisasi.
* Biaya layanan dipungut per batch, tidak bergantung jumlah alamat; gas dibayar terpisah.
* Sebelum mengirim, alamat dan nominal divalidasi; format yang salah ditandai sebelum pembayaran.

## FAQ

### Q: Apa itu transfer massal?

**A:** Mengirim token ke banyak alamat sekaligus dalam satu proses, hemat waktu dan gas.

### Q: Bagaimana biayanya?

**A:** Setiap 200 alamat dikenakan 0,01 BNB, lebih murah daripada transfer satu per satu.

### Q: Apakah bisa mengirim BNB?

**A:** Bisa; alat ini mendukung transfer massal token maupun BNB.

### Q: Apakah dana kembali jika pengiriman gagal?

**A:** Nominal yang gagal otomatis dikembalikan; bagian yang sudah berhasil tidak ditarik kembali.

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

