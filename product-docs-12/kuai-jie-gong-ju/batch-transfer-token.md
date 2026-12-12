---
description: "Verstuur tokens vanaf één adres naar meerdere ontvangers tegelijk. CSV-import, gelijke of verschillende bedragen, en meerdere overboekingen in één transactie met tot 90% minder gas."
---

# Bulkverzending / airdrop

De bulkverzendingstool is bedoeld voor ontwikkelaars en projectteams die vaak en veel tokens moeten verdelen. Met een overzichtelijke interface rond je het hele traject — van adressen importeren tot de overdracht bevestigen — binnen een minuut af.

## Videotutorial

{% embed url="https://youtu.be/_h8hc6uVms8" %}

## Vereisten

* Verbind je wallet en controleer het netwerk; houd native coin in de wallet voor de gas en de servicekosten.
* Bepaal wat je verstuurt: laat het tokenadres leeg om de native coin te sturen, of vul het adres van een ERC-20 / BEP-20-token in.
* Zet adressen en bedragen klaar: een CSV- / TXT-bestand, of plak direct «adres,bedrag» met één regel per adres.
* Servicekosten: 0.01 native coin per batch van 200 adressen, per batch gerekend.

## Stappen

### 1. Wallet verbinden

Open [bulk-airdrop](https://gtokentool.com/sendertoken?chainId=56), verbind je wallet en controleer het netwerk.

<figure><img src="../.gitbook/assets/en-batch2-send-connect.png" alt=""><figcaption><p>Wallet verbinden en netwerk controleren</p></figcaption></figure>

### 2. Ontvangers en lijst invullen

Laat je het tokenadres leeg, dan verstuur je de native coin; vul je een ERC-20-adres in, dan wordt eerst één keer goedkeuring gegeven voor het totaalbedrag. Adressen en bedragen kun je als CSV/TXT uploaden of direct plakken, één regel per adres.

<figure><img src="../.gitbook/assets/en-batch2-send-list.png" alt=""><figcaption><p>Adressen en bedragen ingevuld; rechts zie je hoeveel regels geldig zijn</p></figcaption></figure>

### 3. Servicekosten controleren en versturen

Bij meer dan 200 adressen wordt er automatisch in batches gesplitst en worden de servicekosten per batch gerekend; controleer het bedrag, klik op versturen en bevestig elke batch in je wallet.

<figure><img src="../.gitbook/assets/en-batch2-send-submit.png" alt=""><figcaption><p>Servicekosten controleren en versturen</p></figcaption></figure>

## Resultaat en belangrijke opmerkingen

* Per batch gaan er maximaal 200 adressen; daarboven splitst de tool automatisch en bevestig je elke batch één keer.
* ERC-20 wordt alleen in de eerste batch één keer goedgekeurd en daarna hergebruikt; voor de native coin is geen goedkeuring nodig.
* De servicekosten worden per batch gerekend, ongeacht het aantal adressen; gas betaal je apart.
* Voor het versturen worden adressen en bedragen gecontroleerd; een verkeerd formaat wordt voor de betaling gemarkeerd.

## Veelgestelde vragen (FAQ)

### Q: Wat is bulkverzending?

**A:** In één keer tokens naar meerdere adressen sturen, efficiënt en met minder gas.

### Q: Hoe worden de kosten berekend?

**A:** Elke 200 adressen kosten 0.01 BNB, goedkoper dan losse overboekingen.

### Q: Kan ik BNB versturen?

**A:** Zowel tokens als BNB kunnen in bulk worden verstuurd.

### Q: Komt een mislukte zending terug?

**A:** Bedragen van mislukte overboekingen gaan automatisch terug; wat al gelukt is, wordt niet teruggedraaid.

GTokenTool is een efficiënte en veilige automatiseringstool voor de Solana-keten, bedoeld om zonder code snel grootschalige airdrops en distributie naar meerdere adressen van SOL en SPL-tokens uit te voeren.

### Volg GTokenTool <a href="#lian-jie-gtokentool" id="lian-jie-gtokentool"></a>

* **Telegram-community**: [Word lid van de officiële groep](https://t.me/gtokentool)
* **Twitter (X)**: [Volg ons voor het laatste nieuws](https://x.com/gtokentool)
* **Officiële documentatie**: [Bekijk de Gitbook-documentatie](https://docs.gtokentool.com/)
* **Open source**: [Bezoek de GitHub-repository](https://github.com/GTokenTool/GTokenTool-Docs)
* **Videotutorials**: [Abonneer je op het YouTube-kanaal](https://www.youtube.com/@GTokenTool)

> Risicowaarschuwing en disclaimer
>
> GTokenTool behoudt zich het recht voor deze aankondiging op elk moment, naar eigen goeddunken en om welke reden dan ook te wijzigen of in te trekken, zonder voorafgaande kennisgeving.
>
> Bovenstaande informatie is uitsluitend bedoeld als algemene informatie. GTokenTool doet geen aanbeveling of garantie met betrekking tot virtuele activa, producten of acties op dit platform. De prijzen van virtuele activa schommelen sterk en het verhandelen ervan brengt grote risico's met zich mee. **Investeer verstandig.**

