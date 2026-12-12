---
description: "Een Cetus-liquiditeitspool op Sui aanmaken: tokenpaar, startprijs en bedrag voor de pool kiezen."
---

# Stabiele Cetus-pool aanmaken op Sui

**[Tool openen](https://sui.gtokentool.com/nl/LiquidityManagement/createPool)** <!-- tool-cta -->

Met de liquiditeitstool van GTokenTool maak je op Cetus een liquiditeitspool voor je token: verbind je wallet, kies het basistoken en het quote-token, vul de startprijs en het poolbedrag in en onderteken in je wallet. Daarmee is de pool aangemaakt en voorzien van liquiditeit.

De servicekosten van het platform bedragen **1 SUI per transactie**; de officiële Cetus-kosten voor het aanmaken van een pool en de netwerkgas komen daar bovenop.

## Videotutorial

{% embed url="https://www.youtube.com/watch?v=DC1uqo8N6UU" %}

## Vereisten

1. Installeer de Sui Wallet (tegenwoordig Slush): [Sui Wallet installeren en gebruiken](sui-wallet-qian-bao-an-zhuang-shi-yong-jiao-cheng.md).
2. Zet **twee tokens** in je wallet (basistoken en quote-token) plus voldoende SUI.
3. Controleer of je van beide tokens genoeg saldo hebt, anders mislukt het toevoegen.

## Stappen

### 1. Open Liquiditeit toevoegen en verbind je wallet

Liquiditeit toevoegen: [https://sui.gtokentool.com/zh-CN/LiquidityManagement/createPool](https://sui.gtokentool.com/zh-CN/LiquidityManagement/createPool)

Controleer rechtsboven of het netwerk op «Mainnet» staat en klik op «Wallet verbinden». Gebruik bij voorkeur de Sui Wallet (Slush).

<figure><img src="../.gitbook/assets/en-sui3-sui-header.png" alt="Wallet verbinden rechtsboven"><figcaption><p>Controleer rechtsboven Mainnet en klik op «Wallet verbinden»</p></figcaption></figure>

### 2. Kies het basistoken en het quote-token

* **Basistoken**: kies het token dat je hebt uitgegeven of waarvoor je een pool wilt maken (na het verbinden van je wallet kies je uit je eigen tokens);
* **Quote-token**: open de lijst en kies SUI, USDC of USDT.

<figure><img src="../.gitbook/assets/en-sui3-cetus-stable-pair.png" alt="Tokenpaar kiezen"><figcaption><p>Tokenpaar: basistoken en quote-token</p></figcaption></figure>

### 3. Stel de startprijs in

«Startprijs» geeft aan hoeveel quote-tokens één basistoken waard is. Vul je bijvoorbeeld `0.001` in, dan kost één basistoken 0.001 quote-token.

<figure><img src="../.gitbook/assets/en-sui3-cetus-stable-price.png" alt="Startprijs instellen"><figcaption><p>Startprijs: het aantal quote-tokens per basistoken</p></figcaption></figure>

### 4. Vul het bedrag voor de pool in

Vul het aantal quote-tokens in; het aantal basistokens wordt op basis van de startprijs automatisch berekend. Met de snelknoppen 20% / 50% / 80% / 100% kun je ook een deel van je saldo gebruiken.

<figure><img src="../.gitbook/assets/en-sui3-cetus-stable-amounts.png" alt="Bedrag voor de pool invullen"><figcaption><p>Poolbedrag: vul het aantal quote-tokens in, het aantal basistokens volgt automatisch</p></figcaption></figure>

### 5. Klik op «Aanmaken» en onderteken

Controleer het tokenpaar, de startprijs, de bedragen en de «Kosten 1 SUI» op de pagina, klik op de aanmaakknop en keur de transactie en de poolkosten in je wallet goed.

<figure><img src="../.gitbook/assets/en-sui3-cetus-stable-create.png" alt="Aanmaken en kosten"><figcaption><p>Controleer de kosten van 1 SUI, klik op de knop en onderteken in je wallet</p></figcaption></figure>

## Resultaat en belangrijke opmerkingen

* Verschijnt er een transactiehash en vind je de pool terug in Suiscan / Cetus, dan is de pool aangemaakt.
* De startprijs bepaalt de openingskoers van de pool; controleer die voor het versturen. Daarna bepalen de transacties in de pool de prijs.
* Van beide tokens moet voldoende saldo aanwezig zijn; ontbreekt er één, dan mislukt het aanmaken.
* De servicekosten van het platform bedragen **1 SUI per transactie**; de officiële Cetus-kosten en de netwerkgas komen daar bovenop. Het bedrag op de pagina is leidend.

## Veelgestelde vragen (FAQ)

### Q: Wat voor pool wordt er aangemaakt?

**A:** Deze tool maakt een liquiditeitspool aan op Cetus; de pagina toont de actuele kosten en de ondersteunde tokenparen.

### Q: Hoe vul ik de startprijs in?

**A:** Vul in hoeveel quote-tokens één basistoken waard is. Kost één basistoken bijvoorbeeld 0.01 USDT, dan vul je 0.01 in.

### Q: Wat als het aanmaken mislukt?

**A:** Meestal is het saldo van een van beide tokens te laag, is de startprijs onlogisch of is het netwerk druk. Vul het saldo aan, controleer de parameters en probeer het opnieuw.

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
