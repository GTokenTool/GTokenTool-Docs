---
description: La modalità "Volume anti-sandwich" della pagina di capitalizzazione, con token usato come commissione e flash loan.
---

# Volume anti-sandwich Pump.fun

Il "Volume anti-sandwich" è una modalità della pagina "Capitalizzazione", non un indirizzo a sé. I passaggi per scegliere la coppia, importare i portafogli, impostare l'intervallo e leggere il registro sono gli stessi della [guida al bot volume](jup-volume-bot.md): qui aggiungiamo solo i campi che questa modalità introduce.

Puoi entrare dall'ingresso [https://sol.gtokentool.com/zh-CN/market/jupMarket](https://sol.gtokentool.com/zh-CN/market/jupMarket) oppure dall'[ingresso Raydium](raydium-volume-bot.md) e poi selezionare "Volume anti-sandwich" in "Modalità".

## Video tutorial

{% embed url="https://youtu.be/uO_NzeIGos8" %}

## Preparativi

1. Un computer o un telefono con un portafoglio Solana installato ([come installare Phantom](../auxiliary-tutorial/phantom-wallet-installation.md)).
2. Prima scegli token di destinazione, token di base e DEX come spiegato nella [guida al bot volume](jup-volume-bot.md), e importa i portafogli.
3. I portafogli importati devono avere SOL per commissione di servizio, commissioni di rete e commissione prioritaria; per i buy servono anche token di base sufficienti.
4. I costi sono quelli delle altre modalità: **0.001 SOL per ogni operazione di portafoglio** (**0.0001 SOL** per i membri), più commissioni di rete, commissione prioritaria, costi del venue e slippage.
5. Durante l'esecuzione la pagina deve restare aperta.

## Procedura

### 1. Apri la capitalizzazione, scegli token, DEX e portafogli

Apri [https://sol.gtokentool.com/zh-CN/market/jupMarket](https://sol.gtokentool.com/zh-CN/market/jupMarket) (DEX predefinito PumpFun AMM) oppure usa l'[ingresso Raydium](raydium-volume-bot.md). Clicca **Connect** in alto a destra e verifica che la rete sia **Solana Mainnet**. Gli screenshot di questa guida mostrano lo stato vuoto senza portafoglio collegato.

In "Coppia" scegli token di destinazione e token di base, in "DEX" il pool giusto e in "Elenco portafogli" clicca "Importa portafoglio". Screenshot e spiegazione completa sono nella guida principale.

### 2. Scegli "Volume anti-sandwich" e controlla i campi

In "Modalità" seleziona "Volume anti-sandwich". Le opzioni di importo sono le stesse del Pump: "Fisso" 0.01 SOL per impostazione predefinita, oppure "Tutto", "Casuale", "Percentuale casuale". Intervallo di esecuzione (secondi) da 0 a 1, slippage (%) 10, GAS predefinito "Default" con valore 500000.

La pagina suggerisce di abbassare il GAS nel volume anti-sandwich e, se sei già stato preso in un sandwich, di alzarlo a 2-3 milioni. Regolati sulla situazione reale: non tenere i valori predefiniti per abitudine.

Le impostazioni avanzate sono chiuse di default: multithread, più token insieme, token usato come commissione, flash loan, numero di cicli. Rispetto al Pump, "token usato come commissione" e "flash loan" sono le voci in più. La descrizione recita: "Le funzioni facoltative sono tutte qui, chiuse per impostazione predefinita; se non ti servono, non toccarle."

<figure><img src="../../.gitbook/assets/en-solmkt-jup-mode-snipe.png" alt="Modalità Volume anti-sandwich: importo, parametri, token come commissione e flash loan"><figcaption><p>Scegli "Volume anti-sandwich". Nelle impostazioni avanzate compaiono "token usato come commissione" e "flash loan", chiuse di default</p></figcaption></figure>

### 3. Clicca "Avvia" e lascia la pagina aperta

In "Registro esecuzione" clicca "Avvia"; per fermare, "Ferma". Se non hai scelto il token, "Prezzo attuale" può mostrare $ NaN. A destra compare "Commissione: 0.001 SOL". Durante l'esecuzione la pagina deve restare aperta. Questa guida non include screenshot dei risultati.

<figure><img src="../../.gitbook/assets/en-solmkt-run-log-pool-check.png" alt="Registro esecuzione: avvia, ferma, commissione 0.001 SOL"><figcaption><p>Clicca "Avvia". La commissione è 0.001 SOL</p></figcaption></figure>

## Risultato e cose da sapere

* Il "Volume anti-sandwich" è una modalità della stessa pagina, non uno strumento separato né un indirizzo dedicato.
* Non alzare troppo lo slippage d'acquisto e non comprare troppo in fretta. Anche usando "token usato come commissione" o "flash loan", il rischio reale dipende da slippage e importo per operazione.
* Ogni operazione di portafoglio costa **0.001 SOL** di commissione di servizio (**0.0001 SOL** per i membri); a parte restano commissioni di rete, commissione prioritaria, costi del venue e slippage.
* Durante l'esecuzione la pagina deve restare aperta. Ogni operazione è una transazione on-chain reale.
* I moduli e l'aiuto attuali non parlano di Token2022, Ultra, GMGN, RPC o slippage intelligente. Anche la vecchia chiusura delle guide, che parlava di "trading principalmente sulla curva interna PUMP", non compare più in pagina e qui non viene ripresa.

## Domande frequenti

### D: Che differenza c'è tra "Volume anti-sandwich" e "Volume di trading"?

**R:** Il "Volume di trading" piazza ordini in base a probabilità di acquisto e vendita, con intervallo d'acquisto, percentuale di vendita e soglia minima di token. Il "Volume anti-sandwich" usa le stesse opzioni di importo del Pump e aggiunge "token usato come commissione" e "flash loan". Entrambe sono modalità della stessa pagina "Capitalizzazione".

### D: Il volume anti-sandwich si può usare solo dall'ingresso Jup?

**R:** No. Anche dall'ingresso Raydium puoi scegliere "Volume anti-sandwich". La nota in pagina diceva che la modalità compariva solo dall'ingresso dell'aggregatore, ma oggi si vede da entrambi gli ingressi.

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
