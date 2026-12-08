---
description: >-
  Integreer de Binance/BSC Bundle-API van GTokenTool—vergelijkbaar met Jito op
  Solana, anti-MEV via tip, 0.001 BNB per hash.
icon: book
---

# Integratiegids Binance Bundle

GTokenTool biedt een dienst vergelijkbaar met Jito op Solana. Door een tip toe te voegen kun je transacties bundelen en sandwichbots bemoeilijken. Per hash kost dit slechts 0.001 BNB. Hieronder de concrete handleiding.

## Requestparameters

We hebben de payload vereenvoudigd. Voor een bundle-transactie zijn slechts twee parameters nodig—eenvoudig en snel.

`txs` mag maximaal 50 transactiemetadata bevatten.

`maxBlockNumber` mag maximaal 100 blokken na het huidige blok liggen en mag niet kleiner zijn dan het huidige blok.

Request-URL: https://bundle.gtokentool.com/sendBundleWithoutKey

| Parameter      | Verplicht | Formaat   | Voorbeeld                 | Opmerking                                                                                                                                                                         |
| -------------- | --------- | --------- | ------------------------- | --------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| txs            | Ja        | string\[] | \["SIGNED\_RAW\_TX\_HEX"] | Metadata van ondertekende raw tx Let op: de eerste raw tx moet overmaken naar ons adres. Prijs: 0.001 BNB per transactie. Kostenadres: 0x3Dc20503e9E423201685AeE8687c94b6C4f8D846 |
| maxBlockNumber | Ja        | uint64    | 39177941                  | Maximaal bloknummer tot wanneer deze bundle geldig blijft                                                                                                                         |

### Voorbeeldrequest <a href="#qing-qiu-shi-li" id="qing-qiu-shi-li"></a>

**Raw Bundle**

```
{
  "txs": ["SIGNED_RAW_TX_HEX"],
  "maxBlockNumber": 39177941
}
```

Stuur deze JSON naar het endpoint hierboven met `Content-Type: application/json`.

### Voorbeeldrespons <a href="#fan-hui-shi-li" id="fan-hui-shi-li"></a>

**Geslaagd**

```
{"jsonrpc":"2.0","id":1,"result": "0x11111111..."}
```

**Fout**

```
{"jsonrpc":"2.0","id":1,"jsonerror":{"code":-38000,"message":"nonce too low"}}
```

1.Veelgestelde vraag: melding `nonce too low`

Oorzaak: wanneer één adres meerdere bindingdiensten tegelijk gebruikt (bijv. approve + kopen), heeft elke transactie een andere nonce nodig.

### 🤝 Verbinden met GTokenTool <a href="#lian-jie-gtokentool" id="lian-jie-gtokentool"></a>

* **💬 Telegram-community**: [Word lid van de officiële groep](https://t.me/gtokentool)
* **🐦 Twitter (X)**: [Volg updates](https://x.com/gtokentool)
* **📚 Officiële docs**: [Bekijk GitBook-documentatie](https://docs.gtokentool.com/nl)
* **💻 Open source**: [GitHub-repository](https://github.com/Gtokentool/docs/blob/master/SUMMARY.md)
* **📺 Videotutorials**: [Abonneer op YouTube](https://www.youtube.com/@GTokenTool)

> ⚠️ Risicowaarschuwing en disclaimer
>
> GTokenTool behoudt zich het recht voor om deze mededeling te allen tijde naar eigen goeddunken om welke reden dan ook te wijzigen, aan te passen of in te trekken, zonder voorafgaande kennisgeving.
>
> Bovenstaande informatie is uitsluitend ter referentie. GTokenTool beveelt geen virtuele activa, producten of promoties op dit platform aan en garandeert deze niet. Prijzen van virtuele activa zijn zeer volatiel; handelen brengt grote risico’s met zich mee. **Investeer voorzichtig.**
