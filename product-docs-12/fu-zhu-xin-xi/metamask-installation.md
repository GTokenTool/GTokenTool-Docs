---
description: "Installeer de MetaMask-wallet via de officiële website, maak of importeer een wallet, back-up je herstelzin en voeg BNB Chain toe."
---

# MetaMask-wallet installeren

MetaMask is een wallet als browserextensie voor Chrome, Edge, Brave en Firefox, met daarnaast een mobiele app. Je privésleutel en herstelzin staan alleen op je eigen apparaat; GTokenTool bewaart ze niet en kan dat ook niet.

Deze pagina gaat uit van een desktopbrowser. Na de installatie voeg je **BNB Chain** toe; opmerkingen over de mobiele app staan onderaan.

## Videotutorial

{% embed url="https://youtu.be/LWRh4G8Bxkc" %}

## Vereisten

1. Een computer met Chrome, Edge, Brave of Firefox.
2. Ongeveer 10 minuten en een **offline** plek om je herstelzin te noteren (pen en papier is genoeg).
3. Een beetje BNB voor latere transacties op de keten (het installeren zelf is gratis).

{% hint style="warning" %}
Installeer alleen via de officiële site `metamask.io` of de officiële extensiestore van je browser. In zoekresultaten duiken nep-extensies met dezelfde naam op; let vóór het installeren op uitgever **metamask.io**.
{% endhint %}

## Stappen

### 1. Installeer de browserextensie

Open de [downloadpagina van MetaMask](https://metamask.io/download/) en kies je browser; je kunt ook rechtstreeks in de Chrome Web Store op **MetaMask** zoeken.

Let op het vossenlogo en uitgever `metamask.io`, klik op «Add to Chrome» → «Extensie toevoegen» en zet het pictogram na de installatie vast in de werkbalk, zodat je het de volgende keer snel terugvindt.

<figure><img src="../.gitbook/assets/en-aux-metamask-webstore-search.png" alt=""><figcaption><p>Zoek MetaMask in de Chrome Web Store en let op uitgever metamask.io</p></figcaption></figure>

<figure><img src="../.gitbook/assets/en-aux-metamask-download-chrome.png" alt=""><figcaption><p>Klik op «Add to Chrome» om de extensie te installeren</p></figcaption></figure>

<figure><img src="../.gitbook/assets/3 (1).png" alt=""><figcaption><p>Klik in de pop-up van de browser op «Extensie toevoegen»</p></figcaption></figure>

<figure><img src="../.gitbook/assets/4 (1).png" alt=""><figcaption><p>Zet het MetaMask-pictogram na de installatie vast in de werkbalk</p></figcaption></figure>

### 2. Maak een nieuwe wallet of importeer een bestaande

Bij de eerste keer openen kies je in MetaMask:

* **Nieuwe wallet maken**: genereert een gloednieuwe wallet, handig als je MetaMask nog niet eerder hebt gebruikt.
* **Wallet importeren**: kies dit als je al een herstelzin of privésleutel hebt; voer de 12 woorden in en je oude wallet is weer beschikbaar.

Bij een nieuwe wallet stel je een **inlogwachtwoord** in. Dat wachtwoord ontgrendelt alleen MetaMask op dit apparaat; het is geen herstelzin en geen wachtwoord op de keten. Wachtwoord vergeten? Importeer de wallet opnieuw met je herstelzin.

### 3. Back-up van je herstelzin

Na het aanmaken toont MetaMask 12 Engelse woorden: je **herstelzin (Secret Recovery Phrase)**. Dit is het enige bewijs dat bij je wallet hoort:

* schrijf de woorden in de juiste volgorde op papier en bewaar dat op een plek die alleen jij kunt bereiken;
* maak geen screenshots, zet ze niet in cloudopslag en stuur ze niet via chat;
* iedereen met deze 12 woorden kan alles wat in de wallet zit overboeken;
* klik de woorden in de gevraagde volgorde aan om te bevestigen en ga daarna naar de startpagina van de wallet.

{% hint style="danger" %}
Ben je de herstelzin kwijt, dan zijn de wallet en de assets niet meer te herstellen; deel je hem, dan geef je je wallet uit handen. De klantenservice van GTokenTool vraagt nooit om je herstelzin of privésleutel.
{% endhint %}

### 4. Voeg BNB Chain toe

MetaMask toont standaard Ethereum. Klik boven in de wallet op de netwerkselector en zoek in de lijst **Binance Smart Chain / BNB Chain**:

* staat er «Toevoegen», klik daarop en bevestig in de wallet-pop-up met «Goedkeuren»;
* is het netwerk al actief, selecteer het dan direct.

Na het toevoegen schakel je over naar BNB Chain: je adres blijft gelijk, maar het saldo wordt in BNB getoond.

<figure><img src="../.gitbook/assets/5 (30).png" alt=""><figcaption><p>Klik boven in de wallet op de netwerkselector</p></figcaption></figure>

<figure><img src="../.gitbook/assets/6 (29).png" alt=""><figcaption><p>Zoek Binance Smart Chain in de lijst en klik op «Toevoegen»</p></figcaption></figure>

<figure><img src="../.gitbook/assets/7 (22).png" alt=""><figcaption><p>Controleer de netwerkgegevens in de pop-up en klik op «Goedkeuren»</p></figcaption></figure>

<figure><img src="../.gitbook/assets/8 (17).png" alt=""><figcaption><p>Schakel over naar Binance Smart Chain</p></figcaption></figure>

<figure><img src="../.gitbook/assets/9 (15).png" alt=""><figcaption><p>Je adres blijft gelijk; het saldo wordt in BNB getoond</p></figcaption></figure>

{% hint style="info" %}
Staat BNB Chain niet in de lijst? Klik op «Aangepast netwerk toevoegen» en vul in:

* Netwerknaam: BNB Chain
* RPC-URL: `https://bsc-dataseed.binance.org/`
* Chain ID: `56`
* Valutasymbool: `BNB`
* Block explorer: `https://bscscan.com`

Sla op en schakel naar dat netwerk.
{% endhint %}

### 5. Mobiele app (optioneel)

Zoek op je telefoon in de App Store of Google Play op **MetaMask** en let op de uitgever; je kunt ook de QR-code op de downloadpagina scannen.

Telefoon en computer kunnen dezelfde wallet gebruiken: kies op je telefoon «Wallet importeren», voer dezelfde 12 woorden in en je ziet hetzelfde adres met dezelfde assets. Importeer je herstelzin nooit op de telefoon van iemand anders of op een apparaat dat je niet vertrouwt.

## Resultaat en aandachtspunten

* In de werkbalk van je browser staat het vosje, het netwerk is **BNB Chain** en je adres begint met `0x`.
* Haal je BNB van een exchange naar dit adres, kies dan netwerk **BNB Chain (BEP-20)**; bij een verkeerd netwerk komt het bedrag mogelijk niet aan.
* Bewaar de herstelzin alleen offline. Vermoed je dat hij is uitgelekt, maak dan meteen een nieuwe wallet en boek je assets daarheen over.
* De wallet installeren is gratis; alleen transacties op de keten kosten BNB aan gas.

## Veelgestelde vragen

### Q: Ik zie het vosje niet in de werkbalk na de installatie?

**A:** Klik op het pictogram met extensies rechtsboven in de browser, zoek MetaMask in de lijst en klik op het speldje ernaast. Je kunt ook `chrome://extensions` openen en controleren of de extensie is ingeschakeld.

### Q: Ik ben mijn inlogwachtwoord vergeten, wat nu?

**A:** Het inlogwachtwoord ontgrendelt alleen MetaMask op dit apparaat. Kies op de inlogpagina «Wachtwoord vergeten», importeer de wallet opnieuw met je herstelzin en stel een nieuw wachtwoord in.

### Q: Kan ik een verloren herstelzin nog terugvinden?

**A:** Nee. De herstelzin is het enige bewijs van eigenaarschap; MetaMask en GTokenTool kunnen hem niet herstellen. Maak daarom bij het aanmaken meteen een offline back-up.

### Q: Waarom staat er 0 BNB in mijn wallet?

**A:** Een nieuwe wallet heeft nog geen saldo. Dat verandert pas als je BNB van een exchange of een andere wallet overboekt; kies bij die overschrijving netwerk BNB Chain.

### Q: Moet ik per se BNB Chain toevoegen?

**A:** Wel als je de BSC-tools van GTokenTool wilt gebruiken. Nieuwere versies van MetaMask hebben BNB Chain soms al in de lijst staan; selecteer hem dan of klik op «Toevoegen».

### Q: Zijn mijn computer en telefoon dezelfde wallet?

**A:** Met dezelfde herstelzin importeer je dezelfde wallet met hetzelfde adres. Importeer je niets, dan zijn het twee losse wallets.

## Verbind met GTokenTool <a href="#lian-jie-gtokentool" id="lian-jie-gtokentool"></a>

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
