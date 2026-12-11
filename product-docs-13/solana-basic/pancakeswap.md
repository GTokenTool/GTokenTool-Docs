---
description: "PancakeSwap पर V2 लिक्विडिटी जोड़ें या हटाएँ — वॉलेट कनेक्ट करना, ट्रेडिंग जोड़ी चुनना, अप्रूवल और पूल हटाने के चरणों सहित।"
---

# PancakeSwap लिक्विडिटी जोड़ें / हटाएँ — ट्यूटोरियल

PancakeSwap, BSC पर सबसे ज़्यादा इस्तेमाल होने वाला DEX है। यह ट्यूटोरियल V2 के मानक तरीके से चलता है: अपने टोकन को BNB, USDT जैसे बेस टोकन के साथ ट्रेडिंग जोड़ी में जोड़कर लिक्विडिटी डालें। पूल हटाने का काम भी उसी लिक्विडिटी पेज से होता है।

## ज़रूरी तैयारी

1. एक EVM वॉलेट ([MetaMask इंस्टॉल करने का ट्यूटोरियल](https://docs.gtokentool.com/fu-zhu-xin-xi/metamask-installation)), और BSC पर स्विच किया हुआ।
2. वॉलेट में थोड़ा BNB गैस के लिए, और पूल में डालने वाले दोनों टोकन।
3. टोकन कॉन्ट्रैक्ट पता। एक ही नाम वाले नकली टोकन चुनने से बचें।
4. शुरुआती कीमत पहले तय कर लें: V2 पूल की कीमत दोनों तरफ़ जमा की गई मात्रा के अनुपात से तय होती है।
5. ट्रांसफ़र टैक्स, डिविडेंड या एक पते की सीमा वाले टोकन सिर्फ़ V2 में जोड़ें, V3 में नहीं।

## चरण

### 1. वॉलेट कनेक्ट करें

PancakeSwap खोलें: [https://pancakeswap.finance/?chain=bsc](https://pancakeswap.finance/?chain=bsc), और ऊपर दाईं ओर «Connect Wallet» पर क्लिक करें।

<figure><img src="../.gitbook/assets/en-solb-pancake-home.png" alt=""><figcaption><p>PancakeSwap खोलें</p></figcaption></figure>

MetaMask चुनें और वॉलेट में पुष्टि करें।

<figure><img src="../.gitbook/assets/en-solb-pancake-connect-wallet.png" alt=""><figcaption><p>वॉलेट चुनें</p></figcaption></figure>

<figure><img src="../.gitbook/assets/en-solb-pancake-wallet-connected.png" alt=""><figcaption><p>कनेक्शन सफल</p></figcaption></figure>

### 2. लिक्विडिटी पेज खोलें और V2 चुनें

मेन्यू में «Earn» → «Farm / Liquidity» ढूँढ़ें, या सीधे [लिक्विडिटी पोज़िशन पेज](https://pancakeswap.finance/liquidity/positions) खोलें।

<figure><img src="../.gitbook/assets/en-solb-pancake-liquidity-pools.png" alt=""><figcaption><p>लिक्विडिटी में जाएँ</p></figcaption></figure>

<figure><img src="../.gitbook/assets/en-solb-pancake-positions.png" alt=""><figcaption><p>लिक्विडिटी पोज़िशन पेज</p></figcaption></figure>

«Add Liquidity» पर क्लिक करें।

<figure><img src="../.gitbook/assets/en-solb-pancake-add-liquidity.png" alt=""><figcaption><p>लिक्विडिटी जोड़ें</p></figcaption></figure>

### 3. ट्रेडिंग जोड़ी चुनें

दो टोकन चुनें: आमतौर पर बाईं तरफ़ BNB या USDT, और दाईं तरफ़ अपना टोकन।

<figure><img src="../.gitbook/assets/en-solb-pancake-choose-pair.png" alt=""><figcaption><p>ट्रेडिंग जोड़ी चुनें</p></figcaption></figure>

<figure><img src="../.gitbook/assets/en-solb-pancake-token-search.png" alt=""><figcaption><p>अपना टोकन खोजें</p></figcaption></figure>

जोड़ी चुनने के बाद ज़रूर «V2 liquidity» चुनें। V3 सिर्फ़ स्टैंडर्ड टोकन के लिए ठीक है, मैकेनिज़्म वाले टोकन V2 में ही जोड़ें।

<figure><img src="../.gitbook/assets/en-solb-pancake-choose-v2.png" alt=""><figcaption><p>V2 चुनें</p></figcaption></figure>

### 4. मात्रा भरें, अप्रूवल दें और जोड़ें

अपनी योजना के हिसाब से दोनों तरफ़ की टोकन मात्रा भरें। दोनों मात्राओं का अनुपात ही शुरुआती कीमत है: जैसे 1000 USDT + 1000 टोकन का मतलब है लॉन्च कीमत 1U।

<figure><img src="../.gitbook/assets/en-solb-pancake-enter-amounts.png" alt=""><figcaption><p>दोनों तरफ़ की मात्रा भरें</p></figcaption></figure>

एक के बाद एक USDT और अपने टोकन का अप्रूवल दें।

<figure><img src="../.gitbook/assets/en-solb-pancake-enable-usdt.png" alt=""><figcaption><p>टोकन का अप्रूवल दें</p></figcaption></figure>

अप्रूवल सफल होने पर «Add» पर क्लिक करें और वॉलेट में पुष्टि करें। काम पूरा होने पर लिक्विडिटी पेज पर लौटने से पूल की जानकारी दिख जाएगी।

<figure><img src="../.gitbook/assets/14.jpg" alt=""><figcaption><p>जोड़ना पूरा हुआ</p></figcaption></figure>

### 5. लिक्विडिटी हटाएँ (पूल निकालें)

लिक्विडिटी पेज पर अपनी पोज़िशन ढूँढ़ें और «Manage» पर क्लिक करें।

<figure><img src="../.gitbook/assets/en-solb-pancake-position-actions.png" alt=""><figcaption><p>पोज़िशन मैनेज करें</p></figcaption></figure>

«Remove» पर क्लिक करें।

<figure><img src="../.gitbook/assets/en-solb-pancake-remove-form.png" alt=""><figcaption><p>लिक्विडिटी हटाएँ</p></figcaption></figure>

निकालने का प्रतिशत चुनें: 50% से आधा, `Max` से 100%।

<figure><img src="../.gitbook/assets/en-solb-pancake-remove-percentage.png" alt=""><figcaption><p>निकालने का प्रतिशत चुनें</p></figcaption></figure>

अप्रूवल पर क्लिक करें और वॉलेट में मंज़ूरी दें।

<figure><img src="../.gitbook/assets/en-solb-pancake-remove-enable.png" alt=""><figcaption><p>अप्रूवल</p></figcaption></figure>

<figure><img src="../.gitbook/assets/19.jpg" alt=""><figcaption><p>वॉलेट में पुष्टि</p></figcaption></figure>

फिर «Remove» पर क्लिक करें और ट्रांज़ैक्शन की पुष्टि करते जाएँ — लिक्विडिटी निकल जाएगी। लिक्विडिटी पेज पर लौटने पर पोज़िशन गायब हो जाएगी।

<figure><img src="../.gitbook/assets/en-solb-pancake-remove-confirm.png" alt=""><figcaption><p>हटाने की पुष्टि करें</p></figcaption></figure>

<figure><img src="../.gitbook/assets/21.jpg" alt=""><figcaption><p>चेन पर पुष्टि की प्रतीक्षा</p></figcaption></figure>

<figure><img src="../.gitbook/assets/22.jpg" alt=""><figcaption><p>पूरा हुआ</p></figcaption></figure>

<figure><img src="../.gitbook/assets/23.jpg" alt=""><figcaption><p>वॉलेट में पुष्टि</p></figcaption></figure>

<figure><img src="../.gitbook/assets/24.jpg" alt=""><figcaption><p>पोज़िशन निकाल दी गई</p></figcaption></figure>

## नतीजे और ज़रूरी बातें

* पूल जुड़ने पर आपको LP टोकन मिलते हैं और आप अपने हिस्से के हिसाब से उस जोड़ी का ट्रेडिंग शुल्क कमाते हैं।
* पूल से सिर्फ़ अपना हिस्सा निकाला जा सकता है; दूसरों की जोड़ी गई लिक्विडिटी नहीं निकलती।
* टोकन सीधे पूल के पते पर न भेजें; पूल में डालना है तो सिर्फ़ «Add Liquidity» का रास्ता है।
* पूल जितना बड़ा, ट्रेडिंग उतनी आसान। PancakeSwap पर आमतौर पर एक ट्रांज़ैक्शन पूल के रिज़र्व के 25% से ज़्यादा नहीं हो सकता; पूल बहुत छोटा हो तो «अपर्याप्त लिक्विडिटी» की गड़बड़ आती है।
* ट्रांसफ़र टैक्स, डिविडेंड या कॉलबैक वाले टोकन सिर्फ़ V2 में जोड़ें; V3 में ये ठीक से काम नहीं कर सकते।

## अक्सर पूछे जाने वाले प्रश्न

### Q: पहली बार पूल बनाते समय कितने टोकन डालें?

**A:** कोई सख़्त नियम नहीं है; यह टोकनॉमिक्स और कीमत की योजना पर निर्भर है। आम सलाह है कि पूल 300U या 1 BNB से कम न रखें, ताकि ट्रेडिंग आसान रहे।

### Q: «अपर्याप्त लिक्विडिटी» का संदेश क्या मतलब रखता है?

**A:** पूल बहुत छोटा है और एक ट्रांज़ैक्शन की मात्रा पूल की क्षमता से ज़्यादा है। राशि घटाएँ, या पूल में और लिक्विडिटी डालकर उसे बड़ा करें।

### Q: पूल हटाते समय क्या दूसरों की लिक्विडिटी भी निकल जाएगी?

**A:** नहीं। सिर्फ़ आपके पास मौजूद LP हिस्सा निकलता है; पूल में दूसरों का हिस्सा अछूता रहता है।

### Q: टोकन सीधे पूल के पते पर ट्रांसफ़र किए जा सकते हैं?

**A:** नहीं। सीधे ट्रांसफ़र का फ़ायदा आर्बिट्राज बॉट उठा लेते हैं; सही तरीका यह है कि PancakeSwap में «Add Liquidity» से पूल में डालें।

### Q: V2 और V3 में क्या चुनें?

**A:** ट्रांसफ़र टैक्स, डिविडेंड या दूसरे मैकेनिज़्म वाले टोकन सिर्फ़ V2 में जोड़ें; V3 फ़िलहाल सिर्फ़ स्टैंडर्ड टोकन के लिए ठीक है।

## GTokenTool से जुड़ें

* **Telegram समुदाय**: [आधिकारिक ग्रुप से जुड़ें](https://t.me/gtokentool)
* **Twitter (X)**: [नई जानकारी के लिए फ़ॉलो करें](https://x.com/gtokentool)
* **आधिकारिक डॉक्यूमेंटेशन**: [GitBook डॉक्यूमेंटेशन देखें](https://docs.gtokentool.com/)
* **ओपन सोर्स कोड**: [GitHub रिपॉज़िटरी देखें](https://github.com/GTokenTool/GTokenTool-Docs)
* **वीडियो ट्यूटोरियल**: [YouTube चैनल सब्सक्राइब करें](https://www.youtube.com/@GTokenTool)

> **जोखिम संबंधी सूचना और अस्वीकरण**
>
> GTokenTool को बिना पूर्व सूचना के, किसी भी समय, किसी भी कारण से इस सूचना को बदलने, संशोधित करने या रद्द करने का पूरा अधिकार सुरक्षित है।
>
> ऊपर दी गई जानकारी सिर्फ़ संदर्भ के लिए है। GTokenTool इस प्लेटफ़ॉर्म पर मौजूद किसी भी वर्चुअल एसेट, प्रोडक्ट या प्रमोशन की कोई सिफ़ारिश या गारंटी नहीं देता। वर्चुअल एसेट की कीमतें बहुत तेज़ी से बदलती हैं, और वर्चुअल एसेट में निवेश या ट्रेडिंग में बहुत बड़ा जोखिम है। **कृपया सोच-समझकर निवेश करें।**
