---
description: Come aggiungere o rimuovere posizioni nella liquidità concentrata di Uniswap V3, impostando commissioni e intervallo di prezzo.
---

# Aggiungere / rimuovere liquidità su Uniswap V3

Uniswap V3 usa la "liquidità concentrata": puoi fornire liquidità solo dentro un certo intervallo di prezzo, con un'efficienza del capitale più alta rispetto a V2, ma se il prezzo esce dall'intervallo smetti di guadagnare commissioni. I token con dividendi, imposta sul trasferimento o meccanismi simili vanno solo su V2, non su V3.

## Preparativi

1. Un portafoglio EVM ([come installare MetaMask](https://docs.gtokentool.com/fu-zhu-xin-xi/metamask-installation)), impostato sulla rete giusta.
2. La moneta nativa nel portafoglio per il gas e le due valute da mettere nel pool.
3. Coppia, livello di commissione e intervallo di prezzo già decisi.
4. I token con meccanismi particolari (dividendi, imposta sul trasferimento e simili) non vanno messi in pool V3.

## Passaggi

### 1. Apri i pool e crea una nuova posizione

Clicca "Pool" → "+ New position" e scegli i due token.

<figure><img src="../.gitbook/assets/en-solb-uniswap-v3-create-position.png" alt=""><figcaption><p>Crea una posizione V3</p></figcaption></figure>

### 2. Scegli il livello di commissione

0,05% va bene per le coppie di stablecoin, 0,3% per gli asset normali, 1% per quelli di nicchia. Più alta è la commissione, più incassi sulla singola operazione, ma potresti avere meno scambi.

### 3. Imposta l'intervallo di prezzo

Min Price è il prezzo minimo, Max Price quello massimo, Current Price il prezzo di scambio attuale. Più l'intervallo è stretto, più alta è l'efficienza del capitale, ma più facile è che il prezzo ne esca e smetta di generare commissioni.

<figure><img src="../.gitbook/assets/en-solb-uniswap-v3-price-range.png" alt=""><figcaption><p>Imposta l'intervallo di prezzo</p></figcaption></figure>

### 4. Inserisci le quantità e autorizza

La prima volta che fornisci liquidità con una valuta devi autorizzarla. Prendiamo USDT: clicca "Approve USDT", aspetta l'esito e poi clicca "Add".

<figure><img src="../.gitbook/assets/en-solb-uniswap-v3-deposit-amounts.png" alt=""><figcaption><p>Autorizza e inserisci le quantità</p></figcaption></figure>

### 5. Conferma l'aggiunta

Clicca di nuovo "Add" per confermare e aspetta la transazione on-chain. A operazione riuscita la posizione compare nella pagina dei pool.

<figure><img src="../.gitbook/assets/en-solb-uniswap-v3-create-review.png" alt=""><figcaption><p>Conferma l'aggiunta di liquidità</p></figcaption></figure>

### 6. Guarda il certificato della posizione

Clicca "In range" per vedere l'NFT che rappresenta la posizione. Mostra coppia, commissione, ID e intervallo di prezzo.

<figure><img src="../.gitbook/assets/en-solb-uniswap-v3-position-nft.png" alt=""><figcaption><p>L'NFT della posizione V3</p></figcaption></figure>

### 7. Rimuovi la liquidità

Nella pagina dei pool clicca "Remove liquidity" e inserisci la quantità da ritirare; per uscire del tutto clicca `Max` e poi "Remove".

<figure><img src="../.gitbook/assets/en-solb-uniswap-v3-remove-modal.png" alt=""><figcaption><p>Rimuovi liquidità</p></figcaption></figure>

Conferma di nuovo e aspetta la conferma on-chain. Dopo il ritiro l'NFT della posizione resta, ma su Uniswap appare come Inactive (non attivo).

<figure><img src="../.gitbook/assets/en-solb-uniswap-v3-remove-review.png" alt=""><figcaption><p>Conferma la rimozione</p></figcaption></figure>

## Risultati e cose da sapere

* Una posizione V3 è un NFT che rappresenta la tua liquidità dentro un certo intervallo di prezzo; dopo il ritiro l'NFT può restare, ma passa allo stato non attivo.
* V3 non supporta contratti complessi come i dividendi LP o i dividendi ai possessori: accetta solo token standard, mentre quelli con meccanismi particolari devono andare su V2.
* Quando il prezzo esce dall'intervallo la posizione smette di incassare commissioni e può restare con un solo asset: va gestita spostando l'intervallo.
* I pool V3 non si bloccano facilmente sulle piattaforme di lock di terze parti come i V2: accertatene prima di promettere liquidità a lungo termine.
* Su Arbitrum Uniswap esiste solo in V3; se ti serve la logica V2, usa SushiSwap V2.

## Domande frequenti

### D: Meglio V3 o V2?

**R:** Per i token standard e se vuoi più efficienza del capitale usa V3; per i token con dividendi, imposta sul trasferimento o altri meccanismi usa V2.

### D: Conviene impostare un intervallo stretto?

**R:** Più l'intervallo è stretto, più alta è l'efficienza del capitale, ma più facile è che il prezzo ne esca e smetta di generare commissioni. Impostalo in base alla tua view sul prezzo, non solo al rendimento massimo teorico.

### D: Perché dopo il ritiro vedo ancora l'NFT della posizione?

**R:** La posizione V3 è un NFT. Dopo aver ritirato la liquidità l'NFT può restare, ma su Uniswap viene marcato come non attivo e non produce più commissioni.

### D: Si possono bloccare i pool V3?

**R:** Le piattaforme di lock di terze parti supportano V3 solo in parte. Se ti serve un impegno di liquidità a lungo termine, crea prima il pool V2 e poi usa lo strumento di blocco.

### D: Perché i token con dividendi non possono stare su V3?

**R:** V3 accetta solo ERC-20 standard: meccanismi come dividendi e imposta sul trasferimento nei pool V3 possono non funzionare, fino a far fallire le transazioni.

## Connettiti a GTokenTool <a href="#lian-jie-gtokentool" id="lian-jie-gtokentool"></a>

* **Community Telegram**: [Entra nel gruppo ufficiale](https://t.me/gtokentool)
* **Twitter (X)**: [Segui le novità](https://x.com/gtokentool)
* **Documentazione ufficiale**: [Consulta la documentazione GitBook](https://docs.gtokentool.com/)
* **Codice open source**: [Visita il repository GitHub](https://github.com/Gtokentool/docs/blob/master/SUMMARY.md)
* **Video tutorial**: [Iscriviti al canale YouTube](https://www.youtube.com/@GTokenTool)

> **Avviso sui rischi ed esclusione di responsabilità**
>
> GTokenTool si riserva il diritto di modificare, cambiare o annullare questo avviso in qualsiasi momento, a sua esclusiva discrezione e per qualsiasi motivo, senza preavviso.
>
> Le informazioni sopra riportate sono solo di riferimento; GTokenTool non fornisce alcuna raccomandazione o garanzia su asset virtuali, prodotti o promozioni su questa piattaforma. Il prezzo degli asset virtuali è molto volatile e investire o negoziare asset virtuali comporta rischi elevati. **Investi con prudenza.**
