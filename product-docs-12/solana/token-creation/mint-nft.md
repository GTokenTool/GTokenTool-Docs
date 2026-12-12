---
description: "Maak een NFT op Solana: kies de NFT-modus, upload een afbeelding, vul naam en beschrijving in en stel de rechten in."
---

# Solana NFT maken

**[Tool openen](https://sol.gtokentool.com/nl/Token/createToken)** <!-- tool-cta -->

Met de NFT-functie van GTokenTool mint je een NFT (non-fungible token) op Solana: je uploadt een afbeelding, vult naam, symbool en beschrijving in en bevestigt. Daarna staat er een uniek digitaal verzamelobject on-chain. De tool volgt de officiële Metaplex-standaard, dus je hoeft de details van het protocol niet te kennen en geen code te schrijven.

Geschikt voor digitale kunstenaars die werk uitbrengen, projecten die NFT-toegangsbewijzen of lidkaarten maken, en gewone gebruikers die hun eigen on-chain aandenken willen minten. Wil je een versie met schermafbeeldingen per stap, lees dan [Een NFT maken op Solana](solana-mint-nft.md).

## Videotutorial

{% embed url="https://youtu.be/Ld5lywJEUQw?si=qwP-sdUb3izH-Psy" %}

## Vereisten

1. Een Solana-wallet ([Phantom-wallet installeren](https://docs.gtokentool.com/solana/auxiliary-tutorial/phantom-wallet-installation)).
2. De servicekosten van het platform zijn 0.05 SOL. Met huur van accounts, netwerkkosten en andere bijkomende kosten heeft je wallet meer nodig dan 0.05 SOL, vaak ongeveer 0.07 SOL. Wat de pagina vlak voor het versturen aangeeft, is bepalend.
3. Een VPN of vergelijkbare tool, zodat je verbinding naar Solana stabiel blijft.
4. De NFT-afbeelding (die je als logo uploadt) en de bijbehorende informatie.
5. Werk je op je telefoon, gebruik dan Phantom of de OKX Web3-wallet. TP Wallet werkt niet: daarmee kun je geen logo uploaden.

## Stappen

### 1. Phantom-wallet verbinden

Open de tokenmaker: [https://sol.gtokentool.com/zh-CN/Token/createToken](https://sol.gtokentool.com/zh-CN/Token/createToken)

Klik op “Wallet verbinden”, bevestig de verbinding in je wallet en kies bij de netwerknode **Main** (mainnet). De schermafbeelding hieronder is gemaakt op testnet; kies bij het echte werk Main.

<figure><img src="../../.gitbook/assets/en-soltokb-create-connect.png" alt=""><figcaption><p>Wallet verbinden en mainnet kiezen</p></figcaption></figure>

### 2. De NFT-modus kiezen en de NFT-info invullen

Kies bij “Tokenmodus” de optie “NFT”; de pagina toont dan de velden voor een NFT. Upload de afbeelding en vul het volgende in:

<figure><img src="../../.gitbook/assets/en-soltokb-nft-mode.png" alt=""><figcaption><p>NFT-modus kiezen</p></figcaption></figure>

**Volledige NFT-naam**: de naam van de NFT, maximaal 32 tekens.

**NFT-symbool**: de afkorting van de NFT, maximaal 10 tekens.

**NFT-beschrijving**: een toelichting op deze NFT.

### 3. Contactgegevens toevoegen (optioneel)

Wil je de socials van het project tonen, zet dan “`Contactgegevens toevoegen`” aan en vul alleen de velden in die je nodig hebt.

<figure><img src="../../.gitbook/assets/en-soltokb-nft-social.png" alt=""><figcaption><p>Contactgegevens toevoegen</p></figcaption></figure>

**Officiële website**: link naar de website van het project.

**Telegram**: je Telegram-link.

**Twitter**: je Twitter- (X-)link.

**Discord**: je Discord-link.

### 4. Geavanceerde opties instellen (optioneel)

Na het openen van de geavanceerde opties bepaal je of je bij het aanmaken afstand doet van de volgende rechten:

<figure><img src="../../.gitbook/assets/en-soltokb-nft-advanced.png" alt=""><figcaption><p>Rechten instellen</p></figcaption></figure>

* **Afstand doen van updaterecht**: daarna kun je de metadata van de NFT (naam, symbool, afbeelding enz.) niet meer wijzigen.
* **Afstand doen van bevriesrecht**: daarna kun je tokens in wallets van houders niet meer bevriezen.
* **Afstand doen van mintrecht**: daarna kun je geen extra exemplaren meer minten.

### 5. Op “Confirm” klikken en de NFT aanmaken

Controleer alle gegevens en klik op “`Confirm`”. Je wallet vraagt om de transactie te bevestigen; klik daar op “`Confirm`” om de kosten te betalen. Daarmee is de NFT aangemaakt.

<figure><img src="../../.gitbook/assets/en-soltokb-nft-deploy.png" alt=""><figcaption><p>Bevestigen in de wallet</p></figcaption></figure>

### 6. De NFT-info bekijken

Na het aanmaken toont de pagina het contractadres van de NFT; je kunt het met één klik kopiëren.

<figure><img src="../../.gitbook/assets/image (438).png" alt=""><figcaption><p>Contractadres in beeld</p></figcaption></figure>

Daarna ga je naar “`Token beheren`” en zoek je de NFT in de NFT-lijst om hem verder te beheren. Je kunt het contractadres ook direct opzoeken in het zoekveld boven aan de pagina, of het adres opzoeken in de Solana-block-explorer [https://solscan.io](https://solscan.io).

<figure><img src="../../.gitbook/assets/Snipaste_2025-08-25_13-07-10.png" alt=""><figcaption><p>Tokeninfo in de block explorer</p></figcaption></figure>

## Resultaat en aandachtspunten

* Je ziet een contractadres en je vindt de NFT terug in de NFT-lijst onder “Token beheren” of op Solscan: dan is het aanmaken gelukt.
* Rechten die je opgeeft, komen niet terug. Denk daar vooraf goed over na.

## Veelgestelde vragen (FAQ)

### Q: Moet het contract open source zijn om een NFT op Solana te maken?

**A:** Nee. Een token op Solana is een account dat met het officiële, al gepubliceerde programma wordt aangemaakt; alle SPL-tokens gebruiken hetzelfde programma.

### Q: Waarom toont mijn wallet na het aanmaken een onbekend token of geen afbeelding?

**A:** De informatie in Phantom loopt soms achter; het duurt even voordat logo en naam verschijnen. Zoek het contractadres in een Solana-explorer om de gegevens alvast te controleren.

### Q: Kost het uploaden van een afbeelding geld?

**A:** Nee. Het platform slaat afbeeldingen op via IPFS, dus uploaden is gratis.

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
