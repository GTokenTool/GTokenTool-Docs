# Tron: kumpulkan aset massal

Alat kumpulkan aset massal GTokenTool dipakai untuk mengumpulkan TRX atau TRC-20 dari banyak dompet ke satu alamat: tempel private key dompet sumber, atur tujuan dan jumlah, alat menandatangani dan mengirim per transaksi.

Biaya layanan platform **2 TRX / alamat yang dikumpulkan**, energy jaringan dihitung terpisah; jika alamat sumber tidak punya energy, alat menyewa **65.000** energy lebih dulu sebelum mengirim. Private key hanya dipakai di memori halaman ini untuk tanda tangan lokal.

## Tutorial video

{% embed url="https://youtu.be/yYtEoT5L_wA" %}

## Persiapan

1. Satu alamat tujuan penerima aset.
2. Daftar private key dompet sumber, satu per baris; disarankan hanya memakai dompet sementara khusus pengumpulan, jangan menempel private key dompet utama.
3. Setiap dompet sumber membayar biaya jaringan sendiri; alamat dengan saldo tidak cukup untuk biaya layanan akan dicatat sebagai anomali.
4. Saat mengumpulkan TRC-20 siapkan alamat kontrak token; saat mengumpulkan TRX biarkan kosong.

## Langkah operasi

### 1. Buka halaman pengumpulan

Buka halaman: [https://tron.gtokentool.com/collect](https://tron.gtokentool.com/collect)

Pengumpulan massal tidak perlu menghubungkan dompet utama: aset berasal dari private key yang Anda tempel, alamat tujuan diisi terpisah.

### 2. Atur tujuan pengumpulan

* **Alamat kontrak token**: kosong berarti mengumpulkan TRX; isi alamat kontrak TRC-20 berarti mengumpulkan token tersebut. Saat mengumpulkan TRC-20, TRX di dompet tidak ikut dipindahkan.
* **Kumpulkan ke**: alamat penerima aset; semua dompet sumber dikirim ke sini.
* **Berapa per dompet**: kosong berarti mengumpulkan **seluruh saldo** aset saat ini; bisa juga diisi jumlah tetap.

Saat mengumpulkan TRX, biaya layanan dan biaya bandwidth dipotong dari dompet sumber.

<figure><img src="../.gitbook/assets/en-tron2-collect-target.png" alt="Atur tujuan pengumpulan"><figcaption><p>Isi alamat pengumpulan dan jumlah per dompet</p></figcaption></figure>

### 3. Impor dompet sumber

Tempel private key dompet di kotak private key, satu per baris; bisa juga dipisahkan koma atau spasi.

Private key hanya dipakai di memori halaman ini untuk tanda tangan lokal: tidak diunggah, tidak ditulis ke penyimpanan browser, tidak dikirim ke server mana pun. Isi hanya dompet sementara khusus pengumpulan, jangan private key dompet utama.

<figure><img src="../.gitbook/assets/en-tron2-collect-import.png" alt="Impor dompet sumber"><figcaption><p>Satu private key per baris; private key hanya ditandatangani lokal</p></figcaption></figure>

### 4. Periksa biaya dan alamat anomali

* **Biaya layanan**: 2 TRX per alamat yang dikumpulkan; halaman merangkum lebih dulu.
* **Energy jaringan**: dihitung terpisah. Jika alamat sumber tidak punya energy, alat menyewa 65.000 energy lebih dulu; saat mengumpulkan TRX, biaya ini dipotong dari dompet sumber.

Alamat yang saldonya tidak cukup untuk biaya layanan dicantumkan sebagai anomali dan tidak langsung ditandatangani.

<figure><img src="../.gitbook/assets/en-tron2-collect-fee.png" alt="Periksa biaya"><figcaption><p>Periksa biaya 2 TRX / alamat lalu klik "Mulai kumpulkan"</p></figcaption></figure>

### 5. Mulai pengumpulan

Klik "Mulai kumpulkan" dan konfirmasi sesuai petunjuk. Transaksi dikirim per 5 transaksi per batch; saat memeriksa saldo, 4 alamat diproses paralel.

"Berapa per dompet" yang kosong berarti seluruh saldo; jika diisi jumlah tetap, setiap dompet sumber hanya mengirim jumlah tersebut dan sisanya tetap di dompet asal.

{% hint style="warning" %}
Jika jumlah tidak diisi, alat ini memindahkan seluruh aset di dompet. Untuk penggunaan pertama, jalankan dulu dengan satu dompet kecil, pastikan alamat tujuan dan jumlah tidak salah, baru perbesar.
{% endhint %}

## Hasil dan catatan

* Biaya layanan 2 TRX per alamat yang dikumpulkan; energy jaringan dihitung terpisah.
* Mengumpulkan TRC-20 tidak sekaligus memindahkan TRX di dompet; mengumpulkan TRX memotong biaya layanan dan bandwidth.
* "Berapa per dompet" kosong berarti seluruh saldo; jumlah tetap menyisakan sisanya di dompet asal.
* Jika alamat sumber tidak punya energy, 65.000 energy disewa lebih dulu; saat mengumpulkan TRX, biaya ini dipotong dari dompet sumber.
* Private key hanya dipakai di memori halaman untuk tanda tangan, tidak diunggah ke server dan tidak ditulis ke penyimpanan browser.

## FAQ

### Q: Apakah private key diunggah?

**A:** Tidak. Private key hanya ada di memori halaman; transaksi dibangun dan ditandatangani di browser, yang disiarkan hanya transaksi yang sudah ditandatangani.

### Q: Mengapa harus mencoba dengan alamat kecil dulu?

**A:** Pengumpulan memindahkan aset nyata sesuai private key yang Anda tempel. Menjalankan satu alamat kecil dulu memastikan alamat tujuan dan jumlah benar sebelum menjalankan seluruh daftar.

### Q: 2 TRX untuk apa?

**A:** Itu biaya layanan mengumpulkan satu alamat. Energy jaringan untuk transfer adalah biaya lain; jika alamat sumber tidak punya energy, energy disewa sementara.

### Q: Apakah bisa menyisakan sedikit saldo?

**A:** Bisa; isi jumlah tetap di "Berapa per dompet", sisanya tetap di dompet asal.

### Q: Apakah mengumpulkan TRC-20 ikut memindahkan TRX?

**A:** Tidak. Mengumpulkan TRC-20 hanya memindahkan token tersebut; TRX di dompet baru tersentuh saat mengumpulkan TRX.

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
