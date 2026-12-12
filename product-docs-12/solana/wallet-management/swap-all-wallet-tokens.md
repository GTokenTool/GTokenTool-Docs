---
description: "Verkoop de geselecteerde tokens in je wallet in één klik voor SOL; servicekosten 1% van de ontvangen SOL."
---

# Solana: wallet in één klik leegverkopen

**[Tool openen](https://sol.gtokentool.com/nl/walletManagement/swapWalletAllToken)** <!-- tool-cta -->

De tool **in één klik leegverkopen** van GTokenTool scant je wallet en verkoopt de tokens die je aanvinkt voor SOL. Je kunt werken met een **wallet** (de huidige verbinding) of met een **privésleutel**, en met "Automatisch aanvinken ≥ $" vink je in bulk aan op basis van dollartewaarde.

De servicekosten van het platform bedragen **1%** van de SOL die je per transactie ontvangt en worden samen met de transactie afgeschreven; **bij een mislukte omwisseling betaal je niets**. SOL blijft in je eigen wallet staan; SPL en Token-2022 worden ondersteund. Leegverkopen sluit **geen** lege tokenaccounts automatisch (elk account houdt ongeveer 0.00204 SOL rente vast; gebruik daarvoor [rente terugvorderen](rent-withdrawal.md)).

## Vereisten

1. Een Solana-wallet ([installatiehandleiding voor de Phantom-wallet](https://docs.gtokentool.com/solana/auxiliary-tutorial/phantom-wallet-installation)) of de privésleutel van de wallet die je leeg wilt verkopen.
2. Genoeg SOL in de wallet voor de netwerkkosten en de servicekosten.
3. Controleer of de tokens die je wilt verkopen liquiditeit hebben; zonder liquiditeit kan de omwisseling mislukken.
4. Kies netwerk **Solana Mainnet**. Op de schermafbeeldingen staat soms "Connect" zonder echte verbinding; maak in de praktijk verbinding en kies mainnet.

## Stappen

### 1. Open leegverkopen en kies de bron

Open de pagina: [https://sol.gtokentool.com/zh-CN/walletManagement/swapWalletAllToken](https://sol.gtokentool.com/zh-CN/walletManagement/swapWalletAllToken)

Standaard staat de modus "Wallet" aan: verbind je wallet en klik op "Lijst vernieuwen".

<figure><img src="../../.gitbook/assets/en-solwal-swap-source.png" alt="Leegverkopen in de walletmodus"><figcaption><p>Bronwallet: de modi wallet en privésleutel</p></figcaption></figure>

Gebruik je de modus "Privésleutel", importeer de privésleutel dan zoals op de pagina wordt gevraagd (werk niet in een omgeving die je niet vertrouwt).

<figure><img src="../../.gitbook/assets/en-solwal-swap-private-key.png" alt="Leegverkopen in de modus met privésleutel"><figcaption><p>Modus met privésleutel: importeer eerst de privésleutel en vernieuw dan de lijst</p></figcaption></figure>

### 2. Vink de tokens aan die je wilt verkopen

De lijst toont de tokenafkorting, het adres, de waarde en het saldo. Je kunt handmatig aanvinken of "Automatisch aanvinken ≥ $" instellen en op "Aanvinken" klikken (in de voorbeelden staat vaak 1; pas dit aan indien nodig). De pagina vat het aantal geselecteerde tokens, de waarde daarvan en de totale waarde van de wallet samen.

<figure><img src="../../.gitbook/assets/en-solwal-swap-list.png" alt="Tokenlijst en automatisch aanvinken"><figcaption><p>Tokenlijst, drempel voor automatisch aanvinken en samenvatting</p></figcaption></figure>

{% hint style="warning" %}
Leegverkopen is verkopen, dus er is kans op slippage en op een mislukte transactie. Controleer de lijst voordat je verstuurt; probeer bij grote bedragen eerst een kleine transactie.
{% endhint %}

### 3. Bevestig en onderteken

Controleer de kostenregel (**Kosten: 1%**) en start de transactie; bevestig daarna in je wallet. Bij een mislukte omwisseling betaal je geen servicekosten, maar kunnen er wel netwerkkosten zijn gemaakt.

<figure><img src="../../.gitbook/assets/en-solwal-swap-submit.png" alt="Bevestiging en kostenregel"><figcaption><p>Samenvatting en kostenregel: onderteken en verstuur na Connect</p></figcaption></figure>

## Resultaat en aandachtspunten

* Als de pagina succes meldt en je SOL-saldo stijgt, kun je het op [Solscan](https://solscan.io) controleren.
* De servicekosten bedragen 1% van de ontvangen SOL.
* Lege accounts worden niet automatisch gesloten; gebruik daarvoor rente terugvorderen.

## Veelgestelde vragen

### V: Worden al mijn tokens verkocht, ook zonder dat ik dat wil?

**A:** Nee. Er wordt pas verkocht wat je aanvinkt; met een waardegrens vink je in bulk aan.

### V: Waarom moet ik wat SOL in de wallet houden?

**A:** Voor de netwerkkosten en de servicekosten van 1%. Bij een te laag saldo kun je de transactie niet versturen.

### V: Wat als de lijst leeg blijft?

**A:** Klik op "Lijst vernieuwen". Blijft de lijst leeg, dan heb je misschien geen posities, is de node traag of zijn de tokens tijdelijk niet verhandelbaar.

### V: Betaal ik servicekosten als een transactie mislukt?

**A:** Bij een mislukte omwisseling betaal je geen servicekosten; netwerkkosten kunnen wel zijn gemaakt.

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
