---
description: "TON of Jetton van meerdere TON-wallets naar één adres brengen."
---

# Bulkinzameling op TON

**[Tool openen](https://ton.gtokentool.com/collection)** <!-- tool-cta -->

Met de tool voor bulkinzameling breng je TON of Jetton van meerdere wallets naar één ontvangstadres: je plakt de herstelzinnen of privésleutels van de bronwallets, stelt het doel en het bedrag in, en de tool ondertekent lokaal per wallet en verstuurt. Handig om saldo's van kleine wallets terug te halen naar je hoofdwallet.

Per pagina verwerk je maximaal **200** wallets; voor elke wallet die met succes wordt leeggemaakt, betaal je **0.02 TON** servicekosten en reken je op ongeveer **0.001 TON per wallet** aan netwerkkosten. Privésleutels worden alleen in het geheugen van de huidige pagina gebruikt voor lokale ondertekening en worden niet geüpload.

## Vereisten

1. Een TON-adres dat de assets ontvangt.
2. De herstelzin of privésleutel van de bronwallets, één per regel; gebruik bij voorkeur alleen tijdelijke wallets die je speciaal voor het inzamelen hebt gemaakt en plak nooit de privésleutel van je hoofdwallet.
3. Laat in elke bronwallet wat TON staan voor de netwerkkosten; bij het inzamelen van TON houdt de tool automatisch wat gas achter.
4. Voor het inzamelen van Jetton heb je het hoofdcontractadres van het token nodig; bij TON laat je dat leeg.

## Stappen

### 1. De pagina openen

Open de pagina: [https://ton.gtokentool.com/collection](https://ton.gtokentool.com/collection)

Je hoeft geen hoofdwallet te verbinden: de assets komen uit de wallets die je hieronder plakt en het doeladres vul je apart in.

<figure><img src="../.gitbook/assets/ton-batch-collect-open-2026-12.png" alt="Instellingen voor inzameling"><figcaption><p>De instellingen voor inzameling</p></figcaption></figure>

### 2. Het doel instellen

* **Tokencontractadres**: laat je dit leeg, dan wordt TON ingezameld; vul je het hoofdcontractadres van een Jetton in, dan wordt dat token ingezameld.
* **Inzamelen naar**: het adres dat de assets ontvangt; alle geselecteerde bronwallets sturen hiernaartoe.
* **Bedrag per wallet**: leeg betekent het **volledige saldo** van dat asset; je kunt ook een vast bedrag invullen.
* **Asset**: de pagina toont of je TON of een Jetton inzamelt, plus de verwachte servicekosten.

Bij het inzamelen van TON worden de servicekosten en het gas van de bronwallet afgetrokken; bij een volledige inzameling neemt de laatste transactie het restsaldo mee, waardoor de bronwallet op 0 eindigt.

<figure><img src="../.gitbook/assets/ton-batch-collect-target-2026-12.png" alt="Doel instellen"><figcaption><p>Rood kader: het inzameladres invullen</p></figcaption></figure>

### 3. Bronwallets importeren

Plak in «Bronwallets importeren» de herstelzinnen of privésleutels, één per regel. De sleutels blijven alleen in het geheugen van deze pagina, voor lokale ondertekening; ze worden niet geüpload, niet opgeslagen en niet naar een server gestuurd.

Na het importeren toont de pagina «N wallets herkend» en «N wallets uitvoerbaar», met per wallet het adres, de walletversie en het saldo. De schermafbeeldingen tonen alleen het resultaat en de walletlijst, nooit de herstelzin.

Nieuw gegenereerde wallets kunnen als «niet geactiveerd» staan: bij de eerste inzameling wordt de wallet automatisch gedeployed en geactiveerd, dus er moet genoeg TON in staan voor de eerste deploy en het gas; de pagina toont het minimale saldo.

<figure><img src="../.gitbook/assets/ton-batch-collect-wallets-2026-12.png" alt="Bronwallets importeren"><figcaption><p>Rood kader: herkende en uitvoerbare wallets; daaronder de walletlijst</p></figcaption></figure>

### 4. Kosten controleren en starten

* **Servicekosten**: 0.02 TON per succesvol leeggemaakte wallet;
* **Netwerkkosten**: ongeveer 0.001 TON per wallet;
* Alleen wallets die met succes worden leeggemaakt, kosten servicekosten; bij foutieve adressen wordt niets afgeschreven.

Controleer het doeladres, het aantal uitvoerbare wallets en het totaal aan servicekosten en klik dan op «Inzamelen starten». De tool ondertekent en verstuurt per wallet; daarna toont de pagina het resultaat per wallet.

<figure><img src="../.gitbook/assets/ton-batch-collect-ready-2026-12.png" alt="Inzameling starten"><figcaption><p>Rood kader: controleer de kosten hierboven en klik op «Inzamelen starten»</p></figcaption></figure>

## Resultaat en belangrijke opmerkingen

* Zegt de pagina dat het gelukt is en is het saldo op het doeladres gestegen, dan is die wallet leeggemaakt.
* Per pagina verwerk je maximaal 200 wallets; meer? Werk dan in batches.
* Elke succesvol leeggemaakte wallet kost 0.02 TON servicekosten; netwerkkosten komen erbij. Bij een mislukte wallet betaal je geen servicekosten.
* Na een volledige inzameling van TON staat de bronwallet op 0; wil je wat gas overhouden, vul dan een vast bedrag in bij «Bedrag per wallet».
* Privésleutels worden alleen lokaal gebruikt, maar werk toch bij voorkeur met tijdelijke, speciale wallets en test eerst met een paar wallets.

## Veelgestelde vragen (FAQ)

### Q: Worden mijn privésleutels geüpload?

**A:** Nee. De sleutels blijven alleen in het geheugen van deze pagina, voor lokale ondertekening; ze worden niet geüpload, niet opgeslagen en niet naar een server gestuurd.

### Q: Waarom mislukt de inzameling bij sommige wallets?

**A:** Meestal is het saldo te laag voor de servicekosten en het gas, kloppen het adres of de sleutel niet, of is het netwerk druk. Los de foutieve adressen op en probeer het opnieuw.

### Q: Waarvoor betaal ik 0.02 TON?

**A:** Dat zijn de servicekosten per succesvol leeggemaakte wallet; netwerkkosten komen erbij. Bij een mislukte wallet worden geen servicekosten gerekend.

### Q: Kan ik wat saldo op de bronwallet laten staan?

**A:** Ja. Vul bij «Bedrag per wallet» een vast bedrag in; de tool verstuurt alleen dat bedrag en de rest blijft op de bronwallet staan.

### Q: Neemt het inzamelen van Jetton ook TON mee?

**A:** Nee, TON wordt niet meegenomen, maar elke bronwallet heeft wel TON nodig voor de netwerkkosten.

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
