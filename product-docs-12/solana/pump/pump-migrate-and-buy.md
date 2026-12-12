---
description: "Koop eerst op de pump.fun bonding curve, migreer naar PumpSwap en koop daarna in hetzelfde Jito-bundle door uit de nieuwe pool."
---

# Pump: migreren en kopen

**[Tool openen](https://sol.gtokentool.com/nl/pump/pumpMigrationAndBuy)** <!-- tool-cta -->

“Pump: migreren en kopen” koopt eerst op de voltooide pump.fun bonding curve, zet daarna de migratie naar PumpSwap in gang en koopt in hetzelfde Jito-bundle door uit de nieuwe pool. De interne fase (bonding curve) en de externe fase (na migratie) hebben elk hun eigen wallettabel. Een gele balk vermeldt het maximumaantal adressen en wie betaalt. Zonder walletverbinding is de hoofdactie **Connect**; de knoppen “Transactieresultaat simuleren” en “Gebundeld kopen (bundled buy)” verschijnen dan niet (die woorden staan in de gele balk en de gids). Onderaan de pagina staat **0.005 SOL** aan kosten (per stuk); de gids zegt dat de servicekosten over alle wallets worden gerekend en in één keer door de eerste externe wallet worden voldaan. Het lege formulier heeft geen DEX- of PumpFun-kiezer.

## Vereisten

1. Een computer of telefoon met een geïnstalleerde Solana-wallet ([Phantom-wallet installeren](../auxiliary-tutorial/phantom-wallet-installation "relative-link")).
2. Het contractadres van een token dat al op de bonding curve staat en klaar is voor de migratie.
3. Interne en externe aankoopwallets met hun eigen aankoopbedragen; de eerste externe wallet moet de Jito-tip en de servicekosten kunnen betalen en de migratie ondertekenen.
4. **Kosten en maximum**:
   * Letterlijk uit de gele balk: intern maximaal **12** wallets; het maximum extern neemt af met het aantal interne wallets (bij 1–4 / 5–8 / 9–12 interne wallets respectievelijk **6 / 4 / 2**). De Jito-tip en de servicekosten van **0.005 SOL per wallet** worden door de **eerste externe wallet** betaald; elke wallet heeft nog steeds eigen geld nodig voor de aankoop en de netwerkkosten.
   * Letterlijk uit de gids: servicekosten **0.005 SOL × alle wallets (intern + extern, VIP 0.001)**, in één keer voldaan door de eerste externe wallet in de migratietransactie; de “Fee” onderaan de pagina is de prijs per stuk.
   * De Jito-tip is **0.0001 / 0.0003 / 0.0008** SOL.

## Stappen

### 1. De pagina “Pump: migreren en kopen” openen

Open: [https://sol.gtokentool.com/zh-CN/pump/pumpMigrationAndBuy](https://sol.gtokentool.com/zh-CN/pump/pumpMigrationAndBuy)

De paginatitel is “Pump: migreren en kopen”. Zonder verbinding zie je **Connect**.

<figure><img src="https://content.gitbook.com/content/aUD1j15UCzdjC6ftyzSr/blobs/q6ESS53AShMsxehPNxs6/pump-migrate-01-full.png" alt="Volledige pagina migreren en kopen zonder walletverbinding"><figcaption><p>Zonder verbinding: te kopen token, interne en externe wallets, versnellingstip en de uitleg in de gele balk; de hoofdactie is Connect</p></figcaption></figure>

### 2. Het te kopen token invoeren

Vul bij “01 Te kopen token” het tokenadres in. Het lege formulier op deze pagina heeft geen DEX- of PumpFun-kiezer (de tool is op Pump gericht).

<figure><img src="https://content.gitbook.com/content/aUD1j15UCzdjC6ftyzSr/blobs/SOC15a3nKVHsGhVXB84q/pump-migrate-02-token-dex.png" alt="Leeg invoerveld voor het te kopen token"><figcaption><p>Vul het token in dat je wilt migreren en kopen; er is geen DEX-keuzelijst</p></figcaption></figure>

### 3. De interne aankoopwallets instellen

Klik bij “02 Instellingen interne aankoopwallets” op “Wallets importeren” en vul het aankoopbedrag in. Lege lijst: er zijn nog geen wallets geïmporteerd, klik op “Wallets importeren” om ze toe te voegen. Je kunt ook verversen, alles verwijderen, overboeken en samenvoegen.

<figure><img src="https://content.gitbook.com/content/aUD1j15UCzdjC6ftyzSr/blobs/KK5qDgU7d32iCCQTSHF6/pump-migrate-03-inner-empty.png" alt="Lege tabel met interne aankoopwallets"><figcaption><p>Is de lijst met interne wallets leeg, importeer dan wallets en vul het aankoopbedrag in; het maximum staat in de gele balk</p></figcaption></figure>

### 4. De externe aankoopwallets instellen

Importeer bij “03 Instellingen externe aankoopwallets” op dezelfde manier wallets en vul het aankoopbedrag in. De eerste externe wallet betaalt de servicekosten en de Jito-tip en ondertekent de migratie.

{% hint style="warning" %}
Zorg dat de eerste externe wallet genoeg SOL heeft. Importeer privésleutels alleen op de officiële pagina en stuur ze nooit naar anderen.
{% endhint %}

<figure><img src="https://content.gitbook.com/content/aUD1j15UCzdjC6ftyzSr/blobs/bR9piXaiQ3FrEayj6A89/pump-migrate-04-outer-empty.png" alt="Lege tabel met externe aankoopwallets"><figcaption><p>De lijst met externe wallets; de eerste externe wallet draagt de servicekosten en de tip en start de migratie</p></figcaption></figure>

### 5. De gele balk lezen en de tip instellen

Kies bij “04 Versnellingstip” een niveau. Lees de gele uitleg helemaal (de kern, letterlijk): de interne aankopen, de migratie en de externe aankopen worden in hetzelfde Jito-bundle ondertekend en in die volgorde uitgevoerd; het hele pakket komt of samen on-chain of mislukt samen; intern maximaal 12; extern 6/4/2 afhankelijk van het aantal interne wallets; de Jito-tip en de servicekosten van 0.005 SOL per wallet worden door de eerste externe wallet betaald; “Transactieresultaat simuleren” simuleert alleen het hele pakket en verstuurt geen transacties.

<figure><img src="https://content.gitbook.com/content/aUD1j15UCzdjC6ftyzSr/blobs/x2DxS1SRfSJoWYHV1CYT/pump-migrate-05-tip.png" alt="Versnellingstip en de gele uitleg"><figcaption><p>De tipniveaus en de gele uitleg over het maximumaantal adressen en wie betaalt</p></figcaption></figure>

### 6. Na het verbinden simuleren en gebundeld kopen

Zonder verbinding is de hoofdactie van het formulier de nog niet aangeklikte **Connect**; “Transactieresultaat simuleren” en “Gebundeld kopen (bundled buy)” verschijnen dan niet. Volgens “Hoe het werkt” in de gids klik je eerst op “Transactieresultaat simuleren” om het hele pakket op mainnet te simuleren (zonder te versturen) en pas daarna, als alles klopt, op “Gebundeld kopen (bundled buy)”. Werk na het verbinden met de knoppen die daadwerkelijk op je scherm staan en bevestig in je wallet. Onderaan de pagina staan de kosten op **0.005 SOL** (per stuk).

<figure><img src="https://content.gitbook.com/content/aUD1j15UCzdjC6ftyzSr/blobs/WUJEkgLq9MaV8PWBqzL9/pump-migrate-06-actions.png" alt="Connect en de kosten zonder walletverbinding"><figcaption><p>Zonder verbinding zie je alleen Connect en de kosten van 0.005 SOL; de knoppen voor simuleren en gebundeld kopen gebruik je na het verbinden zoals de pagina ze toont</p></figcaption></figure>

## Resultaat en aandachtspunten

* Interne aankoop → migratie → externe aankoop zitten in hetzelfde bundle: alles slaagt of alles faalt.
* Het maximumaantal adressen en de betaler staan in de gele balk; de Fee onderaan is de prijs per stuk, het totaal schat je met de formule uit de gids.
* Zonder verbinding verschijnen “Transactieresultaat simuleren” en “Gebundeld kopen (bundled buy)” niet.
* Deze tutorial toont geen ondertekend of verstuurd resultaat.

## Veelgestelde vragen (FAQ)

### Q: Hoeveel wallets kunnen er intern en extern maximaal mee?

**A:** Gele balk: intern maximaal 12; extern respectievelijk 6 / 4 / 2 bij 1–4 / 5–8 / 9–12 interne wallets.

### Q: Wie betaalt de servicekosten en hoe worden ze berekend?

**A:** Gele balk: de Jito-tip en de servicekosten van 0.005 SOL per wallet worden door de eerste externe wallet betaald. Gids: 0.005 SOL × alle wallets (intern + extern, VIP 0.001), in één keer voldaan in de migratietransactie; de Fee onderaan is de prijs per stuk.

### Q: Waarom zie ik “Transactieresultaat simuleren” niet?

**A:** Zonder walletverbinding toont het formulier alleen Connect. De teksten over simuleren en gebundeld kopen staan in de gele balk en de gids; werk na het verbinden met de knoppen die de pagina toont.

### Q: Is er een DEX-keuze?

**A:** Het lege formulier heeft geen DEX- of PumpFun-kiezer.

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
