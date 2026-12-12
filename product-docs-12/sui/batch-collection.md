---
description: "Bulkinzameling op Sui: de assets van meerdere wallets naar één adres halen."
---

# Bulkinzameling op Sui

**[Tool openen](https://sui.gtokentool.com/nl/batchTool/batchTransfer/manyToOne)** <!-- tool-cta -->

De modus «vele naar één» van de GTokenTool-distributietool haalt de assets uit **meerdere wallets** naar **één doeladres**. Importeer de privésleutels van de bronwallets, vul het ontvangstadres in en de inzameling loopt in bulk. Handig om SUI of tokens terug te halen die over verschillende wallets verspreid staan.

De servicekosten van het platform bedragen **0.1 SUI per bronwallet**; netwerkgas komt daar bovenop. Elke bronwallet heeft minimaal 0.102 SUI nodig (0.1 servicekosten + 0.002 gereserveerd voor gas); wallets met een lager saldo worden overgeslagen.

## Videotutorial

{% embed url="https://www.youtube.com/watch?v=DC1uqo8N6UU" %}

## Vereisten

1. Installeer de Sui Wallet (tegenwoordig Slush): [Sui Wallet installeren en gebruiken](sui-wallet-qian-bao-an-zhuang-shi-yong-jiao-cheng.md).
2. De privésleutels van de wallets die je wilt leeghalen (één per regel).
3. Het ontvangstadres voor de inzameling (alle assets van de bronwallets gaan hierheen).
4. In elke bronwallet wat SUI voor gas en servicekosten.

## Stappen

### 1. Open de pagina «vele naar één»

Bulkinzameling: [https://sui.gtokentool.com/zh-CN/batchTool/batchTransfer/manyToOne](https://sui.gtokentool.com/zh-CN/batchTool/batchTransfer/manyToOne)

Controleer rechtsboven of het netwerk op «Mainnet» staat. Je kunt ook via «Deze module» rechts vanuit een andere modus hiernaartoe schakelen.

<figure><img src="../.gitbook/assets/en-sui3-sui-header.png" alt="Wallet verbinden rechtsboven"><figcaption><p>Controleer rechtsboven Mainnet en klik op «Wallet verbinden»</p></figcaption></figure>

### 2. Kies het token en vul het ontvangstadres in

* **Token**: kies SUI of het specifieke token dat je wilt inzamelen;
* **Ontvangstadres voor de inzameling**: hier komen alle ingezamelde tokens terecht;
* **Aantal per wallet**: laat je dit leeg, dan wordt alles ingezameld; bij native SUI gaat eerst de gas eraf.

<figure><img src="../.gitbook/assets/en-sui3-sweep-settings.png" alt="Instellingen voor de inzameling"><figcaption><p>Instellingen: token, ontvangstadres en aantal per wallet</p></figcaption></figure>

### 3. Controleer de servicekosten

De servicekosten worden per bronwallet gerekend (0.1 SUI per wallet) en samen met de inzamelingstransactie van die wallet betaald. De pagina toont het verwachte totaal; wallets met te weinig saldo, overgeslagen wallets en mislukte wallets worden niet belast.

<figure><img src="../.gitbook/assets/en-sui3-sweep-fee.png" alt="Servicekosten"><figcaption><p>Servicekosten: 0.1 SUI per bronwallet</p></figcaption></figure>

### 4. Importeer de bronwallets

Plak in «Bronwallets importeren» per regel één privésleutel, of upload een bestand. `suiprivkey…`, Base64 en Hex worden ondersteund. Privésleutels worden alleen lokaal in het geheugen gebruikt om te ondertekenen; ze worden niet geüpload en niet in de browseropslag bewaard.

<figure><img src="../.gitbook/assets/en-sui3-sweep-import.png" alt="Bronwallets importeren"><figcaption><p>Bronwallets importeren: privésleutels worden alleen lokaal gebruikt</p></figcaption></figure>

### 5. Start de inzameling

Klik op «Inzameling starten»; de transacties worden batch voor batch lokaal ondertekend en verstuurd. De pagina toont hoeveel wallets er zijn herkend en wat het resultaat is.

## Resultaat en belangrijke opmerkingen

* Na een geslaagde inzameling stijgt het saldo van het ontvangstadres en vind je de transacties terug in Suiscan.
* De servicekosten bedragen **0.1 SUI per bronwallet**; elke bronwallet heeft minimaal 0.102 SUI nodig, anders wordt hij overgeslagen.
* Bij native SUI wordt de werkelijke gas gesimuleerd en exact afgetrokken; het doel is het saldo van de bronwallet op 0 te zetten.
* Alleen wallets waarvoor daadwerkelijk een inzamelingstransactie is gestart, worden belast; wallets met te weinig saldo, overgeslagen wallets en mislukte wallets niet.
* Privésleutels blijven lokaal. Gebruik toch het liefst tijdelijke wallets en test eerst met een klein bedrag voordat je in bulk werkt.

## Veelgestelde vragen (FAQ)

### Q: Staat het saldo van de bronwallet na de inzameling op 0?

**A:** Bij het inzamelen van native SUI wordt de gas gesimuleerd en exact afgetrokken; het doel is het saldo van de bronwallet op 0 te zetten.

### Q: Waarom worden sommige wallets overgeslagen?

**A:** Bronwallets met minder dan 0.102 SUI (servicekosten + gasreserve) worden overgeslagen. Vul het saldo aan en probeer het opnieuw.

### Q: Worden mijn privésleutels geüpload?

**A:** Nee. Ze worden alleen in het geheugen van deze pagina gebruikt om lokaal te ondertekenen; ze worden niet geüpload en niet in de browseropslag bewaard.

## Verbind met GTokenTool

* **Telegram-community**: [Word lid van de officiële groep](https://t.me/gtokentool)
* **Twitter (X)**: [Volg het laatste nieuws](https://x.com/gtokentool)
* **Officiële documentatie**: [Lees de GitBook-docs](https://docs.gtokentool.com/)
* **Open source**: [Bekijk de GitHub-repository](https://github.com/Gtokentool/docs/blob/master/SUMMARY.md)
* **Videohandleidingen**: [Abonneer je op het YouTube-kanaal](https://www.youtube.com/@GTokenTool)

> **Risicowaarschuwing en disclaimer**
>
> GTokenTool behoudt zich het recht voor deze kennisgeving op elk moment, naar eigen goeddunken en om welke reden dan ook te wijzigen, te veranderen of in te trekken, zonder voorafgaande kennisgeving.
>
> Bovenstaande informatie dient uitsluitend ter referentie. GTokenTool doet geen aanbevelingen en geeft geen garanties met betrekking tot virtuele assets, producten of promoties op dit platform. De prijzen van virtuele assets zijn zeer volatiel; beleggen en handelen in virtuele assets brengt grote risico's met zich mee. **Investeer voorzichtig.**
