---
description: Voeg liquiditeit toe aan een Uniswap V2-pool.
icon: droplet
---

# Liquiditeit toevoegen op Uniswap

Uniswap is de meest gebruikte gedecentraliseerde exchange op Ethereum. Hieronder staan de standaardstappen om V2-liquiditeit toe te voegen. De schermafbeeldingen op deze pagina tonen de Nederlandse Uniswap-interface (nl-NL); ze zijn gemaakt zonder een wallet te verbinden en zonder transacties te ondertekenen of te versturen.

## Stappen om liquiditeit toe te voegen op Uniswap

### **1. Open de Uniswap-pagina voor een nieuwe positie en klik rechtsboven op Aan de slag**

Open de Uniswap-pagina voor liquiditeit toevoegen: [Uniswap](https://app.uniswap.org/positions/create/v2)

![connect](.gitbook/assets/uniswap-connect-nl.png)

De knop rechtsboven is **Aan de slag**.

![wallet](.gitbook/assets/uniswap-wallet-picker-nl.png)

De paneltitel is **Een wallet verbinden**.

### **2. Kies v2-positie (oudere versie, eenvoudiger)**

![v2](.gitbook/assets/uniswap-v2-create-nl.png)

Het scherm toont pool aanmaken en **v2-positie**.

### **3. Voer de tokenpaaradressen in**

![pair](.gitbook/assets/uniswap-pair-nl.png)

**Paar selecteren** (ETH geselecteerd; het tweede token toont nog **Token kiezen**).

### **4. Voer de te storten bedragen in**

![amounts](.gitbook/assets/uniswap-amounts-nl.png)

Voorbeeldbedragen (100 USDC / 0,067146936487803076 ETH).

### **5. Na het invoeren van bedragen is de primaire knop Wallet verbinden**

Zonder verbonden wallet verschijnen Review en Create niet. Verbind eerst een wallet, bekijk de positie en bevestig in de wallet.

![review](.gitbook/assets/uniswap-review-nl.png)

Na het invoeren van bedragen is de primaire knop **Wallet verbinden** (geen Review/Create-scherm zonder wallet).

## Veelgestelde vragen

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

## Verbinden met GTokenTool

* **Telegram**: [https://t.me/gtokentool](https://t.me/gtokentool)
* **Twitter (X)**: [https://x.com/gtokentool](https://x.com/gtokentool)
* **Docs**: [https://docs.gtokentool.com/nl](https://docs.gtokentool.com/nl)
* **GitHub**: [https://github.com/Gtokentool/docs/blob/master/SUMMARY.md](https://github.com/Gtokentool/docs/blob/master/SUMMARY.md)
* **YouTube**: [https://www.youtube.com/@GTokenTool](https://www.youtube.com/@GTokenTool)

> **Risicowaarschuwing en disclaimer**
>
> GTokenTool kan deze mededeling te allen tijde wijzigen, aanpassen of intrekken, naar eigen goeddunken en om welke reden dan ook, zonder voorafgaande kennisgeving.
>
> Bovenstaande informatie is alleen ter referentie. GTokenTool beveelt of garandeert geen virtuele activa, producten of acties op dit platform. Prijzen van virtuele activa zijn sterk volatiel; handelen brengt aanzienlijk risico met zich mee. **Investeer voorzichtig.**
