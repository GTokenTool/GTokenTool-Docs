---
description: "Criar um NFT na Sui: emitir um token não fungível de exemplo com um módulo Move."
---

# Como criar um token não fungível na Sui

Na Sui tudo é um objeto, e objetos são únicos, insubstituíveis e têm dono. Tecnicamente, publicar um tipo básico já basta para criar um NFT. Este artigo traz um módulo Move de exemplo que roda direto na Devnet e mostra a mintagem, a transferência, a atualização da descrição e a queima do NFT.

## Tutorial em vídeo

{% embed url="https://www.youtube.com/watch?v=DC1uqo8N6UU" %}

## Antes de começar

1. Instale a Sui CLI e o ambiente de desenvolvimento Move.
2. Trabalhe na Devnet para testar e evitar acidentes na mainnet.
3. Tenha um endereço de teste e pegue SUI de teste para pagar o Gas.

## Passo a passo

### 1. Escreva o módulo do NFT

Crie um módulo Move com o código abaixo:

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

### 2. Publique o módulo e minta o NFT

Publique o módulo com a Sui CLI e chame `mint_to_sender` passando nome, descrição e URL da imagem. O NFT mintado vai para o endereço de quem chamou.

## Resultado e cuidados

* Com o módulo publicado, basta chamar a função de mintagem: o NFT existe como objeto e pode ser transferido, ter a descrição atualizada ou ser queimado.
* O `url` do exemplo é só demonstração; em um projeto real, use um endereço de armazenamento de imagem confiável.
* Teste primeiro na Devnet e só faça o deploy na mainnet depois de confirmar a lógica.
* O exemplo é para desenvolvedores e exige noções básicas de Move e de linha de comando.

## Dúvidas frequentes

### P: Dá para usar o exemplo direto na mainnet?

**R:** Dá, mas valide antes na Devnet e troque nome do módulo, eventos e desenho de permissões pelos seus.

### P: Onde fica a imagem do NFT?

**R:** O exemplo guarda apenas a URL; a imagem precisa estar em um armazenamento público (como IPFS ou um serviço de imagens), e a blockchain registra só o link.

### P: Como deixar o NFT imutável?

**R:** Não exponha funções de alteração como `update_description` ou remova essas entradas do módulo, e os metadados ficam imutáveis.

## Conecte-se ao GTokenTool <a href="#lian-jie-gtokentool" id="lian-jie-gtokentool"></a>

* **Comunidade no Telegram**: [Entre no grupo oficial](https://t.me/gtokentool)
* **Twitter (X)**: [Acompanhe as novidades](https://x.com/gtokentool)
* **Documentação oficial**: [Ver documentação no GitBook](https://docs.gtokentool.com/)
* **Código aberto**: [Visite o repositório no GitHub](https://github.com/Gtokentool/docs/blob/master/SUMMARY.md)
* **Vídeos**: [Inscreva-se no canal do YouTube](https://www.youtube.com/@GTokenTool)

> **Aviso de risco e isenção de responsabilidade**
>
> O GTokenTool reserva-se o direito de modificar, alterar ou cancelar este aviso a qualquer momento, a seu exclusivo critério e por qualquer motivo, sem aviso prévio.
>
> As informações acima são apenas para referência; o GTokenTool não faz qualquer recomendação ou garantia sobre ativos virtuais, produtos ou promoções nesta plataforma. O preço dos ativos virtuais oscila muito e investir ou negociar ativos virtuais envolve riscos elevados. **Invista com cautela.**
