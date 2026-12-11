---
description: "Créer un NFT sur Sui : exemple de module Move pour émettre un token non fongible."
---

# Créer un NFT sur Sui

Sur Sui, tout est objet, et un objet est unique, non fongible et doté d’un propriétaire : techniquement, publier un type de base suffit donc à créer un NFT donné. Cet article fournit un module Move d’exemple exécutable tel quel sur le Devnet, qui illustre le mint d’un NFT, son transfert, la mise à jour de sa description et sa destruction.

## Tutoriel vidéo

{% embed url="https://www.youtube.com/watch?v=DC1uqo8N6UU" %}

## Prérequis

1. Installez le Sui CLI et un environnement de développement Move.
2. Basculez sur le Devnet pour vos tests, afin d’éviter toute erreur sur le mainnet.
3. Préparez une adresse de portefeuille pour les tests et récupérez du SUI de test pour payer le gas.

## Étapes

### 1. Écrivez le module NFT

Créez un module Move ; voici le code d’exemple :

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

### 2. Publiez le module et mintez le NFT

Publiez le module avec le Sui CLI, puis appelez `mint_to_sender` en passant le nom, la description et l’URL de l’image pour minter ; le NFT créé est transféré à l’adresse de l’appelant.

## Résultat et points importants

* Une fois le module publié, la fonction de mint est appelable ; le NFT existe sous forme d’objet, transférable, dont la description peut être mise à jour ou qui peut être détruit.
* L’`url` de l’exemple est purement démonstrative : pour un vrai projet, utilisez une adresse de stockage d’images fiable.
* Testez d’abord sur le Devnet, puis déployez sur le mainnet une fois la logique validée.
* Cet exemple s’adresse aux développeurs et suppose une maîtrise de base de Move et de la ligne de commande.

## Questions fréquentes

### Q : L’exemple est-il directement utilisable sur le mainnet ?

**R :** Oui, mais validez-le d’abord sur le Devnet et remplacez le nom de module, les événements et le modèle de permissions par les vôtres.

### Q : Où sont stockées les images du NFT ?

**R :** L’exemple ne conserve qu’une URL ; l’image doit être hébergée sur un stockage accessible publiquement (IPFS ou service d’hébergement d’images par exemple), la chaîne n’enregistrant que le lien.

### Q : Comment rendre un NFT non modifiable ?

**R :** N’exposez pas de fonction de modification comme `update_description`, ou retirez cette entrée du module : les métadonnées restent alors immuables.

## Rejoindre GTokenTool

* **Communauté Telegram** : [Rejoindre le groupe officiel](https://t.me/gtokentool)
* **Twitter (X)** : [Suivre les dernières annonces](https://x.com/gtokentool)
* **Documentation officielle** : [Consulter la documentation GitBook](https://docs.gtokentool.com/)
* **Code source** : [Accéder au dépôt GitHub](https://github.com/Gtokentool/docs/blob/master/SUMMARY.md)
* **Tutoriels vidéo** : [S’abonner à la chaîne YouTube](https://www.youtube.com/@GTokenTool)

> **Avertissement sur les risques et clause de non-responsabilité**
>
> GTokenTool se réserve le droit de modifier, de changer ou d’annuler cette annonce à tout moment, à sa seule discrétion et pour quelque raison que ce soit, sans préavis.
>
> Les informations ci-dessus sont fournies à titre purement indicatif. GTokenTool ne recommande ni ne garantit aucun actif virtuel, produit ou opération promotionnelle présenté sur sa plateforme. Le prix des actifs virtuels est extrêmement volatil ; investir et négocier des actifs virtuels comporte des risques majeurs. **Investissez avec prudence.**
