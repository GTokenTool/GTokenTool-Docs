---
description: Como abrir e remover posições no Uniswap V3, com liquidez concentrada, taxa e faixa de preço.
---

# Adicionar / remover liquidez no Uniswap V3

O Uniswap V3 trabalha com liquidez concentrada: você fornece liquidez só dentro de uma faixa de preço. O capital rende mais que no V2, mas a posição para de ganhar taxa quando o preço sai da faixa. Token com dividendos, imposto de transferência e outras mecânicas só entra em V2 — nunca em V3.

## Antes de começar

1. Uma carteira EVM ([tutorial de instalação da MetaMask](https://docs.gtokentool.com/fu-zhu-xin-xi/metamask-installation)) conectada na rede certa.
2. A moeda nativa da rede na carteira para o Gas e as duas moedas que vão entrar no pool.
3. O par, a faixa de taxa e a faixa de preço já definidos.
4. Token com mecânica própria (dividendos, imposto de transferência etc.) não entra em pool V3.

## Passo a passo

### 1. Abra os pools e crie uma posição

Clique em “Pools” → “+ New position” e escolha as duas moedas.

<figure><img src="../.gitbook/assets/en-solb-uniswap-v3-create-position.png" alt=""><figcaption><p>Crie uma posição V3</p></figcaption></figure>

### 2. Escolha a faixa de taxa

0,05% serve para pares de stablecoin, 0,3% para ativos comuns e 1% para ativos de nicho. Taxa maior rende mais por negociação, mas tende a atrair menos volume.

### 3. Defina a faixa de preço

Min Price é o preço mínimo, Max Price o máximo e Current Price o preço atual de negociação. Faixa mais estreita rende mais por capital, mas o preço sai dela com mais facilidade e a posição para de ganhar taxa.

<figure><img src="../.gitbook/assets/en-solb-uniswap-v3-price-range.png" alt=""><figcaption><p>Defina a faixa de preço</p></figcaption></figure>

### 4. Informe as quantidades e aprove

Na primeira vez que você fornece liquidez de uma moeda, é preciso aprovar antes. No exemplo com USDT, clique em “Approve USDT” e, depois da aprovação, em “Add”.

<figure><img src="../.gitbook/assets/en-solb-uniswap-v3-deposit-amounts.png" alt=""><figcaption><p>Aprove e informe as quantidades</p></figcaption></figure>

### 5. Confirme a entrada

Clique em “Add” de novo para confirmar e aguarde a transação on-chain. Quando ela passa, a posição aparece na página de pools.

<figure><img src="../.gitbook/assets/en-solb-uniswap-v3-create-review.png" alt=""><figcaption><p>Confirme a liquidez</p></figcaption></figure>

### 6. Veja o comprovante da posição

Clique em “In range” para ver o NFT que representa a posição. Ele mostra o par, a taxa, o ID e a faixa de preço.

<figure><img src="../.gitbook/assets/en-solb-uniswap-v3-position-nft.png" alt=""><figcaption><p>NFT da posição V3</p></figcaption></figure>

### 7. Remova a liquidez

Na página de pools, clique em “Remove Liquidity” e informe quanto quer retirar; para tirar tudo, clique em `Max` e depois em “Remove”.

<figure><img src="../.gitbook/assets/en-solb-uniswap-v3-remove-modal.png" alt=""><figcaption><p>Remova a liquidez</p></figcaption></figure>

Confirme mais uma vez e espere a transação entrar. Depois da retirada, o NFT da posição continua com você, mas no Uniswap aparece como Inactive (inativa).

<figure><img src="../.gitbook/assets/en-solb-uniswap-v3-remove-review.png" alt=""><figcaption><p>Confirme a remoção</p></figcaption></figure>

## Resultado e cuidados

* A posição V3 é um NFT que representa a sua liquidez numa faixa de preço; depois da retirada o NFT pode continuar existindo, mas fica inativo.
* O V3 não suporta contratos complexos como dividendos de LP ou dividendos para holders: só tokens padrão. Token com mecânica própria tem de ir para o V2.
* Quando o preço sai da faixa, a posição para de ganhar taxa e pode sobrar só um dos ativos; ajustar a faixa é tarefa sua.
* Pool V3 não é fácil de travar em plataformas de lock de terceiros como o V2. Confirme antes de assumir um compromisso de liquidez de longo prazo.
* Na Arbitrum, a Uniswap só tem V3; se você precisa da mecânica do V2, use o SushiSwap V2.

## Perguntas frequentes

### P: V3 ou V2, qual escolher?

**R:** Token padrão e foco em eficiência de capital: V3. Token com dividendos, imposto de transferência ou outra mecânica: V2.

### P: Faixa de preço estreita é sempre melhor?

**R:** Quanto mais estreita, mais rende por capital — e mais fácil o preço sair dela e a posição parar de render. Defina pela sua leitura de preço, não só pelo retorno máximo.

### P: Por que o NFT da posição continua aparecendo depois da retirada?

**R:** A posição no V3 é um NFT. Ao remover a liquidez ele pode continuar com você, mas o Uniswap o marca como inativo e ele não gera mais taxa.

### P: Dá para travar um pool V3?

**R:** O suporte das plataformas de lock de terceiros ao V3 é limitado. Se você precisa de compromisso de lock de longo prazo, crie o pool no V2 e use a ferramenta de lock.

### P: Por que token com dividendos não pode entrar em V3?

**R:** O V3 só aceita ERC-20 padrão. Mecânicas como dividendos e imposto de transferência podem não funcionar no pool V3 — e às vezes fazem a transação falhar.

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
