---
description: "Membuat pool staking NFT: pengguna melakukan stake koleksi NFT tertentu, mendapat reward per detik, dengan opsi masa kunci dan bonus referral."
---

# Membuat staking NFT mining

Staking NFT mining memasukkan NFT ke pool untuk terus menghasilkan token reward seiring waktu. Pengguna bisa melakukan stake beberapa NFT sekaligus; reward dihitung per detik, bisa diambil kapan saja, dan NFT yang sama dikembalikan saat unstake.

Alur pembuatannya hampir sama dengan [Membuat staking mining](create-mining.md); bedanya, aset yang di-stake berubah dari ERC-20 menjadi koleksi NFT.

## Persiapan

1. Satu dompet EVM ([Cara memasang dompet MetaMask](https://docs.gtokentool.com/fu-zhu-xin-xi/metamask-installation)), dengan koin native untuk biaya deploy dan gas.
2. **Alamat kontrak NFT** yang akan diterima. Pool hanya menerima NFT dari koleksi ini; pengguna harus mengotorisasi NFT sebelum stake.
3. **Token reward**: reward yang didapat pengguna, dibagikan dompet pembuat. Siapkan token reward cukup sesuai "reward harian × jumlah hari".
4. Tentukan apakah akan mengatur masa kunci dan bonus referral.

## Langkah operasi

### 1. Hubungkan dompet dan pilih jaringan

Buka [https://www.gtokentool.com/pledgeNFT?chainId=56](https://www.gtokentool.com/pledgeNFT?chainId=56), hubungkan dompet, dan pilih jaringan.

<figure><img src="../.gitbook/assets/en-ft-nftstaking-form.png" alt=""><figcaption><p>Isi parameter staking NFT mining</p></figcaption></figure>

### 2. Isi parameter mining

<figure><img src="../.gitbook/assets/en-ft-nftstaking-fields.png" alt=""><figcaption><p>Isi kontrak NFT, token reward, dan reward harian</p></figcaption></figure>

* **Waktu mulai**: bunga baru mulai dihitung setelah waktu ini.
* **Durasi mining (hari)**: berapa hari pool berjalan.
* **Alamat kontrak NFT**: hanya menerima NFT dari koleksi ini.
* **Token reward**: alamat token reward yang didapat pengguna.
* **Alamat pemilik**: admin pool, bisa mengubah info proyek dan masa kunci; default dompet saat ini.
* **Reward harian**: berapa token reward per hari; mendukung desimal.

### 3. Batasan opsional

<figure><img src="../.gitbook/assets/en-ft-nftstaking-limits.png" alt=""><figcaption><p>Atur masa kunci dan batas per alamat serta batasan opsional lain</p></figcaption></figure>

Setelah menyalakan sakelar terkait, Anda bisa mengatur:

* **Stake maksimum / minimum**: membatasi jumlah stake per alamat.
* **Bonus referral (%)**: pengundang mendapat bagian dari hasil mining bawahannya.
* **Masa kunci (hari)**: setelah stake, pengguna harus menunggu sebanyak ini hari untuk unstake; isi 0 berarti tanpa kunci.

Halaman menghitung total jumlah reward secara real-time; periksa saldo token reward sebelum mengirim.

### 4. Periksa biaya dan buat

Setelah memastikan parameter, klik `Konfirmasi buat staking NFT`, selesaikan otorisasi token reward dan bayar biaya deploy serta gas di dompet. Setelah deploy berhasil, pool langsung muncul di [Daftar staking NFT](https://www.gtokentool.com/miningListnft).

<figure><img src="../.gitbook/assets/en-ft-nftstaking-submit.png" alt=""><figcaption><p>Periksa biaya lalu konfirmasi pembuatan staking NFT</p></figcaption></figure>

## Hasil dan catatan

* Pengguna menemukan pool di [Daftar staking NFT](https://www.gtokentool.com/miningListnft); setelah masuk, mereka bisa stake beberapa NFT sekaligus, unstake, dan mengambil hasil.
* Halaman pool menampilkan jumlah peserta, total stake, waktu mulai/selesai, total distribusi, durasi kunci, serta koleksi NFT yang diterima dan token reward.
* Pemilik bisa di [Manajemen pool](https://www.gtokentool.com/mining/info?chainId=56) mengubah nama proyek, deskripsi, tautan media sosial, dan masa kunci; parameter reward, durasi, dan kuota tidak bisa diubah setelah dibuat.
* Selama staking, NFT disimpan oleh pool dan tokenId yang sama dikembalikan saat unstake.

## FAQ

### Q: NFT mana yang bisa di-stake?

**A:** Hanya koleksi yang ditentukan saat pool di-deploy. Halaman pool menampilkan alamat koleksi; periksa sebelum stake.

### Q: Berapa NFT yang bisa di-stake sekaligus?

**A:** Beberapa bisa dipilih sekaligus. Batas halaman tergantung jumlah NFT koleksi tersebut yang Anda pegang; setiap alamat tetap mengikuti pengaturan stake maksimum/minimum.

### Q: Apakah NFT yang kembali adalah yang sama?

**A:** Ya. Selama staking, NFT disimpan oleh kontrak pool; saat unstake, tokenId yang sama dikembalikan.

### Q: Apakah bisa unstake selama masa kunci?

**A:** Tidak. Masa kunci dihitung dari stake terakhir; setelah jatuh tempo baru bisa unstake. Reward yang sudah dihasilkan tetap bisa diambil selama masa kunci.

### Q: Apa yang terjadi jika reward pool habis?

**A:** Masih bisa stake, tetapi tidak menghasilkan reward baru; reward kembali dibagikan setelah proyek menambah token reward.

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
