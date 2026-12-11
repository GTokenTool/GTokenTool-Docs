---
description: "Implante uma coleção ERC-721: defina nome, símbolo, descrição, quantidade e capa, e continue cunhando depois de criada."
---

# Criar NFT

Criar NFT é implantar uma coleção ERC-721 on-chain. Depois de criada, a coleção continua aceitando cunhagens para qualquer endereço, e nome, símbolo, descrição e capa podem ser alterados no console.

Esta página só cria a coleção, sem venda paga e sem recompensa por indicação. Se você quer vender com preço, veja [Venda de NFT](nft-sale.md).

## Antes de começar

1. Uma carteira EVM ([instalar a MetaMask](https://docs.gtokentool.com/fu-zhu-xin-xi/metamask-installation)), com moeda nativa para a taxa de implantação e o Gas.
2. O nome, o símbolo e a descrição do NFT.
3. Uma imagem de capa. Você pode enviar o arquivo ou informar direto um link `ipfs://` ou `https://`.
4. O limite de emissão: a página aceita no máximo 7.000.

## Passo a passo

### 1. Conecte a carteira e escolha a rede

Abra [https://www.gtokentool.com/nft?chainId=56](https://www.gtokentool.com/nft?chainId=56) e conecte a carteira. A rede atual precisa ter a fábrica de coleções NFT implantada; a página avisa na hora se houver suporte.

<figure><img src="../.gitbook/assets/en-ft-nft-collection-form.png" alt=""><figcaption><p>Preencha os dados da coleção NFT</p></figcaption></figure>

### 2. Preencha os dados da coleção

<figure><img src="../.gitbook/assets/en-ft-nft-fields.png" alt=""><figcaption><p>Informe nome, símbolo, quantidade, endereço de propriedade e capa</p></figcaption></figure>

* **Nome do NFT**: o nome da coleção, por exemplo `G Token Pass`.
* **Símbolo do NFT**: o símbolo da coleção, por exemplo `GTP`.
* **Descrição do NFT**: fica gravada no contrato; pode ficar em branco.
* **Quantidade de NFTs**: a emissão máxima da coleção, até 7.000.
* **Endereço de propriedade**: por padrão, a carteira atual; também aceita outro endereço.
* **Logo Url**: envie a imagem de capa ou cole o link direto.

A página calcula antes o endereço do contrato depois da implantação, para você conferir.

### 3. Crie

Confira a taxa de implantação e clique em `criar NFT`, pagando a taxa e o Gas na carteira. Criado o NFT, a página mostra o endereço do contrato.

<figure><img src="../.gitbook/assets/en-ft-nft-submit.png" alt=""><figcaption><p>Confira a taxa de implantação e clique em “criar NFT”</p></figcaption></figure>

## Resultado e cuidados

* Em [Meus NFTs](https://www.gtokentool.com/nft/mine?chainId=56) você vê todas as coleções que criou; clique em “console” para gerenciar.
* No console dá para alterar nome e capa, e continuar cunhando para qualquer endereço.
* Se quiser preço, limite de compra e recompensa por indicação, use [Venda de NFT](nft-sale.md) para implantar um contrato de venda separado.

## Perguntas frequentes

### P: Qual é a diferença entre criar NFT e venda de NFT?

**R:** Criar NFT apenas implanta uma coleção, que depois você cunha quando quiser; a venda de NFT implanta um contrato de venda com preço, moeda de pagamento, limite de compra e recompensa por indicação, feito para venda pública.

### P: Quantos NFTs cabem em uma coleção?

**R:** A página limita a 7.000.

### P: Quais formatos de imagem são aceitos?

**R:** JPG, PNG, GIF, SVG e outros formatos comuns; você também pode informar direto um link `ipfs://` ou `https://`.

### P: Dá para alterar nome e capa depois de criada?

**R:** Dá. Depois de criar a coleção, nome, símbolo, descrição e capa podem ser alterados no console.

### P: Em qual rede fica o NFT criado?

**R:** Na rede que você escolheu. Trocando de rede, o contrato é criado em outra rede.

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
