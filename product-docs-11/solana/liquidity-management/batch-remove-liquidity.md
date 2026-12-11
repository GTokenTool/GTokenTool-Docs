---
description: Ritira in blocco le posizioni LP PumpSwap del portafoglio; 0.001 SOL per ogni posizione selezionata.
---

# Rimuovere liquidità in blocco su Solana

Lo strumento **Rimuovi liquidità in blocco** di GTokenTool analizza le posizioni LP **PumpSwap** del portafoglio collegato e permette di ritirarne più d'una insieme. Le quote bloccate non vengono incluse nella rimozione in blocco: vanno gestite alla scadenza da Gestisci blocchi.

La commissione di servizio è di **0.001 SOL per ogni posizione selezionata** (riepilogo in pagina: `Commissione 0.001 SOL × N`), oltre alle commissioni di rete.

## Preparativi

1. Un portafoglio con LP PumpSwap ([come installare Phantom](https://docs.gtokentool.com/solana/auxiliary-tutorial/phantom-wallet-installation)), rete **Solana Mainnet**.
2. `0.001 SOL × numero di posizioni` liberi, più le commissioni di rete.
3. Se devi ritirare una sola posizione non PumpSwap, usa [Rimuovere liquidità](remove-liquidity.md).

## Procedura

### 1. Apri la pagina e collega il portafoglio

Apri: [https://sol.gtokentool.com/zh-CN/liquidityManagement/batchRemove](https://sol.gtokentool.com/zh-CN/liquidityManagement/batchRemove)

<figure><img src="../../.gitbook/assets/liq-05-batch-remove-form.png" alt="Rimozione in blocco vuota"><figcaption><p>Rimuovere liquidità in blocco (posizioni 0 / commissione 0.001 SOL × 0)</p></figcaption></figure>

### 2. Guarda il riepilogo e l'elenco delle posizioni

Dopo il collegamento la pagina elenca le posizioni PumpSwap con saldo LP maggiore di zero, distinguendo quelle ritirabili, parzialmente bloccate e del tutto bloccate. Gli LP bloccati non entrano nella rimozione in blocco.

### 3. Spunta le posizioni da ritirare

Ogni posizione si spunta singolarmente. La pagina in blocco ritira **tutti** gli LP delle posizioni scelte, non una parte: per un ritiro parziale usa la pagina a pool singolo.

### 4. Controlla il riepilogo e firma

Verificati "selezionati" e "commissione 0.001 SOL × N", avvia l'operazione e conferma nel portafoglio. Di solito ogni pool è una transazione a sé e il portafoglio può chiedere più firme consecutive.

## Risultato e cose da sapere

* I SOL e i token ritirati tornano sul portafoglio collegato.
* Gli LP bloccati vanno ripresi alla scadenza da [Gestisci blocchi](https://sol.gtokentool.com/zh-CN/locks/managementLock).

## Domande frequenti

### D: Posso sceglierne solo alcune?

**R:** Sì, con le caselle di selezione.

### D: Perché ci sono più transazioni?

**R:** Ogni pool va on-chain per conto suo; la pagina le invia una dopo l'altra.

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
