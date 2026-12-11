---
description: "Vanity-contracttool: zoekt een CREATE2-salt zodat het contractadres de gewenste prefix of suffix heeft; je ziet het resultaat vóór de deployment."
---

# Vanity-contracttool

Tip: installeer eerst de MetaMask-extensie, handleiding: [https://docs.gtokentool.com/fu-zhu-xin-xi/metamask-installation](https://docs.gtokentool.com/fu-zhu-xin-xi/metamask-installation)

## Vereisten

* Het walletadres waarmee je het contract gaat deployen en de factory-parameters (zoals de pagina ze toont).
* Een gekozen prefix of suffix voor het adres.
* Het zoeken naar een vanity-adres gebeurt lokaal en is gratis.

## Stappen

### 1. Open de tool en verbind je wallet

Open de [Vanity-contracttool](https://gtokentool.com/tool/vanity?chainId=56), verbind je wallet en controleer het netwerk.

<figure><img src="../.gitbook/assets/batch2-vanity-top.png" alt=""><figcaption><p>Na het verbinden van je wallet kom je in de vanity-contracttool</p></figcaption></figure>

### 2. Stel prefix of suffix in en start het zoeken

Vul de gewenste prefix of suffix in en klik op zoeken; het zoeken rekent lokaal en is gratis.

<figure><img src="../.gitbook/assets/batch2-vanity-scan.png" alt=""><figcaption><p>undefined</p></figcaption></figure>

### 3. Kopieer de bytecode en deploy

Heb je een adres gevonden dat je bevalt, kopieer dan de bytecode die de pagina geeft en gebruik die in de deploy-tool (de deployment zelf kost nog gas).

## Resultaat en belangrijke opmerkingen

* De tool zoekt een CREATE2-salt en levert een contractadres met de gewenste prefix of suffix; dat verandert alleen het adres, niet de logica van het contract.
* Het zoeken gebeurt lokaal en kost geen platformkosten; hoe langer de voorwaarde, hoe langer het zoeken duurt.
* Heb je een resultaat, vul dan de salt of het adres in op de bijbehorende contractaanmaakpagina en deploy van daaruit.
* Vind je met een lange voorwaarde niets, kort de prefix of suffix dan in of probeer een andere combinatie.

## Veelgestelde vragen (FAQ)

### Q: Kost de vanity-tool geld?

**A:** Nee, het kost alleen rekentijd op je eigen apparaat.

### Q: Kan ik zowel een prefix als een suffix instellen?

**A:** Dat hangt af van de velden die de pagina ondersteunt; hoe langer de voorwaarde, hoe langer het zoeken duurt.

### Q: Hoe gebruik ik het resultaat?

**A:** Vul de salt of het gevonden adres in op de bijbehorende contractaanmaakpagina.

### Q: Vind ik altijd een match?

**A:** Hoe langer de voorwaarde, hoe moeilijker. Vind je niets, kort de prefix of suffix dan in of kies een andere voorwaarde.

