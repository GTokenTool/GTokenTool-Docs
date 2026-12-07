---
description: Call GTokenTool Binance bundle endpoint with txs and maxBlockNumber.
icon: book
---

# Руководство по интеграции Binance Bundle

GTokenTool provides a bundling service similar to Jito on Solana. Attach a tip, send a bundle, reduce sandwich-bot risk. Each hash costs 0.001 BNB.

## Перед началом

1. Wallet that can sign raw transactions on BNB Chain.
2. Enough BNB for the tip (0.001 BNB per transaction in the bundle) plus gas.
3. Fee address: `0x3Dc20503e9E423201685AeE8687c94b6C4f8D846`.

## Параметры

Endpoint: https://bundle.gtokentool.com/sendBundleWithoutKey

| Parameter      | Required | Type      | Notes                                               |
| -------------- | -------- | --------- | --------------------------------------------------- |
| txs            | Yes      | \[]string | Signed raw txs; first pays the fee (0.001 BNB / tx) |
| maxBlockNumber | Yes      | uint64    | At most 100 blocks ahead                            |

## Шаги

1. Sign the tip first.
2. Append the remaining raw transactions (max 50).
3. Set maxBlockNumber.
4. POST to the endpoint.

API integration page; no product UI screenshots.

## Связаться с GTokenTool

* **Telegram-сообщество**: [Вступить в официальную группу](https://t.me/gtokentool)
* **Twitter (X)**: [Следить за обновлениями](https://x.com/gtokentool)
* **Документация**: [Читать в GitBook](https://docs.gtokentool.com/ru)
* **Open source**: [GitHub](https://github.com/Gtokentool/docs/blob/master/SUMMARY.md)
* **Видеоуроки**: [Канал YouTube](https://www.youtube.com/@GTokenTool)

> **Предупреждение о рисках и отказ от ответственности**
>
> GTokenTool вправе в любой момент изменить, скорректировать или отозвать это уведомление по любой причине без предварительного предупреждения.
>
> Информация выше приведена только для справки. GTokenTool не рекомендует и не гарантирует какие‑либо виртуальные активы, продукты или акции на этой платформе. Цены виртуальных активов сильно колеблются, торговля ими связана с существенным риском. **Инвестируйте осторожно.**
