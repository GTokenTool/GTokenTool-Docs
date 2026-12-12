---
description: "Vergrendel SPL-, Token-2022- of LP-tokens op Solana tot een moment naar keuze; aanmaken kost 0.02 SOL, opnemen bij afloop 0.0001 SOL."
---

# Vergrendeling maken op Solana

**[Tool openen](https://sol.gtokentool.com/nl/locks/managementLock)** <!-- tool-cta -->

Met de tool **Vergrendeling maken** van GTokenTool gaat een gekozen aantal SPL- of Token-2022-tokens (inclusief LP) naar een eigen vergrendelingsaccount, tot het ontgrendelmoment dat je zelf instelt. Tijdens de vergrendeling kun je niets eerder opnemen; dit is een **tijdslot** en biedt geen prijsbescherming.

Servicekosten van het platform: **0.02 SOL per vergrendeling** (op de pagina: `Kosten: 0.02 SOL`), plus netwerkkosten en de huur van het vergrendelingsaccount. Bij het opnemen na afloop, in **Vergrendelingen beheren**, betaal je nog **0.0001 SOL** + netwerkkosten.

{% hint style="info" %}
De documentatiestructuur bevat op dit moment alleen de pagina «Vergrendeling maken». Deze pagina behandelt daarom zowel **Vergrendeling maken** als **Vergrendelingen beheren**. Ingang voor beheren: https://sol.gtokentool.com/zh-CN/locks/managementLock
{% endhint %}

## Vereisten

1. Een Solana-wallet ([Phantom-wallet installeren](https://docs.gtokentool.com/solana/auxiliary-tutorial/phantom-wallet-installation)), met netwerk **Solana Mainnet**.
2. Tokens of LP in je wallet om te vergrendelen, plus **0.02 SOL** extra voor huur en netwerkkosten.
3. Een naam voor de vergrendeling (die komt in de on-chain metadata) en een **toekomstige** ontgrendeldatum en -tijd (weergegeven in de lokale tijd van je browser).
4. De zekerheid dat je hiermee kunt leven: vóór de einddatum kun je de vergrendeling **niet** annuleren, inkorten of eerder opnemen. De ontgrendeling geeft alles in **één keer** vrij, niet dagelijks.

## Stappen

### A. Vergrendeling maken

### 1. Open de pagina en verbind je wallet

Open de pagina: [https://sol.gtokentool.com/zh-CN/locks/createLock](https://sol.gtokentool.com/zh-CN/locks/createLock)

Controleer rechtsboven of de taal op Chinees staat en of het netwerk **Solana Mainnet** is, en klik op «Connect».

<figure><img src="../../.gitbook/assets/en-solliq-lock-create.png" alt="Leeg formulier voor vergrendeling maken"><figcaption><p>Vergrendeling maken (niet verbonden / Kosten: 0.02 SOL)</p></figcaption></figure>

### 2. Kies een token of LP

Kies bij «Token of LP» een item uit de lijst of plak het mintadres. Controleer je beschikbare saldo voordat je een aantal invult.

### 3. Vul de naam, het aantal en de ontgrendeldatum in

* **Naam van de vergrendeling**: zo herken je de vergrendeling later bij beheren en in de on-chain registratie.
* **Aantal vergrendelen**: het aantal tokens; met de sneltoetsen **25% / 50% / 75% / 100%** vul je het in één klik in. Ga nooit boven je saldo.
* **Ontgrendeldatum**: kies een datum en tijd in de toekomst; vóór die tijd kun je niets opnemen.

{% hint style="warning" %}
Controleer het ontgrendelmoment goed in je eigen tijdzone. Een vergrendeling kun je niet inkorten of annuleren; check daarom vooraf nog een keer het aantal en het type asset (token of LP).
{% endhint %}

### 4. Onderteken en verstuur

Controleer de regel **Kosten: 0.02 SOL** en verstuur. In je wallet betaal je de servicekosten, netwerkkosten en huur. De tokens of LP gaan naar het vergrendelingsaccount. Bewaar de transactiesignatuur.

### B. Vergrendelingen beheren (opnemen na afloop)

### 5. Open beheren en verbind **dezelfde** wallet als bij het aanmaken

Open de pagina: [https://sol.gtokentool.com/zh-CN/locks/managementLock](https://sol.gtokentool.com/zh-CN/locks/managementLock)

<figure><img src="../../.gitbook/assets/en-solliq-lock-manage.png" alt="Lege lijst in vergrendelingen beheren"><figcaption><p>Vergrendelingen beheren (wallet verbinden / Kosten: gratis)</p></figcaption></figure>

Met een andere wallet zie je dezelfde registraties niet. Bekijken en filteren is **gratis**; de status is meestal vergrendeld, opneembaar of opgenomen.

### 6. Zoek de juiste vergrendeling

Je kunt zoeken op token- of LP-adres en filteren op tokenvergrendelingen, LP-vergrendelingen en status. Controleer het aantal en de ontgrendeldatum; opnemen kan pas als er «opneembaar» staat. Na de einddatum gaan je assets niet automatisch terug naar je wallet.

### 7. Na afloop opnemen

Klik op «Opnemen» en bevestig in je wallet. Voor de opnametransactie betaal je **0.0001 SOL** + netwerkkosten. De assets gaan terug naar de ontvangende wallet van die vergrendeling. Bewaar de nieuwe transactiesignatuur en ververs de lijst om te controleren dat de status op opgenomen staat.

## Resultaat en belangrijke opmerkingen

* Wat je kunt vergrendelen: elke SPL- of Token-2022-token in je wallet, **inclusief LP** (een vergrendelde LP bewijst dat de pool vóór de einddatum niet leeggehaald kan worden).
* Ontgrendelregel: in één keer, als een cliff, niet lineair over de tijd.
* Bij een mislukte transactie worden er geen servicekosten voor het aanmaken gerekend (wat de pagina en de chain laten zien, is bepalend).
* Wil je de liquiditeit definitief opgeven in plaats van tijdelijk vergrendelen, gebruik dan [Liquiditeit verbranden](../liquidity-management/burn-liquidity.md).

## Veelgestelde vragen

### Q: Kan ik vóór de einddatum iets terughalen?

**A:** Nee. Je kunt de vergrendeling ook niet annuleren of inkorten.

### Q: Wordt er in delen vrijgegeven?

**A:** Nee. Op het afgesproken moment komt alles in één keer vrij om op te nemen.

### Q: Kan ik LP vergrendelen?

**A:** Ja. LP doorloopt dezelfde SPL-procedure.

### Q: Wat kost het?

**A:** Aanmaken **0.02 SOL** + huur en netwerkkosten; opnemen **0.0001 SOL** + netwerkkosten.

## Verbind met GTokenTool

* **Telegram-community**: [Word lid van de officiële groep](https://t.me/gtokentool)
* **Twitter (X)**: [Volg de laatste updates](https://x.com/gtokentool)
* **Officiële documentatie**: [Lees de GitBook-docs](https://docs.gtokentool.com/)
* **Open source**: [Bezoek de GitHub-repository](https://github.com/Gtokentool/docs/blob/master/SUMMARY.md)
* **Videotutorials**: [Abonneer je op het YouTube-kanaal](https://www.youtube.com/@GTokenTool)

> **Risicowaarschuwing en disclaimer**
>
> GTokenTool behoudt zich het recht voor deze kennisgeving op elk moment, om welke reden dan ook en naar eigen goeddunken te wijzigen, aan te passen of in te trekken, zonder voorafgaande kennisgeving.
>
> Bovenstaande informatie is alleen bedoeld als algemene informatie. GTokenTool doet geen aanbevelingen en geeft geen garanties met betrekking tot virtuele activa, producten of promoties op dit platform. De prijzen van virtuele activa schommelen sterk en beleggen of handelen in virtuele activa brengt grote risico's met zich mee. **Investeer voorzichtig.**
