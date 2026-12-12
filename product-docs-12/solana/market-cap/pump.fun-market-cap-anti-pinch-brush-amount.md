---
description: "Uitleg van de modus «anti-MEV-volume» op de pagina marktkapitalisatiebeheer, inclusief token als vergoeding en flash loan."
---

# Anti-MEV-volume draaien

**[Tool openen](https://sol.gtokentool.com/nl/market/jupMarket)** <!-- tool-cta -->

«Anti-MEV-volume» is een uitvoeringsmodus op de pagina «Marktkapitalisatiebeheer», geen aparte URL. De stappen voor het kiezen van een handelspaar, het importeren van wallets, het instellen van het uitvoeringsinterval en het bekijken van het log zijn gelijk aan die in [Volume bot voor Jupiter](jup-volume-bot.md). Dit artikel behandelt alleen de extra velden van deze modus.

Je komt binnen via de Jup-ingang [https://sol.gtokentool.com/zh-CN/market/jupMarket](https://sol.gtokentool.com/zh-CN/market/jupMarket) of de [Raydium-ingang](raydium-volume-bot.md) en kiest daarna in «Modus» voor «Anti-MEV-volume».

## Videodemo

{% embed url="https://youtu.be/uO_NzeIGos8" %}

## Vereisten

1. Een computer of telefoon met een Solana-wallet ([Phantom-wallet installeren](../auxiliary-tutorial/phantom-wallet-installation.md)).
2. Kies eerst volgens [Volume bot voor Jupiter](jup-volume-bot.md) de doeltoken, de basistoken en de DEX, en importeer je wallets.
3. De geïmporteerde wallets hebben zelf SOL nodig voor de servicekosten van het platform, netwerkkosten en de gas-priority fee; bij aankopen hebben ze ook genoeg basistokens nodig.
4. De kosten zijn gelijk aan de andere modi van marktkapitalisatiebeheer: **0.001 SOL** servicekosten per wallettransactie, met abonnement **0.0001 SOL**; daarnaast netwerkkosten, gas-priority fee, kosten van de handelslocatie en slippage.
5. Laat de pagina open staan zolang de bot draait.

## Stappen

### 1. Open marktkapitalisatiebeheer en kies token, DEX en wallets

Open [https://sol.gtokentool.com/zh-CN/market/jupMarket](https://sol.gtokentool.com/zh-CN/market/jupMarket) (de standaard DEX is PumpFun AMM) of gebruik de [Raydium-ingang](raydium-volume-bot.md). Klik rechtsboven op **Connect** en controleer dat het netwerk **Solana Mainnet** is. Alle screenshots in dit artikel tonen de lege staat zonder verbonden wallet.

Kies in «Handelspaar» de doeltoken en de basistoken, kies in «DEX-keuze» de juiste pool en klik in «Walletlijst» op «Wallet importeren». De screenshots en de volledige uitleg van deze stappen staan in de hoofdtutorial.

### 2. Kies «Anti-MEV-volume» en loop de velden na

Kies in «Modus» voor «Anti-MEV-volume». De bedragsopties zijn gelijk aan «Pumpen», met standaard «Vast» 0.01 SOL; je kunt ook «Alles», «Willekeurig» of «Willekeurig percentage» kiezen. Het uitvoeringsinterval (seconden) staat standaard op 0 tot 1, de slippage (%) op 10 en GAS op «Standaard» met de waarde 500000.

De pagina adviseert om bij «Anti-MEV-volume» de GAS lager te zetten; ben je al gesandwicht, dan kun je de GAS verhogen naar 2 tot 3 miljoen. Pas dit aan je situatie aan en houd niet blind de standaardwaarden aan.

De geavanceerde instellingen staan standaard uit: meerdere threads, meerdere tokens tegelijk, token als vergoeding, flash loan en aantal rondes. «Token als vergoeding» en «flash loan» zijn de opties die anti-MEV-volume extra heeft ten opzichte van pumpen. De uitleg van de geavanceerde instellingen luidt: «Alle optionele functies staan hier bij elkaar, standaard ingeklapt; laat ze met rust als je ze niet nodig hebt.»

<figure><img src="../../.gitbook/assets/en-solmkt-jup-mode-snipe.png" alt="Modus anti-MEV-volume: bedrag, uitvoeringsparameters, token als vergoeding en flash loan"><figcaption><p>Kies «Anti-MEV-volume». In de geavanceerde instellingen staan «token als vergoeding» en «flash loan», standaard uit</p></figcaption></figure>

### 3. Klik op «Start» en laat de pagina open staan

Klik in «Uitvoeringslog» op «Start» en klik op «Stop» als je wilt stoppen. Zonder gekozen token kan «Huidige prijs» als $ NaN verschijnen. Rechts staat «Kosten: 0.001 SOL». Laat de pagina open staan zolang de bot draait. Dit artikel bevat geen screenshot van een resultaat.

<figure><img src="../../.gitbook/assets/en-solmkt-run-log-pool-check.png" alt="Uitvoeringslog: Start, Stop, kosten 0.001 SOL"><figcaption><p>Klik op «Start». De kosten zijn 0.001 SOL</p></figcaption></figure>

## Resultaat en belangrijke opmerkingen

* «Anti-MEV-volume» is een modus op dezelfde pagina, geen aparte tool en geen aparte URL.
* Zet de aankoopslippage niet te hoog en koop niet te snel. Ook met «token als vergoeding» of «flash loan» hangt het werkelijke risico af van de slippage en het bedrag per transactie.
* Per wallettransactie betaal je **0.001 SOL** servicekosten, met abonnement **0.0001 SOL**; daarnaast netwerkkosten, gas-priority fee, kosten van de handelslocatie en slippage.
* Laat de pagina open staan zolang de bot draait. Elke transactie is een echte on-chain transactie.
* Het formulier en de hulp op deze pagina bevatten geen tekst over Token2022, Ultra, GMGN, RPC of slimme slippage. Dit artikel herhaalt daarom ook geen afsluitende zinnen uit oudere tutorials, zoals «vooral handelen in de PUMP-internepool», die op de huidige pagina niet staan.

## Veelgestelde vragen

### Q: Wat is het verschil tussen «anti-MEV-volume» en «volume draaien»?

**A:** «Volume draaien» plaatst orders op basis van een koopkans en een verkoopkans, met een bereik voor het koopbedrag, een verkooppercentage en een «minimale drempel om tokens te verkopen ()». «Anti-MEV-volume» gebruikt dezelfde bedragsopties als «pumpen» en biedt daarnaast «token als vergoeding» en «flash loan». Beide modi staan op dezelfde pagina «Marktkapitalisatiebeheer».

### Q: Kan ik anti-MEV-volume alleen via de Jup-ingang gebruiken?

**A:** Nee. Ook via de Raydium-ingang kun je «Anti-MEV-volume» kiezen. De uitleg op de pagina zei ooit dat anti-MEV-volume alleen bij de aggregator-ingang voorkomt, maar op dit moment is de modus via beide ingangen zichtbaar.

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
