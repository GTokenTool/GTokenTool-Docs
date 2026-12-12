---
description: "Relay-transfer op Sui: SUI via meerdere nieuwe wallets doorsluizen om het on-chain spoor te verbergen."
---

# Relay-transfer op Sui

**[Tool openen](https://sui.gtokentool.com/nl/batchTool/batchTransfer/relay)** <!-- tool-cta -->

De modus «relay-transfer» van de GTokenTool-distributietool stuurt SUI via **meerdere nieuwe wallets in lagen** van de bronwallet naar het uiteindelijke ontvangstadres, zodat dat adres niet direct aan de bron te koppelen is. Relays ondersteunen alleen SUI; het aantal hops is instelbaar van 1 tot 500.

De servicekosten worden berekend op basis van het aantal relay-adressen en hops (voorbeeld op de pagina: ongeveer 10 SUI per 100 relay-adressen). Elke hop heeft ook netwerkgas nodig, dus het bedrag dat aankomt is lager dan wat je invoert. De schatting op de pagina is leidend.

## Videotutorial

{% embed url="https://www.youtube.com/watch?v=DC1uqo8N6UU" %}

## Vereisten

1. Installeer de Sui Wallet (tegenwoordig Slush): [Sui Wallet installeren en gebruiken](sui-wallet-qian-bao-an-zhuang-shi-yong-jiao-cheng.md).
2. Een bronwallet (verbonden) of de privésleutel van de bronwallet.
3. Voldoende SUI: bedrag + servicekosten + gas per hop.
4. Het uiteindelijke ontvangstadres.

## Stappen

### 1. Open de pagina voor relay-transfers

Relay-transfer: [https://sui.gtokentool.com/zh-CN/batchTool/batchTransfer/relay](https://sui.gtokentool.com/zh-CN/batchTool/batchTransfer/relay)

Controleer rechtsboven of het netwerk op «Mainnet» staat. Je kunt ook via «Deze module» rechts hiernaartoe schakelen. De pagina werkt in drie stappen: «Genereren → Controleren → Doorsturen».

<figure><img src="../.gitbook/assets/en-sui3-sui-header.png" alt="Wallet verbinden rechtsboven"><figcaption><p>Controleer rechtsboven Mainnet en klik op «Wallet verbinden»</p></figcaption></figure>

### 2. Kies de bron en het token

* **Bron**: kies «Wallet» (verbonden wallet) of «Privésleutel»;
* **Token**: relays ondersteunen alleen SUI.

### 3. Vul het bedrag en het aantal hops in

* **Bedrag**: het aantal dat naar de eerste relaywallet gaat;
* **Aantal hops**: kies 10 / 50 / 100 / 200 / 500 of een eigen waarde (1–500). Meer hops betekent meer tijd en meer gas.

### 4. Vul het uiteindelijke ontvangstadres in en bekijk de schatting

Voer het uiteindelijke ontvangstadres in (het adres dat de resterende SUI ontvangt). De pagina toont een schatting:

<figure><img src="../.gitbook/assets/en-sui3-relay-settings.png" alt="Relay-instellingen en schatting"><figcaption><p>Relay-instellingen: bron, bedrag, hops, ontvangstadres en schatting</p></figcaption></figure>

* **Servicekosten**: op basis van relay-adressen en hops;
* **Gasaftrek**: volgens de werkelijke on-chain gas;
* **Maximaal aankomend bedrag**: het bedrag dat aankomt nadat bij elke relay de werkelijke gas is afgetrokken.

### 5. Genereer de relay-adressen en stuur laag voor laag door

Klik op «Relay-adressen genereren»; de browser maakt lokaal de relay-wallets aan. Exporteer en bewaar de privésleutels van de relay-wallets voordat je begint, en onderteken daarna stap voor stap zoals de pagina aangeeft.

## Resultaat en belangrijke opmerkingen

* Bij elke hop wordt de werkelijke gas afgetrokken, dus het uiteindelijke bedrag is lager dan wat je invoert; meer hops betekent meer gas.
* De relay-wallets worden lokaal aangemaakt. Exporteer en bewaar de privésleutels voordat je begint, anders kun je ze niet meer terughalen.
* De servicekosten worden berekend op basis van relay-adressen en hops (voorbeeld op de pagina: ongeveer 10 SUI per 100 relay-adressen); de schatting op de pagina is leidend.
* Alleen SUI wordt ondersteund; heeft de bronwallet te weinig saldo, dan kan de transfer halverwege mislukken.

## Veelgestelde vragen (FAQ)

### Q: Hoe worden relay-transfers gefactureerd?

**A:** Op basis van relay-adressen en hops (ongeveer 10 SUI per 100 relay-adressen), plus gereserveerde netwerkgas per hop. Het uiteindelijke bedrag is daardoor lager dan wat je invoert.

### Q: Moet ik de privésleutels van de relay-wallets bewaren?

**A:** Ja. De relay-wallets worden lokaal in de browser aangemaakt; exporteer en bewaar de sleutels voordat je begint.

### Q: Kan ik het aantal hops aanpassen?

**A:** Ja, van 1 tot 500 hops. Meer hops kost meer tijd en meer gas.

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
