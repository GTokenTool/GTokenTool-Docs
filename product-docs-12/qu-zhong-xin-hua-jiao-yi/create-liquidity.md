---
description: "Voeg bij GTokenTool V2-liquiditeit toe aan je token of haal die weg; bestaat de pool nog niet, dan wordt die op basis van je storting aangemaakt."
---

# V2-liquiditeit toevoegen en verwijderen

**[Tool openen](https://www.gtokentool.com/nl/addliquidity?chainId=56)** <!-- tool-cta -->

De V2-pooltool van GTokenTool zet pool aanmaken en pool opheffen op één pagina: je vult het adres van je token in, de tool leest de basisvaluta en de route uit, en met de aantallen aan beide kanten voeg je liquiditeit toe. Later haal je je LP op dezelfde pagina weer weg. Bestaat de pool nog niet, dan maakt de tool het handelspaar aan in de verhouding die je stort.

## Videotutorial

{% embed url="https://youtu.be/eJKsIdWNktY" %}

## Vereisten

1. Een EVM-wallet ([MetaMask installeren](https://docs.gtokentool.com/fu-zhu-xin-xi/metamask-installation)) met genoeg native coin voor de servicekosten en de gas.
2. Het contractadres van je al uitgegeven token.
3. Een basisvaluta: kies bij voorkeur een standaardtokens zonder belasting, zoals USDT, USDC of WBNB.
4. De aantallen van beide tokens. Een V2-pool rekent met een verhouding; bij de eerste storting bepaalt die verhouding de startprijs.
5. Servicekosten (zoals de pagina ze toont): op BSC 0.01 BNB voor het toevoegen; opheffen kost geen servicekosten, alleen gas.

{% hint style="warning" %}
Tokens met overdrachtsbelasting, callback, dividend of een limiet per adres kunnen het toevoegen van liquiditeit, de terugbetaling of de dividenduitkering laten mislukken. Kies zo'n token niet als basisvaluta; heeft je eigen token een mechanisme, test dan eerst met een klein bedrag.
{% endhint %}

## Stappen

### 1. Pagina openen en wallet verbinden

Open: [https://www.gtokentool.com/addliquidity?chainId=56](https://www.gtokentool.com/addliquidity?chainId=56)

Verbind rechtsboven je wallet en controleer of het netwerk de keten is waar je liquiditeit wilt toevoegen. Boven aan de pagina staan twee tabbladen: «Liquiditeit toevoegen» en «Liquiditeit verwijderen».

### 2. Tokenadres invullen en basisvaluta / route uitlezen

Plak het adres van je ERC-20-token in «Tokenadres» en klik op `Basisvaluta / route uitlezen`.

* Heeft een standaardtoken van het platform een basisvaluta vastgelegd, dan worden basisvaluta en route automatisch ingevuld.
* Is er geen basisvaluta vastgelegd, dan vraagt de pagina je zelf basisvaluta en route te kiezen.
* Bestaat het handelspaar al, dan zie je het paaradres; zo niet, dan wordt het bij het toevoegen in jouw verhouding aangemaakt.

<figure><img src="../.gitbook/assets/en-evm-addliquidity-form.png" alt=""><figcaption><p>V2-liquiditeit toevoegen: tokenadres, route, aantallen aan beide kanten en servicekosten</p></figcaption></figure>

### 3. Basisvaluta kiezen, aantallen en slippage invullen

* **Adres basisvaluta**: kies een gangbare munt uit de lijst of vul direct het contractadres van een ERC-20 in.
* **Aantal tokens / aantal basisvaluta**: de aantallen die je aan beide kanten stort. Bestaat de pool al, dan rekent de pagina de andere kant automatisch uit op basis van de on-chain reserves zodra je één kant wijzigt.
* **Slippage (%)**: leeg of 0 betekent geen minimumaantal; meestal is 1 genoeg.

De pagina toont de huidige prijs en het geschatte aantal LP dat je krijgt.

### 4. Goedkeuren en liquiditeit toevoegen

De eerste keer dat je voor een ERC-20 liquiditeit toevoegt, moet je goedkeuren; de native coin kant hoeft niet goedgekeurd te worden en gaat gewoon mee met de transactie. Klik na de goedkeuring op `Liquiditeit toevoegen` en bevestig de transactie in je wallet. Daarna staan de LP-tokens in je wallet.

### 5. Liquiditeit verwijderen (optioneel)

Ga naar het tabblad «Liquiditeit verwijderen»:

1. Vul het LP-adres (handelspaar) in en klik op `Pool uitlezen`; de pagina toont beide tokens, je LP-saldo en het bedrag dat je naar rato terugkrijgt.
2. Vul het aantal LP in dat je wilt weghalen; met `Alles` haal je alles weg.
3. De eerste keer moet je de LP-tokens goedkeuren; klik daarna op `Liquiditeit verwijderen` en bevestig in je wallet.

De native coin kant wordt door de route omgezet en als BNB aan je terugbetaald.

<figure><img src="../.gitbook/assets/en-evm-removeliquidity-form.png" alt=""><figcaption><p>V2-liquiditeit verwijderen: lees de LP uit en krijg beide delen naar verhouding terug</p></figcaption></figure>

## Resultaat en belangrijke opmerkingen

* Na het toevoegen krijg je LP-tokens die je aandeel in de pool vertegenwoordigen; bij het opheffen worden ze verbrand en krijg je beide tokens in de verhouding van dat moment terug.
* Bestaat de pool nog niet, dan maakt het toevoegen het handelspaar aan; de eerste storting bepaalt de startprijs, dus controleer dat nog één keer voor je verstuurt.
* De servicekosten voor toevoegen op BSC zijn 0.01 BNB; op andere ketens geldt wat de pagina toont. Opheffen kost geen servicekosten.
* De bedragen die je bij het opheffen terugkrijgt, veranderen mee met de prijs en de poolkosten; de waarde blijft ongeveer gelijk, maar er kan impermanent loss optreden.
* Elke stap kost gas; controleer bij tokens met belasting of dividend eerst of de basisvaluta een standaardtokens is, zodat het toevoegen niet mislukt of de dividenduitkering niet afwijkt.

## Veelgestelde vragen (FAQ)

### Q: Hoeveel van beide tokens heb ik nodig?

**A:** Bestaat de pool al, dan worden beide kanten gekoppeld aan de on-chain reserveverhouding; bij een nieuwe pool geldt de verhouding die je zelf invult. De pagina toont de verwachte aantallen, dus je kunt die gewoon overnemen.

### Q: Kan ik meteen weer opheffen?

**A:** Ja, opheffen kost geen servicekosten, alleen gas. Je krijgt beide tokens in de verhouding van dat moment terug; de aantallen kunnen afwijken van wat je stortte.

### Q: Waarom wordt USDT, USDC of WBNB als basisvaluta aangeraden?

**A:** Dat zijn standaardtokens zonder belasting, waar toevoegen en later ruilen het stabielst werken. Tokens met overdrachtsbelasting, callback of een limiet per adres kunnen het toevoegen, de terugbetaling of de dividenduitkering laten mislukken.

### Q: Krijgt mijn token na het toevoegen automatisch een prijs?

**A:** Ja. Een V2-pool rekent met de reserveverhouding van beide tokens; de verhouding van je eerste storting is de openingsprijs. Hoe dieper de pool, hoe kleiner de slippage bij het handelen.

### Q: Zijn servicekosten en gas hetzelfde?

**A:** Nee. De servicekosten zijn wat GTokenTool rekent voor het toevoegen, gas is de netwerkkosten voor het verwerken van de transactie. Je hebt beide nodig.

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

