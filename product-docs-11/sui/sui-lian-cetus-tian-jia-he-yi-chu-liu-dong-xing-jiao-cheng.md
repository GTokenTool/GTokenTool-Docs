---
description: "Aggiungere e rimuovere liquidità su Cetus: aumenti o riduci la posizione in un pool esistente."
---

# Aggiungere e rimuovere liquidità su Cetus

Questa guida mostra come aggiungere o rimuovere liquidità in un pool Cetus già esistente. Prima di operare controlla che il portafoglio sia collegato alla rete giusta e che il saldo basti a coprire il gas.

## Video tutorial

{% embed url="https://www.youtube.com/watch?v=DC1uqo8N6UU" %}

## Preparativi

1. Sui Wallet (oggi Slush) installato e con il backup fatto: [Installare e usare Sui Wallet](sui-wallet-qian-bao-an-zhuang-shi-yong-jiao-cheng.md).
2. Portafoglio sulla Mainnet e abbastanza SUI per il gas.
3. I token da depositare, oppure una posizione già aperta nel pool.

## Procedura

### 1. Guarda il pool

Apri [https://app.cetus.zone/pools](https://app.cetus.zone/pools):

{% embed url="https://app.cetus.zone/pools" %}

Incolla l'indirizzo del token e clicca "Tutti i pool":

<figure><img src="../.gitbook/assets/en-sui3-cetus-pool-search.png" alt=""><figcaption></figcaption></figure>

Trovi i dati del pool creato: clicca la riga per aprire la pagina di dettaglio.

<figure><img src="../.gitbook/assets/en-sui3-cetus-pool-results.png" alt=""><figcaption></figcaption></figure>

<figure><img src="../.gitbook/assets/en-sui3-cetus-pool-liquidity.png" alt=""><figcaption></figcaption></figure>

<figure><img src="../.gitbook/assets/image (468).png" alt=""><figcaption></figcaption></figure>

### 2. Aggiungi liquidità

Di norma va bene lo slippage predefinito. Scegli l'importo da aggiungere, clicca add liquidity e conferma la transazione nel portafoglio: l'aggiunta è fatta.

<figure><img src="../.gitbook/assets/en-sui3-cetus-add-amounts.png" alt=""><figcaption></figcaption></figure>

<figure><img src="../.gitbook/assets/image (470).png" alt=""><figcaption></figcaption></figure>

### 3. Rimuovi liquidità

Anche qui lo slippage predefinito va bene: puoi indicare una quantità precisa (i token che vuoi riprendere) oppure rimuovere in percentuale.

Fatta la scelta clicca il pulsante in basso e conferma nel portafoglio: la rimozione è completata.

<figure><img src="../.gitbook/assets/image (471).png" alt=""><figcaption></figcaption></figure>

<figure><img src="../.gitbook/assets/image (472).png" alt=""><figcaption></figcaption></figure>

## Risultato e cose da sapere

* Confermata la transazione nel portafoglio, aggiunta o rimozione vanno subito on-chain; la variazione di posizione si vede nella pagina del pool su Cetus.
* Controlla che la rete del portafoglio sia la stessa del pool e che il saldo copra il gas.
* Il flusso avviene sulla piattaforma di terze parti Cetus: slippage, livelli di commissione e regole seguono quanto indica Cetus.
* Prima di rimuovere controlla quantità e percentuale: dopo la conferma on-chain non si torna indietro.

## Domande frequenti

### D: L'aggiunta di liquidità è fallita, cosa faccio?

**R:** Di solito dipende da saldo insufficiente, rete non allineata o slippage troppo basso: ricarica il saldo, allinea la rete o alza un po' lo slippage e riprova.

### D: Posso rimuovere solo una parte della liquidità?

**R:** Sì. Puoi rimuovere una quantità precisa oppure una percentuale.

### D: Perché ricevo meno token del previsto?

**R:** Dipende dal prezzo del pool e dallo slippage: fa fede il risultato della transazione on-chain.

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
