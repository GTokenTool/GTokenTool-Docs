---
description: "Como adicionar ou remover liquidez no SushiSwap: escolher o par, a taxa, aprovar e retirar o pool."
---

# Adicionar / remover liquidez no SushiSwap

O SushiSwap é uma exchange descentralizada baseada em formador de mercado automático (AMM), com a entrada de pools concentrando adicionar e remover liquidez. Este tutorial faz o fluxo completo com uma posição no estilo V2.

## Antes de começar

1. Uma carteira EVM ([tutorial de instalação da MetaMask](https://docs.gtokentool.com/fu-zhu-xin-xi/metamask-installation)).
2. A moeda nativa da rede na carteira para o Gas e as duas moedas que vão entrar no pool.
3. Rede e par confirmados. O SushiSwap está implantado em várias redes; na rede errada o pool não aparece.
4. O endereço do contrato do token e a moeda de base, para não cair num token falso com o mesmo nome.

## Passo a passo

### 1. Abra os pools e conecte a carteira

Abra [https://www.sushi.com/pools](https://www.sushi.com/pools), clique em `Create Position` e conecte a carteira.

<figure><img src="../.gitbook/assets/en-solb-sushi-pools-page.png" alt=""><figcaption><p>Abra os pools do SushiSwap</p></figcaption></figure>

### 2. Escolha a rede e o par

Confirme que a rede no canto superior direito está certa e escolha as duas moedas que vão receber a liquidez.

<figure><img src="../.gitbook/assets/en-solb-sushi-network-and-pair.png" alt=""><figcaption><p>Escolha a rede e o par</p></figcaption></figure>

### 3. Escolha a taxa e a faixa de preço

Escolha a taxa conforme o tipo de ativo e defina a faixa de preço.

<figure><img src="../.gitbook/assets/en-solb-sushi-fee-tier-and-range.png" alt=""><figcaption><p>Escolha a taxa e a faixa</p></figcaption></figure>

### 4. Informe a liquidez e aprove

Preencha as quantidades dos dois lados e conclua a aprovação conforme a página pede.

<figure><img src="../.gitbook/assets/en-solb-sushi-amounts-and-approve.png" alt=""><figcaption><p>Informe as quantidades e aprove</p></figcaption></figure>

### 5. Confira e confirme

Clique em `Preview` para ver os detalhes.

<figure><img src="../.gitbook/assets/en-solb-sushi-preview-button.png" alt=""><figcaption><p>Prévia</p></figcaption></figure>

Depois de conferir, clique em `Add Liquidity` e confirme a transação na carteira. Quando ela passa, os tokens LP caem na sua carteira.

<figure><img src="../.gitbook/assets/en-solb-sushi-preview-summary.png" alt=""><figcaption><p>Adicione liquidez</p></figcaption></figure>

### 6. Remova a liquidez

Clique em `Pools` → `My Positions`, encontre a posição e abra.

<figure><img src="../.gitbook/assets/en-solb-sushi-positions-panel.png" alt=""><figcaption><p>Minhas posições</p></figcaption></figure>

<figure><img src="../.gitbook/assets/en-solb-sushi-position-details.png" alt=""><figcaption><p>Detalhes da posição</p></figcaption></figure>

Clique em `Decrease Liquidity`.

<figure><img src="../.gitbook/assets/en-solb-sushi-remove-form.png" alt=""><figcaption><p>Reduza a liquidez</p></figcaption></figure>

Informe quanto quer retirar, clique em `Remove` e confirme na carteira.

<figure><img src="../.gitbook/assets/en-solb-sushi-remove-max.png" alt=""><figcaption><p>Confirme a retirada</p></figcaption></figure>

## Resultado e cuidados

* Com o pool criado, você recebe tokens LP e ganha a taxa do par conforme a sua fatia.
* Você retira só a sua parte; não é possível tirar a liquidez dos outros.
* Entrar e sair do pool normalmente exigem aprovação na primeira vez; depois, na maioria dos casos, não precisa aprovar de novo.
* Token com imposto de transferência, dividendos ou callback entra no pool no formato V2, não em posição V3 por faixa.
* Cada passo custa Gas. Antes de confirmar, confira a rede e o endereço do contrato.

## Perguntas frequentes

### P: Quais redes o SushiSwap suporta?

**R:** O SushiSwap está em várias redes EVM. Antes de adicionar liquidez, confirme se a rede do canto superior direito é a mesma do seu token.

### P: O que sai do pool é igual ao que entrou?

**R:** Não. Você recebe as duas moedas na proporção atual, e as quantidades mudam com o preço e com a taxa acumulada — pode haver perda impermanente.

### P: Dá para sair a qualquer momento?

**R:** Dá. Não há taxa de plataforma para retirar, só o Gas.

### P: Por que a minha posição não aparece?

**R:** Confira primeiro o endereço da carteira, a rede e a página de pools. Na rede errada ou com a carteira errada, a posição não aparece.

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
