---
description: "Stap voor stap een NFT maken op Solana, in de volgorde van het scherm: wallet verbinden, afbeelding uploaden, gegevens invullen, rechten instellen en bevestigen."
hidden: true
---

# Een NFT maken op Solana

**[Tool openen](https://sol.gtokentool.com/nl/Token/createToken)** <!-- tool-cta -->

Deze pagina volgt de volgorde van het aanmaakscherm en legt stap voor stap uit hoe je met GTokenTool een NFT op Solana maakt: wallet verbinden, NFT-modus kiezen, afbeelding uploaden, gegevens invullen, rechten instellen en tot slot bevestigen. Bij elke stap staat een schermafbeelding, handig als je dit voor het eerst doet.

Het is dezelfde functie als in [Solana NFT maken](mint-nft.md); die pagina heeft ook een videodemonstratie.

## Vereisten

1. Een Solana-wallet ([Phantom-wallet installeren](https://docs.gtokentool.com/solana/auxiliary-tutorial/phantom-wallet-installation)).
2. De servicekosten van het platform zijn 0.05 SOL. Met huur van accounts, netwerkkosten en andere bijkomende kosten heeft je wallet meer nodig dan 0.05 SOL. Wat de pagina vlak voor het versturen aangeeft, is bepalend.
3. Een VPN of vergelijkbare tool, zodat je verbinding naar Solana stabiel blijft.
4. De NFT-afbeelding (die je als logo uploadt) en de bijbehorende informatie.
5. Werk je op je telefoon, gebruik dan Phantom of de OKX Web3-wallet. TP Wallet werkt niet: daarmee kun je geen logo uploaden.

## Stappen

### 1. Phantom-wallet verbinden

Open de tokenmaker: [https://sol.gtokentool.com/zh-CN/Token/createToken](https://sol.gtokentool.com/zh-CN/Token/createToken), klik op “Wallet verbinden” en kies bij de netwerknode **Main** (mainnet). De schermafbeelding hieronder is gemaakt op testnet; kies bij het echte werk Main.

<figure><img src="../../.gitbook/assets/Snipaste_2025-04-15_14-36-13.png" alt=""><figcaption><p>Wallet verbinden en netwerk kiezen</p></figcaption></figure>

Na een klik op “Wallet verbinden” verschijnt een venster om een wallet te kiezen. Kies Phantom en bevestig de verbinding in je wallet. Je wallet heeft genoeg SOL nodig voor de servicekosten van 0.05 SOL plus huur van accounts, netwerkkosten en andere bijkomende kosten; het exacte bedrag staat op de pagina vlak voor het versturen.

<figure><img src="../../.gitbook/assets/Snipaste_2025-04-15_14-37-11.png" alt=""><figcaption><p>Phantom kiezen</p></figcaption></figure>

Zodra de verbinding staat, zie je je walletadres rechtsboven op de pagina.

<figure><img src="../../.gitbook/assets/Snipaste_2025-04-15_14-37-23.png" alt=""><figcaption><p>Walletadres rechtsboven</p></figcaption></figure>

### 2. De NFT-modus kiezen

Open de lijst “Tokenmodus” en kies “NFT”. De pagina toont dan de velden voor een NFT.

<figure><img src="../../.gitbook/assets/Snipaste_2025-04-15_14-39-09.png" alt=""><figcaption><p>NFT-modus kiezen</p></figcaption></figure>

### 3. De NFT-afbeelding uploaden

Klik op het logogebied en kies de afbeelding voor je NFT. De pagina adviseert 1000×1000 pixels en ondersteunt png, jpg en gif. Lukt het uploaden niet, wissel dan van netwerk en probeer opnieuw. Na een geslaagde upload zie je de afbeelding en de bestandsnaam in het uploadgebied.

<figure><img src="../../.gitbook/assets/Snipaste_2025-04-15_14-40-06.png" alt=""><figcaption><p>NFT-afbeelding uploaden</p></figcaption></figure>

### 4. De NFT-info invullen

<figure><img src="../../.gitbook/assets/Snipaste_2025-04-15_14-41-36.png" alt=""><figcaption><p>NFT-info invullen</p></figcaption></figure>

**Volledige NFT-naam**: de naam van de NFT, maximaal 32 tekens.

**NFT-symbool**: de afkorting van de NFT, maximaal 10 tekens.

**NFT-beschrijving**: een toelichting op deze NFT.

### 5. De optionele velden invullen

Alles hieronder is optioneel; wat je niet nodig hebt, laat je leeg:

<figure><img src="../../.gitbook/assets/Snipaste_2025-04-15_14-44-41.png" alt=""><figcaption><p>Optionele velden invullen</p></figcaption></figure>

**Officiële website**: link naar de website van het project.

**Telegram**: je Telegram-link.

**Twitter**: je Twitter- (X-)link.

**Discord**: je Discord-link.

**Tags**: maximaal 5. Typ de tag en klik op “Toevoegen” om hem toe te voegen; een tag die niet past kun je verwijderen.

### 6. Geavanceerde opties instellen (optioneel)

Na het aanzetten van “Geavanceerde opties” bepaal je of je bij het aanmaken afstand doet van de volgende rechten:

<figure><img src="../../.gitbook/assets/Snipaste_2025-04-15_14-47-21.png" alt=""><figcaption><p>Geavanceerde opties</p></figcaption></figure>

**Afstand doen van updaterecht**: daarna kun je de metadata van de NFT (naam, symbool, afbeelding enz.) niet meer wijzigen.

**Afstand doen van bevriesrecht**: daarna kun je tokens in wallets van houders niet meer bevriezen.

### 7. Op “Bevestigen” klikken en het aanmaken afronden

Controleer alle gegevens, klik op “Bevestigen” en bevestig de betaling in het walletvenster dat verschijnt. Na het aanmaken verschijnt een venster “Token succesvol aangemaakt” met het contractadres, dat je kunt kopiëren.

<figure><img src="../../.gitbook/assets/Snipaste_2025-04-15_14-54-10.png" alt=""><figcaption><p>Aanmaken gelukt; het contractadres staat in beeld</p></figcaption></figure>

## Resultaat en aandachtspunten

* Zie je een venster met “Token succesvol aangemaakt” en het contractadres, dan is de NFT aangemaakt. Je kunt het adres opzoeken in de Solana-block-explorer [https://solscan.io](https://solscan.io).
* Rechten die je opgeeft, komen niet terug. Denk daar vooraf goed over na.
* Dat je wallet de afbeelding of naam nog niet toont, komt meestal doordat de walletinfo achterloopt; je kunt het eerst in de block explorer controleren.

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
