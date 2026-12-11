---
description: "Como adicionar liquidez no Uniswap V3 da Arbitrum: taxa, faixa de preço e confirmação da posição."
---

# Adicionar liquidez na Arbitrum

A Arbitrum é uma Layer 2 da Ethereum, com Gas bem mais barato que o da rede principal. Na Arbitrum, a Uniswap só tem V3, e é isso que este tutorial usa para montar uma posição de liquidez concentrada.

## Antes de começar

1. Uma carteira EVM ([tutorial de instalação da MetaMask](https://docs.gtokentool.com/fu-zhu-xin-xi/metamask-installation)) conectada na Arbitrum One.
2. ETH na carteira para pagar o Gas da Arbitrum e as duas moedas que vão entrar no pool.
3. O par, a faixa de taxa e a faixa de preço já definidos.
4. Token com dividendos, imposto de transferência ou outra mecânica não entra no Uniswap V3 aqui — use o SushiSwap V2.

## Passo a passo

### 1. Conecte a carteira e abra os pools V3

Abra a [página de swap da Uniswap](https://app.uniswap.org/swap?chain=arbitrum), troque a rede da carteira para a Arbitrum, conecte a carteira e abra a página de pools V3.

<figure><img src="../.gitbook/assets/en-solb-arbitrum-swap-page.png" alt=""><figcaption><p>Conecte na rede Arbitrum</p></figcaption></figure>

### 2. Crie uma posição

Clique em “New Position” e escolha as duas moedas que vão receber a liquidez.

<figure><img src="../.gitbook/assets/en-solb-arbitrum-create-pair.png" alt=""><figcaption><p>Crie uma posição</p></figcaption></figure>

### 3. Defina a faixa de preço

Preencha Min Price e Max Price. Faixa mais estreita rende mais por capital, mas o preço sai dela com mais facilidade.

<figure><img src="../.gitbook/assets/en-solb-arbitrum-price-range.png" alt=""><figcaption><p>Defina a faixa de preço</p></figcaption></figure>

### 4. Escolha a faixa de taxa

0,05% para pares de stablecoin, 0,3% para ativos comuns e 1% para ativos de nicho.

<figure><img src="../.gitbook/assets/en-solb-arbitrum-fee-tier.png" alt=""><figcaption><p>Escolha a taxa</p></figcaption></figure>

### 5. Informe as quantidades dos dois lados

Preencha as quantidades conforme a página pede e confira a proporção e a prévia da posição.

<figure><img src="../.gitbook/assets/en-solb-arbitrum-deposit-amounts.png" alt=""><figcaption><p>Informe as quantidades</p></figcaption></figure>

### 6. Aprove e envie

Na primeira vez com uma moeda é preciso aprovar antes; depois confirme a entrada na carteira. Quando a transação passa, o NFT da posição aparece na página de pools.

<figure><img src="../.gitbook/assets/en-solb-arbitrum-review-deposit.png" alt=""><figcaption><p>Confirme a entrada</p></figcaption></figure>

Para remover a liquidez, use o gerenciamento de posições na mesma página de pools.

## Resultado e cuidados

* Na Arbitrum a Uniswap só tem V3, não tem V2; se você precisa da mecânica do V2, use o SushiSwap V2.
* A posição V3 é um NFT. Quando o preço sai da faixa, ela para de ganhar taxa e pode sobrar só um dos ativos.
* Token com dividendos, imposto de transferência ou outra mecânica não deve entrar em V3: pode não funcionar.
* Entrar no pool, aprovar e retirar custam Gas na Arbitrum. Antes de enviar, confira a rede e o endereço do contrato.

## Perguntas frequentes

### P: Por que não existe Uniswap V2 na Arbitrum?

**R:** A Uniswap só implantou o V3 na Arbitrum. Se você precisa da forma de pool do V2, use uma DEX que tenha V2, como o SushiSwap V2.

### P: Como definir a faixa de preço?

**R:** Pela sua leitura do preço. Faixa estreita rende mais por capital, mas a posição para de render quando o preço sai dela; faixa larga dá menos trabalho, mas rende menos.

### P: O NFT continua depois de retirar o pool?

**R:** O NFT da posição V3 pode continuar com você, mas aparece como inativo e não gera mais taxa.

### P: Dá para usar token com dividendos?

**R:** Não é recomendado. O Uniswap V3 só serve para tokens padrão; token com mecânica própria deve ir para um pool V2.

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
