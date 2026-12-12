---
description: "Liquiditeit uit een STON.fi-pool halen en je beide assets terugkrijgen naar je LP-aandeel."
---

# Liquiditeit verwijderen op TON

**[Tool openen](https://ton.gtokentool.com/fluidity/remove)** <!-- tool-cta -->

Met de tool voor het verwijderen van liquiditeit haal je liquiditeit uit een STON.fi-pool: kies de LP-positie in je wallet, stel het percentage in en na bevestiging geeft de pool je basis- en quote-token terug naar je LP-aandeel. Je kunt één wallet gebruiken, of meerdere wallets importeren en in bulk uit de pool halen.

De servicekosten zijn **2 TON per walletactie**, netwerkkosten apart.

## Vereisten

1. Een wallet met LP, of een privésleutel/herstelzin om te importeren.
2. Zeker weten uit welke pool je wilt en hoeveel LP je hebt; je LP is te zien in de tokenlijst of op STON.fi.
3. Servicekosten 2 TON per walletactie, netwerkkosten apart.
4. Bij het verwijderen krijg je de assets terug op basis van de poolstatus op het moment van uitvoeren; het werkelijke aantal kan iets afwijken van de preview.

## Stappen

### 1. De pagina openen

Open de pagina: [https://ton.gtokentool.com/fluidity/remove](https://ton.gtokentool.com/fluidity/remove)

Bovenin kies je de werkmodus:

* **Met wallet**: gebruik de verbonden wallet; elke stap onderteken je één keer;
* **Met privésleutel**: importeer privésleutels of herstelzinnen en onderteken lokaal; handig om met meerdere wallets in bulk uit de pool te halen.

<figure><img src="../.gitbook/assets/ton-liq-remove-open-2026-12.png" alt="Liquiditeit verwijderen"><figcaption><p>De pagina om liquiditeit te verwijderen</p></figcaption></figure>

### 2. De LP-positie vinden en kiezen

Klik na het verbinden of importeren op «Vernieuwen»; onder «Mijn liquiditeit» staan de pools van het adres met LP-saldo, LP-aandeel en waarde. Controleer de pool en klik op «Kiezen».

<figure><img src="../.gitbook/assets/ton-liq-remove-list-2026-12.png" alt="LP-positie"><figcaption><p>Rood kader: kies de LP-positie die je wilt verwijderen</p></figcaption></figure>

### 3. Het percentage instellen

Kies **25%, 50%, 75% of 100%**, of vul een eigen aantal LP in. De pagina toont hoeveel basis- en quote-token je terugkrijgt.

<figure><img src="../.gitbook/assets/ton-liq-remove-percent-2026-12.png" alt="Percentage"><figcaption><p>Rood kader: kies 100% of vul een eigen percentage in</p></figcaption></figure>

### 4. Ondertekenen en controleren

Klik op «Uit N wallets verwijderen» en bevestig de transactie in je wallet. Controleer daarna de saldi van beide tokens in je wallet en de transactie in een TON-block explorer.

<figure><img src="../.gitbook/assets/ton-liq-remove-submit-2026-12.png" alt="Knop verwijderen"><figcaption><p>Rood kader: controleer alles en klik op «Uit 1 wallet verwijderen»</p></figcaption></figure>

## Resultaat en belangrijke opmerkingen

* Na bevestiging in je wallet wordt je LP gebrand en geeft de pool je beide assets terug op basis van de huidige reserves en je LP-aandeel: dan is het verwijderen gelukt.
* Servicekosten 2 TON per walletactie, netwerkkosten apart; bij meerdere wallets ondertekent en betaalt elke wallet apart.
* Hoeveel je precies terugkrijgt, hangt af van de poolstatus op het moment van uitvoeren en kan iets afwijken van de preview, inclusief impermanent loss.
* Verwijderen kun je niet terugdraaien; controleer voor het ondertekenen de pool, het aantal LP en het percentage.

## Veelgestelde vragen (FAQ)

### Q: Krijg ik beide tokens terug?

**A:** Ja. Na het branden van je LP geeft de pool je basis- en quote-token terug op basis van de huidige reserves en je LP-aandeel; het werkelijke aantal volgt uit de on-chain uitvoering.

### Q: Kleeft er een extra prijsrisico aan verwijderen?

**A:** Ja. De poolverhouding verandert met elke transactie en bij het verwijderen wordt tegen de verhouding van dat moment afgerekend, inclusief mogelijke impermanent loss; de preview is een schatting.

### Q: Hoe verwijder ik liquiditeit voor meerdere wallets?

**A:** Schakel naar «Met privésleutel», importeer de privésleutels of herstelzinnen van meerdere wallets, kies het percentage en onderteken per wallet; elke wallet betaalt apart servicekosten.

### Q: Wat kost verwijderen?

**A:** 2 TON servicekosten per walletactie, netwerkkosten apart, in het bedrag dat je wallet toont.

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
