---
description: Sui 创建 NFT：用 Move 模块发行一个非同质化代币示例。
icon: file-lines
---

# Sui创建一个非同质化代币

在 Sui 上，一切都是对象，而对象是独一无二、不可替代并具有所有权的，因此从技术上讲，发布一个基础类型就足以创建一个特定的 NFT。本文给出一个可直接在 Devnet 上运行的 Move 示例模块，演示 NFT 的铸造、转移、更新描述与销毁。

## 视频教程

{% embed url="https://www.youtube.com/watch?v=DC1uqo8N6UU" %}

## 准备事项

1. 安装 Sui CLI 与 Move 开发环境。
2. 切换到 Devnet 进行测试，避免在主网误操作。
3. 准备一个用于测试的钱包地址，并领取测试 SUI 支付 Gas。

## 操作步骤

### 1. 编写 NFT 模块

新建 Move 模块，示例代码如下：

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

### 2. 发布模块并铸造 NFT

使用 Sui CLI 发布模块，然后调用 `mint_to_sender`，传入名称、描述与图片 URL 即可铸造；铸造出的 NFT 会转移到调用者地址。

## 结果与注意事项

* 模块发布后即可调用铸造函数，NFT 以对象形式存在，可转移、更新描述或销毁。
* 示例中的 `url` 仅做演示，实际项目请使用可靠的图片存储地址。
* 建议先在 Devnet 测试，确认逻辑无误后再部署主网。
* 本示例面向开发者，需要基本的 Move 与命令行操作能力。

## 常见问题

### Q: 示例能直接在主网用吗？

**A:** 可以，但建议先在 Devnet 验证，并替换为你自己的模块名、事件与权限设计。

### Q: NFT 的图片存在哪里？

**A:** 示例只保存 URL；图片需存放在可公开访问的存储（如 IPFS 或图床），链上只记录链接。

### Q: 如何让 NFT 不可修改？

**A:** 不暴露 `update_description` 等修改函数，或在模块中移除对应入口，即可让元数据保持不可变。

## 连接 GTokenTool

* **Telegram 社群**：[加入官方群组](https://t.me/gtokentool)
* **Twitter (X)**：[关注最新动态](https://x.com/gtokentool)
* **官方文档**：[查看 GitBook 文档](https://docs.gtokentool.com/)
* **开源代码**：[访问 GitHub 仓库](https://github.com/Gtokentool/docs/blob/master/SUMMARY.md)
* **视频教程**：[订阅 YouTube 频道](https://www.youtube.com/@GTokenTool)

> **风险提示与免责声明**
>
> GTokenTool 保留随时全权酌情因任何理由修改、变更或取消此公告的权利，无需事先通知。
>
> 以上信息内容仅供参考，GTokenTool 对本平台上的任何虚拟资产、产品或促销活动不做任何推荐或保证。虚拟资产的价格波动很大，投资交易虚拟资产将面临巨大风险。**请谨慎投资。**
