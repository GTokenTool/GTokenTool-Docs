---
description: La modalità "Dump" della pagina di capitalizzazione e il multithread nelle impostazioni avanzate.
---

# Vendita rapida multithread

Il "Dump" è una modalità della pagina "Capitalizzazione"; il "multithread" è un'opzione delle sue impostazioni avanzate. Non sono strumenti separati. I passaggi per scegliere la coppia, importare i portafogli e leggere il registro sono nella [guida al bot volume](jup-volume-bot.md). Puoi entrare anche dall'[ingresso Raydium](raydium-volume-bot.md) e poi scegliere "Dump".

## Preparativi

1. Un computer o un telefono con un portafoglio Solana installato ([come installare Phantom](../auxiliary-tutorial/phantom-wallet-installation.md)).
2. Prima scegli token di destinazione, token di base e DEX come nella guida principale, e importa i portafogli. Il dump è una vendita: nei portafogli servono abbastanza token di destinazione e SOL per le commissioni.
3. I costi sono quelli delle altre modalità: **0.001 SOL per ogni operazione di portafoglio** (**0.0001 SOL** per i membri), più commissioni di rete, commissione prioritaria, costi del venue e slippage.
4. Durante l'esecuzione la pagina deve restare aperta.
5. "Vendi tutto" nell'elenco portafogli è un altro pulsante e serve a vendere il token di destinazione presente nei portafogli scelti. Qui parliamo della modalità "Dump" e non abbiamo usato "Vendi tutto".

## Procedura

### 1. Apri la capitalizzazione e scegli token e portafogli

Apri [https://sol.gtokentool.com/zh-CN/market/jupMarket](https://sol.gtokentool.com/zh-CN/market/jupMarket) oppure usa l'[ingresso Raydium](https://sol.gtokentool.com/zh-CN/market/jupMarket?dex=0). Clicca **Connect** in alto a destra e verifica che la rete sia **Solana Mainnet**. Gli screenshot di questa guida mostrano lo stato vuoto senza portafoglio collegato.

In "Coppia" scegli token di destinazione e token di base, in "DEX" il pool giusto e in "Elenco portafogli" clicca "Importa portafoglio". I passaggi completi sono nella [guida al bot volume](jup-volume-bot.md).

### 2. Scegli "Dump" e imposta l'importo

In "Modalità" seleziona "Dump". L'importo predefinito è "Fisso" 1000, senza suffisso SOL nello screenshot; puoi passare a "Tutto", "Casuale" o "Percentuale casuale". Inserisci la quantità che vuoi davvero vendere e non trattare 1000 come un default valido per ogni token.

Qui non c'è un campo "prezzo obiettivo", né controlli RaydiumV2, RaydiumV3 o un "tipo di pool" separato.

Intervallo di esecuzione (secondi) da 0 a 1, slippage (%) 10, GAS predefinito "Default" con valore 500000. Le impostazioni avanzate sono chiuse di default: multithread, più token insieme, numero di cicli. La descrizione recita: "Le funzioni facoltative sono tutte qui, chiuse per impostazione predefinita; se non ti servono, non toccarle."

<figure><img src="../../.gitbook/assets/en-solmkt-raydium-dump.png" alt="Parametri predefiniti del Dump, multithread spento"><figcaption><p>Scegli "Dump". L'importo fisso predefinito è 1000 e il multithread è spento</p></figcaption></figure>

### 3. Se devi inviare più operazioni insieme, attiva il multithread

Attivando "Multithread" nelle impostazioni avanzate compare "1 voce attiva". Appaiono "Multithread (più transazioni in parallelo)", con valore predefinito 4, e "Intervallo tra le operazioni (secondi)", da 3 a 4. La nota in pagina spiega che con il multithread più worker scelgono portafogli a caso e operano ciascuno al proprio intervallo casuale.

Se non ti servono più invii in parallelo, lascia il multithread spento.

<figure><img src="../../.gitbook/assets/en-solmkt-raydium-multithread.png" alt="Multithread attivo nel Dump, valore 4, intervallo 3-4 secondi"><figcaption><p>Attivato il multithread compare "1 voce attiva": 4 transazioni in parallelo, intervallo 3-4 secondi</p></figcaption></figure>

### 4. Clicca "Avvia" e lascia la pagina aperta

In "Registro esecuzione" clicca "Avvia"; per fermare, "Ferma". Se non hai scelto il token, "Prezzo attuale" può mostrare $ NaN. A destra compare "Commissione: 0.001 SOL". Durante l'esecuzione la pagina deve restare aperta. Questa guida non include screenshot dei risultati.

<figure><img src="../../.gitbook/assets/en-solmkt-raydium-logs.png" alt="Registro esecuzione: avvia, ferma, commissione 0.001 SOL"><figcaption><p>Clicca "Avvia". La commissione è 0.001 SOL</p></figcaption></figure>

## Risultato e cose da sapere

* "Dump" e "multithread" stanno nella stessa pagina "Capitalizzazione", non sono strumenti separati.
* La modalità Dump attuale non ha un campo "prezzo obiettivo", né controlli RaydiumV2, RaydiumV3 o un "tipo di pool" separato.
* Ogni operazione di portafoglio costa **0.001 SOL** di commissione di servizio (**0.0001 SOL** per i membri); a parte restano commissioni di rete, commissione prioritaria, costi del venue e slippage.
* Durante l'esecuzione la pagina deve restare aperta. Chiusa la scheda, nessun server continua a piazzare ordini.
* Ogni operazione è una transazione on-chain reale. Prima di avviare controlla quantità da vendere, slippage e saldi dei portafogli.

## Domande frequenti

### D: In che unità è l'importo predefinito 1000 del Dump?

**R:** Oggi il default è "Fisso" 1000 e nello screenshot il campo non ha il suffisso SOL. Inserisci la quantità che vuoi vendere e non considerare 1000 un valore valido per ogni token. Puoi anche passare a "Tutto", "Casuale" o "Percentuale casuale".

### D: Qual è il valore predefinito del multithread?

**R:** Attivando il multithread, "Multithread (più transazioni in parallelo)" vale 4 e "Intervallo tra le operazioni (secondi)" va da 3 a 4. Se non ti servono invii in parallelo, lascialo spento.

### D: "Vendi tutto" e "Dump" sono la stessa cosa?

**R:** No. "Vendi tutto" è un pulsante dell'elenco portafogli e vende il token di destinazione presente nei portafogli selezionati. Il "Dump" è una modalità di esecuzione in cui imposti importo e intervallo e, se serve, attivi il multithread.

### D: Quanto costa e cosa succede se chiudo la pagina?

**R:** **0.001 SOL** per ogni operazione di portafoglio (**0.0001 SOL** per i membri), più commissioni di rete, prioritarie, costi del venue e slippage. Uscendo dalla pagina il ciclo si ferma e nessun server continua a piazzare ordini.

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
