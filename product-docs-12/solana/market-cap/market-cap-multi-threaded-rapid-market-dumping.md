---
description: "De modus «dumpen» op de pagina marktkapitalisatiebeheer, plus meerdere threads in de geavanceerde instellingen."
---

# Snel dumpen met meerdere threads

**[Tool openen](https://sol.gtokentool.com/nl/market/jupMarket)** <!-- tool-cta -->

«Dumpen» is een uitvoeringsmodus op de pagina «Marktkapitalisatiebeheer»; «meerdere threads» is een optie in de «geavanceerde instellingen» van die modus. Het zijn geen aparte tools. De stappen voor het kiezen van een handelspaar, het importeren van wallets en het bekijken van het log staan in [Volume bot voor Jupiter](jup-volume-bot.md). Je kunt ook via de [Raydium-ingang](raydium-volume-bot.md) binnenkomen en daar «Dumpen» kiezen.

## Vereisten

1. Een computer of telefoon met een Solana-wallet ([Phantom-wallet installeren](../auxiliary-tutorial/phantom-wallet-installation.md)).
2. Kies eerst volgens de hoofdtutorial de doeltoken, de basistoken en de DEX, en importeer je wallets. Dumpen is een verkoopactie: je wallets hebben genoeg doeltokens nodig, plus SOL voor de kosten.
3. De kosten zijn gelijk aan de andere modi van marktkapitalisatiebeheer: **0.001 SOL** servicekosten per wallettransactie, met abonnement **0.0001 SOL**; daarnaast netwerkkosten, gas-priority fee, kosten van de handelslocatie en slippage.
4. Laat de pagina open staan zolang de bot draait.
5. «Alles verkopen» in de «Walletlijst» is een andere knop, die de doeltoken in de geselecteerde wallets verkoopt. Dit artikel gaat over de modus «Dumpen»; er is niet op «Alles verkopen» geklikt.

## Stappen

### 1. Open marktkapitalisatiebeheer en kies token en wallets

Open [https://sol.gtokentool.com/zh-CN/market/jupMarket](https://sol.gtokentool.com/zh-CN/market/jupMarket) of gebruik de [Raydium-ingang](https://sol.gtokentool.com/zh-CN/market/jupMarket?dex=0). Klik rechtsboven op **Connect** en controleer dat het netwerk **Solana Mainnet** is. Alle screenshots in dit artikel tonen de lege staat zonder verbonden wallet.

Kies in «Handelspaar» de doeltoken en de basistoken, kies in «DEX-keuze» de juiste pool en klik in «Walletlijst» op «Wallet importeren». De volledige stappen staan in [Volume bot voor Jupiter](jup-volume-bot.md).

### 2. Kies «Dumpen» en stel het bedrag in

Kies in «Modus» voor «Dumpen». Het standaardbedrag staat op «Vast» 1000, in de screenshot zonder SOL erachter; je kunt ook «Alles», «Willekeurig» of «Willekeurig percentage» kiezen. Vul in wat je wilt verkopen en zie 1000 niet als een standaardverkoopvolume dat voor elk token klopt.

Er is hier geen veld «Doelprijs», en ook geen RaydiumV2, RaydiumV3 of een aparte besturing voor «pooltype».

Het uitvoeringsinterval (seconden) staat standaard op 0 tot 1, de slippage (%) op 10 en GAS op «Standaard» met de waarde 500000. De geavanceerde instellingen staan standaard uit: meerdere threads, meerdere tokens tegelijk en aantal rondes. De uitleg van de geavanceerde instellingen luidt: «Alle optionele functies staan hier bij elkaar, standaard ingeklapt; laat ze met rust als je ze niet nodig hebt.»

<figure><img src="../../.gitbook/assets/en-solmkt-raydium-dump.png" alt="Standaardparameters van de modus dumpen, meerdere threads uit"><figcaption><p>Kies «Dumpen». Het standaardbedrag is vast 1000; meerdere threads staan standaard uit</p></figcaption></figure>

### 3. Zet «meerdere threads» aan als je gelijktijdig meerdere transacties wilt sturen

Zet je «meerdere threads» aan, dan verschijnt in de geavanceerde instellingen «1 item ingeschakeld». Er komen twee velden bij: «Meerdere threads (meerdere transacties tegelijk)», standaard 4, en «Interval tussen taken (seconden)», standaard 3 tot 4. De uitleg op de pagina zegt: met meerdere threads pakt elke worker willekeurig wallets en voert die met een willekeurig interval uit.

Heb je niet gelijktijdig meerdere transacties nodig, laat «meerdere threads» dan uit.

<figure><img src="../../.gitbook/assets/en-solmkt-raydium-multithread.png" alt="Meerdere threads aan in de modus dumpen, standaard 4, interval 3 tot 4 seconden"><figcaption><p>Na het aanzetten van «meerdere threads» staat er 1 item ingeschakeld, standaard 4 transacties tegelijk, met een interval van 3 tot 4 seconden</p></figcaption></figure>

### 4. Klik op «Start» en laat de pagina open staan

Klik in «Uitvoeringslog» op «Start» en klik op «Stop» als je wilt stoppen. Zonder gekozen token kan «Huidige prijs» als $ NaN verschijnen. Rechts staat «Kosten: 0.001 SOL». Laat de pagina open staan zolang de bot draait. Dit artikel bevat geen screenshot van een resultaat.

<figure><img src="../../.gitbook/assets/en-solmkt-raydium-logs.png" alt="Uitvoeringslog: Start, Stop, kosten 0.001 SOL"><figcaption><p>Klik op «Start». De kosten zijn 0.001 SOL</p></figcaption></figure>

## Resultaat en belangrijke opmerkingen

* «Dumpen» en «meerdere threads» staan op dezelfde pagina «Marktkapitalisatiebeheer»; het zijn geen aparte tools.
* De huidige modus dumpen heeft geen veld «Doelprijs», en ook geen RaydiumV2, RaydiumV3 of een aparte besturing voor «pooltype».
* Per wallettransactie betaal je **0.001 SOL** servicekosten, met abonnement **0.0001 SOL**; daarnaast netwerkkosten, gas-priority fee, kosten van de handelslocatie en slippage.
* Laat de pagina open staan zolang de bot draait. Sluit je het tabblad, dan is er geen server die de orders doorzet.
* Elke transactie is een echte on-chain transactie. Controleer voor het starten het verkoopbedrag, de slippage en je walletsaldi.

## Veelgestelde vragen

### Q: In welke eenheid is het standaardbedrag 1000 bij dumpen?

**A:** Op dit moment staat het standaard op «Vast» 1000, en in de screenshot heeft dat invoerveld geen SOL erachter. Vul zelf in wat je wilt verkopen en zie 1000 niet als een standaardwaarde die voor elk token klopt. Je kunt ook «Alles», «Willekeurig» of «Willekeurig percentage» kiezen.

### Q: Wat is de standaardwaarde voor meerdere threads?

**A:** Na het aanzetten van «meerdere threads» staat «Meerdere threads (meerdere transacties tegelijk)» standaard op 4 en «Interval tussen taken (seconden)» op 3 tot 4. Heb je niet gelijktijdig meerdere transacties nodig, laat de optie dan uit.

### Q: Zijn «alles verkopen» en «dumpen» hetzelfde?

**A:** Nee. «Alles verkopen» is een knop in de «Walletlijst» die de doeltoken in de geselecteerde wallets verkoopt. «Dumpen» is een uitvoeringsmodus in «Modus», waarin je een bedrag en interval instelt en zo nodig meerdere threads aanzet.

### Q: Wat kost het, en wat gebeurt er als ik de pagina sluit?

**A:** Per wallettransactie betaal je **0.001 SOL** servicekosten, met abonnement **0.0001 SOL**, plus netwerkkosten, priority fee, kosten van de handelslocatie en slippage. Verlaat je de pagina, dan stopt de taak en is er geen server die de orders doorzet.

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
