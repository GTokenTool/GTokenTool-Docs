---
description: "Tạo NFT trên Sui: phát hành một token không thể thay thế mẫu bằng module Move."
---

# Tạo một token không thể thay thế trên Sui

Trên Sui mọi thứ đều là object, mà object thì duy nhất, không thể thay thế và có quyền sở hữu, nên về mặt kỹ thuật, chỉ cần công bố một kiểu cơ bản là đã tạo được một NFT cụ thể. Bài này đưa ra một module Move mẫu chạy được ngay trên Devnet, minh họa việc mint, chuyển, cập nhật mô tả và đốt NFT.

## Video hướng dẫn

{% embed url="https://www.youtube.com/watch?v=DC1uqo8N6UU" %}

## Chuẩn bị

1. Cài Sui CLI và môi trường phát triển Move.
2. Chuyển sang Devnet để thử, tránh thao tác nhầm trên mainnet.
3. Chuẩn bị một địa chỉ ví để thử và nhận SUI test trả Gas.

## Các bước thao tác

### 1. Viết module NFT

Tạo module Move mới, mã mẫu như sau:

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

### 2. Công bố module và mint NFT

Dùng Sui CLI công bố module, sau đó gọi `mint_to_sender` với tên, mô tả và URL ảnh là mint được; NFT mint ra sẽ được chuyển về địa chỉ người gọi.

## Kết quả và lưu ý

* Công bố module xong là gọi được hàm mint, NFT tồn tại dưới dạng object, có thể chuyển, cập nhật mô tả hoặc đốt.
* `url` trong ví dụ chỉ để minh họa, dự án thật nên dùng địa chỉ lưu ảnh đáng tin cậy.
* Nên thử trên Devnet trước, chắc chắn logic đúng rồi mới triển khai mainnet.
* Ví dụ này dành cho nhà phát triển, cần biết cơ bản về Move và thao tác dòng lệnh.

## Câu hỏi thường gặp

### Q: Ví dụ dùng thẳng trên mainnet được không?

**A:** Được, nhưng nên kiểm chứng trên Devnet trước, và thay bằng tên module, sự kiện và thiết kế quyền của riêng bạn.

### Q: Ảnh của NFT lưu ở đâu?

**A:** Ví dụ chỉ lưu URL; ảnh cần để ở nơi lưu trữ truy cập công khai (như IPFS hoặc dịch vụ lưu ảnh), on-chain chỉ ghi liên kết.

### Q: Làm sao để NFT không sửa được?

**A:** Không công khai các hàm sửa như `update_description`, hoặc bỏ lối vào đó trong module, là metadata sẽ giữ nguyên không đổi.

## Kết nối GTokenTool <a href="#lian-jie-gtokentool" id="lian-jie-gtokentool"></a>

* **Cộng đồng Telegram**: [Tham gia nhóm chính thức](https://t.me/gtokentool)
* **Twitter (X)**: [Theo dõi tin mới nhất](https://x.com/gtokentool)
* **Tài liệu chính thức**: [Xem tài liệu GitBook](https://docs.gtokentool.com/)
* **Mã nguồn mở**: [Truy cập kho GitHub](https://github.com/Gtokentool/docs/blob/master/SUMMARY.md)
* **Video hướng dẫn**: [Đăng ký kênh YouTube](https://www.youtube.com/@GTokenTool)

> **Cảnh báo rủi ro và miễn trừ trách nhiệm**
>
> GTokenTool bảo lưu quyền sửa đổi, thay đổi hoặc hủy bỏ thông báo này bất cứ lúc nào theo toàn quyền quyết định của mình vì bất kỳ lý do gì, không cần thông báo trước.
>
> Thông tin trên chỉ mang tính tham khảo; GTokenTool không đưa ra bất kỳ khuyến nghị hay bảo đảm nào về bất kỳ tài sản ảo, sản phẩm hoặc hoạt động khuyến mại nào trên nền tảng. Giá tài sản ảo biến động rất mạnh, đầu tư và giao dịch tài sản ảo có rủi ro rất lớn. **Hãy đầu tư thận trọng.**
