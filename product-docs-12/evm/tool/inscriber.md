---
description: "Zet tekst of hexadecimale data in de calldata van een transactie, met één wallet of in bulk met meerdere wallets."
---

# EVM-inscriptie: een string in de transactiedata zetten

**[Tool openen](https://www.gtokentool.com/nl/tool/inscriber?chainId=56)** <!-- tool-cta -->

Een inscriptie roept geen mint-contract aan, maar zet een stuk UTF-8-tekst of hexadecimale data ongewijzigd in de calldata van een transactie die je naar je eigen wallet stuurt, met 0 native munt erbij. Een geslaagde transactie betekent alleen dat de data op de keten staat; of de inscriptie geldig is, bepaalt de indexer van het bijbehorende protocol.

## Vereisten

1. Open de inscriptietool: [https://www.gtokentool.com/tool/inscriber?chainId=56](https://www.gtokentool.com/tool/inscriber?chainId=56) en zet de balk bovenin op het netwerk waar de data naartoe moet.
2. Bepaal wat je wilt wegschrijven: gewone tekst, JSON in BSC-20-stijl of direct hexadecimale calldata. Het maximum is 64 KB per inscriptie; hoe langer de inhoud, hoe meer gas het kost.
3. Voor één wallet verbind je gewoon je wallet; voor bulk met meerdere wallets importeer of genereer je eerst wallets in de lokale walletkluis. De kosten bestaan alleen uit gas op de keten; er zijn geen servicekosten.

## Stappen

### 1. Kies een sjabloon of typ de inhoud zelf

Rechtsboven in de kaart «Inscriptiedata» schakel je tussen `Tekstmodus` en `Hex`; in `Inscriptiesjabloon` kies je «Algemene tekst · Raw», «BSC-20 Mint-sjabloon» of «Aangepaste JSON». Met `Sjabloon invullen` komt de inhoud in het tekstvak, waarna je hem naar wens aanpast. Onder het vak zie je live het aantal bytes, bijvoorbeeld `59 bytes · max. 64 KB per inscriptie`.

<figure><img src="../../.gitbook/assets/en-tool-ins-data.png" alt=""><figcaption><p>Vul een sjabloon in of typ zelf; eronder zie je het aantal bytes</p></figcaption></figure>

De pagina codeert precies zoals UTF-8 het voorschrijft: de volgorde in de JSON wordt niet aangepast en er worden geen tekens toegevoegd. Wat je ziet, is wat er op de keten komt.

### 2. Controleer het transactievoorbeeld

Rechts zet «Transactievoorbeeld» alle belangrijke informatie van vóór het ondertekenen op een rij: de verzendende wallet, het ontvangstadres (je eigen wallet), het meegegeven bedrag `0 BNB`, het walletsaldo, de verwachte gas en het gasverbruik, en tot slot de uiteindelijke calldata en de hash van de inhoud.

<figure><img src="../../.gitbook/assets/en-tool-ins-preview.png" alt=""><figcaption><p>Controleer de uiteindelijke calldata en de verwachte gas vóór het ondertekenen</p></figcaption></figure>

Met `Kopiëren` rechtsboven in de calldata bewaar je een kopie voor je administratie; de hash van de inhoud moet overeenkomen met de data die je elders hebt gecontroleerd.

### 3. Open indien nodig de geavanceerde instellingen

In «Geavanceerde instellingen» kun je `Gas Price (Gwei)` invullen (leeg laten betekent automatisch), `Gas Limit` (leeg laten betekent automatisch schatten), `Aantal uitvoeringen` (1–50 per wallet) en de minimale en maximale vertraging in seconden. In de bulkmodus kun je ook `Aantal wallets tegelijk` kiezen (1 tot 5; 1 is standaard en betekent na elkaar).

<figure><img src="../../.gitbook/assets/en-tool-ins-advanced.png" alt=""><figcaption><p>Geavanceerd: gas, aantal uitvoeringen, vertraging en parallelle wallets</p></figcaption></figure>

### 4. Controleren en inscriberen

Klik op `Controleren en inscriberen`; er opent een venster «Inscriptietransactie bevestigen» met de wallet, de keten, het ontvangstadres, het meegegeven bedrag, de grootte van de data en de volledige data die wordt weggeschreven. Klopt alles, klik dan op `Ondertekenen en versturen` en bevestig in je wallet.

<figure><img src="../../.gitbook/assets/en-tool-ins-confirm.png" alt=""><figcaption><p>Het bevestigingsvenster toont wallet, keten, datagrootte en de volledige inhoud</p></figcaption></figure>

## Resultaat en belangrijke opmerkingen

* Zodra de transactie is bevestigd, staat de data in de calldata van die transactie; de «Lokale uitvoeringsgeschiedenis» bewaart de hash en de status, en met `Geschiedenis kopiëren` exporteer je die om te controleren.
* Een geslaagde inscriptie is niet hetzelfde als een geslaagde mint. Of de ticker voor het eerst voorkomt, en wat de totale voorraad en de saldo's van houders zijn, berekent de indexer van het protocol; de pagina doet niet alsof ze dat zelf weet.
* Bij dezelfde wallet wordt eerst de pending nonce gelezen en daarna broadcast met nonce + 1, en pas als alles verzonden is wordt op de receipts gewacht. Is er in dezelfde browser een ander tabblad aan het inscriberen, dan houdt de pagina de tweede uitvoering tegen.
* In de bulkmodus ondertekent elke wallet uit de versleutelde kluis op je eigen apparaat; privésleutels worden niet geüpload. Met «Doorgaan met andere wallets na een fout» sla je een mislukte wallet over en ga je verder.
* Inhoud die eenmaal op de keten staat, kun je niet meer wijzigen; vergelijk de calldata en de hash daarom vóór je verstuurt.

## Veelgestelde vragen (FAQ)

### Q: Waarom is het ontvangstadres «mijn eigen wallet»?

**A:** Dit soort inscripties heeft geen mint-contract; de data zelf is de inhoud van de transactie. Een transactie naar jezelf bevat geen overboeking en zet alleen de calldata op de keten.

### Q: Moet ik een contractadres invullen?

**A:** Nee. De tool bouwt een gewone EVM-transactie, dus je hebt alleen inhoud, een wallet en een netwerk nodig.

### Q: Moet ik bij bulk met meerdere wallets elke wallet apart bevestigen?

**A:** Nee. In de bulkmodus ondertekenen de wallets uit de kluis lokaal en worden de transacties na elkaar (of met het gekozen aantal tegelijk) verstuurd; de privésleutels blijven lokaal en worden niet geüpload.

### Q: Hoeveel kan er maximaal in één inscriptie?

**A:** 64 KB per inscriptie. Grotere inhoud betekent meer calldata en hogere gas; ga je over de limiet, dan meldt de pagina dat direct onder het invoerveld.

## Verbind met GTokenTool

* **Telegram-community**: [Word lid van de officiële groep](https://t.me/gtokentool)
* **Twitter (X)**: [Volg ons voor de laatste updates](https://x.com/gtokentool)
* **Officiële documentatie**: [Bekijk de GitBook-docs](https://docs.gtokentool.com/)
* **Open source**: [Ga naar de GitHub-repository](https://github.com/GTokenTool/GTokenTool-Docs)
* **Videotutorials**: [Abonneer je op het YouTube-kanaal](https://www.youtube.com/@GTokenTool)

> **Risicowaarschuwing en disclaimer**
>
> GTokenTool behoudt zich het recht voor deze aankondiging op elk moment en om welke reden dan ook te wijzigen, aan te passen of in te trekken, zonder voorafgaande kennisgeving.
>
> Bovenstaande informatie is uitsluitend bedoeld als referentie. GTokenTool doet geen aanbeveling en geeft geen garantie met betrekking tot virtuele assets, producten of promoties op dit platform. De prijzen van virtuele assets schommelen sterk; beleggen en handelen in virtuele assets brengt grote risico's met zich mee. **Beleg voorzichtig.**
