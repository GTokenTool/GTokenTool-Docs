---
description: "Maak met één token een stablecoinpool op PancakeSwap V3: kies de basisvaluta, vul de koers en het aantal in en de pool staat er in één on-chain stap."
---

# Een V3-stablepool aanmaken

**[Tool openen](https://www.gtokentool.com/nl/stableSwap?chainId=56)** <!-- tool-cta -->

De V3-stablepool van GTokenTool stort alleen je projecttoken en plaatst de liquiditeit tegen de koers die je invult in een nauw bereik aan de «projecttoken × stablecoin»-kant. De tool werkt met PancakeSwap V3, de fee tier staat vast op 0.01% en is bedoeld voor stablecoins en andere assets waarvan de prijs weinig schommelt.

De stablepool ondersteunt alleen **standaardtokens**; tokens met belasting of een ander mechanisme voeg je via V2 toe.

## Vereisten

1. Een computer of een telefoon.
2. Een BSC-wallet ([MetaMask installeren](../fu-zhu-xin-xi/metamask-installation.md)).
3. Het adres van het projecttoken waarmee je de pool maakt; het moet een standaardtokens zijn (geen belasting, geen overdrachtsmechanisme).
4. In je wallet: het projecttoken + 0.02 BNB servicekosten + gas.
5. Een basisvaluta: een stablecoin als USDT, USDC of DAI, zoals de lijst op de pagina toont.

## Stappen

### 1. Wallet verbinden en netwerk controleren

Ga naar [https://www.gtokentool.com/stableSwap?chainId=56](https://www.gtokentool.com/stableSwap?chainId=56), klik rechtsboven op «Wallet verbinden», kies een browserwallet (zoals Injected / MetaMask) en schakel over naar **BNB Chain**.

Na een geslaagde verbinding staat je walletadres rechtsboven.

<figure><img src="../.gitbook/assets/en-bz-stable-page.png" alt=""><figcaption><p>De pagina voor het aanmaken van een V3-stablepool</p></figcaption></figure>

<figure><img src="../.gitbook/assets/en-bz-stable-connect-modal.png" alt=""><figcaption><p>Wallet verbinden: kies een browserwallet en schakel naar BNB Chain</p></figcaption></figure>

### 2. Basisvaluta kiezen

«Kies beurs» staat vast op **PancakeSwap V3**; kies bij «Kies basisvaluta» USDT, USDC of DAI (zoals de lijst op de pagina toont).

De basisvaluta is de stablecoin aan de andere kant van de pool; de koers die je verder invult, rekent in die munt.

<figure><img src="../.gitbook/assets/en-bz-stable-base-asset.png" alt=""><figcaption><p>Beurs en basisvaluta kiezen</p></figcaption></figure>

### 3. Het adres van het projecttoken invoeren

Vul het contractadres van het projecttoken in bij «Tokenadres». Zodra het contract is uitgelezen, zie je daaronder «tokensymbool · decimalen» en je walletsaldo.

{% hint style="info" %}
De stablepool ondersteunt alleen standaardtokens. Voor tokens met belasting, kosten bij overdracht of een ander mechanisme maak je een V2-liquiditeitspool aan; gebruik daarvoor geen stablepool.
{% endhint %}

<figure><img src="../.gitbook/assets/en-bz-stable-token-address.png" alt=""><figcaption><p>Voer het adres van het projecttoken in en controleer symbool, decimalen en saldo</p></figcaption></figure>

### 4. Koers en aantal invullen

* **Koers**: `1 projecttoken = ? basisvaluta`. Vul je 1 in, dan is 1 projecttoken = 1 USDT.
* **Aantal voor de pool**: hoeveel projecttokens je in de pool stopt; met «Alles» wordt je huidige saldo ingevuld.

Met een fee van 0.01% plaatst de pagina de liquiditeit alleen aan de kant van het projecttoken: is dat token0, dan ligt het bereik boven de huidige prijs; is het token1, dan eronder. Controleer de volgorde van projecttoken en basisvaluta voordat je de koers invult, zodat het bereik niet de verkeerde kant op gaat.

<figure><img src="../.gitbook/assets/en-bz-stable-full-card.png" alt=""><figcaption><p>Basisvaluta kiezen, tokenadres, koers en aantal invullen</p></figcaption></figure>

### 5. Op «Nu liquiditeit toevoegen» klikken

Controleer «Servicekosten: 0.02 BNB» en het aantal, en klik op «Nu liquiditeit toevoegen».

De eerste keer dat je dit token gebruikt, moet je het goedkeuren voor de poolroute; je wallet vraagt dan twee keer om bevestiging: **goedkeuren** en **pool aanmaken**. Na een geslaagde transactie toont de pagina «Pool aangemaakt» en de transactiehash.

<figure><img src="../.gitbook/assets/en-bz-stable-pool-created.png" alt=""><figcaption><p>Pool aangemaakt: de transactiehash wordt getoond</p></figcaption></figure>

## Resultaat en belangrijke opmerkingen

* Na het aanmaken heb je een V3-positie waarvan de prijs in het nauwe bereik ligt dat je hebt ingesteld; de volgorde van projecttoken en stablecoin bepaalt de richting van het bereik.
* De stablepool ondersteunt alleen standaardtokens; tokens met belasting of een ander mechanisme horen in V2, forceer geen stablepool.
* Een verkeerde koers zet het bereik aan de andere kant van de huidige prijs; dan moet je de pool opheffen en opnieuw beginnen. Controleer richting en aantal nog een keer voor je verstuurt.
* De fee tier staat vast op 0.01%; zodra de prijs buiten het bereik loopt, verdien je geen transactiekosten meer. De pool is dus alleen geschikt voor assets met weinig prijsbeweging.
* De servicekosten zijn 0.02 BNB, plus gas voor goedkeuren en pool aanmaken; de regel «Servicekosten» op de pagina toont het actuele bedrag.

## Veelgestelde vragen (FAQ)

### Q: Wat is een V3-stablepool met één token?

**A:** Een pool met geconcentreerde liquiditeit op PancakeSwap V3 waarin je alleen de kant van je projecttoken stort en de liquiditeit in een nauw prijsbereik van het stablecoinpaar concentreert. Dat is kapitaalefficiënter dan V2 en de slippage is lager.

### Q: Is het alleen voor stablecoins?

**A:** De stablepool is bedoeld voor gekoppelde assets die dicht bij 1:1 handelen; voor tokens met veel volatiliteit zijn V2 of een gewone V3-pool met prijsbereik geschikter.

### Q: Heb ik twee tokens nodig om de pool te maken?

**A:** Nee. De pagina vraagt alleen je projecttoken; de andere kant wordt op basis van je koers berekend en de basisvaluta dient alleen als waardemaat en als tegenkant van het handelspaar.

### Q: Kan een token met belasting in een stablepool?

**A:** Nee. De stablepool ondersteunt alleen standaardtokens; voor tokens met belasting of een ander mechanisme maak je een V2-liquiditeitspool aan.

### Q: Wat betekent een koers van 1?

**A:** Dat 1 projecttoken = 1 basisvaluta. De koers bepaalt waar het liquiditeitsbereik ligt; vul je de verkeerde kant in, dan komt het bereik aan de andere kant van de huidige prijs te liggen en moet je opnieuw beginnen.

### Q: Wat kost het?

**A:** 0.02 BNB servicekosten voor het aanmaken, plus gas voor goedkeuren en aanmaken. De regel «Servicekosten» op de pagina toont het actuele bedrag.

## Volg GTokenTool

* **Telegram-community**: [Word lid van de officiële groep](https://t.me/gtokentool)
* **Twitter (X)**: [Volg ons voor het laatste nieuws](https://x.com/gtokentool)
* **Officiële documentatie**: [Bekijk de GitBook-documentatie](https://docs.gtokentool.com/)
* **Open source**: [Bezoek de GitHub-repository](https://github.com/GTokenTool/GTokenTool-Docs)
* **Videotutorials**: [Abonneer je op het YouTube-kanaal](https://www.youtube.com/@GTokenTool)

> **Risicowaarschuwing en disclaimer**
>
> GTokenTool behoudt zich het recht voor deze aankondiging op elk moment, naar eigen goeddunken en om welke reden dan ook te wijzigen of in te trekken, zonder voorafgaande kennisgeving.
>
> Bovenstaande informatie is uitsluitend bedoeld als algemene informatie. GTokenTool doet geen aanbeveling of garantie met betrekking tot virtuele activa, producten of acties op dit platform. De prijzen van virtuele activa schommelen sterk en het verhandelen ervan brengt grote risico's met zich mee. **Investeer verstandig.**
