---
description: "Raydium के स्टैंडर्ड/CPMM जैसे आधिकारिक इंटरफ़ेस पर पूल जोड़ने-हटाने की सहायक जानकारी, साथ में GTokenTool CreatePool से तुलना।"
---

# Raydium V3 में लिक्विडिटी जोड़ने और हटाने का ट्यूटोरियल

**[टूल खोलें](https://sol.gtokentool.com/hi/liquidityManagement/CreatePool)** <!-- tool-cta -->

समुदाय के डॉक्स में «Raydium V3» से अक्सर **वह स्टैंडर्ड पूल (CPMM आदि) वाला रास्ता** मतलब होता है जिसमें ख़ुद OpenBook बनाने की ज़रूरत नहीं पड़ती और शुल्क कम होता है। बटन पर लिखा असली टेक्स्ट Raydium की वेबसाइट के मौजूदा UI पर ही निर्भर है; GTokenTool पर यह CreatePool के **CPMM** (और CLMM आदि) विकल्प के बराबर है।

## वीडियो ट्यूटोरियल

{% embed url="https://youtu.be/AEkgk44asBI" %}

## ज़रूरी तैयारी

1. Solana वॉलेट; टोकन पर Raydium की शर्तों के हिसाब से फ़्रीज़/मिंट अधिकार संभालें (आम तौर पर फ़्रीज़ अधिकार छोड़ना पड़ता है)।
2. पूल बनाने का शुल्क (आधिकारिक CPMM पर आम तौर पर **0.2 SOL** के आस-पास) और नेटवर्क शुल्क के लिए जगह रखें; GTokenTool अलग से प्लेटफ़ॉर्म शुल्क **0.08 SOL / पूल** लेता है।
3. यह जान लें: कुछ थर्ड-पार्टी स्नाइपर/डैशबोर्ड टूल CPMM/CLMM को पूरी तरह सपोर्ट नहीं करते।

## चरण

### सुझाया तरीका: GTokenTool

1. [https://sol.gtokentool.com/zh-CN/liquidityManagement/CreatePool](https://sol.gtokentool.com/zh-CN/liquidityManagement/CreatePool) खोलें।
2. **CPMM** (स्टैंडर्ड कॉन्स्टेंट प्रोडक्ट) या **CLMM** चुनें।
3. टोकन जोड़ी और संख्या/कीमत भरें → साइन करें। विवरण [Raydium CPMM ट्यूटोरियल](../liquidity-management/raydium-cpmm-create-liquidity.md), [CLMM ट्यूटोरियल](../liquidity-management/raydium-clmm-create-liquidity.md) में देखें।

### आधिकारिक इंटरफ़ेस पर पूल जोड़ना (सहायक)

1. [https://raydium.io/liquidity-pools/](https://raydium.io/liquidity-pools/) खोलें (या वेबसाइट के नेविगेशन में लिक्विडिटी वाली एंट्री), और वॉलेट कनेक्ट करें। ऊपर दाईं ओर सेटिंग में भाषा भी बदल सकते हैं:

<figure><img src="../../.gitbook/assets/en-solaux-raydium-settings-language.png" alt=""><figcaption></figcaption></figure>

2. बनाएँ चुनें → स्टैंडर्ड AMM / CPMM (कंसंट्रेटेड लिक्विडिटी चाहिए तो CLMM चुनें, जिसका काम ज़्यादा पेचीदा है)।

<figure><img src="../../.gitbook/assets/en-solaux-raydium-v3-pools-page.png" alt=""><figcaption></figcaption></figure>

<figure><img src="../../.gitbook/assets/en-solaux-raydium-v3-create-pool-type.png" alt=""><figcaption></figcaption></figure>

3. टोकन की संख्या, कोट की संख्या, शुरुआत का समय और शुरुआती कीमत भरें → इनिशियलाइज़ करें और वॉलेट में पुष्टि करें।

<figure><img src="../../.gitbook/assets/en-solaux-raydium-v3-initial-liquidity.png" alt=""><figcaption></figcaption></figure>

<figure><img src="../../.gitbook/assets/en-solaux-raydium-v3-start-time.png" alt=""><figcaption></figcaption></figure>

शुरुआत के समय के लिए Raydium आम तौर पर UTC और स्थानीय टाइम ज़ोन दोनों दिखाता है:

<figure><img src="../../.gitbook/assets/en-solaux-raydium-v3-start-time-calendar.png" alt=""><figcaption></figcaption></figure>

<figure><img src="../../.gitbook/assets/en-solaux-raydium-v3-clmm-price-range.png" alt=""><figcaption></figcaption></figure>

4. सफलता के संदेश में दिखने वाली पूल की जानकारी सहेज लें।

<figure><img src="../../.gitbook/assets/en-solaux-raydium-v3-clmm-deposit-amount.png" alt=""><figcaption></figcaption></figure>

### लिक्विडिटी हटाना

* आधिकारिक: Portfolio / मेरी पोज़िशन में स्टैंडर्ड पूल खोजें और अनुपात के हिसाब से हटाएँ।

<figure><img src="../../.gitbook/assets/en-solaux-raydium-v3-portfolio-positions.png" alt=""><figcaption></figcaption></figure>

<figure><img src="../../.gitbook/assets/image (325).png" alt=""><figcaption></figcaption></figure>

* या GTokenTool का [लिक्विडिटी हटाएँ](https://sol.gtokentool.com/zh-CN/liquidityManagement/remove) इस्तेमाल करें।

अगर शुरुआत का समय भविष्य में सेट किया है, तो शुरुआत से पहले पोज़िशन नहीं दिख सकती।

## अक्सर पूछे जाने वाले प्रश्न (FAQ)

### Q: पुराने V2 की तुलना में V3/CPMM के क्या फ़ायदे हैं?

**A:** आम तौर पर Market ID ख़ुद बनाना नहीं पड़ता, पूल बनाने की लागत कम होती है और Token-2022 का सपोर्ट आसान होता है। कमी यह है कि कुछ पुराने टूलचेन इसे अभी सपोर्ट नहीं करते।

### Q: फ़्रीज़ अधिकार बंद नहीं किया?

**A:** [टोकन प्रबंधन](https://sol.gtokentool.com/zh-CN/Token/management) में जाकर फ़्रीज़ अधिकार छोड़ें और फिर कोशिश करें; फिर भी फ़ेल हो तो कैश साफ़ करें या नेटवर्क बदलकर दोबारा कोशिश करें।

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
