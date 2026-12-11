---
description: "Liquiditeit toevoegen en verwijderen op Cetus voor Sui: een positie in een bestaande pool vergroten of verkleinen."
---

# Liquiditeit toevoegen en verwijderen op Cetus

Deze handleiding laat zien hoe je liquiditeit toevoegt aan of verwijdert uit een bestaande liquiditeitspool op Cetus. Controleer vooraf of je wallet met het juiste netwerk is verbonden en of er genoeg saldo is om de gas te betalen.

## Videotutorial

{% embed url="https://www.youtube.com/watch?v=DC1uqo8N6UU" %}

## Vereisten

1. Installeer de Sui Wallet (tegenwoordig Slush) en maak een back-up: [Sui Wallet installeren en gebruiken](sui-wallet-qian-bao-an-zhuang-shi-yong-jiao-cheng.md).
2. Zet je wallet op mainnet en zorg voor voldoende SUI om de gas te betalen.
3. Zorg voor de tokens waarmee je liquiditeit wilt toevoegen, of heb al een positie in de pool.

## Stappen

### 1. Bekijk de pool

Open [https://app.cetus.zone/pools](https://app.cetus.zone/pools):

{% embed url="https://app.cetus.zone/pools" %}

Voer het tokenadres in en klik op «Alle pools»:

<figure><img src="../.gitbook/assets/en-sui3-cetus-pool-search.png" alt=""><figcaption></figcaption></figure>

Je ziet de pool die je hebt aangemaakt; klik op de regel om de pooldetails te openen:

<figure><img src="../.gitbook/assets/en-sui3-cetus-pool-results.png" alt=""><figcaption></figcaption></figure>

<figure><img src="../.gitbook/assets/en-sui3-cetus-pool-liquidity.png" alt=""><figcaption></figcaption></figure>

<figure><img src="../.gitbook/assets/image (468).png" alt=""><figcaption></figcaption></figure>

### 2. Liquiditeit toevoegen

Meestal kun je de standaardslippage gewoon laten staan. Kies het bedrag dat je wilt toevoegen, klik op liquiditeit toevoegen en bevestig de transactie in het walletvenster dat verschijnt.

<figure><img src="../.gitbook/assets/en-sui3-cetus-add-amounts.png" alt=""><figcaption></figcaption></figure>

<figure><img src="../.gitbook/assets/image (470).png" alt=""><figcaption></figcaption></figure>

### 3. Liquiditeit verwijderen

Meestal kun je de standaardslippage laten staan. Je kunt een specifiek aantal verwijderen (de hoeveelheid tokens die je terug wilt) of een percentage kiezen.

Klik daarna op de knop onderaan en bevestig de transactie in je wallet; daarmee is het verwijderen klaar.

<figure><img src="../.gitbook/assets/image (471).png" alt=""><figcaption></figcaption></figure>

<figure><img src="../.gitbook/assets/image (472).png" alt=""><figcaption></figcaption></figure>

## Resultaat en belangrijke opmerkingen

* Zodra je de transactie in je wallet bevestigt, gaat het toevoegen of verwijderen meteen on-chain; de wijziging van je positie zie je op de poolpagina van Cetus.
* Controleer of het netwerk van je wallet overeenkomt met dat van de pool en of je genoeg saldo hebt voor de gas.
* Deze flow verloopt via het externe Cetus-platform; slippage, fee-niveaus en regels volgen de meldingen op de Cetus-pagina.
* Controleer bij het verwijderen het aantal of percentage; een bevestigde on-chain transactie kan niet worden teruggedraaid.

## Veelgestelde vragen (FAQ)

### Q: Wat als liquiditeit toevoegen mislukt?

**A:** Meestal is het saldo te laag, wijkt het netwerk af of staat de slippage te laag. Vul het saldo aan, wissel van netwerk of verhoog de slippage en probeer het opnieuw.

### Q: Kan ik maar een deel van mijn liquiditeit verwijderen?

**A:** Ja. Je kunt een specifiek aantal of een percentage verwijderen.

### Q: Waarom krijg ik een ander aantal tokens terug dan verwacht?

**A:** Dat komt door de poolprijs en de slippage; het werkelijke resultaat van de on-chain transactie is bepalend.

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
