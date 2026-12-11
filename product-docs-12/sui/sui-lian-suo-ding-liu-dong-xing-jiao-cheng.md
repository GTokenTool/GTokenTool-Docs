---
description: "Liquiditeit vergrendelen op Sui: LP-tokens naar het zwarte-gatadres sturen om ze permanent vast te zetten."
---

# Liquiditeit vergrendelen op Sui

Liquiditeit vergrendelen betekent dat je de LP-tokens van een liquiditeitspool naar het zwarte-gatadres stuurt, zodat niemand ze later kan terughalen. Zo bewijs je je community dat de liquiditeit niet wordt weggehaald. Deze handleiding laat zien hoe je dat rechtstreeks vanuit je wallet doet; controleer vooraf of het netwerk klopt en of je genoeg saldo hebt voor de gas.

## Videotutorial

{% embed url="https://www.youtube.com/watch?v=DC1uqo8N6UU" %}

## Vereisten

1. Installeer de Sui Wallet (tegenwoordig Slush) en maak een back-up: [Sui Wallet installeren en gebruiken](sui-wallet-qian-bao-an-zhuang-shi-yong-jiao-cheng.md).
2. Je wallet bevat de LP-tokens die je wilt vergrendelen (de nieuwe tokens die je na het toevoegen van liquiditeit hebt ontvangen).
3. Zet voldoende SUI in je wallet voor de gas.
4. Controleer het zwarte-gatadres: `0x0000000000000000000000000000000000000000000000000000000000000000`

## Stappen

### 1. Open je wallet en kies verzenden

Open je wallet, klik op `send` en zoek de LP-tokens die je na het toevoegen van liquiditeit hebt ontvangen.

<figure><img src="../.gitbook/assets/image (342).png" alt=""><figcaption></figcaption></figure>

### 2. Kies de LP-tokens die je wilt versturen

Kies de LP-tokens die je wilt vergrendelen en klik op `Next Step`.

<figure><img src="../.gitbook/assets/image (343).png" alt=""><figcaption></figcaption></figure>

### 3. Vul het zwarte-gatadres in

Vul bij het adres van de ontvanger het zwarte-gatadres in (zie de vereisten) en klik op `Next Step`.

<figure><img src="../.gitbook/assets/image (344).png" alt=""><figcaption></figcaption></figure>

### 4. Kies het aantal en bevestig

Kies het aantal dat je wilt versturen (dat is het deel van de liquiditeit dat je vergrendelt), klik op `confirm` en bevestig de transactie in je wallet.

<figure><img src="../.gitbook/assets/image (346).png" alt=""><figcaption></figcaption></figure>

{% hint style="warning" %}
**Let op: deze actie kan niet worden teruggedraaid.** LP-tokens die naar het zwarte-gatadres zijn gestuurd, zijn permanent weg.
{% endhint %}

## Resultaat en belangrijke opmerkingen

* Na bevestiging komen de LP-tokens op het zwarte-gatadres en is de liquiditeit permanent vergrendeld.
* Vergrendelen is **onomkeerbaar**; controleer token en aantal voordat je ondertekent.
* Het zwarte-gatadres bestaat volledig uit nullen en is met geen enkele privésleutel te beheren; controleer het adres goed.
* Vergrendelen verandert alleen wie de LP-tokens bezit, niet de handelsfunctie van de pool.

## Veelgestelde vragen (FAQ)

### Q: Kan ik na het vergrendelen weer ontgrendelen?

**A:** Nee. Bij het zwarte-gatadres hoort geen privésleutel, dus wat je erheen stuurt, komt nooit meer terug.

### Q: Hoe bepaal ik welk deel ik vergrendel?

**A:** Dat hangt af van het aantal dat je verstuurt. Stuur je alle LP-tokens, dan is 100% vergrendeld; stuur je een deel, dan is dat het vergrendelde percentage.

### Q: Kan de pool na het vergrendelen nog worden gebruikt?

**A:** Ja. Vergrendelen beperkt alleen het inwisselen van de LP-tokens, niet het normale ruilen in de pool.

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
