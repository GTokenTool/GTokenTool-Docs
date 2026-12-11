---
description: "Een NFT maken op Sui: een niet-fungibel token uitgeven met een Move-module."
---

# Een NFT maken op Sui

Op Sui is alles een object, en objecten zijn uniek, niet vervangbaar en hebben een eigenaar. Technisch gezien is het publiceren van een basistype dus genoeg om een specifieke NFT te maken. Deze pagina geeft een Move-voorbeeldmodule die je direct op Devnet kunt draaien en laat zien hoe je een NFT mint, overdraagt, de beschrijving bijwerkt en hem burnt.

## Videotutorial

{% embed url="https://www.youtube.com/watch?v=DC1uqo8N6UU" %}

## Vereisten

1. Installeer de Sui CLI en een Move-ontwikkelomgeving.
2. Schakel over naar Devnet om te testen, zodat je op mainnet geen fouten maakt.
3. Zorg voor een testwalletadres en haal test-SUI op om de gas te betalen.

## Stappen

### 1. Schrijf de NFT-module

Maak een nieuwe Move-module; dit is de voorbeeldcode:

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

### 2. Publiceer de module en mint de NFT

Publiceer de module met de Sui CLI en roep daarna `mint_to_sender` aan met een naam, beschrijving en afbeeldings-URL om te minten. De NFT wordt naar het adres van de aanroeper overgedragen.

## Resultaat en belangrijke opmerkingen

* Zodra de module is gepubliceerd, kun je de mintfunctie aanroepen. De NFT bestaat als object en kan worden overgedragen, van een nieuwe beschrijving worden voorzien of worden geburnt.
* De `url` in het voorbeeld is alleen bedoeld als demonstratie; gebruik in een echt project een betrouwbare opslagplek voor afbeeldingen.
* Test bij voorkeur eerst op Devnet en deploy daarna op mainnet, als de logica klopt.
* Dit voorbeeld is bedoeld voor ontwikkelaars en vereist basiskennis van Move en de opdrachtregel.

## Veelgestelde vragen (FAQ)

### Q: Kan het voorbeeld direct op mainnet?

**A:** Ja, maar test het eerst op Devnet en vervang de modulenaam, de events en het rechtensysteem door je eigen ontwerp.

### Q: Waar wordt de afbeelding van de NFT opgeslagen?

**A:** Het voorbeeld bewaart alleen de URL. De afbeelding zelf zet je in openbaar toegankelijke opslag (zoals IPFS of een imagehost); on-chain staat alleen de link.

### Q: Hoe maak ik de NFT onveranderlijk?

**A:** Maak functies zoals `update_description` niet openbaar, of verwijder ze uit de module; dan blijft de metadata onveranderlijk.

## Verbind met GTokenTool

* **Telegram-community**: [Word lid van de officiële groep](https://t.me/gtokentool)
* **Twitter (X)**: [Volg het laatste nieuws](https://x.com/gtokentool)
* **Officiële documentatie**: [Lees de GitBook-docs](https://docs.gtokentool.com/)
* **Open source**: [Bekijk de GitHub-repository](https://github.com/Gtokentool/docs/blob/master/SUMMARY.md)
* **Videohandleidingen**: [Abonneer je op het YouTube-kanaal](https://www.youtube.com/@GTokenTool)

> **Risicowaarschuwing en disclaimer**
>
> GTokenTool behoudt zich het recht voor deze kennisgeving op elk moment, naar eigen goeddunken en om welke reden dan ook te wijzigen, te veranderen of in te trekken, zonder voorafgaande kennisgeving.
>
> Bovenstaande informatie dient uitsluitend ter referentie. GTokenTool doet geen aanbevelingen en geeft geen garanties met betrekking tot virtuele assets, producten of promoties op dit platform. De prijzen van virtuele assets zijn zeer volatiel; beleggen en handelen in virtuele assets brengt grote risico's met zich mee. **Investeer voorzichtig.**
