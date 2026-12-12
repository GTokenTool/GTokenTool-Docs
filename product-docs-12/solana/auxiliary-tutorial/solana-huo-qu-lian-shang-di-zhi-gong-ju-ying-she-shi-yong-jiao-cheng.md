---
description: "Begrijp de gangbare on-chain adrestypen op Solana en controleer mint, ATA, pools en transactiesignaturen in een explorer of tool."
hidden: true
---

# On-chain adressen opzoeken op Solana

**[Tool openen](https://sol.gtokentool.com/nl/walletManagement/walletAssistant)** <!-- tool-cta -->

Werk je op Solana met token maken, liquiditeit toevoegen of vergrendelen, dan kom je verschillende soorten «adressen» tegen: walletadressen, token-mints, bijbehorende tokenaccounts (ATA's), liquiditeitspools, Market ID's en transactiesignaturen. Als je die verbanden kent, stort je minder snel naar het verkeerde account en zoek je minder snel de verkeerde pool.

## Videotutorial

{% embed url="https://youtu.be/KfXJ33sZi3Y" %}

## Vereisten

1. Open [Solscan](https://solscan.io) of [Solana Explorer](https://explorer.solana.com) in je browser.
2. Houd de strings bij de hand die je wilt controleren (gekopieerd uit een geslaagde melding van GTokenTool of uit je walletactiviteit).
3. Kies netwerk **Mainnet**.

## Stappen

### 1. Herken de gangbare adrestypen

| Type               | Wat het is                             | Waar je het voor gebruikt                                                          |
| ------------------ | -------------------------------------- | ---------------------------------------------------------------------------------- |
| Walletadres        | Gebruikersaccount                      | Ontvangen, DApp's verbinden                                                        |
| Mint               | Identiteit van het tokencontract       | Resultaat van token maken, token kiezen bij liquiditeit toevoegen                   |
| ATA                | Tokenaccount van een mint bij een wallet | Positie aanhouden, huur terugvorderen                                              |
| Pool / AMM ID      | Account van een liquiditeitspool       | Handelen, liquiditeit verwijderen, verbranden                                       |
| OpenBook Market ID | Orderboekmarkt (als die nog voorkomt)  | Oude officiële AMM; bij pool aanmaken met GTokenTool AMM V4 wordt die meestal automatisch aangemaakt |
| Transactiesignatuur (signature) | ID van één transactie     | Details opzoeken in een explorer                                                    |

### 2. Plak de string in de block explorer

Plak het adres of de signatuur in het zoekveld van Solscan:

* Op de mintpagina zie je de supply, de rechten en de houders.
* Op de transactiepagina zie je de lijst met instructies en de interne accounts (daar vind je vaak de nieuw aangemaakte markt- of poolaccounts).
* Op de accountpagina zie je het tokensaldo en de owner.

### 3. Vergelijk met de pagina's van GTokenTool

* Token maken gelukt → bewaar de **mint**.
* CreatePool gelukt → bewaar het **pooladres / de LP** (verschijnt er in de transactiedetails een Market-account, bewaar die dan ook).
* Vergrendelen → controleer het vergrendelingsaccount bij vergrendelingen beheren en in de transactiedetails.
* Tools voor huur terugvorderen, migreren enzovoort werken op **ATA's / tokenaccounts**, niet op de mint zelf.

### 4. Lokale wallet-assistent (optioneel)

Gebruik je de [lokale wallet-assistent](https://sol.gtokentool.com/zh-CN/walletManagement/walletAssistant), bewaar de versleutelde privésleutel dan alleen op een vertrouwd apparaat, zodat meerdere tools hem kunnen gebruiken; maak zelf nog steeds een back-up.

## Resultaat en belangrijke opmerkingen

* Solana-adressen zijn Base58 en meestal 32 tot 44 tekens lang; **één gewijzigd teken kan nog steeds een «geldig» adres opleveren dat je niet meer kunt herstellen**. Controleer voor het overboeken dus altijd het volledige adres. Zie [Tips voor Solana-adressen](../solana-basic-knowledge/precautions-for-using-solana-addresses.md).
* Maak geen tokens over naar een «pooladres» om het op te laden; liquiditeit toevoegen gaat altijd via de instructie van de officiële site of de tool.

## Veelgestelde vragen

### Q: Waarom wijken de ingangen in de video af van nu?

**A:** Na een herindeling van het product zijn sommige tools samengevoegd (pool aanmaken zit bijvoorbeeld allemaal in CreatePool). Volg de huidige URL's en de tabel op deze pagina; gebruik de video als conceptuele uitleg.

## Verbind met GTokenTool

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
