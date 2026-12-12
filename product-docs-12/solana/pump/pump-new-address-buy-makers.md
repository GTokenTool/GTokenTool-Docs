---
description: "Maak in bulk nieuwe adressen aan met een financieringswallet en laat ze na elkaar kopen; “Na aankoop terug naar de hoofdwallet” staat standaard aan."
---

# Pump: kopen met nieuwe adressen (↑Makers)

**[Tool openen](https://sol.gtokentool.com/nl/pump/pumpMakerBuyers)** <!-- tool-cta -->

“Kopen met nieuwe adressen” maakt in bulk nieuwe Solana-adressen aan; één financieringswallet voorziet elk adres van geld en laat het kopen. De aankopen gaan wallet voor wallet, na elkaar. Staat “Na aankoop terug naar de hoofdwallet” aan (de standaard), dan gaan de gekochte tokens automatisch terug naar de hoofdwallet: je verhoogt alleen de handelsactiviteit en het aantal aankopen door afzonderlijke adressen, niet het aantal houderadressen. Onderaan de pagina staan de kosten op **0.001 SOL**; de gids op dezelfde pagina noemt **0.001 SOL per nieuwe wallet** aan servicekosten.

## Vereisten

1. Een computer of telefoon met een geïnstalleerde Solana-wallet ([Phantom-wallet installeren](../auxiliary-tutorial/phantom-wallet-installation "relative-link")).
2. De privésleutel van de financieringswallet (vul die alleen in bij “02 Wallet” op de officiële pagina; stuur hem nooit naar anderen en plak hem niet in een chat).
3. Het contractadres van het token dat je wilt kopen.
4. De financieringswallet moet genoeg hebben voor: de buffer om elk nieuw adres te financieren, de aankoopbedragen, de tip, de servicekosten en de netwerkkosten; met samenvoegen aan komt daar de ATA-huur bij.
5. **Kosten**: onderaan het formulier staat “Kosten 0.001 SOL”; de gids noemt “servicekosten 0.001 SOL per nieuwe wallet”. De Jito-tip is **standaard 0.0001** / **snel 0.0003** / **extreem snel 0.0008** SOL, of een eigen bedrag.

## Stappen

### 1. De pagina openen

Open: [https://sol.gtokentool.com/zh-CN/pump/pumpMakerBuyers](https://sol.gtokentool.com/zh-CN/pump/pumpMakerBuyers)

De paginatitel is “Kopen met nieuwe adressen”. Controleer in de bovenbalk **Solana Mainnet**; zonder verbinding zie je **Connect**. “Na aankoop terug naar de hoofdwallet” staat standaard aan.

<figure><img src="https://content.gitbook.com/content/aUD1j15UCzdjC6ftyzSr/blobs/1Ccixdw5hMX4orVoRS6E/pump-makers-01-full.png" alt="Volledige pagina Kopen met nieuwe adressen zonder walletverbinding (samenvoegen aan)"><figcaption><p>De hele pagina zonder verbinding: te kopen token, financieringswallet, aankoopparameters en uitvoerparameters; “Na aankoop terug naar de hoofdwallet” staat standaard aan</p></figcaption></figure>

### 2. Het token en de DEX kiezen

Vul bij “01 Te kopen token” het token in volgens de plaatsaanduiding “Kies of voer een tokenadres in”. De DEX staat standaard op **Pump** (in deze tutorial is die keuzelijst niet aangepast).

<figure><img src="https://content.gitbook.com/content/aUD1j15UCzdjC6ftyzSr/blobs/Xg3KnKFY9ZJkZZjoIzR3/pump-makers-02-token-dex.png" alt="Leeg formulier voor te kopen token en DEX"><figcaption><p>Kies of voer het adres in bij het te kopen token; de DEX staat op Pump</p></figcaption></figure>

### 3. De privésleutel van de financieringswallet invullen

Vul bij “02 Wallet” in het veld “Privésleutel” de privésleutel van de financieringswallet in, volgens de aanwijzing “Voer je privésleutel in”. Met “Saldo verversen” controleer je het walletadres, het SOL-saldo en het TOKEN-saldo (leeg toont --).

{% hint style="warning" %}
Vul je privésleutel alleen op de officiële pagina in en stuur hem nooit naar anderen of in een chat. Ververs na het invullen eerst het saldo en ga dan verder.
{% endhint %}

<figure><img src="https://content.gitbook.com/content/aUD1j15UCzdjC6ftyzSr/blobs/RW0jSBOJIGEu82kclPK5/pump-makers-03-payer-empty.png" alt="Leeg invoerveld voor de privésleutel van de financieringswallet"><figcaption><p>Vul de financieringswallet in bij “Privésleutel”; zolang dat niet is gedaan, staan adres en saldo op --</p></figcaption></figure>

### 4. De aankoopparameters en de tip instellen

Stel bij “03 Aankoopparameters” in:

* Aantal adressen om te kopen: gebruik een voorinstelling **4 / 40 / 100 / 500 / 1000** of een eigen aantal.
* “Aankoopbedrag · willekeurig”: staat dit uit, dan vul je één vast “Aankoopbedrag” in (het voorbeeld op de site is 0.00001 SOL).
* “Na aankoop terug naar de hoofdwallet”: in deze tutorial **aan**. De uitleg bij deze stand: de gekochte tokens gaan automatisch terug naar de hoofdwallet; je verhoogt alleen de handelsactiviteit en het aantal aankopen door afzonderlijke adressen, niet het aantal houderadressen. Wil je de tokens op de nieuwe adressen laten staan om het aantal houderadressen te verhogen, zie Pump: kopen met nieuwe adressen (↑Holders) (dezelfde tool, met de schakelaar uit).
* Jito-tip: kies **standaard 0.0001** / **snel 0.0003** / **extreem snel 0.0008**, of een eigen bedrag.

### 5. De kosten controleren en starten

In “04 Uitvoerparameters” heet de nog niet aangeklikte knop “Starten”. De uitleg onder de knop (letterlijk): de eerste klik genereert nieuwe wallets en downloadt een spreadsheet; pas na een tweede klik en bevestiging begint het handelen. De kostenregel toont **0.001 SOL**. Deze pagina heeft geen aparte knop “Wallets genereren”; het equivalent is de nog niet aangeklikte “Starten”.

De gids op dezelfde pagina vermeldt daarnaast: servicekosten 0.001 SOL per nieuwe wallet; de voorafgaande saldocheck is “aantal × (0.009 of 0.006 financieringsbuffer + aankoopbedrag + tip + servicekosten + 0.000005), plus ATA-huur als samenvoegen aan staat”.

<figure><img src="https://content.gitbook.com/content/aUD1j15UCzdjC6ftyzSr/blobs/XrN2pcl9Ea4glDyIeKJi/pump-makers-04-params.png" alt="Aankoopparameters, startknop en kosten"><figcaption><p>Stel het aantal adressen, het bedrag, de samenvoegschakelaar en de Jito-tip in; controleer de uitleg naast “Starten” en de kosten van 0.001 SOL</p></figcaption></figure>

## Resultaat en aandachtspunten

* De aankopen gaan **na elkaar** per nieuwe wallet, niet gebundeld in hetzelfde blok.
* Staat samenvoegen aan (de standaard), dan komen de tokens terug in de financieringswallet en neemt het aantal houderadressen door deze tool niet toe.
* De eerste klik op “Starten” genereert nieuwe wallets en downloadt een spreadsheet; pas na de tweede bevestiging wordt er gehandeld. Bewaar de download goed; deze tutorial toont geen gegenereerde sleutels of verstuurde resultaten.
* De FAQ op de pagina zegt “er wordt geen privésleutelbestand geëxporteerd”, terwijl de uitleg naast de knop zegt dat de eerste klik een spreadsheet downloadt. Bewaar gedownloade bestanden daarom zelf zorgvuldig.

## Veelgestelde vragen (FAQ)

### Q: Wat is het verschil tussen “Na aankoop terug naar de hoofdwallet” aan en uit?

**A:** Aan (de standaard op deze pagina): de tokens gaan automatisch terug naar de hoofdwallet en je verhoogt vooral de activiteit en het aantal aankopen door afzonderlijke adressen. Uit: de tokens blijven op de nieuwe adressen staan, waardoor het aantal houderadressen toeneemt; het systeem reserveert dan wat SOL. De stappen met de schakelaar uit staan in de Holders-tutorial.

### Q: Hoe hoog zijn de servicekosten?

**A:** Onderaan het formulier staat 0.001 SOL aan kosten; de gids noemt 0.001 SOL servicekosten per nieuwe wallet. Zorg dat het saldo van de financieringswallet de saldocheck op de pagina doorstaat.

### Q: Waarom is er geen knop “Wallets genereren”?

**A:** Die knop bestaat in de huidige versie niet. Volgens de uitleg naast “Starten” genereert de eerste klik nieuwe wallets en downloadt een spreadsheet; pas na de tweede klik en bevestiging begint het handelen.

### Q: Worden de privésleutels van de nieuwe wallets geëxporteerd?

**A:** De FAQ op de pagina zegt van niet: nieuwe wallets worden direct op de pagina aangemaakt en het log toont alleen adressen en hashes, geen privésleutelbestand. De uitleg naast de knop zegt wel dat de eerste klik een spreadsheet downloadt. Bewaar alles wat je lokaal downloadt zelf goed.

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
