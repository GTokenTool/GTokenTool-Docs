---
description: "Voer een tokenadres in, zonder wallet te verbinden, en zie rechten, metadata, bezitsconcentratie en liquiditeitspools als risico-informatie."
---

# Solana-contractveiligheidsanalyse

De veiligheidsanalyse leest de rechten, de bezitsconcentratie, de liquiditeitspools en de basisgegevens van een Solana-token en markeert de risico's. Gebruik het als eerste risicocheck voordat je koopt of samenwerkt, en verifieer de belangrijkste conclusies altijd nog on-chain of bij de officiële bron van het project.

De functie is gratis en je hoeft geen wallet te verbinden. De resultaten zijn alleen bedoeld als indicatie en vormen geen beleggingsadvies.

## Vereisten

1. Het contractadres van het token dat je wilt analyseren. Haal het bij de officiële kanalen van het project en controleer of je het adres goed hebt overgetypt voordat je de resultaten bekijkt.
2. Je hoeft geen wallet te verbinden en er zijn geen kosten.

## Stappen

### 1. De pagina openen en het juiste netwerk kiezen

Open in de Solana-tools van GTokenTool de “Contractveiligheidsanalyse” (in het tokenbeheermenu rechts: “Contractrisico”). Controleer of rechtsboven **Solana Mainnet** (mainnet) staat. Je kunt deze functie ook zonder walletverbinding gebruiken.

<figure><img src="../../.gitbook/assets/en-soltokb-audit-page.png" alt=""><figcaption><p>Het juiste netwerk kiezen</p></figcaption></figure>

### 2. Het tokenadres invoeren en op “Analyseren” klikken

Plak het contractadres van het token dat je wilt controleren in het veld “Tokenadres” en klik op “Analyseren”.

<figure><img src="../../.gitbook/assets/en-soltokb-audit-analyze.png" alt=""><figcaption><p>Token invoeren en analyseren</p></figcaption></figure>

### 3. Basisgegevens en risicoanalyse bekijken

Na de analyse toont de pagina achtereenvolgens:

**Basisgegevens**: tokennaam, symbool, contractadres, totale supply, en de blockchain, decimalen, het tokentype (bijvoorbeeld SPL Token 2022), het adres van de maker en de beschrijving. Controleer of naam, symbool, supply, decimalen en het programmatype overeenkomen met de officiële informatie. Hetzelfde logo is geen bewijs dat het om hetzelfde token gaat.

**Risicoanalyse**: rechtsboven staan het aantal “veilig” en “risicovol” beoordeelde punten; daaronder zie je per punt het resultaat, met “veilig” of “risicovol” erbij:

* **Contract open source**: het tokenprogramma staat op de keten en het contract zelf kan na uitgifte niet meer worden gewijzigd.
* **Mintrecht**: zolang dit recht actief is, kan de maker op elk moment bijminten.
* **Bevriesrecht**: zolang dit recht actief is, kan de maker elk houderaccount bevriezen.
* **Metadata aanpasbaar**: zolang de metadata gewijzigd kan worden, kunnen naam, symbool of logo later veranderen.
* **Aandeel top 10 houders**: het gezamenlijke aandeel van de tien grootste houderadressen. Een hoog aandeel betekent een sterke concentratie, waardoor grote verkopen de koers makkelijk onderuit halen.

<figure><img src="../../.gitbook/assets/en-soltokb-audit-risk.png" alt=""><figcaption><p>Basisgegevens en risicoanalyse</p></figcaption></figure>

### 4. Liquiditeitspools en bezitsverdeling bekijken

Scroll verder naar beneden:

**Liquiditeitspools**: de pools van dit token met de bedragen. Zijn er geen pools, dan staat er “Nog geen gegevens”.

**Bezitsverdeling**: het aantal houderadressen, het aandeel van de top 10, en van de tien grootste houders de rang, het adres, het aandeel en het aantal tokens.

<figure><img src="../../.gitbook/assets/en-soltokb-audit-holders.png" alt=""><figcaption><p>Liquiditeitspools en bezitsverdeling</p></figcaption></figure>

## Hoe je de resultaten leest

* Zolang het mint-, bevries- en updaterecht actief zijn, kunnen houders de supply aanpassen, accounts bevriezen of de metadata wijzigen. De pagina waarschuwt ook: tokens waarmee je kunt bijminten of het tarief kunt wijzigen, zijn riskanter. Wordt het verkooptarief bijvoorbeeld op 99% gezet, dan verandert het token in een honeypot waar je niet meer uit kunt verkopen; bijminten kan hetzelfde effect hebben.
* Hoe hoger het aandeel van de top 10, hoe geconcentreerder het bezit en hoe groter de invloed van grote verkopen op de koers.
* Deze tool doet alleen een eerste check. De resultaten zijn een indicatie en geen beleggingsadvies. Verifieer de belangrijkste conclusies in een block explorer of bij de officiële bron van het project.

## Veelgestelde vragen (FAQ)

### Q: Moet ik mijn wallet verbinden voor de veiligheidsanalyse?

**A:** Nee. Je voert het tokenadres in en de analyse start.

### Q: Kost de veiligheidsanalyse geld?

**A:** Nee. Op de pagina staat de servicekosten als “gratis”.

### Q: Kan ik gerust kopen als de analyse “veilig” aangeeft?

**A:** Nee. De analyse is alleen een eerste risicocheck en vormt geen beleggingsadvies. Verifieer de belangrijkste conclusies nog on-chain of bij de officiële bron.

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
