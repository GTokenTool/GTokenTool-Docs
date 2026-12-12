---
description: "Het traject van token maken op TON in één klik"
---

# Token maken op TON in één klik

**[Tool openen](https://ton.gtokentool.com/create)** <!-- tool-cta -->

**Token maken op TON in één klik** is een snelle tool voor projectteams en ontwikkelaars die zelf een token op TON willen zetten. De tool is **zonder code, met snelle bevestiging on-chain en veilig en compliant**, laat je de tokenparameters zelf instellen en deployt het contract in één klik.

Op de TON-site van GTokenTool vul je de naam, afkorting, decimalen, initiële mint, beschrijving en het logo in, verbind je je wallet en onderteken je de deploy-transactie. Daarna staat je Jetton-token op TON — zonder één regel code.

## Videotutorial

{% embed url="https://youtu.be/O-lJQJFjF0A" %}

## Vereisten

1. Een Tonkeeper-wallet ([Tonkeeper installeren](https://docs.gtokentool.com/ton-jiao-cheng/tonkeeper-qian-bao-an-zhuang-jiao-cheng)).
2. De servicekosten zijn **5 TON**; netwerkkosten (gas) komen erbij, in het bedrag dat je wallet toont. Zorg voor 5 TON servicekosten en wat extra gas.
3. Tokenlogo: een afbeelding van maximaal 1 MB, bij voorkeur een PNG van 256×256 met transparante achtergrond; een link naar de afbeelding werkt ook.
4. Tokeninfo: volledige naam, afkorting, decimalen (standaard 9), initiële mint en beschrijving (optioneel).
5. Standaard wordt het TON-mainnet gebruikt; voor het testnet zet je `?testnet` achter de URL.

## Stappen

### 1. Wallet verbinden

Open de aanmaakpagina [https://ton.gtokentool.com/create](https://ton.gtokentool.com/create) en klik rechtsboven op «Wallet verbinden».

Kies in het venster **Wallets** en daarna **Tonkeeper**; bevestig de verbinding in je wallet.

<figure><img src="../.gitbook/assets/en-ton2-connect-wallet.png" alt=""><figcaption><p>Klik rechtsboven op «Wallet verbinden»</p></figcaption></figure>

### 2. Tokeninfo invullen

**Logo:** klik op «Afbeelding uploaden» en kies een bestand (max. 1 MB), of plak de link naar de afbeelding in het veld. Gebruik bij voorkeur een PNG van 256×256 met transparante achtergrond.

**Volledige naam:** de naam van het token, bijvoorbeeld `GToken voorbeeld`. Spaties zijn toegestaan; meestal 1–3 woorden.

**Afkorting:** het symbool dat je in je walletsaldo ziet, bijvoorbeeld `GTD`; meestal 3–5 hoofdletters.

**Decimalen:** het aantal cijfers achter de komma, standaard 9 — ook de standaardwaarde op TON.

**Aantal tokens:** hoeveel tokens er bij de deploy in één keer worden gemint en naar de aanmakende wallet gaan; decimalen zijn toegestaan.

**Beschrijving:** optioneel, één zin over het project.

<figure><img src="../.gitbook/assets/en-ton2-create-form.png" alt=""><figcaption><p>Tokeninfo invullen</p></figcaption></figure>

### 3. Kosten controleren en deployen

Onderaan de pagina staat bij «Kostenoverzicht» de servicekosten van **5 TON**; netwerkkosten (gas) zie je in je wallet.

Klopt alles, klik dan op «Deploy», bevestig de transactie in Tonkeeper en betaal de kosten. Wacht tot de transactie on-chain is. (Het walletvenster kan «Keeper» heten; dat is dezelfde wallet. Zolang er geen wallet is verbonden, heet de knop «Wallet verbinden» en pas daarna «Deploy».)

<figure><img src="../.gitbook/assets/en-ton3-create-deploy.png" alt=""><figcaption><p>De transactie in je wallet bevestigen</p></figcaption></figure>

### 4. Na de deploy

Na een geslaagde deploy ga je automatisch naar de tokendetailpagina, waar je het contractadres, de houders en de tokeninfo ziet.

* Voor extra minten, het aanpassen van naam, afkorting of beschrijving, of het afstand doen van beheerdersrechten gebruik je «Token beheren».
* Nieuwe tokens verschijnen niet automatisch in de assetlijst van Tonkeeper; zet ze aan via «Tokeninstellingen» in de wallet.

## Resultaat en belangrijke opmerkingen

* Je komt op de tokendetailpagina en het contractadres is te vinden in een TON-block explorer: dan is de deploy gelukt.
* Servicekosten 5 TON, netwerkkosten apart; het exacte bedrag staat in je wallet.
* De aanmakende wallet is de tokenbeheerder en kan naam, afkorting, beschrijving en logo wijzigen en extra minten. Weet je zeker dat je niets meer wilt aanpassen, dan kun je afstand doen van het beheerderschap (servicekosten 2 TON plus gas, onomkeerbaar).

## Veelgestelde vragen (FAQ)

### Q: Wat betekent foutmelding 503?

**A:** De verbinding is instabiel; ververs de pagina en probeer het opnieuw.

### Q: Waarom zie ik het token niet in Tonkeeper?

**A:** Controleer eerst of het walletadres klopt — TON kent meerdere adresvormen, dus gebruik de vorm die je bij de uitgifte hebt gebruikt. Kijk daarna of het token in «Tokeninstellingen» aan staat.

### Q: Hoeveel TON heb ik nodig in de wallet?

**A:** Servicekosten 5 TON plus netwerkkosten. Zorg voor 5 TON servicekosten en wat extra gas.

### Q: Zijn er limieten aan de naam en de afkorting?

**A:** Houd de hints op de pagina aan: de volledige naam is meestal 1–3 woorden en de afkorting 3–5 hoofdletters.

### Q: Kan ik de tokeninfo na de deploy nog aanpassen?

**A:** Ja. De aanmakende wallet is de tokenbeheerder en kan via «Token beheren» naam, afkorting, beschrijving en logo wijzigen en extra minten. Weet je zeker dat je niets meer wilt aanpassen, dan kun je afstand doen van het beheerderschap (servicekosten 2 TON plus gas, onomkeerbaar).

## GTokenTool volgen <a href="#lian-jie-gtokentool" id="lian-jie-gtokentool"></a>

* **Telegram-community**: [Word lid van de officiële groep](https://t.me/gtokentool)
* **Twitter (X)**: [Volg ons voor het laatste nieuws](https://x.com/gtokentool)
* **Officiële documentatie**: [Bekijk de Gitbook-documentatie](https://docs.gtokentool.com/)
* **Open source**: [Ga naar de GitHub-repo](https://github.com/Gtokentool/docs/blob/master/SUMMARY.md)
* **Videotutorials**: [Abonneer je op het YouTube-kanaal](https://www.youtube.com/@GTokenTool)

> Risicowaarschuwing en disclaimer
>
> GTokenTool behoudt zich het recht voor deze aankondiging op elk moment en naar eigen goeddunken, om welke reden dan ook, te wijzigen of in te trekken, zonder voorafgaande kennisgeving.
>
> De bovenstaande informatie is uitsluitend algemeen van aard. GTokenTool doet geen aanbeveling of garantie met betrekking tot virtuele assets, producten of promoties op dit platform. De prijzen van virtuele assets schommelen sterk en handelen in virtuele assets brengt grote risico's met zich mee. **Investeer voorzichtig.**
