---
description: Call GTokenTool Binance bundle endpoint with txs and maxBlockNumber.
icon: book
---

# Binance Bundle entegrasyon kılavuzu

GTokenTool provides a bundling service similar to Jito on Solana. Attach a tip, send a bundle, reduce sandwich-bot risk. Each hash costs 0.001 BNB.

## Başlamadan önce

1. Wallet that can sign raw transactions on BNB Chain.
2. Enough BNB for the tip (0.001 BNB per transaction in the bundle) plus gas.
3. Fee address: `0x3Dc20503e9E423201685AeE8687c94b6C4f8D846`.

## Parametreler

Endpoint: https://bundle.gtokentool.com/sendBundleWithoutKey

| Parameter      | Required | Type      | Notes                                               |
| -------------- | -------- | --------- | --------------------------------------------------- |
| txs            | Yes      | \[]string | Signed raw txs; first pays the fee (0.001 BNB / tx) |
| maxBlockNumber | Yes      | uint64    | At most 100 blocks ahead                            |

## Adımlar

1. Sign the tip first.
2. Append the remaining raw transactions (max 50).
3. Set maxBlockNumber.
4. POST to the endpoint.

API integration page; no product UI screenshots.

## GTokenTool ile bağlantı

* **Telegram topluluğu**: [Resmi gruba katıl](https://t.me/gtokentool)
* **Twitter (X)**: [Güncellemeleri takip et](https://x.com/gtokentool)
* **Dokümantasyon**: [GitBook’ta oku](https://docs.gtokentool.com/tr)
* **Açık kaynak**: [GitHub](https://github.com/Gtokentool/docs/blob/master/SUMMARY.md)
* **Video eğitimler**: [YouTube kanalı](https://www.youtube.com/@GTokenTool)

> **Risk uyarısı ve feragatname**
>
> GTokenTool bu duyuruyu herhangi bir zamanda, herhangi bir nedenle ve önceden bildirimde bulunmaksızın değiştirme, güncelleme veya geri çekme hakkını saklı tutar.
>
> Yukarıdaki bilgiler yalnızca referans içindir. GTokenTool bu platformdaki hiçbir sanal varlık, ürün veya promosyonu tavsiye etmez veya garanti etmez. Sanal varlık fiyatları yüksek volatilite gösterir; işlem yapmak önemli risk içerir. **Dikkatli yatırım yapın.**
