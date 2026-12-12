---
description: "LP-tokens naar het burnadres sturen en die liquiditeit permanent uit roulatie halen."
---

# Liquiditeit burnen op TON

**[Tool openen](https://ton.gtokentool.com/fluidity/burn)** <!-- tool-cta -->

Met de tool voor het burnen van liquiditeit stuur je STON.fi LP-tokens uit je wallet naar het burnadres, waar ze permanent uit roulatie verdwijnen. Na het burnen kan niemand die LP nog inwisselen en blijft de bijbehorende liquiditeit voorgoed in de pool vastgezet; dit is een **onomkeerbare** actie.

De servicekosten zijn **2 TON per walletactie**, netwerkkosten apart; je kunt een wallet verbinden, of een privésleutel of herstelzin importeren en lokaal ondertekenen.

## Vereisten

1. Een wallet met LP, of een privésleutel/herstelzin om te importeren.
2. Zeker weten dat je deze LP niet meer wilt inwisselen; na het burnen is herstel onmogelijk.
3. Servicekosten 2 TON per walletactie, netwerkkosten apart.
4. Test bij voorkeur eerst met een kleine hoeveelheid LP of de actie en de meldingen op de pagina kloppen.

## Stappen

### 1. De pagina openen

Open de pagina: [https://ton.gtokentool.com/fluidity/burn](https://ton.gtokentool.com/fluidity/burn)

Bovenin kies je de werkmodus:

* **Met wallet**: gebruik de verbonden wallet; elke stap onderteken je één keer;
* **Met privésleutel**: importeer privésleutels of herstelzinnen en onderteken lokaal.

<figure><img src="../.gitbook/assets/ton-liq-burn-open-2026-12.png" alt="Liquiditeit burnen"><figcaption><p>De pagina om liquiditeit te burnen</p></figcaption></figure>

### 2. De LP-positie vinden en kiezen

Klik na het verbinden of importeren op «Vernieuwen»; onder «Mijn liquiditeit» staan de pools van het adres met LP-saldo en aandeel. Controleer de pool en klik op «Kiezen».

<figure><img src="../.gitbook/assets/ton-liq-burn-list-2026-12.png" alt="LP-positie"><figcaption><p>Rood kader: kies de LP-positie die je wilt burnen</p></figcaption></figure>

### 3. Het aantal invoeren en de onomkeerbaarheid bevestigen

Kies 25%, 50%, 75% of 100%, of vul een eigen aantal LP in. De pagina toont de LP die je burnt, de waarde die permanent vast komt te staan, en de melding dat de LP naar het burnadres gaat en niemand ze kan terugkrijgen.

<figure><img src="../.gitbook/assets/ton-liq-burn-percent-2026-12.png" alt="Aantal burnen"><figcaption><p>Rood kader: kies 100% of vul een aantal in; daaronder de waarschuwing dat het onomkeerbaar is</p></figcaption></figure>

### 4. Het burnen ondertekenen

Controleer de pool, het aantal LP en de waarschuwing over impermanent loss en klik op «LP uit N wallets burnen»; bevestig daarna in je wallet. Controleer het resultaat in een TON-block explorer: je LP-saldo is afgenomen.

<figure><img src="../.gitbook/assets/ton-liq-burn-submit-2026-12.png" alt="Knop burnen"><figcaption><p>Rood kader: controleer alles en klik op «LP uit 1 wallet burnen»</p></figcaption></figure>

## Resultaat en belangrijke opmerkingen

* Na een geslaagde transactie staan de LP-tokens op het burnadres en blijft die liquiditeit voorgoed in de pool; inwisselen kan niet meer.
* Servicekosten 2 TON per walletactie, netwerkkosten apart; bij meerdere wallets ondertekent en betaalt elke wallet apart.
* Burnen verbrandt de tokens in de pool niet, alleen het bijbehorende LP-bewijs; de assets in de pool blijven bestaan, maar de controle over dat aandeel is definitief opgegeven.
* Burnen is onomkeerbaar; controleer voor het ondertekenen de pool, het aantal LP en het effect op je project.

## Veelgestelde vragen (FAQ)

### Q: Verbrandt burnen van LP ook de tokens in de pool?

**A:** Nee. De tokens blijven in de pool, maar het LP-bewijs van dat aandeel wordt permanent vernietigd, waardoor die liquiditeit niet meer kan worden ingewisseld.

### Q: Kan ik het na het burnen nog herstellen?

**A:** Nee. De LP gaat naar het burnadres en niemand kan ze terughalen; de actie is onomkeerbaar.

### Q: Wat is het verschil tussen burnen en verwijderen?

**A:** Bij verwijderen wordt je LP gebrand en krijg je beide assets terug; bij burnen wordt alleen de LP gebrand en blijft de bijbehorende liquiditeit permanent in de pool.

### Q: Wat kost burnen?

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
