---
description: 'Sui NFT 생성: Move 모듈로 대체 불가능 토큰 예시 발행.'
---

# Sui에서 대체 불가능 토큰 만들기

Sui에서는 모든 것이 객체이며 객체는 유일하고 대체 불가하며 소유권이 있습니다. 따라서 기술적으로 기본 타입을 배포하는 것만으로 특정 NFT를 만들 수 있습니다. 이 글은 Devnet에서 바로 실행할 수 있는 Move 예시 모듈로 NFT의 민팅, 이전, 설명 업데이트, 소각을 보여 줍니다.

## 영상 튜토리얼

{% embed url="https://www.youtube.com/watch?v=DC1uqo8N6UU" %}

## 준비 사항

1. Sui CLI와 Move 개발 환경 설치.
2. 메인넷 오조작을 피하려고 Devnet으로 전환해 테스트.
3. 테스트용 지갑 주소와 Gas를 낼 테스트 SUI.

## 진행 단계

### 1. NFT 모듈 작성

새 Move 모듈을 만들고 예시 코드를 사용합니다.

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

### 2. 모듈 배포 및 NFT 민팅

Sui CLI로 모듈을 배포한 뒤 `mint_to_sender`를 호출하며 이름, 설명, 이미지 URL을 전달하면 민팅됩니다. 민팅된 NFT는 호출자 주소로 이전됩니다.

## 결과와 주의사항

* 모듈 배포 후 민팅 함수를 호출할 수 있으며 NFT는 객체로 존재해 이전, 설명 업데이트, 소각이 가능합니다.
* 예시의 `url`은 시연용이며 실제 프로젝트는 신뢰할 수 있는 이미지 저장 주소를 사용하세요.
* 먼저 Devnet에서 테스트해 로직이 맞는지 확인한 뒤 메인넷에 배포하세요.
* 이 예시는 개발자용이며 기본적인 Move와 명령줄 조작 능력이 필요합니다.

## 자주 묻는 질문

### Q: 예시를 메인넷에서 바로 쓸 수 있나요?

**A:** 가능하지만 먼저 Devnet에서 검증하고 모듈 이름, 이벤트, 권한 설계를 직접 바꾸는 것을 권장합니다.

### Q: NFT 이미지는 어디에 저장되나요?

**A:** 예시는 URL만 저장하며 이미지는 공개 접근 가능한 저장소(IPFS, 이미지 호스팅 등)에 두고 온체인에는 링크만 기록합니다.

### Q: NFT를 수정 불가로 만들려면 어떻게 하나요?

**A:** `update_description` 같은 수정 함수를 노출하지 않거나 모듈에서 해당 입구를 제거하면 메타데이터가 불변이 됩니다.

## GTokenTool 연결

* **Telegram 커뮤니티**: [공식 그룹 참여하기](https://t.me/gtokentool)
* **Twitter (X)**: [최신 소식 팔로우하기](https://x.com/gtokentool)
* **공식 문서**: [GitBook 문서 보기](https://docs.gtokentool.com/)
* **오픈소스 코드**: [GitHub 저장소 방문하기](https://github.com/Gtokentool/docs/blob/master/SUMMARY.md)
* **영상 튜토리얼**: [YouTube 채널 구독하기](https://www.youtube.com/@GTokenTool)

> **리스크 안내 및 면책 조항**
>
> GTokenTool은 사전 통지 없이 언제든지 전적인 재량으로 본 공지를 수정, 변경 또는 취소할 권리를 보유합니다.
>
> 위 정보는 참고용이며, GTokenTool은 본 플랫폼의 어떠한 가상 자산, 제품 또는 프로모션에 대해서도 추천이나 보증을 하지 않습니다. 가상 자산의 가격 변동성은 매우 크며, 가상 자산 투자·거래에는 큰 리스크가 따릅니다. **신중하게 투자하세요.**
