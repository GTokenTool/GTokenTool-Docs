---
description: "Adressen blokkeren en deblokkeren op Sui: accounts bevriezen of deblokkeren vanaf de beheerpagina."
---

# Adressen blokkeren en deblokkeren op Sui

**[Tool openen](https://sui.gtokentool.com/nl/Token/management)** <!-- tool-cta -->

De beheerpagina van GTokenTool voor Sui heeft ingebouwde functies om accounts te bevriezen en te deblokkeren: open «Tokenbeheer», zoek of kies het token en schakel over naar het tabblad «Account bevriezen / Account deblokkeren» om een adres op de blacklist te zetten of eraf te halen. Ook globaal blokkeren en een globale blokkade opheffen kan hier. Je hoeft dus niet naar een andere pagina.

Voorwaarde is dat de blacklist bij de uitgifte van het token is ingeschakeld en dat de beheerwallet het bijbehorende bevriezingsrecht heeft. De servicekosten van het platform bedragen **1 SUI per transactie**; netwerkgas komt daar bovenop.

## Videotutorial

{% embed url="https://www.youtube.com/watch?v=DC1uqo8N6UU" %}

## Vereisten

1. Installeer de Sui Wallet (tegenwoordig Slush): [Sui Wallet installeren en gebruiken](sui-wallet-qian-bao-an-zhuang-shi-yong-jiao-cheng.md).
2. Zet minimaal **2 SUI** in je wallet: 1 SUI servicekosten en ruimte voor netwerkgas.
3. Bij de uitgifte van het token moet «Blacklist» zijn ingeschakeld en de huidige wallet moet het bevriezingsrecht hebben.

## Stappen

### 1. Open Tokenbeheer en verbind je wallet

Tokenbeheer: [https://sui.gtokentool.com/zh-CN/Token/management](https://sui.gtokentool.com/zh-CN/Token/management)

Controleer rechtsboven of het netwerk op «Mainnet» staat en klik op «Wallet verbinden». Gebruik bij voorkeur de Sui Wallet (Slush).

<figure><img src="../.gitbook/assets/en-sui2-connect-mainnet.png" alt="Wallet verbinden rechtsboven"><figcaption><p>Controleer rechtsboven Mainnet en klik op «Wallet verbinden»</p></figcaption></figure>

### 2. Zoek of kies het token

Voer in «Token zoeken» het tokenadres in en klik op «Zoeken», of klik direct in «Mijn tokens» op het token waarmee je wilt werken.

<figure><img src="../.gitbook/assets/sui-manage-freeze-pick.png" alt="Token zoeken of kiezen"><figcaption><p>Zoek een token of kies er een uit «Mijn tokens»</p></figcaption></figure>

### 3. Account bevriezen (adres blokkeren)

Klik op het tabblad «Account bevriezen» en vul bij «Adres» het adres in dat je wilt blokkeren:

* **Blokkeren**: zet dit adres op de blacklist
* **Globaal blokkeren**: blokkeer in één keer alle transacties met dit token, handig in een noodsituatie
* **Globale blokkade opheffen**: herstel alle transacties

<figure><img src="../.gitbook/assets/en-sui2-manage-freeze.png" alt="Tokenbeheer in actie"><figcaption><p>Tokenbeheer: het werkgebied van het actieve tabblad</p></figcaption></figure>

Controleer het adres, klik op de juiste knop en bevestig de transactie in het walletvenster (kosten 1 SUI).

### 4. Account deblokkeren (blokkade opheffen)

Klik op het tabblad «Account deblokkeren», vul het adres in dat je wilt deblokkeren, klik op «Deblokkeren» en bevestig in je wallet.

<figure><img src="../.gitbook/assets/en-sui2-manage-unfreeze.png" alt="Tokenbeheer in actie"><figcaption><p>Tokenbeheer: het werkgebied van het actieve tabblad</p></figcaption></figure>

### 5. Bekijk het resultaat

Na een geslaagde actie toont de pagina de transactiehash. Klik erop om het resultaat in Suiscan te bekijken.

## Resultaat en belangrijke opmerkingen

* Bij succes verschijnt een transactiehash en vind je de transactie terug in Suiscan.
* Een geblokkeerd adres kan dit token niet meer ontvangen of versturen; na het deblokkeren werkt alles weer normaal.
* Alleen tokens waarbij de blacklist bij uitgifte is ingeschakeld en waarbij de beheerwallet het bevriezingsrecht heeft, kunnen dit uitvoeren.
* De servicekosten bedragen **1 SUI per transactie** (zoals op de pagina weergegeven); netwerkgas komt daar bovenop. Globaal blokkeren en gewoon blokkeren worden apart gefactureerd.

## Veelgestelde vragen (FAQ)

### Q: Waar vind ik de blokkeerfunctie?

**A:** Open «Tokenbeheer», kies het token en klik op het tabblad «Account bevriezen» of «Account deblokkeren». Een aparte pagina is niet nodig.

### Q: Waarom kan ik een adres niet blokkeren?

**A:** Bij de uitgifte van het token moet «Blacklist» zijn ingeschakeld en de huidige wallet moet het bevriezingsrecht hebben; beide zijn nodig.

### Q: Kan ik een blokkade ongedaan maken?

**A:** Ja. Schakel over naar «Account deblokkeren», vul het adres in en verstuur één keer.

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
