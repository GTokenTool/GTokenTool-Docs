---
description: "Maak zonder code een Token-2022-token met overdrachtskosten, met eigen tarief, kostenplafond en opneemadres."
---

# Solana SPL Token 2022: token met overdrachtskosten maken

**[Tool openen](https://sol.gtokentool.com/nl/Token/createToken)** <!-- tool-cta -->

Token-2022 is de nieuwe generatie tokenstandaard van Solana. Anders dan bij een gewoon SPL-token stel je op programmaniveau “overdrachtskosten” in: bij elke transfer wordt automatisch een deel van het bedrag ingehouden volgens het tarief dat jij hebt gekozen. Dat bedrag haal je later op met het opneemadres en je kunt het gebruiken voor dividenden, inkoop of marketing. GTokenTool heeft deze instellingen in een invulformulier gezet, dus je hoeft geen code te schrijven.

Wil je alleen een gewoon token zonder kosten, lees dan [Solana-token maken in één klik](token-creation.md). Hoe je de kosten ophaalt, staat in [Solana SPL Token 2022: overdrachtskosten ophalen](solana-spl-token-2022-shui-fei-ti-qu-jiao-cheng.md).

## Videotutorial

{% embed url="https://youtu.be/ID_SgrHiBt4?si=LS8sMWPd410f9K1-" %}

## Vereisten

1. Een computer of telefoon.
2. Een Solana-wallet ([Phantom-wallet installeren](https://docs.gtokentool.com/solana/auxiliary-tutorial/phantom-wallet-installation)).
3. De servicekosten van het platform zijn 0.05 SOL. Met huur van accounts, netwerkkosten en andere bijkomende kosten heeft je wallet meer nodig dan 0.05 SOL, vaak ongeveer 0.07 SOL. Wat de pagina vlak voor het versturen aangeeft, is bepalend.
4. Een VPN of vergelijkbare tool, zodat je verbinding naar Solana stabiel blijft.

## Stappen

### 1. Phantom-wallet verbinden

Open de tokenmaker: [https://sol.gtokentool.com/zh-CN/Token/createToken](https://sol.gtokentool.com/zh-CN/Token/createToken)

Klik op “Wallet verbinden”, bevestig de verbinding in je wallet en kies bij de netwerknode **Main** (mainnet). De schermafbeelding hieronder is gemaakt op testnet; kies bij het echte werk Main.

<figure><img src="../../.gitbook/assets/en-soltokb-create-picker.png" alt=""><figcaption><p>Wallet kiezen en verbinden met mainnet</p></figcaption></figure>

### 2. Tokenmodus kiezen, tokeninfo en kosten instellen

Kies eerst bij “Tokenmodus” de optie “Token met overdrachtskosten” en vul daarna de basisgegevens in:

<figure><img src="../../.gitbook/assets/en-soltokb-fee-details.png" alt=""><figcaption><p>Tokeninfo invullen</p></figcaption></figure>

**Tokennaam**: de naam van het token (bijvoorbeeld GTOKENTOOL). Engels, Chinees of een mix daarvan mag, maximaal 32 tekens.

**Tokensymbool**: de afkorting van het token (bijvoorbeeld GTOKEN). Maximaal 10 tekens.

**Decimalen**: het aantal decimalen van het token, standaard 9. De decimalen bepalen ook de bovengrens van de totale supply.

**Totale supply**: het totale aantal tokens dat je uitgeeft. Bij 9 decimalen maximaal 10 miljard, bij 8 decimalen maximaal 100 miljard, en zo verder.

<figure><img src="../../.gitbook/assets/image (500).png" alt=""><figcaption><p>Referentie voor de parameters</p></figcaption></figure>

**Beschrijving (optioneel)**: een korte omschrijving van het token.

**Logo**: de tokenafbeelding, die onder meer in wallets verschijnt. De afbeelding mag maximaal 2 MB zijn.

Vul daarna de instellingen voor de kosten in:

<figure><img src="../../.gitbook/assets/en-soltokb-fee-rate.png" alt=""><figcaption><p>Overdrachtskosten instellen</p></figcaption></figure>

**Overdrachtskosten**: het percentage dat je per transactie of transfer inhoudt.

**Maximale kosten**: het plafond per transfer of transactie. Laat je dit leeg, dan geldt standaard de totale supply.

**Eigenaaradres**: het adres met alle rechten op dit token. Standaard is dat het walletadres waarmee je verbonden bent.

**Opneemadres**: het adres dat de kosten mag opnemen die met het token zijn verdiend. Standaard is dat het walletadres waarmee je verbonden bent.

### 3. Contactgegevens toevoegen (optioneel)

Wil je de socials van het project tonen, zet dan “`Contactgegevens toevoegen`” aan en vul alleen de velden in die je nodig hebt.

<figure><img src="../../.gitbook/assets/en-soltokb-spl-social.png" alt=""><figcaption><p>Contactgegevens toevoegen</p></figcaption></figure>

**Officiële website**: link naar de website van het project.

**Telegram**: je Telegram-link.

**Twitter**: je Twitter- (X-)link.

**Discord**: je Discord-link.

### 4. Geavanceerde instellingen (optioneel)

{% hint style="warning" %}
Ken je deze geavanceerde functies niet, laat de velden dan met rust en houd de standaardwaarden aan.
{% endhint %}

<figure><img src="../../.gitbook/assets/en-soltokb-fee-advanced.png" alt=""><figcaption><p>Geavanceerde instellingen</p></figcaption></figure>

**Rechtendelegatie**: draag de rechten op het token over aan een ander adres. Dat adres kan dan elk aantal tokens burnen of overboeken.

**Rentepercentage % (0.00 - 100)**: geef het token een rente, zoals bij obligaties en andere reële activa, zodat houders tijdens het aanhouden rente opbouwen. Je moet eerst overdrachtskosten instellen.

**Niet-overdraagbaar (soulbound-token)**: standaard uit. Staat het aan, dan kan het token niet naar andere adressen worden overgedragen. Dat gebruik je meestal voor projecten zoals bewijs van een prestatie.

### 5. Geavanceerde opties: vanity-contract en rechten (optioneel)

**Vanity-contract**: wil je het contractadres van je token een herkenbare vorm geven, genereer dan met de vanity-functie een adres en maak daarmee je token aan.

<figure><img src="../../.gitbook/assets/en-soltokb-vanity-panel.png" alt=""><figcaption><p>Vanity-contract genereren</p></figcaption></figure>

**Rechten**: bepaal of je bij het aanmaken afstand doet van de volgende rechten:

* **Afstand doen van updaterecht**: daarna kun je de tokenmetadata (naam, symbool, logo enz.) niet meer wijzigen.
* **Afstand doen van bevriesrecht**: daarna kun je tokens in wallets van houders niet meer bevriezen.
* **Afstand doen van mintrecht**: daarna kun je geen nieuwe tokens meer minten en ligt de totale supply vast. Afstand doen van het mintrecht geeft investeerders meestal meer vertrouwen.

<figure><img src="../../.gitbook/assets/en-soltokb-spl-advanced.png" alt=""><figcaption><p>Rechten instellen</p></figcaption></figure>

### 6. Op “Bevestigen” klikken en het token aanmaken

Controleer alle gegevens en klik op “`Bevestigen`”. Je wallet vraagt om de transactie te bevestigen; klik daar op “`Confirm`” om de kosten te betalen. Daarmee is het token aangemaakt.

<figure><img src="../../.gitbook/assets/image (373).png" alt=""><figcaption><p>Bevestigen in de wallet</p></figcaption></figure>

### 7. Het token bekijken

Na het aanmaken verschijnt een venster met het tokenadres en de transactiehash. Kopieer en bewaar beide.

<figure><img src="../../.gitbook/assets/image (375).png" alt=""><figcaption><p>Contractadres en hash in beeld</p></figcaption></figure>

Je kunt het adres ook opzoeken in de Solana-block-explorer [https://solscan.io](https://solscan.io).

<figure><img src="../../.gitbook/assets/Snipaste_2025-08-25_11-02-03.png" alt=""><figcaption><p>Tokeninfo in de block explorer</p></figcaption></figure>

## Resultaat en aandachtspunten

* Je ziet een venster met het tokenadres en het token is te vinden op Solscan: dan is het aanmaken gelukt.
* De kosten van transfers komen niet automatisch binnen. Het opneemadres moet ze ophalen; hoe dat werkt, staat in [Solana SPL Token 2022: overdrachtskosten ophalen](solana-spl-token-2022-shui-fei-ti-qu-jiao-cheng.md).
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
