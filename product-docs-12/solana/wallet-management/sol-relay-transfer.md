---
description: "Stuur SOL via meerdere lokaal gegenereerde tussenadressen in meerdere stappen; servicekosten 0.0001 SOL per tussenadres."
---

# SOL doorsturen via tussenadressen

**[Tool openen](https://sol.gtokentool.com/nl/walletManagement/relayTransfer)** <!-- tool-cta -->

Met de tool **doorsturen via tussenadressen** (in de navigatie onder **bulktools**) stuurt GTokenTool SOL van je betaalwallet via een aantal lokaal gegenereerde tussenadressen naar het uiteindelijke ontvangstadres. Handig als je het directe verband tussen verzender en ontvanger wilt verkleinen.

De servicekosten bedragen **0.0001 SOL per tussenadres**. Daar komen per stap netwerkkosten van ongeveer **0.000005 SOL** bij en optioneel een Jito-tip (standaard 0.0001, of 0.0003 voor snel, 0.0008 voor extra snel, of een eigen bedrag). Wat aankomt is ongeveer: ingevoerd bedrag − servicekosten × aantal tussenstappen − netwerkkosten per stap − Jito-tip per stap.

## Vereisten

1. Een Solana-wallet ([installatiehandleiding voor de Phantom-wallet](https://docs.gtokentool.com/solana/auxiliary-tutorial/phantom-wallet-installation)) of de privésleutel van de betaalwallet.
2. Het uiteindelijke ontvangstadres (controleer het meerdere keren; kopieer het niet uit een onbekende lijst met "recente transacties").
3. Genoeg SOL in de betaalwallet: voor het over te maken bedrag, de servicekosten, de netwerkkosten en de Jito-tip.
4. Kies netwerk **Solana Mainnet**. Op de schermafbeeldingen is soms geen echte verbinding te zien; kies in de praktijk mainnet.

## Stappen

### 1. Open doorsturen en kies de betaalbron

Open de pagina: [https://sol.gtokentool.com/zh-CN/walletManagement/relayTransfer](https://sol.gtokentool.com/zh-CN/walletManagement/relayTransfer)

Voor de betaalwallet kies je "Wallet" of "Privésleutel". Na het verbinden of importeren kun je op "Vernieuwen" klikken.

<figure><img src="../../.gitbook/assets/en-solwal-relay-source.png" alt="Betaalbron"><figcaption><p>Betaalbron: wallet of privésleutel; rechts de route</p></figcaption></figure>

### 2. Vul het bedrag, het aantal stappen en het eindadres in

* **Bedrag**: bijvoorbeeld standaard 0.1 SOL.
* **Eindwallet**: het adres waar het geld uiteindelijk aankomt.
* **Aantal stappen**: snelkeuzes 10 / 50 / 100 / 200 / 500, of een eigen aantal (dit is het aantal tussenadressen).

Daaronder zie je de geschatte GAS-kosten, de geschatte servicekosten en het geschatte bedrag dat aankomt. Zorg dat er genoeg aankomt (een te klein bedrag kan tot een mislukking leiden).

<figure><img src="../../.gitbook/assets/en-solwal-relay-params.png" alt="Transactieparameters"><figcaption><p>Bedrag, eindwallet en aantal stappen</p></figcaption></figure>

### 3. Jito-tip en terugdraaien instellen (optioneel)

Voor de tip kies je standaard 0.0001, snel 0.0003, extra snel 0.0008 of een eigen bedrag. "Transactie terugdraaien" staat standaard uit; zet je het aan, dan betaal je bij een mislukking geen GAS, maar wel een hogere Jito-bundeltip (volgens de pagina in de praktijk ongeveer 0.0008 SOL of meer). Meestal is het beter om dit uit te laten.

<figure><img src="../../.gitbook/assets/en-solwal-relay-tip.png" alt="Geavanceerde instellingen"><figcaption><p>Transactie terugdraaien en Jito-tip</p></figcaption></figure>

### 4. Genereer de tussenwallets en sla de herstelzin op

Klik op "Tussenwallets genereren". De tool bouwt de route **lokaal** op.

{% hint style="danger" %}
Download of bewaar de herstelzin van de tussenwallets meteen offline. Een herstelzin is gelijk aan een privésleutel. Ga je door zonder op te slaan en raakt de transactie onderbroken, dan kan je geld op een tussenadres blijven steken en is het lastig terug te halen. Met "Heb je al een herstelzin? Taak hervatten" kun je na een onderbreking verdergaan.
{% endhint %}

<figure><img src="../../.gitbook/assets/en-solwal-relay-generate.png" alt="Tussenwallets genereren"><figcaption><p>Tussenwallets genereren; met "Taak hervatten" ga je verder na een onderbreking</p></figcaption></figure>

<figure><img src="../../.gitbook/assets/en-solwal-relay-restore-modal.png" alt="Onderbroken taak hervatten"><figcaption><p>Een onderbroken taak hervatten: plak de 12 of 24 woorden</p></figcaption></figure>

### 5. Controleer de route en start de transactie

De route ziet er zo uit: start → N tussenadressen → eindpunt. Controleer nogmaals dat je de herstelzin hebt opgeslagen en dat het ontvangstadres klopt, start de transactie en onderteken in je wallet. De kostenregel: **0.0001 SOL per adres**.

<figure><img src="../../.gitbook/assets/en-solwal-relay-path.png" alt="Route en geschatte kosten"><figcaption><p>Route en geschatte kosten</p></figcaption></figure>

{% hint style="info" %}
Deze tool werkt lokaal. Bewaar de herstelzin van de tussenwallets offline; het platform bewaart hem niet voor je.
{% endhint %}

## Resultaat en aandachtspunten

* Als het eindadres ongeveer het geschatte bedrag aan SOL ontvangt en je de route op [Solscan](https://solscan.io) kunt volgen, is de transactie klaar.
* De werkelijke netwerkkosten kunnen iets afwijken.
* Ben je de herstelzin van de tussenwallets kwijt en is de taak onderbroken, dan kun je mogelijk niet verder en het achtergebleven geld niet terughalen.

## Veelgestelde vragen

### V: Wat is het verschil met een gewone transactie?

**A:** Een gewone transactie gaat direct van A naar B; doorsturen via tussenadressen laat het geld eerst langs meerdere lokaal gegenereerde adressen gaan voordat het op het eindpunt aankomt.

### V: Moet ik elk tussenadres vooraf SOL sturen?

**A:** Nee. De tool voert de route uit; zorg alleen dat het saldo van de betaalwallet alle kosten en het bedrag zelf dekt.

### V: Wat als het halverwege mislukt?

**A:** Heb je de herstelzin opgeslagen, gebruik dan "Heb je al een herstelzin? Taak hervatten" om verder te gaan. Zonder back-up is het risico groot.

## Verbind met GTokenTool

* **Telegram-community**: [Word lid van de officiële groep](https://t.me/gtokentool)
* **Twitter (X)**: [Volg de laatste updates](https://x.com/gtokentool)
* **Officiële documentatie**: [Bekijk de GitBook-documentatie](https://docs.gtokentool.com/)
* **Open source**: [Bezoek de GitHub-repository](https://github.com/Gtokentool/docs/blob/master/SUMMARY.md)
* **Videotutorials**: [Abonneer je op het YouTube-kanaal](https://www.youtube.com/@GTokenTool)

> **Risicowaarschuwing en disclaimer**
>
> GTokenTool behoudt zich het recht voor om deze kennisgeving op elk moment en naar eigen goeddunken, om welke reden dan ook, te wijzigen, aan te passen of in te trekken, zonder voorafgaande kennisgeving.
>
> De informatie hierboven is uitsluitend bedoeld als referentie. GTokenTool doet geen aanbeveling en geeft geen garantie met betrekking tot virtuele activa, producten of promoties op dit platform. De prijzen van virtuele activa schommelen sterk; beleggen en handelen in virtuele activa brengt grote risico's met zich mee. **Beleg voorzichtig.**
