---
description: "Haal met de wallet die het opneemrecht heeft de overdrachtskosten op die bij Token-2022-transfers in de tokenaccounts zijn ingehouden."
---

# Solana SPL Token 2022: overdrachtskosten ophalen

Bij Token-2022-tokens met de transferfee-extensie komen de kosten van een transfer niet direct binnen; ze worden tijdelijk ingehouden in de afzonderlijke tokenaccounts. De ophaalfunctie scant deze ingehouden saldi en boekt ze naar het tokenaccount dat op naam staat van de wallet met het opneemrecht.

Deze functie werkt alleen voor Token-2022-tokens met de transferfee-extensie. Bij standaard SPL-tokens, oudere tokens en Token-2022 zonder feeextensie meldt de tool bij het laden van het adres dat het niet ondersteund wordt: er wordt niets ingehouden en er valt dus niets op te halen. Hoe je een token met overdrachtskosten maakt, staat in [Solana SPL Token 2022: token met overdrachtskosten maken](token-2022-creation.md).

## Vereisten

Controleer twee dingen voordat je begint:

* **De verbonden wallet moet het huidige opneemrecht van dit token hebben** (withdraw withheld authority). Is het opneemrecht opgegeven of nooit ingesteld, dan komen de ingehouden kosten niet vrij en blijven ze in de tokenaccounts staan. Ook de configuratie van de overdrachtskosten kan alleen met de wallet die het recht nu heeft worden gewijzigd.
* **De wallet heeft minstens 0.052 SOL.** De tool betaalt eerst netwerk- en prioriteitskosten voordat het scannen begint; de servicekosten van 0.05 SOL komen bij de laatste ophaaltransactie.

## Stappen

### 1. Het token kiezen

Open “Overdrachtskosten ophalen” en kies een Token-2022-token uit de tokenlijst van je wallet, of plak direct het tokenadres. De pagina leest de mint on-chain en controleert of er een configuratie voor overdrachtskosten is.

<figure><img src="../../.gitbook/assets/en-soltokb-fee-address.png" alt=""><figcaption><p>Token-2022-token invoeren</p></figcaption></figure>

### 2. De wallet met het opneemrecht verbinden

Verbind de wallet die het opneemrecht heeft. Het adres van het opneemrecht op de pagina moet gelijk zijn aan het adres van de huidige wallet.

<figure><img src="../../.gitbook/assets/image (290).png" alt=""><figcaption><p>Adres van het opneemrecht en walletadres zijn gelijk</p></figcaption></figure>

### 3. Scannen en ophalen

Klik op scannen en bevestig het ophalen. De tool scant de ingehouden saldi van alle tokenaccounts van dit token (inclusief poolkluizen en programmarekeningen), neemt alleen accounts met een ingehouden bedrag groter dan 0 mee in de transactie en toont het aantal gevonden accounts op de pagina.

<figure><img src="../../.gitbook/assets/image (294).png" alt=""><figcaption><p>Klikken op scannen en ophalen</p></figcaption></figure>

* Elke transactie bevat maximaal 30 accounts; alle transacties delen één blockhash en worden na één handtekening achter elkaar verstuurd en per transactie bevestigd.
* De ingehouden kosten komen in het bijbehorende tokenaccount van dit token op jouw naam. Bestaat dat account niet, dan wordt het in de eerste transactie aangemaakt; de huur bedraagt ongeveer 0.00204 SOL en je krijgt die terug als je het account later sluit.
* Onderaan de pagina staat een link naar de laatste transactie.

## Hoe je de resultaten leest

* Ophalen mint geen tokens en verandert de totale supply niet: de kosten zijn bij elke transfer al van de betaler afgeschreven; ophalen boekt het ingehouden saldo alleen naar jouw account.
* Het werkelijke bedrag kan afwijken van “transactiebedrag × tarief”: het tarief bestaat uit een basispoint-tarief plus een maximum per transactie, het ingehouden saldo is de som van veel transfers en kan bovendien tariefwijzigingen overspannen.
* Meldt de tool “geen overdrachtskosten om op te halen”, dan zijn er sinds het inschakelen van de overdrachtskosten nog geen transfers geweest, of je hebt ze al opgehaald. Transfers naar een pool of programmarekening vallen ook onder de kosten en worden dus ook ingehouden.
* Je kunt de kosten niet naar een andere wallet halen: de ophaaltransactie wordt ondertekend door de wallet met het recht en boekt alleen naar het eigen tokenaccount. Wil je ze naar een ander adres halen, dan moet je eerst het opneemrecht daaraan overdragen.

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
