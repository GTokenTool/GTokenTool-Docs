---
description: Membuat alamat dan private key dompet TON V4R2 secara massal di browser lokal, lalu mengekspor Excel.
---

# TON: buat dompet massal

Alat buat dompet massal dipakai untuk membuat banyak alamat dan private key dompet TON sekaligus: isi jumlah, klik "Buat dompet"; pasangan kunci dibuat di browser lokal, progres ditampilkan real-time, bisa dihentikan kapan saja, dan hasilnya bisa diekspor utuh ke Excel. Cocok untuk menyiapkan dompet kecil sebelum kirim massal atau kumpulkan aset massal.

Jumlah pembuatan tidak dibatasi 500; pembuatan berikutnya menggantikan tabel saat ini, bukan menambahkan. Saldo awal dompet baru 0 TON; perlu transfer TON dulu untuk mengirim transaksi.

## Persiapan

1. Disarankan memutus jaringan sebelum membuat dompet untuk mengurangi risiko private key terekspos di lingkungan online.
2. Tentukan jumlah; tidak ada batas tetap; disarankan uji batch kecil dulu, beberapa ribu bisa dibuat beberapa putaran dan diekspor terpisah.
3. Siapkan tempat penyimpanan offline (flash drive, komputer offline); Excel yang diekspor berupa teks polos.
4. Pahami file ekspor setara kendali dompet: siapa pun yang memegang file bisa memakai aset alamat tersebut.

## Langkah operasi

### 1. Buka halaman buat dompet massal

Buka halaman: [https://ton.gtokentool.com/send?tab=2](https://ton.gtokentool.com/send?tab=2)

Halaman tidak perlu menghubungkan dompet; isi jumlah lalu buat.

<figure><img src="../.gitbook/assets/ton-batch-wallets-open-2026-12.png" alt="Generator dompet"><figcaption><p>Pintu masuk generator dompet</p></figcaption></figure>

### 2. Isi jumlah pembuatan

Isi jumlah dompet yang akan dibuat di "Masukkan jumlah". Tidak ada batas 500; semakin banyak semakin lama.

<figure><img src="../.gitbook/assets/ton-batch-wallets-count-2026-12.png" alt="Masukkan jumlah pembuatan"><figcaption><p>Isi jumlah di kotak input (kotak merah)</p></figcaption></figure>

### 3. Klik buat dompet

Setelah klik "Buat dompet", halaman menampilkan "Membuat x / total" dan bilah progres; tabel diperbarui setiap 25 dompet. Selama proses bisa klik "Berhenti" kapan saja; dompet yang sudah dibuat tetap disimpan.

<figure><img src="../.gitbook/assets/ton-batch-wallets-progress-2026-12.png" alt="Progres pembuatan"><figcaption><p>Kotak merah: progres dan tombol "Berhenti"; di bawahnya dompet yang sudah dibuat</p></figcaption></figure>

Setelah selesai, tabel mencantumkan alamat dan private key (seed phrase) setiap dompet; langkah berikutnya ekspor Excel.

### 4. Ekspor Excel dan simpan offline

Klik "Ekspor Excel" untuk mengekspor seluruh dompet yang dibuat saat ini. File ekspor berisi alamat dan private key, termasuk informasi sensitif teks polos; simpan di tempat offline, jangan di cloud, riwayat chat, atau repositori publik.

Jika akan membuat batch berikutnya, ekspor dulu batch ini; batch baru menggantikan tabel saat ini, bukan menambahkan.

<figure><img src="../.gitbook/assets/ton-batch-wallets-export-2026-12.png" alt="Ekspor Excel"><figcaption><p>Kotak merah: setelah selesai klik "Ekspor Excel"</p></figcaption></figure>

## Hasil dan catatan

* Pembuatan selesai jika tabel menampilkan alamat dan private key serta Excel bisa diekspor.
* Jumlah tidak dibatasi tetap; pembuatan berikutnya menggantikan tabel, bukan menambahkan. Jika jumlah besar, buat beberapa putaran dan ekspor Excel setiap putaran.
* Private key hanya dibuat dan disimpan lokal; halaman tidak mengunggahnya; tetap disarankan membuat saat offline dan menyimpan file ekspor di perangkat offline.
* Dompet baru tidak berisi TON dan belum punya akun on-chain; perlu transfer TON dulu untuk mengirim transaksi atau mengumpulkan aset.

## FAQ

### Q: Apakah dompet yang dibuat benar-benar milik saya?

**A:** Ya. Private key dibuat di browser lokal; siapa pun yang memegang private key mengendalikan dompet; platform tidak menyimpan private key Anda.

### Q: Apakah file ekspor yang hilang bisa dipulihkan?

**A:** Tidak. File ekspor adalah satu-satunya bukti pemulihan dompet ini; jika hilang tidak bisa dipulihkan, cadangkan offline.

### Q: Berapa banyak yang bisa dibuat sekali?

**A:** Tidak ada batas 500; jumlah aktual tergantung browser dan perangkat. Disarankan uji batch kecil dulu; beberapa ribu bisa dibuat beberapa putaran dan diekspor Excel terpisah.

### Q: Apakah dompet baru punya saldo?

**A:** Tidak. Dompet baru awalnya 0 TON; perlu transfer TON dari dompet lain untuk mengirim transaksi.

### Q: Apakah private key diunggah ke server?

**A:** Tidak. Proses pembuatan selesai di browser lokal dan private key tidak diunggah; tetapi file ekspor berupa teks polos, simpan dengan baik.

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
