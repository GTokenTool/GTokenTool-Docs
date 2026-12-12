---
description: "Houdt de kooporders van gekozen tokens in de gaten en verkoopt automatisch volgens je eigen regels."
---

# Copy-sellbot op Solana

**[Tool openen](https://sol.gtokentool.com/nl/market/followUpSell)** <!-- tool-cta -->

De copy-sellbot houdt de kooporders in de gaten van de Solana-tokens die je selecteert en verkoopt volgens je verkoopregels. Je kunt één wallet alle gekozen tokens laten volgen, of wallets en tokens in volgorde één-op-één aan elkaar koppelen. Laat de pagina open staan zodra de bot draait.

## Vereisten

1. Een computer of telefoon met een Solana-wallet ([Phantom-wallet installeren](../auxiliary-tutorial/phantom-wallet-installation.md)).
2. De adressen van de tokens die je wilt volgen. In «Verkoopregels» op deze pagina is de liquiditeitspool-route RAYDIUM CLMM (momenteel ondersteund) en is de basistoken USDC.
3. De wallets die de verkopen uitvoeren. Die importeer je onder «Uitvoerende wallets». De pagina vermeldt «Lokale sessie · geen bewaring van privésleutels». Stuur je privésleutel nooit naar iemand en laat hem niet zien in chats of screenshots.
4. Voldoende SOL in de uitvoerende wallets (voor netwerkkosten en priority fees), de tokens die je wilt verkopen en een beetje USDC.
5. Wil je de verkoopresultaten naar Telegram sturen, regel dan eerst het groeps-ID via [Copy-sellmeldingen instellen](set-up-follow-up-selling-broadcasts-tutorial.md).
6. De pagina toont 5% verkoopkosten.

## Stappen

### 1. Open de copy-sellpagina en verbind je wallet

Open de pagina van de copy-sellbot: [https://sol.gtokentool.com/zh-CN/market/followUpSell](https://sol.gtokentool.com/zh-CN/market/followUpSell)

Klik rechtsboven op **Connect** om je wallet te verbinden en controleer dat het netwerk **Solana Mainnet** is.

<figure><img src="../../.gitbook/assets/followupsell-enter.png" alt="Copy-sellpagina met rechtsboven Connect en Solana Mainnet"><figcaption><p>Open de copy-sellpagina, verbind je wallet en controleer dat het netwerk Solana Mainnet is</p></figcaption></figure>

### 2. Kies de monitoringsmodus en voeg tokens toe

Kies onder «Tokens volgen» een modus. Standaard staat «Veel-op-veel-monitoring» aan: elke wallet hoort bij een token, wallet 1 bij token 1, en zo verder. «Eén-op-veel-monitoring» betekent: je kiest één wallet en die volgt alle gekozen tokens.

Zolang er nog geen tokens zijn, meldt de lijst: «Nog geen tokens. Voeg een tokenadres toe om de eerste monitoringtaak te maken.»

<figure><img src="../../.gitbook/assets/a2-followupsell-token-list-empty.png" alt="Tokens volgen: één-op-veel en veel-op-veel, lege lijst"><figcaption><p>Kies «Eén-op-veel-monitoring» of «Veel-op-veel-monitoring» en voeg daarna tokens toe</p></figcaption></figure>

Klik op «+ Token toevoegen» en vul in het venster «Tokenmonitoring toevoegen» de adressen in volgens «Voer een tokenadres in, één per regel». Onderaan het venster zie je het aantal adressen na ontdubbeling. Je kunt op «Wissen» klikken en opnieuw beginnen, of op «Bevestigen» klikken om toe te voegen.

<figure><img src="../../.gitbook/assets/a3-add-token-modal.png" alt="Venster Tokenmonitoring toevoegen"><figcaption><p>Voer een tokenadres in, één per regel, en bevestig</p></figcaption></figure>

### 3. Stel de verkoopregels in

In «Verkoopregels» is de liquiditeitspool-route op dit moment RAYDIUM CLMM, met de markering «momenteel ondersteund»; de basistoken is USDC.

«Filteren op koopordergrootte» en «Volledige positie verkopen en daarna blijven volgen» kun je naar wens aanzetten. Zet je «Filteren op koopordergrootte» aan, dan kun je «Minimaal USDC-bedrag» en «Minimaal aantal tokens» invullen; leeg laten betekent geen limiet. Zet je «Volledige positie verkopen en daarna blijven volgen» aan, dan kun je een «USDC-drempel» invullen: bij het bereiken van die drempel verkoopt de bot eerst de hele positie in één keer en volgt daarna de volgende kooporders. Zonder filter volgt de bot elke opgevangen kooporder.

<figure><img src="../../.gitbook/assets/a4-followupsell-sell-rules.png" alt="Verkoopregels: RAYDIUM CLMM, basistoken USDC"><figcaption><p>Verkoopregels: liquiditeitspool-route RAYDIUM CLMM, basistoken USDC</p></figcaption></figure>

### 4. Telegram-meldingen instellen (optioneel)

«Meldingen en infrastructuur» is optioneel: zonder invulling werkt de monitoring gewoon. Op de copy-sellpagina staat «Telegram-meldingen» standaard aan. Vul bij «Groeps-ID» je Telegram-groeps-ID in; de placeholder is «Voer je Telegram-groeps-ID in». Hoe je het groeps-ID opvraagt en de meldingsbot uitnodigt, staat in [Copy-sellmeldingen instellen](set-up-follow-up-selling-broadcasts-tutorial.md).

<figure><img src="../../.gitbook/assets/a5-followupsell-telegram.png" alt="Telegram-meldingen en groeps-ID"><figcaption><p>Op de copy-sellpagina staan Telegram-meldingen standaard aan; vul bij «Groeps-ID» je groeps-ID in</p></figcaption></figure>

### 5. Uitvoerende wallets importeren

Klik onder «Uitvoerende wallets» op «Wallet importeren». Je kunt ook «Wallets verversen», «Alles verwijderen», «Overboeken» en «Inzamelen» gebruiken. De tabelkolommen zijn: #, adres, SOL-saldo, USDC-saldo, actie. Is de lijst leeg, dan staat er: nog geen wallets geïmporteerd, klik op «Wallet importeren» om er een toe te voegen. De pagina zegt: «Importeer wat je nodig hebt; dubbele wallets zijn toegestaan.»

Klik voor elk gebruik op «Wallets verversen» om de nieuwste saldi te zien. Plak je privésleutel niet in tutorials of chats.

In de één-op-veel-modus volgt één wallet alle gekozen tokens. In de veel-op-veel-modus hoort wallet 1 bij token 1; volgens de veelgestelde vragen op de pagina moet het aantal aangevinkte wallets gelijk zijn aan het aantal gekozen tokens, en de gebruiksaanwijzing voegt toe dat het aantal aangevinkte wallets niet groter mag zijn dan het aantal gekozen tokens.

<figure><img src="../../.gitbook/assets/a6-followupsell-wallets-empty.png" alt="Lege staat van uitvoerende wallets"><figcaption><p>Importeer de uitvoerende wallets. Zolang er niets is geïmporteerd, is de lijst leeg</p></figcaption></figure>

### 6. Loop de controle voor het starten na en klik op «Niet-gevolgde tokens starten»

Bekijk onder «Monitoring starten» de «Controle voor het starten». Zolang er iets ontbreekt, krijg je per onderdeel een melding: bij tokens «minimaal één selecteren», bij wallets «importeer een wallet», en aan de kant van de verkoopregels staat «elke opgevangen kooporder». Is de controle in orde, klik dan op «Niet-gevolgde tokens starten». Stoppen doe je met «Selectie stoppen».

Zolang tokens en wallets niet klaar zijn, is «Niet-gevolgde tokens starten» niet beschikbaar.

<figure><img src="../../.gitbook/assets/a7-followupsell-start-buttons.png" alt="Controle voor het starten, Niet-gevolgde tokens starten, Selectie stoppen"><figcaption><p>Loop de controle voor het starten na en klik op «Niet-gevolgde tokens starten»</p></figcaption></figure>

### 7. Laat de pagina open staan en bekijk het uitvoeringslog

Laat de pagina open staan zodra de bot draait. Zolang er niets gebeurt, staat in het uitvoeringslog: «Nog geen gebeurtenissen. Zodra de monitoring draait, verschijnen hier de opgevangen kooporders, verkoopresultaten en transactielinks.» Met «Log wissen» ruim je de geschiedenis op. Onder het log staan «Verkoopkosten · 5%» en «Lokale sessie · geen bewaring van privésleutels».

<figure><img src="../../.gitbook/assets/a8-followupsell-logs-empty.png" alt="Leeg uitvoeringslog met onderaan 5% verkoopkosten"><figcaption><p>Uitvoeringslog. Onderaan staan 5% verkoopkosten, een lokale sessie en geen bewaring van privésleutels</p></figcaption></figure>

Heb je Telegram-meldingen ingesteld, dan verschijnen er ook verkoopberichten in de groep. De afbeelding hieronder dient alleen om het berichtformaat te vergelijken en is niet het resultaat van deze sessie.

<figure><img src="../../.gitbook/assets/photo_2025-07-18_11-28-52.jpg" alt="Voorbeeld van een Telegram-verkoopbericht"><figcaption><p>Voorbeeld van het Telegram-meldingsformaat (niet het resultaat van deze sessie)</p></figcaption></figure>

## Resultaat en belangrijke opmerkingen

* Elke verkoop is een echte on-chain transactie. Controleer voor het starten de monitoringsmodus, de verkoopregels, de drempels en de koppeling tussen wallets en tokens.
* Laat de pagina open staan zolang de bot draait, anders kan de monitoring stoppen.
* De verkoopkosten bedragen 5%.
* Bij één-op-veel en veel-op-veel horen wallets anders bij tokens; controleer eerst welke modus actief is voordat je wallets importeert of aanvinkt.

## Veelgestelde vragen

### Q: Wat kost de copy-sellbot?

**A:** De pagina toont 5% servicekosten (5% verkoopkosten).

### Q: Welke wallets gebruikt de copy-sellbot?

**A:** In de één-op-veel-modus volgt één wallet alle gekozen tokens; in de veel-op-veel-modus hoort wallet 1 bij token 1 en moet het aantal aangevinkte wallets gelijk zijn aan het aantal gekozen tokens.

### Q: Verkoopt de bot automatisch?

**A:** Ja. Zodra een verkoopregel wordt geraakt, voert de bot de verkoop automatisch uit. Elke verkoop is een echte on-chain transactie, dus controleer voor het starten de triggers, de drempels en de koppeling tussen wallets en tokens.

### Q: Welke pools worden op dit moment ondersteund?

**A:** In «Verkoopregels» is de liquiditeitspool-route nu RAYDIUM CLMM (momenteel ondersteund) en is de basistoken USDC.

### Q: Hoe stel ik Telegram-meldingen in?

**A:** Zie [Copy-sellmeldingen instellen](set-up-follow-up-selling-broadcasts-tutorial.md). Zet op deze pagina «Telegram-meldingen» aan en vul het groeps-ID in.

### Q: Bewaart het platform mijn privésleutel?

**A:** De pagina vermeldt «Lokale sessie · geen bewaring van privésleutels». Werk alleen via «Wallet importeren» op de officiële pagina en stuur je privésleutel nooit naar iemand.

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
