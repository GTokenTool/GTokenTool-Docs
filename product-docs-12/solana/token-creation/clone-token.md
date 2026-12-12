---
description: "Voer het contractadres van een bestaand token in, laat de gegevens automatisch inlezen en maak na aanpassing in één klik een nieuw, zelfstandig token."
---

# Solana-token klonen

**[Tool openen](https://sol.gtokentool.com/nl/Token/cloneToken)** <!-- tool-cta -->

De kloontool van GTokenTool leest de parameters van een bestaand Solana-token (naam, symbool, decimalen, totale supply, beschrijving, logo enz.) en vult die automatisch in het formulier in. Je past aan wat je wilt en maakt met één klik een nieuw token aan, zonder code en zonder het risico op typefouten bij het handmatig overtypen.

Het gekloonde token is volledig nieuw en zelfstandig: het contractadres verschilt van het origineel en on-chain is er geen enkele band tussen beide. Handig voor projecten en ontwikkelaars die snel een vergelijkbaar token willen uitbrengen, of iets willen prototypen of testen.

## Videotutorial

{% embed url="https://youtu.be/MtE9KJR7yBw" %}

## Vereisten

1. Een computer of telefoon.
2. Een Solana-wallet ([Phantom-wallet installeren](https://docs.gtokentool.com/solana/auxiliary-tutorial/phantom-wallet-installation)).
3. De servicekosten van het platform zijn 0.05 SOL. Met huur van accounts, netwerkkosten en andere bijkomende kosten heeft je wallet meer nodig dan 0.05 SOL, vaak ongeveer 0.15 SOL. Wat de pagina vlak voor het versturen aangeeft, is bepalend.
4. Het contractadres van het token dat je wilt klonen (een geldig Solana-tokenadres).
5. Een stabiele verbinding. Lukt een actie niet, probeer dan een stabieler netwerk of zet je VPN in de globale modus.

## Stappen

### 1. Je wallet verbinden

Open de kloonpagina: [https://sol.gtokentool.com/zh-CN/Token/cloneToken](https://sol.gtokentool.com/zh-CN/Token/cloneToken)

Rechtsboven op de pagina kun je van taal wisselen. Kies de netwerknode **Main**, klik op wallet verbinden en bevestig in je wallet. De schermafbeelding hieronder is gemaakt op testnet; kies bij het echte werk Main.

<figure><img src="../../.gitbook/assets/Snipaste_2026-12-08_16-28-19.png" alt=""><figcaption><p>Wallet verbinden en netwerk kiezen</p></figcaption></figure>

### 2. Het contractadres van het token invoeren

Plak het contractadres van het token dat je wilt klonen in het invoerveld.

<figure><img src="../../.gitbook/assets/Snipaste_2026-12-08_16-28-56.png" alt=""><figcaption><p>Tokenadres invoeren</p></figcaption></figure>

Weet je het contractadres nog niet, dan vind je het op een platform met marktdata of on-chain. Hier zie je waar het contractadres op een paar veelgebruikte platforms staat:

AVE ([https://ave.ai](https://ave.ai)):

<figure><img src="../../.gitbook/assets/1 (49).png" alt=""><figcaption><p>Pagina van AVE</p></figcaption></figure>

Dexscreener ([https://dexscreener.com](https://dexscreener.com)):

<figure><img src="../../.gitbook/assets/2 (42).png" alt=""><figcaption><p>Pagina van Dexscreener</p></figcaption></figure>

GMGN ([https://gmgn.ai](https://gmgn.ai)):

<figure><img src="../../.gitbook/assets/3 (38).png" alt=""><figcaption><p>Pagina van GMGN</p></figcaption></figure>

PUMP ([https://pump.fun](https://pump.fun)):

<figure><img src="../../.gitbook/assets/4 (32).png" alt=""><figcaption><p>Pagina van PUMP</p></figcaption></figure>

### 3. De ingelezen tokeninfo bekijken

Zodra je een adres invoert, leest de tool de gegevens van het originele token in en vult die in het formulier: volledige naam, symbool, decimalen, totale supply, beschrijving en logo. Controleer het resultaat en zorg dat dit het token is dat je wilt klonen.

<figure><img src="../../.gitbook/assets/Snipaste_2026-12-08_16-29-44.png" alt=""><figcaption><p>Tokeninfo bekijken</p></figcaption></figure>

### 4. De kloongegevens en rechten aanpassen

Pas aan wat je nodig hebt, bijvoorbeeld een andere volledige naam of een nieuw logo (aanbevolen formaat 1000×1000 pixels, png, jpg of gif; kun je geen afbeelding uploaden, wissel dan van netwerk). Velden die je niet wilt wijzigen laat je zoals ze zijn.

Bepaal daarna bij de rechten of je afstand doet van het update-, bevries- en mintrecht. Die rechten werken hetzelfde als bij een gewoon token; zie het onderdeel “Geavanceerde opties” in [Solana-token maken in één klik](token-creation.md).

<figure><img src="../../.gitbook/assets/Snipaste_2026-12-08_16-29-44.png" alt=""><figcaption><p>Tokeninfo aanpassen</p></figcaption></figure>

### 5. Versturen en het klonen afronden

Controleer de gegevens en verstuur ze. Wanneer je wallet om bevestiging van de transactie vraagt, klik je op “`Confirm`”. Daarna verschijnt een venster met het adres van het nieuwe token.

<figure><img src="../../.gitbook/assets/Snipaste_2026-12-08_16-30-59.png" alt=""><figcaption><p>Bevestigen in de wallet</p></figcaption></figure>

<figure><img src="../../.gitbook/assets/Snipaste_2026-12-08_16-31-57.png" alt=""><figcaption><p>Tokencontractadres in beeld</p></figcaption></figure>

## Resultaat en aandachtspunten

* Je ziet een venster met het adres van het nieuwe token en je vindt het token terug op de pagina “Token beheren”: dan is het klonen gelukt.
* Het contractadres van het nieuwe token verschilt van het origineel; het is een volledig zelfstandig token.
* Rechten die je opgeeft, komen niet terug. Controleer de rechten dus voordat je verstuurt.

## Veelgestelde vragen (FAQ)

### Q: Krijgt het gekloonde token hetzelfde contractadres (CA)?

**A:** Nee. Op Solana wordt het contractadres (mint address) van elk token uit een eigen sleutelpaar gegenereerd en is dus uniek. Zelfs met exact dezelfde metadata krijgt je gekloonde token een heel nieuw contractadres; het is een zelfstandig project zonder enige on-chain band met het origineel.

### Q: Wat kost het klonen van een token?

**A:** De tarieven zijn gelijk aan die voor een gewoon token: 0.05 SOL servicekosten. Daarnaast betaal je een beetje netwerkkosten en huur van accounts, dus je wallet heeft meer nodig dan 0.05 SOL. Wat de pagina vlak voor het versturen aangeeft, is bepalend.

### Q: Kan ik een Token-2022-token klonen?

**A:** Ja. De kloontool kopieert vooral de metadata van SPL-tokens; Token-2022-tokens worden ook ondersteund.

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
