---
description: "Houdt kooporders van tokens in de gaten volgens je eigen regels en bevriest automatisch of stuurt eerst een Telegram-melding."
---

# Automatisch bevriezen op Solana

**[Tool openen](https://sol.gtokentool.com/nl/market/autoFreeze)** <!-- tool-cta -->

Automatisch bevriezen houdt de Solana-tokens in de gaten die je selecteert en behandelt holdings die aan je regels voldoen; je kunt ook eerst een melding via Telegram ontvangen en daarna zelf bevestigen. Je kunt één wallet een hele reeks tokens laten volgen, of wallets en tokens in volgorde aan elkaar koppelen. Laat de pagina open staan zodra de bot draait.

## Vereisten

1. Een computer of telefoon met een Solana-wallet ([Phantom-wallet installeren](../auxiliary-tutorial/phantom-wallet-installation.md)).
2. De adressen van de tokens die je wilt volgen.
3. De wallets die de bevriezing uitvoeren; die importeer je onder «Uitvoerende freeze-wallets». Stuur je privésleutel nooit naar iemand en laat hem niet zien in chats of screenshots.
4. Voldoende SOL en tokens in de volgwallet, plus een beetje USDC. De «Toelichting» op de pagina zegt: op dit moment worden het toevoegen en volgen van USDC-liquiditeitspools op Raydium CLMM ondersteund.
5. Wil je Telegram-meldingen ontvangen, regel dan eerst het groeps-ID via [Auto-freezemeldingen instellen](set-up-auto-freeze-broadcasts-tutorial.md). Op deze pagina staan «Telegram-meldingen» standaard uit; die moet je zelf aanzetten.
6. De pagina toont 5% kosten; Solana-netwerkkosten en priority fees worden apart gerekend.

## Stappen

### 1. Open de auto-freezepagina en verbind je wallet

Open de auto-freezepagina: [https://sol.gtokentool.com/zh-CN/market/autoFreeze](https://sol.gtokentool.com/zh-CN/market/autoFreeze)

Klik rechtsboven op **Connect** om je wallet te verbinden en controleer dat het netwerk **Solana Mainnet** is.

<figure><img src="../../.gitbook/assets/autofreeze-enter.png" alt="Auto-freezepagina met rechtsboven Connect en Solana Mainnet"><figcaption><p>Open de auto-freezepagina, verbind je wallet en controleer dat het netwerk Solana Mainnet is</p></figcaption></figure>

### 2. Kies de monitoringsmodus

Kies in «Monitorinstellingen» een modus. Standaard staat «Eén-op-veel-monitoring» aan, met de uitleg: je kiest één wallet en die volgt alle gekozen tokens. «Veel-op-veel-monitoring» betekent dat elke wallet bij een token hoort, wallet 1 bij token 1, en zo verder. Gebruik «Eén-op-veel» als alle tokens dezelfde ondertekenende wallet delen; gebruik «Veel-op-veel» als elk token een eigen wallet nodig heeft.

<figure><img src="../../.gitbook/assets/b2-autofreeze-monitor-settings.png" alt="Monitorinstellingen: één-op-veel-monitoring, automatisch bevriezen, automatisch aan monitoring koppelen, geavanceerde instellingen"><figcaption><p>Standaard staat «Eén-op-veel-monitoring» aan. Automatisch bevriezen en automatisch aan monitoring koppelen staan standaard uit</p></figcaption></figure>

### 3. Zet zo nodig «automatisch bevriezen» en «automatisch aan monitoring koppelen» aan

«Automatisch bevriezen» staat standaard uit, met de uitleg: standaard wordt er via de TG-bot halfautomatisch bevroren.

«Automatisch aan monitoring koppelen» staat standaard uit, met de uitleg: dit is nodig in combinatie met geautomatiseerd market making; zet je het aan, dan synchroniseert de tool automatisch de tokeninfo en koppelt die aan de monitoring, zonder dat je iets handmatig hoeft te starten. Leeg voor gebruik eerst de tokenlijst. Gebruik je geen bijbehorende geautomatiseerde market making, laat de optie dan uit.

Automatisch bevriezen en Telegram-meldingen zijn twee losse schakelaars: je kunt er één aanzetten of beide.

### 4. Klap zo nodig «Geavanceerde instellingen» open (optioneel)

«Geavanceerde instellingen» is gemarkeerd als optioneel en standaard ingeklapt. Na het openen kun je meldingen, triggers en een whitelist instellen.

**Telegram-meldingen:** op deze pagina standaard uit. Na het aanzetten verschijnt «Groeps-ID», met de placeholder «Voer je Telegram-groeps-ID in». Hoe je het groeps-ID opvraagt en de meldingsbot uitnodigt, staat in [Auto-freezemeldingen instellen](set-up-auto-freeze-broadcasts-tutorial.md).

<figure><img src="../../.gitbook/assets/b3-autofreeze-telegram.png" alt="Telegram-meldingen en groeps-ID na het aanzetten"><figcaption><p>Op deze pagina staan Telegram-meldingen standaard uit; zet ze aan en vul «Groeps-ID» in</p></figcaption></figure>

**Triggers:** standaard wordt alles geactiveerd. «Filteren op koopordergrootte» staat standaard uit. Na het aanzetten verschijnen «SOL-aankoopvolume ≥» en «TOKEN-aankoopvolume ≥», met de placeholder «Laat leeg als je deze voorwaarde niet wilt». Er is hier geen USDC-veld.

<figure><img src="../../.gitbook/assets/b4-autofreeze-trigger-fields.png" alt="Filteren op koopordergrootte: SOL-aankoopvolume en TOKEN-aankoopvolume"><figcaption><p>Na het aanzetten van «Filteren op koopordergrootte» stel je een voorwaarde in op het SOL- of het TOKEN-aankoopvolume</p></figcaption></figure>

**Freeze-whitelist:** adressen op de whitelist worden niet bevroren. Na het openen vul je ze in volgens «één walletadres per regel».

<figure><img src="../../.gitbook/assets/b5-autofreeze-whitelist-empty.png" alt="Freeze-whitelist met placeholder één walletadres per regel"><figcaption><p>Freeze-whitelist: één walletadres per regel</p></figcaption></figure>

**DEX-keuze / liquiditeitspool-route:** de standaardwaarde is PumpFun Swap en de dropdown bevat op dit moment Raydium CLMM en PumpFun Swap. Tegelijk zegt de «Toelichting» op de pagina: «Op dit moment worden het toevoegen en volgen van USDC-liquiditeitspools op Raydium CLMM ondersteund. Zorg dat de volgwallet voldoende SOL en tokens heeft, en een kleine hoeveelheid USDC.» En: «Wil je tokens toevoegen, stop dan eerst het volgen. Lukt stoppen niet, ververs dan de pagina.» In de dropdown staat dus PumpFun Swap, terwijl de toelichting alleen Raydium CLMM noemt. Kies op de pagina de DEX van de pool die je echt wilt volgen en let op de aanwijzingen in de «Toelichting».

<figure><img src="../../.gitbook/assets/b6-autofreeze-dex-dropdown.png" alt="DEX-dropdown: Raydium CLMM en PumpFun Swap"><figcaption><p>De DEX-keuze bevat op dit moment Raydium CLMM en PumpFun Swap, standaard PumpFun Swap</p></figcaption></figure>

### 5. Voeg tokens toe aan de tokenreeks

«Tokenreeks» biedt «Token toevoegen», «Selectie verwijderen», «Selectie starten» en «Selectie stoppen». De tabelkolommen zijn: tokenadres, opgevangen kooporders en status. Is de reeks leeg, dan staat er: de reeks bevat nog geen tokens, voeg ze eerst toe of importeer ze in bulk; voer tokenadressen in, één per regel.

Na een klik op «Token toevoegen» of «+ Token toevoegen» opent het venster «Tokenmonitoring toevoegen», net als op de copy-sellpagina: voer tokenadressen in, één per regel, onderaan zie je het aantal adressen na ontdubbeling en je kunt «Wissen» of «Bevestigen».

<figure><img src="../../.gitbook/assets/a3-add-token-modal.png" alt="Venster Tokenmonitoring toevoegen"><figcaption><p>Voeg een token toe aan de tokenreeks, één adres per regel</p></figcaption></figure>

Wil je tokens toevoegen, stop dan eerst het volgen. Lukt stoppen niet, ververs dan de pagina.

### 6. Importeer de uitvoerende freeze-wallets

Klik onder «Uitvoerende freeze-wallets» op «Wallet importeren». Je kunt ook «Wallets verversen» en «Alles verwijderen» gebruiken, plus «Overboeken» en «Inzamelen». De tabelkolommen zijn: #, adres, SOL-saldo, basistoken, actie. Is de lijst leeg, dan staat er: nog geen wallets geïmporteerd, klik op «Wallet importeren» om er een toe te voegen. De pagina zegt: «Importeer wat je nodig hebt; dubbele wallets zijn toegestaan.»

In de één-op-veel-modus delen alle gekozen tokens één ondertekenende wallet. In de veel-op-veel-modus hoort wallet 1 bij token 1 en mag het aantal aangevinkte wallets niet groter zijn dan het aantal gekozen tokens; verwijder je een token, dan worden wallets boven de limiet automatisch uitgevinkt.

<figure><img src="../../.gitbook/assets/b8-autofreeze-wallets-empty.png" alt="Lege staat van uitvoerende freeze-wallets"><figcaption><p>Importeer de uitvoerende freeze-wallets. Zolang er niets is geïmporteerd, is de lijst leeg</p></figcaption></figure>

### 7. Klik op «Selectie starten» en laat de pagina open staan

Vink eerst de tokens en bijbehorende wallets aan die je wilt volgen, loop de monitoringsregels na en klik op «Selectie starten». Stoppen doe je met «Selectie stoppen». Laat de pagina open staan zolang de bot draait.

Zolang er niets gebeurt, meldt het uitvoeringslog dat je na het starten de opgevangen kooporders en resultaten kunt bekijken. Met «Log wissen» ruim je de geschiedenis op. Onder het log staat «Kosten: 5%».

<figure><img src="../../.gitbook/assets/b9-autofreeze-run-and-logs.png" alt="Tokenreeks en uitvoeringslog, kosten 5%"><figcaption><p>Klik in de tokenreeks op «Selectie starten» en bekijk de resultaten in het uitvoeringslog. Onderaan staan de kosten van 5%</p></figcaption></figure>

Heb je Telegram-meldingen aangezet, dan verschijnen er ook meldingen in de groep. De afbeelding hieronder dient alleen om het berichtformaat te vergelijken en is niet het resultaat van deze sessie.

<figure><img src="../../.gitbook/assets/Snipaste_2025-09-05_14-16-45.png" alt="Voorbeeld van een Telegram-melding bij automatisch bevriezen"><figcaption><p>Voorbeeld van het Telegram-meldingsformaat (niet het resultaat van deze sessie)</p></figcaption></figure>

## Resultaat en belangrijke opmerkingen

* Laat de pagina open staan zolang de bot draait, anders kan de monitoring stoppen.
* Automatisch bevriezen en Telegram-meldingen staan los van elkaar: je kunt er één aanzetten of beide.
* De pagina toont 5% kosten; Solana-netwerkkosten en priority fees worden apart gerekend.
* «DEX-keuze» bevat op dit moment PumpFun Swap en Raydium CLMM, maar de «Toelichting» noemt alleen de USDC-liquiditeitspool op Raydium CLMM. Lees beide, kies op basis van de pool die je wilt volgen en negeer de aanwijzingen over benodigde middelen in de «Toelichting» niet.
* Wil je tokens toevoegen, stop dan eerst het volgen; lukt stoppen niet, ververs dan de pagina.

## Veelgestelde vragen

### Q: Wat kost automatisch bevriezen?

**A:** De pagina toont 5% servicekosten. Solana-netwerkkosten en priority fees worden apart gerekend.

### Q: Welke pools ondersteunt automatisch bevriezen?

**A:** De dropdown van «DEX-keuze / liquiditeitspool-route» bevat op dit moment Raydium CLMM en PumpFun Swap, met PumpFun Swap als standaardwaarde. De «Toelichting» op de pagina vermeldt daarnaast: op dit moment worden het toevoegen en volgen van USDC-liquiditeitspools op Raydium CLMM ondersteund. Bekijk beide plekken samen.

### Q: Hoe stel ik Telegram-meldingen in?

**A:** Zie [Auto-freezemeldingen instellen](set-up-auto-freeze-broadcasts-tutorial.md). Open op deze pagina de «Geavanceerde instellingen», zet «Telegram-meldingen» aan en vul het groeps-ID in. Automatisch bevriezen en Telegram-meldingen zijn twee losse schakelaars.

### Q: Wat is het verschil tussen één-op-veel en veel-op-veel?

**A:** In de één-op-veel-modus volgt één ondertekenende wallet alle gekozen tokens; in de veel-op-veel-modus hoort wallet 1 bij token 1 en mag het aantal aangevinkte wallets niet groter zijn dan het aantal gekozen tokens.

### Q: Kan ik in de veel-op-veel-modus meer wallets aanvinken dan tokens?

**A:** Nee. Het aantal aangevinkte wallets volgt het aantal gekozen tokens; verwijder je een token, dan worden wallets boven de limiet automatisch uitgevinkt.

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
