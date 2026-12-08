---
description: >-
  Transfer batch Solana: satu tanda tangan untuk mengirim SOL atau token SPL ke
  banyak alamat.
icon: list
---

# Tutorial transfer batch Solana

Alat transfer batch GTokenTool mengirim SOL atau token SPL dari **satu dompet** ke banyak alamat: isi token, tempel/unggah penerima dan jumlah, konfirmasi, lalu tanda tangani per batch. Cocok untuk airdrop, hadiah, dan pendanaan multi-dompet.

Biaya platform **0.004 SOL per transaksi**. SOL maksimal **19** alamat/tx; SPL maksimal **8**. Daftar panjang dipecah menjadi beberapa transaksi dan perlu beberapa tanda tangan.

## Tutorial video

{% embed url="https://youtu.be/ohBvBowS-yQ" %}

## Persiapan

1. Dompet Solana ([Panduan instalasi dompet Phantom](https://docs.gtokentool.com/solana/auxiliary-tutorial/phantom-wallet-installation)).
2. SOL atau token SPL yang akan dikirim plus daftar alamat penerima.
3. Sisakan SOL cukup: selain biaya layanan, tungkup biaya jaringan; alamat baru yang menerima SOL butuh sekitar **0.001 SOL** rent.
4. Pilih jaringan **Mainnet (Main)**. Screenshot demo mungkin menampilkan 「Connect」 tanpa koneksi nyata — hubungkan dompet dan gunakan mainnet.

## Langkah-langkah

### 1. Buka transfer batch dan hubungkan dompet

Buka: [https://sol.gtokentool.com/id/batchTool/batchTransfer](https://sol.gtokentool.com/id/batchTool/batchTransfer)

Di kanan atas pilih **Solana Mainnet**, klik 「Connect」. Setelah terhubung, panel konfirmasi menampilkan saldo.

<figure><img src="../../.gitbook/assets/01-batch-transfer-form.png" alt="Form transfer batch (aset / penerima / konfirmasi)"><figcaption><p>Form transfer batch (aset / penerima / konfirmasi)</p></figcaption></figure>

### 2. Pilih aset yang dikirim

Di 「Transfer aset」, tempel alamat Mint token; **Kosongkan untuk kirim SOL**. Setelah diisi, saldo muncul. Mendukung token fee SPL Token-2022.

Alamat baru yang pertama kali menerima SOL butuh \~**0.001 SOL** rent; kirim > **0.002 SOL** ke alamat baru.

### 3. Isi alamat penerima dan jumlah

Di editor 「Alamat penerima」, satu baris per penerima:

```
alamat,jumlah
```

Bisa tempel alamat saja lalu klik 「Automatis menambah jumlah 」.

* **Unggah file**: impor alamat atau daftar `alamat,jumlah`
* **Hapus**: kosongkan editor
* \*\*+ Alamat acak \*\*: buat alamat acak contoh (ganti dengan alamat asli sebelum kirim)

Sistem menghapus duplikat dan menampilkan 「Total wallet」. Panel 「Dikonfirmasi」 merangkum total, saldo, dan jumlah alamat.

### 4. Isi jumlah otomatis (opsional)

Klik 「Automatis menambah jumlah 」, lalu pilih:

* **Jumlah sama untuk semua**: jumlah sama untuk semua alamat
* **Acak dalam rentang**: jumlah acak antara min/max per alamat

<figure><img src="../../.gitbook/assets/01-batch-transfer-autofill-modal.png" alt="Isi otomatis: jumlah sama"><figcaption><p>Isi otomatis: jumlah sama</p></figcaption></figure>

<figure><img src="../../.gitbook/assets/01-batch-transfer-autofill-random-range.png" alt="Isi otomatis: acak dalam rentang"><figcaption><p>Isi otomatis: acak dalam rentang</p></figcaption></figure>

### 5. Periksa dan kirim

Cek ringkasan di kanan, lalu klik tombol kirim di samping 「Connect」. Setujui tiap batch di dompet.

* SOL: maks. 19 alamat per transaksi
* SPL: maks. 8 alamat per transaksi

Jika melebihi batas, tanda tangani beberapa kali. Setelah selesai, hasil ditampilkan.

{% hint style="info" %}
Private key dan tanda tangan diproses di browser; platform tidak menyimpan private key. Jika ragu, gunakan dompet baru berdana kecil.
{% endhint %}

## Hasil & catatan

* Sukses di halaman plus catatan di [Solscan](https://solscan.io) (hash atau penerima) berarti batch sudah on-chain.
* Biaya & batas mengikuti footer halaman (saat ini 0.004 SOL/tx; SOL 19, SPL 8).
* Penerima SOL baru membayar rent; jumlah terlalu kecil bisa membuat alamat sulit dipakai lagi.

## FAQ

### Q: Bisakah tiap alamat menerima jumlah berbeda?

**A:** Bisa. Isi `alamat,jumlah` per baris atau pakai 「Acak dalam rentang」.

### Q: Bagaimana mengimpor penerima?

**A:** Tempel manual atau unggah file. Mendukung daftar alamat saja atau `alamat,jumlah`.

### Q: Alamat dan saldo benar, kenapa gagal?

**A:** Sering karena node/jaringan. Ganti RPC, refresh, coba lagi; pastikan SOL cukup untuk biaya layanan dan jaringan.

## Terhubung dengan GTokenTool

* **Telegram**: [Gabung grup resmi](https://t.me/gtokentool)
* **Twitter (X)**: [Ikuti update](https://x.com/gtokentool)
* **Docs**: [Buka dokumentasi GitBook](https://docs.gtokentool.com/)
* **GitHub**: [Repo GitHub](https://github.com/Gtokentool/docs/blob/master/SUMMARY.md)
* **YouTube**: [Subscribe YouTube](https://www.youtube.com/@GTokenTool)

> **Peringatan risiko & disclaimer**
>
> GTokenTool dapat mengubah atau membatalkan pemberitahuan ini kapan saja tanpa pemberitahuan sebelumnya.
>
> Informasi hanya untuk referensi. GTokenTool tidak merekomendasikan atau menjamin aset virtual, produk, atau promo apa pun. Harga sangat volatil dan risikonya besar. **Berinvestasi dengan hati-hati.**
