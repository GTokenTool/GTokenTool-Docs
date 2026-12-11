---
description: "Membuat pool staking mining: atur reward harian, durasi mining, masa kunci, dan bonus referral; pengguna melakukan stake dan mendapat reward per detik."
---

# Membuat staking mining

Staking mining adalah cara memasukkan token ke pool untuk terus menghasilkan token lain seiring waktu. Semakin banyak dan semakin lama pengguna melakukan stake, semakin besar reward yang terakumulasi; reward dihitung per detik, bisa diambil kapan saja, dan token asli dikembalikan saat unstake.

Alat staking mining GTokenTool bisa men-deploy pool sekali klik: atur waktu mulai, durasi mining, reward harian, dan masa kunci. Setelah dibuat, pengguna bisa stake, unstake, dan mengambil hasil di halaman pool; proyek bisa melengkapi info proyek dan menyesuaikan masa kunci di halaman manajemen.

## Persiapan

1. Satu dompet EVM ([Cara memasang dompet MetaMask](https://docs.gtokentool.com/fu-zhu-xin-xi/metamask-installation)), dengan koin native untuk biaya deploy dan gas.
2. Tentukan dua token:
   * **Token staking**: token yang di-stake pengguna.
   * **Token reward**: reward yang didapat pengguna, dibagikan oleh dompet pembuat.
3. Siapkan token reward dalam jumlah cukup: **total reward = reward harian × jumlah hari mining**. Saat deploy, otorisasi diberikan ke pool yang akan dibuat, lalu pool menariknya dari dompet pembuat.
4. Tentukan apakah akan mengatur batas stake minimum/maksimum per alamat, bonus referral, dan masa kunci.

## Langkah operasi

### 1. Hubungkan dompet dan pilih jaringan

Buka [https://www.gtokentool.com/mining?chainId=56](https://www.gtokentool.com/mining?chainId=56), hubungkan dompet, dan pilih jaringan. Biaya deploy ditampilkan sesuai jaringan saat ini.

<figure><img src="../.gitbook/assets/en-ft-staking-form.png" alt=""><figcaption><p>Isi parameter mining</p></figcaption></figure>

### 2. Isi parameter mining

<figure><img src="../.gitbook/assets/en-ft-staking-tokens.png" alt=""><figcaption><p>Isi token staking, token reward, dan reward harian</p></figcaption></figure>

* **Waktu mulai**: bunga baru mulai dihitung setelah waktu ini; bisa diatur di masa depan.
* **Durasi mining (hari)**: berapa hari pool berjalan.
* **Token staking**: alamat ERC-20 yang di-stake pengguna.
* **Token reward**: alamat token reward yang didapat pengguna. Halaman otomatis membaca nama dan desimal.
* **Alamat pemilik**: admin pool, bisa mengubah info proyek dan masa kunci. Default dompet saat ini.
* **Reward harian**: berapa token reward dibagikan per hari; mendukung desimal.

### 3. Batasan opsional

<figure><img src="../.gitbook/assets/en-ft-staking-limits.png" alt=""><figcaption><p>Atur masa kunci dan batas per alamat serta batasan opsional lain</p></figcaption></figure>

* **Stake maksimum**: membatasi maksimal stake per alamat.
* **Stake minimum**: membatasi minimal stake per alamat.
* **Bonus referral (%)**: pengundang mendapat bagian dari hasil mining bawahannya.
* **Masa kunci (hari)**: setelah stake, pengguna harus menunggu sebanyak ini hari untuk unstake; isi 0 berarti tanpa kunci.

Halaman menghitung "total jumlah reward" secara real-time; sebelum mengirim, cocokkan dengan saldo token reward di dompet.

### 4. Periksa biaya dan buat

Di bawah halaman ditampilkan biaya layanan deploy. Setelah memastikan parameter, klik `Konfirmasi buat staking mining`, lalu selesaikan otorisasi token reward dan bayar biaya deploy serta gas di dompet. Jika alokasi otorisasi cukup, langkah otorisasi dilewati dan langsung deploy.

<figure><img src="../.gitbook/assets/en-ft-staking-submit.png" alt=""><figcaption><p>Periksa biaya deploy lalu buat pool</p></figcaption></figure>

## Hasil dan catatan

* Pool muncul di [Daftar staking mining](https://www.gtokentool.com/miningList); pengguna bisa mencari berdasarkan alamat token staking dan masuk ke halaman stake.
* Halaman pool menampilkan jumlah peserta, total stake, waktu mulai/selesai, total distribusi, durasi kunci, serta token stake/reward. Pengguna melakukan stake, unstake, dan mengambil hasil di sini.

<figure><img src="../.gitbook/assets/en-ft-staking-pool-data.png" alt=""><figcaption><p>Data on-chain yang ditampilkan halaman pool</p></figcaption></figure>

<figure><img src="../.gitbook/assets/en-ft-staking-pool-stake.png" alt=""><figcaption><p>Pengguna melakukan stake dan mengambil hasil</p></figcaption></figure>

* Pemilik bisa di [Manajemen pool](https://www.gtokentool.com/mining/info?chainId=56):
  * Mengubah nama proyek, deskripsi, situs web, Telegram, Twitter, YouTube; halaman stake akan menampilkannya;
  * Mengubah masa kunci; perubahan dihitung dari stake terakhir pengguna;
  * Melihat stake, saldo reward, dan info on-chain lainnya.
* Selain info proyek dan masa kunci, parameter seperti reward, durasi, dan kuota tidak bisa diubah setelah dibuat.

<figure><img src="../.gitbook/assets/en-ft-staking-console.png" alt=""><figcaption><p>Halaman manajemen pool</p></figcaption></figure>

## FAQ

### Q: Bagaimana reward dihitung?

**A:** Dihitung per detik. Reward harian pool tetap; pengguna mendapat bagian sesuai porsi stake mereka terhadap total stake jaringan. Hasil yang tampil adalah snapshot on-chain real-time dan bisa diambil kapan saja.

### Q: Apakah token yang di-stake pengguna akan diambil?

**A:** Tidak. Selama staking, token disimpan oleh kontrak pool dan dikembalikan saat unstake. Pembuat perlu menyiapkan token reward, bukan token stake pengguna.

### Q: Apakah bisa unstake selama masa kunci?

**A:** Tidak. Masa kunci dihitung dari stake terakhir pengguna; setelah jatuh tempo baru bisa unstake. Reward yang sudah dihasilkan tetap bisa diambil selama masa kunci.

### Q: Setelah dibuat, apakah reward harian atau durasi mining bisa diubah?

**A:** Tidak. Kedua parameter tertulis di kontrak. Pemilik bisa mengubah info proyek dan masa kunci; parameter lain memerlukan pool baru.

### Q: Apa yang terjadi jika reward pool habis?

**A:** Pool masih bisa di-stake, tetapi tidak menghasilkan reward baru; reward kembali dibagikan setelah proyek menambah token reward.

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
