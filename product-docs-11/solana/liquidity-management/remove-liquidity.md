---
description: Ritira la liquidità dai pool diretti Raydium / PumpSwap / Meteora; 0.005 SOL per operazione.
---

# Rimuovere liquidità su Solana

Lo strumento **Rimuovi liquidità** di GTokenTool cerca la tua posizione nei pool diretti per «contratto del token + valuta di quotazione + tipo di pool» e, dopo la firma, riporta nel portafoglio i SOL e i token corrispondenti.

La commissione di servizio è di **0.005 SOL per operazione** (in pagina: `Commissione 0.005 SOL`), oltre alle commissioni di rete.

Supportati: **Raydium AMM V4, CPMM, CLMM, PumpSwap, Meteora DAMM V2**.

## Preparativi

1. Il portafoglio Solana che detiene la posizione ([come installare Phantom](https://docs.gtokentool.com/solana/auxiliary-tutorial/phantom-wallet-installation)), rete **Solana Mainnet**.
2. **0.005 SOL** liberi, più le commissioni di rete.
3. Il tipo di pool usato alla creazione e la valuta di quotazione (SOL / USDT / USDC).

## Procedura

### 1. Apri la pagina e collega il portafoglio

Apri: [https://sol.gtokentool.com/zh-CN/liquidityManagement/remove](https://sol.gtokentool.com/zh-CN/liquidityManagement/remove)

<figure><img src="../../.gitbook/assets/en-solliq-remove-liquidity.png" alt="Modulo Rimuovi liquidità vuoto"><figcaption><p>Rimuovi liquidità su Solana (non connesso / commissione 0.005 SOL)</p></figcaption></figure>

### 2. Indica token, quotazione e tipo di pool

Scegli lo stesso **V4 / CP / CL / PS / D2** usato alla creazione, poi inserisci il contratto del token e la quotazione. Lo strumento riconosce solo pool diretti dello stesso tipo.

### 3. Controlla la posizione e imposta la quantità

Dopo aver visto ID del pool, LP totali e il tuo saldo di LP:

* AMM / CPMM / PumpSwap: si ritira in **quantità di LP**, con le scorciatoie 25/50/75/100%.
* CLMM / DAMM V2: si ritira in percentuale da **0 a 100%**; con il 100% l'NFT di posizione viene chiuso.

### 4. Firma la conferma

Verificata la commissione di **0.005 SOL**, firma. Gli asset ritirati tornano sul portafoglio collegato. La pagina non anticipa l'importo esatto che riceverai: fa fede il regolamento on-chain.

## Risultato e cose da sapere

* Se non trova la posizione, quasi sempre la quotazione o il tipo di pool sono sbagliati, oppure la posizione è su un altro DEX.
* Se vuoi rinunciare per sempre al ritiro, usa invece [Bruciare la liquidità](burn-liquidity.md).
* Con più posizioni PumpSwap puoi usare la [rimozione in blocco](batch-remove-liquidity.md).

## Domande frequenti

### D: Prima di ritirare posso vedere quanto riprendo?

**R:** La pagina mostra pool e informazioni sugli LP; la quantità effettiva si calcola con le proporzioni del pool al momento dell'esecuzione.

### D: Oltre ai 0.005 SOL cos'altro si paga?

**R:** Le commissioni di rete e la commissione prioritaria su Solana, pagate dal portafoglio collegato.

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
