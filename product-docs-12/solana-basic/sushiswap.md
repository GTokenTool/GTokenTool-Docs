---
description: "Voeg op SushiSwap liquiditeit toe of haal die weg: handelspaar, fee en goedkeuring, en de pool weer opheffen."
---

# SushiSwap: liquiditeit toevoegen en verwijderen

SushiSwap is een gedecentraliseerde beurs op basis van een automatische market maker (AMM). Toevoegen en verwijderen staan achter dezelfde pool-ingang. Deze handleiding loopt de volledige route door voor een positie in V2-stijl.

## Vereisten

1. Een EVM-wallet ([MetaMask installeren](https://docs.gtokentool.com/fu-zhu-xin-xi/metamask-installation)).
2. De native coin in de wallet voor de gas, plus de twee tokens die je in de pool stopt.
3. Het juiste netwerk en handelspaar. SushiSwap is op meerdere ketens uitgerold; sta je op het verkeerde netwerk, dan vind je de pool niet.
4. Het tokencontractadres en de basisvaluta, zodat je geen nep-token met dezelfde naam kiest.

## Stappen

### 1. Poolpagina openen en wallet verbinden

Ga naar [https://www.sushi.com/pools](https://www.sushi.com/pools), klik op `Create Position` en verbind je wallet.

<figure><img src="../.gitbook/assets/en-solb-sushi-pools-page.png" alt=""><figcaption><p>De poolpagina van SushiSwap openen</p></figcaption></figure>

### 2. Netwerk en handelspaar kiezen

Controleer of het netwerk rechtsboven klopt en kies daarna de twee tokens waarvoor je liquiditeit wilt toevoegen.

<figure><img src="../.gitbook/assets/en-solb-sushi-network-and-pair.png" alt=""><figcaption><p>Netwerk en handelspaar kiezen</p></figcaption></figure>

### 3. Fee en prijsbereik kiezen

Kies de fee op basis van het type asset en stel het prijsbereik in.

<figure><img src="../.gitbook/assets/en-solb-sushi-fee-tier-and-range.png" alt=""><figcaption><p>Fee en bereik kiezen</p></figcaption></figure>

### 4. Liquiditeit invoeren en goedkeuren

Vul de aantallen aan beide kanten in en rond de goedkeuring af volgens de aanwijzingen op de pagina.

<figure><img src="../.gitbook/assets/en-solb-sushi-amounts-and-approve.png" alt=""><figcaption><p>Aantallen invoeren en goedkeuren</p></figcaption></figure>

### 5. Voorbeeld bekijken en bevestigen

Klik op `Preview` om de details te zien.

<figure><img src="../.gitbook/assets/en-solb-sushi-preview-button.png" alt=""><figcaption><p>Voorbeeld</p></figcaption></figure>

Klik na controle op `Add Liquidity` en bevestig de transactie in je wallet. Daarna staan de LP-tokens in je wallet.

<figure><img src="../.gitbook/assets/en-solb-sushi-preview-summary.png" alt=""><figcaption><p>Liquiditeit toevoegen</p></figcaption></figure>

### 6. Liquiditeit verwijderen

Klik op `Pools` → `My Positions`, zoek je positie en open die.

<figure><img src="../.gitbook/assets/en-solb-sushi-positions-panel.png" alt=""><figcaption><p>Mijn posities</p></figcaption></figure>

<figure><img src="../.gitbook/assets/en-solb-sushi-position-details.png" alt=""><figcaption><p>Details van de positie</p></figcaption></figure>

Klik op `Decrease Liquidity`.

<figure><img src="../.gitbook/assets/en-solb-sushi-remove-form.png" alt=""><figcaption><p>Liquiditeit verminderen</p></figcaption></figure>

Vul in hoeveel je terugtrekt, klik op `Remove` en bevestig in je wallet.

<figure><img src="../.gitbook/assets/en-solb-sushi-remove-max.png" alt=""><figcaption><p>Terugtrekken bevestigen</p></figcaption></figure>

## Resultaat en belangrijke opmerkingen

* Na het toevoegen krijg je LP-tokens en verdien je naar rato de transactiekosten van dat handelspaar.
* Je haalt alleen je eigen aandeel weg; liquiditeit van anderen kun je niet weghalen.
* De eerste keer dat je liquiditeit toevoegt of opheft, moet je meestal goedkeuren; daarna is dat meestal niet meer nodig.
* Tokens met overdrachtsbelasting, dividend of een callback voeg je op de V2-manier toe; kies geen V3-positie met prijsbereik.
* Elke stap kost gas; controleer netwerk en contractadres voordat je verstuurt.

## Veelgestelde vragen (FAQ)

### Q: Welke ketens ondersteunt SushiSwap?

**A:** SushiSwap is op meerdere EVM-ketens uitgerold. Controleer voor het toevoegen of het netwerk rechtsboven dezelfde keten is als die van je token.

### Q: Krijg ik bij het opheffen dezelfde aantallen terug als bij het storten?

**A:** Nee. Je krijgt beide tokens in de verhouding van dat moment terug; de aantallen veranderen mee met de prijs en de verdiende transactiekosten, en er kan impermanent loss optreden.

### Q: Kan ik er altijd weer uit?

**A:** Ja, opheffen kost geen platformkosten, alleen gas.

### Q: Waarom zie ik mijn positie niet?

**A:** Controleer eerst of walletadres, netwerk en poolpagina kloppen; met het verkeerde netwerk of de verkeerde wallet zie je je positie niet.

## Volg GTokenTool

* **Telegram-community**: [Word lid van de officiële groep](https://t.me/gtokentool)
* **Twitter (X)**: [Volg ons voor het laatste nieuws](https://x.com/gtokentool)
* **Officiële documentatie**: [Bekijk de GitBook-documentatie](https://docs.gtokentool.com/)
* **Open source**: [Bezoek de GitHub-repository](https://github.com/GTokenTool/GTokenTool-Docs)
* **Videotutorials**: [Abonneer je op het YouTube-kanaal](https://www.youtube.com/@GTokenTool)

> **Risicowaarschuwing en disclaimer**
>
> GTokenTool behoudt zich het recht voor deze aankondiging op elk moment, naar eigen goeddunken en om welke reden dan ook te wijzigen of in te trekken, zonder voorafgaande kennisgeving.
>
> Bovenstaande informatie is uitsluitend bedoeld als algemene informatie. GTokenTool doet geen aanbeveling of garantie met betrekking tot virtuele activa, producten of acties op dit platform. De prijzen van virtuele activa schommelen sterk en het verhandelen ervan brengt grote risico's met zich mee. **Investeer verstandig.**
