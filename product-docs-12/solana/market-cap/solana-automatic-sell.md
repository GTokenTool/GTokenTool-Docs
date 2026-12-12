---
hidden: true
---

# Automatisch verkopen op Solana

**[Tool openen](https://sol.gtokentool.com/nl/market/AutoSell)** <!-- tool-cta -->

## Vereisten

1. Een computer of een telefoon
2. Een Solana-wallet ([Phantom-wallet installeren](https://docs.gtokentool.com/solana/auxiliary-tutorial/phantom-wallet-installation))
3. De privésleutels van de wallets waarmee je de batchtransacties uitvoert
4. De tokens die je nodig hebt voor de batchtransacties
5. Wat SOL voor de netwerkkosten (gas) van de transacties

## Belangrijke opmerkingen

1. De bot werkt in `single-route`-modus: een pool met SOL kun je alleen met SOL bedienen.
2. De bot ondersteunt alle pooltypes.
3. Vlak na de opening is de prijs van een project instabiel; vaak lukt een transactie pas met `hogere slippage`.
4. Mislukte transacties komen meestal door een van deze oorzaken: te weinig saldo (controleer of je de parameters goed hebt ingevuld), een verlopen transactie (trage node), niet volgens de procedure werken (bijvoorbeeld handelen zonder eerst de pool op te zoeken) of te lage netwerkkosten (verhoog ze dan).
5. Je privésleutel wordt niet op het platform opgeslagen; alles gebeurt in de frontend. Je kunt het gerust gebruiken. Maak je je toch zorgen, gebruik dan een nieuwe wallet.

## Werkwijze voor automatisch verkopen op Solana

### 1. Wallet verbinden

Open de pagina voor automatisch verkopen: [https://sol.gtokentool.com/zh-CN/market/AutoSell](https://sol.gtokentool.com/zh-CN/market/AutoSell), klik rechtsboven op wallet verbinden en kies het netwerk Main.

<figure><img src="../../.gitbook/assets/Snipaste_2025-05-15_13-08-22.png" alt=""><figcaption></figcaption></figure>

### 2. Voer de token in voor de batchtransacties

Zoek het token op door het tokencontract in te voeren en kies de doeltoken.

<figure><img src="../../.gitbook/assets/Snipaste_2025-05-15_13-07-00.png" alt=""><figcaption></figcaption></figure>

Kies daarna de bijbehorende basistoken.

<figure><img src="../../.gitbook/assets/Snipaste_2025-05-15_13-06-19.png" alt=""><figcaption></figcaption></figure>

<figure><img src="../../.gitbook/assets/Snipaste_2025-05-15_11-11-26.png" alt=""><figcaption></figcaption></figure>

### 3. Bekijk het pool-ID

Scrol na het kiezen van het token naar het log onderaan de pagina en bekijk het huidige pool-ID en de huidige prijs. Met `Log wissen` ruim je de logregels op. Wil je daarna het pool-ID opnieuw controleren, klik dan op `Pool opzoeken`.

<figure><img src="../../.gitbook/assets/Snipaste_2025-05-15_13-04-44.png" alt=""><figcaption></figcaption></figure>

### 4. Stel de parameters in

**Handelsmodus:** eerst kopen en daarna verkopen; alleen verkopen, niet kopen.

**Bedrag:** er zijn vier manieren.

* Alles: in één keer alle tokens kopen, ongeacht prijs en slippage.
* Willekeurig: tokens kopen binnen het ingestelde bedragsbereik.
* Vast: kopen voor een vast SOL-bedrag.
* Willekeurig percentage: tokens kopen binnen het ingestelde percentagebereik.

**Verkoophoeveelheid (%):** het percentage van het bedrag dat je verkoopt.

**Prijsverandering (%):** de prijs waarop wordt verkocht. <mark style="color:purple;">Eerst kopen en daarna verkopen</mark>: is de prijsverandering 2% en kocht je op een prijs van 100, dan wordt er verkocht bij een prijs van 102. <mark style="color:purple;">Alleen verkopen, niet kopen</mark>: is de prijsverandering 2% en is de huidige prijs 100, dan is de verkoopprijs 102 en verkopen alle wallets op 102. <mark style="color:purple;">Wordt die prijs niet gehaald binnen de ingestelde verkooptijd, dan wordt er verkocht tegen de prijs van dat moment.</mark>

**Verkooptijd:** het aantal seconden tussen een aankoop en de verkoop daarna.

**Uitvoeringsinterval:** het aantal seconden tussen de wallets.

**Slippage:** het maximale verlies dat je per transactie accepteert. Bij een token dat net live is, zet je de slippage hoger.

**RPC:** de standaardnode is openbaar en daardoor trager. Wil je sneller handelen, vul dan je eigen RPC-node in.

**PUMP kan de pool niet opzoeken**: zet deze optie aan als PUMP de pool niet kan opzoeken.

**DEX automatisch kiezen**: weet je de DEX, dan kies je die zelf. Weet je de DEX niet, zet dan deze optie aan. <mark style="color:purple;">Mislukt een transactie met een handmatig gekozen DEX, schakel dan over op automatische DEX-keuze en probeer opnieuw.</mark>

**Gas:** bepaalt tot op zekere hoogte je transactiesnelheid; meer netwerkkosten betekent in principe een snellere transactie.

* Standaard: 500000 gas extra, ongeveer 0.000175 SOL.
* Snel: 1000000 gas extra, ongeveer 0.00035 SOL.
* Overig: je kunt zelf een gasbedrag invoeren.

{% hint style="warning" %}
Voldoet onze node niet aan de eisen van je threads, koop dan een eigen node.

Klik je op «Stop» maar stoppen de threads niet, klik dan een paar keer extra. Kies je «Alles verkopen», dan stopt de taak vanzelf.
{% endhint %}

<figure><img src="../../.gitbook/assets/Snipaste_2025-05-15_11-12-07.png" alt=""><figcaption></figcaption></figure>

### 5. Importeer de batchwallets en stel de parameters in

Importeer de batchwallets en bekijk de saldi. Met `Wallets verversen` werk je de saldi bij, met `Verwijderen` haal je een wallet weg en met verkopen verkoop je vanuit één wallet. Vul `Prijsverandering` en `Verkooptijd` in. <mark style="color:purple;">Heb je die hierboven al ingesteld, dan mag je ze hier leeg laten: alle wallets gebruiken dan de parameters van hierboven. Je kunt de parameters ook per wallet instellen.</mark>

<figure><img src="../../.gitbook/assets/Snipaste_2025-05-15_11-12-23.png" alt=""><figcaption></figcaption></figure>

### 6. Start de batchtransacties

Je kunt het transactielog live volgen.

<figure><img src="../../.gitbook/assets/Snipaste_2025-05-15_11-12-37.png" alt=""><figcaption></figcaption></figure>

[_**GTokenTool | Solana-toolset voor token maken, bulk-airdrops en market making-bots**_](https://sol.gtokentool.com)

**Veilig en open source, voor de handigste one-stop-ervaring voor Solana-gebruikers.**



GTokenTool-community:

Telegram: [**https://t.me/gtokentool**](https://t.me/gtokentool)

Twitter:  [**https://x.com/gtokentool**](https://x.com/gtokentool)

Gitbook: [**https://docs.gtokentool.com/**](https://docs.gtokentool.com/)

Github: [**https://github.com/Gtokentool/docs/blob/master/SUMMARY.md**](https://github.com/Gtokentool/docs/blob/master/SUMMARY.md)

YouTube: [**https://www.youtube.com/@GTokenTool**](https://www.youtube.com/@GTokenTool)\
\
\
<mark style="color:purple;background-color:orange;">**GTokenTool**</mark>_<mark style="color:purple;background-color:orange;">behoudt zich het recht voor deze kennisgeving op elk moment, om welke reden dan ook en naar eigen goeddunken te wijzigen, aan te passen of in te trekken, zonder voorafgaande kennisgeving. Bovenstaande informatie is alleen bedoeld als algemene informatie. GTokenTool doet geen aanbevelingen en geeft geen garanties met betrekking tot virtuele activa, producten of promoties op dit platform. De prijzen van virtuele activa schommelen sterk en beleggen of handelen in virtuele activa brengt grote risico's met zich mee. Investeer voorzichtig.</mark>_
