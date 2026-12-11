---
description: "Sui पर NFT बनाएँ: Move मॉड्यूल से नॉन-फंजिबल टोकन जारी करने का उदाहरण।"
---

# Sui पर एक नॉन-फंजिबल टोकन बनाना

Sui पर सब कुछ ऑब्जेक्ट होता है, और ऑब्जेक्ट अपने आप में अनोखे, बदले न जा सकने वाले और मालिकाना रखने वाले होते हैं; इसलिए तकनीकी रूप से एक बेसिक टाइप पब्लिश करना ही एक खास NFT बनाने के लिए काफ़ी है। यह लेख एक ऐसा Move उदाहरण मॉड्यूल देता है जो Devnet पर सीधे चलाया जा सकता है और NFT का मिंट, ट्रांसफ़र, विवरण अपडेट तथा बर्न दिखाता है।

## वीडियो ट्यूटोरियल

{% embed url="https://www.youtube.com/watch?v=DC1uqo8N6UU" %}

## ज़रूरी तैयारी

1. Sui CLI और Move डेवलपमेंट एनवायरनमेंट इंस्टॉल करें।
2. टेस्ट के लिए Devnet पर जाएँ, ताकि मेननेट पर गलती से कोई काम न हो जाए।
3. टेस्ट के लिए एक वॉलेट पता रखें और गैस चुकाने के लिए टेस्ट SUI लें।

## चरण

### 1. NFT मॉड्यूल लिखें

नया Move मॉड्यूल बनाएँ; उदाहरण कोड नीचे है:

```html
module examples::devnet_nft {
    use sui::url::{Self, Url};
    use std::string;
    use sui::object::{Self, ID, UID};
    use sui::event;
    use sui::transfer;
    use sui::tx_context::{Self, TxContext};

    /// An example NFT that can be minted by anybody
    struct DevNetNFT has key, store {
        id: UID,
        /// Name for the token
        name: string::String,
        /// Description of the token
        description: string::String,
        /// URL for the token
        url: Url,
        // TODO: allow custom attributes
    }

    // ===== Events =====

    struct NFTMinted has copy, drop {
        // The Object ID of the NFT
        object_id: ID,
        // The creator of the NFT
        creator: address,
        // The name of the NFT
        name: string::String,
    }

    // ===== Public view functions =====

    /// Get the NFT's `name`
    public fun name(nft: &DevNetNFT): &string::String {
        &nft.name
    }

    /// Get the NFT's `description`
    public fun description(nft: &DevNetNFT): &string::String {
        &nft.description
    }

    /// Get the NFT's `url`
    public fun url(nft: &DevNetNFT): &Url {
        &nft.url
    }

    // ===== Entrypoints =====

    /// Create a new devnet_nft
    public fun mint_to_sender(
        name: vector<u8>,
        description: vector<u8>,
        url: vector<u8>,
        ctx: &mut TxContext
    ) {
        let sender = tx_context::sender(ctx);
        let nft = DevNetNFT {
            id: object::new(ctx),
            name: string::utf8(name),
            description: string::utf8(description),
            url: url::new_unsafe_from_bytes(url)
        };

        event::emit(NFTMinted {
            object_id: object::id(&nft),
            creator: sender,
            name: nft.name,
        });

        transfer::public_transfer(nft, sender);
    }

    /// Transfer `nft` to `recipient`
    public fun transfer(
        nft: DevNetNFT, recipient: address, _: &mut TxContext
    ) {
        transfer::public_transfer(nft, recipient)
    }

    /// Update the `description` of `nft` to `new_description`
    public fun update_description(
        nft: &mut DevNetNFT,
        new_description: vector<u8>,
        _: &mut TxContext
    ) {
        nft.description = string::utf8(new_description)
    }

    /// Permanently delete `nft`
    public fun burn(nft: DevNetNFT, _: &mut TxContext) {
        let DevNetNFT { id, name: _, description: _, url: _ } = nft;
        object::delete(id)
    }
}
```

### 2. मॉड्यूल पब्लिश करें और NFT मिंट करें

Sui CLI से मॉड्यूल पब्लिश करें, फिर `mint_to_sender` कॉल करें और नाम, विवरण तथा इमेज URL डालकर मिंट करें; मिंट हुआ NFT कॉल करने वाले के पते पर चला जाता है।

## परिणाम और ज़रूरी बातें

* मॉड्यूल पब्लिश होने के बाद मिंट फ़ंक्शन कॉल किया जा सकता है; NFT ऑब्जेक्ट के रूप में रहता है और उसे ट्रांसफ़र किया जा सकता है, विवरण अपडेट किया जा सकता है या बर्न किया जा सकता है।
* उदाहरण में `url` सिर्फ़ डेमो के लिए है; असली प्रोजेक्ट में भरोसेमंद इमेज स्टोरेज का पता इस्तेमाल करें।
* पहले Devnet पर टेस्ट करें और तर्क सही मिलने के बाद ही मेननेट पर डिप्लॉय करें।
* यह उदाहरण डेवलपर के लिए है, जिसके लिए Move और कमांड लाइन की बुनियादी जानकारी चाहिए।

## अक्सर पूछे जाने वाले प्रश्न

### Q: उदाहरण सीधे मेननेट पर चल सकता है?

**A:** चल सकता है, लेकिन पहले Devnet पर जाँचें और अपने मॉड्यूल नाम, इवेंट तथा अधिकारों का डिज़ाइन डालें।

### Q: NFT की इमेज कहाँ रखी जाती है?

**A:** उदाहरण सिर्फ़ URL सेव करता है; इमेज किसी सार्वजनिक रूप से खुलने वाली जगह (जैसे IPFS या इमेज होस्टिंग) पर रखें, ऑन-चेन सिर्फ़ लिंक दर्ज होता है।

### Q: NFT को बदला न जा सके, ऐसा कैसे करें?

**A:** `update_description` जैसे बदलाव वाले फ़ंक्शन सार्वजनिक न रखें, या मॉड्यूल से वे एंट्री पॉइंट हटा दें — इससे मेटाडेटा अपरिवर्तनीय रहता है।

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
