---
description: >-
  Solana batchtransfer: één keer ondertekenen om SOL of SPL-tokens naar meerdere
  adressen te sturen.
icon: list
---

# Solana batchtransfer-handleiding

De batchtransfer-tool van GTokenTool stuurt SOL of SPL-tokens vanaf **één wallet** naar veel adressen: vul het token in, plak of upload ontvangers en bedragen, bevestig en onderteken in batches. Handig voor airdrops, beloningen en multi-wallet funding.

Platformkosten: **0,004 SOL per transactie**. SOL max. **19** adressen/tx; SPL max. **8**. Langere lijsten worden gesplitst en vragen meerdere handtekeningen.

## Videohandleiding

{% embed url="https://youtu.be/ohBvBowS-yQ" %}

## Voorbereiding

1. Een Solana-wallet ([Phantom-wallet installatiegids](https://docs.gtokentool.com/solana/auxiliary-tutorial/phantom-wallet-installation)).
2. De te versturen SOL of SPL-tokens plus de ontvangerslijst.
3. Houd genoeg SOL: servicekosten en netwerkkosten; nieuwe adressen die SOL ontvangen hebben ook ongeveer **0,001 SOL** rent nodig.
4. Kies netwerk **Mainnet (Main)**. Demo-screenshots kunnen 「Connect」 tonen zonder echte verbinding — verbind je wallet en gebruik mainnet.

## Stappen

### 1. Open batchtransfer en verbind je wallet

Open: [https://sol.gtokentool.com/nl/batchTool/batchTransfer](https://sol.gtokentool.com/nl/batchTool/batchTransfer)

Rechtsboven kies je **Solana Mainnet** en klik je op 「Connect」. Na verbinding toont het bevestigingspaneel saldi.

<figure><img src="../../.gitbook/assets/01-batch-transfer-form.png" alt="Batchtransferformulier (asset / ontvangers / bevestiging)"><figcaption><p>Batchtransferformulier (asset / ontvangers / bevestiging)</p></figcaption></figure>

### 2. Kies het te versturen asset

Plak in 「Asset overboeken」 het token-Mint-adres; **Laat leeg om SOL te sturen**. Daarna verschijnt het saldo. SPL Token-2022 fee-tokens worden ondersteund.

Een nieuw adres dat voor het eerst SOL ontvangt heeft \~**0,001 SOL** rent nodig; stuur naar een nieuw adres bij voorkeur meer dan **0,002 SOL**.

### 3. Voer ontvangers en bedragen in

In de editor 「Ontvanger」, één regel per ontvanger:

```
adres,bedrag
```

Je kunt ook alleen adressen plakken en op 「Bedrag automatisch invullen」 klikken.

* **Bestand uploaden**: importeer adressen of `adres,bedrag`-lijsten
* **Wissen**: editor legen
* **+ Willekeurig adres**: genereer willekeurige voorbeeldadressen (vervang ze vóór echte verzending)

Duplicaten worden verwijderd en 「Wallets in totaal」 wordt getoond. Rechts vat 「Bevestigen」 totaal, saldo en aantal adressen samen.

### 4. Bedragen automatisch invullen (optioneel)

Klik 「Bedrag automatisch invullen」 en kies:

* **Hetzelfde bedrag voor iedereen**: hetzelfde bedrag voor elk adres
* **Willekeurig binnen bereik**: een willekeurig bedrag tussen min en max per adres

<figure><img src="../../.gitbook/assets/01-batch-transfer-autofill-modal.png" alt="Automatisch invullen: gelijk bedrag"><figcaption><p>Automatisch invullen: gelijk bedrag</p></figcaption></figure>

<figure><img src="../../.gitbook/assets/01-batch-transfer-autofill-random-range.png" alt="Automatisch invullen: willekeurig in bereik"><figcaption><p>Automatisch invullen: willekeurig in bereik</p></figcaption></figure>

### 5. Controleer en verstuur

Controleer de samenvatting rechts en klik op de verzendknop naast 「Connect」. Keur elke batch in de wallet goed.

* SOL: max. 19 adressen per transactie
* SPL: max. 8 adressen per transactie

Boven de limiet meerdere keren ondertekenen. Daarna toont de pagina het resultaat.

{% hint style="info" %}
Private keys en handtekeningen blijven in de browser; het platform bewaart je private key niet. Twijfel je, gebruik dan een nieuwe wallet met klein saldo.
{% endhint %}

## Resultaten & aandachtspunten

* Succes op de pagina plus check op [Solscan](https://solscan.io) (hash of ontvanger) betekent dat de batch on-chain is.
* Kosten en limieten volgen de voettekst (nu 0,004 SOL/tx; SOL 19, SPL 8).
* Nieuwe SOL-ontvangers betalen rent; te kleine bedragen kunnen het adres later bijna onbruikbaar maken.

## Veelgestelde vragen

### V: Kan elk adres een ander bedrag krijgen?

**A:** Ja. Vul per regel `adres,bedrag` in of gebruik 「Willekeurig binnen bereik」.

### V: Hoe importeer ik ontvangers?

**A:** Plak handmatig of upload een bestand. Adreslijsten en `adres,bedrag` worden ondersteund.

### V: Adres en saldo kloppen — waarom mislukt het?

**A:** Vaak node/netwerk. Wissel van RPC, vernieuw en probeer opnieuw; check SOL voor service- en netwerkkosten.

## Verbinden met GTokenTool

* **Telegram**: [Word lid van de officiële groep](https://t.me/gtokentool)
* **Twitter (X)**: [Volg updates](https://x.com/gtokentool)
* **Docs**: [GitBook-documentatie](https://docs.gtokentool.com/)
* **GitHub**: [GitHub-repo](https://github.com/Gtokentool/docs/blob/master/SUMMARY.md)
* **YouTube**: [Abonneer op YouTube](https://www.youtube.com/@GTokenTool)

> **Risicowaarschuwing en disclaimer**
>
> GTokenTool mag deze kennisgeving op elk moment zonder voorafgaande kennisgeving wijzigen of intrekken.
>
> Informatie alleen ter referentie. GTokenTool beveelt geen virtuele assets, producten of acties aan en geeft geen garantie. Prijzen zijn zeer volatiel en het risico is groot. **Investeer voorzichtig.**
