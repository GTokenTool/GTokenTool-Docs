---
description: "De Raydium-ingang opent dezelfde set tools voor marktkapitalisatiebeheer, met Raydium AMM als standaard DEX."
---

# Volume bot voor Raydium

**[Tool openen](https://sol.gtokentool.com/nl/market/jupMarket?dex=0)** <!-- tool-cta -->

De Raydium-ingang opent dezelfde tool voor «marktkapitalisatiebeheer»; alleen staat links in de navigatie Raydium en rechts «Deze module · Raydium-zone», met Raydium AMM als standaard DEX. De paginatitel blijft «Marktkapitalisatiebeheer», en de vier modi, de walletlijst en het uitvoeringslog zijn gelijk aan de Jup-ingang. De volledige uitleg over handelsparen, modi en kosten staat in [Volume bot voor Jupiter](jup-volume-bot.md).



## Videodemo

{% embed url="https://youtu.be/y7C-xqEpGKQ" %}

## Vereisten

1. Een computer of telefoon met een Solana-wallet ([Phantom-wallet installeren](../auxiliary-tutorial/phantom-wallet-installation.md)).
2. Het adres van de doeltoken en de wallets die de transacties uitvoeren.
3. De geïmporteerde wallets hebben zelf SOL nodig voor de servicekosten van het platform, netwerkkosten en de gas-priority fee; bij aankopen hebben ze ook genoeg basistokens nodig.
4. De kosten zijn gelijk aan die van de Jup-ingang: **0.001 SOL** servicekosten per wallettransactie, met abonnement **0.0001 SOL**; daarnaast betaal je netwerkkosten, gas-priority fee, kosten van de handelslocatie en slippage.
5. Laat de pagina open staan zolang de bot draait.

## Stappen

### 1. Ga via de Raydium-ingang naar marktkapitalisatiebeheer

Open de Raydium-ingang: [https://sol.gtokentool.com/zh-CN/market/jupMarket?dex=0](https://sol.gtokentool.com/zh-CN/market/jupMarket?dex=0)

Controleer dat links in de navigatie Raydium staat en rechts «Deze module · Raydium-zone», en dat «DEX-keuze» standaard op Raydium AMM staat. Klik rechtsboven op **Connect** en controleer dat het netwerk **Solana Mainnet** is en de taal Chinees. Alle screenshots in dit artikel tonen de lege staat zonder verbonden wallet.

<figure><img src="../../.gitbook/assets/en-solmkt-raydium-enter.png" alt="Marktkapitalisatiebeheer via de Raydium-ingang, standaard DEX Raydium AMM"><figcaption><p>De paginatitel van de Raydium-ingang blijft marktkapitalisatiebeheer; de standaard DEX is Raydium AMM</p></figcaption></figure>

<figure><img src="../../.gitbook/assets/en-solmkt-raydium-token-pair.png" alt="Handelspaar, DEX-keuze staat standaard op Raydium AMM"><figcaption><p>Hetzelfde handelspaar-blok als bij de Jup-ingang, alleen staat de standaard DEX op Raydium AMM</p></figcaption></figure>

Op de pagina staan geen RaydiumV2, RaydiumV3 of een aparte besturing voor «pooltype». Wil je binnen de Raydium-familie van pool wisselen, kies dan in «DEX-keuze» voor Raydium AMM, Raydium CPMM of Raydium CLMM. De volledige lijst met 11 opties, en het verschil tussen «Raydium Auto» in de uitleg op de pagina en het dropdownmenu, staan in [Volume bot voor Jupiter](jup-volume-bot.md).

### 2. Kies het handelspaar, importeer wallets en stel de modus in

Net als in de hoofdtutorial: kies in «Handelspaar» de doeltoken en de basistoken, klik in «Walletlijst» op «Wallet importeren» en kies daarna pumpen, dumpen, volume draaien of anti-MEV-volume. De tip onder «Belangrijk voor gebruik» geldt hier ook: zet de slippage niet te hoog en koop niet te snel; heeft een token meerdere pools, kies dan de bijbehorende DEX.

### 3. Klik op «Start» en laat de pagina open staan

De knoppen in «Uitvoeringslog» zijn dezelfde: «Start», «Stop», «Log wissen» en «Liquiditeitspool opzoeken», met rechts «Kosten: 0.001 SOL». Laat de pagina open staan nadat je op «Start» hebt geklikt en klik op «Stop» als je wilt stoppen. Dit artikel bevat geen screenshot van een resultaat en er is niet op «Liquiditeitspool opzoeken» of «Alles verkopen» geklikt.

<figure><img src="../../.gitbook/assets/en-solmkt-raydium-logs.png" alt="Uitvoeringslog: Start, Stop, kosten 0.001 SOL"><figcaption><p>Het uitvoeringslog van de Raydium-ingang is gelijk aan dat van de Jup-ingang; de kosten zijn 0.001 SOL</p></figcaption></figure>

## Resultaat en belangrijke opmerkingen

* Dit is de Raydium-ingang van dezelfde tool voor «marktkapitalisatiebeheer», geen ander product. De standaard DEX is Raydium AMM, niet PumpFun AMM.
* Op de pagina staan geen RaydiumV2, RaydiumV3 of een aparte besturing voor «pooltype».
* Per wallettransactie betaal je **0.001 SOL** servicekosten, met abonnement **0.0001 SOL**; daarnaast netwerkkosten, gas-priority fee, kosten van de handelslocatie en slippage.
* Laat de pagina open staan zolang de bot draait. Elke transactie is een echte on-chain transactie.

## Veelgestelde vragen

### Q: Waar wijst het oude adres marketManagement nu naartoe?

**A:** `https://sol.gtokentool.com/zh-CN/market/marketManagement` verwijst door naar de Jup-ingang `https://sol.gtokentool.com/zh-CN/market/jupMarket`. Wil je via de Raydium-ingang binnenkomen met Raydium AMM standaard geselecteerd, gebruik dan `https://sol.gtokentool.com/zh-CN/market/jupMarket?dex=0`.

### Q: Kan ik nog Raydium V2 of V3 kiezen?

**A:** Op de huidige pagina staan geen RaydiumV2, RaydiumV3 of een aparte besturing voor «pooltype». Kies in «DEX-keuze» direct Raydium AMM, Raydium CPMM of Raydium CLMM.

### Q: Zijn de kosten en modi hetzelfde als in de Jup-tutorial?

**A:** Ja. De vier modi, de walletlijst, het uitvoeringslog en de kosten staan allemaal op dezelfde pagina. De volledige stappen staan in [Volume bot voor Jupiter](jup-volume-bot.md).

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
