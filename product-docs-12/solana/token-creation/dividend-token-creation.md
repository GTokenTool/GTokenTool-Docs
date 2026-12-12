---
description: "Maak met Token-2022 een dividendtoken: overdrachtskosten volgens je tarief, naar verhouding uitgekeerd aan de houders."
hidden: true
---

# Solana-dividendtoken maken

**[Tool openen](https://sol.gtokentool.com/nl/Token/createToken)** <!-- tool-cta -->

Een dividendtoken is gebaseerd op de Token-2022-standaard: je stelt bij het aanmaken een tarief voor overdrachtskosten in en de kosten die daarna bij elke transfer worden geïnd, verdeelt het systeem automatisch naar verhouding onder de houders. Zo werkt handelen meteen als dividend. Je doorloopt alles in een visuele interface, zonder smart contract te schrijven.

Wil je alleen kosten innen en die zelf ophalen, lees dan [Solana SPL Token 2022: token met overdrachtskosten maken](token-2022-creation.md).

## Videotutorial

{% embed url="https://youtu.be/VOwUVTgkgu8?si=HKuPSJwaLkg08YdT" %}

## Vereisten

1. Een computer of telefoon.
2. Een Solana-wallet, bijvoorbeeld Phantom ([Phantom-wallet installeren](https://docs.gtokentool.com/solana/auxiliary-tutorial/phantom-wallet-installation)).
3. De servicekosten van het platform zijn 0.05 SOL. Met huur van accounts, netwerkkosten en andere bijkomende kosten heeft je wallet meer nodig dan 0.05 SOL. Wat de pagina vlak voor het versturen aangeeft, is bepalend.
4. Een VPN of vergelijkbare tool, zodat je verbinding met Solana mainnet stabiel blijft.

## Stappen

### 1. Phantom-wallet verbinden

Open de tokenmaker: [https://sol.gtokentool.com/zh-CN/Token/createToken](https://sol.gtokentool.com/zh-CN/Token/createToken)

Klik op “Wallet verbinden”, bevestig de verbinding in je wallet en kies bij de netwerknode **Main** (mainnet). De schermafbeelding hieronder is gemaakt op testnet; kies bij het echte werk Main.

<figure><img src="../../.gitbook/assets/Snipaste_2025-08-23_15-20-20.png" alt=""><figcaption><p>Wallet verbinden en netwerk kiezen</p></figcaption></figure>

### 2. Tokenmodus kiezen, tokeninfo en kosten instellen

Kies eerst bij “Tokenmodus” de optie “Dividenden voor houders” en vul daarna de basisgegevens in:

{% hint style="warning" %}
Na je keuze voor “Dividenden voor houders” meldt de pagina: dit token werkt alleen op de Raydium V3-beurs en niet in andere dApps. Gebruik het daarom met beleid.
{% endhint %}

<figure><img src="../../.gitbook/assets/Snipaste_2025-08-25_11-13-14.png" alt=""><figcaption><p>Basisgegevens van het token invullen</p></figcaption></figure>

**Tokennaam**: de naam van het token (bijvoorbeeld GTOKEN). Engels, Chinees of een mix daarvan mag, maximaal 32 tekens.

**Tokensymbool**: de afkorting van het token (bijvoorbeeld G). Maximaal 10 tekens.

**Decimalen**: het aantal decimalen van het token, standaard 9. De decimalen bepalen ook de bovengrens van de totale supply.

**Totale supply**: het totale aantal tokens dat je uitgeeft. Bij 9 decimalen maximaal 10 miljard, bij 8 decimalen maximaal 100 miljard, en zo verder.

**Beschrijving (optioneel)**: een korte omschrijving van het token.

**Logo**: de tokenafbeelding, die onder meer in wallets verschijnt. De afbeelding mag maximaal 2 MB zijn.

Vul daarna de instellingen voor de kosten in:

<figure><img src="../../.gitbook/assets/Snipaste_2025-08-25_11-18-30.png" alt=""><figcaption><p>Overdrachtskosten instellen</p></figcaption></figure>

**Overdrachtskosten**: het percentage dat je per transactie of transfer inhoudt.

**Maximale kosten**: het plafond per transfer of transactie.

**Rechtenwallet**: het adres met alle rechten op dit token. Standaard is dat het walletadres waarmee je verbonden bent.

### 3. Contactgegevens toevoegen (optioneel)

Wil je de socials van het project tonen, zet dan “`Contactgegevens toevoegen`” aan en vul alleen de velden in die je nodig hebt.

<figure><img src="../../.gitbook/assets/Snipaste_2025-08-23_15-23-45.png" alt=""><figcaption><p>Contactgegevens toevoegen</p></figcaption></figure>

**Officiële website**: link naar de website van het project.

**Telegram**: je Telegram-link.

**Twitter**: je Twitter- (X-)link.

**Discord**: je Discord-link.

### 4. Geavanceerde instellingen (optioneel)

{% hint style="warning" %}
Ken je deze geavanceerde functies niet, laat de velden dan met rust en houd de standaardwaarden aan.
{% endhint %}

<figure><img src="../../.gitbook/assets/Snipaste_2025-08-25_11-19-34.png" alt=""><figcaption><p>Geavanceerde instellingen</p></figcaption></figure>

**Rechtendelegatie**: draag de rechten op het token over aan een ander adres. Dat adres kan dan elk aantal tokens burnen of overboeken.

**Rentepercentage % (0.00 - 100)**: geef het token een rente, zoals bij obligaties en andere reële activa, zodat houders tijdens het aanhouden rente opbouwen. Je moet eerst overdrachtskosten instellen.

**Niet-overdraagbaar (soulbound-token)**: standaard uit. Staat het aan, dan kan het token niet naar andere adressen worden overgedragen. Dat gebruik je meestal voor projecten zoals bewijs van een prestatie.

### 5. Geavanceerde opties: vanity-contract en rechten (optioneel)

**Vanity-contract**: wil je het contractadres van je token een herkenbare vorm geven, genereer dan met de vanity-functie een adres en maak daarmee je token aan.

<figure><img src="../../.gitbook/assets/Snipaste_2025-08-23_15-24-43.png" alt=""><figcaption><p>Vanity-contract genereren</p></figcaption></figure>

**Rechten**: bepaal of je bij het aanmaken afstand doet van de volgende rechten:

* **Afstand doen van updaterecht**: daarna kun je de tokenmetadata (naam, symbool, logo enz.) niet meer wijzigen.
* **Afstand doen van bevriesrecht**: daarna kun je tokens in wallets van houders niet meer bevriezen.
* **Afstand doen van mintrecht**: daarna kun je geen nieuwe tokens meer minten en ligt de totale supply vast. Afstand doen van het mintrecht geeft investeerders meestal meer vertrouwen.

<figure><img src="../../.gitbook/assets/Snipaste_2025-08-25_10-49-34.png" alt=""><figcaption><p>Rechten instellen</p></figcaption></figure>

### 6. Op “Confirm” klikken en het token aanmaken

Controleer alle gegevens en klik op “`Confirm`”. Je wallet vraagt om de transactie te bevestigen; klik daar op “`Confirm`” om de kosten te betalen. Daarmee is het token aangemaakt.

<figure><img src="../../.gitbook/assets/Snipaste_2026-04-20_11-32-57.png" alt=""><figcaption><p>Bevestigen in de wallet</p></figcaption></figure>

### 7. Het token bekijken

Na het aanmaken verschijnt eerst een venster met het opneemadres en daarna het tokenadres.

<figure><img src="../../.gitbook/assets/Snipaste_2025-08-25_11-23-58.png" alt=""><figcaption><p>Privésleutel van het opneemadres in beeld</p></figcaption></figure>

{% hint style="danger" %}
In het venster met het opneemadres staat de privésleutel van dat opneemadres, en die verschijnt maar één keer. Kopieer hem, bewaar hem goed en deel hem met niemand. Sluit het venster pas met “Bevestigen” als je hem hebt opgeslagen.
{% endhint %}

<figure><img src="../../.gitbook/assets/Snipaste_2025-08-25_11-24-18.png" alt=""><figcaption><p>Tokencontractadres in beeld</p></figcaption></figure>

Daarna ga je naar “`Token beheren`” en zoek je in de lijst met dividendtokens het token dat je net hebt gemaakt om het verder te beheren. Je kunt het adres ook direct opzoeken in het zoekveld boven aan de pagina.

<figure><img src="../../.gitbook/assets/Snipaste_2025-08-25_11-25-59.png" alt=""><figcaption><p>Tokenlijst</p></figcaption></figure>

<figure><img src="../../.gitbook/assets/Snipaste_2025-08-25_11-26-27.png" alt=""><figcaption><p>Zoekresultaat van het token</p></figcaption></figure>

Je kunt het tokenadres ook opzoeken in de Solana-block-explorer [https://solscan.io](https://solscan.io).

<figure><img src="../../.gitbook/assets/Snipaste_2025-08-25_11-32-03.png" alt=""><figcaption><p>Tokeninfo in de block explorer</p></figcaption></figure>

## Resultaat en aandachtspunten

* Je ziet een venster met het tokenadres en het token staat in de lijst met dividendtokens onder “Token beheren” of op Solscan: dan is het aanmaken gelukt.
* De privésleutel van het opneemadres verschijnt maar één keer. Bewaar hem voordat je het venster sluit.
* Een dividendtoken werkt alleen op de Raydium V3-beurs en niet in andere dApps.
* Het update-, bevries- en mintrecht komen niet terug zodra je ze hebt opgegeven. Denk daar vooraf goed over na.
* Loop je ergens tegenaan, sluit je dan aan bij de officiële Telegram-groep: [https://t.me/gtokentool](https://t.me/gtokentool)

## Veelgestelde vragen (FAQ)

### Q: Moet het contract open source zijn om een token op Solana te maken?

**A:** Nee. Een token op Solana is een account dat met het officiële, al gepubliceerde programma wordt aangemaakt; alle SPL-tokens gebruiken hetzelfde programma.

### Q: Waarom toont mijn wallet na het aanmaken een onbekend token of geen logo?

**A:** De informatie in Phantom loopt soms achter; het duurt even voordat logo en tokennaam verschijnen. Zoek het tokenadres in een Solana-explorer om de gegevens alvast te controleren.

### Q: Kost het uploaden van een logo geld?

**A:** Nee. Het platform slaat afbeeldingen op via IPFS, dus uploaden is gratis.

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
