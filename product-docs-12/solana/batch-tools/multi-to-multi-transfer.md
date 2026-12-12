---
description: "Solana vele-naar-vele-transfer: meerdere verzendwallets op regel afgestemd op meerdere ontvangstadressen."
---

# Solana: vele-naar-vele-transfers

**[Tool openen](https://sol.gtokentool.com/nl/batchTool/batchTransfer/ManyToManyTransfer)** <!-- tool-cta -->

Met de vele-naar-vele-transfer van GTokenTool stuur je in bulk gericht van **meerdere verzendwallets naar meerdere ontvangstadressen**: de privésleutel op regel N hoort bij het ontvangstadres op regel N. Elk paar ondertekent en betaalt met zijn eigen verzendwallet, wat handig is om geld tussen meerdere accounts te verdelen. Je kunt dit combineren met [bulkverzending](transfer-token.md) (één naar veel) en daarna indien nodig [bulkinzameling](batch-collection.md) doen.

De servicekosten van het platform bedragen **0.001 SOL per paar** en worden betaald door **de verzendwallet van dat paar** (plus netwerkkosten).

## Videotutorial

{% embed url="https://youtu.be/vBxTNOHb1wE" %}

## Vereisten

1. Een Solana-wallet ([installatiehandleiding voor de Phantom-wallet](https://docs.gtokentool.com/solana/auxiliary-tutorial/phantom-wallet-installation)) om de pagina te verbinden (als de pagina dat vraagt).
2. De **privésleutel van elk verzendadres** en de daarbij horende **ontvangstadressen** (de regels moeten op elkaar aansluiten: privésleutel op regel N hoort bij het ontvangstadres op regel N).
3. Genoeg SOL in elke verzendwallet voor de servicekosten van **0.001 SOL**, de netwerkkosten en het bedrag dat je wilt versturen.
4. Kies netwerk **Mainnet (Main)**. Op de schermafbeeldingen staat soms "Connect" zonder dat er verbinding is; kies in de praktijk mainnet.
5. Geïmporteerde privésleutels worden alleen lokaal gebruikt om te ondertekenen en gaan niet naar de server; gebruik toch bij voorkeur een aparte wallet met een klein bedrag en controleer of je op de officiële site zit.

## Stappen

De pagina werkt in drie stappen: **Voorbereiden → Bevestigen → Versturen**. Stap 1 hieronder heeft een schermafbeelding van het nieuwe platform; van de schermen van stap 2 en 3 zijn geen nieuwe opnames gemaakt, dus die uitleg is gebaseerd op de actuele teksten op de pagina. Volg bij het uitvoeren altijd het formulier dat je online ziet.

### 1. Open de pagina en doorloop "Voorbereiden"

Open de pagina: [https://sol.gtokentool.com/zh-CN/batchTool/batchTransfer/ManyToManyTransfer](https://sol.gtokentool.com/zh-CN/batchTool/batchTransfer/ManyToManyTransfer)

Kies rechtsboven **Solana Mainnet**. Vul bij "Voorbereiden" in:

* **Tokenadres**: het mintadres van het token dat je verstuurt; **laat je dit leeg, dan verstuur je SOL**
* **Verzendadressen (privésleutels)**: één privésleutel per regel; je kunt ook een bestand uploaden of alles wissen en opnieuw invullen
* **Ontvangstadressen**: één publiek adres per regel, regel voor regel gekoppeld aan de privésleutels links

Controleer of het aantal regels aan beide kanten gelijk is en of de adressen kloppen, en klik dan op "Volgende". Onderaan de pagina staat dat de kosten ongeveer **0.001 SOL** bedragen (per paar).

<figure><img src="../../.gitbook/assets/en-solliq-m2m-prepare.png" alt="Voorbereidingsstap van de vele-naar-vele-transfer"><figcaption><p>Vele-naar-vele-transfer · stap 1 Voorbereiden</p></figcaption></figure>

### 2. "Bevestigen": bedrag en interval instellen

In "Bevestigen" zet de pagina de tokeninformatie, het aantal paren en de geschatte kosten voor je op een rij. Hier stel je in:

**Over te maken bedrag (kies één optie):**

* **Vast bedrag**: elk paar verstuurt hetzelfde bedrag
* **Volledig saldo**: het volledige beschikbare saldo van dat token (of SOL)
* **Vast bedrag behouden**: je houdt een opgegeven bedrag achter en verstuurt de rest
* **Willekeurig bereik**: een willekeurig bedrag tussen minimum en maximum
* **Aangepast bedrag**: per paar een eigen bedrag

**Tijdsinterval (optioneel):**

* **Geen interval**: zo veel mogelijk parallel versturen
* **Vast interval / willekeurig interval**: **na elkaar** versturen met een interval, om pieken in korte tijd te beperken

Ververs de saldi en controleer of elke verzendwallet genoeg heeft, klik daarna op de knop om verder te gaan naar de volgende stap.

{% hint style="warning" %}
Transacties on-chain zijn onomkeerbaar. Bij een verkeerd ontvangstadres is je tegoed niet meer terug te halen, dus controleer elke regel voordat je verstuurt.
{% endhint %}

### 3. "Versturen" en het resultaat bekijken

In de stap "Versturen" voer je de transacties uit. Hoe meer adresparen, hoe langer het duurt; ververs de pagina niet tijdens de uitvoering. Daarna zie je per transactie de status en de hash, die je op [Solscan](https://solscan.io) kunt controleren.

{% hint style="info" %}
Privésleutels worden alleen lokaal gebruikt om te ondertekenen; het platform verzamelt of uploadt ze niet. Het officiële team vraagt nooit om je privésleutel. Gebruik bij voorkeur een aparte wallet met een klein bedrag en let op de veiligheid van je omgeving wanneer je privésleutels kopieert.
{% endhint %}

## Resultaat en aandachtspunten

* Als de status succesvol is en je de hash in de block explorer terugziet, staat dat paar on-chain.
* De kosten bedragen **0.001 SOL per paar** en worden betaald door de bijbehorende verzendwallet; heeft één verzendwallet te weinig SOL, dan kan dat paar mislukken.
* Zonder interval worden transacties parallel verstuurd; met interval na elkaar. De exacte teksten van de bediening kunnen afwijken; de pagina is leidend (voor stap 2 en 3 zijn dit keer geen nieuwe schermafbeeldingen toegevoegd).

## Veelgestelde vragen

### V: Hoe horen verzendprivésleutels en ontvangstadressen bij elkaar?

**A:** Op regel: de privésleutel op regel N hoort bij het ontvangstadres op regel N. Beide kanten moeten evenveel regels hebben.

### V: Kan elk paar een ander bedrag krijgen?

**A:** Ja. Kies "Aangepast bedrag" of gebruik "Willekeurig bereik" om verschillende bedragen te genereren.

### V: Zijn mijn privésleutels veilig?

**A:** Privésleutels worden alleen in de browser gebruikt om te ondertekenen en komen niet op de server terecht. Gebruik toch bij voorkeur een aparte wallet met een klein bedrag en controleer of je de officiële site bezoekt.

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
