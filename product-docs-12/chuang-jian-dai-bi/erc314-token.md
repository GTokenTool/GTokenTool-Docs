---
description: "Een wereldwijd overgenomen, innovatieve aanpak: wisselen zonder swap en een cooldown tegen sandwich-aanvallen."
---

# ERC314-token

## Videotutorial

{% embed url="https://youtu.be/EJruZv9vP_w" %}

## 1. Inleiding

Het 314-protocol is een nieuwe, experimentele tokenstandaard die de hoge transactiekosten en de omslachtige goedkeuringsprocedures bij handelen moet terugdringen. Anders dan bij een klassieke swap werkt 314 volgens het principe «overboeken is handelen».

* Kopen: je stuurt BNB naar het contractadres en ontvangt tokens
* Verkopen: je stuurt tokens naar het contractadres en ontvangt BNB
* Cooldown: je kunt binnen 30 seconden maar één transactie doen
* Poolvergrendeling: binnen het ingestelde blokbereik kan het projectteam de pool niet weghalen

## 2. Stappen

Tip: installeer eerst de MetaMask-extensie; de handleiding staat op [https://docs.gtokentool.com/fu-zhu-xin-xi/metamask-installation](https://docs.gtokentool.com/fu-zhu-xin-xi/metamask-installation)

### (1) Verbind je wallet

Ga naar de aanmaakpagina: [https://token.gtokentool.com/#/](https://token.gtokentool.com/#/), klik rechtsboven, verbind je MetaMask en schakel naar mainnet (in dit voorbeeld het BSC-testnet).

Let op: de standaardketen is de keten waarin je wallet staat.

Daarna zie je je «walletadres», zoals hieronder:

<figure><img src="https://lh7-us.googleusercontent.com/2gNL5Tmk66SC-5n-yP0q19PqA9mMByVVBFVPL06RtlpuPGp4dEzc1c7pNFsAV9SFE-9jfi-XGST3CXL4XZ524Jd2rHHPLsjaObZ-2doNmmVO4DZvMmjZDrlrcwKdYdLDnH4a9hUHSpjFIUreeHG3dF4" alt=""><figcaption><p>Wallet verbinden</p></figcaption></figure>

### (2) Kies de tokenmodus

Klik op de dropdown en kies «ERC314».

<figure><img src="https://lh7-us.googleusercontent.com/qvc8KnVqywG9WzZDdcABeWpjHI5qO6CEHBQbDGj4r3lxOMc7HRcIUpQeqBqp-OecfoB6W6m2fbnxEX1OuJfHmIPE1PKqx_9oI9DZGUrUTJfRWHC-2dmQi6oOytQRWcorwnctEYmX3mEAlXYV5Pd4PlI" alt=""><figcaption><p>ERC314 kiezen</p></figcaption></figure>

### (3) Vul je tokeninformatie in

Vul de tokeninformatie achter elkaar in. Stel dat we een token maken dat «G TOKEN» heet, dan ziet dat er zo uit:

* **Volledige tokennaam:** G TOKEN
* **Tokenticker:** G T
* **Decimalen:** 18 (het aantal cijfers achter de komma)
* **Totale voorraad:** 10000 (aantal tokens)
* **Marketingkosten (%):** 2 (moet een heel getal zijn)
* **Burnkosten (%):** 2 (moet een heel getal zijn)
* **Marketingwalletadres:** 0x89ed16F6BCb78d05d38E4765C10CF89e2a782D77
* **Saldo liquiditeitstokens:** 2000 (hoeveel tokens de pool nodig heeft; niet meer dan de totale voorraad)
* **Vergrendelen voor N uur:** 37025
* **Dividendkosten voor houders (%):** 3 (moet een heel getal zijn)
* **Minimale hoeveelheid voor dividend:** 1000
* **Burn per uur uit de pool (‰):** 5

<figure><img src="https://lh7-us.googleusercontent.com/8b8YwuccKdRGR7aP1j0k-ae-xjdyBDw7Ylspd1UZQxkG86WRUVu49i5MNrK_ELZVMN3nT9rgsuXcSGAar794UxHt2rLLULRwZ9ovb1BLUmQFREvBTo2qtaAOWrej4rQOCxFalzf9LgOJfAACh_KEaHk" alt="" width="563"><figcaption><p>Tokeninformatie invullen</p></figcaption></figure>

Klik na het invullen op «`Token maken`» en betaal de gas; daarmee is het klaar.

## Veelgestelde vragen (FAQ)

### Q: Waarom kan ik wel overboeken maar niet handelen?

**A:** Na het maken kun je het token alleen overboeken, nog niet verhandelen. Om te kunnen handelen, maak je eerst een liquiditeitspool aan op PancakeSwap. Handleiding: [https://docs.gtokentool.com/qu-zhong-xin-hua-jiao-yi/create-liquidity](https://docs.gtokentool.com/qu-zhong-xin-hua-jiao-yi/create-liquidity)

### Q: In welke munt keert het marketingwallet dividend uit?

**A:** Het marketingwallet en het dividend voor houders werken in de gasmunt van de keten (op BNB Chain dus BNB).

### Q: Blijft de marketingwallet werken als ik het eigendom opgeef?

**A:** Stel dat het marketingwallet en het eigenaarswallet hetzelfde adres zijn: als je het eigendom opgeeft, blijft de marketingwallet gewoon werken en kun je nog steeds liquiditeit toevoegen, weghalen en beheren.

### Q: Hoe bereken ik de startprijs van het token?

**A:** Startprijs = «saldo liquiditeitstokens» : «het aantal BNB dat je er de eerste keer in zet»

### Q: Kan ik met het 314-protocol handelen of paren met USDT of WBNB?

**A:** Nee, met het 314-protocol kun je alleen via BNB handelen.

### Q: Waarom toont Ave geen candles?

**A:** Ave heeft vertraging; na het toevoegen van liquiditeit zijn er eerst een paar transacties nodig voordat de candles verschijnen.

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
