---
description: Call GTokenTool Binance bundle endpoint with txs and maxBlockNumber.
icon: book
---

# Guida all’integrazione del Bundle Binance

GTokenTool provides a bundling service similar to Jito on Solana. Attach a tip, send a bundle, reduce sandwich-bot risk. Each hash costs 0.001 BNB.

## Prima di iniziare

1. Wallet that can sign raw transactions on BNB Chain.
2. Enough BNB for the tip (0.001 BNB per transaction in the bundle) plus gas.
3. Fee address: `0x3Dc20503e9E423201685AeE8687c94b6C4f8D846`.

## Parametri

Endpoint: https://bundle.gtokentool.com/sendBundleWithoutKey

| Parameter      | Required | Type      | Notes                                               |
| -------------- | -------- | --------- | --------------------------------------------------- |
| txs            | Yes      | \[]string | Signed raw txs; first pays the fee (0.001 BNB / tx) |
| maxBlockNumber | Yes      | uint64    | At most 100 blocks ahead                            |

## Passaggi

1. Sign the tip first.
2. Append the remaining raw transactions (max 50).
3. Set maxBlockNumber.
4. POST to the endpoint.

API integration page; no product UI screenshots.

## Contatta GTokenTool

* **Community Telegram**: [Unisciti al gruppo ufficiale](https://t.me/gtokentool)
* **Twitter (X)**: [Segui gli aggiornamenti](https://x.com/gtokentool)
* **Documentazione**: [Leggi su GitBook](https://docs.gtokentool.com/it)
* **Open source**: [GitHub](https://github.com/Gtokentool/docs/blob/master/SUMMARY.md)
* **Tutorial video**: [Canale YouTube](https://www.youtube.com/@GTokenTool)

> **Avviso sui rischi e disclaimer**
>
> GTokenTool può modificare, cambiare o ritirare questo avviso in qualsiasi momento, a propria esclusiva discrezione e per qualsiasi motivo, senza preavviso.
>
> Le informazioni sopra sono solo di riferimento. GTokenTool non raccomanda né garantisce alcun asset virtuale, prodotto o promozione su questa piattaforma. I prezzi degli asset virtuali sono molto volatili e negoziarli comporta un rischio significativo. **Investi con cautela.**
