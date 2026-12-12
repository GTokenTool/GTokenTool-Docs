---
description: "Solana bulkverzending: met één handtekening SOL of SPL-tokens naar meerdere adressen sturen."
---

# Solana: tokens in bulk versturen

**[Tool openen](https://sol.gtokentool.com/nl/batchTool/batchTransfer)** <!-- tool-cta -->

Met de bulktransfer-tool van GTokenTool stuur je vanaf **één wallet** SOL of SPL-tokens naar meerdere adressen: je vult het token in, plakt of uploadt de ontvangers met bedragen, bevestigt en ondertekent per batch. Handig voor airdrops, het uitdelen van beloningen en het verdelen van saldo over veel adressen.

De servicekosten van het platform bedragen **0.004 SOL per transactie**. Per transactie gaan er bij SOL maximaal **19** adressen mee en bij SPL-tokens maximaal **8**; bij meer adressen splitst de tool de lijst in meerdere transacties en moet je vaker ondertekenen.

## Videotutorial

{% embed url="https://youtu.be/ohBvBowS-yQ" %}

## Vereisten

1. Een Solana-wallet ([installatiehandleiding voor de Phantom-wallet](https://docs.gtokentool.com/solana/auxiliary-tutorial/phantom-wallet-installation)).
2. De SOL of SPL-tokens die je wilt versturen, plus de lijst met ontvangeradressen.
3. Genoeg SOL in de wallet: naast de servicekosten moet je ook de netwerkkosten dekken; ontvangt een nieuw adres voor het eerst SOL, dan kost dat bovendien ongeveer **0.001 SOL** aan accountrente.
4. Kies netwerk **Mainnet (Main)**. Op de schermafbeeldingen staat soms "Connect" zonder dat er echt verbinding is; maak in de praktijk verbinding en kies mainnet.

## Stappen

### 1. Open de bulktransfer en verbind je wallet

Open de pagina: [https://sol.gtokentool.com/zh-CN/batchTool/batchTransfer](https://sol.gtokentool.com/zh-CN/batchTool/batchTransfer)

Kies rechtsboven **Solana Mainnet** en klik op "Connect" om je wallet te verbinden. Zodra de verbinding staat, zie je in het bevestigingspaneel onder meer je saldo.

<figure><img src="../../.gitbook/assets/en-solliq-batch-transfer-form.png" alt="Formulier voor bulkverzending"><figcaption><p>Formulier voor bulkverzending (asset / ontvangstadressen / bevestiging)</p></figcaption></figure>

### 2. Kies het asset dat je wilt versturen

Vul bij "Asset" het mintadres van het token in; **laat je dit leeg, dan verstuur je SOL**. Na het invullen zie je het bijbehorende saldo. SPL Token-2022-tokens met een transfer fee worden ondersteund.

De pagina wijst je erop dat een nieuw adres bij de eerste SOL-ontvangst ongeveer **0.001 SOL** aan rente kost, en dat je naar een nieuw adres beter meer dan **0.002 SOL** stuurt, zodat het saldo niet te laag wordt voor later gebruik.

### 3. Vul ontvangstadressen en bedragen in

Vul het invoerveld "Ontvangstadres" regel voor regel in, in dit formaat:

```
adres,bedrag
```

Je kunt ook alleen adressen invullen en daarna op "Bedrag automatisch invullen" klikken. Mogelijkheden:

* **Bestand uploaden**: importeer een lijst met adressen of met `adres,bedrag`
* **Wissen**: maak het invoerveld leeg
* **+ Willekeurig adres**: genereer willekeurige voorbeeldadressen (gebruik bij een echte transactie altijd echte ontvangstadressen)

Het systeem verwijdert dubbele adressen en toont hoeveel unieke adressen er overblijven. Rechts in het onderdeel "Bevestigen" zie je het benodigde totaal, je saldo en het aantal adressen.

### 4. Bedragen automatisch invullen (optioneel)

Klik op "Bedrag automatisch invullen" en kies:

* **Gelijk bedrag**: elk adres krijgt hetzelfde bedrag
* **Willekeurig binnen bereik**: elk adres krijgt een willekeurig bedrag tussen minimum en maximum

<figure><img src="../../.gitbook/assets/en-solliq-batch-transfer-fill-same.png" alt="Automatisch invullen met gelijk bedrag"><figcaption><p>Bedrag automatisch invullen: gelijk bedrag</p></figcaption></figure>

<figure><img src="../../.gitbook/assets/en-solliq-batch-transfer-fill-range.png" alt="Automatisch invullen binnen bereik"><figcaption><p>Bedrag automatisch invullen: willekeurig binnen bereik</p></figcaption></figure>

### 5. Controleer en verstuur de transactie

Controleer of de samenvatting rechts klopt en klik op de verzendknop naast "Connect" (na het verbinden heet die knop "Transactie versturen"). Je wallet vraagt om bevestiging; onderteken vervolgens batch voor batch.

* SOL: maximaal 19 adressen per transactie
* SPL: maximaal 8 adressen per transactie

Zijn er meer adressen dan één transactie aankan, dan onderteken je meerdere keren. Als alles klaar is, toont de pagina het resultaat.

{% hint style="info" %}
Je privésleutel en handtekeningen blijven in de browser; het platform bewaart je privésleutel niet. Vind je dat toch spannend, gebruik dan een nieuwe wallet met een klein bedrag.
{% endhint %}

## Resultaat en aandachtspunten

* Als de pagina succes meldt en je de transactie op [Solscan](https://solscan.io) kunt terugvinden via de transactiehash of het ontvangstadres, staat die batch on-chain.
* Kosten en limieten staan in de melding onderaan de pagina (nu 0.004 SOL per transactie; SOL 19 adressen, SPL 8 adressen).
* Een nieuw ontvangstadres betaalt rente over de SOL die het ontvangt; bij een te klein bedrag kan dat adres bijna geen transacties meer versturen.

## Veelgestelde vragen

### V: Kan elk adres een ander bedrag krijgen?

**A:** Ja. Vul regel voor regel `adres,bedrag` in, of gebruik "Willekeurig binnen bereik" om automatisch verschillende bedragen te vullen.

### V: Hoe importeer ik ontvangstadressen?

**A:** Je kunt ze handmatig plakken of via "Bestand uploaden" importeren. Zowel een lijst met alleen adressen als het formaat `adres,bedrag` werkt.

### V: Adressen en saldo kloppen, waarom mislukt de transactie dan?

**A:** Meestal door een haperende node of netwerk. Wissel van node, ververs de pagina en probeer opnieuw; controleer ook of je SOL-saldo genoeg is voor de servicekosten en de netwerkkosten.

## Verbind met GTokenTool

* **Telegram-community**: [Word lid van de officiële groep](https://t.me/gtokentool)
* **Twitter (X)**: [Volg de laatste updates](https://x.com/gtokentool)
* **Officiële documentatie**: [Bekijk de GitBook-documentatie](https://docs.gtokentool.com/)
* **Open source**: [Bezoek de GitHub-repository](https://github.com/Gtokentool/docs/blob/master/SUMMARY.md)
* **Videotutorials**: [Abonneer je op het YouTube-kanaal](https://www.youtube.com/@GTokenTool)

> **Risicowaarschuwing en disclaimer**
>
> GTokenTool behoudt zich het recht voor om deze kennisgeving op elk moment en naar eigen goeddunken, om welke reden dan ook, te wijzigen, aan te passen of in te trekken, zonder voorafgaande kennisgeving.
>
> De informatie hierboven is uitsluitend bedoeld als referentie. GTokenTool doet geen aanbeveling en geeft geen garantie met betrekking tot virtuele activa, producten of promoties op dit platform. De prijzen van virtuele activa schommelen sterk; beleggen en handelen in virtuele activa brengt grote risico's met zich mee. **Beleg voorzichtig.**
