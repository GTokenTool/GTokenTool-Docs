---
description: "Verkoop met één wallet en koop met meerdere wallets in hetzelfde Jito-bundle."
---

# Pump: verkopen en gebundeld kopen (bundled buy)

**[Tool openen](https://sol.gtokentool.com/nl/pump/pumpSellAndBuy)** <!-- tool-cta -->

“Verkopen en opnieuw kopen” verkoopt tokens met één wallet en koopt ze met meerdere andere wallets in hetzelfde Jito-bundle; verkopen en kopen gebeuren in hetzelfde blok. Elke aankoopwallet gebruikt zijn eigen geld en zijn eigen bedrag. De pagina toont **0.005 SOL** aan kosten; de kostenuitleg in het formulier meldt: de servicekosten bedragen **0.005 SOL** per aangevinkte aankoopwallet (abonnement 0.001 SOL) en worden in één keer door de **verkoopwallet** betaald; de Jito-tip wordt één keer per ronde gerekend en ook door de verkoopwallet betaald. Het lege formulier heeft geen DEX-keuzelijst.

## Vereisten

1. Een computer of telefoon met een geïnstalleerde Solana-wallet ([Phantom-wallet installeren](../auxiliary-tutorial/phantom-wallet-installation "relative-link")).
2. Het tokencontractadres, een verkoopwallet die het token bevat en één of meer aankoopwallets met SOL.
3. De verkoopwallet moet genoeg hebben voor: de totale servicekosten, de Jito-tip van deze ronde en de netwerkkosten.
4. **Kosten**: onderaan staat “Kosten 0.005 SOL”. Letterlijk uit het formulier: de servicekosten worden per aangevinkte aankoopwallet gerekend, 0.005 SOL per wallet (abonnement 0.001 SOL), en het totaal wordt in één keer door de verkoopwallet betaald; de Jito-tip wordt één keer per ronde gerekend en door de verkoopwallet betaald, ongeacht het aantal aangevinkte aankoopwallets; netwerkkosten worden per transactie afgeschreven. De gids vermeldt daarnaast: servicekosten 0.005 SOL × het aantal aankoopadressen (VIP 0.001), in één keer voldaan door de verkoopwallet. De Jito-tip is **0.0001 / 0.0003 / 0.0008** SOL.

## Stappen

### 1. De pagina openen

Open: [https://sol.gtokentool.com/zh-CN/pump/pumpSellAndBuy](https://sol.gtokentool.com/zh-CN/pump/pumpSellAndBuy)

De paginatitel is “Verkopen en opnieuw kopen”. Zonder verbinding is de hoofdactie **Connect**. Het lege formulier heeft geen DEX-kiezer.

<figure><img src="https://content.gitbook.com/content/aUD1j15UCzdjC6ftyzSr/blobs/KQQZRWeUWTVAEiPiqi10/pump-sellbuy-01-full.png" alt="Volledige pagina Verkopen en opnieuw kopen zonder walletverbinding"><figcaption><p>Zonder verbinding: tokenadres, verkoopwallet, aankoopwallets en versnellingstip; de hoofdactie is Connect</p></figcaption></figure>

### 2. Het tokenadres invoeren

Vul bij “01 Tokenadres” het token in volgens “Kies of voer een tokenadres in”.

<figure><img src="https://content.gitbook.com/content/aUD1j15UCzdjC6ftyzSr/blobs/SJGMG3AHJVlJa5PQI5ey/pump-sellbuy-02-token.png" alt="Leeg invoerveld voor het tokenadres"><figcaption><p>Vul het adres in van het token dat je wilt verkopen en opnieuw wilt kopen</p></figcaption></figure>

### 3. Optioneel: kopen naar een opgegeven adres

Vul indien nodig “Token kopen naar een opgegeven adres (optioneel)” in of zet het aan. Laat je het leeg, dan wordt er volgens de standaardlogica van de pagina gekocht voor de afzonderlijke aankoopwallets.

<figure><img src="https://content.gitbook.com/content/aUD1j15UCzdjC6ftyzSr/blobs/mzGYbIeOUukin014wlXk/pump-sellbuy-03-recv.png" alt="Optioneel veld voor het adres waar de tokens naartoe gaan"><figcaption><p>De optionele optie “Token kopen naar een opgegeven adres (optioneel)”</p></figcaption></figure>

### 4. De verkoopwallet instellen

Vul bij “Instellingen verkoopwallet” de “Privésleutel” van de verkoopwallet in en daarna “Verkoopbedrag / TOKEN” (met MAX voor alles). In de lege stand zijn walletadres en saldo leeg.

{% hint style="warning" %}
Vul je privésleutel alleen op de officiële pagina in. De verkoopwallet betaalt ook de servicekosten en de Jito-tip van deze ronde, dus houd genoeg SOL vrij.
{% endhint %}

<figure><img src="https://content.gitbook.com/content/aUD1j15UCzdjC6ftyzSr/blobs/aruElbJKthW7q9DsqqQe/pump-sellbuy-04-sell-wallet-empty.png" alt="Leeg formulier voor de verkoopwallet"><figcaption><p>Privésleutel en verkoopbedrag van de verkoopwallet; zolang die leeg zijn, blijft het saldo leeg</p></figcaption></figure>

### 5. De aankoopwallets importeren

Klik bij “02 Instellingen aankoopwallets” op “Wallets importeren”. Je kunt ook “Wallets verversen”, “Alles verwijderen”, “Overboeken” en “Samenvoegen” gebruiken. De lege lijst meldt: er zijn nog geen wallets geïmporteerd, klik op “Wallets importeren” om ze toe te voegen. De tabel heeft kolommen voor de selectie, het adres, het SOL-saldo, het aankoopbedrag enz.

<figure><img src="https://content.gitbook.com/content/aUD1j15UCzdjC6ftyzSr/blobs/xrJTcqPam4YaE6p0RnfR/pump-sellbuy-05-buy-wallets-empty.png" alt="Lege lijst met aankoopwallets"><figcaption><p>Is de lijst met aankoopwallets leeg, klik dan op “Wallets importeren” en vul het aankoopbedrag in</p></figcaption></figure>

### 6. De kosten en de versnellingstip controleren

De kostenuitleg in het formulier (letterlijk):

* Servicekosten: per aangevinkte aankoopwallet, 0.005 SOL per wallet (abonnement 0.001 SOL), in één keer door de verkoopwallet betaald.
* Jito-tip: één keer per ronde, betaald door de verkoopwallet, ongeacht het aantal aangevinkte aankoopwallets.
* Netwerkkosten: per transactie, betaald door de wallet die de transactie verstuurt.

Kies bij “03 Versnellingstip” een niveau of een eigen bedrag. Zonder verbinding is de hoofdactie **Connect**; de kosten onderaan zijn **0.005 SOL**.

<figure><img src="https://content.gitbook.com/content/aUD1j15UCzdjC6ftyzSr/blobs/tBU9A72QOpY4xXF6J7W3/pump-sellbuy-06-tip-fee.png" alt="Kostenuitleg en versnellingstip"><figcaption><p>Controleer de uitleg over servicekosten en Jito-tip en kies een versnellingstip; zonder verbinding staat er Connect en zijn de kosten 0.005 SOL</p></figcaption></figure>

## Resultaat en aandachtspunten

* Verkopen en kopen worden in hetzelfde Jito-bundle verstuurd: het hele pakket slaagt of faalt.
* De servicekosten worden per **aangevinkte aankoopwallet** gerekend en door de verkoopwallet betaald; zorg dat die wallet genoeg SOL heeft.
* Het lege formulier heeft geen DEX-keuzelijst.
* Deze tutorial toont geen ondertekend of verstuurd resultaat.

## Veelgestelde vragen (FAQ)

### Q: Waarover worden de servicekosten gerekend en wie betaalt ze?

**A:** 0.005 SOL per aangevinkte aankoopwallet (abonnement 0.001), in één keer betaald door de verkoopwallet; de Jito-tip komt één keer per ronde en wordt ook door de verkoopwallet betaald. De gids zegt: “0.005 SOL × het aantal aankoopadressen (VIP 0.001), in één keer voldaan door de verkoopwallet”.

### Q: Heeft het lege formulier een DEX-keuzelijst?

**A:** Nee.

### Q: Is “Token kopen naar een opgegeven adres” verplicht?

**A:** Nee, het staat als optioneel aangemerkt.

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
