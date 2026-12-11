---
description: "Memasang dan memakai dompet Sui Wallet (kini Slush): ekstensi dan ponsel."
---

# Dompet Slush (Sui Wallet): pasang dan pakai

Sui Wallet adalah dompet resmi Sui, kini berganti nama menjadi **Slush**, mendukung ekstensi browser dan aplikasi ponsel. Dompet ini mengelola SUI dan berbagai token Sui, menghubungkan DApp, serta mendukung peralihan antara mainnet, testnet, dan devnet.

Artikel ini mendemonstrasikan pemasangan dengan ekstensi resmi dan ponsel. Jika ingin memakai dompet ekstensi lain, perhatikan Suiet sudah berhenti layanan pada November 2026 dan tidak lagi direkomendasikan.

## Tutorial video

{% embed url="https://www.youtube.com/watch?v=DC1uqo8N6UU" %}

## Persiapan

1. Gunakan Chrome atau browser berbasis Chromium, atau Google Play di perangkat Android.
2. Lingkungan jaringan yang bisa mengakses Chrome Web Store atau Google Play.
3. Siapkan cara mencadangkan seed phrase secara offline; kata sandi dipakai membuka dompet, seed phrase dipakai memulihkan dompet — keduanya harus disimpan baik.

## Langkah operasi

### 1. Pasang ekstensi dompet resmi

Buka Chrome Web Store, cari `Sui Wallet` atau `Slush`, pilih versi resmi dan klik "Tambahkan ke Chrome":

[https://chromewebstore.google.com/detail/sui-wallet/opcgpfmipidbgpenhmajoajpbobppdil](https://chromewebstore.google.com/detail/sui-wallet/opcgpfmipidbgpenhmajoajpbobppdil)

Setelah terpasang, buka dompet di bilah ekstensi kanan atas:

<figure><img src="../.gitbook/assets/en-sui4-slush-welcome.png" alt="Halaman selamat datang Slush"><figcaption><p>Halaman selamat datang Slush (dulu Sui Wallet)</p></figcaption></figure>

### 2. Buat atau impor akun

Klik `Get started`, lalu bisa login dengan nomor ponsel/email, atau klik `Skip` untuk masuk ke pilihan pembuatan akun:

* **Social login**: login dengan Google, Apple, Facebook, atau Twitch
* **Passphrase**: buat atau impor frasa pemulihan 12 kata (disarankan; dompet dikendalikan sendiri)
* **Private key**: impor akun yang ada dengan private key
* **Ledger**: hubungkan hardware wallet

<figure><img src="../.gitbook/assets/en-sui4-slush-choose-account.png" alt="Pilih cara membuat akun"><figcaption><p>Pilih cara membuat akun: login sosial / frasa 12 kata / private key / Ledger</p></figcaption></figure>

### 3. Cadangkan seed phrase dan atur kata sandi

Pilih `Passphrase → Create`; dompet membuat frasa pemulihan 12 kata. Salin berurutan ke tempat offline, jangan tangkap layar, jangan kirim ke aplikasi chat; setelah yakin tersimpan, centang `I saved my passphrase` dan klik `Next`.

<figure><img src="../.gitbook/assets/sui-wallet-passphrase.png" alt="Simpan frasa pemulihan 12 kata"><figcaption><p>Simpan frasa pemulihan 12 kata (ilustrasi, kata disamarkan)</p></figcaption></figure>

Lalu atur kata sandi dompet: kata sandi dipakai membuka dompet dan mengonfirmasi transaksi, tidak bisa menggantikan seed phrase untuk memulihkan dompet.

### 4. Halaman utama dompet

Setelah dibuat, masuk halaman utama dompet; kiri berisi `Home / Earn / Activity / Apps / Profile`, kiri bawah menampilkan alamat saat ini; klik ikon salin untuk menyalin alamat lengkap.

<figure><img src="../.gitbook/assets/sui-wallet-home.png" alt="Halaman utama Slush"><figcaption><p>Halaman utama dompet (ilustrasi lingkungan Devnet)</p></figcaption></figure>

### 5. Ganti jaringan (developer)

Klik `Profile` → `Network` di kiri bawah untuk beralih antara `Mainnet / Testnet / Devnet`:

<figure><img src="../.gitbook/assets/sui-wallet-network.png" alt="Ganti jaringan"><figcaption><p>Profile → Network untuk beralih mainnet / testnet / devnet</p></figcaption></figure>

* Untuk penerbitan dan trading nyata gunakan `Mainnet`.
* SUI uji di testnet/devnet bisa diambil dari faucet resmi Sui: [https://faucet.sui.io/](https://faucet.sui.io/).

### 6. Memakai ponsel

Dompet resmi sepenuhnya berganti nama menjadi **Slush** (dulu Sui Wallet):

* Pengguna Android cari "Slush" di Google Play; pengguna iOS cari "Slush" di App Store.
* Versi lama Sui Wallet akan berhenti didukung pada **17 Februari 2026**; gunakan Slush versi baru.
* Alur pembuatan akun di ponsel sama dengan ekstensi: pilih "Passphrase" untuk membuat atau mengimpor akun 12 kata (bisa juga login sosial/impor private key), simpan seed phrase dan atur kata sandi.
* Developer beralih mainnet / testnet / devnet di "Profile → Network"; SUI uji diambil dari faucet resmi Sui: [https://faucet.sui.io/](https://faucet.sui.io/).

<figure><img src="../.gitbook/assets/en-sui4-slush-mobile-welcome.png" alt="Halaman selamat datang Slush mobile"><figcaption><p>Slush mobile: halaman selamat datang</p></figcaption></figure>

<figure><img src="../.gitbook/assets/en-sui4-slush-mobile-create.png" alt="Slush mobile membuat akun"><figcaption><p>Slush mobile: pilih cara membuat akun</p></figcaption></figure>

## Hasil dan catatan

* Simpan kata sandi dan seed phrase dengan aman: kata sandi untuk membuka, seed phrase untuk memulihkan; jika hilang tidak bisa dipulihkan.
* Setelah ekstensi terpasang, kembali ke halaman GTokenTool, klik "Hubungkan dompet", pilih Sui Wallet (Slush) untuk terhubung.
* SUI testnet tidak bernilai nyata; penerbitan dan trading mainnet memerlukan SUI asli.
* Dompet resmi sudah berganti nama Slush; saat memasang, cari `Sui Wallet` atau `Slush`.
* Disarankan beroperasi di perangkat tepercaya; jangan membuat dompet di jendela incognito atau komputer publik.

## FAQ

### Q: Apa hubungan Sui Wallet dan Slush?

**A:** Dompet resmi yang sama; Slush adalah nama merek baru; ekstensi dan ponsel dikelola tim yang sama.

### Q: Apakah dompet Suiet masih bisa dipakai?

**A:** Tidak. Suiet berhenti layanan pada 14 November 2026 dan ekstensi Chrome sudah ditarik; gunakan Sui Wallet (Slush) atau dompet lain yang mendukung Sui.

### Q: Apakah SUI dari faucet bisa dipakai?

**A:** Hanya di Testnet / Devnet dan tidak bernilai nyata; penerbitan mainnet memerlukan SUI asli.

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
