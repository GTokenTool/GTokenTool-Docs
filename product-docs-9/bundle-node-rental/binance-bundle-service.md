---
description: Call GTokenTool Binance bundle endpoint with txs and maxBlockNumber.
icon: book
---

# Integrationsleitfaden für den Binance-Bundle-Dienst

GTokenTool provides a bundling service similar to Jito on Solana. Attach a tip, send a bundle, reduce sandwich-bot risk. Each hash costs 0.001 BNB.

## Voraussetzungen

1. Wallet that can sign raw transactions on BNB Chain.
2. Enough BNB for the tip (0.001 BNB per transaction in the bundle) plus gas.
3. Fee address: `0x3Dc20503e9E423201685AeE8687c94b6C4f8D846`.

## Parameter

Endpoint: https://bundle.gtokentool.com/sendBundleWithoutKey

| Parameter      | Required | Type      | Notes                                               |
| -------------- | -------- | --------- | --------------------------------------------------- |
| txs            | Yes      | \[]string | Signed raw txs; first pays the fee (0.001 BNB / tx) |
| maxBlockNumber | Yes      | uint64    | At most 100 blocks ahead                            |

## Schritte

1. Sign the tip first.
2. Append the remaining raw transactions (max 50).
3. Set maxBlockNumber.
4. POST to the endpoint.

API integration page; no product UI screenshots.

## Mit GTokenTool verbinden

* **Telegram-Community**: [Offizieller Gruppe beitreten](https://t.me/gtokentool)
* **Twitter (X)**: [Updates folgen](https://x.com/gtokentool)
* **Dokumentation**: [Auf GitBook lesen](https://docs.gtokentool.com/de)
* **Open Source**: [GitHub](https://github.com/Gtokentool/docs/blob/master/SUMMARY.md)
* **Video-Tutorials**: [YouTube-Kanal](https://www.youtube.com/@GTokenTool)

> **Risikohinweis und Haftungsausschluss**
>
> GTokenTool kann diesen Hinweis jederzeit und ohne Vorankündigung nach eigenem Ermessen aus jedem Grund ändern, anpassen oder zurückziehen.
>
> Die oben genannten Informationen dienen nur zur Orientierung. GTokenTool empfiehlt oder garantiert keine virtuellen Assets, Produkte oder Aktionen auf dieser Plattform. Kurse virtueller Assets schwanken stark; der Handel birgt erhebliche Risiken. **Investieren Sie vorsichtig.**
