---
description: Come aggiungere liquidità su Uniswap V3 su Arbitrum, impostando commissioni, intervallo di prezzo e confermando la posizione.
---

# Aggiungere liquidità su Arbitrum

Arbitrum è un Layer 2 di Ethereum e il gas costa meno che sulla mainnet. Su Arbitrum Uniswap è deployato in V3: qui aggiungiamo una posizione di liquidità concentrata con Uniswap V3.

## Preparativi

1. Un portafoglio EVM ([come installare MetaMask](https://docs.gtokentool.com/fu-zhu-xin-xi/metamask-installation)), impostato su Arbitrum One.
2. ETH nel portafoglio per il gas su Arbitrum e le due valute da mettere nel pool.
3. Coppia, livello di commissione e intervallo di prezzo già decisi.
4. I token con dividendi, imposta sul trasferimento o meccanismi simili non vanno messi su Uniswap V3: usa SushiSwap V2.

## Passaggi

### 1. Connetti il portafoglio e apri i pool V3

Apri la [pagina di scambio di Uniswap](https://app.uniswap.org/swap?chain=arbitrum), porta la rete del portafoglio su Arbitrum, connetti il portafoglio e poi apri la pagina dei pool V3.

<figure><img src="../.gitbook/assets/en-solb-arbitrum-swap-page.png" alt=""><figcaption><p>Connettiti alla rete Arbitrum</p></figcaption></figure>

### 2. Crea una nuova posizione

Clicca "New position" e scegli i due token con cui vuoi fornire liquidità.

<figure><img src="../.gitbook/assets/en-solb-arbitrum-create-pair.png" alt=""><figcaption><p>Crea una nuova posizione</p></figcaption></figure>

### 3. Inserisci l'intervallo di prezzo

Imposta Min Price e Max Price. Più l'intervallo è stretto, più alta è l'efficienza del capitale, ma più facilmente il prezzo ne esce.

<figure><img src="../.gitbook/assets/en-solb-arbitrum-price-range.png" alt=""><figcaption><p>Imposta l'intervallo di prezzo</p></figcaption></figure>

### 4. Scegli il livello di commissione

0,05% va bene per le coppie di stablecoin, 0,3% per gli asset normali, 1% per quelli di nicchia.

<figure><img src="../.gitbook/assets/en-solb-arbitrum-fee-tier.png" alt=""><figcaption><p>Scegli la commissione</p></figcaption></figure>

### 5. Inserisci le quantità dei due lati

Segui le indicazioni della pagina e inserisci le quantità dei due token, controllando rapporto e anteprima della posizione.

<figure><img src="../.gitbook/assets/en-solb-arbitrum-deposit-amounts.png" alt=""><figcaption><p>Inserisci le quantità</p></figcaption></figure>

### 6. Autorizza e invia

La prima volta che usi una valuta devi autorizzarla; poi conferma l'aggiunta nel portafoglio. A operazione riuscita l'NFT della posizione compare nella pagina dei pool.

<figure><img src="../.gitbook/assets/en-solb-arbitrum-review-deposit.png" alt=""><figcaption><p>Conferma l'aggiunta</p></figcaption></figure>

Per ritirare la liquidità si passa dalla gestione della posizione nella stessa pagina dei pool.

## Risultati e cose da sapere

* Su Arbitrum Uniswap esiste solo in V3, non c'è V2; se ti serve la logica V2, usa SushiSwap V2.
* La posizione V3 è un NFT; quando il prezzo esce dall'intervallo smette di generare commissioni e può restare con un solo asset.
* I token con dividendi, imposta sul trasferimento o meccanismi simili non vanno su V3: rischiano di non funzionare.
* Aggiunta, autorizzazione e ritiro costano gas su Arbitrum: controlla rete e indirizzo del contratto prima di confermare.

## Domande frequenti

### D: Perché su Arbitrum non c'è Uniswap V2?

**R:** Uniswap su Arbitrum ha deployato solo la V3. Se ti serve il modello V2, usa un DEX che lo supporta, come SushiSwap V2.

### D: Come imposto l'intervallo di prezzo?

**R:** In base alla tua view sul prezzo. Un intervallo stretto aumenta l'efficienza del capitale ma smette di incassare appena il prezzo esce; uno largo richiede meno attenzione, ma rende meno.

### D: Dopo il ritiro l'NFT resta?

**R:** L'NFT della posizione V3 può restare, ma viene mostrato come non attivo e non genera più commissioni.

### D: Posso usare un token con dividendi?

**R:** Meglio di no. Uniswap V3 va bene solo per i token standard; quelli con meccanismi particolari richiedono un pool V2.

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
