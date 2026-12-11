---
description: Converta SOL e WSOL entre si na proporção 1:1; a página indica grátis por tempo limitado, e o desembrulho é sempre total.
---

# Troca de WSOL

A ferramenta de **troca de WSOL** do GTokenTool converte SOL nativo em Wrapped SOL (WSOL) e vice-versa, na proporção **1 SOL = 1 WSOL**, sem passar por AMM e sem slippage. Útil quando você precisa de WSOL para DeFi, market making ou operações em lote.

A taxa aparece na página como **grátis por tempo limitado** (sem taxa de serviço). Na primeira vez que você embrulha SOL em WSOL, a conta de token WSOL é criada e cerca de **0.00204 SOL** ficam travados como aluguel; o valor volta quando você desembrulha e fecha a conta. Por limitação do mecanismo, **WSOL → SOL só funciona no valor total**.

## Antes de começar

1. Uma carteira Solana ([Instalar carteira Phantom](https://docs.gtokentool.com/solana/auxiliary-tutorial/phantom-wallet-installation)).
2. Para embrulhar, SOL suficiente (o valor a embrulhar + aluguel + tarifa de rede); para desembrulhar, WSOL na carteira.
3. Rede **Solana Mainnet**. As capturas podem mostrar “Connect” sem conexão real; conecte e escolha a mainnet.

## Passo a passo

### 1. Abra a troca de WSOL e conecte a carteira

Abra a página: [https://sol.gtokentool.com/zh-CN/walletManagement/WSOL](https://sol.gtokentool.com/zh-CN/walletManagement/WSOL)

A direção padrão é **SOL → WSOL**.

<figure><img src="../../.gitbook/assets/en-solwal-wsol-top.png" alt="Formulário de embrulho de WSOL"><figcaption><p>Direção de embrulho: SOL em cima, WSOL embaixo</p></figcaption></figure>

### 2. Informe o valor e confirme o embrulho

Digite o valor ou use **25% / 50% / 75% / MAX**. Confira a taxa de 1:1, clique em conectar/confirmar e assine na carteira.

<figure><img src="../../.gitbook/assets/en-solwal-wsol-bottom.png" alt="Confirmar o embrulho"><figcaption><p>1 SOL = 1 WSOL; assine depois de confirmar</p></figcaption></figure>

### 3. Mude para desembrulho (WSOL → SOL)

Clique na seta “trocar” do meio para inverter para WSOL → SOL. Os botões de porcentagem desaparecem e a página lembra: trocar WSOL por SOL só funciona no valor total.

<figure><img src="../../.gitbook/assets/en-solwal-wsol-unwrap.png" alt="Direção de desembrulho de WSOL"><figcaption><p>Inverter para WSOL → SOL (somente total)</p></figcaption></figure>

{% hint style="warning" %}
O desembrulho é sempre total. Se quiser usar só parte do WSOL, resolva em outra ferramenta antes, ou embrulhe apenas a quantidade necessária.
{% endhint %}

### 4. Confirme o desembrulho

Confirme e assine. Quando o desembrulho dá certo e a conta WSOL é fechada, o aluguel travado volta para a carteira.

## Resultado e cuidados

* O saldo de SOL/WSOL muda como esperado e pode ser conferido no [Solscan](https://solscan.io).
* A taxa é a que a página mostra (“grátis por tempo limitado”); a tarifa de rede continua sendo cobrada on-chain.
* O aluguel de cerca de 0.00204 SOL do primeiro embrulho volta quando a conta WSOL é fechada (desembrulho total).

## Perguntas frequentes

### Q: Tem slippage?

**A:** Não. É embrulho/desembrulho 1:1, sem passar por AMM.

### Q: Por que não posso desembrulhar só uma parte?

**A:** É uma limitação do mecanismo das contas WSOL; a página exige a conversão total.

### Q: Por que meu SOL diminuiu um pouco ao embrulhar?

**A:** Além do valor embrulhado, a primeira criação da conta WSOL consome cerca de 0.00204 SOL de aluguel, mais a tarifa de rede.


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
