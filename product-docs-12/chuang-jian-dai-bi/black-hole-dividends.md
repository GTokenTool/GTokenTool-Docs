---
description: "Token met «zwart gat»-dividend: een deel van de transactiekosten wordt geburnd, een deel beloont wie zelf naar het zwarte gat stuurt. Deployment op BSC kost 0.01 BNB."
---

# Token met «zwart gat»-dividend maken

**[Tool openen](https://www.gtokentool.com/nl/tokenfactory?chainId=56)** <!-- tool-cta -->

Dit type int kosten op aan- en verkopen. Een deel gaat naar het zwarte-gatadres en wordt geburnd, een deel beloont houders die zelf hun tokens naar het zwarte-gatadres sturen. In welke munt er wordt uitbetaald en hoe de tarieven zijn verdeeld, leg je bij de deployment vast; het dividendtoken kun je daarna niet meer wijzigen.

Het dividend hangt af van echt handelsvolume en van gebruikers die zelf burnen: het ontstaat niet uit het niets. De logica van dit contract is complex en de gas per transactie is hoger; gebruik het daarom niet op ketens waar gas duur is, zoals Ethereum.

## Videotutorial

{% embed url="https://www.youtube.com/watch?v=N_6A1fiSdr8" %}

## Vereisten

1. Een EVM-wallet: MetaMask of een andere browserwallet die je doelnetwerk ondersteunt. Installatie: [MetaMask-wallet installeren](../fu-zhu-xin-xi/metamask-installation.md).
2. Kosten: op BSC zijn de platformkosten voor dit type **0.01 BNB**; op andere netwerken geldt wat de aanmaakpagina toont. Gas op de keten komt erbij.
3. Tokeninformatie: naam, symbool, decimalen (standaard 18) en totale voorraad. Decimalen en voorraad kun je na het on-chain zetten niet meer wijzigen.
4. Marketingwallet: het adres dat de marketingkosten ontvangt; met «Huidige wallet gebruiken» vul je het in één klik in.
5. Dividendinstellingen: exchange/route, pooltoken en dividendtoken. Gebruik voor het pooltoken en het dividendtoken een standaard ERC-20 zonder kosten; het dividendtoken kun je na de deployment niet meer wijzigen.

## Stappen

### 1. Kies een netwerk en verbind je wallet

Open de aanmaakpagina [https://www.gtokentool.com/tokenfactory?chainId=56](https://www.gtokentool.com/tokenfactory?chainId=56), kies in het netwerkmenu bovenaan een netwerk en klik rechtsboven op «Wallet verbinden». Kies **Injected** (een wallet als browserextensie, zoals MetaMask).

<figure><img src="../.gitbook/assets/en-bsc-network-2026-12.png" alt=""><figcaption><p>Kies een netwerk in het menu bovenaan</p></figcaption></figure>

<figure><img src="../.gitbook/assets/en-bsc-connect-2026-12.png" alt=""><figcaption><p>Kies Injected bij het verbinden van je wallet</p></figcaption></figure>

### 2. Kies «zwart gat»-dividend en vul de basisgegevens in

Klik in «Tokentype kiezen» op **«Zwart gat»-dividend** en vul de tokennaam, het symbool, de decimalen, de totale voorraad en het adres van het marketingwallet in.

<figure><img src="../.gitbook/assets/en-blackhole-form1-2026-12.png" alt=""><figcaption><p>Kies «zwart gat»-dividend en vul de basisgegevens in</p></figcaption></figure>

### 3. Vul het handelspaar en het dividend in

Kies onder «Handelspaar en dividend» de exchange/route, het pooltoken en het dividendtoken, bijvoorbeeld PancakeSwap V2 + BNB + BNB.

Onder «Functieopties» zet je naar behoefte schakelaars aan; elke schakelaar klapt open naar zijn eigen instellingen:

* **Opening**: direct openen of op een gepland tijdstip; laat je dit uit, dan blijft de handel na het maken gesloten en kun je die later in de console openen.
* **Aan- en verkoopkosten**: tarieven voor kopen en verkopen apart, naar rato verdeeld over het marketingwallet, het zwarte gat, de liquiditeitspool en het dividend.
* **Anti-bot**: adressen die binnen het opgegeven aantal seconden na de opening handelen, worden op de zwarte lijst gezet.
* **Houderadressen toevoegen**: bij elke transactie gaat een minimale tokenhoeveelheid naar een aantal willekeurige adressen.
* **Aankooplimiet inschakelen**: beperkt de omvang per aan- of verkoop en de maximale positie per adres.
* **Kosten bij overdrachten**: ook overboekingen tussen wallets worden belast (standaard worden alleen aan- en verkopen op een DEX belast).
* **Doorverwijzingsbonus**: een gebruiker stuurt 1 stuk van dit token naar een adres hoger in de keten om zich te koppelen en ontvangt per niveau een bonus.

<figure><img src="../.gitbook/assets/en-blackhole-form2-2026-12.png" alt=""><figcaption><p>Kies het handelspaar en het dividendtoken en zet naar behoefte functieopties aan</p></figcaption></figure>

### 4. Controleer de kosten en deploy

Scroll naar het onderdeel «Deployen» en controleer dat de servicekosten **0.01 BNB** zijn; de netwerkkosten van je wallet komen erbij. Klik op «Token maken», controleer in je wallet netwerk, platformkosten en gas, en wacht na het bevestigen tot de transactie on-chain staat.

<figure><img src="../.gitbook/assets/en-blackhole-fee-2026-12.png" alt=""><figcaption><p>Controleer de platformkosten en klik op «Token maken»</p></figcaption></figure>

### 5. Na de deployment

De pagina toont het contractadres en de ingang «Tokenbeheer». Na het maken kun je het token alleen overboeken, nog niet verhandelen; daarvoor voeg je eerst liquiditeit toe via de pooltool.

## Resultaat en aandachtspunten

* Het dividendtoken ligt bij de deployment vast en kan daarna niet meer worden gewijzigd.
* Het zwarte-gatadres heeft geen privésleutel (`0x000000000000000000000000000000000000dEaD`); burnen is onomkeerbaar.
* Standaard worden alleen aan- en verkopen op een DEX belast; zet je «kosten bij overdrachten» aan, dan worden overboekingen tussen wallets ook belast.
* Het dividend hangt af van echt handelsvolume en van daadwerkelijk burnen; bij weinig volume is het dividend klein.
* De logica is complex en de gas per transactie hoger dan bij een standaardtoken; gebruik het niet op ketens met dure gas.

## Veelgestelde vragen

### Q: Hoe wordt het dividend berekend?

**A:** Naar rato van ieders burn ten opzichte van het totale burnvolume op de hele keten: meer burnen betekent een groter aandeel. Dividendtoken en verdeelsleutel leg je bij de deployment vast.

### Q: Kan ik het dividendtoken wijzigen?

**A:** Nee. Het staat bij de deployment in het contract en kan daarna niet meer worden aangepast.

### Q: Worden overdrachten belast?

**A:** Standaard alleen aan- en verkopen op een DEX; overboekingen tussen wallets niet. Zet je «kosten bij overdrachten» aan, dan worden die ook belast.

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
