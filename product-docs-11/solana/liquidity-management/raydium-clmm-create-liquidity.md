---
description: Scegli Raydium CLMM (liquidità concentrata) nella pagina unica di creazione liquidità; 0.08 SOL per pool.
---

# Aggiungere liquidità stablecoin (CLMM) su Solana

Lo strumento **Crea pool di liquidità** di GTokenTool raccoglie in un'unica pagina la creazione di pool su più piattaforme: colleghi il portafoglio, scegli il tipo di pool "**CLMM pool stabile**", inserisci coppia e quantità (o prezzo) e firmi. L'ingresso attuale è sempre [CreatePool](https://sol.gtokentool.com/zh-CN/liquidityManagement/CreatePool); qui vediamo solo il flusso **CLMM pool stabile**. La commissione di servizio è di **0.08 SOL per pool**, una volta sola alla creazione. A parte restano le commissioni di creazione e il rent degli account della piattaforma di trading: circa **0.15 SOL** ufficiali, con un margine consigliato di **0.25 SOL** circa. Raydium **CLMM** è la liquidità concentrata: fornisci liquidità intorno a una fascia di prezzo e puoi usare anche un pool a token singolo (depositi solo il token di progetto).

## Tutorial video

{% embed url="https://youtu.be/cGobK9dgxZ4" %}

## Preparativi

1. Un portafoglio Solana ([come installare Phantom](https://docs.gtokentool.com/solana/auxiliary-tutorial/phantom-wallet-installation)) collegato a **Solana Mainnet**.
2. Nel portafoglio **0.08 SOL per pool** per la commissione di servizio, più i costi on-chain descritti sotto e un po' di SOL per le commissioni di rete.
3. Il **token da mettere in pool** (SPL fungibile o Token-2022; gli NFT non possono creare pool) e il saldo della valuta di quotazione.
4. Per CLMM la creazione ufficiale costa circa **0.15 SOL**: conviene tenere pronti intorno a **0.25 SOL** in totale più gli 0.08 di piattaforma, come indicato in pagina.
5. Connessione stabile (se serve, VPN o acceleratore).

## Procedura

### 1. Apri la pagina e collega il portafoglio

Apri: [https://sol.gtokentool.com/zh-CN/liquidityManagement/CreatePool](https://sol.gtokentool.com/zh-CN/liquidityManagement/CreatePool)

In alto a destra verifica lingua e rete **Solana Mainnet**, poi clicca "Connect" e collega il portafoglio che contiene i token.

<figure><img src="../../.gitbook/assets/en-solliq-createpool-clmm-stable.png" alt="CreatePool CLMM vuoto"><figcaption><p>Crea pool di liquidità · Raydium CLMM pool stabile (commissione: 0.08 SOL per pool)</p></figcaption></figure>

### 2. Scegli il tipo di pool "CLMM pool stabile"

Tra le opzioni in alto seleziona **CLMM pool stabile**. Ogni opzione corrisponde a un DEX e a contratti di pool diversi: le posizioni non sono intercambiabili.

Con CLMM devi indicare il **prezzo iniziale** e le quantità, e capire bene la fascia di prezzo: le commissioni si incassano solo finché il prezzo resta dentro la tua fascia.

### 3. Scegli la coppia e compila i parametri

* **Prezzo iniziale**: quanto vale 1 token di progetto in token di quotazione
* **Quantità da depositare**: come richiesto in pagina; con il pool a token singolo depositi solo il token di progetto
* **Fascia di commissione**: scegli tra quelle proposte in pagina

### 4. Verifica le commissioni, crea e firma

La riga dei costi mostra la commissione di servizio (**0.08 SOL per pool**). Verificati prezzo iniziale e quantità, clicca per confermare e firma nel portafoglio.

{% hint style="warning" %}
Appena creato, il pool è subito scambiabile. Le prime volte usa solo fondi che puoi permetterti di perdere; se un Token-2022 ha estensioni non supportate dalla piattaforma, la pagina blocca l'operazione prima della firma.
{% endhint %}

### 5. Salva i dati del pool

A creazione riuscita salva l'**indirizzo del pool** e la firma della transazione, verifica che il portafoglio abbia ricevuto gli LP o l'NFT di posizione e solo dopo valuta di aggiungere liquidità, bloccare o bruciare.

## Risultato e cose da sapere

* Commissione di servizio **0.08 SOL** per pool, più costi di creazione on-chain e commissioni di rete.
* Creare il pool non equivale a bloccarlo: puoi ritirare con [Rimuovere liquidità](remove-liquidity.md); se vuoi dimostrare che la liquidità "non si ritira", usa [Bruciare la liquidità](burn-liquidity.md) o [Creare un blocco](../lock/create-lock.md).
* Una posizione creata su una piattaforma non si vede dall'ingresso di un'altra.

## Domande frequenti

### D: Quanto costa creare un pool di liquidità?

**R:** La piattaforma applica **0.08 SOL per pool** una volta sola. A parte restano commissioni di creazione e rent del DEX scelto e le commissioni di rete: trovi il dettaglio nei preparativi di questa pagina e nelle note in pagina.

### D: È supportato Token-2022?

**R:** Sono supportati SPL fungibili e Token-2022, ma le piattaforme di trading accettano solo le estensioni in whitelist; le altre vengono rifiutate prima della creazione. Gli NFT (decimali 0, quantità 1) non possono creare pool.

### D: Devo creare prima un Market ID OpenBook?

**R:** Con **AMM V4** lo crea la procedura di creazione, senza compilare nulla. CPMM / CLMM / DLMM / DAMM V2 / PumpSwap / Orca non usano mercati OpenBook.

### D: Creando il pool i token restano bloccati per sempre?

**R:** No. Ricevi gli LP o l'NFT di posizione e puoi rimuovere la liquidità quando vuoi. Solo bruciare gli LP o usare lo strumento di blocco limita il ritiro.

### D: Cos'è un pool a token singolo?

**R:** Ti permette di depositare solo il token di progetto entro una fascia di prezzo: l'altro lato si forma con gli scambi. Impegna meno capitale, ma dipende dal fatto che il prezzo resti nella fascia.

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

