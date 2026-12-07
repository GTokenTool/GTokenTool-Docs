---
description: Adicione liquidez a um pool Uniswap V2.
icon: droplet
---

# Adicionar liquidez no Uniswap

O Uniswap é a exchange descentralizada mais usada no Ethereum. Abaixo estão os passos padrão para adicionar liquidez V2. As capturas desta página mostram a interface do Uniswap em português (pt-PT); foram feitas sem ligar uma carteira e sem assinar ou enviar transações.

## Passos para adicionar liquidez no Uniswap

### **1. Abra a página de criar posição do Uniswap e clique em Começar no canto superior direito**

Abra a página de adicionar liquidez do Uniswap: [Uniswap](https://app.uniswap.org/positions/create/v2)

![connect](.gitbook/assets/uniswap-connect-pt.png)

O botão no canto superior direito é **Começar**.

![wallet](.gitbook/assets/uniswap-wallet-picker-pt.png)

O título do painel é **Ligar uma carteira**.

### **2. Escolha Posição v2 (versão anterior, mais simples)**

![v2](.gitbook/assets/uniswap-v2-create-pt.png)

O ecrã mostra criar pool e **Posição v2**.

### **3. Introduza os endereços do par**

![pair](.gitbook/assets/uniswap-pair-pt.png)

**Selecionar par** (ETH selecionado; o segundo token ainda mostra **Escolher token**).

### **4. Introduza as quantidades a depositar**

![amounts](.gitbook/assets/uniswap-amounts-pt.png)

Exemplo de depósito (100 USDC / 0,067174930171934817 ETH).

### **5. Depois de introduzir as quantidades, o botão principal é Ligar carteira**

Sem uma carteira ligada, Review e Create não aparecem. Depois de ligar a carteira, reveja a posição e confirme na carteira.

![review](.gitbook/assets/uniswap-review-pt.png)

Depois de introduzir as quantidades, o botão principal é **Ligar carteira** (não há ecrã Review/Create sem carteira).

## Perguntas frequentes

### **Q: What happens to my assets after I add liquidity?**

**A:** You receive LP tokens and earn a share of the trading fees on that pair (typically 0.3%). Fees accrue in the pool and are included when you withdraw.

### **Q: Why is the add-liquidity button greyed out?**

**A:** Common causes:

* The wallet is not connected (for example, MetaMask).
* The token balance is too low.
* The contract has not been approved to spend the tokens.
* The amount is 0 or invalid.

### **Q: Why did I receive fewer tokens than I deposited when I withdrew?**

**A:** Impermanent loss or price movement can change the ratio. If one token has risen sharply, you typically withdraw more of the token that lagged and less of the token that outperformed.

### **Q: Can I exit at any time after adding liquidity?**

**A:** Yes, but you will pay gas. You withdraw both tokens at the current pool ratio (including any accrued fees).

### **Q: Why does one token in the pair show “-”?**

**A:** It may be a new token or a pool with little liquidity. Be careful — pools like this can be very risky.

## Ligar ao GTokenTool

* **Telegram**: [https://t.me/gtokentool](https://t.me/gtokentool)
* **Twitter (X)**: [https://x.com/gtokentool](https://x.com/gtokentool)
* **Docs**: [https://docs.gtokentool.com/pt](https://docs.gtokentool.com/pt)
* **GitHub**: [https://github.com/Gtokentool/docs/blob/master/SUMMARY.md](https://github.com/Gtokentool/docs/blob/master/SUMMARY.md)
* **YouTube**: [https://www.youtube.com/@GTokenTool](https://www.youtube.com/@GTokenTool)

> **Aviso de risco e isenção de responsabilidade**
>
> A GTokenTool pode modificar, alterar ou retirar este aviso a qualquer momento, a seu exclusivo critério e por qualquer motivo, sem aviso prévio.
>
> As informações acima são apenas de referência. A GTokenTool não recomenda nem garante qualquer ativo virtual, produto ou promoção nesta plataforma. Os preços dos ativos virtuais são muito voláteis; negociá-los envolve risco significativo. **Invista com cuidado.**
