---
description: "Vele-naar-vele-transfer op Sui: verzendwallets en ontvangstadressen vrij combineren."
---

# Vele-naar-vele-transfer op Sui

**[Tool openen](https://sui.gtokentool.com/nl/batchTool/batchTransfer/manyToMany)** <!-- tool-cta -->

De modus «vele naar vele» van de GTokenTool-distributietool laat je **meerdere verzendwallets en meerdere ontvangstadressen vrij combineren**. Je kunt één vast bedrag gebruiken, per ontvangstadres een eigen bedrag instellen, of elke verzendwallet het volledige beschikbare saldo laten overmaken. Handig als je als project meerdere sets wallets en adressen tegelijk wilt bedienen.

De servicekosten staan op de pagina; netwerkgas komt daar bovenop.

## Videotutorial

{% embed url="https://www.youtube.com/watch?v=DC1uqo8N6UU" %}

## Vereisten

1. Installeer de Sui Wallet (tegenwoordig Slush): [Sui Wallet installeren en gebruiken](sui-wallet-qian-bao-an-zhuang-shi-yong-jiao-cheng.md).
2. De privésleutels van de verzendwallets (één per regel, alleen Ed25519 Sui-privésleutels).
3. Een lijst met ontvangstadressen (één per regel, duplicaten worden automatisch verwijderd).
4. In elke verzendwallet wat SUI voor de gas.

## Stappen

### 1. Open de pagina «vele naar vele»

Vele-naar-vele-transfer: [https://sui.gtokentool.com/zh-CN/batchTool/batchTransfer/manyToMany](https://sui.gtokentool.com/zh-CN/batchTool/batchTransfer/manyToMany)

Controleer rechtsboven of het netwerk op «Mainnet» staat. Je kunt ook via «Deze module» rechts hiernaartoe schakelen. De pagina werkt in drie stappen: «Voorbereiden → Bevestigen → Bulk verzenden».

<figure><img src="../.gitbook/assets/en-sui3-sui-header.png" alt="Wallet verbinden rechtsboven"><figcaption><p>Controleer rechtsboven Mainnet en klik op «Wallet verbinden»</p></figcaption></figure>

### 2. Kies het token en de bedragsmodus

* **Token**: kies SUI of het specifieke token dat je wilt versturen;
* **Bedragsmodus**:
  * **Vast bedrag**: elk ontvangstadres krijgt hetzelfde aantal;
  * **Aangepast bedrag**: stel per ontvangstadres een eigen bedrag in;
  * **Volledig saldo gebruiken**: het beschikbare saldo van de verzendwallet wordt volledig overgemaakt.

### 3. Vul de verzendwallets en ontvangstadressen in

* **Verzendwallets (privésleutel)**: plak per regel één privésleutel, of upload een bestand; alleen Ed25519 Sui-privésleutels worden ondersteund;
* **Ontvangstadressen**: één adres per regel, of upload een bestand; duplicaten worden automatisch verwijderd.

<figure><img src="../.gitbook/assets/en-sui3-multisender-setup.png" alt="Instellingen voor vele naar vele"><figcaption><p>Bedragsmodus, verzendwallets en ontvangstadressen</p></figcaption></figure>

<figure><img src="../.gitbook/assets/en-sui3-multisender-amounts.png" alt="Aantal en verzenden"><figcaption><p>Aantal per ontvangstadres, saldo opvragen en de koppeling tussen zenden en ontvangen</p></figcaption></figure>

### 4. Stel het aantal per ontvangstadres in

Vul bij «Aantal per ontvangstadres» in hoeveel de verzendwallets naar elk ontvangstadres sturen (bij de modus vast bedrag).

### 5. Vraag de saldi op en verstuur

Klik op «Saldo opvragen» om de saldi van de verzendwallets en de verzend-/ontvangstverdeling te controleren. Ga daarna naar «Bevestigen → Bulk verzenden» en bevestig transactie voor transactie in je wallet.

## Resultaat en belangrijke opmerkingen

* Na het versturen kun je elke transactie in Suiscan nalopen; de pagina toont de koppeling tussen zenden en ontvangen en het resultaat.
* Privésleutels worden alleen in deze browser gebruikt om lokaal te ondertekenen en worden niet geüpload; exporteer en back-up ze voordat je begint.
* Heeft een verzendwallet te weinig saldo voor de gas, dan kan die transactie mislukken; vul het saldo aan en probeer het opnieuw.
* De servicekosten en de manier van batchen staan op de pagina; netwerkgas komt daar bovenop.

## Veelgestelde vragen (FAQ)

### Q: Moeten het aantal verzendwallets en ontvangstadressen gelijk zijn?

**A:** Nee. Je kunt ze vrij combineren; de bedragsmodus en het «Aantal per ontvangstadres» bepalen wie wat ontvangt.

### Q: Welke privésleutelformaten worden ondersteund?

**A:** Alleen Ed25519 Sui-privésleutels (één per regel). Je kunt ze uit je wallet exporteren en dan plakken of als bestand uploaden.

### Q: Kunnen adressen dubbel voorkomen?

**A:** Ontvangstadressen worden automatisch ontdubbeld; je hoeft daar zelf niets aan te doen.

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
