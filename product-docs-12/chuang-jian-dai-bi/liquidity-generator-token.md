---
description: "Marketing-terugvloei-token: de transactiekosten gaan automatisch naar het marketingwallet en vloeien terug naar de liquiditeit. Deployment op BSC kost 0.05 BNB."
---

# Marketing-terugvloei-token

**[Tool openen](https://www.gtokentool.com/nl/tokenfactory?chainId=56)** <!-- tool-cta -->

Dit type int kosten op aan- en verkopen. Die gaan automatisch naar het marketingwallet, vloeien terug naar de liquiditeitspool of worden eventueel geburnd. Het marketingbudget groeit zo mee met echte transacties, zonder dat je het elke keer handmatig hoeft te innen — handig voor projecten met een langdurig promotiebudget.

## Videotutorial

{% embed url="https://youtu.be/St1s7sSG4ug" %}

Het aan- en verkooptarief stel je apart in; het deel dat terugvloeit vult de pool aan, zodat de liquiditeit met het handelsvolume meegroeit.

## Vereisten

1. Een EVM-wallet: MetaMask of een andere browserwallet die je doelnetwerk ondersteunt. Installatie: [MetaMask-wallet installeren](../fu-zhu-xin-xi/metamask-installation.md).
2. Kosten: op BSC zijn de platformkosten voor dit type **0.05 BNB**; op andere netwerken geldt wat de aanmaakpagina toont. Gas op de keten komt erbij.
3. Tokeninformatie: naam, symbool, decimalen (standaard 18) en totale voorraad. Decimalen en voorraad kun je na het on-chain zetten niet meer wijzigen.
4. Marketingwallet: het adres dat de marketingkosten ontvangt; met «Huidige wallet gebruiken» vul je het in één klik in.
5. Handelspaar: exchange/route en pooltoken; gebruik bij voorkeur een standaard ERC-20 zonder kosten.

## Stappen

### 1. Kies een netwerk en verbind je wallet

Open de aanmaakpagina [https://www.gtokentool.com/tokenfactory?chainId=56](https://www.gtokentool.com/tokenfactory?chainId=56), kies in het netwerkmenu bovenaan een netwerk en klik rechtsboven op «Wallet verbinden». Kies **Injected** (een wallet als browserextensie, zoals MetaMask).

<figure><img src="../.gitbook/assets/en-bsc-network-2026-12.png" alt=""><figcaption><p>Kies een netwerk in het menu bovenaan</p></figcaption></figure>

<figure><img src="../.gitbook/assets/en-bsc-connect-2026-12.png" alt=""><figcaption><p>Kies Injected bij het verbinden van je wallet</p></figcaption></figure>

### 2. Kies marketing-terugvloei en vul de basisgegevens in

Klik in «Tokentype kiezen» op **Marketing-terugvloei** en vul de tokennaam, het symbool, de decimalen, de totale voorraad en het adres van het marketingwallet in.

<figure><img src="../.gitbook/assets/en-marketing-form1-2026-12.png" alt=""><figcaption><p>Kies marketing-terugvloei en vul de basisgegevens in</p></figcaption></figure>

### 3. Vul het handelspaar en de functieopties in

Kies onder «Handelspaar en dividend» de exchange/route en het pooltoken, bijvoorbeeld PancakeSwap V2 + BNB. De terugvloeiende kosten worden automatisch aan deze pool toegevoegd.

Onder «Functieopties» zet je naar behoefte aan: opening, aan- en verkoopkosten (verdeling marketing/terugvloei/burn), anti-bot, houderadressen toevoegen, aankooplimiet, kosten bij overdrachten en doorverwijzingsbonus. Zet je «Aan- en verkoopkosten» niet aan, dan worden er geen kosten op aan- en verkopen geheven en werken opties zoals de aankooplimiet evenmin.

<figure><img src="../.gitbook/assets/en-marketing-form2-2026-12.png" alt=""><figcaption><p>Kies het handelspaar en stel naar behoefte de kosten en functies in</p></figcaption></figure>

### 4. Controleer de kosten en deploy

Controleer dat «Servicekosten voor deze deployment» **0.05 BNB** zijn; de netwerkkosten van je wallet komen erbij. Klik op «Token maken», controleer in je wallet netwerk, platformkosten en gas, en wacht na het bevestigen tot de transactie on-chain staat.

<figure><img src="../.gitbook/assets/en-marketing-fee-2026-12.png" alt=""><figcaption><p>Controleer de platformkosten en klik op «Token maken»</p></figcaption></figure>

### 5. Na de deployment

De pagina toont het contractadres en de ingang «Tokenbeheer». Wil je kunnen handelen, voeg dan eerst liquiditeit toe via de pooltool.

## Resultaat en aandachtspunten

* De kosten op verkopen gaan naar het marketingwallet, het terugvloeiende deel vult automatisch de liquiditeit aan en het burnpercentage bepaal je zelf in de kosteninstellingen.
* De tarieven voor kopen en verkopen mogen verschillen; je vult ze apart in bij de aan- en verkoopkosten.
* Standaard worden alleen aan- en verkopen op een DEX belast; zet je «kosten bij overdrachten» aan, dan worden overboekingen tussen wallets ook belast.
* Welke parameters je na de deployment nog kunt wijzigen, zie je in de tokenconsole.

## Veelgestelde vragen

### Q: Hoe worden de marketingkosten verdeeld?

**A:** In «Aan- en verkoopkosten» stel je de aandelen voor marketing, terugvloei en burn apart in; het marketingdeel gaat naar het marketingwallet, het terugvloeiende deel vult de pool aan en het burn-deel gaat naar het zwarte-gatadres.

### Q: Wat gebeurt er als ik de aan- en verkoopkosten niet aanzet?

**A:** Dan worden er geen kosten op aan- en verkopen geheven en ontstaat er ook geen marketing-terugvloei; instellingen zoals de limiet per transactie werken dan evenmin.

### Q: Worden overdrachten belast?

**A:** Standaard worden alleen aan- en verkopen op een DEX belast; zet je «kosten bij overdrachten» aan, dan worden overboekingen tussen wallets ook belast.

### Q: Kan ik direct handelen na het maken?

**A:** Nee. Voeg eerst liquiditeit toe met de pooltool; daarna kun je het token verhandelen.

## Verbind met GTokenTool <a href="#lian-jie-gtokentool" id="lian-jie-gtokentool"></a>

* **Telegram-community**: [Word lid van de officiële groep](https://t.me/gtokentool)
* **Twitter (X)**: [Volg ons voor de laatste updates](https://x.com/gtokentool)
* **Officiële documentatie**: [Bekijk de GitBook-docs](https://docs.gtokentool.com/)
* **Open source**: [Ga naar de GitHub-repository](https://github.com/Gtokentool/docs/blob/master/SUMMARY.md)
* **Videotutorials**: [Abonneer je op het YouTube-kanaal](https://www.youtube.com/@GTokenTool)

> Risicowaarschuwing en disclaimer
>
> GTokenTool behoudt zich het recht voor deze aankondiging op elk moment en om welke reden dan ook te wijzigen, aan te passen of in te trekken, zonder voorafgaande kennisgeving.
>
> Bovenstaande informatie is uitsluitend bedoeld als referentie. GTokenTool doet geen aanbeveling en geeft geen garantie met betrekking tot virtuele assets, producten of promoties op dit platform. De prijzen van virtuele assets schommelen sterk; beleggen en handelen in virtuele assets brengt grote risico's met zich mee. **Beleg voorzichtig.**

