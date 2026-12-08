---
description: >-
  Integrasikan API Bundle Binance/BSC GTokenTool—mirip Jito di Solana, anti-MEV
  berbasis tip, 0.001 BNB per hash.
icon: book
---

# Tutorial integrasi layanan Bundle Binance

GTokenTool menyediakan layanan mirip Jito di Solana. Cukup menambahkan tip untuk membundle transaksi dan membantu mencegah sandwich bot. Setiap hash hanya 0.001 BNB. Berikut tutorial penggunaannya.

## Parameter permintaan

Kami menyederhanakan payload. Mengirim transaksi bundle hanya membutuhkan dua parameter—sangat sederhana dan cepat.

`txs` dapat berisi hingga 50 metadata transaksi.

`maxBlockNumber` maksimal 100 block setelah block saat ini, dan tidak boleh lebih kecil dari block saat ini.

Alamat request: https://bundle.gtokentool.com/sendBundleWithoutKey

| Parameter      | Wajib | Format    | Contoh                    | Catatan                                                                                                                                                                                  |
| -------------- | ----- | --------- | ------------------------- | ---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| txs            | Ya    | string\[] | \["SIGNED\_RAW\_TX\_HEX"] | Metadata raw tx yang sudah ditandatangani Catatan: raw tx pertama harus transfer ke alamat kami. Harga 0.001 BNB per transaksi. Alamat biaya: 0x3Dc20503e9E423201685AeE8687c94b6C4f8D846 |
| maxBlockNumber | Ya    | uint64    | 39177941                  | Nomor block maksimum saat bundle ini masih valid                                                                                                                                         |

### Contoh permintaan <a href="#qing-qiu-shi-li" id="qing-qiu-shi-li"></a>

**Raw Bundle**

```
{
  "txs": ["SIGNED_RAW_TX_HEX"],
  "maxBlockNumber": 39177941
}
```

Kirim JSON ini ke endpoint di atas dengan `Content-Type: application/json`.

### Contoh respons <a href="#fan-hui-shi-li" id="fan-hui-shi-li"></a>

**Sukses**

```
{"jsonrpc":"2.0","id":1,"result": "0x11111111..."}
```

**Error**

```
{"jsonrpc":"2.0","id":1,"jsonerror":{"code":-38000,"message":"nonce too low"}}
```

1.FAQ: muncul `nonce too low`

Penyebab: Saat satu alamat memakai beberapa layanan binding sekaligus (mis. approve + beli), setiap transaksi membutuhkan nonce berbeda.

### 🤝 Hubungi GTokenTool <a href="#lian-jie-gtokentool" id="lian-jie-gtokentool"></a>

* **💬 Komunitas Telegram**: [Gabung grup resmi](https://t.me/gtokentool)
* **🐦 Twitter (X)**: [Ikuti update terbaru](https://x.com/gtokentool)
* **📚 Dokumentasi resmi**: [Lihat docs GitBook](https://docs.gtokentool.com/id)
* **💻 Open source**: [Repo GitHub](https://github.com/Gtokentool/docs/blob/master/SUMMARY.md)
* **📺 Tutorial video**: [Langganan YouTube](https://www.youtube.com/@GTokenTool)

> ⚠️ Peringatan risiko dan penafian
>
> GTokenTool berhak mengubah, memodifikasi, atau membatalkan pengumuman ini kapan saja atas kebijakannya sendiri, dengan alasan apa pun, tanpa pemberitahuan sebelumnya.
>
> Informasi di atas hanya untuk referensi. GTokenTool tidak merekomendasikan atau menjamin aset virtual, produk, atau promosi apa pun di platform ini. Harga aset virtual sangat fluktuatif dan perdagangannya berisiko tinggi. **Investasikan dengan hati-hati.**
