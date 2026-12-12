---
description: "Dezelfde tool Kopen met nieuwe adressen, maar met “Na aankoop terug naar de hoofdwallet” uit, zodat de tokens op de nieuwe adressen blijven en het aantal houderadressen stijgt."
---

# Pump: kopen met nieuwe adressen (↑Holders)

**[Tool openen](https://sol.gtokentool.com/nl/pump/pumpMakerBuyers)** <!-- tool-cta -->

Deze pagina legt uit hoe je de tool gebruikt met “Na aankoop terug naar de hoofdwallet” **uit**: de gekochte tokens blijven op de nieuwe adressen staan, wat de handelsactiviteit en het aantal aankopen door afzonderlijke adressen verhoogt én het aantal houderadressen laat groeien. De variant met samenvoegen aan (standaard ON) staat in Pump: kopen met nieuwe adressen (↑Makers). Open [Kopen met nieuwe adressen](https://sol.gtokentool.com/zh-CN/pump/pumpMakerBuyers). Onderaan de pagina staan de kosten op **0.001 SOL**; de gids noemt **0.001 SOL per nieuwe wallet** aan servicekosten.

## Vereisten

1. Een computer of telefoon met een geïnstalleerde Solana-wallet ([Phantom-wallet installeren](../auxiliary-tutorial/phantom-wallet-installation "relative-link")).
2. De privésleutel van de financieringswallet (alleen invullen op de officiële pagina).
3. Het contractadres van het token dat je wilt kopen.
4. De financieringswallet moet genoeg hebben voor de financieringsbuffer, de aankoopbedragen, de tip, de servicekosten en de netwerkkosten; met samenvoegen uit reserveert het systeem bovendien wat SOL op de nieuwe adressen.
5. **Kosten**: **0.001 SOL**; volgens de gids “servicekosten 0.001 SOL per nieuwe wallet”. De Jito-tip is **0.0001 / 0.0003 / 0.0008** SOL.

## Stappen

### 1. Kopen met nieuwe adressen openen

Open: [https://sol.gtokentool.com/zh-CN/pump/pumpMakerBuyers](https://sol.gtokentool.com/zh-CN/pump/pumpMakerBuyers)

De paginatitel is “Kopen met nieuwe adressen”. Zet “Na aankoop terug naar de hoofdwallet” uit en je zit in de situatie die deze pagina beschrijft.

<figure><img src="https://content.gitbook.com/content/aUD1j15UCzdjC6ftyzSr/blobs/m47Sohms1gaeBwdw671p/pump-holders-01-full.png" alt="Volledige pagina Kopen met nieuwe adressen (samenvoegen uit)"><figcaption><p>Hier staat “Na aankoop terug naar de hoofdwallet” uit, dus de tokens blijven op de nieuwe adressen</p></figcaption></figure>

### 2. Het token en de DEX kiezen

Vul bij “01 Te kopen token” het tokenadres in; de DEX staat standaard op **Pump**. Deze velden veranderen niet mee met de samenvoegschakelaar.

<figure><img src="https://content.gitbook.com/content/aUD1j15UCzdjC6ftyzSr/blobs/nSB45G8xdPzbcFWhNYYq/pump-holders-02-token-dex.png" alt="Te kopen token en DEX"><figcaption><p>Vul het te kopen token in; de DEX staat op Pump</p></figcaption></figure>

### 3. De financieringswallet invullen

Vul bij “02 Wallet” de “Privésleutel” in; met “Saldo verversen” kun je het controleren.

{% hint style="warning" %}
Vul je privésleutel alleen op de officiële pagina in. Met samenvoegen uit houden de nieuwe adressen tokens en gereserveerde SOL vast, dus bewaar de spreadsheet die de eerste klik op “Starten” mogelijk downloadt extra goed.
{% endhint %}

<figure><img src="https://content.gitbook.com/content/aUD1j15UCzdjC6ftyzSr/blobs/DEx7WLKPTLKO5IcdOIp0/pump-holders-03-payer-empty.png" alt="Leeg invoerveld voor de financieringswallet"><figcaption><p>Invoerveld voor de privésleutel van de financieringswallet; leeg staan adres en saldo op --</p></figcaption></figure>

### 4. Samenvoegen uitzetten en de parameters instellen

Stel bij “03 Aankoopparameters” het aantal adressen en het aankoopbedrag in en zet “Na aankoop terug naar de hoofdwallet” **uit**. De uitleg bij deze stand (letterlijk): de gekochte tokens blijven op de nieuwe adressen staan, wat de handelsactiviteit en het aantal aankopen door afzonderlijke adressen verhoogt en tegelijk het aantal houderadressen laat groeien; het systeem reserveert wat SOL voor latere transacties of samenvoegen. Kies ook een Jito-tip.

<figure><img src="https://content.gitbook.com/content/aUD1j15UCzdjC6ftyzSr/blobs/oA8UZJeumhgIASGN5qC9/pump-holders-04-params.png" alt="Aankoopparameters met samenvoegen uit"><figcaption><p>“Na aankoop terug naar de hoofdwallet” staat uit; controleer het aankoopbedrag en de Jito-tip</p></figcaption></figure>

### 5. Met “Starten” genereren en de transactie bevestigen

In de huidige versie is er **geen** knop “Wallets genereren”. Het equivalent is de nog niet aangeklikte “Starten”. De toelichting (letterlijk): de eerste klik genereert nieuwe wallets en downloadt een spreadsheet; pas na een tweede klik en bevestiging begint het handelen. Kosten **0.001 SOL**.

De FAQ op de pagina zegt daarnaast: wordt de privésleutel van nieuwe wallets opgeslagen? Nee. Nieuwe wallets worden direct op de pagina aangemaakt en het log toont alleen adressen en hashes; er wordt geen privésleutelbestand geëxporteerd. De uitleg naast de knop zegt wel dat de eerste klik een spreadsheet downloadt.

<figure><img src="https://content.gitbook.com/content/aUD1j15UCzdjC6ftyzSr/blobs/nDmjM8CZvI6D57fHuSVg/pump-holders-05-generate-btn.png" alt="De nog niet aangeklikte startknop en de uitleg over de download"><figcaption><p>De nog niet aangeklikte “Starten” met de uitleg “de eerste klik genereert nieuwe wallets en downloadt een spreadsheet”; in deze tutorial is de knop niet aangeklikt</p></figcaption></figure>

## Resultaat en aandachtspunten

* Het verschil met de Makers-tutorial zit in de schakelaar “Na aankoop terug naar de hoofdwallet”.
* Samenvoegen uit verhoogt het aantal houderadressen; de nieuwe adressen houden wat SOL voor latere transacties of samenvoegen.
* De FAQ op de pagina zegt dat er geen privésleutelbestand wordt geëxporteerd, de knopuitleg zegt dat de eerste klik een spreadsheet downloadt; bewaar je lokale downloads zelf goed.

## Veelgestelde vragen (FAQ)

### Q: Wat is het verschil met de Makers-tutorial?

**A:** Alleen de samenvoegschakelaar: bij Makers staat die aan (tokens terug naar de hoofdwallet), op deze pagina uit (tokens blijven op de nieuwe adressen). Kosten, DEX en de werking van de startknop zijn gelijk. Zie de Makers-tutorial voor details.

### Q: Is er een knop “Wallets genereren”?

**A:** Nee. Gebruik “Starten”: de eerste klik genereert de wallets en downloadt een spreadsheet, de tweede klik bevestigt en start het handelen.

### Q: Worden de privésleutels nu wel of niet geëxporteerd?

**A:** De FAQ zegt dat er geen privésleutelbestand wordt geëxporteerd; de knopuitleg zegt dat de eerste klik een spreadsheet downloadt. Bewaar gedownloade bestanden zelf goed.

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
