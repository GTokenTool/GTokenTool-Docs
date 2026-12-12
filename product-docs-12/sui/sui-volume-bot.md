---
description: "Marktkapitalisatie-bot voor Sui: bulkwallets kopen en verkopen automatisch, krikken het volume op en duwen de koers."
---

# Marktkapitalisatie-bot voor Sui

**[Tool openen](https://sui.gtokentool.com/nl/market)** <!-- tool-cta -->

De Sui-marktkapitalisatiebot van GTokenTool laat een set bulkwallets met een ingesteld interval automatisch kopen, verkopen of handelsvolume creëren. Er zijn drie modi: koers opdrijven, koers drukken en volume opkrikken. Importeer eerst je wallets, kies het basistoken en het doeltoken, stel de parameters in en start de bot.

De servicekosten van het platform bedragen **0.02 SUI per on-chain transactie**; netwerkgas komt daar bovenop.

## Videotutorial

{% embed url="https://www.youtube.com/watch?v=DC1uqo8N6UU" %}

## Vereisten

1. Een computer of telefoon.
2. Installeer de Sui Wallet (tegenwoordig Slush): [Sui Wallet installeren en gebruiken](sui-wallet-qian-bao-an-zhuang-shi-yong-jiao-cheng.md).
3. De privésleutels van de wallets waarmee je in bulk wilt handelen.
4. De tokens die je voor de bulktransacties nodig hebt.
5. Voldoende SUI en basistokens in de wallets; te weinig saldo laat transacties mislukken.

## Stappen

### 1. Open de marktkapitalisatiebot en verbind je wallet

Marktkapitalisatiebot: [https://sui.gtokentool.com/zh-CN/market](https://sui.gtokentool.com/zh-CN/market)

Controleer rechtsboven of het netwerk op «Mainnet» staat en klik op «Wallet verbinden». Gebruik bij voorkeur de Sui Wallet (Slush).

<figure><img src="../.gitbook/assets/en-sui3-sui-header.png" alt="Wallet verbinden rechtsboven"><figcaption><p>Controleer rechtsboven Mainnet en klik op «Wallet verbinden»</p></figcaption></figure>

### 2. Kies een tokenpaar

<figure><img src="../.gitbook/assets/en-sui3-volume-pair.png" alt="Tokenpaar"><figcaption><p>Tokenpaar: basistoken en doeltoken</p></figcaption></figure>

**Basistoken (waardetoken):** klik op het vak voor het basistoken en kies in het venster SUI, USDC of USDT:

<figure><img src="../.gitbook/assets/en-sui3-volume-base-token.png" alt="Basistoken kiezen"><figcaption><p>Basistoken: SUI / USDC / USDT</p></figcaption></figure>

**Doeltoken:** klik op het vak voor het doeltoken en voer in het venster het volledige Sui-tokentype in (de vorm `0x…::module::SYMBOL`, bijvoorbeeld `0x0eab…369c::echo::ECHO`), zoek en kies het. Je moet eerst je wallet verbinden voordat je on-chain tokens kunt zoeken.

<figure><img src="../.gitbook/assets/en-sui3-volume-target-token.png" alt="Doeltoken kiezen"><figcaption><p>Doeltoken: voer het volledige tokentype in en zoek</p></figcaption></figure>

### 3. Kies de modus en stel de parameters in

* **Kopen (koers opdrijven):** de doelprijs moet hoger liggen dan de huidige prijs; het bedrag is de hoeveelheid SUI die je uitgeeft.
* **Verkopen (koers drukken):** de doelprijs moet lager liggen dan de huidige prijs; het bedrag is de hoeveelheid tokens die je verkoopt.
* **Volume opkrikken:** willekeurig kopen en verkopen, met instelbare koop-/verkoopkans, bedragen en minimale drempel.

<figure><img src="../.gitbook/assets/en-sui3-volume-sell-mode.png" alt="Parameters voor de verkoopmodus"><figcaption><p>Parameters voor de verkoopmodus (koers drukken)</p></figcaption></figure>

<figure><img src="../.gitbook/assets/en-sui3-volume-wash-mode.png" alt="Parameters voor de volumemodus"><figcaption><p>Parameters voor de volumemodus</p></figcaption></figure>

Toelichting bij de uitvoeringsparameters:

* **Interval:** het aantal seconden tussen twee keer kopen of verkopen.
* **Slippage:** de maximale koersafwijking die je per transactie accepteert; voor net nieuwe tokens kun je die beter wat hoger zetten.
* **DEX-keuze:** kies het juiste pooltype, anders kan de transactie mislukken.
* **GAS:** standaard ongeveer 0.01 SUI, snel ongeveer 0.02 SUI, of zelf instellen.
* **Geavanceerde instellingen:** meerdere threads (wallets beconcurreren elkaar, een klein deel kan mislukken), maximale kooplimiet, aantal rondes enzovoort. Klap ze open wanneer je ze nodig hebt.

### 4. Importeer de botwallets

Klik rechts op het tabblad «Botwallets» (of op «Wallets beheren») en klik op «Wallet importeren»:

* importeer de privésleutels van bestaande wallets, of genereer in bulk een nieuwe set wallets;
* na het importeren kun je met «Wallets verversen» de saldi bijwerken en met «Alles verwijderen» alles wissen;
* alleen aangevinkte wallets doen mee aan de transacties.

<figure><img src="../.gitbook/assets/en-sui3-volume-bot-wallets.png" alt="Botwallets"><figcaption><p>Botwallets: importeer wallets en vink aan wie meedoet</p></figcaption></figure>

### 5. Start de bot

Ga terug naar het tabblad «Marktkapitalisatie-bot», vink de wallets aan en klik op «Start». Het logboek loopt live mee; klik op «Stop» als je wilt stoppen. Elke run wordt als aparte regel opgeslagen.

<figure><img src="../.gitbook/assets/en-sui3-volume-run-log.png" alt="Uitvoerlogboek"><figcaption><p>Uitvoerlogboek: start / stop, logboek en actuele prijs</p></figcaption></figure>

## Resultaat en belangrijke opmerkingen

* Staat er succes in het logboek en vind je de transactie terug in Suiscan, dan staat die transactie on-chain.
* Slippage, doelprijs, gas en meerdere threads beïnvloeden de slaagkans; test nieuwe tokens eerst met kleine bedragen.
* Privésleutels worden alleen in de frontend gebruikt voor het ondertekenen; het platform bewaart ze niet. Wissel de wallets na gebruik bij voorkeur.
* De servicekosten bedragen **0.02 SUI per transactie**; netwerkgas komt daar bovenop. Het bedrag op de pagina is leidend.
* Wisselen naar een ander browsertabblad, het venster minimaliseren, slaapstand of het vergrendelen van je scherm kan de uitvoering vertragen; sluit je de pagina, dan stoppen volgende transacties.

## Veelgestelde vragen (FAQ)

### Q: Waarom vind ik mijn doeltoken niet?

**A:** Je moet het volledige Sui-tokentype invoeren (`0x…::module::SYMBOL`), niet alleen het adres. Bovendien moet je eerst je wallet verbinden voordat je kunt zoeken.

### Q: Waarom mislukken mijn transacties steeds?

**A:** Meestal is de slippage te laag, is er te weinig gas, is de verkeerde DEX-pool gekozen of staat er te weinig saldo in de wallets. Verhoog de slippage en het gas en probeer het opnieuw.

### Q: Zijn mijn privésleutels veilig?

**A:** Privésleutels worden alleen lokaal gebruikt voor het ondertekenen en niet naar het platform geüpload. Gebruik toch het liefst aparte wallets met kleine bedragen en wissel ze na afloop.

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
