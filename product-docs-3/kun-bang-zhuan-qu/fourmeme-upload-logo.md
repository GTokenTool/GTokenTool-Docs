---
description: Unggah logo di Four.meme atau tempat lain yang bisa diakses publik, ambil tautan static, lalu isi ke Zona Four GTokenTool.
---

# Tutorial unggah logo FOURMEME

Zona Four GTokenTool tidak menyimpan gambar. Logo harus diunggah dulu di Four.meme (atau image host lain yang bisa diakses publik), ambil tautan gambar seperti `https://static.four.meme/...`, lalu isi tautan tersebut ke Logo URL di Zona Four.

## Persiapan

1. Satu gambar logo: JPG / PNG / GIF / SVG, disarankan tidak lebih dari 1 MB.
2. Browser yang bisa membuka halaman pembuatan Four.meme.
3. Dompet BSC ([Cara memasang dompet MetaMask](../fu-zhu-xin-xi/metamask-installation.md)).
4. Zona Four GTokenTool: [https://www.gtokentool.com/bundle](https://www.gtokentool.com/bundle).

## Langkah operasi

### 1. Unggah gambar di Four.meme dan salin tautan static

Buka halaman pembuatan Four.meme dan unggah logo, lalu tekan F12 untuk membuka developer tools browser, beralih ke panel Network, filter `static.four.meme`, dan salin alamat gambar yang dikembalikan setelah unggah.

<figure><img src="../.gitbook/assets/image (432).png" alt=""><figcaption><p>Setelah mengunggah gambar di Four.meme, cari tautan static.four.meme di panel Network</p></figcaption></figure>

<figure><img src="../.gitbook/assets/image (433).png" alt=""><figcaption><p>Salin tautan gambar</p></figcaption></figure>

Halaman Four.meme bisa berubah; yang penting Anda mendapat tautan gambar yang bisa dibuka langsung di jendela incognito.

### 2. Tempel tautan ke Zona Four dan lanjutkan pembuatan

Buka [Zona Four](https://www.gtokentool.com/bundle), di "Info token → Logo URL" tempel tautan ke kotak "Tempel tautan gambar".

Setelah pratinjau di kiri tampil normal, isi nama token, simbol, dan deskripsi, lalu ikuti [Tutorial FOUR buat token dan bundling buy](four-create-and-buy.md) untuk menyelesaikan pembuatan.

<figure><img src="../.gitbook/assets/en-bz-bundle-logo-url.png" alt=""><figcaption><p>Tempel tautan gambar static.four.meme ke Logo URL di Zona Four</p></figcaption></figure>

## Hasil dan catatan

* Gambar disimpan di Four.meme atau image host pilihan Anda, bukan di GTokenTool; GTokenTool hanya membawa tautan ke parameter pembuatan.
* Tautan harus alamat `https://` yang bisa diakses publik; `blob:`, path file lokal, atau tautan yang butuh login tidak bisa dipakai.
* Tautan `static.four.meme` paling stabil; jika memakai image host lain, pastikan dulu bisa dibuka di jendela incognito.
* Disarankan gambar tidak lebih dari 1 MB; format yang didukung JPG / PNG / GIF / SVG.
* Periksa pratinjau sekali lagi sebelum mengirim; mengubah logo setelah dibuat bisa dibatasi aturan Four.meme.

## FAQ

### Q: Di mana mengunggah logo?

**A:** Unggah di halaman pembuatan Four.meme dan ambil tautan `static.four.meme` seperti langkah 1; Anda juga bisa mengunggah di image host publik lain dan mengambil tautan gambar yang bisa dibuka langsung.

### Q: Format tautannya seperti apa?

**A:** Disarankan `https://static.four.meme/...`; tautan gambar `https://` lain juga bisa, tetapi harus bisa diakses publik.

### Q: Pratinjau tidak muncul setelah menempel tautan?

**A:** Pastikan tautan bisa dibuka langsung di jendela incognito dan bukan `blob:` atau path lokal; jika tidak bisa dibuka, unggah ulang lalu salin tautannya.

### Q: Ukuran gambar yang disarankan?

**A:** Disarankan tidak lebih dari 1 MB; gambar persegi tampil paling baik. Format yang didukung JPG / PNG / GIF / SVG.

### Q: Apakah logo bisa diganti setelah dibuat?

**A:** Tergantung aturan Four.meme dan apakah kontrak token mengizinkan pembaruan metadata. Pastikan pratinjau sebelum mengirim agar tidak perlu mengubah setelah dibuat.

## Terhubung dengan GTokenTool

* **Komunitas Telegram**: [klik untuk masuk grup resmi](https://t.me/gtokentool)
* **Twitter (X)**: [ikuti kami untuk kabar terbaru](https://x.com/gtokentool)
* **Dokumentasi resmi**: [buka dokumentasi GitBook](https://docs.gtokentool.com/)
* **Kode open source**: [kunjungi repositori GitHub](https://github.com/GTokenTool/GTokenTool-Docs)
* **Tutorial video**: [berlangganan kanal YouTube](https://www.youtube.com/@GTokenTool)

> **Peringatan risiko dan penafian**
>
> GTokenTool berhak mengubah, memodifikasi, atau membatalkan pengumuman ini kapan saja dengan alasan apa pun tanpa pemberitahuan sebelumnya.
>
> Informasi di atas hanya untuk referensi. GTokenTool tidak merekomendasikan atau menjamin aset virtual, produk, atau promosi apa pun di platform ini. Harga aset virtual sangat fluktuatif, dan investasi serta perdagangan aset virtual mengandung risiko besar. **Berinvestasilah dengan hati-hati.**
