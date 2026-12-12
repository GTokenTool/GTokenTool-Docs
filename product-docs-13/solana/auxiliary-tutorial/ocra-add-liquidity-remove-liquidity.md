---
description: "Orca के आधिकारिक इंटरफ़ेस या GTokenTool से लिक्विडिटी बनाने/हटाने की सहायक जानकारी।"
---

# Orca में लिक्विडिटी बनाने/हटाने (पूल जोड़ने) का ट्यूटोरियल

**[टूल खोलें](https://sol.gtokentool.com/hi/liquidityManagement/CreatePool)** <!-- tool-cta -->

Orca, Solana के प्रमुख DEX में से एक है। आप Orca के आधिकारिक UI पर पूल जोड़ सकते हैं, या GTokenTool [CreatePool](https://sol.gtokentool.com/zh-CN/liquidityManagement/CreatePool) में **Orca** चुन सकते हैं।

## ज़रूरी तैयारी

1. Solana वॉलेट; प्लेटफ़ॉर्म शुल्क (GTokenTool **0.08 SOL / पूल**) और Orca की तरफ़ के अकाउंट/नेटवर्क शुल्क के लिए जगह रखें।
2. लक्ष्य टोकन और कोट टोकन का बैलेंस; स्टेबल पूल/कंसंट्रेटेड लिक्विडिटी के पैरामीटर का मतलब समझ लें।

## चरण

### सुझाया तरीका: GTokenTool

1. [https://sol.gtokentool.com/zh-CN/liquidityManagement/CreatePool](https://sol.gtokentool.com/zh-CN/liquidityManagement/CreatePool) खोलें।
2. **Orca** चुनें।
3. पेज के हिसाब से शुरुआती कीमत और जमा करने की संख्या भरें → साइन करें। विवरण [Orca पूल बनाने का ट्यूटोरियल](../liquidity-management/orca-create-stable-liquidity.md) में देखें।

### आधिकारिक इंटरफ़ेस (सहायक)

1. [https://www.orca.so](https://www.orca.so) पर लिक्विडिटी/पूल वाली एंट्री खोलें (पुराने डॉक्स में अक्सर `orca.so/create-pool` मिलता है), और वॉलेट कनेक्ट करें। टोकन की जानकारी भरें:

<figure><img src="../../.gitbook/assets/en-solaux-orca-create-pool-types.png" alt=""><figcaption></figcaption></figure>

2. टोकन जोड़ी और पूल प्रकार चुनें, और संख्या या कीमत की सीमा भरें।

<figure><img src="../../.gitbook/assets/en-solaux-orca-concentrated-pool-range.png" alt=""><figcaption></figcaption></figure>

3. ट्रांज़ैक्शन की पुष्टि करें; पोज़िशन की जानकारी सहेज लें। इसे लिक्विडिटी / Portfolio में देख सकते हैं:

<figure><img src="../../.gitbook/assets/en-solaux-orca-liquidity-pools.png" alt=""><figcaption></figcaption></figure>

<figure><img src="../../.gitbook/assets/en-solaux-orca-portfolio-positions.png" alt=""><figcaption></figcaption></figure>

<figure><img src="../../.gitbook/assets/en-solaux-orca-create-position-panel.png" alt=""><figcaption></figcaption></figure>

4. लिक्विडिटी हटाते समय पोज़िशन पेज पर लिक्विडिटी घटाएँ या पोज़िशन बंद करें, और वॉलेट में पुष्टि ही अंतिम मानी जाएगी।

<figure><img src="../../.gitbook/assets/image (315).png" alt=""><figcaption></figcaption></figure>

<figure><img src="../../.gitbook/assets/image (316).png" alt=""><figcaption></figcaption></figure>

## अक्सर पूछे जाने वाले प्रश्न (FAQ)

### Q: क्या Raydium पूल के साथ इसे साझा किया जा सकता है?

**A:** नहीं। अलग-अलग DEX की पोज़िशन आपस में नहीं चलतीं, हटाते समय सही प्लेटफ़ॉर्म चुनना ज़रूरी है।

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
