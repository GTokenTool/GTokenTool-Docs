---
description: "Kumpulkan aset massal Sui: aset dari banyak dompet dikumpulkan ke satu alamat."
---

# Sui: kumpulkan aset massal

Mode "banyak ke satu" pada distribusi massal GTokenTool dipakai untuk mengumpulkan aset dari **banyak dompet** ke **satu alamat tujuan**. Impor private key dompet sumber dan isi alamat penerima untuk menjalankan massal; cocok untuk menarik SUI atau token yang tersebar di banyak dompet.

Biaya layanan platform **0,1 SUI / dompet sumber**, gas jaringan terpisah. Setiap dompet sumber memerlukan minimal 0,102 SUI (0,1 biaya layanan + 0,002 cadangan gas); dompet di bawah saldo tersebut dilewati.

## Tutorial video

{% embed url="https://www.youtube.com/watch?v=DC1uqo8N6UU" %}

## Persiapan

1. Pasang dompet Sui Wallet (kini Slush): [Tutorial memasang dan memakai dompet Sui Wallet](sui-wallet-qian-bao-an-zhuang-shi-yong-jiao-cheng.md).
2. Private key dompet yang akan dikumpulkan (satu per baris).
3. Alamat penerima pengumpulan (semua aset dompet sumber dikirim ke sini).
4. Setiap dompet sumber menyisakan sedikit SUI untuk gas dan biaya layanan.

## Langkah operasi

### 1. Buka halaman banyak ke satu

Kumpulkan aset massal: [https://sui.gtokentool.com/zh-CN/batchTool/batchTransfer/manyToOne](https://sui.gtokentool.com/zh-CN/batchTool/batchTransfer/manyToOne)

Pastikan jaringan "Mainnet" di kanan atas; bisa juga beralih dari "Modul ini" di kanan.

<figure><img src="../.gitbook/assets/en-sui3-sui-header.png" alt="Hubungkan dompet di kanan atas"><figcaption><p>Pastikan mainnet di kanan atas dan klik "Hubungkan dompet"</p></figcaption></figure>

### 2. Pilih token dan isi alamat penerima

* **Token**: pilih SUI atau token tertentu yang akan dikumpulkan;
* **Alamat penerima pengumpulan**: semua token dompet dikirim ke sini;
* **Jumlah per dompet**: kosong berarti semua; jika kosong, SUI native dipotong gas lebih dulu.

<figure><img src="../.gitbook/assets/en-sui3-sweep-settings.png" alt="Pengaturan pengumpulan"><figcaption><p>Pengaturan: token, alamat penerima, jumlah per dompet</p></figcaption></figure>

### 3. Konfirmasi biaya layanan

Biaya layanan dipungut per dompet sumber (0,1 SUI / dompet) dan dibayar bersama transaksi pengumpulan dompet tersebut. Halaman menampilkan perkiraan total biaya layanan; dompet dengan saldo kurang, dilewati, atau gagal tidak dikenakan biaya.

<figure><img src="../.gitbook/assets/en-sui3-sweep-fee.png" alt="Biaya layanan"><figcaption><p>Biaya layanan: 0,1 SUI / dompet sumber</p></figcaption></figure>

### 4. Impor dompet sumber

Di "Impor dompet sumber" tempel satu private key per baris, atau unggah file; mendukung format `suiprivkey…`, Base64, atau Hex. Private key hanya dipakai di memori lokal untuk tanda tangan; tidak diunggah dan tidak ditulis ke penyimpanan browser.

<figure><img src="../.gitbook/assets/en-sui3-sweep-import.png" alt="Impor dompet sumber"><figcaption><p>Impor dompet sumber: private key hanya ditandatangani lokal</p></figcaption></figure>

### 5. Mulai pengumpulan

Klik "Mulai kumpulkan"; tanda tangani dan kirim per batch secara lokal; halaman menampilkan jumlah dompet yang dikenali dan hasil eksekusi.

## Hasil dan catatan

* Setelah berhasil, saldo alamat penerima bertambah dan transaksi bisa dicari di Suiscan.
* Biaya layanan **0,1 SUI / dompet sumber**; setiap dompet sumber memerlukan minimal 0,102 SUI, di bawah itu dilewati.
* SUI native disimulasikan dengan gas nyata dan dipotong presisi, targetnya menyapu saldo dompet sumber ke 0.
* Hanya dompet yang berhasil memulai transaksi pengumpulan yang dikenakan biaya; saldo kurang, dilewati, atau gagal tidak dikenakan.
* Private key hanya dipakai lokal; tetap disarankan dompet sementara khusus, uji nominal kecil sebelum operasi massal.

## FAQ

### Q: Apakah saldo dompet sumber menjadi 0 setelah pengumpulan?

**A:** Saat mengumpulkan SUI native, gas disimulasikan dan dipotong presisi; targetnya menyapu saldo dompet sumber ke 0.

### Q: Mengapa sebagian dompet dilewati?

**A:** Dompet sumber dengan saldo di bawah 0,102 SUI (biaya layanan + cadangan gas) dilewati; tambahkan saldo lalu coba lagi.

### Q: Apakah private key diunggah?

**A:** Tidak. Private key hanya dipakai di memori halaman ini untuk tanda tangan lokal; tidak diunggah dan tidak ditulis ke penyimpanan browser.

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
