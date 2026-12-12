---
description: "Raydium के पुराने (V2 / AMM) आधिकारिक इंटरफ़ेस पर लिक्विडिटी बनाने और हटाने की सहायक जानकारी; बेहतर है कि पहले GTokenTool CreatePool इस्तेमाल करें।"
---

# Raydium V2 में लिक्विडिटी जोड़ने और हटाने का ट्यूटोरियल

**[टूल खोलें](https://sol.gtokentool.com/hi/Token/management)** <!-- tool-cta -->

यह लेख **Raydium के आधिकारिक पुराने लिक्विडिटी इंटरफ़ेस** (जिसे अक्सर V2 / स्टैंडर्ड AMM कहा जाता है और जो OpenBook मार्केट पर निर्भर है) पर पूल जोड़ने और हटाने की मोटी-मोटी प्रक्रिया बताता है। अगर आप मुख्य रूप से GTokenTool इस्तेमाल करते हैं, तो सीधे प्लेटफ़ॉर्म के पूल बनाने वाले पेज पर जाना बेहतर है; शुल्क और चरण मौजूदा साइट के हिसाब से ही मान्य होंगे।

## ज़रूरी तैयारी

1. Phantom जैसा कोई Solana वॉलेट, नेटवर्क मेननेट।
2. लक्ष्य टोकन का **फ़्रीज़ अधिकार आम तौर पर पहले ही छोड़ा हुआ** होना चाहिए (वरना आधिकारिक पूल बनाते समय `freeze authority enabled` की ग़लती आ सकती है)। यह काम [टोकन प्रबंधन](https://sol.gtokentool.com/zh-CN/Token/management) में हो सकता है।
3. अगर आधिकारिक पुराने V2 रास्ते से जा रहे हैं, तो आम तौर पर पहले **OpenBook Market ID** होना ज़रूरी है। GTokenTool पर बेहतर है कि [CreatePool](https://sol.gtokentool.com/zh-CN/liquidityManagement/CreatePool) में **AMM V4** चुनें (प्रक्रिया ख़ुद मार्केट बना देती है, «मार्केट ID बनाना/खोजना» वाला अलग डॉक्स पेज बनाए रखने की ज़रूरत नहीं)।
4. आधिकारिक पूल बनाने का शुल्क, मार्केट किराया और नेटवर्क शुल्क के लिए जगह रखें (रकम Raydium/OpenBook की सेटिंग के हिसाब से बदलती है, जो पेज पर दिखे वही मान्य है)।

## चरण

### सुझाया तरीका: GTokenTool से एक ही जगह पूल बनाएँ

[https://sol.gtokentool.com/zh-CN/liquidityManagement/CreatePool](https://sol.gtokentool.com/zh-CN/liquidityManagement/CreatePool) खोलें, **AMM V4** (या CPMM आदि) चुनें, और [लिक्विडिटी प्रबंधन](../liquidity-management/) के तहत दिए संबंधित ट्यूटोरियल के हिसाब से काम करें। प्लेटफ़ॉर्म सेवा शुल्क **0.08 SOL / पूल** है।

### आधिकारिक V2 इंटरफ़ेस पर पूल जोड़ना (सहायक)

1. Market ID तैयार होने के बाद Raydium का लिक्विडिटी वाला पेज खोलें (आधिकारिक डोमेन और एंट्री बदल सकते हैं, [raydium.io](https://raydium.io) पर मौजूदा नेविगेशन ही मान्य है; पुराने डॉक्स में अक्सर `v2.raydium.io/pools` मिलता है)। अगर Market ID समय पर सहेज नहीं पाए, तो Solana एक्सप्लोरर पर बनाने वाला हैश खोजकर ट्रांज़ैक्शन के विवरण में भी उसे ढूँढ़ सकते हैं:

<figure><img src="../../.gitbook/assets/en-solaux-raydium2-market-id-explorer.png" alt=""><figcaption></figcaption></figure>

2. वॉलेट कनेक्ट करें → पूल बनाएँ → OpenBook मार्केट ID भरें।

<figure><img src="../../.gitbook/assets/en-solaux-raydium2-pools-connect.png" alt=""><figcaption></figcaption></figure>

<figure><img src="../../.gitbook/assets/en-solaux-raydium2-create-pool-type.png" alt=""><figcaption></figcaption></figure>

3. दोनों तरफ़ की संख्या और शुरुआत का समय सेट करें → इनिशियलाइज़ करने की पुष्टि करें। आम तौर पर वॉलेट में **कई** ट्रांज़ैक्शन अप्रूव करने पड़ते हैं; कोई साइन छूट जाए तो काम फ़ेल हो जाता है।

<figure><img src="../../.gitbook/assets/en-solaux-raydium2-amm-amounts.png" alt=""><figcaption></figcaption></figure>

4. AMM / पूल ID सहेज लें। शुरुआत का समय न आया हो तो इंटरफ़ेस पर पोज़िशन कुछ समय नहीं दिख सकती।

### आधिकारिक इंटरफ़ेस से लिक्विडिटी हटाना

1. Raydium के «लिक्विडिटी / Portfolio» में अपनी पोज़िशन खोजें।

<figure><img src="../../.gitbook/assets/en-solaux-raydium2-portfolio-positions.png" alt=""><figcaption></figcaption></figure>

2. हटाने का विकल्प चुनें, LP की संख्या या अनुपात भरें (MAX का मतलब पूरा) → वॉलेट में पुष्टि करें।

<figure><img src="../../.gitbook/assets/en-solaux-raydium2-pool-position.png" alt=""><figcaption></figcaption></figure>

<figure><img src="../../.gitbook/assets/en-solaux-raydium2-remove-liquidity.png" alt=""><figcaption></figcaption></figure>

GTokenTool का [लिक्विडिटी हटाएँ](https://sol.gtokentool.com/zh-CN/liquidityManagement/remove) भी इस्तेमाल कर सकते हैं (सेवा शुल्क **0.005 SOL**)।

## परिणाम और ज़रूरी बातें

* आधिकारिक UI में कभी-कभी अटकना आम बात है; लंबे समय तक जवाब न मिले तो पेज रीफ़्रेश करें, नोड बदलें या GTokenTool पर आ जाएँ।
* Solana पर «पूल लॉक» करने का आम तरीका [LP बर्न करना](../liquidity-management/burn-liquidity.md) या [लॉक बनाना](../lock/create-lock.md) है, न कि केंद्रीकृत लॉकिंग प्लेटफ़ॉर्म वाला तरीका।

## अक्सर पूछे जाने वाले प्रश्न (FAQ)

### Q: base token freeze authority enabled का संदेश आ रहा है?

**A:** पहले फ़्रीज़ अधिकार छोड़ें, फिर पूल बनाएँ।

### Q: base lot size is zero का संदेश आ रहा है?

**A:** कोट करने वाली तरफ़ का बैलेंस कम है या संख्या बहुत छोटी है; कोट टोकन की संख्या बढ़ाएँ।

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
