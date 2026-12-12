---
description: Mengumpulkan BNB atau token BEP-20 dari banyak dompet ke satu alamat utama sekaligus untuk pengelolaan aset yang efisien.
---

# Kumpulkan aset massal

Alat kumpulkan aset massal GTokenTool adalah alat konsolidasi dana yang kuat untuk merangkum aset dari banyak dompet sekaligus. Alat ini mendukung **pengumpulan aset tertentu, impor private key banyak alamat, dan eksekusi otomatis**, sehingga aset yang tersebar bisa dikumpulkan dalam sekejap. Keunggulannya adalah menyederhanakan manajemen dana, meningkatkan efisiensi konsolidasi, dan sangat mudah dipakai. Cocok untuk **investor Web3, pemburu airdrop, dan tim manajemen aset** dengan banyak akun kecil.

## Tutorial video

{% embed url="https://youtu.be/56z-yi6AK6I" %}

## Persiapan

* Siapkan private key dompet sumber yang akan dikumpulkan, satu per baris.
* Siapkan alamat penerima dan aset yang akan dikumpulkan.
* Setiap dompet sumber menyisakan sedikit koin native untuk gas.

## Langkah operasi

### 1. Isi pengaturan pengumpulan

Buka [Kumpulkan aset massal](https://gtokentool.com/collection?chainId=56); jika alamat token kosong, yang dikumpulkan adalah koin native. Isi alamat tujuan "Kumpulkan ke", dan "Berapa per dompet" dikosongkan berarti semua dikirim setelah menyisakan gas.

<figure><img src="../.gitbook/assets/en-ft-sweep-settings.png" alt=""><figcaption><p>Alamat token, tujuan pengumpulan, dan jumlah per dompet</p></figcaption></figure>

### 2. Impor dompet sumber

Satu private key per baris, atau dipisahkan koma/spasi. Private key hanya dipakai di memori halaman untuk tanda tangan lokal, tidak diunggah dan tidak disimpan ke disk; setelah diimpor, dompet dan saldo yang dikenali akan tercantum.

<figure><img src="../.gitbook/assets/en-ft-sweep-wallets.png" alt=""><figcaption><p>Setelah impor, dompet yang dikenali dan saldonya ditampilkan</p></figcaption></figure>

### 3. Mulai pengumpulan dan konfirmasi di dompet

Periksa alamat tujuan dan jumlah dompet, lalu klik "Mulai kumpulkan"; setiap dompet membayar gas sendiri, dan dompet dengan saldo tidak cukup akan dilewati beserta alasannya.

<figure><img src="../.gitbook/assets/en-ft-sweep-submit.png" alt=""><figcaption><p>Periksa lalu mulai pengumpulan</p></figcaption></figure>

## Hasil dan catatan

* Alat mengumpulkan aset dari banyak dompet sumber ke satu alamat penerima.
* Private key hanya ditandatangani lokal; gunakan akun kecil khusus pengumpulan, jangan dompet penyimpanan aset jangka panjang.
* Sebelum mengumpulkan, uji dengan nominal kecil untuk memastikan aset dan alamat benar.

## FAQ

### Q: Aset apa yang didukung?

**A:** Mendukung pengumpulan BNB di BSC dan token standar BEP-20 apa pun; satu kali hanya bisa memilih satu aset.

### Q: Apakah aset bisa dipulihkan jika alamat salah?

**A:** Transaksi on-chain tidak bisa dibatalkan; setelah alamat dikirim on-chain tidak bisa ditarik atau diubah. Periksa alamat penerima dengan teliti sebelum digunakan.

### Q: Berapa biayanya?

**A:** Pengumpulan massal di situs EVM (BNB Chain, Ethereum, Base, dll.) saat ini tidak memungut biaya layanan platform, hanya gas on-chain setiap dompet, jadi setiap dompet harus menyisakan sedikit koin native agar transaksi tidak gagal. Situs Solana, TON, Sui, dan Tron memungut biaya sesuai standar masing-masing; lihat [Biaya layanan](../fu-wu-fei-yong.md).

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

