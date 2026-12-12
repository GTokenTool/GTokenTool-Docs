---
description: "NFT-dividend + LP-dividendtoken: de transactiekosten gaan tegelijk naar NFT-houders en naar LP's. Deployment op BSC kost 0.05 BNB."
---

# NFT-dividend + LP-dividendtoken

**[Tool openen](https://www.gtokentool.com/nl/tokenfactory?chainId=56)** <!-- tool-cta -->

Dit type verdeelt de aan- en verkoopkosten over twee groepen tegelijk: adressen die een NFT uit de opgegeven collectie houden, en LP's die liquiditeit aan de pool hebben toegevoegd. Geschikt voor projecten die al een NFT-community hebben en NFT en token aan elkaar willen koppelen.

## Videotutorial

{% embed url="https://youtu.be/QK8DcUxqw9k" %}

Het NFT-contract moet een door het platform uitgegeven, niet-verbrandbare collectie zijn; met een andere ERC-721 kan de kaartscan overslagen worden of kan het dividend niet worden uitbetaald.

## Vereisten

1. Een EVM-wallet: MetaMask of een andere browserwallet die je doelnetwerk ondersteunt. Installatie: [MetaMask-wallet installeren](../fu-zhu-xin-xi/metamask-installation.md).
2. Kosten: op BSC zijn de platformkosten voor dit type **0.05 BNB**; op andere netwerken geldt wat de aanmaakpagina toont. Gas op de keten komt erbij.
3. Tokeninformatie: naam, symbool, decimalen (standaard 18) en totale voorraad. Decimalen en voorraad kun je na het on-chain zetten niet meer wijzigen.
4. NFT-contractadres: alleen door het platform uitgegeven, niet-verbrandbare NFT-collecties worden ondersteund.
5. Dividendinstellingen: dividend per NFT per keer (in het dividendtoken, standaard 0.005), minimale liquiditeitsinleg, exchange/route, pooltoken en dividendtoken.

## Stappen

### 1. Kies een netwerk en verbind je wallet

Open de aanmaakpagina [https://www.gtokentool.com/tokenfactory?chainId=56](https://www.gtokentool.com/tokenfactory?chainId=56), kies in het netwerkmenu bovenaan een netwerk en klik rechtsboven op «Wallet verbinden». Kies **Injected** (een wallet als browserextensie, zoals MetaMask).

<figure><img src="../.gitbook/assets/en-bsc-network-2026-12.png" alt=""><figcaption><p>Kies een netwerk in het menu bovenaan</p></figcaption></figure>

<figure><img src="../.gitbook/assets/en-bsc-connect-2026-12.png" alt=""><figcaption><p>Kies Injected bij het verbinden van je wallet</p></figcaption></figure>

### 2. Kies NFT-dividend + LP-dividend en vul de basisgegevens in

Klik in «Tokentype kiezen» op **NFT-dividend + LP-dividend** en vul de tokennaam, het symbool, de decimalen, de totale voorraad en het adres van het marketingwallet in.

<figure><img src="../.gitbook/assets/en-nft-form1-2026-12.png" alt=""><figcaption><p>Kies NFT-dividend + LP-dividend en vul de basisgegevens in</p></figcaption></figure>

### 3. Vul de NFT, het handelspaar en de dividendinstellingen in

Vul achtereenvolgens in:

* **NFT-contractadres**: alleen door het platform uitgegeven, niet-verbrandbare NFT-collecties.
* **Dividend per NFT per keer**: in het dividendtoken, standaard 0.005; bij aan- en verkopen of gewone overboekingen wordt het saldo van de dividendroute gecontroleerd en automatisch uitbetaald.
* **Minimale liquiditeitsinleg**: het bedrag van de pairmunt dat daadwerkelijk naar de pair gaat; toevoegingen onder dat bedrag worden teruggedraaid.
* **Exchange/route, pooltoken en dividendtoken**.

<figure><img src="../.gitbook/assets/en-nft-form2-2026-12.png" alt=""><figcaption><p>Vul het NFT-contract, het dividendbedrag en het handelspaar in</p></figcaption></figure>

### 4. Controleer de kosten en deploy

Controleer dat «Servicekosten voor deze deployment» **0.05 BNB** zijn; de netwerkkosten van je wallet komen erbij. Klik op «Token maken», controleer in je wallet netwerk, platformkosten en gas, en wacht na het bevestigen tot de transactie on-chain staat.

<figure><img src="../.gitbook/assets/en-nft-fee-2026-12.png" alt=""><figcaption><p>Controleer de platformkosten en klik op «Token maken»</p></figcaption></figure>

### 5. Na de deployment

De pagina toont het contractadres en de ingang «Tokenbeheer». Wil je kunnen handelen, voeg dan eerst liquiditeit toe via de pooltool; NFT- en LP-dividend ontstaan pas als er handelsvolume is.

## Resultaat en aandachtspunten

* Het NFT-contract moet een door het platform uitgegeven, niet-verbrandbare collectie zijn, anders kan de scan overslagen worden of kan het dividend niet worden uitbetaald.
* NFT-dividend en LP-dividend worden tegelijk uitbetaald; de verhouding tussen beide stel je in bij de kosteninstellingen.
* Het dividend komt uit de aan- en verkoopkosten; bij weinig handelsvolume is het dividend klein.
* Standaard worden alleen aan- en verkopen op een DEX belast; zet je «kosten bij overdrachten» aan, dan worden overboekingen tussen wallets ook belast.

## Veelgestelde vragen

### Q: Kan ik mijn eigen NFT-contract gebruiken?

**A:** Dat raden we af. Alleen door het platform uitgegeven, niet-verbrandbare NFT-collecties worden ondersteund; met een andere ERC-721 kan de kaartscan overslagen worden of kan het dividend niet normaal worden uitbetaald.

### Q: Hoe wordt het NFT-dividend uitbetaald?

**A:** Bij aan- en verkopen of gewone overboekingen wordt het saldo van de dividendroute gecontroleerd en wordt het ingestelde bedrag per NFT automatisch aan de NFT-houders uitbetaald.

### Q: Kan ik de verhouding tussen NFT- en LP-dividend aanpassen?

**A:** In «Aan- en verkoopkosten» stel je de aandelen voor NFT-dividend en LP-dividend apart in.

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

