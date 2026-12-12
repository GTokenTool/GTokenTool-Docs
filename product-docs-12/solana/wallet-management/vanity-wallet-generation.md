---
description: "Genereer lokaal Solana vanity-adressen met een eigen prefix of suffix; geen servicekosten."
---

# Solana: vanity-wallets genereren

**[Tool openen](https://sol.gtokentool.com/nl/walletManagement/LiangHao)** <!-- tool-cta -->

De tool **vanity-adressen genereren** van GTokenTool zoekt lokaal naar Solana-adressen met een opgegeven prefix en/of suffix. Je stelt zelf in of hoofdletters en kleine letters verschillen en hoeveel threads er meewerken; handig voor een merkadres of een adres dat je makkelijk herkent.

Er zijn **geen** servicekosten. De tekenset is Base58 (58 tekens) en bevat **geen** `0`, `O`, `I` of `l`.

## Videotutorial

{% embed url="https://youtu.be/2a9Cm-SX23U" %}

## Vereisten

1. Een computer (bij voorkeur een desktopbrowser; meer threads kosten meer rekenkracht).
2. Optioneel: een Solana-wallet ([installatiehandleiding voor de Phantom-wallet](https://docs.gtokentool.com/solana/auxiliary-tutorial/phantom-wallet-installation)) om de gegenereerde privésleutel later te importeren.
3. Deze tool **vraagt geen walletverbinding**. Kies netwerk **Solana Mainnet** en je kunt beginnen.
4. Houd prefix en suffix kort; elke extra letter laat de benodigde tijd exponentieel groeien.

## Stappen

### 1. Open de pagina voor vanity-generatie

Open de pagina: [https://sol.gtokentool.com/zh-CN/walletManagement/LiangHao](https://sol.gtokentool.com/zh-CN/walletManagement/LiangHao)

Controleer of rechtsboven Chinees en **Solana Mainnet** staan.

<figure><img src="../../.gitbook/assets/en-solwal-vanity-header.png" alt="Pagina voor vanity-adressen"><figcaption><p>Vanity-adressen genereren (Base58, 58 tekens)</p></figcaption></figure>

### 2. Vul prefix, suffix en opties in

* **Vanity-prefix** / **Vanity-suffix**: vul in wat je nodig hebt; je mag er één of beide invullen (bij beide moeten prefix en suffix allebei kloppen).
* **Hoofdlettergevoelig**: standaard "Nee"; zet op "Ja" als de exacte schrijfwijze moet kloppen.
* **Aantal threads**: kies 1 / 4 / 8 / 16, standaard 1. Heb je een krachtige machine, verhoog dan het aantal om sneller te zoeken.

<figure><img src="../../.gitbook/assets/en-solwal-vanity-pattern.png" alt="Prefix en suffix"><figcaption><p>Vul de vanity-prefix en -suffix in</p></figcaption></figure>

<figure><img src="../../.gitbook/assets/en-solwal-vanity-case-sensitive.png" alt="Hoofdlettergevoeligheid aanzetten"><figcaption><p>Zet "Hoofdlettergevoelig" op "Ja"</p></figcaption></figure>

{% hint style="warning" %}
Gebruik geen tekens die Base58 niet kent: `0`, `O`, `I` en `l`. Een te lange zelfgekozen reeks kan betekenen dat je heel lang moet wachten op een match.
{% endhint %}

### 3. Genereren en de privésleutel opslaan

Klik op "Genereren"; de pagina toont hoeveel er al zijn gevonden, de snelheid, de moeilijkheidsgraad en een schatting van de tijd. **Sla de privésleutel meteen op** zodra er een match is en importeer hem daarna in Phantom of een andere wallet. Wil je stoppen, klik dan op "Stoppen".

<figure><img src="../../.gitbook/assets/en-solwal-vanity-generate.png" alt="Genereren en stoppen"><figcaption><p>Aantal threads en "Genereren / Stoppen"</p></figcaption></figure>

{% hint style="danger" %}
Een privésleutel geeft volledige controle over je tegoed. Bewaar hem offline en stuur geen schermafbeeldingen naar chat-apps; raak je hem kwijt, dan is hij niet terug te halen. Een vanity-adres valt extra op, dus wees er nog zorgvuldiger mee.
{% endhint %}

## Resultaat en aandachtspunten

* Als er na een match een doeladres en privésleutel verschijnen, is het genereren gelukt.
* Er zijn geen servicekosten; voor acties on-chain na het importeren heb je zelf SOL nodig.
* De onderliggende beveiliging is gelijk aan die van een gewone wallet, maar een vanity-adres is vaker doelwit van phishing en social engineering.

## Veelgestelde vragen

### V: Is een vanity-wallet even veilig als een gewone wallet?

**A:** Het algoritme is hetzelfde. Een vanity-adres valt meer op, dus bewaar de privésleutel nog strikter.

### V: Kost het iets?

**A:** Lokaal genereren bij GTokenTool is gratis. Pas op voor oplichters die "direct een vanity-adres" beloven en dat namens jou laten doen.

### V: Kan ik zelf willekeurige tekens kiezen?

**A:** Nee. De tekens moeten binnen Base58 passen en `0`, `O`, `I` en `l` zijn niet toegestaan.

### V: Kan ik een kwijtgeraakte privésleutel terugvinden?

**A:** Nee. Er is geen centrale dienst die je privésleutel bewaart, dus kwijt is echt kwijt.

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
