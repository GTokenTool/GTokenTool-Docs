---
description: "Koop pump.fun-tokens met meerdere geïmporteerde wallets in hetzelfde Jito-bundle."
---

# Pump: kopen in één klik

**[Tool openen](https://sol.gtokentool.com/nl/pump/pumpBuy)** <!-- tool-cta -->

“Batchaankoop met geïmporteerde wallets” laat meerdere wallets via routing samen kopen in hetzelfde Jito-bundle. Volgens de uitleg op de pagina kunnen op de Pump bonding curve en PumpSwap ongeveer **10** wallets mee en op Raydium ongeveer **15**; de servicekosten zijn **0.005 SOL per wallet** (abonnement 0.001 SOL) en worden samen met de Jito-tip door de **eerste geïmporteerde wallet** betaald; de slippage staat vast op 100%.

## Videotutorial

{% embed url="https://youtu.be/XoTYUGJOiRI" %}

## Vereisten

1. Een Solana-wallet ([Phantom-wallet installeren](../auxiliary-tutorial/phantom-wallet-installation.md)) op **Solana Mainnet**.
2. Het adres van het token dat je wilt kopen en de geïmporteerde wallets waarmee je koopt.
3. Reserveer per wallet volgens de gids op de pagina: het aankoopbedrag × 1.01 plus ongeveer 0.007 SOL aan netwerkkosten (gas); de eerste geïmporteerde wallet moet ook de totale servicekosten en de Jito-tip dekken.
4. **Kosten (wat de pagina op dat moment toont, is bepalend)**: de kosten staan op **0.005 SOL**; de Jito-tip is standaard **0.0001** / snel **0.0003** / extreem snel **0.0008** SOL.

## Stappen

### 1. De pagina voor batchaankoop openen

Open: [https://sol.gtokentool.com/zh-CN/pump/pumpBuy](https://sol.gtokentool.com/zh-CN/pump/pumpBuy)

De paginatitel is “Batchaankoop met geïmporteerde wallets”. Klik op **Connect** om je wallet te verbinden.

<figure><img src="../../.gitbook/assets/en-solpump-pump-buy-01-full.png" alt="Volledige pagina batchaankoop met geïmporteerde wallets zonder walletverbinding"><figcaption><p>De hele pagina zonder verbinding: te kopen token, walletlijst en versnellingstip</p></figcaption></figure>

### 2. Het te kopen token invullen

Vul bij “01 Te kopen token” het token in of kies het, volgens “Kies of voer een tokenadres in”.

<figure><img src="../../.gitbook/assets/en-solpump-pump-buy-02-token.png" alt="Leeg invoerveld voor het te kopen token"><figcaption><p>Kies of voer het adres in van het token dat je wilt kopen</p></figcaption></figure>

### 3. (Optioneel) kopen naar een opgegeven adres

De plaatsaanduiding bij “Token kopen naar een opgegeven adres (optioneel)” legt uit: de gekochte TOKEN gaat naar het opgegeven adres; laat je het leeg, dan wordt er gekocht voor het bijbehorende account. Je kunt de knop “Huidige wallet” gebruiken (volgens de aanwijzing op de pagina).

<figure><img src="../../.gitbook/assets/en-solpump-pump-buy-03-recv-optional.png" alt="Optioneel veld voor het adres waar de tokens naartoe gaan"><figcaption><p>Vul optioneel een ontvangstadres in; laat je het leeg, dan gaat de aankoop naar het bijbehorende geïmporteerde account</p></figcaption></figure>

### 4. Wallets importeren en het aankoopbedrag invullen

Klik in “02 Walletlijst” op “Wallets importeren”. De lege lijst meldt: er zijn nog geen wallets geïmporteerd, klik op “Wallets importeren” om ze toe te voegen. De tabel heeft de kolommen #, adres, SOL-saldo, aankoopbedrag en actie. Het totalenblok toont het aantal adressen, het SOL-saldo en het totaal aan te kopen tokens.

{% hint style="warning" %}
Privésleutels worden alleen lokaal gebruikt om te ondertekenen. Stuur je privésleutel nooit naar anderen. Na het importeren kun je met “Wallets verversen” de saldi controleren en daarna per regel het aankoopbedrag invullen.
{% endhint %}

<figure><img src="../../.gitbook/assets/en-solpump-pump-buy-04-wallets-empty.png" alt="Lege walletlijst voor batchaankoop"><figcaption><p>Vul na het importeren het aankoopbedrag per regel in; zonder import is de lijst leeg</p></figcaption></figure>

### 5. De Jito-tip instellen en versturen

Kies bij “03 Versnellingstip” standaard, snel, extreem snel of een eigen tip. Zonder verbinding is de knop **Connect**; na het verbinden en controleren van het totaal aantal te kopen tokens verstuur je met de knop op de pagina en bevestig je in je wallet. Komt het bundle niet on-chain, dan worden er volgens de gids geen servicekosten en tip gerekend (deze tutorial laat geen schermafbeelding van een geslaagde hash zien).

<figure><img src="../../.gitbook/assets/en-solpump-pump-buy-05-tip-fee.png" alt="Versnellingstip en kosten van 0.005 SOL"><figcaption><p>Kies een tipniveau; de kosten staan op 0.005 SOL</p></figcaption></figure>

## Resultaat en aandachtspunten

* Alle aankopen gaan als één Jito-bundle de deur uit: alles of niets.
* De eerste geïmporteerde wallet moet de servicekosten × het aantal wallets, de Jito-tip en de eventuele huur van tokenaccounts voor het opgegeven ontvangstadres dekken.
* De aankoopbedragen per wallet mogen verschillen; met een lege regel kun je meestal niet versturen.
* De pagina bepaalt automatisch of het token nog op de bonding curve zit of al op PumpSwap staat; tokens die midden in een migratie zitten, kun je mogelijk niet kopen.

## Veelgestelde vragen (FAQ)

### Q: Hoeveel SOL moet elke wallet klaar hebben?

**A:** Volgens de gids op de pagina: minstens het bedrag per regel × 1.01 plus 0.007 SOL aan netwerkkosten (gas). De eerste geïmporteerde wallet betaalt daarnaast de servicekosten en de Jito-tip.

### Q: Moeten alle wallets hetzelfde bedrag kopen?

**A:** Nee. Elk geïmporteerd adres heeft een eigen veld voor het aankoopbedrag.

### Q: Hoeveel wallets kunnen er maximaal mee?

**A:** Volgens de uitleg en de gids: 10 op de Pump bonding curve en PumpSwap; 15 op Raydium. Wat de pagina op dat moment zegt, is bepalend.

### Q: Worden er bij een mislukt bundle toch servicekosten en tip gerekend?

**A:** Volgens de uitleg op de pagina zitten servicekosten en tip in de gebundelde transactie; komt het bundle niet on-chain, dan worden ze niet afgeschreven. Alleen transacties die echt on-chain komen, betalen hun eigen netwerkkosten.

## Verbind met GTokenTool <a href="#lian-jie-gtokentool" id="lian-jie-gtokentool"></a>

* **Telegram-community**: [Word lid van de officiële groep](https://t.me/gtokentool)
* **Twitter (X)**: [Volg de laatste updates](https://x.com/gtokentool)
* **Officiële documentatie**: [Lees de GitBook-docs](https://docs.gtokentool.com/)
* **Open source**: [Bezoek de GitHub-repository](https://github.com/Gtokentool/docs/blob/master/SUMMARY.md)
* **Videotutorials**: [Abonneer je op het YouTube-kanaal](https://www.youtube.com/@GTokenTool)

> **Risicowaarschuwing en disclaimer**
>
> GTokenTool behoudt zich het recht voor deze kennisgeving op elk moment, om welke reden dan ook en naar eigen goeddunken te wijzigen, aan te passen of in te trekken, zonder voorafgaande kennisgeving.
>
> Bovenstaande informatie is alleen bedoeld als algemene informatie. GTokenTool doet geen aanbevelingen en geeft geen garanties met betrekking tot virtuele activa, producten of promoties op dit platform. De prijzen van virtuele activa schommelen sterk en beleggen of handelen in virtuele activa brengt grote risico's met zich mee. **Investeer voorzichtig.**
