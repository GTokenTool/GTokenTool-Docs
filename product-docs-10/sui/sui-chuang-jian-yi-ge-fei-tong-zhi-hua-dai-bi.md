---
description: "Sui’de NFT oluşturma: Move modülüyle değiştirilemez bir token örneği yayınlayın."
---

# Sui’de değiştirilemez bir token (NFT) oluşturma

Sui’de her şey bir nesnedir ve nesneler benzersizdir, yerine başkası konamaz ve sahiplik taşır; bu nedenle teknik olarak temel bir tür yayınlamak belirli bir NFT oluşturmaya yeter. Bu rehberde Devnet üzerinde doğrudan çalıştırılabilen bir Move örnek modülü verilir ve NFT basma, transfer etme, açıklamayı güncelleme ile yakma işlemleri gösterilir.

## Video rehber

{% embed url="https://www.youtube.com/watch?v=DC1uqo8N6UU" %}

## Önkoşullar

1. Sui CLI ve Move geliştirme ortamını kurun.
2. Ana ağda yanlış işlem yapmamak için testleri Devnet üzerinde yapın.
3. Test için bir cüzdan adresi hazırlayın ve gas ödemek üzere test SUI alın.

## Adımlar

### 1. NFT modülünü yazın

Yeni bir Move modülü oluşturun; örnek kod aşağıdadır:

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

    /// Get the NFT’s `name`
    public fun name(nft: &DevNetNFT): &string::String {
        &nft.name
    }

    /// Get the NFT’s `description`
    public fun description(nft: &DevNetNFT): &string::String {
        &nft.description
    }

    /// Get the NFT’s `url`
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

### 2. Modülü yayınlayın ve NFT basın

Sui CLI ile modülü yayınlayın, ardından `mint_to_sender` fonksiyonunu çağırıp ad, açıklama ve görsel URL’sini geçirerek NFT basın; basılan NFT çağıranın adresine aktarılır.

## Sonuç ve önemli notlar

* Modül yayınlandıktan sonra basım fonksiyonu çağrılabilir; NFT bir nesne olarak var olur ve transfer edilebilir, açıklaması güncellenebilir veya yakılabilir.
* Örnekteki `url` yalnızca gösterim amaçlıdır; gerçek projelerde güvenilir bir görsel depolama adresi kullanın.
* Önce Devnet üzerinde test edip mantığın doğru olduğunu doğruladıktan sonra ana ağa dağıtmanız önerilir.
* Bu örnek geliştiricilere yöneliktir ve temel Move ile komut satırı bilgisi gerektirir.

## Sıkça sorulan sorular

### S: Örnek doğrudan ana ağda kullanılabilir mi?

**C:** Kullanılabilir, ancak önce Devnet üzerinde doğrulamanız ve modül adını, olayları ve yetki tasarımını kendi yapınıza göre değiştirmeniz önerilir.

### S: NFT’nin görseli nerede saklanıyor?

**C:** Örnek yalnızca URL’yi saklar; görselin herkesin erişebildiği bir depoda (IPFS veya görsel barındırma hizmeti gibi) tutulması gerekir, zincirde sadece bağlantı kaydedilir.

### S: NFT’yi nasıl değiştirilemez yapabilirim?

**C:** `update_description` gibi değiştirme fonksiyonlarını dışa açmazsanız veya modülden ilgili girişleri kaldırırsanız meta veri değiştirilemez kalır.

## GTokenTool ile bağlantı

* **Telegram topluluğu**: [Resmi gruba katıl](https://t.me/gtokentool)
* **Twitter (X)**: [Güncellemeleri takip et](https://x.com/gtokentool)
* **Resmi dokümantasyon**: [GitBook dokümanlarını görüntüle](https://docs.gtokentool.com/)
* **Açık kaynak kod**: [GitHub deposuna git](https://github.com/Gtokentool/docs/blob/master/SUMMARY.md)
* **Video rehberler**: [YouTube kanalına abone ol](https://www.youtube.com/@GTokenTool)

> **Risk uyarısı ve feragatname**
>
> GTokenTool bu duyuruyu herhangi bir zamanda, herhangi bir nedenle, tamamen kendi takdirine bağlı olarak ve önceden bildirimde bulunmaksızın değiştirme, güncelleme veya iptal etme hakkını saklı tutar.
>
> Yukarıdaki bilgiler yalnızca referans amaçlıdır. GTokenTool bu platformdaki hiçbir sanal varlık, ürün veya promosyon için tavsiye ya da garanti vermez. Sanal varlık fiyatları yüksek dalgalanma gösterir; sanal varlık alım satımı ciddi risk taşır. **Lütfen dikkatli yatırım yapın.**
