---
description: "De meest uitgebreide installatiehandleiding voor de TronLink-wallet"
---

# TronLink-wallet installeren

TronLink heet in China ook wel «Bobao Wallet». Het is een digitale wallet voor het TRON-netwerk waarmee je je assets veilig bewaart. TronLink werkt met geavanceerde beveiligingsmaatregelen om je digitale bezittingen te beschermen tegen ongeoorloofde toegang, verwerkt transacties snel en betrouwbaar en ondersteunt meerdere soorten assets: naast TRX ook TRC10- en TRC20-tokens.

TronLink-wallet:

* gedecentraliseerde self-custody wallet: veilig, transparant en stabiel
* volledige ondersteuning voor het TRON-netwerk, met diepe integratie van staking
* de extensie ondersteunt ook EVM-netwerken (Ethereum, BSC en BTTC)
* geschikt voor alle Web3-scenario's: verbind eenvoudig een dApp en doe on-chain interacties

## 1. De TronLink-extensie installeren

TronLink is er als app en als browserextensie. De app download je gewoon in de appstore; hieronder leggen we uit hoe je de extensie installeert.

Open de officiële website van TronLink: [https://www.tronlink.org/cn/](https://www.tronlink.org/cn/) en klik op het Chrome-pictogram; je komt dan op de pagina waar je de extensie installeert.

<figure><img src="../.gitbook/assets/en-tron2-tronlink-site.png" alt=""><figcaption><p>Klik op het Chrome-pictogram</p></figcaption></figure>

Of ga rechtstreeks naar de installatiepagina van de extensie:

[https://chromewebstore.google.com/detail/tronlink/ibnejdfjmmkpcnlpebklmnkoeoihofec?utm\_source=ext\_app\_menu](https://chromewebstore.google.com/detail/tronlink/ibnejdfjmmkpcnlpebklmnkoeoihofec?utm_source=ext_app_menu) en klik daar op Add To Chrome.

<figure><img src="../.gitbook/assets/en-tron2-tronlink-store.png" alt=""><figcaption><p>Toevoegen aan Chrome</p></figcaption></figure>

Klik in het venster dat verschijnt op Extensie toevoegen.

<figure><img src="../.gitbook/assets/3 (9).png" alt=""><figcaption><p>Klik op Extensie toevoegen</p></figcaption></figure>

Na een paar seconden is de extensie geïnstalleerd. Rechtsboven in Chrome vind je de TronLink-wallet terug.

<figure><img src="../.gitbook/assets/4 (7).png" alt="" width="414"><figcaption><p>TronLink-wallet</p></figcaption></figure>

## 2. Een TRON-wallet aanmaken

Eén ding om op te letten: als je de TronLink-extensie opent, kun je de interfacetaal kiezen. Neem de taal waarin je je het prettigst voelt, dan werkt het een stuk makkelijker.

<figure><img src="../.gitbook/assets/5 (7).png" alt=""><figcaption><p>Taal wisselen</p></figcaption></figure>

### 1. Een TRON-wallet aanmaken

Open de extensie en klik op Create Wallet. Je komt op de voorwaardenpagina; klik op Akkoord, stel een naam en wachtwoord voor de wallet in (het wachtwoord moet complex genoeg zijn: hoofdletters, kleine letters en cijfers) en klik op Create Wallet. Daarmee is je wallet aangemaakt.

<figure><img src="../.gitbook/assets/6 (6).png" alt=""><figcaption></figcaption></figure>

Nu maak je een back-up van de herstelzin, zodat je de wallet niet kwijt bent als er iets misgaat. Klik op Back Up Wallet, voer je wachtwoord in en klik op Start Backup om verder te gaan.

<figure><img src="../.gitbook/assets/7 (3).png" alt=""><figcaption><p>Back-up van de wallet</p></figcaption></figure>

De wallet vraagt je de herstelzin te bekijken en te kopiëren.

<figure><img src="../.gitbook/assets/8 (2).png" alt=""><figcaption><p>Herstelzin kopiëren</p></figcaption></figure>

Daarna moet je de herstelzin verifiëren.

<figure><img src="../.gitbook/assets/9 (2).png" alt=""><figcaption><p>Drie keer invoeren ter controle</p></figcaption></figure>

Na drie keer bevestigen gaat de wallet ervan uit dat je de herstelzin echt hebt opgeslagen en is de verificatie klaar.

Je komt nu op de startpagina van de wallet:

<figure><img src="../.gitbook/assets/10 (1).png" alt="" width="449"><figcaption><p>TRON-wallet in TronLink</p></figcaption></figure>

### 2. Een TRON-wallet importeren

Kies Import Wallet.

<figure><img src="../.gitbook/assets/11 (38).png" alt="" width="458"><figcaption></figcaption></figure>

Je komt op de voorwaardenpagina. Scrol naar beneden, bevestig dat je akkoord gaat en voer de herstelzin of privésleutel van de wallet in; daarna stel je een naam en wachtwoord in.

<figure><img src="../.gitbook/assets/12 (3).png" alt=""><figcaption></figcaption></figure>

Klik op Volgende en vink de netwerken aan die je wilt gebruiken. TronLink werkt niet alleen op TRON, maar ook op EVM-ketens zoals Ethereum en BSC, dus je kiest zelf welke ketens je toevoegt.

<figure><img src="../.gitbook/assets/13 (1).png" alt=""><figcaption></figcaption></figure>

In dit voorbeeld kiezen we TRON. Na het importeren kom je op de startpagina van de wallet.

<figure><img src="../.gitbook/assets/10 (1).png" alt="" width="449"><figcaption></figcaption></figure>

## 3. Veelgestelde vragen

### 1. Kosten

TRON heeft een eigen resourcemodel: energie en bandbreedte. Dit zijn de twee systeemresources van het netwerk. Bandbreedte is de eenheid voor de omvang in bytes van een transactie die in de blockchain-database wordt opgeslagen: hoe groter de transactie, hoe meer bandbreedte hij gebruikt. Energie is de eenheid voor de rekenkracht die de TVM-virtual machine nodig heeft om een bepaalde actie op TRON uit te voeren. Omdat smart contracts rekenkracht nodig hebben, kost elke smart-contracttransactie geld.

### 2. Bandbreedte

Elke transactie kost bandbreedte. Transacties gaan als byte-array over het netwerk en worden zo opgeslagen; één byte kost één eenheid bandbreedte, dus het verbruik van een transactie is gelijk aan het aantal bytes. Is er te weinig bandbreedte beschikbaar, dan wordt TRX verbrand om de bandbreedtekosten te betalen. Op dit moment kost één eenheid bandbreedte 0.001 TRX.

### 3. Energie

Bij het uitvoeren van een smart contract kost elke instructie energie, dus een complexer contract verbruikt meer energie dan een eenvoudig contract. Tijdens de uitvoering wordt per instructie energie berekend en afgeschreven. Is het beschikbare saldo aan energie te laag, dan wordt TRX verbrand om de energiekosten te betalen. Op dit moment kost één eenheid energie 0.00028 TRX.

### Verbind met GTokenTool <a href="#lian-jie-gtokentool" id="lian-jie-gtokentool"></a>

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
