---
description: "Scegli Raydium AMM V4 nella pagina unica di creazione liquidità: crea il mercato OpenBook e inietta la liquidità; 0.08 SOL per pool."
---

# Creare liquidità Raydium AMM (creare il pool)

Lo strumento **Crea pool di liquidità** di GTokenTool raccoglie in un'unica pagina la creazione di pool su più piattaforme: colleghi il portafoglio, scegli il tipo di pool "**AMM V4**", inserisci coppia e quantità (o prezzo) e firmi. L'ingresso attuale è sempre [CreatePool](https://sol.gtokentool.com/zh-CN/liquidityManagement/CreatePool); qui vediamo solo il flusso **AMM V4**. La commissione di servizio è di **0.08 SOL per pool**, una volta sola alla creazione. A parte restano le commissioni di creazione pool della piattaforma di trading e il rent degli account: sulla mainnet, oltre alla liquidità quotata, conviene tenere pronti circa **0.80 SOL** in totale (compresa la creazione automatica del mercato); sul testnet, dove Raydium applica commissioni più alte, si può arrivare a circa **1.65 SOL**. Raydium **AMM V4** è quello che nella documentazione compare anche come AMM V2/V4 o "pool standard": è sempre la stessa famiglia di AMM classici.

## Video tutorial

{% embed url="https://youtu.be/N6rQNz1uoxw" %}

{% embed url="https://youtu.be/pGsl0PbSzCY" %}

## Preparativi

1. Un portafoglio Solana ([come installare Phantom](https://docs.gtokentool.com/solana/auxiliary-tutorial/phantom-wallet-installation)) collegato a **Solana Mainnet**.
2. Nel portafoglio **0.08 SOL per pool** per la commissione di servizio, più i costi di creazione on-chain descritti sotto e un po' di SOL per le commissioni di rete.
3. Il **token da mettere in pool** (SPL fungibile o Token-2022; gli NFT non possono creare pool) e il saldo della valuta di quotazione.
4. Oltre alla liquidità quotata, AMM V4 richiede circa **0.65 SOL** (rent degli account OpenBook/pool, commissione di piattaforma e gas); sulla mainnet il totale è di solito intorno a **0.80 SOL**, a cui si aggiungono i token di quotazione che depositi. Fa fede la pagina.
5. Connessione stabile (se serve, VPN o acceleratore).

## Procedura

### 1. Apri la pagina e collega il portafoglio

Apri: [https://sol.gtokentool.com/zh-CN/liquidityManagement/CreatePool](https://sol.gtokentool.com/zh-CN/liquidityManagement/CreatePool)

In alto a destra verifica lingua e rete **Solana Mainnet**, poi clicca "Connect" e collega il portafoglio che contiene i token.

<figure><img src="../../.gitbook/assets/en-solliq-createpool-amm-v4.png" alt="CreatePool AMM V4 vuoto"><figcaption><p>Crea pool di liquidità · Raydium AMM V4 (commissione: 0.08 SOL per pool)</p></figcaption></figure>

### 2. Scegli il tipo di pool "AMM V4"

Tra le opzioni in alto seleziona **AMM V4**. Ogni opzione corrisponde a un DEX e a contratti di pool diversi: le posizioni non sono intercambiabili.

AMM V4 **crea da solo il mercato OpenBook** durante la creazione: non serve creare nulla a parte né compilare un Market ID.

### 3. Scegli la coppia e compila i parametri

* **Quantità del token base**: quanto token vuoi mettere, senza superare il saldo
* **Quantità del token di quotazione**: la parte in SOL/USDC e simili, senza superare il saldo
* **Prezzo iniziale**: calcolato dal rapporto tra le due quantità; controllalo con attenzione prima di firmare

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

### D: Raydium AMM supporta Token-2022?

**R:** L'AMM V4 classico è pensato più per token SPL standard; con Token-2022 conviene scegliere **CPMM** o un altro pool compatibile.

### D: Cosa succede se la liquidità iniziale è troppo bassa?

**R:** Se il lato di quotazione è troppo piccolo Raydium può rifiutare la creazione (per esempio con l'errore 0x39): aumenta le quantità, almeno sul lato di quotazione.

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
