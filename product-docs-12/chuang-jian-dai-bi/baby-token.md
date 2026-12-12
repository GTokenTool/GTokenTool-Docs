---
description: "Dividendtoken voor houders: de transactiekosten worden omgezet in een dividendtoken en naar rato van je houdersbelang uitbetaald. Deployment op BSC kost 0.05 BNB."
---

# Dividendtoken voor houders

**[Tool openen](https://www.gtokentool.com/nl/tokenfactory?chainId=56)** <!-- tool-cta -->

Dit type zet een deel van de aan- en verkoopkosten om in het gekozen dividendtoken en keert dat uit aan houders die de minimale hoeveelheid aanhouden, naar rato van hun belang. Hoe meer je houdt en hoe langer je houdt, hoe meer je ontvangt.

## Videotutorial

{% embed url="https://youtu.be/iSrT1XM9Aco" %}

Het dividend komt uit echte transacties: het handelsvolume bepaalt hoeveel er te verdelen valt. De contractlogica is complexer dan bij een standaardtoken en de gas per transactie is hoger.

## Vereisten

1. Een EVM-wallet: MetaMask of een andere browserwallet die je doelnetwerk ondersteunt. Installatie: [MetaMask-wallet installeren](../fu-zhu-xin-xi/metamask-installation.md).
2. Kosten: op BSC zijn de platformkosten voor dit type **0.05 BNB**; op andere netwerken geldt wat de aanmaakpagina toont. Gas op de keten komt erbij.
3. Tokeninformatie: naam, symbool, decimalen (standaard 18) en totale voorraad. Decimalen en voorraad kun je na het on-chain zetten niet meer wijzigen.
4. Marketingwallet: het adres dat de marketingkosten ontvangt; met «Huidige wallet gebruiken» vul je het in één klik in.
5. Dividendinstellingen: exchange/route, pooltoken en dividendtoken. Gebruik voor het pooltoken en het dividendtoken een standaard ERC-20 zonder kosten.

## Stappen

### 1. Kies een netwerk en verbind je wallet

Open de aanmaakpagina [https://www.gtokentool.com/tokenfactory?chainId=56](https://www.gtokentool.com/tokenfactory?chainId=56), kies in het netwerkmenu bovenaan een netwerk en klik rechtsboven op «Wallet verbinden». Kies **Injected** (een wallet als browserextensie, zoals MetaMask).

<figure><img src="../.gitbook/assets/en-bsc-network-2026-12.png" alt=""><figcaption><p>Kies een netwerk in het menu bovenaan</p></figcaption></figure>

<figure><img src="../.gitbook/assets/en-bsc-connect-2026-12.png" alt=""><figcaption><p>Kies Injected bij het verbinden van je wallet</p></figcaption></figure>

### 2. Kies dividend voor houders en vul de basisgegevens in

Klik in «Tokentype kiezen» op **Dividend voor houders** en vul de tokennaam, het symbool, de decimalen, de totale voorraad en het adres van het marketingwallet in.

<figure><img src="../.gitbook/assets/en-holder-form1-2026-12.png" alt=""><figcaption><p>Kies dividend voor houders en vul de basisgegevens in</p></figcaption></figure>

### 3. Vul het handelspaar en de dividendinstellingen in

Kies onder «Handelspaar en dividend» de exchange/route, het pooltoken en het dividendtoken. Het dividendtoken is het token dat houders ontvangen, bijvoorbeeld BNB of een stablecoin.

Zet in «Functieopties» de «Aan- en verkoopkosten» aan en stel de tarieven voor kopen en verkopen plus het dividendaandeel in; details zoals de dividenddrempel vul je in de uitgeklapte instellingen in. Bij dividendtypes mogen de dividendkosten voor kopen en verkopen niet allebei 0 zijn, anders wordt er niets uitgekeerd.

<figure><img src="../.gitbook/assets/en-holder-form2-2026-12.png" alt=""><figcaption><p>Kies het dividendtoken en stel de kosten in</p></figcaption></figure>

### 4. Controleer de kosten en deploy

Controleer dat «Servicekosten voor deze deployment» **0.05 BNB** zijn; de netwerkkosten van je wallet komen erbij. Klik op «Token maken», controleer in je wallet netwerk, platformkosten en gas, en wacht na het bevestigen tot de transactie on-chain staat.

<figure><img src="../.gitbook/assets/en-holder-fee-2026-12.png" alt=""><figcaption><p>Controleer de platformkosten en klik op «Token maken»</p></figcaption></figure>

### 5. Na de deployment

De pagina toont het contractadres en de ingang «Tokenbeheer». Wil je kunnen handelen, voeg dan eerst liquiditeit toe via de pooltool; dividend ontstaat pas als er handelsvolume is.

## Resultaat en aandachtspunten

* Het dividend wordt naar rato van het houdersbelang verdeeld; adressen onder de minimale houding krijgen niets.
* Het dividend komt uit de aan- en verkoopkosten; bij weinig handelsvolume is het dividend klein.
* Kosten die niet zijn uitgekeerd of waarvan de omzetting mislukte, gaan terug naar het marketingwallet.
* Standaard worden alleen aan- en verkopen op een DEX belast; zet je «kosten bij overdrachten» aan, dan worden overboekingen tussen wallets ook belast.
* Dividendcontracten gebruiken meer gas en zijn daarom niet geschikt voor veel handelen op ketens met dure gas.

## Veelgestelde vragen

### Q: Hoe krijg ik dividend?

**A:** Houd het token en haal de minimale houding die je op de pagina instelt; zodra transacties kosten opleveren, wordt er automatisch naar rato van je belang uitbetaald.

### Q: Kan ik het dividendtoken wijzigen?

**A:** Het dividendtoken kies je bij de deployment; wat je daarna nog kunt aanpassen, zie je in het contract en in de console.

### Q: Waarom krijg ik geen dividend?

**A:** Controleer eerst of het token echt handelsvolume heeft, of de dividendkosten niet op 0 staan en of je houding de drempel haalt.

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

