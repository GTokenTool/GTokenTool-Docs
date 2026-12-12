---
description: "Solana bulkinzameling: SOL of tokens uit meerdere wallets naar één ontvangstadres brengen."
---

# Solana: bulkinzameling

**[Tool openen](https://sol.gtokentool.com/nl/batchTool/gather)** <!-- tool-cta -->

Met de bulkinzameling-tool van GTokenTool breng je SOL of SPL-tokens uit **meerdere wallets** over naar **hetzelfde ontvangstadres**. Nadat je de wallets hebt geïmporteerd, kies je een aanpak ("Alles versturen", "Bedrag innen" of "Saldo behouden") en voer je die in bulk uit, zodat je niet wallet voor wallet hoeft over te maken.

De servicekosten van het platform bedragen **0.0005 SOL per adres** (gerekend over de adressen die daadwerkelijk worden geïnd). Volgens de uitleg op de pagina gaan er per transactie ongeveer **8** SOL-wallets of ongeveer **5** tokenwallets mee; de melding op de pagina vlak voor het versturen is leidend.

## Videotutorial

{% embed url="https://youtu.be/i-dLoyQJiQg" %}

## Vereisten

1. Een Solana-wallet ([installatiehandleiding voor de Phantom-wallet](https://docs.gtokentool.com/solana/auxiliary-tutorial/phantom-wallet-installation)) om de pagina te verbinden en het resultaat te controleren.
2. De privésleutels van de wallets die je wilt innen (of wallets die al in de lokale wallet-assistent staan), plus het uiteindelijke ontvangstadres.
3. Een beetje SOL in elke verzendwallet voor de netwerkkosten; de servicekosten worden per geïnd adres gerekend.
4. Kies netwerk **Mainnet (Main)**. Op de schermafbeeldingen staat soms nog "Connect"; maak in de praktijk verbinding en kies mainnet.
5. Gebruik bij het importeren van privésleutels bij voorkeur een wallet met een klein bedrag die je speciaal voor het innen gebruikt; privésleutels worden alleen in de browser gebruikt en gaan niet naar de server, maar let zelf goed op de veiligheid van je apparaat en omgeving.

## Stappen

### 1. Open de pagina voor bulkinzameling

Open de pagina: [https://sol.gtokentool.com/zh-CN/batchTool/gather](https://sol.gtokentool.com/zh-CN/batchTool/gather)

Kies rechtsboven **Solana Mainnet** en klik indien nodig op "Connect" om je wallet te verbinden.

<figure><img src="../../.gitbook/assets/02-batch-gather-form-top.png" alt="Bovenkant van de pagina voor bulkinzameling"><figcaption><p>Bulkinzameling: ontvangstinstellingen en walletlijst</p></figcaption></figure>

### 2. Vul het ontvangstadres en het token in

* **Ontvangstadres**: het adres waar het geld naartoe gaat; controleer dit extra goed.
* **Token-mint**: het adres van het token dat je wilt innen; **laat je dit leeg, dan incasseer je SOL**. Token-2022 (ook tokens met een transfer fee) wordt ondersteund; de melding op de pagina is leidend.

### 3. Importeer de wallets die je wilt innen

Klik in de walletlijst op "Wallet importeren". Je kunt kiezen uit:

* **Lokale wallet-assistent**: gebruik wallets die al op dit apparaat zijn opgeslagen
* **Handmatig importeren**: plak of upload privésleutels (één per regel)

<figure><img src="../../.gitbook/assets/02-batch-gather-import-menu.png" alt="Menu voor wallet importeren"><figcaption><p>Ingang voor het importeren van wallets</p></figcaption></figure>

Bij de eerste handmatige import toont de pagina een veiligheidswaarschuwing: privésleutels worden alleen lokaal gebruikt om te ondertekenen en worden niet door het platform opgeslagen; een Web3-omgeving blijft risicovol, dus gebruik bij voorkeur een aparte wallet met een klein bedrag en controleer of je de officiële site bezoekt.

<figure><img src="../../.gitbook/assets/02-batch-gather-import-security-warning.png" alt="Veiligheidswaarschuwing bij importeren"><figcaption><p>Veiligheidswaarschuwing vóór het importeren</p></figcaption></figure>

Plak in het importvenster je privésleutels of upload een bestand, geef aan of je ze ook in de lokale wallet-assistent wilt opslaan en bevestig de import.

<figure><img src="../../.gitbook/assets/02-batch-gather-import-modal.png" alt="Venster voor handmatig wallets importeren"><figcaption><p>Handmatig wallets importeren</p></figcaption></figure>

Na het importeren zie je in de lijst het adres, het SOL-saldo en meer. Met "Vernieuwen" werk je de saldi bij en met verwijderen haal je wallets weg die je niet nodig hebt.

### 4. Kies hoe je wilt innen

Kies bij "Wijze van innen" één optie (stel niet meerdere tegenstrijdige opties tegelijk in):

* **Alles versturen / alles innen**: het volledige beschikbare saldo van dat token (of SOL) overmaken
* **Bedrag innen**: elke wallet maakt een vast bedrag over
* **Saldo behouden**: elke wallet houdt een opgegeven bedrag achter en maakt de rest over

<figure><img src="../../.gitbook/assets/02-batch-gather-mode-send-all.png" alt="Wijze van innen: alles versturen"><figcaption><p>Wijze van innen: alles versturen</p></figcaption></figure>

<figure><img src="../../.gitbook/assets/02-batch-gather-mode-fixed-amount.png" alt="Wijze van innen: vast bedrag of saldo behouden"><figcaption><p>Wijze van innen: bedrag innen / saldo behouden (kosten 0.0005 SOL per adres)</p></figcaption></figure>

### 5. Vink de wallets aan en start het innen

Vink de wallets aan die meedoen en klik op "Innen". Het systeem vraagt je nog één keer om het ontvangstadres te bevestigen — **on-chain is niets terug te draaien, dus controleer het zorgvuldig**. Wacht daarna tot het klaar is; met vernieuwen zie je of het saldo op het ontvangstadres is aangekomen.

{% hint style="warning" %}
Controleer het ontvangstadres voordat je begint. Privésleutels worden alleen in de browser gebruikt om te ondertekenen; ben je bezorgd over de veiligheid, probeer het dan eerst met een nieuwe wallet en een klein bedrag voordat je in bulk werkt.
{% endhint %}

## Resultaat en aandachtspunten

* Als de saldi in de lijst dalen, het saldo op het ontvangstadres stijgt en je de transacties op Solscan terugziet, is het innen gelukt.
* De kosten bedragen **0.0005 SOL per adres**; per transactie gaan er ongeveer 8 SOL-wallets of 5 tokenwallets mee, de pagina is leidend.
* Heeft een verzendwallet te weinig SOL voor de netwerkkosten, dan kan dat adres mislukken; vul SOL aan en probeer de mislukte adressen opnieuw.

## Veelgestelde vragen

### V: Waarom mislukt het innen bij sommige adressen?

**A:** Meestal omdat die wallet te weinig SOL heeft voor de netwerkkosten, of omdat het netwerk op dat moment druk was. Stuur een beetje SOL naar het mislukte adres, vernieuw en probeer opnieuw.

### V: Slaat het platform mijn privésleutels op?

**A:** Nee. Ondertekenen gebeurt in de browser en het platform bewaart je privésleutels niet. Gebruik toch bij voorkeur een aparte wallet met een klein bedrag en controleer of je op de officiële site zit.

### V: Kan ik Token-2022 innen?

**A:** Ja, de pagina ondersteunt Token-2022 (ook tokens met een transfer fee); de precieze uitleg over compatibiliteit staat naast het formulier.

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
