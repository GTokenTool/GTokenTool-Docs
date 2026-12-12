---
description: "Een liquiditeitspool voor een TON-token aanmaken op STON.fi en de startprijs instellen."
---

# Liquiditeit aanmaken op TON

**[Tool openen](https://ton.gtokentool.com/fluidity/create)** <!-- tool-cta -->

Met de tool voor het aanmaken van liquiditeit maak je op STON.fi een handelspaar van TON met een Jetton: kies het token, vul de hoeveelheden aan beide kanten in, de verhouding van de eerste storting bepaalt de startprijs, en na bevestiging in je wallet staat de pool er en heb je LP. Geschikt voor de eerste opening van een token.

De servicekosten zijn **2 TON per walletactie**, netwerkkosten apart; je kunt een wallet verbinden, of een privésleutel of herstelzin importeren en lokaal ondertekenen.

## Vereisten

1. Een Tonkeeper-wallet ([Tonkeeper installeren](https://docs.gtokentool.com/ton-jiao-cheng/tonkeeper-qian-bao-an-zhuang-jiao-cheng)), of een privésleutel/herstelzin om te importeren.
2. Genoeg TON en het te paren Jetton in de wallet, met aan beide kanten de waarde die je voor je openingsprijs wilt.
3. Het hoofdcontractadres van de Jetton.
4. Servicekosten 2 TON per walletactie, netwerkkosten apart; bij meerdere geïmporteerde wallets betaal je per wallet.

## Stappen

### 1. De pagina openen

Open de pagina: [https://ton.gtokentool.com/fluidity/create](https://ton.gtokentool.com/fluidity/create)

<figure><img src="../.gitbook/assets/ton-liq-create-open-2026-12.png" alt="Liquiditeit aanmaken"><figcaption><p>De pagina om liquiditeit aan te maken</p></figcaption></figure>

### 2. De wallet klaarzetten

* **Wallet verbonden**: gebruik de wallet die rechtsboven is verbonden; je hoeft geen privésleutel in te vullen;
* **Privésleutel/herstelzin**: importeer ze in het walletvak; de sleutel wordt alleen voor lokaal ondertekenen gebruikt en niet geüpload.

Na het importeren toont de pagina het walletadres en het TON-saldo.

<figure><img src="../.gitbook/assets/ton-liq-create-wallet-2026-12.png" alt="Wallet klaarzetten"><figcaption><p>Verbind een wallet of importeer hieronder een privésleutel/herstelzin</p></figcaption></figure>

### 3. De DEX kiezen

Controleer bij «DEX-keuze» dat **STON.fi** geselecteerd is. Op dit moment is alleen STON.fi beschikbaar; andere DEX'en worden nog toegevoegd.

<figure><img src="../.gitbook/assets/ton-liq-create-dex-2026-12.png" alt="DEX kiezen"><figcaption><p>Rood kader: kies STON.fi</p></figcaption></figure>

### 4. Token A en Token B instellen

* **Token A**: standaard de native munt TON; vul in hoeveel TON je in de pool stopt;
* **Token B**: zoek of plak het hoofdcontractadres van de Jetton en vul in hoeveel tokens je in de pool stopt;
* De pagina berekent op basis van beide hoeveelheden de **verwachte startprijs** en het **verwachte aantal LP**.

De verhouding van de eerste storting is de startprijs van de pool. Stop je er 100 TON en 10,000 tokens in, dan is de startprijs 1 TON = 100 tokens.

<figure><img src="../.gitbook/assets/ton-liq-create-tokens-2026-12.png" alt="Token A/B instellen"><figcaption><p>Rood kader: kies Token B en vul daarna beide hoeveelheden in</p></figcaption></figure>

### 5. Slippage en kosten controleren

* **Slippage (%)**: standaard 1%; het verwachte aantal LP wordt met dit percentage verlaagd en geldt als het minimum dat je ontvangt;
* **Servicekosten**: 2 TON per walletactie, plus netwerkkosten;
* Controleer of er genoeg TON en Jetton in de wallet staat.

<figure><img src="../.gitbook/assets/ton-liq-create-slippage-2026-12.png" alt="Slippage en kosten"><figcaption><p>Rood kader: slippage; daaronder de uitleg over de servicekosten</p></figcaption></figure>

### 6. Liquiditeit aanmaken

Klik op «Liquiditeit aanmaken» en bevestig de transactie in je wallet. Zodra de transactie on-chain is, verschijnt de pool op STON.fi en staat de LP in je wallet.

<figure><img src="../.gitbook/assets/ton-liq-create-submit-2026-12.png" alt="Knop liquiditeit aanmaken"><figcaption><p>Rood kader: liquiditeit aanmaken; de knop wordt actief zodra je wallet verbonden is en alles is ingevuld</p></figcaption></figure>

## Resultaat en belangrijke opmerkingen

* Na bevestiging in je wallet toont de pagina de poolgegevens en het aantal LP: dan is het aanmaken gelukt. Je kunt het controleren op STON.fi of in een TON-block explorer.
* De startprijs volgt uit de verhouding van de eerste storting; na het aanmaken kun je de verhouding wijzigen door liquiditeit toe te voegen of te verwijderen en door te handelen, maar de prijs niet rechtstreeks aanpassen.
* Servicekosten 2 TON per walletactie, netwerkkosten apart; bij meerdere geïmporteerde wallets betaal je per wallet.
* Controleer voor het aanmaken het tokencontractadres en de hoeveelheden; de assets in de pool zijn daarna op basis van je aandeel vastgezet en haal je er alleen uit via liquiditeit verwijderen.

## Veelgestelde vragen (FAQ)

### Q: Hoe wordt de startprijs bepaald?

**A:** Door de verhouding van de hoeveelheden aan beide kanten bij de eerste storting. Stop je er 100 TON en 10,000 tokens in, dan is de startprijs 1 TON = 100 tokens.

### Q: Wat kost het aanmaken van een pool?

**A:** 2 TON servicekosten per walletactie, netwerkkosten apart, in het bedrag dat je wallet toont.

### Q: Wat is het verschil met rechtstreeks op STON.fi een pool aanmaken?

**A:** Hier staan het kiezen van het token, het invullen van de hoeveelheden en het berekenen van de startprijs en LP op één pagina, en kun je wallets importeren om in bulk te werken; het platform rekent 2 TON per walletactie. Rechtstreeks op STON.fi betaal je die servicekosten niet, maar zijn er meer stappen.

### Q: Kan ik de startprijs later nog aanpassen?

**A:** Niet rechtstreeks. De prijs volgt uit de huidige verhouding van beide assets in de pool; die verhouding verander je alleen door liquiditeit toe te voegen of te verwijderen en door te handelen.

### Q: Worden andere DEX'en ondersteund?

**A:** Op dit moment alleen STON.fi; andere DEX'en worden nog toegevoegd.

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
