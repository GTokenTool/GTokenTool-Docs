---
description: "Kies op de pagina marktkapitalisatiebeheer een handelspaar en DEX, importeer wallets en voer daarna batchtransacties uit: pumpen, dumpen, volume draaien of anti-MEV-volume."
---

# Volume bot voor Jupiter

**[Tool openen](https://sol.gtokentool.com/nl/market/jupMarket)** <!-- tool-cta -->

Met marktkapitalisatiebeheer stel je transactieopdrachten vooraf in en voert de tool ze automatisch uit als batchorders op de gekozen DEX. De tutorials over anti-MEV-volume en dumpen met meerdere threads, en ook de Raydium-ingang, openen allemaal dezelfde pagina «Marktkapitalisatiebeheer»; alleen de standaard DEX of de toegelichte modus verschilt.

Dit artikel gaat uit van de ingang «Marktkapitalisatie», waar de standaard DEX PumpFun AMM is, en gebruikt «pumpen» als volledig voorbeeld. Uitleg over anti-MEV-volume, dumpen met meerdere threads en de Raydium-ingang vind je via de links onderaan.

## Videodemo

{% embed url="https://youtu.be/uO_NzeIGos8" %}

## Vereisten

1. Een computer of telefoon met een Solana-wallet ([Phantom-wallet installeren](../auxiliary-tutorial/phantom-wallet-installation.md)).
2. Het adres van de doeltoken. De basistoken (de waardetoken) staat bij het openen van de pagina standaard op SOL.
3. De wallets die de transacties uitvoeren. Voeg ze toe via «Wallet importeren» in «Walletlijst». Stuur je privésleutel nooit naar iemand en laat hem niet zien in chats of screenshots.
4. De geïmporteerde wallets hebben zelf SOL nodig voor de servicekosten van het platform, netwerkkosten en de gas-priority fee; bij aankopen hebben ze ook genoeg basistokens nodig.
5. Kosten: marktkapitalisatiebeheer rekent **0.001 SOL** servicekosten per wallettransactie, met abonnement **0.0001 SOL**; elke transactie betaalt daarnaast Solana-netwerkkosten, de gas-priority fee, kosten van de handelslocatie en slippage. De verbonden wallet dient om je abonnementsstatus te controleren en je saldo te tonen; de echte transacties worden ondertekend door de geïmporteerde wallets.
6. Laat de pagina open staan zolang de bot draait. Sluit je het tabblad, dan is er geen server die de orders doorzet.

## Stappen

### 1. Open de pagina marktkapitalisatiebeheer en controleer het netwerk

Open de pagina marktkapitalisatiebeheer: [https://sol.gtokentool.com/zh-CN/market/jupMarket](https://sol.gtokentool.com/zh-CN/market/jupMarket)

Links in de navigatie staat «Marktkapitalisatie», rechts «Deze module · Marktkapitalisatiebeheer». De paginatitel is «Marktkapitalisatiebeheer» en de standaard DEX is PumpFun AMM. Het oude adres `https://sol.gtokentool.com/zh-CN/market/marketManagement` verwijst door naar deze pagina.

Klik rechtsboven op **Connect** om je wallet te verbinden en controleer dat het netwerk **Solana Mainnet** is en de taal Chinees. Alle screenshots in dit artikel tonen de lege staat zonder verbonden wallet.

Boven aan de pagina staan de tabbladen «Marktkapitalisatiebeheer» en «Uitvoeringsgeschiedenis», plus «Volledig scherm». Daaronder staan «Gegevensrapport» (met de vermelding «de huidige gegevens verversen automatisch elke 40 seconden») en «Saldo controleren».

<figure><img src="../../.gitbook/assets/en-solmkt-jup-enter.png" alt="Pagina marktkapitalisatiebeheer, links Marktkapitalisatie, standaard DEX PumpFun AMM"><figcaption><p>Open marktkapitalisatiebeheer via de ingang «Marktkapitalisatie», verbind je wallet en controleer dat het netwerk Solana Mainnet is</p></figcaption></figure>

### 2. Kies het handelspaar en de DEX

Klik in «Handelspaar» (01) op «Doeltoken kiezen» en vul de doeltoken in. «Basistoken (waardetoken)» staat standaard op SOL (in de screenshot wordt het adres getoond als So11...1112). Na een klik opent het venster «Basistoken kiezen» met de lijst: SOL / Wrapped SOL, USDC / USD Coin, USDT / USDT, USD1 / USD1, ANTFUN / ANTFUN.

<figure><img src="../../.gitbook/assets/en-solmkt-jup-token-pair.png" alt="Handelspaar: doeltoken kiezen, basistoken SOL, DEX PumpFun AMM"><figcaption><p>Kies de doeltoken en de basistoken. Bij de ingang «Marktkapitalisatie» staat de DEX standaard op PumpFun AMM</p></figcaption></figure>

<figure><img src="../../.gitbook/assets/en-solmkt-jup-base-token.png" alt="Venster Basistoken kiezen"><figcaption><p>Basistoken kiezen: SOL, USDC, USDT, USD1, ANTFUN</p></figcaption></figure>

«DEX-keuze» staat bij de ingang «Marktkapitalisatie» standaard op PumpFun AMM. Het dropdownmenu heeft 11 opties, in deze volgorde: Raydium AMM, Raydium CPMM, Raydium CLMM, Bonk, PUMP, PumpFun AMM, BoopFun, Moonit, Meteora, Orca, Believe. In het menu staat geen Letsbonk of LetsBonk, en ook geen Raydium Auto, RaydiumV2 of RaydiumV3; op de pagina is er ook geen aparte besturing voor «pooltype».

De uitleg op de pagina noemt dat Raydium Auto automatisch een pool kiest uit AMM v4 / CPMM / CLMM; dat staat in de uitleg, maar het dropdownmenu bevat geen optie «Raydium Auto». In de veelgestelde vragen staat dat tokens die je in één run meeneemt allemaal hetzelfde pooltype moeten gebruiken.

Onder het handelspaar staat de tip «Belangrijk voor gebruik»: zet de aankoopslippage niet te hoog en koop niet te snel, anders loop je het risico om door een sandwichbot aangevallen te worden; heeft een token meerdere pools, kies dan de bijbehorende DEX. Het platform is niet verantwoordelijk voor financiële schade door verkeerde instellingen of een verkeerde poolkeuze. Wat de pagina aangeeft, is bepalend.

<figure><img src="../../.gitbook/assets/en-solmkt-jup-dex-list-a.png" alt="Eerste deel van het DEX-dropdownmenu"><figcaption><p>Eerste deel van de DEX-keuze: Raydium AMM, Raydium CPMM, Raydium CLMM, Bonk, PUMP, PumpFun AMM</p></figcaption></figure>

<figure><img src="../../.gitbook/assets/en-solmkt-jup-dex-list-b.png" alt="Tweede deel van het DEX-dropdownmenu"><figcaption><p>Tweede deel van de DEX-keuze: PumpFun AMM, BoopFun, Moonit, Meteora, Orca, Believe</p></figcaption></figure>

### 3. Wallets importeren

In «Walletlijst» (06) staan de knoppen «Wallet importeren», «Wallets verversen», «Alles verwijderen» en «Alles verkopen», plus «Overboeken» en «Inzamelen». De tabelkolommen zijn: #, adres, SOL-saldo, actie, kopen, verkopen. Is de lijst leeg, dan staat er: nog geen wallets geïmporteerd, klik op «Wallet importeren» om er een toe te voegen. Onderaan zie je het aantal geïmporteerde en het aantal aangevinkte wallets.

«Alles verkopen» verkoopt de doeltoken in de geselecteerde wallets. Dit artikel licht alleen de knop toe; er is niet op «Alles verkopen» geklikt. Klik voor elk gebruik op «Wallets verversen» om de nieuwste saldi te zien. Plak je privésleutel niet in tutorials of chats.

<figure><img src="../../.gitbook/assets/en-solmkt-jup-wallet-list.png" alt="Lege staat van de walletlijst"><figcaption><p>Klik op «Wallet importeren» om wallets toe te voegen. Zolang er niets is geïmporteerd, is de lijst leeg</p></figcaption></figure>

### 4. Bekijk eerst de vier modi en stel daarna «pumpen» in

«Modus» (02) heeft vier opties: pumpen, dumpen, volume draaien en anti-MEV-volume. De Raydium-ingang gebruikt dezelfde vier modi.

* **Pumpen:** het standaardbedrag staat op «Vast» 0.01 SOL; je kunt ook «Alles», «Willekeurig» of «Willekeurig percentage» kiezen. Het uitvoeringsinterval (seconden) staat standaard op 0 tot 1, de slippage (%) op 10 en GAS op «Standaard» met de waarde 500000 (dus niet «Snel»). De geavanceerde instellingen staan standaard uit: meerdere threads, meerdere tokens tegelijk, maximale aankooplimiet, aantal rondes en direct kopen en verkopen. Er is geen veld «Doelprijs».
* **Dumpen:** het standaardbedrag staat op «Vast» 1000 (in de screenshot zonder SOL erachter). Uitvoeringsinterval, slippage en GAS zijn gelijk aan pumpen. De geavanceerde instellingen staan standaard uit: meerdere threads, meerdere tokens tegelijk en aantal rondes. Zie [Snel dumpen met meerdere threads](market-cap-multi-threaded-rapid-market-dumping.md) voor de uitgebreide stappen.
* **Volume draaien:** de koopkans (%) staat standaard op 50, de verkoopkans (%) op 50, het koopbedrag (SOL) op 0.01 tot 0.02, het verkooppercentage (%) op 40 tot 60 en de minimale drempel om tokens te verkopen () op 1. De uitvoeringsparameters zijn gelijk aan hierboven. De geavanceerde instellingen staan standaard uit: meerdere threads, meerdere tokens tegelijk en aantal rondes.
* **Anti-MEV-volume:** de bedragsopties zijn gelijk aan pumpen, met standaard «Vast» 0.01 SOL. De geavanceerde instellingen staan standaard uit: meerdere threads, meerdere tokens tegelijk, token als vergoeding, flash loan en aantal rondes. Zie [Anti-MEV-volume draaien](pump.fun-market-cap-anti-pinch-brush-amount.md) voor details.

De uitleg van de geavanceerde instellingen luidt: «Alle optionele functies staan hier bij elkaar, standaard ingeklapt; laat ze met rust als je ze niet nodig hebt.»

Dit artikel gebruikt «pumpen» als voorbeeld: controleer dat de modus op «Pumpen» staat, loop bedrag, uitvoeringsinterval, slippage en GAS na en open daarna zo nodig de geavanceerde instellingen.

<figure><img src="../../.gitbook/assets/en-solmkt-jup-mode-buy.png" alt="Pumpen: standaardbedrag, uitvoeringsparameters en geavanceerde instellingen"><figcaption><p>«Pumpen» als voorbeeld: standaard vast 0.01 SOL, uitvoeringsinterval 0 tot 1 seconde, slippage 10%, GAS standaard 500000</p></figcaption></figure>

<figure><img src="../../.gitbook/assets/en-solmkt-jup-mode-sell.png" alt="Standaardparameters van de modus dumpen"><figcaption><p>Overzicht van de modus dumpen. De volledige stappen staan in de tutorial over dumpen met meerdere threads</p></figcaption></figure>

<figure><img src="../../.gitbook/assets/en-solmkt-jup-mode-wash.png" alt="Standaardparameters van de modus volume draaien"><figcaption><p>Overzicht van de modus volume draaien: koop- en verkoopkans, bereik van het koopbedrag, verkooppercentage</p></figcaption></figure>

<figure><img src="../../.gitbook/assets/en-solmkt-jup-mode-snipe.png" alt="Standaardparameters van de modus anti-MEV-volume"><figcaption><p>Overzicht van de modus anti-MEV-volume. De volledige stappen staan in de tutorial over anti-MEV-volume</p></figcaption></figure>

### 5. Klik op «Start» en bekijk het uitvoeringslog

In «Uitvoeringslog» (07) staan de knoppen «Start» en «Stop». Zonder gekozen token kan «Huidige prijs» als $ NaN verschijnen. Je kunt ook «Log wissen» en «Liquiditeitspool opzoeken» gebruiken (dit artikel noemt alleen de knopnamen; er is niet op «Liquiditeitspool opzoeken» geklikt). Rechts staat «Kosten: 0.001 SOL».

Laat de pagina open staan nadat je op «Start» hebt geklikt en klik op «Stop» als je wilt stoppen. De resultaten verschijnen in het log. Dit artikel bevat geen screenshot van een resultaat.

<figure><img src="../../.gitbook/assets/en-solmkt-run-log-pool-check.png" alt="Uitvoeringslog: Start, Stop, kosten 0.001 SOL"><figcaption><p>Klik op «Start». De kosten zijn 0.001 SOL. Zonder gekozen token kan de huidige prijs als $ NaN verschijnen</p></figcaption></figure>

## Resultaat en belangrijke opmerkingen

* De ingang «Marktkapitalisatie», de Raydium-ingang en de tutorials over anti-MEV-volume en dumpen gebruiken dezelfde pagina «Marktkapitalisatiebeheer».
* Per wallettransactie betaal je **0.001 SOL** servicekosten, met abonnement **0.0001 SOL**; daarnaast netwerkkosten, gas-priority fee, kosten van de handelslocatie en slippage.
* Zet de aankoopslippage niet te hoog en koop niet te snel, anders loop je het risico om door een sandwichbot aangevallen te worden. Heeft een token meerdere pools, kies dan de bijbehorende DEX.
* Laat de pagina open staan zolang de bot draait. Sluit je het tabblad, dan is er geen server die de orders doorzet.
* Elke transactie komt uit je eigen geïmporteerde wallets, staat echt on-chain en laat een openbaar spoor achter.
* Het formulier en de hulp op deze pagina bevatten geen tekst over Token2022, Ultra, GMGN, RPC of slimme slippage; dit artikel herhaalt die begrippen uit oudere tutorials daarom niet.

## Veelgestelde vragen

### Q: Moet ik een wallet verbinden? Kan ik volstaan met het importeren van een privésleutel?

**A:** De verbonden wallet dient om je abonnementsstatus te controleren en je saldo te tonen; de echte transacties worden ondertekend door de geïmporteerde wallets. Die hebben nog steeds eigen SOL nodig voor netwerkkosten en priority fees, en bij aankopen ook basistokens. Stuur je privésleutel nooit naar iemand.

### Q: Wat kost één ronde ongeveer?

**A:** Marktkapitalisatiebeheer rekent **0.001 SOL** servicekosten per wallettransactie, met abonnement **0.0001 SOL**, plus netwerkkosten, priority fee, kosten van de handelslocatie en slippage. Wat de pagina bij «Kosten: 0.001 SOL» en in de uitleg over «Kosten en versturen» aangeeft, is bepalend.

### Q: Waarom staat Raydium Auto niet in het dropdownmenu?

**A:** De uitleg op de pagina noemt dat Raydium Auto automatisch een pool kiest uit AMM v4 / CPMM / CLMM, maar in het dropdownmenu van «DEX-keuze» staat geen optie «Raydium Auto». Kies op basis van de menulabels, bijvoorbeeld Raydium AMM, Raydium CPMM of Raydium CLMM.

### Q: Wat gebeurt er als ik de pagina ververs of sluit?

**A:** De herhaling draait in de huidige pagina. Verlaat je de pagina, dan stopt hij. Parameters en uitvoeringsgeschiedenis kunnen lokaal bewaard blijven, maar na het sluiten van het tabblad is er geen server die de orders doorzet. Laat het tabblad gedurende de hele taak open staan.

### Q: Komen deze transacties openbaar on-chain?

**A:** Ja. Elke transactie is een echte on-chain swap, kost echt geld en laat een openbaar spoor achter.

### Q: Hoe gebruik ik anti-MEV-volume, dumpen, Bonk en de Raydium-ingang?

**A:** Die staan allemaal op dezelfde pagina «Marktkapitalisatiebeheer». Zie [Anti-MEV-volume draaien](pump.fun-market-cap-anti-pinch-brush-amount.md), [Snel dumpen met meerdere threads](market-cap-multi-threaded-rapid-market-dumping.md) en [Volume bot voor Raydium](raydium-volume-bot.md). Bonk is een optie in «DEX-keuze»; er is geen aparte Bonk-pagina.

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
