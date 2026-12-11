---
description: "Criar um pool de par estável no PancakeSwap V3 depositando uma única moeda: escolha a moeda de base, informe o preço e a quantidade, e o pool é criado on-chain em um passo."
---

# Criar pool estável V3

O pool estável V3 do GTokenTool deposita só o token do projeto e coloca a liquidez, no preço que você informar, num dos lados de um par “token do projeto × stablecoin”, numa faixa estreita. Funciona no PancakeSwap V3, com faixa de taxa fixa em 0,01%, e serve para ativos de baixa volatilidade, como stablecoins e tokens pareados.

O pool estável só aceita **token padrão**. Token com imposto ou outra mecânica deve entrar no pool pelo V2.

## Antes de começar

1. Um computador ou um celular.
2. Uma carteira na BSC ([tutorial de instalação da MetaMask](../fu-zhu-xin-xi/metamask-installation.md)).
3. O endereço do token do projeto que vai formar o pool — obrigatoriamente um token padrão (sem imposto e sem mecânica de transferência).
4. Na carteira: o token do projeto + 0,02 BNB de taxa + Gas.
5. A moeda de base: stablecoins como USDT, USDC e DAI, conforme a lista da página.

## Passo a passo

### 1. Conecte a carteira e confirme a rede

Abra [https://www.gtokentool.com/stableSwap?chainId=56](https://www.gtokentool.com/stableSwap?chainId=56), clique em “Conectar carteira” no canto superior direito, escolha a carteira do navegador (Injected / MetaMask) e troque para a **BNB Chain**.

Quando a conexão passa, o endereço da carteira aparece no canto superior direito.

<figure><img src="../.gitbook/assets/en-bz-stable-page.png" alt=""><figcaption><p>Página de criação do pool estável V3</p></figcaption></figure>

<figure><img src="../.gitbook/assets/en-bz-stable-connect-modal.png" alt=""><figcaption><p>Conecte a carteira: escolha a carteira do navegador e troque para a BNB Chain</p></figcaption></figure>

### 2. Escolha a moeda de base

“Escolher exchange” fica fixo em **PancakeSwap V3**; em “Escolher moeda de base”, selecione USDT, USDC ou DAI (vale a lista da página).

A moeda de base é a stablecoin do outro lado do pool: todos os preços preenchidos depois são cotados nela.

<figure><img src="../.gitbook/assets/en-bz-stable-base-asset.png" alt=""><figcaption><p>Escolha a exchange e a moeda de base</p></figcaption></figure>

### 3. Informe o endereço do token do projeto

Cole o endereço do contrato do token do projeto em “Endereço do token”. Depois que o contrato é lido, a página mostra “símbolo · decimais” e o saldo da carteira.

{% hint style="info" %}
O pool estável só aceita token padrão. Token com imposto, cobrança na transferência ou outra mecânica deve ir para um pool de liquidez V2 — não use o pool estável.
{% endhint %}

<figure><img src="../.gitbook/assets/en-bz-stable-token-address.png" alt=""><figcaption><p>Informe o endereço do token e confira símbolo, decimais e saldo</p></figcaption></figure>

### 4. Preencha o preço e a quantidade do pool

* **Preço de negociação**: `1 token do projeto = ? moeda de base`. Se você preencher 1, fica 1 token do projeto = 1 USDT.
* **Quantidade do pool**: quanto do token do projeto entra no pool; “Tudo” preenche com o saldo atual.

Com a taxa de 0,01%, a página coloca a liquidez só no lado do token do projeto: se o token do projeto for o token0, a faixa abre acima do preço atual; se for o token1, abre abaixo. Antes de preencher o preço, confirme a ordem entre o token do projeto e a moeda de base para não abrir a faixa ao contrário.

<figure><img src="../.gitbook/assets/en-bz-stable-full-card.png" alt=""><figcaption><p>Escolha a moeda de base e informe endereço, preço e quantidade</p></figcaption></figure>

### 5. Clique em “Adicionar ao pool agora”

Confira “Taxa: 0,02 BNB” e a quantidade, e clique em “Adicionar ao pool agora”.

Na primeira vez com esse token é preciso aprová-lo para a rota de criação do pool, e a carteira pede duas confirmações: **aprovação** e **criação do pool**. Quando a transação passa, a página mostra “Pool criado” e o hash da transação.

<figure><img src="../.gitbook/assets/en-bz-stable-pool-created.png" alt=""><figcaption><p>Pool criado: a página mostra o hash da transação</p></figcaption></figure>

## Resultado e cuidados

* Com o pool criado, você recebe uma posição V3 com o preço dentro da faixa estreita que definiu; a ordem entre o token do projeto e a stablecoin define a direção da faixa.
* O pool estável só aceita token padrão. Token com imposto ou outra mecânica vai para o V2 — não force o pool estável.
* Preço errado abre a faixa do lado oposto do preço atual e só resolve retirando o pool e refazendo; confira a direção e a quantidade mais uma vez antes de enviar.
* A faixa de taxa é fixa em 0,01%; quando o preço sai da faixa, a posição para de ganhar taxa. Por isso o recurso serve para ativos de baixa volatilidade.
* A taxa da plataforma é de 0,02 BNB, mais o Gas da aprovação e da criação do pool; a linha “Taxa” da página mostra o valor atual.

## Perguntas frequentes

### P: O que é um pool estável V3 de moeda única?

**R:** É um pool de liquidez concentrada do PancakeSwap V3 em que você deposita só o lado do token do projeto e concentra a liquidez numa faixa estreita do par com a stablecoin. O capital rende mais que no V2 e o slippage é menor.

### P: Só serve para stablecoin?

**R:** O pool estável é para pares de ativos pareados, com preço próximo de 1:1. Token volátil combina mais com o V2 ou com um pool V3 de faixa comum.

### P: Preciso das duas moedas para criar o pool?

**R:** Não. A página exige apenas o token do projeto e calcula o outro lado pelo preço informado; a moeda de base serve só como referência de preço e como par.

### P: Token com imposto pode ter pool estável?

**R:** Não. O pool estável só aceita token padrão; token com imposto ou outra mecânica deve ir para um pool de liquidez V2.

### P: O que significa preencher o preço com 1?

**R:** Significa 1 token do projeto = 1 unidade da moeda de base. O preço define onde fica a faixa de liquidez; preencher na direção errada abre a faixa do outro lado do preço atual, e só resolve retirando o pool e refazendo.

### P: Quanto custa?

**R:** A taxa de criação do pool é de 0,02 BNB, mais o Gas da aprovação e da criação. A linha “Taxa” da página mostra o valor atual direto.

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
