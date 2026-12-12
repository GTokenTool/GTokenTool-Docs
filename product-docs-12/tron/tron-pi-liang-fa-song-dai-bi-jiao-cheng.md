# Tokens in bulk versturen op TRON

**[Tool openen](https://tron.gtokentool.com/batchSender)** <!-- tool-cta -->

Met de bulkverzendingsfunctie van GTokenTool stuur je TRX of TRC-20-tokens van **één wallet** naar meerdere adressen: plak of upload de adressen met bedragen, controleer alles en verstuur de batch met één handtekening. Handig voor airdrops, het uitdelen van beloningen en overschrijvingen naar veel adressen.

De servicekosten van het platform zijn **30 TRX per batch**, met maximaal **200** adressen per batch. Je betaalt dus niet per adres; netwerkenergie komt daar bovenop. TRX en elk TRC-20-token doorlopen dezelfde stappen.

## Videotutorial

{% embed url="https://youtu.be/DQ1YmRUB7MM" %}

## Vereisten

1. TronLink, of een andere browserextensie die een Tron-object injecteert.
2. De TRX of TRC-20-tokens die je wilt versturen, plus de ontvangerslijst; die lijst heeft maar twee kolommen nodig: adres en bedrag.
3. Genoeg TRX in je wallet: 30 TRX servicekosten per batch, plus netwerkenergie. Een lijst met meer dan 200 adressen wordt in meerdere batches geknipt.
4. Netwerk «Mainnet». Het contract voor bulkverzending staat alleen op mainnet; op testnet is deze functie uitgeschakeld.

## Stappen

### 1. Open bulkverzending en verbind je wallet

Open de pagina: [https://tron.gtokentool.com/batchSender](https://tron.gtokentool.com/batchSender)

Klik rechtsboven op «Wallet verbinden» en geef TronLink toestemming; laat het netwerk op «Mainnet» staan.

<figure><img src="../.gitbook/assets/en-tron2-batch-connect.png" alt="Wallet verbinden"><figcaption><p>Controleer rechtsboven het netwerk en verbind je wallet</p></figcaption></figure>

### 2. Kies het asset dat je wilt airdroppen

* **Tokenadres leeg laten**: je verstuurt de native munt TRX.
* **TRC-20-contractadres invullen**: je verstuurt dat token. Bij de eerste keer geef je het batchcontract eerst goedkeuring voor het totaal van deze batch; daarna boekt één aanroep jouw bedrag per adres af. Je hoeft dus niet per adres te ondertekenen.

<figure><img src="../.gitbook/assets/en-tron2-batch-asset.png" alt="Airdrop-asset kiezen"><figcaption><p>Leeg laten voor TRX, contractadres invullen voor TRC-20</p></figcaption></figure>

### 3. Bereid de ontvangerslijst voor

Dat kan op twee manieren:

* Direct in het invoerveld plakken, één adres per regel.
* Een CSV-, TXT- of XLSX-bestand uploaden. De tabel heeft maar twee kolommen nodig: adres en bedrag. Het oude `.xls`-formaat wordt niet ondersteund; sla het bestand op als `.xlsx` of CSV.

Op de pagina kun je een sjabloon voor de lijst downloaden. Dubbele adressen worden vóór het berekenen van het totaal samengevoegd tot één betaling en op de pagina getoond.

<figure><img src="../.gitbook/assets/en-tron2-batch-address.png" alt="Ontvangerslijst voorbereiden"><figcaption><p>Plak de lijst of upload een CSV / TXT / XLSX</p></figcaption></figure>

### 4. Stel de bedragen in

Zodra de lijst klaar is, stel je de bedragen in. Ook hier zijn er twee manieren:

* **Vast bedrag**: alle adressen krijgen hetzelfde bedrag; voer het in en klik op «Op alles toepassen».
* **Willekeurig binnen een bereik**: geef een minimum en een maximum op; per regel wordt willekeurig verdeeld, met maximaal 6 decimalen.

Het bedrag moet passen bij het aantal decimalen van het token.

<figure><img src="../.gitbook/assets/en-tron2-batch-amount.png" alt="Bedragen instellen"><figcaption><p>Eén vast bedrag of willekeurig binnen een bereik</p></figcaption></figure>

### 5. Controleer de preview en de kosten

In «Koppelingsvoorbeeld» staat elke regel met adres en bedrag naast elkaar, zodat je vóór het versturen regel voor regel kunt controleren.

De kosten bestaan uit twee delen:

* **Servicekosten**: maximaal 200 adressen per batch, vast 30 TRX.
* **Netwerkenergie**: per regel geschat met een dry-run op de keten; zijn er geen gegevens, dan rekent de tool met 32.000 energie als ondergrens, plus 10% marge.

Een lijst met meer dan 200 adressen wordt automatisch in opeenvolgende batches geknipt; elke batch kost 30 TRX.

<figure><img src="../.gitbook/assets/en-tron2-batch-fee.png" alt="Preview en kosten controleren"><figcaption><p>Controleer het koppelingsoverzicht en de kosten en klik op «Airdrop starten»</p></figcaption></figure>

### 6. Onderteken en verstuur

Voor één lijst hoef je maar één keer te bevestigen. Klik op «Airdrop starten» en bevestig in het TronLink-venster. Rechtsonder op de pagina zie je de voortgang en de transactiestatus; na afloop kun je het resultaat per regel controleren.

{% hint style="info" %}
Bij TRC-20 geef je alleen het totaal van deze batch goedkeuring aan het batchcontract; de rest van je saldo blijft ongemoeid.
{% endhint %}

## Resultaat en belangrijke opmerkingen

* De pagina meldt dat het gelukt is, en je controleert de batch op [TronScan](https://tronscan.org) via de transactiehash of het ontvangstadres; daarmee staat de batch on-chain.
* Maximaal 200 adressen per batch; een langere lijst wordt in meerdere batches geknipt en elke batch kost 30 TRX.
* Dubbele adressen worden vóór het berekenen van het totaal samengevoegd, zodat niemand twee keer betaald krijgt.
* Bulkverzending werkt alleen op mainnet; op testnet is deze functie niet beschikbaar.
* Netwerkenergie wordt met een dry-run geschat; het werkelijke verbruik zie je on-chain.

## Veelgestelde vragen

### Q: Betaal ik per adres bij bulkverzending?

**A:** Nee. Eén batch van maximaal 200 adressen kost 30 TRX, plus de netwerkenergie van die batch. Een volgende batch kost opnieuw 30 TRX.

### Q: Wat gebeurt er met dubbele adressen in de lijst?

**A:** Die worden vóór het berekenen van het totaal samengevoegd tot één betaling, en het resultaat daarvan staat op de pagina.

### Q: Naar hoeveel adressen kan ik in één keer versturen?

**A:** 200 per batch. Een langere lijst wordt automatisch in opeenvolgende batches geknipt, elk met 30 TRX.

### Q: Waarom werkt bulkverzending niet op testnet?

**A:** Het batchcontract is alleen op mainnet gedeployed en geconfigureerd; op testnet staat deze functie uit.

### Q: Moet ik mijn privésleutel aan het platform geven?

**A:** Nee. Na het verbinden ondertekent je eigen wallet de transacties; het platform bewaart geen privésleutels.

## Verbind met GTokenTool

* **Telegram-community**: [Word lid van de officiële groep](https://t.me/gtokentool)
* **Twitter (X)**: [Volg ons voor de laatste updates](https://x.com/gtokentool)
* **Officiële documentatie**: [Bekijk de GitBook-docs](https://docs.gtokentool.com/)
* **Open source**: [Ga naar de GitHub-repository](https://github.com/Gtokentool/docs/blob/master/SUMMARY.md)
* **Videotutorials**: [Abonneer je op het YouTube-kanaal](https://www.youtube.com/@GTokenTool)

> Risicowaarschuwing en disclaimer
>
> GTokenTool behoudt zich het recht voor deze aankondiging op elk moment en om welke reden dan ook te wijzigen, aan te passen of in te trekken, zonder voorafgaande kennisgeving.
>
> Bovenstaande informatie is uitsluitend bedoeld als referentie. GTokenTool doet geen aanbeveling en geeft geen garantie met betrekking tot virtuele assets, producten of promoties op dit platform. De prijzen van virtuele assets schommelen sterk; beleggen en handelen in virtuele assets brengt grote risico's met zich mee. **Beleg voorzichtig.**
