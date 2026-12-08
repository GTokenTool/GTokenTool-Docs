---
description: >-
  GTokenTool Binance/BSC Bundle API entegrasyonu—Solana’daki Jito’ya benzer tip
  tabanlı anti-MEV, hash başına 0.001 BNB.
icon: book
---

# Binance Bundle entegrasyon kılavuzu

GTokenTool, Solana’daki Jito’ya benzer bir hizmet sunar. Tip ekleyerek işlemleri bundle’layabilir ve sandwich botlarına karşı korumaya yardımcı olabilirsiniz. Her hash yalnızca 0.001 BNB tutar. Aşağıda kullanım adımları yer alır.

## İstek parametreleri

İstek gövdesini sadeleştirdik. Bundle işlemi göndermek için yalnızca iki parametre gerekir—basit ve hızlı.

`txs` en fazla 50 işlem meta verisi içerebilir.

`maxBlockNumber` en fazla mevcut bloktan 100 blok sonrasına ayarlanabilir ve mevcut bloktan küçük olamaz.

İstek adresi: https://bundle.gtokentool.com/sendBundleWithoutKey

| Parametre      | Zorunlu | Format    | Örnek                     | Not                                                                                                                                                           |
| -------------- | ------- | --------- | ------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| txs            | Evet    | string\[] | \["SIGNED\_RAW\_TX\_HEX"] | İmzalanmış raw tx meta verisi Not: İlk raw tx adresimize transfer olmalıdır. İşlem başına 0.001 BNB. Ücret adresi: 0x3Dc20503e9E423201685AeE8687c94b6C4f8D846 |
| maxBlockNumber | Evet    | uint64    | 39177941                  | Bu bundle’ın geçerli olduğu maksimum blok numarası                                                                                                            |

### İstek örneği <a href="#qing-qiu-shi-li" id="qing-qiu-shi-li"></a>

**Raw Bundle**

```
{
  "txs": ["SIGNED_RAW_TX_HEX"],
  "maxBlockNumber": 39177941
}
```

Bu JSON’u yukarıdaki endpoint’e `Content-Type: application/json` ile gönderin.

### Yanıt örneği <a href="#fan-hui-shi-li" id="fan-hui-shi-li"></a>

**Başarılı**

```
{"jsonrpc":"2.0","id":1,"result": "0x11111111..."}
```

**Hata**

```
{"jsonrpc":"2.0","id":1,"jsonerror":{"code":-38000,"message":"nonce too low"}}
```

1.SSS: `nonce too low` uyarısı

Neden: Aynı adres birden fazla binding hizmetini birlikte kullanıyorsa (ör. approve + alım), her işlem için farklı nonce gerekir.

### 🤝 GTokenTool ile bağlantı <a href="#lian-jie-gtokentool" id="lian-jie-gtokentool"></a>

* **💬 Telegram topluluğu**: [Resmi gruba katıl](https://t.me/gtokentool)
* **🐦 Twitter (X)**: [Güncellemeleri takip et](https://x.com/gtokentool)
* **📚 Resmi belgeler**: [GitBook dokümanları](https://docs.gtokentool.com/tr)
* **💻 Açık kaynak**: [GitHub deposu](https://github.com/Gtokentool/docs/blob/master/SUMMARY.md)
* **📺 Video eğitimler**: [YouTube’da abone ol](https://www.youtube.com/@GTokenTool)

> ⚠️ Risk uyarısı ve feragatname
>
> GTokenTool, bu duyuruyu herhangi bir nedenle, önceden bildirimde bulunmaksızın, tamamen kendi takdirine bağlı olarak istediği zaman değiştirme, güncelleme veya iptal etme hakkını saklı tutar.
>
> Yukarıdaki bilgiler yalnızca referans amaçlıdır. GTokenTool bu platformdaki herhangi bir sanal varlık, ürün veya promosyonu tavsiye etmez veya garanti etmez. Sanal varlık fiyatları çok dalgalıdır; yatırım ve işlem yüksek risk içerir. **Dikkatli yatırım yapın.**
