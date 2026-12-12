---
description: "Pool toevoegen (LP-dividendtoken): de transactiekosten gaan naar rato van het LP-aandeel naar liquiditeitsverschaffers. Deployment op BSC kost 0.05 BNB."
---

# Pool toevoegen (LP-dividendtoken)

**[Tool openen](https://www.gtokentool.com/nl/tokenfactory?chainId=56)** <!-- tool-cta -->

Dit type verdeelt een deel van de aan- en verkoopkosten naar rato van het LP-aandeel onder de echte liquiditeitsverschaffers: adressen die liquiditeit aan de pool hebben toegevoegd en LP-tokens houden, krijgen dividend naar hun aandeel. Geschikt voor projecten die de pool dieper willen maken, de slippage willen verlagen en langdurig market making willen stimuleren.

## Videotutorial

{% embed url="https://youtu.be/WJdb8kRyzGc" %}

Het dividend gaat alleen naar LP's, dus er moet eerst liquiditeit zijn. Met «Minimale liquiditeitsinleg» op de pagina houd je toevoegingen onder de drempel tegen.

## Vereisten

1. Een EVM-wallet: MetaMask of een andere browserwallet die je doelnetwerk ondersteunt. Installatie: [MetaMask-wallet installeren](../fu-zhu-xin-xi/metamask-installation.md).
2. Kosten: op BSC zijn de platformkosten voor dit type **0.05 BNB**; op andere netwerken geldt wat de aanmaakpagina toont. Gas op de keten komt erbij.
3. Tokeninformatie: naam, symbool, decimalen (standaard 18) en totale voorraad. Decimalen en voorraad kun je na het on-chain zetten niet meer wijzigen.
4. Marketingwallet: het adres dat de marketingkosten ontvangt; met «Huidige wallet gebruiken» vul je het in één klik in.
5. Dividendinstellingen: minimale liquiditeitsinleg, exchange/route, pooltoken en dividendtoken.

## Stappen

### 1. Kies een netwerk en verbind je wallet

Open de aanmaakpagina [https://www.gtokentool.com/tokenfactory?chainId=56](https://www.gtokentool.com/tokenfactory?chainId=56), kies in het netwerkmenu bovenaan een netwerk en klik rechtsboven op «Wallet verbinden». Kies **Injected** (een wallet als browserextensie, zoals MetaMask).

<figure><img src="../.gitbook/assets/en-bsc-network-2026-12.png" alt=""><figcaption><p>Kies een netwerk in het menu bovenaan</p></figcaption></figure>

<figure><img src="../.gitbook/assets/en-bsc-connect-2026-12.png" alt=""><figcaption><p>Kies Injected bij het verbinden van je wallet</p></figcaption></figure>

### 2. Kies pool toevoegen (LP-dividend) en vul de basisgegevens in

Klik in «Tokentype kiezen» op **Pool toevoegen (LP-dividendtoken)** en vul de tokennaam, het symbool, de decimalen, de totale voorraad en het adres van het marketingwallet in.

<figure><img src="../.gitbook/assets/en-lp-form1-2026-12.png" alt=""><figcaption><p>Kies pool toevoegen (LP-dividend) en vul de basisgegevens in</p></figcaption></figure>

### 3. Vul het handelspaar en de dividendinstellingen in

Vul de «Minimale liquiditeitsinleg» in als het bedrag van de pairmunt dat daadwerkelijk naar de pair gaat, bijvoorbeeld 5 bij USDT of het equivalente bedrag bij BNB; toevoegingen onder dat bedrag worden direct teruggedraaid.

Kies daarna de exchange/route, het pooltoken en het dividendtoken. Zet «Aan- en verkoopkosten» aan en stel de tarieven voor kopen en verkopen plus het LP-dividendaandeel in.

<figure><img src="../.gitbook/assets/en-lp-form2-2026-12.png" alt=""><figcaption><p>Vul de minimale liquiditeitsinleg in en kies het handelspaar</p></figcaption></figure>

### 4. Controleer de kosten en deploy

Controleer dat «Servicekosten voor deze deployment» **0.05 BNB** zijn; de netwerkkosten van je wallet komen erbij. Klik op «Token maken», controleer in je wallet netwerk, platformkosten en gas, en wacht na het bevestigen tot de transactie on-chain staat.

<figure><img src="../.gitbook/assets/en-lp-fee-2026-12.png" alt=""><figcaption><p>Controleer de platformkosten en klik op «Token maken»</p></figcaption></figure>

### 5. Na de deployment

De pagina toont het contractadres en de ingang «Tokenbeheer». Wil je kunnen handelen, maak dan zelf een pool en voeg liquiditeit toe; dividend ontstaat pas als er LP's en handelsvolume zijn.

## Resultaat en aandachtspunten

* Het dividend gaat alleen naar LP-houders; adressen die geen liquiditeit hebben toegevoegd, krijgen geen LP-dividend.
* Toevoegingen onder de minimale liquiditeitsinleg worden teruggedraaid; controleer vooraf het werkelijke bedrag in de pairmunt.
* Het dividend komt uit de aan- en verkoopkosten; bij weinig handelsvolume is het dividend klein.
* Standaard worden alleen aan- en verkopen op een DEX belast; zet je «kosten bij overdrachten» aan, dan worden overboekingen tussen wallets ook belast.

## Veelgestelde vragen

### Q: Wat betekent de minimale liquiditeitsinleg?

**A:** Dat is het bedrag van de pairmunt dat daadwerkelijk naar de pair gaat; een toevoeging onder dat bedrag mislukt en wordt teruggedraaid.

### Q: Wie ontvangt LP-dividend?

**A:** Adressen die in de betreffende pool liquiditeit hebben toegevoegd en LP-tokens houden, naar rato van hun LP-aandeel.

### Q: Krijg ik dividend zonder liquiditeit toe te voegen?

**A:** Nee. LP-dividend gaat alleen naar liquiditeitsverschaffers.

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

