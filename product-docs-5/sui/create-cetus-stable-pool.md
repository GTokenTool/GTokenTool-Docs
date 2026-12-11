---
description: "Criar pool de liquidez Cetus na Sui: escolha o par, o preço inicial e quanto depositar."
---

# Como criar uma pool estável Cetus na Sui

A ferramenta de criação de liquidez da GTokenTool permite abrir uma pool para o seu token na Cetus: conecte a carteira, escolha a moeda base e a moeda de cotação, informe o preço inicial e quanto vai depositar; confirme e assine na carteira para criar a pool e injetar a liquidez.

A taxa da plataforma é de **1 SUI por operação**, e a taxa de criação da Cetus mais o Gas da rede são pagos à parte.

## Tutorial em vídeo

{% embed url="https://www.youtube.com/watch?v=DC1uqo8N6UU" %}

## Antes de começar

1. Instale a carteira Sui Wallet (hoje chamada Slush): [instalação e uso da Sui Wallet](sui-wallet-qian-bao-an-zhuang-shi-yong-jiao-cheng.md).
2. Tenha na carteira **as duas moedas** (base e cotação) e SUI suficiente.
3. Confirme que há saldo das duas moedas; se faltar uma, a adição falha.

## Passo a passo

### 1. Abra a criação de liquidez e conecte a carteira

Criar liquidez: [https://sui.gtokentool.com/zh-CN/LiquidityManagement/createPool](https://sui.gtokentool.com/zh-CN/LiquidityManagement/createPool)

No canto superior direito, confirme que a rede é a «Mainnet» e clique em «Conectar carteira». Recomendamos a Sui Wallet (Slush).

<figure><img src="../.gitbook/assets/en-sui3-sui-header.png" alt="Conectar carteira no canto superior direito"><figcaption><p>Confirme a Mainnet no canto superior direito e clique em «Conectar carteira»</p></figcaption></figure>

### 2. Escolha a moeda base e a moeda de cotação

* **Moeda base:** o token que você emitiu ou quer colocar na pool (escolhido entre os tokens da carteira conectada);
* **Moeda de cotação:** abra a lista e escolha SUI, USDC ou USDT.

<figure><img src="../.gitbook/assets/en-sui3-cetus-stable-pair.png" alt="Escolha do par"><figcaption><p>Par: moeda base e moeda de cotação</p></figcaption></figure>

### 3. Defina o preço inicial

O «Preço de abertura» indica quantas moedas de cotação valem 1 moeda base. Se você preencher `0.001`, por exemplo, cada moeda base sai por 0.001 da moeda de cotação.

<figure><img src="../.gitbook/assets/en-sui3-cetus-stable-price.png" alt="Definição do preço inicial"><figcaption><p>Preço de abertura: moedas de cotação por moeda base</p></figcaption></figure>

### 4. Informe quanto vai depositar

Digite a quantidade da moeda de cotação; a quantidade da moeda base é calculada pelo preço inicial. Também dá para usar os atalhos de 20% / 50% / 80% / 100%.

<figure><img src="../.gitbook/assets/en-sui3-cetus-stable-amounts.png" alt="Quantidade a depositar"><figcaption><p>Depósito: informe a moeda de cotação e a base é calculada</p></figcaption></figure>

### 5. Clique em «Criar» e assine

Confira o par, o preço inicial, as quantidades e a «Taxa de 1 SUI» mostrada na página; clique no botão de criar e confirme a transação e o pagamento na carteira.

<figure><img src="../.gitbook/assets/en-sui3-cetus-stable-create.png" alt="Criação e taxa"><figcaption><p>Confira a taxa de 1 SUI, clique no botão e assine na carteira</p></figcaption></figure>

## Resultado e cuidados

* A pool foi criada quando a página mostra o hash e o Suiscan / a Cetus exibe a pool.
* O preço inicial define a abertura da pool, então revise antes de enviar; depois disso, o preço passa a ser determinado pelas negociações.
* As duas moedas precisam de saldo suficiente; se faltar uma, a operação falha.
* A taxa da plataforma é de **1 SUI por operação**, com a taxa de criação da Cetus e o Gas da rede por fora — vale o que a página mostra.

## Dúvidas frequentes

### P: Que tipo de pool é criada?

**R:** Esta ferramenta cria pools de liquidez na Cetus. A página mostra a taxa atual e os pares aceitos.

### P: Como preencher o preço inicial?

**R:** Informe quantas moedas de cotação valem 1 moeda base. Se cada moeda base custa 0.01 USDT, preencha 0.01.

### P: E se a criação falhar?

**R:** Normalmente é saldo insuficiente de uma das moedas, preço inicial estranho ou rede congestionada. Complete o saldo, revise os parâmetros e tente de novo.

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
