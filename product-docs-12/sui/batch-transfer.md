---
description: "Bulkverzending op Sui: één wallet stuurt SUI of tokens naar meerdere adressen."
---

# Bulkverzending op Sui

**[Tool openen](https://sui.gtokentool.com/nl/batchTool/batchTransfer/Token)** <!-- tool-cta -->

De distributietool van GTokenTool kent vier modi: **één naar vele, vele naar één, vele naar vele en relay-transfer**. Deze handleiding behandelt de meest gebruikte modus «één naar vele»: vanuit één wallet SUI of tokens in bulk naar meerdere adressen sturen. Je kunt adressen plakken of een Excel-, CSV- of TXT-lijst uploaden, met één vast bedrag of een willekeurig bedrag binnen een bereik.

De servicekosten van het platform bedragen **2 SUI per transactie** (zoals op de pagina weergegeven); netwerkgas komt daar bovenop.

## Videotutorial

{% embed url="https://www.youtube.com/watch?v=DC1uqo8N6UU" %}

## Vereisten

1. Installeer de Sui Wallet (tegenwoordig Slush): [Sui Wallet installeren en gebruiken](sui-wallet-qian-bao-an-zhuang-shi-yong-jiao-cheng.md).
2. Zorg voor voldoende SUI in de wallet: naast de te versturen bedragen ook voor de servicekosten en netwerkgas.
3. Maak een lijst met ontvangstadressen (één adres per regel, eventueel met bedrag).

## Stappen

### 1. Open de pagina voor bulkverzending

Bulkverzending: [https://sui.gtokentool.com/zh-CN/batchTool/batchTransfer/Token](https://sui.gtokentool.com/zh-CN/batchTool/batchTransfer/Token)

Controleer rechtsboven of het netwerk op «Mainnet» staat en klik op «Wallet verbinden». Rechts op de pagina kun je in «Deze module» tussen de vier modi wisselen; nu staat «één naar vele» actief.

<figure><img src="../.gitbook/assets/en-sui3-sui-header.png" alt="Wallet verbinden rechtsboven"><figcaption><p>Controleer rechtsboven Mainnet en klik op «Wallet verbinden»</p></figcaption></figure>

### 2. Kies het token dat je wilt versturen

Klik in «Airdrop-doel» op het token en kies SUI of het specifieke token dat je wilt versturen; rechts zie je het tokentype, de decimalen en het walletsaldo.

<figure><img src="../.gitbook/assets/en-sui3-batch-airdrop-token.png" alt="Airdrop-token kiezen"><figcaption><p>Airdrop-doel: kies het token en bekijk je saldo</p></figcaption></figure>

### 3. Vul de ontvangstadressen in

Vul in «Ontvangstadressen» per regel adres en bedrag in (`adres,bedrag`). Je kunt ook:

* **Bestand uploaden**: importeer Excel / CSV / TXT (de tabel heeft een kolom voor adres en een voor bedrag);
* **Direct plakken**: één per regel, of gescheiden door komma's of spaties;
* heb je alleen adressen ingevuld, dan vul je de bedragen in één keer aan met «Vast bedrag» aan de rechterkant.

<figure><img src="../.gitbook/assets/en-sui3-batch-recipients.png" alt="Ontvangstadressen invullen"><figcaption><p>Ontvangstadressen: upload een bestand of vul adres en bedrag per regel in</p></figcaption></figure>

### 4. Stel het bedrag in

Kies in het blok «Bedrag» voor «Vast bedrag» of «Willekeurig binnen bereik», voer het bedrag in en klik op «Toepassen op alle N»:

* **Vast bedrag**: elk adres krijgt hetzelfde aantal;
* **Willekeurig binnen bereik**: voor elk adres wordt een willekeurig bedrag tussen minimum en maximum gegenereerd.

<figure><img src="../.gitbook/assets/en-sui3-batch-amounts.png" alt="Bedrag instellen"><figcaption><p>Bedrag: vast of willekeurig binnen een bereik, en toepassen op alles</p></figcaption></figure>

### 5. Verstuur en bevestig in je wallet

Controleer de ontvangstadressen en bedragen (het aantal moet regel voor regel bij de adressen passen), klik op de verzendknop en bevestig de transactie in je wallet.

<figure><img src="../.gitbook/assets/en-sui3-batch-fee.png" alt="Kosten en verzenden"><figcaption><p>Kostenblok: controleer totaal en servicekosten en verstuur</p></figcaption></figure>

## Resultaat en belangrijke opmerkingen

* Meldt de pagina succes en vind je de transactie terug in Suiscan, dan is de batch verstuurd.
* De servicekosten bedragen **2 SUI per transactie** (zoals op de pagina weergegeven); netwerkgas komt daar bovenop.
* Adressen en bedragen moeten regel voor regel overeenkomen; wijken de aantallen af, dan mislukt de controle.
* Je kunt een Excel-, CSV- of TXT-lijst uploaden of gewoon plakken; controleer de adressen op de pagina voordat je verstuurt.
* Bij veel adressen wordt in batches gewerkt en moet je elke batch in je wallet bevestigen.

## Veelgestelde vragen (FAQ)

### Q: Kan ik elk adres een ander bedrag sturen?

**A:** Ja. Vul per regel «adres,bedrag» in, of genereer verschillende bedragen in bulk met «Willekeurig binnen bereik».

### Q: Welke lijstformaten worden ondersteund?

**A:** Direct plakken, Excel, CSV en TXT. De tabel moet een kolom voor adres en een voor bedrag hebben; op de pagina kun je een sjabloon downloaden.

### Q: Waar vind ik de andere drie modi?

**A:** Via «Deze module» rechts op de pagina wissel je naar «vele naar één», «vele naar vele» en «relay-transfer».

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
