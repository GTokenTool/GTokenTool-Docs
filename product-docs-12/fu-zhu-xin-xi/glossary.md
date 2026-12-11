---
---

# Begrippenlijst

{% hint style="success" %}
**Toelichting**: de voorbeelden in deze documentatie gaan uit van BNB Chain, maar gelden net zo goed voor alle EVM-compatibele ketens, waaronder Base, Ethereum-mainnet, X Layer, Polygon en andere L2's.

De onderliggende logica en de manier van interactie zijn op al die netwerken vrijwel hetzelfde. Vervang simpelweg de netwerkconfiguratie en de native munt door die van de keten die je gebruikt, en je kunt de begrippen en basisprincipes uit deze documentatie op dezelfde manier lezen.
{% endhint %}

### Basisbegrippen

| Begrip | Omschrijving |
| --------------------------- | ----------------------------------- |
| Transactie (tx) | Een handeling die de status on-chain wijzigt (overboeken of een contract aanroepen). |
| **Transactiehash (tx hash)** | **Het unieke nummer van een transactie, waarmee je de status opzoekt.** |
| Nonce | Het aantal transacties dat een account al heeft verstuurd; je kunt een onbevestigde transactie vervangen door dezelfde nonce met hoger gas. |
| Gas / Gas Price / Gas Limit | Uitvoeringskosten / prijsplafond per eenheid; de gebruikelijke eenheid is Gwei. |
| BNB-eenheden | 1 BNB = 10^9 Gwei = 10^18 Wei. |
| RPC-node | Toegangspunt om met de keten te communiceren (HTTP/WS). |
| Bevestigingen | Het aantal blokken dat er daarna bij is gekomen; meer bevestigingen betekent veiliger. |
| EOA / contractaccount | Een extern account wordt bestuurd door een privésleutel; een contractaccount door code. |

### Tokens en standaarden

| Begrip | Omschrijving |
| ------------------ | ------------------------------------------------- |
| **BEP-20** | **Fungible-tokenstandaard van BSC (vergelijkbaar met ERC-20).** |
| **BEP-721 / 1155** | **NFT- en gemengde standaard (vergelijkbaar met ERC-721/1155).** |
| BEP-2 (Beacon-keten) | Tokenstandaard van BNB Beacon Chain (niet-EVM), niet compatibel met BEP-20; omzetten vereist een bridge. |
| WBNB (Wrapped BNB) | Verpakt native BNB als BEP-20-token, zodat contracten ermee kunnen werken. |
| Decimalen | De precisie van een token, meestal 18. |
| Mint / Burn | Tokens bijminten / burnen. |
| BEP-95 (fee-verbranding) | Het netwerk verbrandt een deel van de gas-kosten direct, wat BNB deflatoir maakt (los van het tokencontract). |
| Tokenomics | Het economisch ontwerp van een token: belastingtarieven, verdeling, unlock-schema's enzovoort. |

### Transacties en goedkeuringen

| Begrip | Omschrijving |
| -------------------------- | --------------------------- |
| Approve / allowance (goedkeuring / limiet) | Geeft een contract toestemming om namens jou je tokens uit te geven; je kunt dit altijd met Revoke intrekken. |
| Permit (EIP-2612) | Goedkeuren met een handtekening, zodat je één on-chain approve uitspaart. |
| Slippage | De prijsbeweging die je bereid bent te accepteren. |
| Transactie vervangen (Speed Up/Cancel) | Een onbevestigde transactie overschrijven met hoger gas en dezelfde nonce. |
| Revert (rollback) | De uitvoering mislukt, maar er wordt wel gas verbruikt. |
| Batch/Multicall | Meerdere stappen in één keer uitvoeren. |

### DEX en liquiditeit (AMM)

| Begrip | Omschrijving |
| --------------------- | ------------------------------ |
| AMM | Geautomatiseerd marktmodel (zoals het constant-productmodel), zonder orderboek. |
| Liquiditeitspool (LP-pool) | Twee assets die in verhouding worden gestort en waarmee wordt gehandeld. |
| LP-token | Vertegenwoordigt jouw aandeel in de pool en je recht op de transactiekosten. |
| Router/Factory | Het toegangspunt voor swaps en het contract dat handelsparen aanmaakt. |
| Multi-hop | Via meerdere pools een betere prijs halen. |
| Prijsimpact (price impact) | Het directe effect van jouw ordergrootte op de poolprijs; hoe groter dat effect, hoe verder de uitvoering van je verwachting afwijkt. |
| Impermanent loss (IL) | Het potentiële verlies van liquiditeit verschaffen ten opzichte van gewoon vasthouden. |

### Veiligheid: verplichte kost

| Begrip | Omschrijving |
| ---------------------------- | --------------------------------------------- |
| **Herstelzin / privésleutel** | **Het wortelbewijs van je assets; maak er nooit een screenshot van en plak of upload het nooit.** |
| **Risico van onbeperkte goedkeuring** | **Een maximum-goedkeuring kan worden misbruikt; keur liever een vaste hoeveelheid goed en trek die regelmatig in met Revoke.** |
| Maximale transactie/holding (MaxTx / MaxWallet) | Sommige tokens stellen een limiet per transactie en per adres; ga je eroverheen, dan mislukt de transactie of kun je niet verkopen. Controleer vóór het handelen altijd de huidige waarde en het maximum. |
| Rug pull | De LP wordt teruggetrokken of er wordt bijgemint en gedumpt, waardoor de koers instort. |
| Blacklist / belastingtarief / handelsschakelaar | De beheerder kan deze aanpassen; controleer dus altijd de rechten van het contract. |
| Upgradebare proxy | De logicacontracten kunnen worden vervangen; gebruik dit alleen met multisig en timelock. |
| Nepcontractadres | Vertrouw alleen gezaghebbende bronnen en officiële aankondigingen. |
| MEV / sandwich | Door te veel slippage word je aan beide kanten ingesloten. |
| Airdrop- / dusting-aanval | Een onbekend token wordt in kleine hoeveelheden naar je wallet gestuurd om je tot interactie of goedkeuring te verleiden. Ga niet in interactie met tokens uit onbekende bron en keur ze niet goed. |

{% hint style="info" %}
**Minimale checklist:**
* Is het contract geverifieerd?

* Kan de beheerder de belasting aanpassen, een blacklist gebruiken, pauzeren of bijminten?
* Is de LP vergrendeld?
* Werkt het met multisig en een timelock?
{% endhint %}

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
