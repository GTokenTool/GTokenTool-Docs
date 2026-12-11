---
description: "Sui चेन पर Cetus पूल: CLMM पूल बनाएँ और शुरुआती लिक्विडिटी डालें।"
---

# Sui चेन पर Cetus में लिक्विडिटी पूल बनाना और लिक्विडिटी जोड़ना

Cetus Sui इकोसिस्टम का एक बड़ा डिसेंट्रलाइज़्ड एक्सचेंज (DEX) है, जो Uniswap V3 जैसे मेकैनिज़्म पर चलता है; इसका मुख्य प्रोटोकॉल CLMM (कॉन्संट्रेटेड लिक्विडिटी मार्केट मेकर) है। यह लेख Cetus पर लिक्विडिटी पूल बनाने और उसमें शुरुआती लिक्विडिटी डालने की पूरी प्रक्रिया दिखाता है।

ध्यान दें: Cetus पर AMM पूल नहीं बनाए जा सकते, सिर्फ़ CLMM पूल बनते हैं।

## वीडियो ट्यूटोरियल

{% embed url="https://www.youtube.com/watch?v=DC1uqo8N6UU" %}

## ज़रूरी तैयारी

1. Sui Wallet वॉलेट (अब Slush) इंस्टॉल करके बैकअप ले लें: [Sui Wallet वॉलेट इंस्टॉल और उपयोग ट्यूटोरियल](sui-wallet-qian-bao-an-zhuang-shi-yong-jiao-cheng.md)।
2. गैस चुकाने के लिए वॉलेट में पर्याप्त SUI रखें।
3. टोकन जोड़ी बनाने वाले दो टोकन तैयार रखें और देख लें कि शुरुआती लिक्विडिटी डालने के लिए बैलेंस पर्याप्त है।

<figure><img src="../.gitbook/assets/en-sui3-cetus-home.png" alt=""><figcaption></figcaption></figure>

## चरण

### 1. वॉलेट कनेक्ट करें

Cetus की आधिकारिक वेबसाइट खोलें: [https://app.cetus.zone/](https://app.cetus.zone/), और ऊपर दाईं ओर «वॉलेट कनेक्ट करें» बटन पर क्लिक करें।

<figure><img src="../.gitbook/assets/en-sui3-cetus-pools-connect.png" alt=""><figcaption></figcaption></figure>

अपना वॉलेट ऐप चुनें:

<figure><img src="../.gitbook/assets/en-sui3-cetus-wallet-list.png" alt=""><figcaption></figcaption></figure>

कनेक्ट होने के बाद ऊपर दाईं ओर वॉलेट पता दिखता है। ऊपर बाईं ओर **Earn** → **Pools** पर क्लिक करें, या सीधे [https://app.cetus.zone/pools](https://app.cetus.zone/pools) खोलें:

{% embed url="https://app.cetus.zone/pools" %}

<figure><img src="../.gitbook/assets/en-sui3-cetus-earn-menu.png" alt=""><figcaption></figcaption></figure>

### 2. पूल बनाने के पेज पर जाएँ

<figure><img src="../.gitbook/assets/en-sui3-cetus-pools.png" alt=""><figcaption></figcaption></figure>

### 3. टोकन जोड़ी चुनें

<figure><img src="../.gitbook/assets/en-sui3-cetus-create-pool.png" alt=""><figcaption></figcaption></figure>

टोकन जोड़ी में बदलाव करें: जिस टोकन को बदलना है उस पर क्लिक करके दूसरा टोकन चुनें; टोकन का पता डालकर भी खोज सकते हैं। उदाहरण में SUI और GToken (अपना बनाया टोकन) चुना गया है।

<figure><img src="../.gitbook/assets/en-sui3-cetus-token-search.png" alt=""><figcaption></figcaption></figure>

चुनने के बाद «continue» पर क्लिक करके अगले चरण पर जाएँ:

<figure><img src="../.gitbook/assets/en-sui3-cetus-fee-tier.png" alt=""><figcaption></figcaption></figure>

<figure><img src="../.gitbook/assets/en-sui3-cetus-price-range.png" alt=""><figcaption></figcaption></figure>

### 4. जमा राशि चुनें और टोकन पूल में डालें

जमा राशि तय करें; पूल बनते समय यही टोकन पूल में डाले जाते हैं:

<figure><img src="../.gitbook/assets/en-sui3-cetus-deposit-amounts.png" alt=""><figcaption></figcaption></figure>

«बनाएँ» पर क्लिक करें:

<figure><img src="../.gitbook/assets/en-sui3-cetus-create-button.png" alt=""><figcaption></figcaption></figure>

अभी सेट की गई पूल की जानकारी जाँचें और सब ठीक मिलने पर बटन पर क्लिक करें:

<figure><img src="../.gitbook/assets/en-sui3-cetus-preview.png" alt=""><figcaption></figcaption></figure>

क्लिक करने पर वॉलेट में ट्रांज़ैक्शन की पुष्टि माँगी जाएगी:

<figure><img src="../.gitbook/assets/image (462).png" alt=""><figcaption></figcaption></figure>

ट्रांज़ैक्शन की पुष्टि होते ही पूल बन जाता है और लिक्विडिटी जुड़ जाती है:

<figure><img src="../.gitbook/assets/image (463).png" alt=""><figcaption></figcaption></figure>

### 5. नए बने पूल को खोजें

पहले चरण वाले पेज पर लौटें, टोकन का पता डालें और «सभी पूल» पर क्लिक करें। Cetus का फ़्रंटएंड नया पूल दिखाने में आम तौर पर लगभग 3 मिनट लेता है:

<figure><img src="../.gitbook/assets/en-sui3-cetus-pool-search.png" alt=""><figcaption></figcaption></figure>

अभी बनाए गए पूल की जानकारी मिल जाती है:

<figure><img src="../.gitbook/assets/en-sui3-cetus-pool-results.png" alt=""><figcaption></figcaption></figure>

## परिणाम और ज़रूरी बातें

* ट्रांज़ैक्शन की पुष्टि होते ही पूल बन जाता है; लिक्विडिटी ट्रांज़ैक्शन कन्फ़र्म होने पर ही जुड़ती है।
* Cetus पर सिर्फ़ CLMM पूल बनते हैं; AMM पूल चाहिए तो किसी दूसरे प्लेटफ़ॉर्म का इस्तेमाल करें।
* नया पूल फ़्रंटएंड पर दिखने में लगभग 3 मिनट की देर हो सकती है, यह सामान्य है।
* यह पूरी प्रक्रिया Cetus के तीसरे-पक्ष प्लेटफ़ॉर्म पर होती है; गैस और पूल बनाने के नियमों के लिए Cetus के पेज पर दिखने वाला संदेश मानें।

## अक्सर पूछे जाने वाले प्रश्न

### Q: AMM पूल क्यों नहीं बन रहा?

**A:** Cetus सिर्फ़ CLMM कॉन्संट्रेटेड लिक्विडिटी पूल सपोर्ट करता है, पारंपरिक AMM पूल नहीं; AMM पूल के लिए ऐसा प्लेटफ़ॉर्म चुनें जो AMM सपोर्ट करता हो।

### Q: पूल बनने के बाद भी फ़्रंटएंड पर नहीं दिख रहा?

**A:** Cetus के फ़्रंटएंड पर लगभग 3 मिनट की देर होती है; थोड़ा रुककर टोकन का पता दोबारा खोजें।

### Q: जमा राशि तुरंत पूल में चली जाती है?

**A:** हाँ। पूल बनाने वाला ट्रांज़ैक्शन कन्फ़र्म होते ही तय राशि के टोकन पूल में डल जाते हैं।

## GTokenTool से जुड़ें

* **Telegram समुदाय**: [आधिकारिक ग्रुप जॉइन करें](https://t.me/gtokentool)
* **Twitter (X)**: [नई अपडेट फ़ॉलो करें](https://x.com/gtokentool)
* **आधिकारिक दस्तावेज़**: [GitBook दस्तावेज़ देखें](https://docs.gtokentool.com/)
* **ओपन सोर्स कोड**: [GitHub रिपॉज़िटरी देखें](https://github.com/Gtokentool/docs/blob/master/SUMMARY.md)
* **वीडियो ट्यूटोरियल**: [YouTube चैनल सब्सक्राइब करें](https://www.youtube.com/@GTokenTool)

> **जोखिम चेतावनी और अस्वीकरण**
>
> GTokenTool बिना पूर्व सूचना के किसी भी समय, किसी भी कारण से इस नोटिस को बदलने, संशोधित करने या वापस लेने का अधिकार रखता है।
>
> ऊपर दी गई जानकारी केवल संदर्भ के लिए है। GTokenTool इस प्लेटफ़ॉर्म पर किसी भी वर्चुअल एसेट, प्रोडक्ट या प्रमोशन की सिफ़ारिश या गारंटी नहीं करता। वर्चुअल एसेट की कीमतें बहुत अस्थिर होती हैं और निवेश में बड़ा जोखिम है। **सावधानी से निवेश करें।**
