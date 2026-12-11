---
description: Sui で NFT を作成：Move モジュールで非代替性トークンを発行する例。
---

# Sui で非代替性トークンを作成

Sui ではすべてがオブジェクトで、オブジェクトは一意で代替不可能かつ所有権を持ちます。そのため技術的には、基本型を公開するだけで特定の NFT を作成できます。この記事では Devnet でそのまま実行できる Move サンプルモジュールを示し、NFT のミント、移転、説明の更新、バーンを演示します。

## 動画チュートリアル

{% embed url="https://www.youtube.com/watch?v=DC1uqo8N6UU" %}

## 準備

1. Sui CLI と Move 開発環境をインストール。
2. テスト用に Devnet へ切り替え、メインネットでの誤操作を避けます。
3. テスト用ウォレットアドレスを用意し、Gas を支払うテスト SUI を取得します。

## 操作手順

### 1. NFT モジュールを書く

新しい Move モジュールを作成します。サンプルコード：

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

### 2. モジュールを公開して NFT をミント

Sui CLI でモジュールを公開し、`mint_to_sender` を呼び出して名称、説明、画像 URL を渡せばミントできます。ミントされた NFT は呼び出し元アドレスへ移転されます。

## 結果と注意点

* モジュール公開後はミント関数を呼び出せ、NFT はオブジェクトとして存在し、移転、説明の更新、バーンが可能です。
* サンプルの `url` は演示用です。実際のプロジェクトでは信頼できる画像ストレージのアドレスを使ってください。
* まず Devnet でテストし、ロジックに問題がないことを確認してからメインネットへデプロイすることをおすすめします。
* このサンプルは開発者向けで、基本的な Move とコマンドライン操作の知識が必要です。

## よくある質問

### Q: サンプルはそのままメインネットで使えますか？

**A:** 使えますが、まず Devnet で検証し、ご自身のモジュール名、イベント、権限設計に置き換えることをおすすめします。

### Q: NFT の画像はどこに保存しますか？

**A:** サンプルは URL のみを保存します。画像は公開アクセス可能なストレージ（IPFS や画像ホスティングなど）に置き、チェーンにはリンクだけを記録します。

### Q: NFT を変更不可にするには？

**A:** `update_description` などの変更関数を公開しない、またはモジュールから該当入口を削除すれば、メタデータを不変に保てます。

## GTokenTool へのリンク

* **Telegram**：[公式グループに参加](https://t.me/gtokentool)
* **X（Twitter）**：[最新情報をフォロー](https://x.com/gtokentool)
* **公式ドキュメント**：[GitBook ドキュメント](https://docs.gtokentool.com/)
* **ソースコード**：[GitHub リポジトリ](https://github.com/GTokenTool/GTokenTool-Docs)
* **動画チュートリアル**：[YouTube チャンネル](https://www.youtube.com/@GTokenTool)

> リスクと免責事項
>
> GTokenTool は、理由の如何を問わず、本告知を随時変更・取消する権利を留保します。事前の通知は行いません。
>
> 本情報は参考目的であり、GTokenTool は本プラットフォーム上のいかなる仮想資産、製品、キャンペーンについても推奨・保証を行いません。仮想資産は価格変動が大きく、取引には大きなリスクが伴います。**慎重に判断してください。**
