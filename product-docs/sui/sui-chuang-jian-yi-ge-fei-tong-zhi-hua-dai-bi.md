---
description: Sui 建立 NFT：用 Move 模組發行一個非同質化代幣示例。
---

# Sui建立一個非同質化代幣

在 Sui 上，一切都是物件，而物件是獨一無二、不可替代並具有所有權的，因此從技術上講，釋出一個基礎型別就足以建立一個特定的 NFT。本文給出一個可直接在 Devnet 上執行的 Move 示例模組，演示 NFT 的鑄造、轉移、更新描述與銷燬。

## 影片教程

{% embed url="https://www.youtube.com/watch?v=DC1uqo8N6UU" %}

## 準備事項

1. 安裝 Sui CLI 與 Move 開發環境。
2. 切換到 Devnet 進行測試，避免在主網誤操作。
3. 準備一個用於測試的錢包地址，並領取測試 SUI 支付 Gas。

## 操作步驟

### 1. 編寫 NFT 模組

新建 Move 模組，示例程式碼如下：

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

### 2. 釋出模組並鑄造 NFT

使用 Sui CLI 釋出模組，然後呼叫 `mint_to_sender`，傳入名稱、描述與圖片 URL 即可鑄造；鑄造出的 NFT 會轉移到呼叫者地址。

## 結果與注意事項

* 模組釋出後即可呼叫鑄造函式，NFT 以物件形式存在，可轉移、更新描述或銷燬。
* 示例中的 `url` 僅做演示，實際專案請使用可靠的圖片儲存地址。
* 建議先在 Devnet 測試，確認邏輯無誤後再部署主網。
* 本示例面向開發者，需要基本的 Move 與命令列操作能力。

## 常見問題

### Q: 示例能直接在主網用嗎？

**A:** 可以，但建議先在 Devnet 驗證，並替換為你自己的模組名、事件與許可權設計。

### Q: NFT 的圖片存在哪裡？

**A:** 示例只儲存 URL；圖片需存放在可公開訪問的儲存（如 IPFS 或圖床），鏈上只記錄連結。

### Q: 如何讓 NFT 不可修改？

**A:** 不暴露 `update_description` 等修改函式，或在模組中移除對應入口，即可讓後設資料保持不可變。

## 連線 GTokenTool

* **Telegram 社群**：[加入官方群組](https://t.me/gtokentool)
* **Twitter (X)**：[關注最新動態](https://x.com/gtokentool)
* **官方文件**：[檢視 GitBook 文件](https://docs.gtokentool.com/tw/)
* **開原始碼**：[訪問 GitHub 倉庫](https://github.com/Gtokentool/docs/blob/master/SUMMARY.md)
* **影片教程**：[訂閱 YouTube 頻道](https://www.youtube.com/@GTokenTool)

> **風險提示與免責宣告**
>
> GTokenTool 保留隨時全權酌情因任何理由修改、變更或取消此公告的權利，無需事先通知。
>
> 以上資訊內容僅供參考，GTokenTool 對本平臺上的任何虛擬資產、產品或促銷活動不做任何推薦或保證。虛擬資產的價格波動很大，投資交易虛擬資產將面臨巨大風險。**請謹慎投資。**
