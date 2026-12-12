---
description: "Verplaats native munten en tokens van meerdere oude wallets in één keer naar een nieuw adres: eerst de tokens, de native munt als laatste."
---

# Wallet-assets migreren

**[Tool openen](https://www.gtokentool.com/nl/wallet/migrate?chainId=56)** <!-- tool-cta -->

Wallet-assets migreren brengt de tokens en de native munt van oude wallets naar een nieuw adres: eerst scannen, dan de lijst controleren en tot slot de overboeking bevestigen. De native munt gaat als laatste mee, met genoeg over voor de gas.

## Vereisten

1. De pagina met de EVM wallet-tool: [https://www.gtokentool.com/wallet/migrate?chainId=56](https://www.gtokentool.com/wallet/migrate?chainId=56).
2. De privésleutels van de bronwallets, één per regel; je kunt meerdere oude wallets in één keer verplaatsen.
3. Het doeladres: alle assets van de bronwallets komen daar samen.
4. Zit er op een bronwallet alleen nog tokens en geen native munt, regel dan een wallet die de gas voorschiet.
5. Servicekosten: 0.0001 BNB per token, plus de gas op de keten.

## Stappen

### 1. Vul de privésleutels van de bronwallets en het doeladres in

Vul bij «Privésleutels van bronwallets» één privésleutel per regel en bij «Doeladres» het adres van de nieuwe wallet. Een adres dat je op de opnamestap van Binance hebt gekopieerd, plak je ook zonder `0x` zo in.

<figure><img src="../../.gitbook/assets/wallet-migrate-form.png" alt=""><figcaption><p>Vul de privésleutels van de bronwallets en het doeladres in</p></figcaption></figure>

### 2. Schakel zo nodig het voorschieten van gas in

Heeft een bronwallet alleen nog tokens en geen native munt voor de gas, zet dan «Gas voorschieten via een aparte wallet» aan. Die wallet zorgt er alleen voor dat de bronwallet precies genoeg native munt krijgt; de bronwallet ondertekent de transactie zelf, de privésleutel gaat niet naar de voorschietende partij.

### 3. Stel de scanfilters in en scan

* **Alleen verplaatsen bij waarde ≥ (U)**: 0 betekent alles verplaatsen; tokens zonder prijs doen niet mee in de selectie.
* **Hoeveel BNB op de bronwallet laten**: 0 betekent niets laten staan; vul een bedrag in als je wisselgeld wilt houden.
* **Tokencontracten toevoegen**: tokens die de scan heeft gemist, voeg je handmatig toe met het contractadres.
* **Risicovolle tokens meenemen**: standaard worden airdrop-rommel en honeypot-tokens overgeslagen; zet je dit aan, dan gaat alles mee.

Klik op «Assets scannen»; de pagina toont dan per token het saldo, de decimalen en de servicekosten.

<figure><img src="../../.gitbook/assets/wallet-migrate-scan.png" alt=""><figcaption><p>Controleer de assetlijst na het scannen</p></figcaption></figure>

### 4. Controleer de lijst en migreer

Loop de assets die je wilt verplaatsen één voor één na; risicovolle tokens zijn standaard uitgesloten, vink ze pas terug als je ze hebt gecontroleerd. Bevestig daarna en onderteken zoals de pagina aangeeft: eerst de tokens, de native munt als laatste.

## Resultaat en belangrijke opmerkingen

* Elke asset is een eigen transactie en de servicekosten worden per token gerekend; de native munt gaat als laatste mee, zodat elke eerdere transactie zijn gas kan betalen.
* De scan toont de tokens die het adres ooit heeft aangeraakt en de lijst wordt per regel op de keten gecontroleerd; wat ontbreekt, voeg je handmatig toe met het contractadres.
* Privésleutels worden alleen lokaal in je browser gebruikt om te ondertekenen en niet geüpload; gebruik een wallet die je speciaal voor de migratie aanhoudt en vervang hem daarna.
* Risicovolle tokens worden standaard niet verplaatst; test onbekende tokens eerst met een klein bedrag.

## Veelgestelde vragen (FAQ)

### Q: Hoe worden de assets gevonden?

**A:** Een indexdienst geeft de tokens terug die het adres heeft aangeraakt; de lijst wordt per regel op de keten gecontroleerd. Wat ontbreekt, voeg je handmatig toe met het contractadres.

### Q: Kan ik kiezen welke tokens ik migreer?

**A:** Ja, elke regel heeft een eigen vinkje; risicovolle tokens zijn standaard uitgesloten en vink je pas terug als je ze hebt gecontroleerd.

### Q: Is het één transactie of meerdere?

**A:** Eén per asset, met servicekosten per token; de native munt gaat als laatste mee.

### Q: Wat als de bronwallet geen BNB heeft voor de gas?

**A:** Zet «Gas voorschieten via een aparte wallet» aan; een gefinancierde wallet geeft de bronwallet dan precies genoeg native munt.

## Verbind met GTokenTool

* **Telegram-community**: [Word lid van de officiële groep](https://t.me/gtokentool)
* **Twitter (X)**: [Volg ons voor de laatste updates](https://x.com/gtokentool)
* **Officiële documentatie**: [Bekijk de GitBook-docs](https://docs.gtokentool.com/)
* **Open source**: [Ga naar de GitHub-repository](https://github.com/GTokenTool/GTokenTool-Docs)
* **Videotutorials**: [Abonneer je op het YouTube-kanaal](https://www.youtube.com/@GTokenTool)

> **Risicowaarschuwing en disclaimer**
>
> GTokenTool behoudt zich het recht voor deze aankondiging op elk moment en om welke reden dan ook te wijzigen, aan te passen of in te trekken, zonder voorafgaande kennisgeving.
>
> Bovenstaande informatie is uitsluitend bedoeld als referentie. GTokenTool doet geen aanbeveling en geeft geen garantie met betrekking tot virtuele assets, producten of promoties op dit platform. De prijzen van virtuele assets schommelen sterk; beleggen en handelen in virtuele assets brengt grote risico's met zich mee. **Beleg voorzichtig.**
