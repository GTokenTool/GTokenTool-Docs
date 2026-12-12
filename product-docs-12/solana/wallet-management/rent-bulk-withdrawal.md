---
description: "Sluit accounts en haal rente terug in de modus Wallets in bulk importeren op de pagina rente terugvorderen; servicekosten 5%."
---

# Solana: rente in bulk terugvorderen

**[Tool openen](https://sol.gtokentool.com/nl/walletManagement/rentRecovery?mode=batch)** <!-- tool-cta -->

Rente in bulk terugvorderen en rente terugvorderen voor de huidige wallet zijn **twee tabbladen van dezelfde tool**. Via de bulkingang kom je hier uit:

[https://sol.gtokentool.com/zh-CN/walletManagement/rentRecovery?mode=batch](https://sol.gtokentool.com/zh-CN/walletManagement/rentRecovery?mode=batch)

(`/walletManagement/batchRentRecovery` verwijst ook door naar dit adres.)

In deze modus importeer je de privésleutels van meerdere wallets en sluit je in één keer alle ongebruikte accounts. De servicekosten blijven **5%** van het teruggehaalde bedrag. De pagina meldt: elk adres heeft ongeveer **0.00001 GAS** nodig en het saldo moet hoger zijn dan **0.001 SOL** om te kunnen terugvorderen; **gebruik bij voorkeur een betaalwallet** die de GAS voor je betaalt. **USDC wordt niet teruggehaald.**

## Videotutorial

{% embed url="https://youtu.be/gRyFP1W362k" %}

## Vereisten

1. Een Solana-wallet ([installatiehandleiding voor de Phantom-wallet](https://docs.gtokentool.com/solana/auxiliary-tutorial/phantom-wallet-installation)) om verbinding te maken en (optioneel) de gas te betalen.
2. De privésleutels van de wallets die je wilt terugvorderen (één per regel), of een bestand dat je kunt uploaden.
3. Een betaalwallet of genoeg SOL in elke wallet die je terugvordert (betaalwallet heeft de voorkeur).
4. Kies netwerk **Solana Mainnet**. Op de schermafbeeldingen is soms geen echte verbinding te zien; kies in de praktijk mainnet.

## Stappen

### 1. Open de bulkmodus

Open: [https://sol.gtokentool.com/zh-CN/walletManagement/batchRentRecovery](https://sol.gtokentool.com/zh-CN/walletManagement/batchRentRecovery)

Controleer of je op het tabblad "Wallets in bulk importeren" staat; de titel is nog steeds "Accounts sluiten en Solana-rente terugvorderen" en de ondertitel gaat over het in bulk sluiten van ongebruikte accounts en het terugvorderen van rente.

<figure><img src="../../.gitbook/assets/en-solwal-bulk-top.png" alt="Formulier voor rente in bulk terugvorderen"><figcaption><p>Wallets in bulk importeren: servicekosten, wallets importeren en alle accounts sluiten</p></figcaption></figure>

Je kunt ook via de pagina [rente terugvorderen](rent-withdrawal.md) van tabblad wisselen.

### 2. Wallets importeren

Klik op "Wallet importeren" en kies "Lokale wallet-assistent" of "Handmatig wallets importeren". Bij handmatig importeren plak je de privésleutels regel voor regel of upload je een bestand; dubbele regels worden verwijderd. Je kunt "Ook opslaan in de lokale wallet-assistent" aanvinken.

<figure><img src="../../.gitbook/assets/en-solwal-bulk-import-modal.png" alt="Venster voor bulkimport"><figcaption><p>Venster voor het importeren van wallets (één privésleutel per regel)</p></figcaption></figure>

{% hint style="warning" %}
Privésleutels worden alleen lokaal gebruikt om te ondertekenen. Wissel na het gebruik van functies waarbij privésleutels nodig zijn je wallet bij voorkeur meteen; laat veiligheid niet versloffen omdat het gedoe is.
{% endhint %}

Na het importeren zie je per wallet het adres, alle accounts, lege accounts, het terug te halen bedrag aan SOL, de status en het saldo. Met "Wallets vernieuwen" scan je opnieuw.

### 3. Kies wat je sluit

Standaard worden lege accounts verwerkt. Zet je "Alle accounts sluiten" aan, dan worden alle gevonden accounts gesloten — **bij niet-lege accounts worden de tokens erin eerst geburnd** en het gaat dus niet alleen om lege accounts. Zet dit pas aan als je zeker weet dat er niets waardevols in zit.

### 4. Gas laten betalen en ontvangstadres (aanbevolen)

Zet "Gas laten betalen (aanbevolen)" aan om de benodigde GAS voor alle adressen met een wallet met genoeg saldo te betalen.

Met "Ontvangstadres" stuur je de teruggehaalde SOL naar een opgegeven adres; laat je het leeg, dan gaat de SOL terug naar het eigen account. Je kunt ook "Huidige wallet" kiezen.

### 5. Bevestig het terugvorderen

Controleer de samenvatting (aantal accounts in totaal, terug te halen SOL, aantal geselecteerd enzovoort), klik op "Terugvorderen" en rond de handtekening af. Klik daarna op "Wallets vernieuwen" om de status te controleren.

<figure><img src="../../.gitbook/assets/en-solwal-bulk-list.png" alt="Walletlijst in bulk"><figcaption><p>Walletlijst: adres, aantal accounts, terug te halen SOL en status</p></figcaption></figure>

{% hint style="danger" %}
1. Het sluiten van niet-lege accounts burnt tokens of NFT's en is onomkeerbaar.
2. Het teruggehaalde bedrag staat los van het aantal tokens in het account en hangt alleen af van de rente die het sluiten van het account oplevert.
3. De schatting kan iets afwijken van het werkelijke bedrag.
4. Elk adres heeft ongeveer 0.00001 GAS nodig; het saldo moet hoger zijn dan 0.001 SOL. Gas laten betalen heeft de voorkeur.
5. USDC wordt niet teruggehaald.
{% endhint %}

## Resultaat en aandachtspunten

* Als de status bijwerkt en de SOL aankomt (op het oorspronkelijke adres of op het opgegeven ontvangstadres), controleer je het op [Solscan](https://solscan.io).
* De servicekosten zijn 5%; de kostenregel op de pagina is leidend.
* De modus deelt dezelfde logica voor het sluiten van accounts met de modus "Huidige wallet"; het verschil is dat je hier meerdere privésleutels in bulk verwerkt.

## Veelgestelde vragen

### V: Kan ik alle rente op één adres ontvangen?

**A:** Ja. Vul een "Ontvangstadres" in; laat je het leeg, dan gaat de SOL terug naar het bijbehorende account.

### V: Kan ik terugvorderen als een geïmporteerde wallet geen SOL heeft?

**A:** Ja, als je "Gas laten betalen" aanzet en de betaalwallet de netwerkkosten betaalt. Zorg dat de betaalwallet genoeg saldo heeft.

### V: Wat is het verschil met rente terugvorderen voor de huidige wallet?

**A:** Het zijn twee tabbladen van dezelfde pagina. De huidige wallet verwerkt de wallet die verbonden is; in de bulkmodus importeer je meerdere privésleutels en verwerk je ze in één keer.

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
