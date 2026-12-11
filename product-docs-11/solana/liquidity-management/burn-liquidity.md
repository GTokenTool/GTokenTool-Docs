---
description: Brucia gli LP o gli NFT di posizione nei pool Raydium / PumpSwap / Meteora e rinuncia per sempre al diritto di ritirare la liquidità; 0.01 SOL.
---

# Bruciare la liquidità di un pool Solana

Lo strumento **Brucia liquidità** di GTokenTool brucia, nei pool supportati, gli LP o gli NFT di posizione, eliminando per sempre il diritto sulla liquidità corrispondente. Le riserve restano nel pool per gli scambi, ma la quota bruciata non si potrà più ritirare.

La commissione di servizio è di **0.01 SOL** (in pagina: `Commissione 0.01 SOL`), a cui si aggiungono le commissioni di rete di Solana.

Pool supportati: **Raydium AMM V4, CPMM, CLMM, PumpSwap, Meteora DAMM V2**.

## Preparativi

1. Un portafoglio Solana ([come installare Phantom](https://docs.gtokentool.com/solana/auxiliary-tutorial/phantom-wallet-installation)) con dentro gli LP o le posizioni da bruciare.
2. **0.01 SOL** liberi per la commissione di servizio, più le commissioni di rete.
3. Il **tipo di pool** usato quando hai creato la posizione e la **valuta di quotazione** (SOL / USDT / USDC).
4. La certezza di voler rinunciare per sempre al ritiro: l'operazione non si annulla.

## Procedura

### 1. Apri la pagina e collega il portafoglio

Apri: [https://sol.gtokentool.com/zh-CN/liquidityManagement/burnToken](https://sol.gtokentool.com/zh-CN/liquidityManagement/burnToken)

Verifica lingua e **Solana Mainnet**, poi clicca "Connect".

<figure><img src="../../.gitbook/assets/en-solliq-burn-liquidity.png" alt="Modulo Brucia liquidità vuoto"><figcaption><p>Brucia liquidità (non connesso / commissione 0.01 SOL)</p></figcaption></figure>

### 2. Inserisci il token e scegli quotazione e tipo di pool

* Inserisci il **contratto del token** (puoi mettere anche l'indirizzo dell'LP o del pool: la pagina lo riconosce da sola).
* Scegli la valuta di quotazione: **SOL / USDT / USDC**.
* Scegli il tipo di pool: **V4 / CP / CL / PS / D2**, lo stesso usato alla creazione.

### 3. Controlla i dettagli della posizione

Quando l'abbinamento riesce vedi l'ID del pool, le informazioni sull'LP e il tuo saldo. Se la pagina dice che non ci sono posizioni, controlla di aver scelto il tipo e la quotazione giusti.

### 4. Imposta la quantità e conferma

* AMM V4 / CPMM / PumpSwap: puoi inserire una quantità di LP non superiore al saldo o usare **25% / 50% / 75% / 100%**.
* CLMM / DAMM V2: la posizione è un NFT e si brucia **per intero**, senza campo per la quantità parziale.

Verificata la commissione di **0.01 SOL**, invia e firma nel portafoglio.

{% hint style="danger" %}
Il burn è irreversibile: una volta bruciati gli LP o inviato l'NFT di posizione all'indirizzo di bruciatura, quella liquidità non si recupera più e non genera più commissioni.
{% endhint %}

## Risultato e cose da sapere

* Bruciare non è svuotare il pool: le riserve restano e la curva dei prezzi non cambia; a sparire è il tuo diritto sugli LP.
* Se vuoi solo riprendere i token, usa [Rimuovere liquidità](remove-liquidity.md) invece di bruciare.

## Domande frequenti

### D: Che differenza c'è tra bruciare e rimuovere?

**R:** Rimuovere restituisce SOL e token al portafoglio in proporzione; bruciare elimina il diritto sugli LP senza restituire il capitale ed è il modo per dimostrare che la liquidità "non si può ritirare".

### D: Posso bruciarne solo una parte?

**R:** Nei pool con LP sostituibili sì; con CLMM / DAMM V2 solo l'intera posizione.

### D: Quanto costa?

**R:** **0.01 SOL** di commissione di servizio per operazione, più le commissioni di rete.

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
