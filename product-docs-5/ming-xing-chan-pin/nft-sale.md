---
description: Implante um contrato de venda de NFT com cunhagem paga e até 8 níveis de recompensa por indicação, definindo preço, moeda de pagamento e limite por endereço.
---

# Venda de NFT

A venda de NFT implanta on-chain um contrato com cunhagem paga: o usuário cunha NFT pelo preço e pela moeda de pagamento que você definiu, e os indicantes recebem a comissão por nível. Preço, moeda de pagamento, quantidade máxima e limite por endereço são definidos na criação e podem ser ajustados no console depois.

Se o que você quer é só uma coleção para cunhar quando quiser, sem preço nem comissão, use [Criar NFT](nft-minting.md).

## Antes de começar

1. Uma carteira EVM ([instalar a MetaMask](https://docs.gtokentool.com/fu-zhu-xin-xi/metamask-installation)), com moeda nativa para a taxa de implantação e o Gas.
2. O nome, o símbolo e a descrição da venda.
3. Uma imagem do NFT, enviada por upload ou por link `ipfs://` / `https://`.
4. O preço de cunhagem, a moeda de pagamento, a quantidade máxima e o limite por endereço já decididos.
5. Se for ativar recompensa por indicação, planeje antes os percentuais dos até 8 níveis.

## Passo a passo

### 1. Conecte a carteira e escolha a rede

Abra [https://www.gtokentool.com/nft/sale?chainId=56](https://www.gtokentool.com/nft/sale?chainId=56) e conecte a carteira. A página verifica se a rede atual tem a fábrica de vendas de NFT implantada.

<figure><img src="../.gitbook/assets/en-ft-sale-form.png" alt=""><figcaption><p>Preencha os parâmetros da venda de NFT</p></figcaption></figure>

### 2. Preencha as informações básicas

<figure><img src="../.gitbook/assets/en-ft-sale-basics.png" alt=""><figcaption><p>Informe o nome da venda, o contrato do NFT e a moeda de pagamento</p></figcaption></figure>

* **Nome da venda**: por exemplo `G Token Pass`.
* **Símbolo da venda**: por exemplo `GTP`.
* **Descrição da venda**: aparece na página de cunhagem.

### 3. Preencha os materiais de exibição

<figure><img src="../.gitbook/assets/en-ft-sale-artwork.png" alt=""><figcaption><p>Envie a capa e os materiais de exibição</p></figcaption></figure>

* **Imagem do NFT**: a imagem mostrada na página de cunhagem, por upload ou link.
* **Link do grupo**: o link do grupo no Telegram, por exemplo `https://t.me/gtoken`, exibido para quem participa.

### 4. Defina as regras da venda

<figure><img src="../.gitbook/assets/en-ft-sale-rules.png" alt=""><figcaption><p>Defina preço, limites de compra e datas</p></figcaption></figure>

* **Preço de cunhagem**: quanto o usuário paga por NFT.
* **Moeda de pagamento**: as moedas usuais da rede ou o endereço de um ERC-20 informado manualmente.
* **Quantidade máxima**: quantos NFTs essa rodada vende no máximo.
* **Endereço de recebimento**: o valor pago pelos usuários entra aqui em tempo real; por padrão, a carteira atual.
* **Limite por endereço**: quantos NFTs cada endereço pode cunhar; em branco significa sem limite.

### 5. Configure a comissão de indicação (opcional)

São até 8 níveis, cada um com um percentual sobre o valor cunhado, pago ao indicante daquele nível. Clique em `adicionar nível` para incluir mais e no `✕` à direita para remover.

### 6. Confira as taxas e crie

Na parte de baixo da página aparecem:

* **Taxa de implantação**: cotada na rede atual, vale o que a página mostra.
* **Taxa da plataforma**: 2% sobre o valor vendido em NFT.

Depois de conferir, clique em `criar venda de NFT` e pague a taxa e o Gas na carteira. Criada a venda, a página mostra o endereço do contrato.

<figure><img src="../.gitbook/assets/en-ft-sale-submit.png" alt=""><figcaption><p>Confira as taxas e crie a venda</p></figcaption></figure>

## Resultado e cuidados

* Em [Minhas vendas de NFT](https://www.gtokentool.com/nft/sales?chainId=56) você vê todos os contratos de venda que criou; clique em “console” para gerenciar.
* No console dá para alterar preço de cunhagem, comissão de indicação e limite de cunhagem, além de continuar cunhando.
* Mande o link da venda para os usuários e eles cunham conforme as regras que você definiu.

## Perguntas frequentes

### P: Qual é a diferença entre venda de NFT e criar NFT?

**R:** Criar NFT apenas implanta uma coleção; a venda de NFT implanta um contrato de venda com preço, moeda de pagamento, limite de compra e comissão de indicação, feito para venda pública.

### P: Posso receber no meu próprio token?

**R:** Pode. A moeda de pagamento aceita as moedas usuais da rede e também o endereço de qualquer ERC-20 informado manualmente.

### P: Quantos níveis de comissão existem?

**R:** Até 8 níveis, cada um com um percentual sobre o valor cunhado, pago ao indicante daquele nível.

### P: Dá para mudar preço e limites depois de criada?

**R:** Dá. Preço de cunhagem, comissão de indicação e limite de cunhagem podem ser ajustados no console.

### P: Como é cobrada a taxa da plataforma?

**R:** 2% sobre o valor vendido em NFT, descontados no pagamento da cunhagem; na implantação há ainda uma taxa de serviço separada.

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
