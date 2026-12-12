---
description: "Laat je browser lokaal privésleutels doorzoeken tot er een gewone EVM-wallet met een herkenbaar staartje als 8888 uitkomt."
---

# Vanity-wallet

**[Tool openen](https://www.gtokentool.com/nl/wallet/vanity?chainId=56)** <!-- tool-cta -->

Een vanity-wallet genereert steeds nieuwe privésleutels, leidt daar adressen uit af en vergelijkt ze, tot een adres met de gewenste prefix of suffix opduikt (een staart als 8888 komt het vaakst voor). Het resultaat is een gewone EVM-wallet zonder extra rechten die je direct in MetaMask kunt importeren.

## Vereisten

1. De pagina met de EVM wallet-tool: [https://www.gtokentool.com/wallet/vanity?chainId=56](https://www.gtokentool.com/wallet/vanity?chainId=56).
2. Een gekozen prefix of suffix. Hexadecimaal bevat alleen `0-9` en `a-f`, bijvoorbeeld `8888`, `6666` of `abcd`.
3. Meer tekens betekent langzamer zoeken: 3 tekens kosten enkele seconden, 4 tekens ongeveer een halve minuut, 5 tekens kunnen een kwartier of langer duren.

## Stappen

### 1. Vul een prefix of suffix in

Open de pagina en vul bij «Suffix» de gewenste tekens in; wil je een prefix, vul dan «Prefix (optioneel)» in, zonder `0x`.

<figure><img src="../../.gitbook/assets/wallet-vanity-form.png" alt=""><figcaption><p>Vul prefix / suffix in en start het zoeken</p></figcaption></figure>

### 2. Start het zoeken

Klik op `Zoeken starten`. Je browser genereert lokaal onafgebroken privésleutels en vergelijkt de bijbehorende adressen. Laat het tijdens het zoeken gewoon doorlopen en sluit de pagina niet.

### 3. Bewaar adres en privésleutel

Zodra een adres de prefix of suffix heeft, stopt het zoeken en toont de pagina het adres met de privésleutel. Klik op `Privésleutel kopiëren` of `Back-up downloaden` en sla alles meteen offline op.

<figure><img src="../../.gitbook/assets/wallet-vanity-result.png" alt=""><figcaption><p>Na een treffer zie je adres en privésleutel</p></figcaption></figure>

## Resultaat en belangrijke opmerkingen

* Een vanity-wallet is een gewone EVM-wallet zonder extra rechten; alleen het adres is makkelijk te onthouden en te herkennen.
* De privésleutel wordt alleen lokaal gemaakt en niet naar een server gestuurd; staat hij op dit apparaat, dan staat hij op dit apparaat.
* Stuur privésleutels nooit via chat en wis je browsergegevens na gebruik op een gedeelde computer.
* Vanity-wallets worden meestal gebruikt als bot- of burnwallet; grote bedragen voor de lange termijn horen op een hardware wallet.

## Veelgestelde vragen (FAQ)

### Q: Is een vanity-wallet veilig?

**A:** De privésleutel wordt lokaal gemaakt, net als bij een wallet die je zelf aanmaakt. Exporteer hem en bewaar hem offline; gebruik hem als hot wallet.

### Q: Hoe lang duurt het zoeken naar een suffix van 4 tekens?

**A:** Dat hangt van de tekencombinatie af: van een paar seconden tot tientallen minuten. Laat het na het starten gewoon lopen en ververs de pagina niet steeds.

### Q: Kan ik hem als hoofdwallet gebruiken?

**A:** Dat kan, maar vanity-wallets zijn meestal bedoeld als bot- of klein wallet. Voor bedragen die je lang bewaart, is een hardware wallet verstandiger.

### Q: Kan ik er in één keer meerdere maken?

**A:** Ja, gebruik «Wallets in bulk genereren» om in één keer een reeks adressen met privésleutels te maken.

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
