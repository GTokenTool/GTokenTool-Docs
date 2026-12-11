---
description: "Buat dompet Sui massal: alamat dan private key dibuat lokal, ekspor Excel untuk cadangan."
---

# Sui: membuat dompet massal

Membuat banyak dompet Sui secara manual sangat memakan waktu, terutama proses mencadangkan seed phrase. Alat buat dompet massal GTokenTool cukup meminta jumlah, lalu membuat alamat dan private key dompet di browser lokal dan mengekspornya ke tabel Excel, sehingga mudah diimpor ke alat transfer massal atau market making.

Pembuatan massal sepenuhnya di browser lokal, tidak melewati server, dan tidak memungut biaya.

## Tutorial video

{% embed url="https://www.youtube.com/watch?v=DC1uqo8N6UU" %}

## Persiapan

1. Satu komputer tepercaya; disarankan memutus jaringan sebelum membuat.
2. Gunakan browser umum seperti Chrome atau Edge untuk membuka [https://sui.gtokentool.com](https://sui.gtokentool.com/).
3. Alat ini tidak perlu menghubungkan dompet dan tidak memakai SUI.
4. Setelah dibuat, segera ekspor Excel dan cadangkan private key offline; setelah refresh halaman, dompet yang belum diekspor tidak bisa dipulihkan.

## Langkah operasi

### 1. Buka halaman buat dompet massal

Buka: [https://sui.gtokentool.com/zh-CN/walletManagement/batchCreateWallet](https://sui.gtokentool.com/zh-CN/walletManagement/batchCreateWallet)

<figure><img src="../.gitbook/assets/en-sui3-wallet-batch-form.png" alt="Halaman buat dompet massal"><figcaption><p>Halaman buat dompet massal: masukkan jumlah</p></figcaption></figure>

### 2. Masukkan jumlah dan buat dompet

Isi jumlah dompet yang akan dibuat, klik "Buat dompet". Browser membuat alamat dan private key secara lokal dan menampilkannya di tabel bawah.

<figure><img src="../.gitbook/assets/en-sui3-wallet-batch-generated.png" alt="Hasil pembuatan dompet"><figcaption><p>Buat dompet: daftar alamat dan private key</p></figcaption></figure>

### 3. Ekspor Excel dan cadangkan

Klik "Ekspor Excel" untuk menyimpan alamat dan private key secara lokal. Disarankan cadangan offline; jangan unggah ke cloud atau aplikasi chat.

## Hasil dan catatan

* Buat dompet massal adalah fitur publik dan **tidak memungut biaya**.
* Private key hanya dipakai untuk pembuatan dan impor berikutnya; proses pembuatan di browser lokal dan platform tidak menyimpannya.
* Dompet yang dibuat disarankan sebagai dompet sementara; jangan menyimpan aset utama.
* Setelah refresh atau menutup halaman, dompet yang belum diekspor tidak bisa dipulihkan; pastikan ekspor cadangan dulu.
* Setelah diimpor ke transfer massal, bot volume, dan alat lain, disarankan uji dengan nominal kecil.

## FAQ

### Q: Apakah dompet dibuat lokal?

**A:** Ya. Alamat dan private key dibuat browser lokal, tidak melewati server. Tetap disarankan operasi offline di perangkat tepercaya.

### Q: Format private key hasil ekspor?

**A:** Tabel berisi kolom alamat dompet dan private key Base64, bisa langsung diimpor ke alat massal platform ini.

### Q: Apakah buat dompet massal aman?

**A:** Proses pembuatan selesai lokal dan platform tidak menyimpan private key; risiko terutama dari lingkungan perangkat dan penyimpanan private key. Gunakan perangkat khusus, segera ekspor dan simpan offline, jangan tangkap layar atau meneruskan private key.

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
