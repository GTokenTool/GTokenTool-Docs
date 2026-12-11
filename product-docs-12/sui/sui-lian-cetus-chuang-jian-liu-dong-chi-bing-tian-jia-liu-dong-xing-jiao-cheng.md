---
description: "Cetus-pool aanmaken op Sui: een CLMM-pool opzetten en van beginliquiditeit voorzien."
---

# Cetus-pool aanmaken en liquiditeit toevoegen op Sui

Cetus is een van de grotere gedecentraliseerde beurzen (DEX) in het Sui-ecosysteem. Het werkt vergelijkbaar met Uniswap V3 en het kernprotocol is CLMM (concentrated liquidity market maker). Deze handleiding laat de volledige flow zien om op Cetus een liquiditeitspool aan te maken en er beginliquiditeit in te storten.

Let op: Cetus kan geen AMM-pools aanmaken, alleen CLMM-pools.

## Videotutorial

{% embed url="https://www.youtube.com/watch?v=DC1uqo8N6UU" %}

## Vereisten

1. Installeer de Sui Wallet (tegenwoordig Slush) en maak een back-up: [Sui Wallet installeren en gebruiken](sui-wallet-qian-bao-an-zhuang-shi-yong-jiao-cheng.md).
2. Zet voldoende SUI in je wallet voor de gas.
3. Zorg voor de twee tokens waaruit het tokenpaar bestaat en controleer of je genoeg saldo hebt voor de beginliquiditeit.

<figure><img src="../.gitbook/assets/en-sui3-cetus-home.png" alt=""><figcaption></figcaption></figure>

## Stappen

### 1. Verbind je wallet

Open de officiële website van Cetus: [https://app.cetus.zone/](https://app.cetus.zone/) en klik rechtsboven op «Wallet verbinden».

<figure><img src="../.gitbook/assets/en-sui3-cetus-pools-connect.png" alt=""><figcaption></figcaption></figure>

Kies de wallet-app die je gebruikt:

<figure><img src="../.gitbook/assets/en-sui3-cetus-wallet-list.png" alt=""><figcaption></figcaption></figure>

Zodra de verbinding tot stand is, zie je rechtsboven je walletadres. Klik linksboven op **Earn** → **Pools**, of open direct [https://app.cetus.zone/pools](https://app.cetus.zone/pools):

{% embed url="https://app.cetus.zone/pools" %}

<figure><img src="../.gitbook/assets/en-sui3-cetus-earn-menu.png" alt=""><figcaption></figcaption></figure>

### 2. Ga naar de pagina om een pool aan te maken

<figure><img src="../.gitbook/assets/en-sui3-cetus-pools.png" alt=""><figcaption></figcaption></figure>

### 3. Kies het tokenpaar

<figure><img src="../.gitbook/assets/en-sui3-cetus-create-pool.png" alt=""><figcaption></figcaption></figure>

Bewerk het tokenpaar: klik op het token dat je wilt wijzigen om een ander token te kiezen; je kunt ook een tokenadres invoeren om te zoeken. In het voorbeeld zijn SUI en GToken (een eigen token) gekozen.

<figure><img src="../.gitbook/assets/en-sui3-cetus-token-search.png" alt=""><figcaption></figcaption></figure>

Klik na je keuze op continue om verder te gaan:

<figure><img src="../.gitbook/assets/en-sui3-cetus-fee-tier.png" alt=""><figcaption></figcaption></figure>

<figure><img src="../.gitbook/assets/en-sui3-cetus-price-range.png" alt=""><figcaption></figcaption></figure>

### 4. Kies het stortingsbedrag en zet de tokens in de pool

Geef het stortingsbedrag op; dit deel van de tokens gaat bij het afronden van de aanmaak de pool in:

<figure><img src="../.gitbook/assets/en-sui3-cetus-deposit-amounts.png" alt=""><figcaption></figcaption></figure>

Klik op aanmaken:

<figure><img src="../.gitbook/assets/en-sui3-cetus-create-button.png" alt=""><figcaption></figcaption></figure>

Controleer de poolinstellingen die je zojuist hebt gekozen en klik op de knop als alles klopt:

<figure><img src="../.gitbook/assets/en-sui3-cetus-preview.png" alt=""><figcaption></figcaption></figure>

Daarna verschijnt de transactiebevestiging van je wallet:

<figure><img src="../.gitbook/assets/image (462).png" alt=""><figcaption></figcaption></figure>

Zodra je de transactie bevestigt, zijn de pool en de liquiditeit aangemaakt:

<figure><img src="../.gitbook/assets/image (463).png" alt=""><figcaption></figcaption></figure>

### 5. Zoek de nieuwe pool op

Ga terug naar de pagina van stap 1, voer het tokenadres in en klik op «Alle pools». De Cetus-frontend heeft meestal ongeveer 3 minuten nodig om een nieuwe pool te tonen:

<figure><img src="../.gitbook/assets/en-sui3-cetus-pool-search.png" alt=""><figcaption></figcaption></figure>

Je vindt dan de pool die je zojuist hebt aangemaakt:

<figure><img src="../.gitbook/assets/en-sui3-cetus-pool-results.png" alt=""><figcaption></figcaption></figure>

## Resultaat en belangrijke opmerkingen

* Na het bevestigen van de transactie is de pool aangemaakt; de liquiditeit wordt gestort zodra de transactie is bevestigd.
* Cetus kan alleen CLMM-pools aanmaken; heb je een AMM-pool nodig, gebruik dan een ander platform.
* Het kan ongeveer 3 minuten duren voordat een nieuwe pool in de frontend verschijnt; dat is normaal.
* Deze flow verloopt via het externe Cetus-platform; gas en poolregels volgen de meldingen op de Cetus-pagina.

## Veelgestelde vragen (FAQ)

### Q: Waarom kan ik geen AMM-pool aanmaken?

**A:** Cetus ondersteunt alleen CLMM-pools met geconcentreerde liquiditeit, geen traditionele AMM-pools. Voor een AMM-pool heb je een platform nodig dat AMM ondersteunt.

### Q: Ik zie de pool niet in de frontend na het aanmaken?

**A:** De Cetus-frontend loopt ongeveer 3 minuten achter. Wacht even en zoek opnieuw op het tokenadres.

### Q: Komt het stortingsbedrag meteen in de pool?

**A:** Ja. Bij het bevestigen van de aanmaaktransactie gaat het opgegeven aantal tokens mee de pool in.

## Verbind met GTokenTool

* **Telegram-community**: [Word lid van de officiële groep](https://t.me/gtokentool)
* **Twitter (X)**: [Volg het laatste nieuws](https://x.com/gtokentool)
* **Officiële documentatie**: [Lees de GitBook-docs](https://docs.gtokentool.com/)
* **Open source**: [Bekijk de GitHub-repository](https://github.com/Gtokentool/docs/blob/master/SUMMARY.md)
* **Videohandleidingen**: [Abonneer je op het YouTube-kanaal](https://www.youtube.com/@GTokenTool)

> **Risicowaarschuwing en disclaimer**
>
> GTokenTool behoudt zich het recht voor deze kennisgeving op elk moment, naar eigen goeddunken en om welke reden dan ook te wijzigen, te veranderen of in te trekken, zonder voorafgaande kennisgeving.
>
> Bovenstaande informatie dient uitsluitend ter referentie. GTokenTool doet geen aanbevelingen en geeft geen garanties met betrekking tot virtuele assets, producten of promoties op dit platform. De prijzen van virtuele assets zijn zeer volatiel; beleggen en handelen in virtuele assets brengt grote risico's met zich mee. **Investeer voorzichtig.**
