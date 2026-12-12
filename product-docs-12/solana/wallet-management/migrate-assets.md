---
description: "Verplaats tokens uit je huidige wallet of uit geïmporteerde wallets naar een doeladres; servicekosten circa 0.001 SOL per wallet."
---

# Solana: assets migreren

**[Tool openen](https://sol.gtokentool.com/nl/walletManagement/migrateAssets)** <!-- tool-cta -->

Met de tool **walletassets migreren** van GTokenTool breng je tokens uit een bronwallet over naar een ontvangstadres. Je kunt werken met **één wallet** (de wallet die nu verbonden is) of met **meerdere wallets** (importeren en dan in bulk migreren). Handig bij een walletwissel, bij het verzamelen van saldo of om risico's te scheiden.

Het platform rekent, zoals de pagina tijdelijk toont, **ongeveer 0.001 SOL per wallet** (de toelichting spreekt van 0.001 SOL per tokenaccount dat je overboekt; de pagina schat 0.001 SOL per wallet). Heeft de ontvanger nog geen tokenaccount, dan betaalt de verzender daarbovenop ongeveer **0.00204 SOL** rente per account. Deze tool **sluit geen lege tokenaccounts** en **geeft geen rente terug**.

## Vereisten

1. Een Solana-wallet ([installatiehandleiding voor de Phantom-wallet](https://docs.gtokentool.com/solana/auxiliary-tutorial/phantom-wallet-installation)).
2. Genoeg SOL in de bronwallet: voor de servicekosten, de netwerkkosten en de rente voor nieuwe tokenaccounts bij de ontvanger.
3. Het juiste ontvangstadres (controleer het meerdere keren; een transactie on-chain is onomkeerbaar).
4. Kies netwerk **Solana Mainnet**. Op de schermafbeeldingen staat soms "Connect" zonder echte verbinding; maak in de praktijk verbinding en kies mainnet.

## Stappen

### 1. Open de migratiepagina en verbind je wallet

Open de pagina: [https://sol.gtokentool.com/zh-CN/walletManagement/migrateAssets](https://sol.gtokentool.com/zh-CN/walletManagement/migrateAssets)

Kies rechtsboven **Solana Mainnet** en klik op "Connect" om je wallet te verbinden.

<figure><img src="../../.gitbook/assets/en-solwal-migrate-source.png" alt="Assets migreren met één wallet"><figcaption><p>Bronwallet: één wallet / meerdere wallets</p></figcaption></figure>

### 2. Eén wallet: vink assets aan en vul het ontvangstadres in

De standaardmodus "Eén wallet" scant de wallet die nu verbonden is. Klik op "Lijst vernieuwen" en vink alles aan met "Alles selecteren" of kies post voor post; zet indien nodig "SOL meenemen" aan.

Vul bij "Ontvangstadres" het doeladres in. Onderaan zie je het aantal geselecteerde wallets, het aantal tokens en de geschatte kosten.

<figure><img src="../../.gitbook/assets/en-solwal-migrate-list.png" alt="Tokenlijst"><figcaption><p>Lijst vernieuwen, assets aanvinken en "SOL meenemen"</p></figcaption></figure>

### 3. Meerdere wallets: eerst importeren, dan migreren (optioneel)

Schakel over naar "Meerdere wallets" en klik op "Wallet importeren". Je kunt kiezen uit:

* **Lokale wallet-assistent**
* **Handmatig wallets importeren**

Bij handmatig importeren plak je de privésleutels regel voor regel of upload je een bestand; dubbele regels worden verwijderd. Je kunt ook "Ook opslaan in de lokale wallet-assistent" aanvinken.

<figure><img src="../../.gitbook/assets/en-solwal-migrate-multi-wallet.png" alt="Modus met meerdere wallets"><figcaption><p>Modus met meerdere wallets: na het importeren in bulk migreren</p></figcaption></figure>

<figure><img src="../../.gitbook/assets/en-solwal-migrate-import-menu.png" alt="Menu voor wallet importeren"><figcaption><p>Importmenu: lokale wallet-assistent / handmatig wallets importeren</p></figcaption></figure>

<figure><img src="../../.gitbook/assets/en-solwal-migrate-import-modal.png" alt="Venster voor het importeren van wallets"><figcaption><p>Handmatig importeren: één privésleutel per regel, bestand uploaden kan ook</p></figcaption></figure>

{% hint style="warning" %}
Privésleutels worden alleen lokaal gebruikt om te ondertekenen. Ben je klaar met een actie waarbij privésleutels nodig waren, wissel dan bij voorkeur van wallet; plak privésleutels nooit in een omgeving die je niet vertrouwt.
{% endhint %}

### 4. Controleer de kosten en bevestig de migratie

Controleer het ontvangstadres en de aangevinkte assets en klik op de migratieknop; bevestig daarna de handtekening in je wallet. De werkelijke netwerkkosten kunnen iets afwijken; het resultaat on-chain is leidend.

<figure><img src="../../.gitbook/assets/en-solwal-migrate-receive.png" alt="Ontvangstadres en kosten"><figcaption><p>Ontvangstadres, samenvatting en kosten; onderteken na Connect</p></figcaption></figure>

## Resultaat en aandachtspunten

* Als de assets op het doeladres zichtbaar zijn op [Solscan](https://solscan.io), is de migratie gelukt.
* De kosten staan in de melding onderaan de pagina (ongeveer 0.001 SOL per wallet; voor een nieuw account bij de ontvanger ongeveer 0.00204 SOL per account, betaald door de verzender).
* Migreren verplaatst alleen assets; de rechten van het tokencontract veranderen niet. Lege accounts worden niet gesloten en rente wordt niet teruggegeven. Wil je rente terugvorderen, gebruik dan [rent terugvorderen](rent-withdrawal.md).

## Veelgestelde vragen

### V: Heeft migreren invloed op tokenrechten of airdroprechten?

**A:** Meestal niet. Je verplaatst alleen je positie naar een nieuw adres; het contract en de rechteninstellingen blijven gelijk. Zolang je niets burnt of verkoopt, volgen rechten die aan je positie hangen gewoon het adres.

### V: Waarom wijken de geschatte kosten af van de werkelijke kosten?

**A:** Heeft de ontvanger nog geen tokenaccount, dan komt er rente bij; ook de netwerkkosten schommelen. Het resultaat na uitvoering is leidend.

### V: Kan ik meteen lege accounts sluiten en de rente terugkrijgen?

**A:** Deze tool sluit geen lege accounts. Gebruik daarvoor de pagina voor rente terugvorderen.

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
