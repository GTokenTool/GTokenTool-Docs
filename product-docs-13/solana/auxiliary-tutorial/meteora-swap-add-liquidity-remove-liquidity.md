---
description: "Meteora के आधिकारिक इंटरफ़ेस या GTokenTool से DLMM / DAMM लिक्विडिटी बनाने और हटाने का सहायक ट्यूटोरियल।"
---

# Meteora swap में पूल जोड़ने/हटाने का ट्यूटोरियल

**[टूल खोलें](https://sol.gtokentool.com/hi/liquidityManagement/CreatePool)** <!-- tool-cta -->

Meteora, Solana पर लिक्विडिटी की सुविधा देता है (डायनामिक पूल, DLMM आदि सहित)। पूल बनने के बाद टोकन के Jupiter जैसे एग्रीगेटर से रूट होने का मौक़ा मिलता है (दिखेगा या नहीं, यह Jupiter के नियमों और पूल की गुणवत्ता पर निर्भर है)।

## ज़रूरी तैयारी

1. Solana वॉलेट और पर्याप्त लक्ष्य टोकन तथा कोट टोकन (SOL/USDC आदि)।
2. अगर आप चाहते हैं कि एग्रीगेटर इसे आसानी से सूची में लें, तो उनकी लिक्विडिटी के आकार जैसी शर्तें पूरी करनी होंगी (Jupiter के डॉक्स ही मान्य हैं)।
3. GTokenTool CreatePool में सीधे **DLMM** या **DAMM V2** भी चुन सकते हैं।

## चरण

### सुझाया तरीका: GTokenTool

[https://sol.gtokentool.com/zh-CN/liquidityManagement/CreatePool](https://sol.gtokentool.com/zh-CN/liquidityManagement/CreatePool) खोलें, **DLMM** या **DAMM V2** चुनें और संबंधित ट्यूटोरियल के हिसाब से फ़ॉर्म भरें। प्लेटफ़ॉर्म शुल्क **0.08 SOL / पूल**।

### आधिकारिक इंटरफ़ेस (सहायक)

1. Meteora ऐप खोलें: [https://app.meteora.ag](https://app.meteora.ag) (पूल प्रकार की एंट्री वेबसाइट के नेविगेशन पर निर्भर है)। Create Pool / पूल बनाने का विकल्प खोजें:

<figure><img src="../../.gitbook/assets/en-solaux-meteora-pools-page.png" alt=""><figcaption></figcaption></figure>

2. Create Pool / पूल बनाएँ चुनें, और प्रोजेक्ट के हिसाब से पूल प्रकार चुनें (वोलैटाइल पूल / स्टेबल पूल आदि; कुछ meme विकल्पों में लिक्विडिटी हमेशा के लिए लॉक हो सकती है, इसलिए जानकारी ध्यान से पढ़ें)।

<figure><img src="../../.gitbook/assets/en-solaux-meteora-choose-pool-type.png" alt=""><figcaption></figcaption></figure>

3. Base (आपका टोकन) और Quote (SOL/USDC आदि) चुनें, और शुरुआती संख्या भरकर कीमत तय करें।

<figure><img src="../../.gitbook/assets/en-solaux-meteora-create-pool-form.png" alt=""><figcaption></figcaption></figure>

4. वॉलेट में पुष्टि के बाद पूल का पेज खुलता है, जहाँ Deposit / Withdraw / Swap से सब कुछ मैनेज कर सकते हैं।

<figure><img src="../../.gitbook/assets/en-solaux-meteora-pool-page.png" alt=""><figcaption></figcaption></figure>

### पूल से लिक्विडिटी हटाना

आधिकारिक पूल पेज पर **Withdraw** चुनें, या GTokenTool का [लिक्विडिटी हटाएँ](https://sol.gtokentool.com/zh-CN/liquidityManagement/remove) इस्तेमाल करें (DAMM V2 आदि में पूल प्रकार सही चुनना पड़ता है)।

## अक्सर पूछे जाने वाले प्रश्न (FAQ)

### Q: क्या 500 डॉलर की लिक्विडिटी ज़रूरी है?

**A:** यह पुराने डॉक्स का «Jupiter पर आसानी से चढ़ने» का अनुभव-आधारित मापदंड था, चेन पर पूल बनाने की कोई सख़्त शर्त नहीं। Jupiter की नवीनतम लिस्टिंग/रूटिंग शर्तें ही मान्य हैं।

## GTokenTool से जुड़ें

* **Telegram समुदाय**: [आधिकारिक ग्रुप जॉइन करें](https://t.me/gtokentool)
* **Twitter (X)**: [नई अपडेट देखें](https://x.com/gtokentool)
* **आधिकारिक दस्तावेज़**: [GitBook डॉक्यूमेंट देखें](https://docs.gtokentool.com/)
* **ओपन सोर्स कोड**: [GitHub रिपॉज़िटरी देखें](https://github.com/Gtokentool/docs/blob/master/SUMMARY.md)
* **वीडियो ट्यूटोरियल**: [YouTube चैनल सब्सक्राइब करें](https://www.youtube.com/@GTokenTool)

> **जोखिम संबंधी सूचना और अस्वीकरण**
>
> GTokenTool को बिना पहले सूचना दिए, किसी भी समय अपने विवेक से किसी भी कारण इस सूचना को बदलने, संशोधित करने या रद्द करने का अधिकार सुरक्षित है।
>
> ऊपर दी गई जानकारी सिर्फ़ संदर्भ के लिए है। GTokenTool इस प्लेटफ़ॉर्म पर उपलब्ध किसी भी वर्चुअल एसेट, उत्पाद या प्रोमोशन की कोई सिफ़ारिश या गारंटी नहीं देता। वर्चुअल एसेट की कीमत में भारी उतार-चढ़ाव होता है; वर्चुअल एसेट में निवेश और ट्रेडिंग बहुत ज़्यादा जोखिम लिए होती है। **सोच-समझकर निवेश करें।**
