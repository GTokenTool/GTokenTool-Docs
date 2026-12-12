---
description: "Sluit de tokenaccounts van je huidige wallet en haal de rente terug; servicekosten 5% van het teruggehaalde bedrag."
---

# Solana: rent terugvorderen

**[Tool openen](https://sol.gtokentool.com/nl/walletManagement/rentRecovery)** <!-- tool-cta -->

Op Solana houdt elk tokenaccount ongeveer **0.00204 SOL** aan rente vast. De tool **rente terugvorderen** van GTokenTool scant je wallet en sluit lege of overbodige tokenaccounts, waarna de rente terugkomt in je wallet. Token-2022 wordt ondersteund. De pagina heeft twee modi: "Huidige wallet" en "Wallets in bulk importeren"; voor bulkgebruik zie je de [handleiding rente in bulk terugvorderen](rent-bulk-withdrawal.md).

De servicekosten bedragen **5%** van het teruggehaalde bedrag (ongeveer **0.0001 SOL** per account). Je walletsaldo moet hoger zijn dan **0.001 SOL** om te kunnen terugvorderen (voor de netwerkkosten).

## Videotutorial

{% embed url="https://www.youtube.com/watch?v=uTVSuehvnR8" %}

## Vereisten

1. Een Solana-wallet ([installatiehandleiding voor de Phantom-wallet](https://docs.gtokentool.com/solana/auxiliary-tutorial/phantom-wallet-installation)).
2. Een wallet die ooit tokens heeft ontvangen en waarin lege of afsluitbare accounts staan.
3. Minstens ongeveer **0.001 SOL** in de wallet voor de netwerkkosten.
4. Kies netwerk **Solana Mainnet**. Op de schermafbeeldingen staat soms "Connect" zonder echte verbinding; maak in de praktijk verbinding en kies mainnet.

## Stappen

### 1. Open rente terugvorderen en verbind je wallet

Open de pagina: [https://sol.gtokentool.com/zh-CN/walletManagement/rentRecovery](https://sol.gtokentool.com/zh-CN/walletManagement/rentRecovery)

Kies **Solana Mainnet** en klik op "Connect". Standaard sta je op het tabblad "Huidige wallet".

<figure><img src="../../.gitbook/assets/en-solwal-reclaim-top.png" alt="Rente terugvorderen voor de huidige wallet"><figcaption><p>Accounts sluiten en Solana-rente terugvorderen (huidige wallet)</p></figcaption></figure>

### 2. Lees de veiligheidsuitleg en filter accounts

Open eerst "Veiligheid, lees dit een keer door":

1. Een leeg account terugvorderen heeft meestal geen gevolgen; je kunt de bijbehorende rente gerust ophalen.
2. Bij een **niet-leeg account** worden de tokens of NFT's eerst geburnd en daarna wordt het account gesloten; controleer dus dat er niets waardevols meer in zit.
3. Het teruggehaalde bedrag komt uit het sluiten van het account zelf en staat los van het aantal tokens in het account (bij 1 token of 100.000 tokens is de rente gelijk).
4. Het geschatte bedrag kan iets afwijken van het werkelijke bedrag; de uitvoering is leidend.

<figure><img src="../../.gitbook/assets/en-solwal-reclaim-safety-notice.png" alt="Veiligheidsuitleg"><figcaption><p>Melding met veiligheidsuitleg</p></figcaption></figure>

Met het filter "Alle / lege accounts" beperk je de lijst; vink daarna alles aan met "Alles selecteren" of kies post voor post. Zet "Lege accounts terugvorderen" aan om ook lege accounts te sluiten.

### 3. Bevestig en onderteken het terugvorderen

Controleer "Verwacht bedrag" en het aantal accounts dat je sluit, start het terugvorderen met de knop op de pagina en bevestig in je wallet. In de kostenregel staat dat de servicekosten voor deze transactie 5% bedragen.

<figure><img src="../../.gitbook/assets/en-solwal-reclaim-list.png" alt="Tokenlijst en lege accounts terugvorderen"><figcaption><p>Tokenlijst en de schakelaar "Lege accounts terugvorderen"</p></figcaption></figure>

{% hint style="danger" %}
Wat in een niet-leeg account wordt geburnd, is daarna definitief weg. Controleer nog eens dat er geen waardevolle tokens of NFT's in de lijst staan.
{% endhint %}

### 4. Meerdere privésleutels in bulk

Schakel over naar het tabblad "Wallets in bulk importeren" (het adres in de balk wordt dan `rentRecovery?mode=batch`); de werkwijze staat in de bulkhandleiding. Je kunt ook via de [bulkingang](https://sol.gtokentool.com/zh-CN/walletManagement/batchRentRecovery) binnenkomen (die verwijst naar de bulkmodus van dezelfde pagina).

<figure><img src="../../.gitbook/assets/en-solwal-reclaim-batch-mode.png" alt="Tabblad wallets in bulk importeren"><figcaption><p>De modus "Wallets in bulk importeren" op dezelfde pagina</p></figcaption></figure>

## Resultaat en aandachtspunten

* Als de pagina meldt dat het terugvorderen gelukt is en je SOL-saldo stijgt, kun je de transactie op [Solscan](https://solscan.io) controleren.
* Elk gesloten account levert ongeveer **0.00204 SOL** op, waarvan ongeveer 5% servicekosten is.
* Voor USDC en vergelijkbare gevallen is de melding in de bulkmodus leidend; in de modus voor de huidige wallet bepaalt de lijst welke accounts je kunt kiezen.

## Veelgestelde vragen

### V: Wat is accountrente op Solana?

**A:** Elk tokenaccount moet een bepaald bedrag aan SOL vasthouden om te kunnen bestaan; sluit je het account, dan komt die rente vrij.

### V: Wat is het verschil tussen een leeg en een niet-leeg account?

**A:** Een leeg account heeft een saldo van 0; sluiten geeft de rente terug. Bij een niet-leeg account wordt eerst het saldo geburnd en daarna het account gesloten, en dat is onomkeerbaar.

### V: Waarom krijg ik te horen dat mijn saldo te laag is?

**A:** De wallet moet meer dan ongeveer 0.001 SOL bevatten voor de netwerkkosten. Maak eerst een klein bedrag aan SOL over en probeer opnieuw.

## Verbind met GTokenTool

* **Telegram-community**: [Word lid van de officiële groep](https://t.me/gtokentool)
* **Twitter (X)**: [Volg de laatste updates](https://x.com/gtokentool)
* **Officiële documentatie**: [Bekijk de GitBook-documentatie](https://docs.gtokentool.com/)
* **Open source**: [Bezoek de GitHub-repository](https://github.com/Gtokentool/docs/blob/master/SUMMARY.md)
* **Videotutorials**: [Abonneer je op het YouTube-kanaal](https://www.youtube.com/@GTokenTool)

> **Risicowaarschuwing en disclaimer**
>
> GTokenTool behoudt zich het recht voor om deze kennisgeving op elk moment en naar eigen goeddunken, om welke reden dan ook, te wijzigen, aan te passen of in te trekken, zonder voorafgaande kennisgeving.
>
> De informatie hierboven is uitsluitend bedoeld als referentie. GTokenTool doet geen aanbeveling en geeft geen garantie met betrekking tot virtuele activa, producten of promoties op dit platform. De prijzen van virtuele activa schommelen sterk; beleggen en handelen in virtuele activa brengt grote risico's met zich mee. **Beleg voorzichtig.**
