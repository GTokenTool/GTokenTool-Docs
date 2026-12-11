---
description: "Criar pool Cetus na Sui: abrir uma pool CLMM e injetar a liquidez inicial."
---

# Como criar uma pool Cetus e adicionar liquidez na Sui

A Cetus é uma das maiores exchanges descentralizadas (DEX) do ecossistema Sui e usa um mecanismo parecido com o da Uniswap V3, com núcleo CLMM (market maker de liquidez concentrada). Este guia mostra o fluxo completo para criar uma pool na Cetus e injetar a liquidez inicial.

Atenção: a Cetus não cria pools AMM, apenas pools CLMM.

## Tutorial em vídeo

{% embed url="https://www.youtube.com/watch?v=DC1uqo8N6UU" %}

## Antes de começar

1. Instale e faça o backup da carteira Sui Wallet (hoje chamada Slush): [instalação e uso da Sui Wallet](sui-wallet-qian-bao-an-zhuang-shi-yong-jiao-cheng.md).
2. Deixe SUI suficiente na carteira para o Gas.
3. Tenha as duas moedas do par e confirme saldo suficiente para a liquidez inicial.

<figure><img src="../.gitbook/assets/en-sui3-cetus-home.png" alt=""><figcaption></figcaption></figure>

## Passo a passo

### 1. Conecte a carteira

Abra o site da Cetus: [https://app.cetus.zone/](https://app.cetus.zone/) e clique em «Conectar carteira» no canto superior direito.

<figure><img src="../.gitbook/assets/en-sui3-cetus-pools-connect.png" alt=""><figcaption></figcaption></figure>

Escolha o app de carteira que você usa:

<figure><img src="../.gitbook/assets/en-sui3-cetus-wallet-list.png" alt=""><figcaption></figcaption></figure>

Depois de conectar, o endereço aparece no canto superior direito. Clique em **Earn** → **Pools**, no canto superior esquerdo, ou abra direto [https://app.cetus.zone/pools](https://app.cetus.zone/pools):

{% embed url="https://app.cetus.zone/pools" %}

<figure><img src="../.gitbook/assets/en-sui3-cetus-earn-menu.png" alt=""><figcaption></figcaption></figure>

### 2. Abra a página de criação de pool

<figure><img src="../.gitbook/assets/en-sui3-cetus-pools.png" alt=""><figcaption></figcaption></figure>

### 3. Escolha o par

<figure><img src="../.gitbook/assets/en-sui3-cetus-create-pool.png" alt=""><figcaption></figcaption></figure>

Para editar o par, clique na moeda que quer trocar e escolha outra; dá para buscar pelo endereço do token. No exemplo, usamos SUI e GToken (um token próprio).

<figure><img src="../.gitbook/assets/en-sui3-cetus-token-search.png" alt=""><figcaption></figcaption></figure>

Depois de escolher, clique em continue para seguir:

<figure><img src="../.gitbook/assets/en-sui3-cetus-fee-tier.png" alt=""><figcaption></figcaption></figure>

<figure><img src="../.gitbook/assets/en-sui3-cetus-price-range.png" alt=""><figcaption></figcaption></figure>

### 4. Defina o depósito e coloque os tokens na pool

Informe quanto será depositado; esses tokens entram na pool quando a criação terminar:

<figure><img src="../.gitbook/assets/en-sui3-cetus-deposit-amounts.png" alt=""><figcaption></figcaption></figure>

Clique em criar:

<figure><img src="../.gitbook/assets/en-sui3-cetus-create-button.png" alt=""><figcaption></figcaption></figure>

Confira as configurações da pool que você acabou de definir e clique no botão quando estiver tudo certo:

<figure><img src="../.gitbook/assets/en-sui3-cetus-preview.png" alt=""><figcaption></figcaption></figure>

A carteira pede a confirmação da transação:

<figure><img src="../.gitbook/assets/image (462).png" alt=""><figcaption></figcaption></figure>

Confirmada a transação, a pool está criada e com a liquidez adicionada:

<figure><img src="../.gitbook/assets/image (463).png" alt=""><figcaption></figcaption></figure>

### 5. Consulte a pool criada

Volte à página do primeiro passo, informe o endereço do token e clique em «Todas as pools». O front-end da Cetus costuma levar cerca de 3 minutos para exibir uma pool nova:

<figure><img src="../.gitbook/assets/en-sui3-cetus-pool-search.png" alt=""><figcaption></figcaption></figure>

A pool recém-criada já aparece na busca:

<figure><img src="../.gitbook/assets/en-sui3-cetus-pool-results.png" alt=""><figcaption></figcaption></figure>

## Resultado e cuidados

* A pool é criada assim que a transação é confirmada, e a liquidez entra nesse momento.
* A Cetus só cria pools CLMM; se você precisa de uma pool AMM, use outra plataforma.
* Pools novas podem demorar cerca de 3 minutos para aparecer no front-end — é normal.
* Todo o processo acontece na plataforma da Cetus; Gas e regras de criação seguem o que a página informa.

## Dúvidas frequentes

### P: Por que não consigo criar uma pool AMM?

**R:** A Cetus só trabalha com pools CLMM de liquidez concentrada, não com pools AMM tradicionais. Para AMM, use uma plataforma que ofereça esse tipo.

### P: Criei a pool, mas o front-end não mostra.

**R:** O front-end da Cetus tem uns 3 minutos de atraso; espere e busque o endereço do token de novo.

### P: O valor depositado entra na pool na hora?

**R:** Entra. Na confirmação da transação de criação, a quantidade informada vai junto para a pool.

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
