---
description: "Creare un NFT su Sui: un esempio di modulo Move per emettere un token non fungibile."
---

# Creare un NFT su Sui

Su Sui tutto è un oggetto, e un oggetto è unico, non sostituibile e ha un proprietario: tecnicamente basta pubblicare un tipo di base per creare un NFT. Questa pagina propone un modulo Move eseguibile su Devnet che mostra conio, trasferimento, aggiornamento della descrizione e burn dell'NFT.

## Video tutorial

{% embed url="https://www.youtube.com/watch?v=DC1uqo8N6UU" %}

## Preparativi

1. Installa Sui CLI e l'ambiente di sviluppo Move.
2. Passa a Devnet per i test, così eviti errori sulla Mainnet.
3. Prepara un indirizzo di portafoglio per i test e prendi SUI di test per il gas.

## Procedura

### 1. Scrivi il modulo NFT

Crea un nuovo modulo Move con questo codice di esempio:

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

### 2. Pubblica il modulo e conia l'NFT

Pubblica il modulo con Sui CLI e chiama `mint_to_sender` passando nome, descrizione e URL dell'immagine: l'NFT coniato viene trasferito all'indirizzo di chi chiama.

## Risultato e cose da sapere

* Pubblicato il modulo puoi chiamare la funzione di conio: l'NFT esiste come oggetto e si può trasferire, aggiornare nella descrizione o bruciare.
* L'`url` dell'esempio è solo dimostrativo: in un progetto reale usa uno storage immagini affidabile.
* Meglio provare prima su Devnet e passare alla Mainnet solo quando la logica è a posto.
* L'esempio è rivolto agli sviluppatori e richiede una base di Move e dell'uso della riga di comando.

## Domande frequenti

### D: L'esempio si può usare direttamente sulla Mainnet?

**R:** Sì, ma prima verificalo su Devnet e sostituisci nome del modulo, eventi e permessi con i tuoi.

### D: Dove sta l'immagine dell'NFT?

**R:** L'esempio salva solo l'URL: l'immagine va messa su uno storage accessibile pubblicamente (IPFS o un servizio di hosting) e on-chain resta solo il link.

### D: Come rendo l'NFT immutabile?

**R:** Non esponendo funzioni di modifica come `update_description`, oppure togliendole dal modulo: così i metadati restano immutabili.

## Connettiti a GTokenTool <a href="#lian-jie-gtokentool" id="lian-jie-gtokentool"></a>

* **Community Telegram**: [Entra nel gruppo ufficiale](https://t.me/gtokentool)
* **Twitter (X)**: [Segui le novità](https://x.com/gtokentool)
* **Documentazione ufficiale**: [Consulta la documentazione GitBook](https://docs.gtokentool.com/)
* **Codice open source**: [Visita il repository GitHub](https://github.com/Gtokentool/docs/blob/master/SUMMARY.md)
* **Video tutorial**: [Iscriviti al canale YouTube](https://www.youtube.com/@GTokenTool)

> **Avviso sui rischi ed esclusione di responsabilità**
>
> GTokenTool si riserva il diritto di modificare, cambiare o annullare questo avviso in qualsiasi momento, a sua esclusiva discrezione e per qualsiasi motivo, senza preavviso.
>
> Le informazioni sopra riportate sono solo di riferimento; GTokenTool non fornisce alcuna raccomandazione o garanzia su asset virtuali, prodotti o promozioni su questa piattaforma. Il prezzo degli asset virtuali è molto volatile e investire o negoziare asset virtuali comporta rischi elevati. **Investi con prudenza.**
