---
description: "Bot capitalizzazione: fai volume, compra e vendi con i tuoi portafogli in blocco, su più chain EVM"
---

# Bot capitalizzazione

Il bot capitalizzazione usa i portafogli che generi o importi per comprare e vendere il tuo token: volume e attività degli holder arrivano da portafogli sotto il tuo controllo, non da portafogli presi in affitto. Le strategie sono acquisto, vendita, volume di scambio e compra sui ribassi per rivendere sui rialzi (anche in versione anti-sandwich); intervalli di importo, pause e slippage sono regolabili e ogni transazione finisce nel log di esecuzione.

## Tutorial video

{% embed url="https://youtu.be/wogKatGN3Ls" %}

Il bot gira nella tua scheda del browser e non carica nulla su un server; la rete segue il menu in cima alla pagina e funziona su tutte le chain EVM supportate dal sito principale.

## Preparativi

1. Un portafoglio da browser: MetaMask o qualsiasi portafoglio EVM, da usare come portafoglio principale della pagina. Per l'installazione vedi [Come installare il portafoglio MetaMask](../fu-zhu-xin-xi/metamask-installation.md).
2. Portafogli operativi: generane un blocco in «Portafogli del bot» oppure importa chiavi private esistenti. Le chiavi restano solo nel browser del tuo computer e puoi impostare uno sblocco; ogni portafoglio va ricaricato a parte: importo del singolo acquisto + un po' di gas.
3. Costi: la commissione per transazione dipende dalla chain (su BSC 0.0001 BNB per transazione, su Ethereum 0.00003 ETH, fa fede la pagina); con l'abbonamento capitalizzazione attivo i nodi pubblici della piattaforma non si pagano più a transazione. **L'abbonamento capitalizzazione si attiva solo su BNB Chain**, ma poi vale anche sulle altre chain.
4. Token con pool già creata: inserito l'indirizzo del contratto, il pannello elenca da solo le pool su cui puoi operare (tipo di pool, moneta di quotazione, livello di commissione).

## Passaggi

### 1. Scegli la rete e connetti il portafoglio

Apri [Bot capitalizzazione](https://www.gtokentool.com/bot/robot?chainId=56), scegli la chain dal menu in alto e tocca «Connetti portafoglio» in alto a destra, poi seleziona **Injected** (portafoglio come estensione del browser, per esempio MetaMask).

<figure><img src="../.gitbook/assets/en-bsc-connect-2026-12.png" alt=""><figcaption><p>Scegli Injected quando connetti il portafoglio</p></figcaption></figure>

### 2. Inserisci l'indirizzo del token e scegli la pool

In «1 · Oggetto delle operazioni» incolla l'indirizzo del contratto del token: il pannello legge da solo le pool su cui puoi operare. Il nodo di default è quello della piattaforma (con l'abbonamento i nodi pubblici sono gratuiti); per la pool puoi scegliere «automatica in base alla liquidità» o «manuale».

<figure><img src="../.gitbook/assets/en-bot-target-2026-12.png" alt=""><figcaption><p>Inserisci l'indirizzo del token, scegli nodo e pool</p></figcaption></figure>

### 3. Scegli la strategia e imposta i parametri

In «2 · Strategia» scegli una modalità: acquisto, vendita, volume, compra sui ribassi e rivendi sui rialzi oppure volume anti-sandwich. Poi imposta l'intervallo di importo per transazione, la pausa tra un ciclo e l'altro e lo slippage; in «Impostazioni avanzate» puoi definire prezzo target e distribuzione sui portafogli.

<figure><img src="../.gitbook/assets/en-bot-strategy-2026-12.png" alt=""><figcaption><p>Scegli la strategia e imposta importo, pause e slippage</p></figcaption></figure>

### 4. Prepara i portafogli e avvia

In «3 · Esecuzione» tocca «Gestisci portafogli» per generare o importare i portafogli operativi; prima fai «Prepara portafogli» (gas e importo d'acquisto per ognuno), poi «Autorizza in anticipo».

Come modalità di esecuzione scegli «Prudente» o «Veloce» e imposta quanti portafogli per ciclo. Al primo giro conviene 1 portafoglio per ciclo con importi piccoli: quando nel log esecuzioni e motivi di errore sono normali, puoi salire.

<figure><img src="../.gitbook/assets/en-bot-wallets-2026-12.png" alt=""><figcaption><p>Portafogli del bot: genera o importa portafogli in blocco</p></figcaption></figure>

<figure><img src="../.gitbook/assets/en-bot-run-2026-12.png" alt=""><figcaption><p>Imposta modalità di esecuzione e portafogli per ciclo, poi avvia</p></figcaption></figure>

### 5. Controlla il log e ferma il bot

Il log mostra ogni ciclo e ogni transazione; l'hash si apre direttamente nell'explorer della chain. Cambiare pagina non ferma il bot: si ferma chiudendo o ricaricando la pagina. Dopo lo stop, dalla stessa pagina raccogli token e moneta nativa su un unico indirizzo.

## Risultati e cose da sapere

* La perdita fissa di ogni ciclo «compra + vendi» è: tassa d'acquisto + tassa di vendita + commissione della pool × 2 + impatto sul prezzo × 2 + gas × 2. Con una pool a tassa zero siamo intorno allo 0.6%–1%; con un token al 5%/5% un solo giro supera già il 10%.
* Se spingi troppo veloce ti esponi ai sandwich attack: meglio partire con 1 portafoglio per ciclo e pause più lunghe.
* Le chiavi private restano nel browser del tuo computer: conserva bene il file esportato, chi lo ottiene può prendere i token che contiene.
* Il bot lavora finché la scheda è aperta: chiudere o ricaricare la pagina interrompe il lavoro in corso.
* L'abbonamento capitalizzazione si attiva solo su BNB Chain; una volta attivo, anche il bot sulle altre chain usa i nodi pubblici senza pagare a transazione.

## Domande frequenti

### D: Serve per forza l'abbonamento?

**R:** No, funziona anche senza, ma con limiti più bassi e commissione per transazione più alta; con l'abbonamento i nodi pubblici non si pagano più a transazione. L'abbonamento si attiva solo su BNB Chain e poi vale su tutte le chain.

### D: Dove finiscono le chiavi private?

**R:** I portafogli generati stanno nel tuo browser, non si perdono ricaricando la pagina e puoi esportarli quando vuoi; puoi proteggerli con una modalità di sblocco.

### D: Quali chain sono supportate?

**R:** Seguono il menu in alto: tutte le chain EVM del sito principale (BNB Chain, Ethereum, Base, Arbitrum, Polygon, opBNB, Core, X Layer, Conflux eSpace, ApeChain, Morph, ARC, Robinhood e altre).

### D: Perché mi hanno fatto un sandwich?

**R:** Un sandwich attack è quando qualcuno vede il tuo ordine d'acquisto e ne inserisce uno prima e uno dopo per incassare la differenza. Puoi usare la strategia «volume anti-sandwich», oppure allungare le pause e ridurre i portafogli per ciclo.

### D: Quanto costa fare volume?

**R:** La perdita fissa per ciclo è quella elencata sopra in «Risultati e cose da sapere»; l'obiettivo del volume è ridurre al minimo la perdita strutturale, non guadagnare.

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

