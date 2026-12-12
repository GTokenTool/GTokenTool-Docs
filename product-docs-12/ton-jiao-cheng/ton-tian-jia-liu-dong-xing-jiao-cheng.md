---
description: "Liquiditeit toevoegen aan een bestaande STON.fi-pool; de andere kant wordt automatisch op de poolverhouding afgestemd."
---

# Liquiditeit toevoegen op TON

**[Tool openen](https://ton.gtokentool.com/fluidity/add)** <!-- tool-cta -->

Met de tool voor het toevoegen van liquiditeit zet je extra geld in een **bestaande** STON.fi-pool: kies het handelspaar, vul een hoeveelheid aan één kant in, de pagina rekent de andere kant automatisch om naar de huidige poolverhouding en na bevestiging krijg je LP. Handig om je positie na het aanmaken van de pool uit te breiden.

De servicekosten zijn **2 TON per walletactie**, netwerkkosten apart; je kunt een wallet verbinden, of een privésleutel of herstelzin importeren en lokaal ondertekenen.

## Vereisten

1. Een Tonkeeper-wallet ([Tonkeeper installeren](https://docs.gtokentool.com/ton-jiao-cheng/tonkeeper-qian-bao-an-zhuang-jiao-cheng)), of een privésleutel/herstelzin om te importeren.
2. De pool bestaat al en je weet welk handelspaar je wilt aanvullen (bijvoorbeeld TON / USD₮).
3. TON en de bijbehorende Jetton in de wallet, in de verhouding van de pool.
4. Servicekosten 2 TON per walletactie, netwerkkosten apart.

## Stappen

### 1. De pagina openen

Open de pagina: [https://ton.gtokentool.com/fluidity/add](https://ton.gtokentool.com/fluidity/add)

<figure><img src="../.gitbook/assets/ton-liq-add-open-2026-12.png" alt="Liquiditeit toevoegen"><figcaption><p>De pagina om liquiditeit toe te voegen</p></figcaption></figure>

### 2. Het handelspaar kiezen

Controleer bij «Handelspaar kiezen» de basis- en quote-token en selecteer de juiste STON.fi-pool.

<figure><img src="../.gitbook/assets/ton-liq-add-pair-2026-12.png" alt="Handelspaar kiezen"><figcaption><p>Rood kader: controleer het paar, bijvoorbeeld TON / USD₮</p></figcaption></figure>

### 3. De inleg instellen

Vul bij «Inleg instellen» de hoeveelheid van één kant in:

* **Automatisch berekenen**: vul één kant in, de andere kant wordt op de huidige poolverhouding afgestemd;
* **Handmatig invullen**: vul beide kanten zelf in; wijkt de verhouding te veel af van de pool, dan waarschuwt de pagina.

Na het toevoegen krijg je LP-tokens naar je aandeel in de pool.

<figure><img src="../.gitbook/assets/ton-liq-add-amount-2026-12.png" alt="Inleg instellen"><figcaption><p>Rood kader: vul een hoeveelheid in bij TON of bij USD₮</p></figcaption></figure>

### 4. De preview controleren

Rechts toont «Transactiepreview» de inleg aan beide kanten, het verwachte aantal LP, je LP-aandeel na het toevoegen, de slippage, de servicekosten en de netwerkkosten.

<figure><img src="../.gitbook/assets/ton-liq-add-preview-2026-12.png" alt="Transactiepreview"><figcaption><p>Transactiepreview: inleg, verwachte LP, slippage en servicekosten</p></figcaption></figure>

### 5. Liquiditeit toevoegen

Klik op «Liquiditeit toevoegen» en bevestig de transactie in je wallet. Zodra de transactie on-chain is, staat de LP in je wallet en groeien de reserves aan beide kanten van de pool mee.

<figure><img src="../.gitbook/assets/ton-liq-add-submit-2026-12.png" alt="Knop liquiditeit toevoegen"><figcaption><p>Rood kader: verbind je wallet en klik op «Liquiditeit toevoegen»</p></figcaption></figure>

## Resultaat en belangrijke opmerkingen

* Na bevestiging in je wallet meldt de pagina dat de transactie gelukt is en hoeveel LP je hebt: dan is het toevoegen klaar. Je kunt het controleren op STON.fi of in een TON-block explorer.
* Beide kanten worden op de huidige poolverhouding afgestemd; vul je maar één kant in, dan berekent de pagina de andere.
* Servicekosten 2 TON per walletactie, netwerkkosten apart; de bedragen op de pagina en in je wallet zijn leidend.
* De waarde van je LP beweegt mee met de verhouding in de pool, inclusief impermanent loss; de vergoedingen die je verdient, zitten in de waarde van de LP.

## Veelgestelde vragen (FAQ)

### Q: Moeten beide kanten evenveel waard zijn?

**A:** De pagina stemt de andere kant automatisch af op de huidige poolverhouding, zodat beide kanten ongeveer evenveel waard zijn; wijkt een handmatige invoer te veel af, dan waarschuwt de pagina.

### Q: Wat kosten servicekosten bij het toevoegen?

**A:** 2 TON per walletactie, netwerkkosten apart, in het bedrag dat je wallet toont.

### Q: Hoe haal ik mijn liquiditeit er weer uit?

**A:** Gebruik de handleiding [Liquiditeit verwijderen op TON](https://docs.gtokentool.com/ton-jiao-cheng/ton-yi-chu-liu-dong-xing-jiao-cheng): kies je LP-positie en het percentage en je krijgt beide assets terug.

### Q: Waar komt het rendement vandaan?

**A:** Uit de transactiekosten van de pool, die tot uiting komen in de groeiende waarde van je LP-tokens; de pagina toont geen aparte dagopbrengst.

### Q: Kan ik voor meerdere wallets liquiditeit toevoegen?

**A:** Ja. De pagina werkt met een verbonden wallet of met privésleutels; bij meerdere geïmporteerde wallets ondertekent en betaalt elke wallet apart.

## GTokenTool volgen <a href="#lian-jie-gtokentool" id="lian-jie-gtokentool"></a>

* **Telegram-community**: [Word lid van de officiële groep](https://t.me/gtokentool)
* **Twitter (X)**: [Volg ons voor het laatste nieuws](https://x.com/gtokentool)
* **Officiële documentatie**: [Bekijk de Gitbook-documentatie](https://docs.gtokentool.com/)
* **Open source**: [Ga naar de GitHub-repo](https://github.com/Gtokentool/docs/blob/master/SUMMARY.md)
* **Videotutorials**: [Abonneer je op het YouTube-kanaal](https://www.youtube.com/@GTokenTool)

> Risicowaarschuwing en disclaimer
>
> GTokenTool behoudt zich het recht voor deze aankondiging op elk moment en naar eigen goeddunken, om welke reden dan ook, te wijzigen of in te trekken, zonder voorafgaande kennisgeving.
>
> De bovenstaande informatie is uitsluitend algemeen van aard. GTokenTool doet geen aanbeveling of garantie met betrekking tot virtuele assets, producten of promoties op dit platform. De prijzen van virtuele assets schommelen sterk en handelen in virtuele assets brengt grote risico's met zich mee. **Investeer voorzichtig.**
