---
description: Mengirim SOL melalui beberapa alamat relay yang dibuat lokal; biaya layanan 0,0001 SOL per alamat relay.
---

# Transfer relay SOL

**Transfer relay** GTokenTool (modul **Alat massal** di sidebar) mengirim SOL dari dompet pembayar melalui beberapa alamat relay yang dibuat lokal, lalu ke alamat penerima akhir. Cocok untuk jalur transfer yang perlu mengurangi kaitan langsung.

Biaya layanan **0,0001 SOL / alamat relay**. Ditambah biaya jaringan dasar per lompatan sekitar **0,000005 SOL**, serta tip bribe Jito opsional (default 0,0001, bisa cepat 0,0003, sangat cepat 0,0008, atau kustom). Jumlah diterima kira-kira: nominal input − biaya layanan × jumlah relay − biaya dasar per lompatan − tip Jito per lompatan.

## Persiapan

1. Dompet Solana ([Cara memasang dompet Phantom](https://docs.gtokentool.com/solana/auxiliary-tutorial/phantom-wallet-installation)), atau private key pembayar.
2. Alamat penerima akhir (periksa berulang; jangan menyalin dari catatan "transfer terakhir" yang tidak jelas).
3. SOL cukup di dompet pembayar: pokok transfer, biaya layanan, biaya jaringan, dan tip Jito.
4. Pilih jaringan **Solana Mainnet**. Tangkapan layar demo mungkin belum benar-benar terhubung; untuk operasi nyata pilih mainnet.

## Langkah operasi

### 1. Buka transfer relay dan pilih sumber pembayaran

Buka halaman: [https://sol.gtokentool.com/zh-CN/walletManagement/relayTransfer](https://sol.gtokentool.com/zh-CN/walletManagement/relayTransfer)

Dompet pembayar bisa "Dompet" atau "Private key". Setelah terhubung atau impor, klik "Refresh".

<figure><img src="../../.gitbook/assets/en-solwal-relay-source.png" alt="Sumber pembayaran"><figcaption><p>Sumber pembayaran: dompet atau private key; jalur transfer di kanan</p></figcaption></figure>

### 2. Isi jumlah, jumlah lompatan, dan alamat penerima akhir

* **Jumlah transfer**: misalnya default 0,1 SOL.
* **Dompet penerima akhir**: isi alamat tujuan.
* **Jumlah transfer**: pintasan 10 / 50 / 100 / 200 / 500, atau kustom (yaitu jumlah alamat relay).

Di bawah tampil perkiraan gas terpakai, perkiraan biaya layanan, dan perkiraan jumlah diterima. Pastikan jumlah diterima cukup (terlalu kecil bisa gagal).

<figure><img src="../../.gitbook/assets/en-solwal-relay-params.png" alt="Parameter transfer"><figcaption><p>Jumlah transfer, dompet penerima akhir, dan jumlah transfer</p></figcaption></figure>

### 3. Atur tip Jito dan rollback transaksi (opsional)

Tip bribe bisa default 0,0001, cepat 0,0003, sangat cepat 0,0008, atau kustom. "Rollback transaksi" default mati; jika dinyalakan, gagal tidak dikenakan gas tetapi perlu tip bundling Jito lebih tinggi (halaman menyebut pengukuran sekitar 0,0008 SOL atau lebih); umumnya disarankan tidak menyalakan.

<figure><img src="../../.gitbook/assets/en-solwal-relay-tip.png" alt="Pengaturan lanjutan"><figcaption><p>Rollback transaksi dan tip bribe</p></figcaption></figure>

### 4. Buat dompet relay dan wajib simpan seed phrase

Klik "Buat dompet relay". Alat membuat jalur relay secara **lokal**.

{% hint style="danger" %}
Setelah dibuat, segera unduh/simpan offline seed phrase dompet relay. Seed phrase setara private key. Jika belum disimpan lalu transfer berjalan dan terputus, dana bisa tertahan di alamat relay dan sulit dipulihkan. Anda juga bisa memakai "Punya seed phrase? Pulihkan tugas" untuk melanjutkan setelah terputus.
{% endhint %}

<figure><img src="../../.gitbook/assets/en-solwal-relay-generate.png" alt="Buat dompet relay"><figcaption><p>Buat dompet relay; juga bisa memakai "Pulihkan tugas" untuk melanjutkan transfer yang terputus</p></figcaption></figure>

<figure><img src="../../.gitbook/assets/en-solwal-relay-restore-modal.png" alt="Pulihkan tugas yang terputus"><figcaption><p>Pulihkan tugas terputus: tempel 12/24 kata</p></figcaption></figure>

### 5. Konfirmasi jalur dan mulai transfer

Skema jalur: titik awal → N alamat relay → titik akhir. Pastikan lagi seed phrase sudah disimpan dan alamat penerima benar, lalu mulai transfer dan tanda tangani di dompet. Baris biaya: **0,0001 SOL / alamat**.

<figure><img src="../../.gitbook/assets/en-solwal-relay-path.png" alt="Jalur transfer dan perkiraan biaya"><figcaption><p>Jalur transfer dan perkiraan biaya</p></figcaption></figure>

{% hint style="info" %}
Alat ini berjalan lokal. Simpan seed phrase relay secara offline; platform tidak menyimpannya untuk Anda.
{% endhint %}

## Hasil dan catatan

* Selesai jika alamat tujuan menerima SOL mendekati perkiraan dan jalurnya bisa dilacak di [Solscan](https://solscan.io).
* Biaya jaringan aktual bisa sedikit berfluktuasi.
* Jika seed phrase relay hilang dan tugas terputus, proses mungkin tidak bisa dilanjutkan atau dana tertahan tidak bisa dipulihkan.

## FAQ

### Q: Apa bedanya dengan transfer biasa?

**A:** Transfer biasa langsung dari A ke B; transfer relay melewati beberapa alamat relay yang dibuat lokal sebelum mencapai tujuan.

### Q: Apakah setiap alamat relay perlu diisi SOL lebih dulu?

**A:** Tidak. Alat menjalankan sesuai jalur; pastikan saldo dompet pembayar menutup semua biaya dan pokok.

### Q: Bagaimana jika gagal di tengah?

**A:** Jika seed phrase sudah disimpan, gunakan "Punya seed phrase? Pulihkan tugas" untuk melanjutkan. Jika belum disimpan, risikonya sangat tinggi.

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
