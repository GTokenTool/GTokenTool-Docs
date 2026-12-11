---
description: Destrua o LP ou o NFT de posição de pools Raydium / PumpSwap / Meteora e abra mão para sempre do direito de retirar a liquidez; taxa de 0.01 SOL.
---

# Queimar liquidez Solana

A ferramenta de **queima de liquidez** do GTokenTool destrói tokens LP ou NFTs de posição nos pools compatíveis, eliminando em definitivo o direito sobre aquela liquidez. As reservas do pool continuam lá para negociação, mas a parte queimada não pode mais ser retirada.

A taxa de serviço da plataforma é de **0.01 SOL** (a página mostra `taxa 0.01 SOL`), mais a tarifa de rede da Solana.

Tipos de pool suportados: **Raydium AMM V4, CPMM, CLMM, PumpSwap e Meteora DAMM V2**.

## Antes de começar

1. Uma carteira Solana ([Instalar carteira Phantom](https://docs.gtokentool.com/solana/auxiliary-tutorial/phantom-wallet-installation)) que tenha o LP ou a posição a queimar.
2. **0.01 SOL** reservados para a taxa de serviço, mais a tarifa de rede.
3. Saber o **tipo de pool** e o **token de cotação** (SOL / USDT / USDC) usados na criação do pool.
4. Ter certeza de que você quer abrir mão do resgate para sempre — a operação não tem volta.

## Passo a passo

### 1. Abra a página e conecte a carteira

Abra a página: [https://sol.gtokentool.com/zh-CN/liquidityManagement/burnToken](https://sol.gtokentool.com/zh-CN/liquidityManagement/burnToken)

Confirme a rede **Solana Mainnet** e clique em “Connect”.

<figure><img src="../../.gitbook/assets/en-solliq-burn-liquidity.png" alt="Formulário de queima de liquidez vazio"><figcaption><p>Queima de liquidez (desconectado / taxa de 0.01 SOL)</p></figcaption></figure>

### 2. Informe o token e escolha a cotação e o tipo de pool

* Informe o **contrato do token** (o endereço do LP ou do pool também funciona; a página identifica sozinha).
* Escolha o token de cotação: **SOL / USDT / USDC**.
* Escolha o tipo de pool: **V4 / CP / CL / PS / D2** (precisa ser o mesmo usado na criação).

### 3. Confira os detalhes da posição

Se houver correspondência, a página mostra o ID do pool, os dados do LP e o seu saldo. Se aparecer “sem posição”, verifique se o tipo e a cotação estão certos.

### 4. Defina a quantidade a queimar e confirme

* AMM V4 / CPMM / PumpSwap: digite uma quantidade de LP menor ou igual ao saldo, ou use os atalhos **25% / 50% / 75% / 100%**.
* CLMM / DAMM V2: a posição é um NFT e é queimada **inteira**; não existe campo de quantidade parcial.

Confirme a taxa de **0.01 SOL**, envie e assine na carteira.

{% hint style="danger" %}
A queima não tem volta: depois que o LP é destruído ou o NFT de posição vai para um endereço de queima, aquela liquidez não pode ser recuperada e você deixa de ganhar as taxas do pool.
{% endhint %}

## Resultado e cuidados

* Queimar ≠ remover: as reservas ficam no pool e a curva de preço não muda; o que desaparece é o seu direito sobre o LP.
* Se o objetivo é apenas recuperar os tokens, use [remover liquidez](remove-liquidity.md) em vez de queimar.

## Perguntas frequentes

### Q: Qual a diferença entre queimar e remover?

**A:** Remover devolve SOL/tokens para a carteira na proporção da sua parte; queimar destrói o direito sobre o LP sem devolver o principal, e serve para provar que a liquidez “não pode ser retirada”.

### Q: Posso queimar só uma parte?

**A:** Nos pools de LP substituível, sim; em CLMM / DAMM V2, só a posição inteira.

### Q: Quanto custa?

**A:** **0.01 SOL** de taxa de serviço por operação, mais a tarifa de rede.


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
