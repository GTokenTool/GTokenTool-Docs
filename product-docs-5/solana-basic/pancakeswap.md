---
description: "Como adicionar ou remover liquidez V2 no PancakeSwap: conectar a carteira, escolher o par, aprovar os tokens e retirar o pool."
---

# Adicionar / remover liquidez no PancakeSwap

O PancakeSwap é a DEX mais usada na BSC. Este tutorial segue o fluxo V2: você forma um par do seu token com uma moeda de base (BNB, USDT etc.) e adiciona liquidez. A retirada do pool é feita na mesma página de liquidez.

## Antes de começar

1. Uma carteira EVM ([tutorial de instalação da MetaMask](https://docs.gtokentool.com/fu-zhu-xin-xi/metamask-installation)) conectada na BSC.
2. Um pouco de BNB na carteira para o Gas e as duas moedas que vão entrar no pool.
3. O endereço do contrato do seu token — assim você não cai num token falso com o mesmo nome.
4. O preço inicial definido: no pool V2, o preço vem da proporção entre as quantidades depositadas dos dois lados.
5. Token com imposto de transferência, dividendos ou limite por endereço só entra em pool V2. Não use V3.

## Passo a passo

### 1. Conecte a carteira

Abra o PancakeSwap: [https://pancakeswap.finance/?chain=bsc](https://pancakeswap.finance/?chain=bsc) e clique em conectar carteira no canto superior direito.

<figure><img src="../.gitbook/assets/en-solb-pancake-home.png" alt=""><figcaption><p>Abra o PancakeSwap</p></figcaption></figure>

Escolha a MetaMask e confirme na carteira.

<figure><img src="../.gitbook/assets/en-solb-pancake-connect-wallet.png" alt=""><figcaption><p>Escolha a carteira</p></figcaption></figure>

<figure><img src="../.gitbook/assets/en-solb-pancake-wallet-connected.png" alt=""><figcaption><p>Conectada com sucesso</p></figcaption></figure>

### 2. Abra a página de liquidez e escolha V2

No menu, vá em “Ganhar” → “Farms / Liquidez”, ou abra direto a [página de posições de liquidez](https://pancakeswap.finance/liquidity/positions).

<figure><img src="../.gitbook/assets/en-solb-pancake-liquidity-pools.png" alt=""><figcaption><p>Entre em Liquidez</p></figcaption></figure>

<figure><img src="../.gitbook/assets/en-solb-pancake-positions.png" alt=""><figcaption><p>Página de posições de liquidez</p></figcaption></figure>

Clique em “Adicionar liquidez”.

<figure><img src="../.gitbook/assets/en-solb-pancake-add-liquidity.png" alt=""><figcaption><p>Adicionar liquidez</p></figcaption></figure>

### 3. Escolha o par

Escolha as duas moedas: normalmente BNB ou USDT à esquerda e o seu token à direita.

<figure><img src="../.gitbook/assets/en-solb-pancake-choose-pair.png" alt=""><figcaption><p>Escolha o par</p></figcaption></figure>

<figure><img src="../.gitbook/assets/en-solb-pancake-token-search.png" alt=""><figcaption><p>Busque o seu token</p></figcaption></figure>

Depois de escolher o par, selecione **Adicionar liquidez V2**. O V3 serve só para tokens padrão; token com mecânica própria tem de ir para o V2.

<figure><img src="../.gitbook/assets/en-solb-pancake-choose-v2.png" alt=""><figcaption><p>Escolha V2</p></figcaption></figure>

### 4. Informe as quantidades, aprove e adicione

Preencha as quantidades dos dois lados conforme o seu planejamento. A proporção entre elas define o preço inicial: 1.000 USDT + 1.000 tokens, por exemplo, significa preço de lançamento de 1 dólar.

<figure><img src="../.gitbook/assets/en-solb-pancake-enter-amounts.png" alt=""><figcaption><p>Informe as quantidades dos dois lados</p></figcaption></figure>

Aprove o USDT e depois o seu token.

<figure><img src="../.gitbook/assets/en-solb-pancake-enable-usdt.png" alt=""><figcaption><p>Aprove os tokens</p></figcaption></figure>

Quando a aprovação passar, clique em “Adicionar” e confirme na carteira. De volta à página de liquidez, o pool já aparece.

<figure><img src="../.gitbook/assets/14.jpg" alt=""><figcaption><p>Liquidez adicionada</p></figcaption></figure>

### 5. Remover a liquidez (retirar o pool)

Na página de liquidez, encontre a sua posição e clique em “Gerenciar este par”.

<figure><img src="../.gitbook/assets/en-solb-pancake-position-actions.png" alt=""><figcaption><p>Gerencie a posição</p></figcaption></figure>

Clique em “Remover”.

<figure><img src="../.gitbook/assets/en-solb-pancake-remove-form.png" alt=""><figcaption><p>Remover liquidez</p></figcaption></figure>

Escolha quanto retirar: 50% tira metade, `Máx.` tira 100%.

<figure><img src="../.gitbook/assets/en-solb-pancake-remove-percentage.png" alt=""><figcaption><p>Escolha a porcentagem</p></figcaption></figure>

Clique em aprovar e autorize na carteira.

<figure><img src="../.gitbook/assets/en-solb-pancake-remove-enable.png" alt=""><figcaption><p>Aprovação</p></figcaption></figure>

<figure><img src="../.gitbook/assets/19.jpg" alt=""><figcaption><p>Confirme na carteira</p></figcaption></figure>

Clique em “Remover” de novo e confirme a transação etapa por etapa para tirar a liquidez. Ao voltar para a página de liquidez, a posição não aparece mais.

<figure><img src="../.gitbook/assets/en-solb-pancake-remove-confirm.png" alt=""><figcaption><p>Confirme a remoção</p></figcaption></figure>

<figure><img src="../.gitbook/assets/21.jpg" alt=""><figcaption><p>Aguardando a confirmação on-chain</p></figcaption></figure>

<figure><img src="../.gitbook/assets/22.jpg" alt=""><figcaption><p>Concluído</p></figcaption></figure>

<figure><img src="../.gitbook/assets/23.jpg" alt=""><figcaption><p>Confirme na carteira</p></figcaption></figure>

<figure><img src="../.gitbook/assets/24.jpg" alt=""><figcaption><p>Posição retirada</p></figcaption></figure>

## Resultado e cuidados

* Com o pool criado, você recebe os tokens LP e passa a ganhar a taxa do par conforme a sua fatia.
* Você só retira a sua parte: a liquidez que outras pessoas colocaram continua no pool.
* Não transfira tokens direto para o endereço do pool. Para entrar no pool, use sempre “Adicionar liquidez”.
* Quanto maior o pool, mais fluida a negociação. No PancakeSwap, uma ordem normalmente não pode passar de 25% da reserva do pool; pool pequeno demais costuma dar erro de liquidez insuficiente.
* Token com imposto de transferência, dividendos ou callback só entra em pool V2. No V3 ele pode simplesmente não funcionar.

## Perguntas frequentes

### P: Quanto preciso colocar no primeiro pool?

**R:** Não existe valor mínimo. Depende da tokenomics e do preço que você planejou. A recomendação é deixar o pool com pelo menos 300 dólares ou 1 BNB, para a negociação fluir melhor.

### P: O que significa “liquidez insuficiente”?

**R:** O pool é pequeno demais para o tamanho da ordem: o valor passou do que o pool aguenta. Reduza o valor ou continue adicionando liquidez para engordar o pool.

### P: Consigo retirar também a liquidez dos outros?

**R:** Não. Você retira apenas a fatia de LP que é sua; a parte das outras pessoas no pool não é afetada.

### P: Posso transferir tokens direto para o endereço do pool?

**R:** Não. Uma transferência direta é presa fácil para robôs de arbitragem. O caminho certo é “Adicionar liquidez” no PancakeSwap.

### P: V2 ou V3, qual escolher?

**R:** Token com imposto de transferência, dividendos ou outra mecânica só entra em V2. O V3 hoje serve apenas para tokens padrão.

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
