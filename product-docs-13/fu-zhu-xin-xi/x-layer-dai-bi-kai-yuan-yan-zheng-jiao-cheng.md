---
description: "OKLink एक्सप्लोरर पर X Layer टोकन को ओपन-सोर्स करने की पूरी गाइड"
---

# X Layer टोकन ओपन-सोर्स वेरिफ़िकेशन ट्यूटोरियल

**[टूल खोलें](https://www.gtokentool.com/hi/managetokens?chainId=196)** <!-- tool-cta -->

कई लोग GTokenTool पर टोकन बनाने के बाद समझ नहीं पाते कि उसे ओपन-सोर्स कैसे करें। यह ट्यूटोरियल बताता है कि X Layer (OK चेन) पर बने टोकन का ओपन-सोर्स वेरिफ़िकेशन कैसे करें।

## **ओपन-सोर्स का मतलब क्या है?** <a href="#shen-me-shi-kai-yuan" id="shen-me-shi-kai-yuan"></a>

ओपन-सोर्स का मतलब है टोकन कॉन्ट्रैक्ट का पूरा कोड सबके सामने रखना, ताकि कोई भी ब्लॉक एक्सप्लोरर पर आपके टोकन का कोड देख सके। इससे साफ़ पता चल जाता है कि कोड में कोई छिपा दरवाज़ा (बैकडोर) है या नहीं। ओपन-सोर्स करने का मक़सद यही है कि उपयोगकर्ताओं का भरोसा बने।

## **X Layer टोकन ओपन-सोर्स करने के चरण** <a href="#ru-he-kai-yuan" id="ru-he-kai-yuan"></a>

### **1. टोकन मैनेजमेंट पेज खोलें** सबसे पहले टोकन मैनेजमेंट पेज खोलें: [https://www.gtokentool.com/managetokens?chainId=196](https://www.gtokentool.com/managetokens?chainId=196)

पेज खुलने पर X Layer चेन चुनें और वॉलेट कनेक्ट करें।

<figure><img src="../.gitbook/assets/en-aux-xlayer-manage-tokens.png" alt=""><figcaption><p>वॉलेट कनेक्ट करें और X Layer चेन चुनें</p></figcaption></figure>

### **2. टोकन चुनकर कंसोल में जाएँ**

### **3. "ब्लॉक एक्सप्लोरर खोलें" पर क्लिक करें**

### **4. "कॉन्ट्रैक्ट" पर क्लिक करें**

### **5. "कॉन्ट्रैक्ट वेरिफ़ाई करें" पर क्लिक करें**

### 6. संबंधित पैरामीटर भरें

**कॉन्ट्रैक्ट पता:** टोकन का कॉन्ट्रैक्ट पता भरें।

**कंपाइलर टाइप:** Solidity(SingleFile)

**कंपाइलर वर्ज़न:** v0.8.6+commit.11564f7e

भरने के बाद "`अगला`" पर क्लिक करें।

<figure><img src="../.gitbook/assets/en-aux-xlayer-verify-parameters.png" alt=""><figcaption><p>संबंधित पैरामीटर भरें</p></figcaption></figure>

### 7. संबंधित पैरामीटर चुनें

**ऑप्टिमाइज़ेशन चालू करें:** हाँ

**ऑप्टिमाइज़ेशन रन:** 200

**IR पर आधारित:** नहीं

**ओपन-सोर्स लाइसेंस टाइप:** MIT License (MIT)

**EVM वर्ज़न:** default

<figure><img src="../.gitbook/assets/en-aux-xlayer-verify-compiler-options.png" alt=""><figcaption><p>संबंधित पैरामीटर चुनें</p></figcaption></figure>

### 8. सोर्स कोड कॉपी करें

कंसोल पेज पर लौटें और "`सोर्स कोड कॉपी करें`" पर क्लिक करें।

<figure><img src="../.gitbook/assets/Snipaste_2025-09-09_19-43-21.png" alt=""><figcaption><p>सोर्स कोड कॉपी करें</p></figcaption></figure>

कॉपी करने के बाद ओपन-सोर्स वाले पेज पर पेस्ट करें।

<figure><img src="../.gitbook/assets/en-aux-xlayer-verify-source-code.png" alt=""><figcaption><p>कॉन्ट्रैक्ट का सोर्स कोड पेस्ट करें</p></figcaption></figure>

### 9. "सबमिट करें" पर क्लिक करें

<figure><img src="../.gitbook/assets/en-aux-xlayer-verify-submit.png" alt=""><figcaption><p>"सबमिट करें" पर क्लिक करें</p></figcaption></figure>

थोड़ी देर बाद ओपन-सोर्स पूरा हो जाएगा।

<figure><img src="../.gitbook/assets/Snipaste_2025-09-09_19-47-41.png" alt=""><figcaption><p>ओपन-सोर्स पूरा हुआ</p></figcaption></figure>

कॉन्ट्रैक्ट पते पर क्लिक करें, फिर "`कॉन्ट्रैक्ट`" पर क्लिक करें — कॉन्ट्रैक्ट ओपन-सोर्स दिखेगा।

<figure><img src="../.gitbook/assets/en-aux-xlayer-contract-verified.png" alt=""><figcaption><p>कॉन्ट्रैक्ट का सोर्स कोड वेरिफ़ाई हो गया</p></figcaption></figure>

### GTokenTool से जुड़ें <a href="#lian-jie-gtokentool" id="lian-jie-gtokentool"></a>

* **Telegram कम्युनिटी**: [आधिकारिक ग्रुप से जुड़ें](https://t.me/gtokentool)
* **Twitter (X)**: [नई अपडेट के लिए फ़ॉलो करें](https://x.com/gtokentool)
* **आधिकारिक डॉक्स**: [Gitbook डॉक्स देखें](https://docs.gtokentool.com/)
* **ओपन-सोर्स कोड**: [GitHub रिपॉज़िटरी देखें](https://github.com/Gtokentool/docs/blob/master/SUMMARY.md)
* **वीडियो ट्यूटोरियल**: [YouTube चैनल सब्सक्राइब करें](https://www.youtube.com/@GTokenTool)

> जोखिम सूचना और अस्वीकरण
>
> GTokenTool को किसी भी समय, अपने पूर्ण विवेक से, किसी भी कारण से इस सूचना को बदलने, संशोधित करने या रद्द करने का अधिकार सुरक्षित है; इसके लिए पहले से सूचित करना ज़रूरी नहीं।
>
> ऊपर दी गई जानकारी सिर्फ़ संदर्भ के लिए है। GTokenTool इस प्लेटफ़ॉर्म पर मौजूद किसी भी वर्चुअल संपत्ति, प्रोडक्ट या प्रोमोशन की कोई सिफ़ारिश या गारंटी नहीं देता। वर्चुअल संपत्तियों की कीमत में बहुत उतार-चढ़ाव होता है; इनमें निवेश या ट्रेडिंग में बड़ा जोखिम है। **कृपया सोच-समझकर निवेश करें।**
