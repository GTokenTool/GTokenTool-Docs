---
description: Memakai dompet pemegang otoritas withdraw untuk menarik pajak transfer Token-2022 yang ditahan di setiap akun ke akun Anda sendiri.
---

# Solana: menarik biaya SPL Token-2022

Untuk token Token-2022 dengan ekstensi pajak transfer, biaya yang dipungut setiap transfer tidak langsung masuk, melainkan ditahan di masing-masing akun pemegang. Alat tarik pajak memindai saldo tertahan tersebut dan menariknya ke akun token atas nama dompet pemegang otoritas withdraw.

Alat ini hanya untuk token Token-2022 dengan ekstensi pajak transfer. Token SPL standar, token lama, dan Token-2022 tanpa ekstensi pajak akan ditolak saat alamat dimuat: token tersebut tidak menahan pajak, sehingga tidak ada jumlah yang bisa ditarik. Cara membuat token pajak ada di [Solana: membuat token SPL Token-2022 berbiaya](token-2022-creation.md).

## Persiapan

Pastikan dua hal sebelum mulai:

* **Dompet yang terhubung harus menjadi otoritas withdraw token tersebut saat ini** (withdraw withheld authority). Jika otoritas withdraw sudah dilepas atau belum pernah diatur, pajak tertahan tidak bisa dilepas dan akan tetap berada di akun pemegang; konfigurasi pajak transfer sendiri juga hanya bisa diubah dompet yang memegang otoritas.
* **Dompet memegang minimal 0,052 SOL.** Alat perlu membayar biaya jaringan dan priority fee sebelum mulai memindai; biaya layanan 0,05 SOL ditambahkan pada transaksi penarikan terakhir.

## Langkah operasi

### 1. Pilih token

Buka "Tarik pajak", pilih token Token-2022 dari daftar token dompet, atau tempel alamat token langsung. Halaman membaca mint on-chain dan memeriksa apakah token memiliki konfigurasi pajak transfer.

<figure><img src="../../.gitbook/assets/en-soltokb-fee-address.png" alt=""><figcaption><p>Masukkan token Token-2022</p></figcaption></figure>

### 2. Hubungkan dompet pemegang otoritas withdraw

Hubungkan dompet yang memegang otoritas withdraw. Alamat otoritas withdraw yang ditampilkan halaman harus sama dengan alamat dompet saat ini.

<figure><img src="../../.gitbook/assets/image (290).png" alt=""><figcaption><p>Alamat otoritas withdraw sama dengan alamat dompet saat ini</p></figcaption></figure>

### 3. Pindai dan tarik

Klik pindai dan konfirmasi penarikan. Alat memindai saldo tertahan di semua token account token tersebut (termasuk treasury pool dan akun program), hanya mengemas akun dengan jumlah tertahan lebih dari 0 ke dalam transaksi, dan menampilkan jumlah akun yang cocok.

<figure><img src="../../.gitbook/assets/image (294).png" alt=""><figcaption><p>Klik pindai dan tarik</p></figcaption></figure>

* Setiap transaksi memuat maksimal 30 akun; semua transaksi memakai satu blockhash, ditandatangani sekali lalu dikirim berurutan dan dikonfirmasi satu per satu.
* Pajak tertahan masuk ke akun token terkait atas nama Anda. Jika akun belum ada, akun dibuat otomatis di transaksi pertama dengan sewa sekitar 0,00204 SOL; menutup akun nanti bisa mengembalikannya.
* Di akhir halaman diberikan tautan transaksi terakhir.

## Cara membaca hasil

* Penarikan tidak mencetak token baru dan tidak mengubah total supply: pajak sudah dipotong dari pembayar setiap transfer; penarikan hanya memindahkan saldo tertahan ke akun Anda.
* Jumlah aktual bisa berbeda dari hitungan "nilai transaksi × tarif": tarif ditentukan oleh tarif basis poin dan batas per transaksi; saldo tertahan adalah akumulasi banyak transfer dan bisa mencakup periode sebelum dan sesudah penyesuaian tarif.
* Jika muncul "tidak ada biaya yang bisa ditarik", biasanya setelah pajak transfer diaktifkan belum pernah ada transfer, atau sudah pernah ditarik. Transfer ke pool atau akun program juga dikenai pajak dan ikut dihitung.
* Pajak tidak bisa ditarik ke dompet lain: transaksi penarikan ditandatangani dompet pemegang otoritas dan hanya masuk ke akun token miliknya sendiri. Untuk menarik ke alamat lain, otoritas withdraw harus dipindahkan ke alamat tersebut lebih dulu.

## Terhubung dengan GTokenTool <a href="#lian-jie-gtokentool" id="lian-jie-gtokentool"></a>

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
