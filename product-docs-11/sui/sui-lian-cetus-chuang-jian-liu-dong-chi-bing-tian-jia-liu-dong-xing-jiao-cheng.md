---
description: "Creare un pool su Cetus: pool CLMM con liquidità iniziale."
---

# Creare un pool Cetus e aggiungere liquidità

Cetus è uno dei principali exchange decentralizzati dell'ecosistema Sui e usa un meccanismo simile a Uniswap V3, con il protocollo CLMM (concentrated liquidity market maker) come nucleo. Questa guida mostra il flusso completo per creare un pool su Cetus e versare la liquidità iniziale.

Attenzione: su Cetus non si possono creare pool AMM, solo pool CLMM.

## Video tutorial

{% embed url="https://www.youtube.com/watch?v=DC1uqo8N6UU" %}

## Preparativi

1. Sui Wallet (oggi Slush) installato e con il backup fatto: [Installare e usare Sui Wallet](sui-wallet-qian-bao-an-zhuang-shi-yong-jiao-cheng.md).
2. Abbastanza SUI nel portafoglio per il gas.
3. I due token che formeranno la coppia, con saldi sufficienti per la liquidità iniziale.

<figure><img src="../.gitbook/assets/en-sui3-cetus-home.png" alt=""><figcaption></figcaption></figure>

## Procedura

### 1. Collega il portafoglio

Apri il sito di Cetus: [https://app.cetus.zone/](https://app.cetus.zone/) e clicca "Collega portafoglio" in alto a destra.

<figure><img src="../.gitbook/assets/en-sui3-cetus-pools-connect.png" alt=""><figcaption></figcaption></figure>

Scegli l'app del portafoglio che usi:

<figure><img src="../.gitbook/assets/en-sui3-cetus-wallet-list.png" alt=""><figcaption></figcaption></figure>

A connessione avvenuta l'indirizzo compare in alto a destra. Clicca **Earn** → **Pools** in alto a sinistra, oppure apri direttamente [https://app.cetus.zone/pools](https://app.cetus.zone/pools):

{% embed url="https://app.cetus.zone/pools" %}

<figure><img src="../.gitbook/assets/en-sui3-cetus-earn-menu.png" alt=""><figcaption></figcaption></figure>

### 2. Entra nella pagina di creazione pool

<figure><img src="../.gitbook/assets/en-sui3-cetus-pools.png" alt=""><figcaption></figcaption></figure>

### 3. Scegli la coppia di token

<figure><img src="../.gitbook/assets/en-sui3-cetus-create-pool.png" alt=""><figcaption></figcaption></figure>

Per modificare la coppia clicca il token che vuoi cambiare e selezionane un altro; puoi cercarlo incollando l'indirizzo del token. Nell'esempio usiamo SUI e GToken (un token creato da noi).

<figure><img src="../.gitbook/assets/en-sui3-cetus-token-search.png" alt=""><figcaption></figcaption></figure>

Quando hai finito clicca continue per passare al passo successivo:

<figure><img src="../.gitbook/assets/en-sui3-cetus-fee-tier.png" alt=""><figcaption></figcaption></figure>

<figure><img src="../.gitbook/assets/en-sui3-cetus-price-range.png" alt=""><figcaption></figcaption></figure>

### 4. Scegli l'importo del deposito e versa i token nel pool

Indica l'importo da depositare: questi token entrano nel pool al momento della creazione.

<figure><img src="../.gitbook/assets/en-sui3-cetus-deposit-amounts.png" alt=""><figcaption></figcaption></figure>

Clicca create:

<figure><img src="../.gitbook/assets/en-sui3-cetus-create-button.png" alt=""><figcaption></figcaption></figure>

Ricontrolla i dati del pool appena impostati e, se tutto torna, clicca il pulsante di conferma:

<figure><img src="../.gitbook/assets/en-sui3-cetus-preview.png" alt=""><figcaption></figcaption></figure>

A questo punto il portafoglio chiede la conferma della transazione:

<figure><img src="../.gitbook/assets/image (462).png" alt=""><figcaption></figcaption></figure>

Confermando la transazione si completano creazione del pool e aggiunta della liquidità:

<figure><img src="../.gitbook/assets/image (463).png" alt=""><figcaption></figcaption></figure>

### 5. Cerca il pool appena creato

Torna alla pagina del primo passo, incolla l'indirizzo del token e clicca "Tutti i pool". Il frontend di Cetus impiega in genere circa 3 minuti a mostrare un pool nuovo:

<figure><img src="../.gitbook/assets/en-sui3-cetus-pool-search.png" alt=""><figcaption></figcaption></figure>

A quel punto trovi i dati del pool appena creato:

<figure><img src="../.gitbook/assets/en-sui3-cetus-pool-results.png" alt=""><figcaption></figcaption></figure>

## Risultato e cose da sapere

* Confermata la transazione il pool è creato e la liquidità entra al momento della conferma.
* Su Cetus si creano solo pool CLMM; se ti serve un pool AMM usa un'altra piattaforma.
* Un pool nuovo può comparire nel frontend con circa 3 minuti di ritardo: è normale.
* Il flusso avviene sulla piattaforma di terze parti Cetus, quindi gas e regole di creazione seguono quanto indica Cetus.

## Domande frequenti

### D: Perché non riesco a creare un pool AMM?

**R:** Cetus supporta solo pool CLMM a liquidità concentrata, non i pool AMM tradizionali; per un pool AMM serve una piattaforma che li supporti.

### D: Ho creato il pool ma il frontend non lo mostra?

**R:** Il frontend di Cetus ha circa 3 minuti di ritardo: aspetta e ricerca di nuovo l'indirizzo del token.

### D: L'importo depositato entra subito nel pool?

**R:** Sì. Al momento della conferma della transazione di creazione i token dell'importo indicato vengono versati nel pool.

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
