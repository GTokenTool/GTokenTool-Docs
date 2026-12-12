---
description: "Doe afstand van het mint-, bevries- en updaterecht van een Solana-token. Eens opgegeven, komt een recht niet terug."
---

# Solana-rechtenbeheer (minten, bevriezen, rechten opgeven)

**[Tool openen](https://sol.gtokentool.com/nl/Token/management/actions/permission)** <!-- tool-cta -->

Deze tutorial laat zien hoe je met GTokenTool afstand doet van de drie rechten op een Solana-token: minten, bevriezen en metadata bijwerken. Daarna liggen deze instellingen vast en kan ook het projectteam ze niet meer veranderen. Veel projecten doen dit vlak voordat ze gaan handelen of om vertrouwen in de community op te bouwen.

* **Afstand doen van mintrecht**: de totale supply ligt vast, er kan niet meer bijgemint worden.
* **Afstand doen van bevriesrecht**: je kunt de tokens van geen enkele houder meer bevriezen.
* **Afstand doen van updaterecht**: de tokeninfo (naam, afbeelding enz.) ligt vast en is niet meer te wijzigen.

{% hint style="success" %}
Tokens die je bij GTokenTool uitgeeft en waarvan je een logo hebt geüpload, hebben deze drie rechten. Tokens van andere platforms hebben er soms maar twee of één. Waar je token ook is gemaakt, met GTokenTool kun je de rechten opgeven.
{% endhint %}

## Videotutorial

{% embed url="https://www.youtube.com/watch?v=6J1c61mLBfI" %}

## Vereisten

1. Een Solana-wallet met het betreffende recht op dit token. Alleen de wallet die het recht nu heeft, kan het opgeven met een handtekening.
2. Genoeg SOL in de wallet om de kosten te betalen (de pagina toont 0.05 SOL servicekosten).
3. Het adres van het token dat je wilt aanpassen.

## Stappen

### 1. De pagina “Rechten opgeven” openen en je wallet verbinden

Open de pagina voor rechtenbeheer: [https://sol.gtokentool.com/zh-CN/Token/management/actions/permission](https://sol.gtokentool.com/zh-CN/Token/management/actions/permission)

Verbind je wallet en kies bij de netwerknode **Main** (mainnet).

<figure><img src="../../.gitbook/assets/en-soltokb-auth-connect.png" alt=""><figcaption><p>Wallet verbinden en mainnet kiezen</p></figcaption></figure>

### 2. Het tokenadres invoeren en laden

Vul bij “Tokenadres” het adres in en laad het token. De pagina toont de tokeninfo (naam, tokenstandaard, totale supply) en in het blok “Rechten” staan de drie opties: afstand doen van bevriesrecht, van mintrecht en van updaterecht.

<figure><img src="../../.gitbook/assets/en-soltokb-auth-loaded.png" alt=""><figcaption><p>Tokenadres invoeren en laden</p></figcaption></figure>

### 3. Controleren welk recht je hebt

Staat een recht als schakelaar die je kunt bedienen, dan heeft de huidige wallet dat recht en kun je het opgeven.

<figure><img src="../../.gitbook/assets/image (506).png" alt=""><figcaption><p>Recht dat nog niet is opgegeven</p></figcaption></figure>

Staat bij een recht “Opgegeven”, dan heeft de huidige wallet dat recht niet en kun je er niets mee. Je kunt alleen rechten opgeven die je zelf bezit.

<figure><img src="../../.gitbook/assets/en-soltokb-auth-revoked.png" alt=""><figcaption><p>Recht dat al is opgegeven</p></figcaption></figure>

### 4. Het recht kiezen dat je opgeeft en bevestigen

Zet de schakelaar aan voor het recht dat je wilt opgeven en klik op de bevestigingsknop (in de huidige interface “Bevestigen en ondertekenen”). Je wallet vraagt om de transactie te bevestigen. Na bevestiging meldt de pagina dat de actie is gelukt.

<figure><img src="../../.gitbook/assets/image (507).png" alt=""><figcaption><p>Bevestigen in de wallet</p></figcaption></figure>

<figure><img src="../../.gitbook/assets/image (508).png" alt=""><figcaption><p>Melding dat het gelukt is</p></figcaption></figure>

{% hint style="warning" %}
Je moet minstens één recht aanzetten voordat de bevestigingsknop klikbaar wordt.
{% endhint %}

## Resultaat en aandachtspunten

* Nadat de pagina meldt dat de actie is gelukt, laad je het token opnieuw; het betreffende recht staat dan op “Opgegeven”.
* Een opgegeven recht geldt permanent en is niet terug te draaien. Controleer vooraf of je het juiste recht hebt gekozen.
* Het opgeven van rechten heeft geen invloed op het normale handelen en versturen van het token.

## Veelgestelde vragen (FAQ)

### Q: Kan ik een recht na het opgeven nog terugkrijgen?

**A:** Nee. Zodra je een recht opgeeft, geldt dat permanent en is het niet meer terug te draaien.

### Q: Waarom zou ik rechten opgeven?

**A:** Het maakt je project transparanter en vergroot het vertrouwen in de community.

### Q: Welke rechten zijn het belangrijkst om op te geven?

**A:** Meestal het mint- en het bevriesrecht (mint en freeze), omdat die de tokenhoeveelheid en de veiligheid van houderaccounts bepalen.

### Q: Heeft het opgeven van rechten invloed op het handelen?

**A:** Nee, het normale handelen en versturen van het token blijft gewoon werken.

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
