---
description: "Kies Bonk in de DEX-keuze op de pagina marktkapitalisatiebeheer. Er is geen aparte Letsbonk-interface."
hidden: true
---

# Jup volume bot voor Letsbonk-tokens

**[Tool openen](https://sol.gtokentool.com/nl/market/jupMarket)** <!-- tool-cta -->

Handelt je token op de Bonk-locatie, dan gebruik je nog steeds dezelfde pagina «Marktkapitalisatiebeheer». Kies in «DEX-keuze» gewoon «Bonk». Het huidige dropdownmenu bevat geen Letsbonk of LetsBonk en er is geen aparte Letsbonk-interface.

De volledige stappen (handelspaar kiezen, wallets importeren, de vier modi, kosten en uitvoeringslog) staan in [Volume bot voor Jupiter](jup-volume-bot.md). Dit artikel laat alleen zien hoe je bij Bonk uitkomt.

## Videodemo

{% embed url="https://youtu.be/uO_NzeIGos8" %}

## Vereisten

1. Een computer of telefoon met een Solana-wallet ([Phantom-wallet installeren](../auxiliary-tutorial/phantom-wallet-installation.md)).
2. Het adres van de doeltoken en de wallets die de transacties uitvoeren. Controleer dat de pool van dat token op Bonk staat.
3. De kosten zijn gelijk aan de andere opties van marktkapitalisatiebeheer: **0.001 SOL** servicekosten per wallettransactie, met abonnement **0.0001 SOL**; daarnaast netwerkkosten, gas-priority fee, kosten van de handelslocatie en slippage.
4. Laat de pagina open staan zolang de bot draait.

## Stappen

### 1. Open de pagina marktkapitalisatiebeheer

Open [https://sol.gtokentool.com/zh-CN/market/jupMarket](https://sol.gtokentool.com/zh-CN/market/jupMarket). Links in de navigatie staat «Marktkapitalisatie» en de standaard DEX is PumpFun AMM. Je kunt ook via de [Raydium-ingang](raydium-volume-bot.md) binnenkomen. Klik rechtsboven op **Connect** en controleer dat het netwerk **Solana Mainnet** is. Alle screenshots in dit artikel tonen de lege staat zonder verbonden wallet.

<figure><img src="../../.gitbook/assets/en-solmkt-jup-enter.png" alt="Pagina marktkapitalisatiebeheer, standaard DEX PumpFun AMM"><figcaption><p>Open de pagina marktkapitalisatiebeheer. Dit is geen aparte Letsbonk-interface</p></figcaption></figure>

### 2. Kies «Bonk» in «DEX-keuze»

Open in «Handelspaar» de «DEX-keuze». Het dropdownmenu heeft 11 opties, met «Bonk» erin maar zonder Letsbonk of LetsBonk. De volledige lijst is: Raydium AMM, Raydium CPMM, Raydium CLMM, Bonk, PUMP, PumpFun AMM, BoopFun, Moonit, Meteora, Orca, Believe.

Heb je «Bonk» gekozen, kies dan de doeltoken en de basistoken, klik in «Walletlijst» op «Wallet importeren» en stel pumpen, dumpen, volume draaien of anti-MEV-volume in. Deze stappen zijn gelijk aan de hoofdtutorial en worden hier niet herhaald.

<figure><img src="../../.gitbook/assets/en-solmkt-jup-dex-list-a.png" alt="Bonk staat in het DEX-dropdownmenu"><figcaption><p>Kies «Bonk» in de DEX-keuze. De naam Letsbonk staat niet in het menu</p></figcaption></figure>

### 3. Start met de gebruikelijke stappen van marktkapitalisatiebeheer

Loop de parameters na, klik in «Uitvoeringslog» op «Start» en laat de pagina open staan. Een voorbeeld van pumpen staat in [Volume bot voor Jupiter](jup-volume-bot.md), anti-MEV-volume in [Anti-MEV-volume draaien](pump.fun-market-cap-anti-pinch-brush-amount.md) en dumpen met meerdere threads in [Snel dumpen met meerdere threads](market-cap-multi-threaded-rapid-market-dumping.md).

## Resultaat en belangrijke opmerkingen

* Bonk is alleen een optie in «DEX-keuze» op dezelfde pagina, geen apart Letsbonk-product en geen aparte interface.
* Per wallettransactie betaal je **0.001 SOL** servicekosten, met abonnement **0.0001 SOL**; daarnaast netwerkkosten, gas-priority fee, kosten van de handelslocatie en slippage.
* Heeft een token meerdere pools, kies dan de bijbehorende DEX. Een verkeerde locatie kan tot mislukte transacties of verlies leiden.
* Laat de pagina open staan zolang de bot draait. Elke transactie is een echte on-chain transactie.

## Veelgestelde vragen

### Q: Bestaat er nog een DEX die Letsbonk heet?

**A:** In het dropdownmenu van «DEX-keuze» heet de optie «Bonk»; er is geen Letsbonk of LetsBonk. Kies op basis van de menulabels.

### Q: Veranderen de modi en kosten als ik Bonk kies?

**A:** Nee, er is geen aparte set parameters. De vier modi, de walletlijst, het uitvoeringslog en de kosten zijn gelijk aan die bij de andere DEX-opties; zie [Volume bot voor Jupiter](jup-volume-bot.md).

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
