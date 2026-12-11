---
description: Open source token X Layer di block explorer OKLink
---

# X Layer: verifikasi open source token

Banyak orang tidak tahu cara open source setelah membuat token di GTokenTool; tutorial ini menjelaskan verifikasi open source untuk token X Layer (chain OK).

## **Apa itu open source?** <a href="#shen-me-shi-kai-yuan" id="shen-me-shi-kai-yuan"></a>

Open source berarti menampilkan kode kontrak token secara utuh sehingga siapa pun bisa melihat kode token Anda melalui block explorer; dengan begitu ada atau tidaknya backdoor langsung terlihat. Tujuan open source adalah membuat pengguna tenang.

## **Langkah open source token X Layer** <a href="#ru-he-kai-yuan" id="ru-he-kai-yuan"></a>

### **1. Masuk halaman manajemen token** — buka [https://www.gtokentool.com/managetokens?chainId=196](https://www.gtokentool.com/managetokens?chainId=196)

Setelah masuk, pilih chain X Layer dan hubungkan dompet.

<figure><img src="../.gitbook/assets/en-aux-xlayer-manage-tokens.png" alt=""><figcaption><p>Hubungkan dompet dan pilih chain X Layer</p></figcaption></figure>

### **2. Pilih token dan masuk konsol**

### **3. Klik "Masuk block explorer"**

### **4. Klik "Kontrak"**

### **5. Klik "Verifikasi kontrak"**

### 6. Isi parameter

**Alamat kontrak:** masukkan alamat kontrak token.

**Jenis compiler:** Solidity (SingleFile)

**Versi compiler:** v0.8.6+commit.11564f7e

Setelah diisi, klik "`Berikutnya`".

<figure><img src="../.gitbook/assets/en-aux-xlayer-verify-parameters.png" alt=""><figcaption><p>Isi parameter</p></figcaption></figure>

### 7. Pilih parameter

**Optimisasi:** Ya

**Runs:** 200

**Berbasis IR:** Tidak

**Jenis lisensi:** MIT License (MIT)

**Versi mesin virtual:** default

<figure><img src="../.gitbook/assets/en-aux-xlayer-verify-compiler-options.png" alt=""><figcaption><p>Pilih parameter</p></figcaption></figure>

### 8. Salin kode sumber

Kembali ke halaman konsol, klik "`Salin kode sumber`".

<figure><img src="../.gitbook/assets/Snipaste_2025-09-09_19-43-21.png" alt=""><figcaption><p>Salin kode sumber</p></figcaption></figure>

Setelah disalin, tempel di halaman open source.

<figure><img src="../.gitbook/assets/en-aux-xlayer-verify-source-code.png" alt=""><figcaption><p>Tempel kode sumber kontrak</p></figcaption></figure>

### 9. Klik "Kirim"

<figure><img src="../.gitbook/assets/en-aux-xlayer-verify-submit.png" alt=""><figcaption><p>Klik "Kirim"</p></figcaption></figure>

Tunggu sebentar, open source berhasil.

<figure><img src="../.gitbook/assets/Snipaste_2025-09-09_19-47-41.png" alt=""><figcaption><p>Open source berhasil</p></figcaption></figure>

Klik alamat kontrak, lalu "`Kontrak`"; kode kontrak sudah open source.

<figure><img src="../.gitbook/assets/en-aux-xlayer-contract-verified.png" alt=""><figcaption><p>Kode kontrak terverifikasi</p></figcaption></figure>

### Terhubung dengan GTokenTool <a href="#lian-jie-gtokentool" id="lian-jie-gtokentool"></a>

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
