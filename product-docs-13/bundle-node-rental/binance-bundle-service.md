---
description: Call GTokenTool Binance bundle endpoint with txs and maxBlockNumber.
icon: book
---

# Binance Bundle एकीकरण गाइड

GTokenTool provides a bundling service similar to Jito on Solana. Attach a tip, send a bundle, reduce sandwich-bot risk. Each hash costs 0.001 BNB.

## शुरू करने से पहले

1. Wallet that can sign raw transactions on BNB Chain.
2. Enough BNB for the tip (0.001 BNB per transaction in the bundle) plus gas.
3. Fee address: `0x3Dc20503e9E423201685AeE8687c94b6C4f8D846`.

## पैरामीटर

Endpoint: https://bundle.gtokentool.com/sendBundleWithoutKey

| Parameter      | Required | Type      | Notes                                               |
| -------------- | -------- | --------- | --------------------------------------------------- |
| txs            | Yes      | \[]string | Signed raw txs; first pays the fee (0.001 BNB / tx) |
| maxBlockNumber | Yes      | uint64    | At most 100 blocks ahead                            |

## चरण

1. Sign the tip first.
2. Append the remaining raw transactions (max 50).
3. Set maxBlockNumber.
4. POST to the endpoint.

API integration page; no product UI screenshots.

## GTokenTool से जुड़ें

* **Telegram समुदाय**: [आधिकारिक ग्रुप जॉइन करें](https://t.me/gtokentool)
* **Twitter (X)**: [अपडेट फ़ॉलो करें](https://x.com/gtokentool)
* **दस्तावेज़**: [GitBook पर पढ़ें](https://docs.gtokentool.com/hi)
* **ओपन सोर्स**: [GitHub](https://github.com/Gtokentool/docs/blob/master/SUMMARY.md)
* **वीडियो ट्यूटोरियल**: [YouTube चैनल](https://www.youtube.com/@GTokenTool)

> **जोखिम चेतावनी और अस्वीकरण**
>
> GTokenTool बिना पूर्व सूचना के किसी भी समय, किसी भी कारण से इस नोटिस को बदलने, संशोधित करने या वापस लेने का अधिकार रखता है।
>
> ऊपर दी गई जानकारी केवल संदर्भ के लिए है। GTokenTool इस प्लेटफ़ॉर्म पर किसी भी वर्चुअल एसेट, प्रोडक्ट या प्रमोशन की सिफ़ारिश या गारंटी नहीं करता। वर्चुअल एसेट की कीमतें बहुत अस्थिर होती हैं और ट्रेडिंग में बड़ा जोखिम है। **सावधानी से निवेश करें।**
