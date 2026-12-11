---
description: Come creare e rimuovere liquidità sull'interfaccia ufficiale di Raydium nella vecchia versione (V2 / AMM); meglio usare CreatePool di GTokenTool.
---

# Aggiungere e rimuovere liquidità su Raydium V2

Questa guida descrive a grandi linee come creare e rimuovere un pool sulla **vecchia interfaccia di liquidità ufficiale di Raydium** (spesso chiamata V2 / AMM standard, che si appoggia ai mercati OpenBook). Se usi soprattutto GTokenTool, conviene passare direttamente dalla pagina di creazione pool della piattaforma: costi e passaggi sono quelli indicati online.

## Preparativi

1. Un portafoglio Solana come Phantom, rete mainnet.
2. Di solito il token di destinazione deve aver già **rinunciato all'autorità di congelamento** (altrimenti la creazione ufficiale del pool può restituire `freeze authority enabled`). Puoi farlo da [Gestione token](https://sol.gtokentool.com/zh-CN/Token/management).
3. Se passi dalla vecchia interfaccia V2 serve in genere un **OpenBook Market ID**. Su GTokenTool è meglio usare [CreatePool](https://sol.gtokentool.com/zh-CN/liquidityManagement/CreatePool) scegliendo **AMM V4**: la procedura crea il mercato da sola e non devi tenere a portata la pagina su "creare/cercare il Market ID".
4. Tieni da parte le commissioni di creazione ufficiali, il rent del mercato e le commissioni di rete (gli importi cambiano con la configurazione di Raydium/OpenBook: fa fede quanto mostra ogni pagina).

## Procedura

### Strada consigliata: creare il pool in un unico posto con GTokenTool

Apri [https://sol.gtokentool.com/zh-CN/liquidityManagement/CreatePool](https://sol.gtokentool.com/zh-CN/liquidityManagement/CreatePool), scegli **AMM V4** (o CPMM e simili) e segui la guida corrispondente in [Gestione liquidità](../liquidity-management/). La commissione di servizio è di **0.08 SOL per pool**.

### Creare il pool sull'interfaccia ufficiale V2 (supporto)

1. Con il Market ID pronto, apri la pagina di liquidità di Raydium (domini e ingressi ufficiali possono cambiare: fai riferimento alla navigazione attuale di [raydium.io](https://raydium.io); la vecchia documentazione citava spesso `v2.raydium.io/pools`). Se non hai salvato il Market ID, cerca l'hash di creazione su un explorer Solana e recuperalo dai dettagli della transazione:

<figure><img src="../../.gitbook/assets/en-solaux-raydium2-market-id-explorer.png" alt=""><figcaption></figcaption></figure>

2. Collega il portafoglio, crea il pool e inserisci l'OpenBook Market ID.

<figure><img src="../../.gitbook/assets/en-solaux-raydium2-pools-connect.png" alt=""><figcaption></figcaption></figure>

<figure><img src="../../.gitbook/assets/en-solaux-raydium2-create-pool-type.png" alt=""><figcaption></figcaption></figure>

3. Imposta le quantità dei due lati e l'orario di apertura, poi conferma l'inizializzazione. Di solito il portafoglio chiede di approvare **più** transazioni: se ne salti una, l'operazione fallisce.

<figure><img src="../../.gitbook/assets/en-solaux-raydium2-amm-amounts.png" alt=""><figcaption></figcaption></figure>

4. Salva l'ID dell'AMM e del pool. Se l'orario di apertura non è ancora arrivato, la posizione può non comparire nell'interfaccia.

### Rimuovere liquidità dall'interfaccia ufficiale

1. In "Liquidity / Portfolio" di Raydium trova la tua posizione.

<figure><img src="../../.gitbook/assets/en-solaux-raydium2-portfolio-positions.png" alt=""><figcaption></figcaption></figure>

2. Scegli di rimuovere, inserisci la quantità o la percentuale di LP (MAX per tutto) e conferma nel portafoglio.

<figure><img src="../../.gitbook/assets/en-solaux-raydium2-pool-position.png" alt=""><figcaption></figcaption></figure>

<figure><img src="../../.gitbook/assets/en-solaux-raydium2-remove-liquidity.png" alt=""><figcaption></figcaption></figure>

In alternativa puoi usare [Rimuovere liquidità](https://sol.gtokentool.com/zh-CN/liquidityManagement/remove) di GTokenTool (commissione **0.005 SOL**).

## Risultato e cose da sapere

* Ogni tanto l'interfaccia ufficiale si impunta: è normale. Se non risponde per molto, aggiorna, cambia nodo o passa a GTokenTool.
* Su Solana "bloccare il pool" si fa di solito [bruciando gli LP](../liquidity-management/burn-liquidity.md) o [creando un blocco](../lock/create-lock.md), non con le piattaforme centralizzate di lock.

## Domande frequenti

### D: Compare "base token freeze authority enabled"?

**R:** Rinuncia all'autorità di congelamento e poi crea il pool.

### D: Compare "base lot size is zero"?

**R:** Il saldo del lato di quotazione è insufficiente o la quantità troppo bassa: aumenta i token di quotazione.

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
