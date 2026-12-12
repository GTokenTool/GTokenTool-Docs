---
description: "Bevries of deblokkeer één of meerdere houderaccounts met het bevriesrecht van je token."
---

# Solana-accounts bevriezen

**[Tool openen](https://sol.gtokentool.com/nl/Token/management/actions/freeze)** <!-- tool-cta -->

Met deze functie kan een project dat het bevriesrecht (freeze authority) heeft, het tokenaccount van een bepaalde gebruiker vergrendelen. Een bevroren account kan het token niet ontvangen en niet versturen; het is als het ware een on-chain blokkade. Je kunt het account later weer deblokkeren. Zowel SPL- als Token-2022-tokens worden ondersteund.

Veelvoorkomende toepassingen: gestolen of gecompromitteerde tokens bevriezen zodat ze niet verder verschoven worden, of misbruik door kwaadwillende gebruikers en bots op je token beperken. De functie werkt per adres, maar je kunt ook eerst houderaccounts filteren en dan in bulk bevriezen.

## Vereisten

1. Je hebt bij het aanmaken van het token het bevriesrecht behouden en de wallet waarmee je nu verbonden bent is het adres van dat bevriesrecht. Is het bevriesrecht opgegeven, dan werkt deze functie niet.
2. Het doeladres dat je wilt bevriezen (of deblokkeren): dat kan een walletadres van een houder zijn of een tokenaccountadres.
3. Genoeg SOL in de wallet voor de kosten en de netwerkkosten. Rechts op de pagina toont “Samenvatting” de kosten van deze actie (in de schermafbeelding 0.05 SOL voor één bevriezing en 0.0001 SOL per adres bij bulk; wat de pagina toont, is bepalend).

## Stappen

### 1. De pagina “Accounts bevriezen” openen en je wallet verbinden

Open de pagina: [https://sol.gtokentool.com/zh-CN/Token/management/actions/freeze](https://sol.gtokentool.com/zh-CN/Token/management/actions/freeze)

Verbind je wallet en kies bij de netwerknode **Main** (mainnet).

<figure><img src="../../.gitbook/assets/en-soltok-freeze-connect-modal.png" alt=""><figcaption><p>Wallet verbinden en netwerk kiezen</p></figcaption></figure>

### 2. De werkwijze kiezen: één adres of bulk

Boven aan de pagina staan twee opties: “Bevriezen / deblokkeren” voor één adres en “Bulk bevriezen / deblokkeren” om eerst houderadressen te filteren en daarna in bulk te werken (zie stap 4).

Klik voor één adres op “Bevriezen / deblokkeren”. Daarmee bevries of deblokkeer je één houderwallet of tokenaccount. Een bevroren account kan het token niet ontvangen en niet versturen.

<figure><img src="../../.gitbook/assets/en-soltok-freeze-single.png" alt=""><figcaption><p>Eén account bevriezen</p></figcaption></figure>

### 3. Het adres invullen en “Bevriezen” of “Deblokkeren” uitvoeren

Vul eerst bij “Tokenadres” het tokenadres in. Na het laden toont “Samenvatting” rechts het adres van het bevriesrecht en of de huidige wallet dat recht heeft (je kunt pas verder als er “De huidige wallet heeft het recht” staat).

<figure><img src="../../.gitbook/assets/en-soltok-freeze-token.png" alt=""><figcaption><p>Tokenadres invoeren</p></figcaption></figure>

Vul daarna bij “Adres” de volgende velden in:

1. **Adrestype**: kies “Walletadres van de houder” of “Tokenaccountadres”.
2. **Adres**: het adres dat je wilt aanpassen.
3. **Actie**: kies “Bevriezen” of “Deblokkeren”.

Daarna toont de samenvatting rechts het tokensymbool, het saldo van het doeladres en de status. Controleer alles en klik op de knop rechts; bevestig de transactie in je wallet.

<figure><img src="../../.gitbook/assets/en-soltok-freeze-target.png" alt=""><figcaption><p>Adrestype kiezen, adres invoeren en actie selecteren</p></figcaption></figure>

### 4. Bulk bevriezen / deblokkeren

Moet je meerdere adressen in één keer aanpakken, klik dan op “Bulk bevriezen / deblokkeren”. Eerst worden houderadressen gefilterd, daarna worden de geselecteerde accounts in één keer bevroren of gedeblokkeerd.

<figure><img src="../../.gitbook/assets/en-soltok-freeze-bulk.png" alt=""><figcaption><p>Bulk bevriezen</p></figcaption></figure>

**① Tokenadres invoeren**: net als bij één adres vul je eerst het tokenadres in.

<figure><img src="../../.gitbook/assets/en-soltok-freeze-bulk-token.png" alt=""><figcaption><p>Tokenadres invoeren</p></figcaption></figure>

**② Adrestype en actie kiezen**: als adrestype kies je “Walletadres van de houder” of “Houderaccountadres”; als actie “Bevriezen” of “Deblokkeren”.

<figure><img src="../../.gitbook/assets/en-soltok-freeze-bulk-type.png" alt=""><figcaption><p>Adrestype en actie kiezen</p></figcaption></figure>

**③ Filters instellen (optioneel)**: je kunt “Portefeuillewaarde” (≥ hoeveel SOL) en “Tokenbalans” (≥ hoeveel) invullen. De portefeuillewaarde wordt tegen de actuele koers omgerekend naar een tokenhoeveelheid; vul je beide in, dan blijven adressen die aan één van de twee voorwaarden voldoen staan.

<figure><img src="../../.gitbook/assets/en-soltok-freeze-bulk-filters.png" alt=""><figcaption><p>Portefeuillewaarde en tokenbalans zijn optioneel</p></figcaption></figure>

**④ Whitelist invullen (optioneel)**: één walletadres per regel. Adressen op de whitelist worden niet bevroren.

<figure><img src="../../.gitbook/assets/en-soltok-freeze-bulk-allowlist.png" alt=""><figcaption><p>Whitelist (uitzonderingen)</p></figcaption></figure>

**⑤ De lijst genereren**: klik op “Houderadressen opzoeken”. Adressen die aan de voorwaarden voldoen, komen in de “Blocklist” te staan, met het aantal erbij. Loop de lijst na, verstuur de bulkactie en bevestig de transactie in je wallet.

<figure><img src="../../.gitbook/assets/en-soltok-freeze-bulk-query.png" alt=""><figcaption><p>Houderadressen opzoeken en de lijst genereren</p></figcaption></figure>

## Resultaat en aandachtspunten

* Na de actie kun je het adres opnieuw invoeren bij één adres en rechts bij “Status” controleren of het gelukt is.
* Bevriezen raakt alleen het bevroren account, niet de totale omloop van het token.
* Controleer voor een bulkactie de blocklist en de whitelist goed, zodat je geen normale gebruikers per ongeluk bevriest. Een onterecht bevroren account kun je met “Deblokkeren” herstellen.

## Veelgestelde vragen (FAQ)

### Q: Wat houdt blokkeren (bevriezen) in?

**A:** Bevriezen betekent dat je het ontvangen en versturen van dit token voor één account tijdelijk aan banden legt. Een bevroren account kan het token niet ontvangen, versturen of verhandelen tot het weer gedeblokkeerd wordt.

### Q: Wie mag accounts bevriezen?

**A:** Alleen een wallet met het bevriesrecht (freeze authority) van dat token kan accounts bevriezen.

### Q: Kan een bevroren account nog tokens ontvangen?

**A:** Nee. Een bevroren account kan het token niet ontvangen en niet versturen.

### Q: Hoe deblokkeer ik een account?

**A:** Een wallet met het bevriesrecht kan dat op elk moment op deze pagina doen: kies als actie “Deblokkeren”.

### Q: Heeft bevriezen invloed op de normale omloop van het token?

**A:** Alleen het bevroren account wordt geraakt; de rest van het token blijft gewoon in omloop.

## Verbind met GTokenTool <a href="#lian-jie-gtokentool" id="lian-jie-gtokentool"></a>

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
