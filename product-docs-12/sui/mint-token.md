---
description: "Extra tokens minten op Sui: vanaf de beheerpagina nieuwe tokens aanmaken voor een bestaand token."
---

# Extra tokens minten op Sui

**[Tool openen](https://sui.gtokentool.com/nl/Token/management)** <!-- tool-cta -->

De beheerpagina van GTokenTool voor Sui heeft een ingebouwde mintfunctie: open «Tokenbeheer», zoek of kies het token en schakel over naar het tabblad «Tokens minten». Je hoeft dus niet naar een andere pagina. Je kunt in één keer extra tokens minten voor meerdere adressen, handig voor het uitdelen van beloningen en het aanvullen van liquiditeit.

De servicekosten van het platform bedragen **1 SUI per transactie** (zoals op de pagina weergegeven); netwerkgas komt daar bovenop.

## Videotutorial

{% embed url="https://www.youtube.com/watch?v=DC1uqo8N6UU" %}

## Vereisten

1. Installeer de Sui Wallet (tegenwoordig Slush): [Sui Wallet installeren en gebruiken](sui-wallet-qian-bao-an-zhuang-shi-yong-jiao-cheng.md).
2. Zet minimaal **2 SUI** in je wallet: 1 SUI servicekosten en ruimte voor netwerkgas.
3. De verbonden wallet moet het mintrecht (TreasuryCap) van dit token hebben.

## Stappen

### 1. Open Tokenbeheer en verbind je wallet

Tokenbeheer: [https://sui.gtokentool.com/zh-CN/Token/management](https://sui.gtokentool.com/zh-CN/Token/management)

Controleer rechtsboven of het netwerk op «Mainnet» staat en klik op «Wallet verbinden». Gebruik bij voorkeur de Sui Wallet (Slush).

<figure><img src="../.gitbook/assets/en-sui2-connect-mainnet.png" alt="Wallet verbinden rechtsboven"><figcaption><p>Controleer rechtsboven Mainnet en klik op «Wallet verbinden»</p></figcaption></figure>

### 2. Zoek of kies het token

Voer in «Token zoeken» het tokenadres in en klik op «Zoeken»; je kunt ook direct in «Mijn tokens» op het gewenste token klikken.

<figure><img src="../.gitbook/assets/sui-manage-mint-pick.png" alt="Token zoeken of kiezen"><figcaption><p>Zoek een token of kies er een uit «Mijn tokens»</p></figcaption></figure>

### 3. Schakel over naar «Tokens minten» en vul adressen en aantallen in

Klik na het kiezen van het token boven aan de pagina op het tabblad «Tokens minten». Vul in het invoerveld per regel «adres,aantal» in, of klik op «Bestand uploaden» om een bestand te importeren; met «Aantal automatisch invullen» vul je ontbrekende aantallen in één keer aan.

<figure><img src="../.gitbook/assets/en-sui2-manage-mint.png" alt="Tokenbeheer in actie"><figcaption><p>Tokenbeheer: het werkgebied van het actieve tabblad</p></figcaption></figure>

### 4. Klik op «Minten» en bevestig in je wallet

Controleer de adressen en aantallen (let op de decimalen van het token), klik op de mintknop en bevestig de transactie in het walletvenster.

### 5. Bekijk het resultaat

Na een geslaagde transactie toont de pagina de transactiehash. Klik erop om de transactie en het resultaat van de mint in Suiscan te bekijken.

## Resultaat en belangrijke opmerkingen

* Zie je een transactiehash op de pagina en vind je die transactie terug in Suiscan, dan is de mint geslaagd.
* Alleen een wallet met het mintrecht (TreasuryCap) kan minten. Is het recht opgegeven of overgedragen, dan lukt het niet.
* Het geminte aantal wordt omgerekend volgens de decimalen van het token; controleer de decimalen voordat je iets invult, zodat je niet te veel of te weinig mint.
* De servicekosten staan op de pagina (momenteel 1 SUI per transactie); netwerkgas komt daar bovenop.

## Veelgestelde vragen (FAQ)

### Q: Waar vind ik de mintfunctie?

**A:** Open «Tokenbeheer», zoek of kies het token en klik boven aan de pagina op het tabblad «Tokens minten». Een aparte pagina is niet nodig.

### Q: Kan ik in één keer voor meerdere adressen minten?

**A:** Ja. Vul per regel «adres,aantal» in, één adres per regel, en rond het af met één handtekening.

### Q: Waarom is de mintknop niet beschikbaar?

**A:** Meestal is er geen token gekozen, is de wallet niet verbonden, of heeft de huidige wallet geen mintrecht voor dit token.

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
