---
description: "Liquiditeit toevoegen aan een handelspaar op Uniswap V2"
---

# Liquiditeit toevoegen op Uniswap

Uniswap is de meest gebruikte gedecentraliseerde beurs op Ethereum. Deze handleiding volgt de standaardroute van Uniswap V2: je vormt een handelspaar van je token met ETH (of een ander token) en voegt daar liquiditeit aan toe.

## Vereisten

1. Een EVM-wallet (zoals MetaMask), met de twee assets die je wilt toevoegen.
2. Genoeg ETH in de wallet om de gas te betalen.
3. Het tokencontractadres, zodat je geen nep-token met dezelfde naam kiest.
4. De liquiditeitspagina van Uniswap V2.

## Stappen

### 1. Open de pagina van Uniswap om liquiditeit aan te maken en verbind je wallet

[Klik hier voor de pagina waar je op Uniswap liquiditeit toevoegt](https://app.uniswap.org/positions/create/v2)

Klik na het openen rechtsboven op wallet verbinden.

<figure><img src=".gitbook/assets/en-misc-uniswap-connect-modal.png" alt=""><figcaption><p>Uniswap openen</p></figcaption></figure>

<figure><img src=".gitbook/assets/en-misc-uniswap-wallet-list.png" alt=""><figcaption><p>Wallet verbinden</p></figcaption></figure>

### 2. Kies V2

V2 is de oudere versie van Uniswap met een eenvoudige interface en bediening; ideaal als je voor het eerst liquiditeit toevoegt.

### 3. Voer de adressen van het handelspaar in

Kies of plak de contractadressen van beide tokens en vorm zo het paar waarvoor je liquiditeit levert.

### 4. Voer de aantallen in die je wilt toevoegen

Vul volgens de aanwijzingen op de pagina de aantallen van beide tokens in; het systeem rekent op basis van de huidige poolverhouding uit hoeveel je van de andere kant nodig hebt.

### 5. Controleren en aanmaken

Klik op «Review», klik na controle op «Create» en bevestig de transactie ten slotte in je wallet.

<figure><img src=".gitbook/assets/en-misc-uniswap-amounts.png" alt="" width="375"><figcaption><p>Aantallen invoeren</p></figcaption></figure>

<figure><img src=".gitbook/assets/image (401).png" alt="" width="360"><figcaption><p>Bevestigen in de wallet</p></figcaption></figure>

## Resultaat en belangrijke opmerkingen

* Na het toevoegen krijg je LP-tokens en verdien je naar rato de transactiekosten van dat handelspaar.
* De eerste keer dat je voor een token liquiditeit toevoegt, moet je meestal eerst goedkeuren (Approve) en daarna het toevoegen bevestigen.
* Bij het opheffen krijg je beide tokens in de verhouding van dat moment terug; de aantallen kunnen afwijken van wat je stortte. Dat is impermanent loss.
* Elke stap kost gas; controleer bedrag en contractadres in je wallet voordat je bevestigt.

## Veelgestelde vragen (FAQ)

### Q: Wat gebeurt er met mijn bezit als ik liquiditeit toevoeg?

**A:** Je krijgt LP-tokens en verdient naar rato de transactiekosten van het handelspaar (meestal 0.3%). De opbrengst wordt automatisch in de pool opgebouwd en je neemt die mee bij het opheffen.

### Q: Waarom is de knop om liquiditeit toe te voegen grijs?

**A:** Mogelijke oorzaken:

* Er is geen wallet verbonden (zoals MetaMask).
* Het tokensaldo is te laag.
* Het contract heeft nog geen toestemming om het token te gebruiken.
* Het ingevoerde aantal is 0 of ongeldig.

### Q: Waarom krijg ik bij het opheffen minder tokens terug dan ik stortte?

**A:** Dat kan komen door impermanent loss of door prijsbewegingen. Stijgt de prijs van één token flink, dan krijg je bij het opheffen meer van het gedaalde token en minder van het gestegen token.

### Q: Kan ik er na het toevoegen altijd weer uit?

**A:** Ja, maar je betaalt gas. Bij het opheffen krijg je beide tokens in de verhouding van dat moment terug (inclusief de opgebouwde transactiekosten).

### Q: Waarom staat er een «-» bij één token in het handelspaar?

**A:** Mogelijk is het een nieuw token of ontbreekt er liquiditeit. Wees voorzichtig: zulke pools kunnen zeer riskant zijn.

## Volg GTokenTool

* **Telegram-community**: [Word lid van de officiële groep](https://t.me/gtokentool)
* **Twitter (X)**: [Volg ons voor het laatste nieuws](https://x.com/gtokentool)
* **Officiële documentatie**: [Bekijk de Gitbook-documentatie](https://docs.gtokentool.com/)
* **Open source**: [Bezoek de GitHub-repository](https://github.com/GTokenTool/GTokenTool-Docs)
* **Videotutorials**: [Abonneer je op het YouTube-kanaal](https://www.youtube.com/@GTokenTool)

> **Risicowaarschuwing en disclaimer**
>
> GTokenTool behoudt zich het recht voor deze aankondiging op elk moment, naar eigen goeddunken en om welke reden dan ook te wijzigen of in te trekken, zonder voorafgaande kennisgeving.
>
> Bovenstaande informatie is uitsluitend bedoeld als algemene informatie. GTokenTool doet geen aanbeveling of garantie met betrekking tot virtuele activa, producten of acties op dit platform. De prijzen van virtuele activa schommelen sterk en het verhandelen ervan brengt grote risico's met zich mee. **Investeer verstandig.**
