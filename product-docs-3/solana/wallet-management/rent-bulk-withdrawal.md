---
description: Di mode "Impor dompet massal" halaman tarik rent, tutup akun massal dan ambil rent; biaya layanan 5%.
---

# Solana: menarik rent massal

Tarik rent massal dan tarik rent "dompet saat ini" adalah **alat yang sama** dengan tab berbeda. Membuka pintu massal akan mengarah ke:

[https://sol.gtokentool.com/zh-CN/walletManagement/rentRecovery?mode=batch](https://sol.gtokentool.com/zh-CN/walletManagement/rentRecovery?mode=batch)

(`/walletManagement/batchRentRecovery` juga dialihkan ke alamat tersebut.)

Dalam mode ini Anda bisa mengimpor private key banyak dompet, memindai dan menutup akun idle sekaligus. Biaya layanan tetap **5%** dari jumlah pemulihan. Halaman menjelaskan: setiap alamat memerlukan sekitar **0,00001 GAS**, saldo harus lebih dari **0,001 SOL** untuk memulihkan; **disarankan memakai dompet pembayar**, GAS dibayar dompet pembayar. **USDC tidak akan dipulihkan.**

## Tutorial video

{% embed url="https://youtu.be/gRyFP1W362k" %}

## Persiapan

1. Dompet Solana ([Cara memasang dompet Phantom](https://docs.gtokentool.com/solana/auxiliary-tutorial/phantom-wallet-installation)) untuk menghubungkan dan (opsional) membayar gas.
2. Daftar private key dompet yang akan dipulihkan (satu per baris), atau file yang bisa diunggah.
3. Dompet pembayar atau setiap dompet yang akan dipulihkan memiliki SOL cukup (disarankan pembayar).
4. Pilih jaringan **Solana Mainnet**. Tangkapan layar demo mungkin belum benar-benar terhubung; untuk operasi nyata pilih mainnet.

## Langkah operasi

### 1. Buka mode massal

Buka: [https://sol.gtokentool.com/zh-CN/walletManagement/batchRentRecovery](https://sol.gtokentool.com/zh-CN/walletManagement/batchRentRecovery)

Pastikan sudah berada di tab "Impor dompet massal"; judul tetap "Tutup akun - pulihkan Solana", subteks menjelaskan penutupan akun idle massal dan pengambilan rent.

<figure><img src="../../.gitbook/assets/en-solwal-bulk-top.png" alt="Formulir tarik rent massal"><figcaption><p>Impor dompet massal: biaya layanan, impor dompet, dan tutup semua akun</p></figcaption></figure>

Anda juga bisa beralih tab dari halaman [tarik rent](rent-withdrawal.md).

### 2. Impor dompet

Klik "Impor dompet", pilih "Asisten dompet lokal" atau "Impor dompet manual". Saat impor manual, tempel private key per baris atau unggah file; sistem menghapus duplikat; bisa mencentang "Simpan juga ke asisten dompet lokal".

<figure><img src="../../.gitbook/assets/en-solwal-bulk-import-modal.png" alt="Popup impor massal"><figcaption><p>Popup impor dompet (satu private key per baris)</p></figcaption></figure>

{% hint style="warning" %}
Private key hanya ditandatangani lokal. Setelah memakai fitur yang melibatkan private key, disarankan segera mengganti dompet; jangan mengabaikan keamanan karena repot.
{% endhint %}

Setelah impor, Anda bisa melihat: alamat dompet, semua akun, akun kosong, SOL yang bisa diambil, status, saldo, dll. Klik "Muat ulang dompet" untuk memindai ulang.

### 3. Pilih cakupan penutupan

Default memproses akun kosong. Jika "Tutup semua akun" dinyalakan, semua akun yang ditemukan akan ditutup — **akun tidak kosong akan membakar token di dalamnya lebih dulu**, bukan hanya akun kosong. Pastikan tidak bernilai sebelum menyalakan.

### 4. Pembayaran gas dan alamat penerima (disarankan)

Nyalakan "Bayar gas pihak ketiga (disarankan)", gunakan dompet bersaldo cukup untuk membayar GAS setiap alamat.

"Alamat penerima" bisa mengirim SOL hasil pemulihan ke alamat tertentu; jika kosong, kembali ke akun terkait. Bisa juga memilih "Dompet saat ini".

### 5. Konfirmasi pemulihan

Periksa ringkasan (jumlah semua akun, SOL yang bisa diambil, jumlah terpilih, dll.), klik "Pulihkan", dan selesaikan tanda tangan. Setelah selesai, klik "Muat ulang dompet" untuk memeriksa status.

<figure><img src="../../.gitbook/assets/en-solwal-bulk-list.png" alt="Daftar dompet massal"><figcaption><p>Daftar dompet: alamat, jumlah akun, SOL yang bisa diambil, dan status</p></figcaption></figure>

{% hint style="danger" %}
1. Menutup akun tidak kosong akan membakar token/NFT dan tidak dapat dibatalkan.
2. Jumlah pemulihan tidak terkait jumlah token di akun, hanya rent yang dikembalikan dari penutupan akun.
3. Perkiraan dan aktual bisa sedikit berbeda.
4. Setiap alamat memerlukan sekitar 0,00001 GAS; saldo harus lebih dari 0,001 SOL; disarankan pembayaran pihak ketiga.
5. USDC tidak akan dipulihkan.
{% endhint %}

## Hasil dan catatan

* Berhasil jika status diperbarui dan SOL masuk (ke alamat asal atau alamat penerima yang ditentukan); periksa di [Solscan](https://solscan.io).
* Biaya layanan 5%; ikuti baris "Biaya" di halaman.
* Memakai logika penutupan akun yang sama dengan mode "Dompet saat ini", hanya mendukung banyak private key.

## FAQ

### Q: Apakah rent bisa dikumpulkan ke satu alamat?

**A:** Bisa. Isi "Alamat penerima"; jika kosong, kembali ke masing-masing akun.

### Q: Apakah dompet impor tanpa SOL masih bisa dipulihkan?

**A:** Bisa, jika pembayaran gas pihak ketiga dinyalakan dan dompet pembayar membayar biaya jaringan. Pastikan saldo dompet pembayar cukup.

### Q: Apa bedanya dengan tarik rent "Dompet saat ini"?

**A:** Dua tab di halaman yang sama. Dompet saat ini memproses dompet yang terhubung; mode massal bisa mengimpor banyak private key sekaligus.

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
