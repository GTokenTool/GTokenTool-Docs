---
description: "Alle stappen voor bulkverzending op TON"
---

# Tokens in bulk versturen op TON

**[Tool openen](https://ton.gtokentool.com/send)** <!-- tool-cta -->

Met de tool voor bulkverzending stuur je in één keer TON of Jetton naar meerdere adressen. Je vult het tokenadres in, plakt of uploadt de lijst met ontvangers, controleert de preview en ondertekent per batch in je wallet. Maximaal 100 adressen per batch, servicekosten 0.02 TON per adres, netwerkkosten apart.

## Videotutorial

{% embed url="https://youtu.be/4CttLC6Gg10" %}

## Vereisten

1. Een Tonkeeper-wallet ([Tonkeeper installeren](https://docs.gtokentool.com/ton-jiao-cheng/tonkeeper-qian-bao-an-zhuang-jiao-cheng)).
2. Stuur je TON, zorg dan voor het transferbedrag plus gas; stuur je Jetton, reserveer dan gas zoals de pagina aangeeft — wat je niet gebruikt, komt automatisch terug.
3. Ontvangerslijst: twee kolommen met adres en bedrag; plakken, CSV, TXT en XLSX worden ondersteund, en je kunt ook op «Template downloaden» klikken.
4. Maximaal 100 adressen per batch, servicekosten 0.02 TON per adres.
5. Standaard wordt het TON-mainnet gebruikt; voor het testnet zet je `?testnet` achter de URL.

## Stappen

### 1. Wallet verbinden

Open de pagina voor bulkverzending [https://ton.gtokentool.com/send](https://ton.gtokentool.com/send), klik rechtsboven op «Wallet verbinden», kies Tonkeeper en bevestig.

<figure><img src="../.gitbook/assets/ton-connect-wallet-2026-12.png" alt=""><figcaption><p>Klik rechtsboven op «Wallet verbinden»</p></figcaption></figure>

### 2. Kiezen wat je verstuurt

* **TON**: laat het tokenadres leeg.
* **Een ander token (Jetton)**: vul het hoofdcontractadres van het token in; de pagina leest naam, afkorting en decimalen automatisch uit.

<figure><img src="../.gitbook/assets/ton-send-object-2026-12.png" alt=""><figcaption><p>Laat je het tokenadres leeg, dan verstuur je TON</p></figcaption></figure>

### 3. Ontvangstadressen invullen

Er zijn drie manieren; kies er één:

* **Plakken:** één adres per regel; komma's of spaties als scheiding werken ook.
* **Lijst uploaden:** CSV / TXT / XLSX met twee kolommen «adres, bedrag»; je kunt ook op «Template downloaden» klikken.
* **Eerst adressen, later bedragen:** plak bij veel adressen eerst alleen de adressen en vul de bedragen daarna in één keer aan met «Zelfde bedrag» rechts.

Maximaal 100 adressen per batch; daar boven splitst de tool automatisch op.

### 4. Bedragen invullen

Adressen en bedragen horen regel voor regel bij elkaar en moeten evenveel zijn:

* **Zelfde bedrag:** één bedrag voor de hele batch; vul het in en klik op «Op alles toepassen».
* **Willekeurig binnen bereik:** vul een minimum en maximum in en laat de tool per adres een bedrag kiezen.

Boven de twee kolommen zie je hoeveel regels geldig zijn; adressen met een verkeerd formaat en regels zonder bedrag worden rood gemarkeerd. Los ze op voordat je verdergaat.

<figure><img src="../.gitbook/assets/ton-send-list-2026-12.png" alt=""><figcaption><p>Adressen en bedragen regel voor regel; onderaan zie je de paren in de preview</p></figcaption></figure>

### 5. Preview controleren en versturen

In «Preview van de paren» zie je per regel het adres, het bedrag en de status. Controleer voor het ondertekenen:

* of het aantal geldige adressen en het totaalbedrag kloppen;
* of de servicekosten bij het aantal adressen passen (0.02 TON per adres).

Klopt het, klik dan op «Versturen» en bevestig per batch in je wallet:

* TON: één bevestiging per batch, daarna wordt er direct verstuurd.
* Jetton: twee bevestigingen per batch; eerst geef je het bulkcontract toestemming om het bedrag van deze batch te gebruiken, daarna start de verdeling.

Het bulkcontract reserveert gas; wat je niet gebruikt, komt automatisch terug.

### 6. Kosten

* **Servicekosten:** 0.02 TON per adres.
* **Netwerkkosten:** in het bedrag dat je wallet toont.
* **Voorbeeld:** 100 adressen = 2 TON servicekosten (exclusief gas); de tool verstuurt ze in één batch.

## Resultaat en belangrijke opmerkingen

* Na bevestiging per batch toont de pagina het resultaat per batch; je kunt de transactie in een TON-block explorer controleren met de transactiehash of het ontvangstadres.
* Meer dan 100 adressen wordt automatisch opgesplitst in batches, elk met een eigen bevestiging; bij Jetton zijn dat per batch twee bevestigingen (toestemming en versturen).
* Servicekosten worden berekend over het werkelijke aantal adressen: 0.02 TON per adres. Gereserveerd gas dat je niet gebruikt, komt automatisch terug.
* Adressen en bedragen moeten regel voor regel bij elkaar horen; regels met een verschil in aantal of een verkeerd formaat worden rood gemarkeerd. Los ze eerst op en verstuur niet met fouten.

## Veelgestelde vragen (FAQ)

### Q: Werkt bulkverzending van TON hetzelfde als van Jetton?

**A:** De lijst en de preview zijn gelijk, maar bij Jetton geef je eerst het bulkcontract toestemming voor het bedrag van de batch en start je daarna de verdeling; daarom zijn er per batch twee bevestigingen. TON gaat direct, met één bevestiging.

### Q: Wat gebeurt er bij meer dan 100 adressen?

**A:** De tool splitst de lijst automatisch in batches van 100 adressen en vraagt per batch een handtekening. De servicekosten worden berekend over het werkelijke aantal adressen: 0.02 TON per adres.

### Q: Waarom is het bedrag in mijn wallet hoger dan de servicekosten?

**A:** Het bedrag in je wallet bevat ook netwerkkosten en het saldo dat het bulkcontract reserveert. De servicekosten zijn maar een deel daarvan; gas dat je niet gebruikt, komt meestal automatisch terug.

### Q: Waarom moet ik bij Jetton twee keer bevestigen?

**A:** De eerste keer geef je het bulkcontract toestemming om het tokenbedrag van deze batch te gebruiken, de tweede keer worden de tokens volgens de lijst naar de adressen verdeeld. Pas na beide bevestigingen is de verzending klaar.

## GTokenTool volgen <a href="#lian-jie-gtokentool" id="lian-jie-gtokentool"></a>

* **Telegram-community**: [Word lid van de officiële groep](https://t.me/gtokentool)
* **Twitter (X)**: [Volg ons voor het laatste nieuws](https://x.com/gtokentool)
* **Officiële documentatie**: [Bekijk de Gitbook-documentatie](https://docs.gtokentool.com/)
* **Open source**: [Ga naar de GitHub-repo](https://github.com/Gtokentool/docs/blob/master/SUMMARY.md)
* **Videotutorials**: [Abonneer je op het YouTube-kanaal](https://www.youtube.com/@GTokenTool)

> Risicowaarschuwing en disclaimer
>
> GTokenTool behoudt zich het recht voor deze aankondiging op elk moment en naar eigen goeddunken, om welke reden dan ook, te wijzigen of in te trekken, zonder voorafgaande kennisgeving.
>
> De bovenstaande informatie is uitsluitend algemeen van aard. GTokenTool doet geen aanbeveling of garantie met betrekking tot virtuele assets, producten of promoties op dit platform. De prijzen van virtuele assets schommelen sterk en handelen in virtuele assets brengt grote risico's met zich mee. **Investeer voorzichtig.**
