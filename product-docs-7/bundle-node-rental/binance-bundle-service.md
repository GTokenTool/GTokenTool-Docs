---
description: Call GTokenTool Binance bundle endpoint with txs and maxBlockNumber.
icon: book
---

# دليل تكامل خدمة Bundle Binance

GTokenTool provides a bundling service similar to Jito on Solana. Attach a tip, send a bundle, reduce sandwich-bot risk. Each hash costs 0.001 BNB.

## قبل البدء

1. Wallet that can sign raw transactions on BNB Chain.
2. Enough BNB for the tip (0.001 BNB per transaction in the bundle) plus gas.
3. Fee address: `0x3Dc20503e9E423201685AeE8687c94b6C4f8D846`.

## المعاملات

Endpoint: https://bundle.gtokentool.com/sendBundleWithoutKey

| Parameter      | Required | Type      | Notes                                               |
| -------------- | -------- | --------- | --------------------------------------------------- |
| txs            | Yes      | \[]string | Signed raw txs; first pays the fee (0.001 BNB / tx) |
| maxBlockNumber | Yes      | uint64    | At most 100 blocks ahead                            |

## الخطوات

1. Sign the tip first.
2. Append the remaining raw transactions (max 50).
3. Set maxBlockNumber.
4. POST to the endpoint.

API integration page; no product UI screenshots.

## التواصل مع GTokenTool

* **مجتمع Telegram**: [انضم إلى المجموعة الرسمية](https://t.me/gtokentool)
* **Twitter (X)**: [تابع التحديثات](https://x.com/gtokentool)
* **التوثيق**: [اقرأ على GitBook](https://docs.gtokentool.com/ar)
* **مفتوح المصدر**: [GitHub](https://github.com/Gtokentool/docs/blob/master/SUMMARY.md)
* **دروس الفيديو**: [قناة YouTube](https://www.youtube.com/@GTokenTool)

> **تحذير من المخاطر وإخلاء المسؤولية**
>
> يحق لـ GTokenTool تعديل هذا الإشعار أو تغييره أو سحبه في أي وقت ولأي سبب دون إشعار مسبق.
>
> المعلومات أعلاه للاطلاع فقط. لا يوصي GTokenTool بأي أصل افتراضي أو منتج أو عرض ترويجي على هذه المنصة ولا يضمنه. أسعار الأصول الافتراضية شديدة التقلب، والتداول ينطوي على مخاطر كبيرة. **استثمر بحذر.**
