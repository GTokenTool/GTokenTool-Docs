---
description: "Nella pagina di capitalizzazione scegli coppia e DEX, importa i portafogli e lancia le operazioni in blocco: pump, dump, volume di trading o volume anti-sandwich."
---

# Bot volume (capitalizzazione)

Con la capitalizzazione puoi impostare in anticipo istruzioni di trading ed eseguirle in automatico, in blocco, sul DEX che scegli. Le guide sul volume anti-sandwich e sul dump multithread, così come l'ingresso Raydium, aprono la stessa pagina "Capitalizzazione": cambiano solo il DEX predefinito o la modalità descritta.

Questa guida parte dall'ingresso "Capitalizzazione": la pagina si apre con DEX predefinito PumpFun AMM e usa il **Pump** come esempio completo. Per il volume anti-sandwich, il dump multithread e l'ingresso Raydium trovi i link in fondo.

## Video tutorial

{% embed url="https://youtu.be/uO_NzeIGos8" %}

## Preparativi

1. Un computer o un telefono con un portafoglio Solana installato ([come installare Phantom](../auxiliary-tutorial/phantom-wallet-installation.md)).
2. L'indirizzo del token di destinazione. Il token di base (quello di valore) all'apertura è SOL.
3. Il portafoglio che eseguirà le operazioni, aggiunto da "Elenco portafogli" con "Importa portafoglio". Non mandare la chiave privata a nessuno e non mostrarla in chat o screenshot.
4. Abbastanza SOL sui portafogli importati per commissione di servizio, commissioni di rete e commissione prioritaria; per i buy servono anche token di base sufficienti.
5. Costi: la capitalizzazione addebita **0.001 SOL per ogni operazione di portafoglio**, **0.0001 SOL per i membri**; ogni transazione paga comunque le commissioni di rete Solana, la commissione prioritaria, i costi del venue e lo slippage. Il portafoglio collegato serve a verificare l'iscrizione e mostrare i saldi: a firmare sono i portafogli importati.
6. Durante l'esecuzione la pagina deve restare aperta. Chiusa la scheda, nessun server continua a piazzare ordini.

## Procedura

### 1. Apri la pagina e verifica la rete

Apri: [https://sol.gtokentool.com/zh-CN/market/jupMarket](https://sol.gtokentool.com/zh-CN/market/jupMarket)

La navigazione a sinistra mostra "Capitalizzazione" e il pannello a destra "Questo modulo · Capitalizzazione". Il titolo è "Capitalizzazione" e il DEX predefinito è PumpFun AMM. Il vecchio indirizzo `https://sol.gtokentool.com/zh-CN/market/marketManagement` reindirizza qui.

Clicca **Connect** in alto a destra e verifica che la rete sia **Solana Mainnet** e la lingua quella corretta. Gli screenshot di questa guida mostrano lo stato vuoto senza portafoglio collegato.

In alto ci sono due schede, "Capitalizzazione" e "Storico esecuzioni", più "Schermo intero". Sotto trovi "Report dati" (con la nota "i dati si aggiornano automaticamente ogni 40 secondi") e "Verifica saldo".

<figure><img src="../../.gitbook/assets/en-solmkt-jup-enter.png" alt="Pagina Capitalizzazione, DEX predefinito PumpFun AMM"><figcaption><p>Dall'ingresso "Capitalizzazione": collega il portafoglio e verifica la rete Solana Mainnet</p></figcaption></figure>

### 2. Scegli coppia e DEX

In "Coppia" (01) clicca "Scegli il token di destinazione" e inserisci il token. Il "Token di base (di valore)" è SOL per impostazione predefinita (nello screenshot l'indirizzo appare come So11...1112). Cliccandolo si apre la finestra "Scegli il token di base", con l'elenco: SOL / Wrapped SOL, USDC / USD Coin, USDT / USDT, USD1 / USD1, ANTFUN / ANTFUN.

<figure><img src="../../.gitbook/assets/en-solmkt-jup-token-pair.png" alt="Coppia: token di destinazione, token di base SOL, DEX PumpFun AMM"><figcaption><p>Scegli token di destinazione e token di base. Dall'ingresso "Capitalizzazione" il DEX predefinito è PumpFun AMM</p></figcaption></figure>

<figure><img src="../../.gitbook/assets/en-solmkt-jup-base-token.png" alt="Finestra di scelta del token di base"><figcaption><p>Scegli il token di base: SOL, USDC, USDT, USD1, ANTFUN</p></figcaption></figure>

Nell'ingresso "Capitalizzazione" il "DEX" predefinito è PumpFun AMM. Il menu a tendina ha 11 voci, nell'ordine: Raydium AMM, Raydium CPMM, Raydium CLMM, Bonk, PUMP, PumpFun AMM, BoopFun, Moonit, Meteora, Orca, Believe. Non ci sono voci chiamate Letsbonk o LetsBonk, né Raydium Auto, RaydiumV2 o RaydiumV3, e in pagina non esiste un controllo separato "tipo di pool".

La nota in pagina dice che Raydium Auto sceglie da solo tra AMM v4 / CPMM / CLMM: è quanto spiega la nota, ma nel menu a tendina la voce "Raydium Auto" non c'è. Le FAQ precisano che, se lanci più token insieme, devono usare tutti lo stesso tipo di pool.

Sotto la coppia c'è l'avviso "Da leggere prima di usare": non impostare uno slippage d'acquisto troppo alto e non comprare troppo in fretta, altrimenti si rischia l'attacco dei bot sandwich; se il token ha più pool, scegli il DEX giusto. La piattaforma non risponde di perdite causate da impostazioni o scelte di pool sbagliate. Fa fede quanto scritto in pagina.

<figure><img src="../../.gitbook/assets/en-solmkt-jup-dex-list-a.png" alt="Prima parte del menu DEX"><figcaption><p>Prima parte del menu DEX: Raydium AMM, Raydium CPMM, Raydium CLMM, Bonk, PUMP, PumpFun AMM</p></figcaption></figure>

<figure><img src="../../.gitbook/assets/en-solmkt-jup-dex-list-b.png" alt="Seconda parte del menu DEX"><figcaption><p>Seconda parte del menu DEX: PumpFun AMM, BoopFun, Moonit, Meteora, Orca, Believe</p></figcaption></figure>

### 3. Importa i portafogli

In "Elenco portafogli" (06) i pulsanti sono "Importa portafoglio", "Aggiorna portafogli", "Elimina tutto", "Vendi tutto", più "Trasferisci" e "Raccogli". Le colonne sono: #, indirizzo, saldo SOL, azioni, acquisti, vendite. Lo stato vuoto avvisa che non ci sono portafogli importati e invita a cliccare "Importa portafoglio". In fondo vedi quanti portafogli sono importati e quanti spuntati.

"Vendi tutto" serve a vendere il token di destinazione presente nei portafogli selezionati. Qui spieghiamo solo a cosa serve il pulsante, senza eseguirlo. Prima di ogni utilizzo conviene cliccare "Aggiorna portafogli" per vedere i saldi aggiornati. Non incollare chiavi private in tutorial o chat.

<figure><img src="../../.gitbook/assets/en-solmkt-jup-wallet-list.png" alt="Elenco portafogli vuoto"><figcaption><p>Clicca "Importa portafoglio" per aggiungerli. Finché non lo fai l'elenco resta vuoto</p></figcaption></figure>

### 4. Guarda le quattro modalità e imposta i parametri del Pump

"Modalità" (02) offre quattro opzioni: Pump, Dump, Volume di trading, Volume anti-sandwich. Anche l'ingresso Raydium usa le stesse quattro.

* **Pump:** importo predefinito "Fisso" 0.01 SOL; in alternativa "Tutto", "Casuale" o "Percentuale casuale". Intervallo di esecuzione (secondi) da 0 a 1, slippage (%) 10, GAS predefinito "Default" con valore 500000 (non "Veloce"). Le impostazioni avanzate sono chiuse di default: multithread, più token insieme, limite massimo di acquisto, numero di cicli, compra e vendi subito. Non c'è un campo "prezzo obiettivo".
* **Dump:** importo predefinito "Fisso" 1000 (senza suffisso SOL nello screenshot). Intervallo, slippage e GAS come nel Pump. Impostazioni avanzate chiuse di default: multithread, più token insieme, numero di cicli. I passaggi completi sono in [Vendita rapida multithread](market-cap-multi-threaded-rapid-market-dumping.md).
* **Volume di trading:** probabilità di acquisto (%) 50, probabilità di vendita (%) 50, importo d'acquisto (SOL) da 0.01 a 0.02, percentuale di vendita (%) da 40 a 60, soglia minima di token da vendere () 1. Parametri di esecuzione come sopra. Impostazioni avanzate chiuse di default: multithread, più token insieme, numero di cicli.
* **Volume anti-sandwich:** le opzioni di importo sono le stesse del Pump, con "Fisso" 0.01 SOL di default. Impostazioni avanzate chiuse di default: multithread, più token insieme, token usato come commissione, flash loan, numero di cicli. Dettagli in [Volume anti-sandwich Pump.fun](pump.fun-market-cap-anti-pinch-brush-amount.md).

La descrizione delle impostazioni avanzate recita: "Le funzioni facoltative sono tutte qui, chiuse per impostazione predefinita; se non ti servono, non toccarle."

Qui usiamo il **Pump** come esempio: verifica che la modalità sia "Pump", controlla importo, intervallo, slippage e GAS, poi apri le impostazioni avanzate solo se servono.

<figure><img src="../../.gitbook/assets/en-solmkt-jup-mode-buy.png" alt="Modalità Pump: importo predefinito, parametri e impostazioni avanzate"><figcaption><p>Esempio con il Pump: importo fisso 0.01 SOL, intervallo 0-1 secondo, slippage 10%, GAS 500000</p></figcaption></figure>

<figure><img src="../../.gitbook/assets/en-solmkt-jup-mode-sell.png" alt="Parametri predefiniti della modalità Dump"><figcaption><p>Panoramica del Dump. Passaggi completi nella guida alla vendita rapida multithread</p></figcaption></figure>

<figure><img src="../../.gitbook/assets/en-solmkt-jup-mode-wash.png" alt="Parametri predefiniti della modalità Volume di trading"><figcaption><p>Panoramica del Volume: probabilità di acquisto e vendita, intervallo d'acquisto, percentuale di vendita</p></figcaption></figure>

<figure><img src="../../.gitbook/assets/en-solmkt-jup-mode-snipe.png" alt="Parametri predefiniti della modalità Volume anti-sandwich"><figcaption><p>Panoramica del Volume anti-sandwich. Passaggi completi nella guida dedicata</p></figcaption></figure>

### 5. Clicca "Avvia" e guarda il registro

In "Registro esecuzione" (07) i pulsanti sono "Avvia" e "Ferma". Se non hai scelto il token, "Prezzo attuale" può mostrare $ NaN. Ci sono anche "Svuota il registro" e "Controlla il pool di liquidità" (qui ne citiamo solo il nome, senza usarlo). A destra compare "Commissione: 0.001 SOL".

Dopo "Avvia" lascia la pagina aperta e clicca "Ferma" quando devi finire. L'esito compare nel registro. Questa guida non include screenshot dei risultati.

<figure><img src="../../.gitbook/assets/en-solmkt-run-log-pool-check.png" alt="Registro esecuzione: avvia, ferma, commissione 0.001 SOL"><figcaption><p>Clicca "Avvia". La commissione è 0.001 SOL. Senza token scelto il prezzo può mostrare $ NaN</p></figcaption></figure>

## Risultato e cose da sapere

* L'ingresso "Capitalizzazione", quello Raydium e le guide su volume anti-sandwich e dump usano la stessa pagina "Capitalizzazione".
* Ogni operazione di portafoglio costa **0.001 SOL** di commissione di servizio (**0.0001 SOL** per i membri); a parte restano commissioni di rete, commissione prioritaria, costi del venue e slippage.
* Non alzare troppo lo slippage d'acquisto e non comprare troppo in fretta, altrimenti rischi l'attacco dei bot sandwich. Se il token ha più pool, scegli il DEX corrispondente.
* Durante l'esecuzione la pagina deve restare aperta. Chiusa la scheda, nessun server continua a piazzare ordini.
* Ogni operazione parte da un portafoglio importato ed è una transazione on-chain reale, con un registro pubblico.
* I moduli e l'aiuto attuali non parlano di Token2022, Ultra, GMGN, RPC o slippage intelligente: le vecchie guide usavano questi termini e qui non vengono ripresi.

## Domande frequenti

### D: Devo per forza collegare un portafoglio? Basta importare la chiave privata?

**R:** Il portafoglio collegato serve a verificare l'iscrizione e mostrare i saldi; a firmare sono i portafogli importati. Anche questi ultimi devono avere SOL per commissioni di rete e prioritarie, e token di base sufficienti per i buy. Non mandare la chiave privata a nessuno.

### D: Quanto costa un ciclo?

**R:** La capitalizzazione addebita **0.001 SOL** per ogni operazione di portafoglio (**0.0001 SOL** per i membri), più commissioni di rete, prioritarie, costi del venue e slippage. Fanno fede la riga "Commissione: 0.001 SOL" e la nota "Costi e invio" in pagina.

### D: Perché nel menu DEX non c'è Raydium Auto?

**R:** La nota in pagina dice che Raydium Auto sceglie tra AMM v4 / CPMM / CLMM, ma nel menu "DEX" la voce "Raydium Auto" non compare. Scegli quindi un'etichetta presente, per esempio Raydium AMM, Raydium CPMM o Raydium CLMM.

### D: Cosa succede se aggiorno o chiudo la pagina?

**R:** Il ciclo gira nella pagina: uscendo si ferma. Parametri e storico restano in locale, ma chiusa la scheda nessun server continua a piazzare ordini. Tieni la scheda aperta per tutta l'operazione.

### D: Queste transazioni finiscono pubblicamente on-chain?

**R:** Sì. Ogni operazione è uno scambio reale, con costi reali e un registro pubblico.

### D: Come si usano volume anti-sandwich, dump, Bonk e l'ingresso Raydium?

**R:** Sono tutti nella stessa pagina "Capitalizzazione". Vedi [Volume anti-sandwich Pump.fun](pump.fun-market-cap-anti-pinch-brush-amount.md), [Vendita rapida multithread](market-cap-multi-threaded-rapid-market-dumping.md) e [Bot volume Raydium](raydium-volume-bot.md). Bonk è una voce del menu DEX: non esiste una pagina Bonk separata.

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
