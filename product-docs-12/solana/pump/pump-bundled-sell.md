---
description: "Verkoop posities op pump.fun met meerdere wallets gebundeld in hetzelfde blok."
---

# Pump: verkopen in één klik

**[Tool openen](https://sol.gtokentool.com/nl/pump/pumpSell)** <!-- tool-cta -->

Met “Batchverkoop met meerdere wallets” zet je de verkopen van maximaal ongeveer 34 adressen in één gebundelde uitvoering, zodat je zoveel mogelijk in hetzelfde blok uitstapt. De pagina toont **0.005 SOL** servicekosten per wallet (abonnement 0.001 SOL). Over de vraag wie de Jito-tip betaalt, zijn de kostenuitleg in het formulier en de introductie of gids boven aan de pagina niet helemaal eens; ga uit van wat de pagina toont vlak voordat je verstuurt (zie de stappen en de FAQ hieronder).

## Videotutorial

{% embed url="https://youtu.be/-DFzeK39Wek" %}

## Vereisten

1. Een computer of telefoon met een geïnstalleerde Solana-wallet ([Phantom-wallet installeren](../auxiliary-tutorial/phantom-wallet-installation.md)).
2. Het contractadres van het token dat je wilt verkopen en de wallets die dat token bevatten.
3. Elke wallet die meedoet moet wat SOL houden voor de netwerkkosten; volgens de pagina worden de servicekosten in één keer van de eerste wallet afgeschreven.
4. **Kosten (wat de pagina op dat moment toont, is bepalend)**: servicekosten **0.005 SOL** per wallet (abonnement 0.001 SOL); de Jito-tip is standaard **0.0001** / snel **0.0003** / extreem snel **0.0008** SOL, of een eigen bedrag. De gids noemt maximaal **34** adressen per keer.

## Stappen

### 1. De pagina voor batchverkoop openen

Open: [https://sol.gtokentool.com/zh-CN/pump/pumpSell](https://sol.gtokentool.com/zh-CN/pump/pumpSell)

De paginatitel is “Batchverkoop met meerdere wallets”. Klik op **Connect** om je wallet te verbinden en controleer of je op **Solana Mainnet** zit. Deze pagina heeft geen vervolgkeuzelijst voor DEX of pooltype; de labels PUMP en SEL bovenin zijn vaste aanduidingen.

<figure><img src="../../.gitbook/assets/en-solpump-pump-sell-01-full.png" alt="Volledige pagina batchverkoop met meerdere wallets zonder walletverbinding"><figcaption><p>De hele pagina zonder verbinding: tokenadres, walletlijst en versnellingstip; de knop is Connect</p></figcaption></figure>

### 2. Het tokenadres invoeren

Vul bij “01 Tokenadres” het token in dat je wilt verkopen, volgens de plaatsaanduiding “Kies of voer een tokenadres in”.

<figure><img src="../../.gitbook/assets/en-solpump-pump-sell-02-token-empty.png" alt="Leeg invoerveld voor het tokenadres"><figcaption><p>Kies of voer in het tokenadres het token in dat je wilt verkopen</p></figcaption></figure>

### 3. De verkoopwallets importeren

Klik in “02 Walletlijst” op “Wallets importeren”. Je kunt ook “Wallets verversen”, “Alles verwijderen”, “Overboeken” en “Samenvoegen” gebruiken. De lege lijst meldt: er zijn nog geen wallets geïmporteerd, klik op “Wallets importeren” om ze toe te voegen. De tabel heeft de kolommen #, adres, SOL-saldo en actie.

{% hint style="warning" %}
Importeer alleen via de importfunctie op de officiële pagina en stuur je privésleutel nooit naar anderen of in een chat. Klik na het importeren eerst op “Wallets verversen” om de saldi te controleren en ga dan verder.
{% endhint %}

<figure><img src="../../.gitbook/assets/en-solpump-pump-sell-03-wallets-empty.png" alt="Lege walletlijst"><figcaption><p>Is de walletlijst leeg, klik dan op “Wallets importeren”; je kunt wallets verversen, alles verwijderen, overboeken en samenvoegen</p></figcaption></figure>

### 4. De kosten controleren en de Jito-tip instellen

De kostenuitleg in de walletlijst meldt:

* Servicekosten: 0.005 SOL per wallet (abonnement 0.001 SOL), in één keer afgeschreven van de **eerste wallet**.
* Jito-tip: één keer per versturing, ongeacht het aantal wallets; volgens de uitleg ook van de **eerste wallet**.
* Netwerkkosten: per transactie, betaald door de wallet die de transactie verstuurt.

Kies bij “03 Versnellingstip” **Standaard 0.0001** / **Snel 0.0003** / **Extreem snel 0.0008**, of vul een eigen tip in. Zonder verbinding is de knop onderaan **Connect**; na het verbinden en aanvinken van wallets voer je de verkoop uit met de knop op de pagina en bevestig je in je wallet (deze tutorial laat geen schermafbeelding van een geslaagd resultaat zien).

De introductie en de regel “wie betaalt de kosten” in de gids melden daarnaast: het eerste adres betaalt de servicekosten en **het laatste adres betaalt de Jito-tip**. Dat strookt niet met de uitleg in het formulier dat de tip ook van de eerste wallet gaat. Lees beide uitlegblokken en ga uit van de tekst die de pagina toont vlak voordat je verstuurt.

<figure><img src="../../.gitbook/assets/en-solpump-pump-sell-04-tip-fees.png" alt="Kostenuitleg en versnellingstip"><figcaption><p>Controleer de uitleg over servicekosten, Jito-tip en netwerkkosten en kies een tipniveau</p></figcaption></figure>

## Resultaat en aandachtspunten

* Gebundeld verkopen is bedoeld om meerdere verkooporders zoveel mogelijk dezelfde prijs vóór de verkoop te laten delen. Het blijven echte on-chain transacties, dus test eerst met een klein bedrag.
* Zorg dat de eerste wallet genoeg SOL heeft voor de servicekosten (en voor de tip zoals het formulier die beschrijft, als die zo wordt afgeschreven).
* Elke wallet moet nog steeds zelf SOL houden voor de netwerkkosten.
* Deze pagina heeft geen DEX-vervolgkeuzelijst; zit het token niet meer op de pump.fun bonding curve, controleer dan eerst of de tool nog van toepassing is.

## Veelgestelde vragen (FAQ)

### Q: Waarom gebundeld verkopen in plaats van één voor één?

**A:** Op de bonding curve drukt elke verkoop de koers, dus bij losse verkopen krijg je steeds een slechtere prijs; gebundeld verkopen is bedoeld om de orders zoveel mogelijk tegelijk uit te voeren.

### Q: Wie betaalt de servicekosten en de tip?

**A:** Het kostenblok in het formulier zegt: servicekosten en Jito-tip worden van de eerste wallet afgeschreven; netwerkkosten betaalt de wallet die de transactie verstuurt. De introductie en de gids melden daarnaast “het laatste adres betaalt de Jito-tip”. Wijkt dat af, ga dan uit van wat de pagina voor het versturen toont en zorg dat alle betrokken wallets genoeg SOL hebben.

### Q: Hoeveel adressen kunnen er maximaal mee?

**A:** Volgens de gids op de pagina maximaal 34 in één gebundelde uitvoering.

### Q: Moet elke wallet SOL hebben?

**A:** Ja. Elk adres betaalt de netwerkkosten uit zijn eigen saldo, ook als het eerste adres de servicekosten draagt.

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
