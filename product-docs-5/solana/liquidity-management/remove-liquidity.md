---
description: Retire liquidez de pools diretos Raydium / PumpSwap / Meteora; taxa de 0.005 SOL por operação.
---

# Remover liquidez Solana

A ferramenta de **remoção de liquidez** do GTokenTool localiza a sua posição direta por “contrato do token + token de cotação + tipo de pool” e, depois da assinatura, devolve o SOL e os tokens correspondentes para a carteira.

A taxa de serviço da plataforma é de **0.005 SOL por operação** (a página mostra `taxa 0.005 SOL`). A tarifa de rede é cobrada à parte.

Suportado: **Raydium AMM V4, CPMM, CLMM, PumpSwap e Meteora DAMM V2**.

## Antes de começar

1. A carteira Solana que tem a posição ([Instalar carteira Phantom](https://docs.gtokentool.com/solana/auxiliary-tutorial/phantom-wallet-installation)), na rede **Solana Mainnet**.
2. **0.005 SOL** reservados, mais a tarifa de rede.
3. O tipo de pool e o token de cotação (SOL / USDT / USDC) usados na criação.

## Passo a passo

### 1. Abra a página e conecte a carteira

Abra a página: [https://sol.gtokentool.com/zh-CN/liquidityManagement/remove](https://sol.gtokentool.com/zh-CN/liquidityManagement/remove)

<figure><img src="../../.gitbook/assets/en-solliq-remove-liquidity.png" alt="Formulário de remoção de liquidez vazio"><figcaption><p>Remoção de liquidez Solana (desconectado / taxa de 0.005 SOL)</p></figcaption></figure>

### 2. Informe o token, a cotação e o tipo de pool

Escolha o mesmo **V4 / CP / CL / PS / D2** usado na criação, informe o contrato do token e o token de cotação. A ferramenta só reconhece pool direto com o tipo igual.

### 3. Veja a posição e defina quanto remover

Depois de aparecerem o ID do pool, o LP total e o seu saldo de LP:

* AMM / CPMM / PumpSwap: remova por **quantidade de LP**, com atalhos 25/50/75/100%.
* CLMM / DAMM V2: remova por **percentual de 0 a 100%**; em 100% o NFT da posição é fechado.

### 4. Assine a confirmação

Confirme a taxa de **0.005 SOL** e assine. Os ativos removidos voltam para a carteira conectada. A página não antecipa o valor exato que será recebido; vale a liquidação on-chain.

## Resultado e cuidados

* Se a posição não aparece, quase sempre é cotação ou tipo de pool errado, ou a posição está em outra DEX.
* Se quiser abrir mão do resgate para sempre, use [queimar liquidez](burn-liquidity.md).
* No PumpSwap, com várias posições, use [remoção em lote](batch-remove-liquidity.md).

## Perguntas frequentes

### Q: Dá para ver quanto vou receber antes de remover?

**A:** A página mostra o pool e os dados do LP; a quantidade final sai da proporção do pool no momento da liquidação.

### Q: Além dos 0.005 SOL, pago algo mais?

**A:** A tarifa de rede e a taxa de prioridade da Solana, pagas pela carteira conectada.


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
