---
description: "Copy trade: monitora le pool V2/V3 di un token e replica in automatico acquisti e vendite on-chain, con whitelist, intervallo di importo, proporzione e direzione"
---

# Copy trade

Il copy trade non segue il conto di un KOL: segue **tutte le pool V2/V3** di un token sui vari exchange (PancakeSwap, Uniswap e le loro installazioni su ogni chain). Quando nella pool passa uno scambio che rispetta le regole, qui ne viene replicato uno in proporzione; puoi anche fare il contrario: se gli altri comprano, tu vendi; se vendono, tu compri.

Le impostazioni che contano sono quattro: la whitelist decide «chi seguire», l'intervallo di importo decide «quali ordini seguire», la proporzione decide «quanto seguire», la direzione decide «se seguire l'acquisto o la vendita». Quando una regola scatta, la transazione parte subito senza seconda conferma: per questo i valori di default sono prudenti. Prima prova con importi piccoli, poi sali.

I portafogli di esecuzione sono gli stessi importati nel [bot capitalizzazione](market-cap-robot.md), non c'è una lista separata; il copy trade è una pagina indipendente e passare ad altre pagine del sito non lo interrompe.

## Preparativi

1. Un portafoglio da browser e la rete impostata su una chain supportata. Oggi: BNB Chain, testnet BSC, Ethereum, Arbitrum, Polygon, Base, X Layer, Robinhood, Arc; sulle altre chain compare direttamente «copy trade non disponibile su questa chain». Per l'installazione vedi [Come installare il portafoglio MetaMask](../fu-zhu-xin-xi/metamask-installation.md).
2. Portafogli di esecuzione: generali o importali dal pannello portafogli del [bot capitalizzazione](market-cap-robot.md) oppure da «Gestisci portafogli» in questa pagina. Ogni portafoglio deve coprire tre cose: l'importo di questo copy trade, il 5% di commissione e almeno 0.001 di moneta nativa lasciati per il gas.
3. Token con pool già creata: il token deve avere una pool su un exchange V2 o V3 come PancakeSwap o Uniswap. Appena inserisci l'indirizzo del contratto la pagina cerca la pool da sola, non devi trovarla a mano.
4. Costi: **5%** dell'importo eseguito su ogni operazione, nella moneta di quotazione (pool in moneta nativa = BNB, pool USDT = USDT); sugli acquisti si trattiene dal portafoglio, sulle vendite dal ricavato. Non c'è un costo fisso per chain e funziona anche senza abbonamento.

## Passaggi

### 1. Apri la pagina e connetti il portafoglio

Apri [Copy trade](https://www.gtokentool.com/bot/follow?chainId=56), verifica dal menu in alto di essere su BNB Chain e tocca «Connetti portafoglio» in alto a destra scegliendo **Injected** (portafoglio come estensione del browser, per esempio MetaMask). Solo dopo il collegamento vedi i portafogli di esecuzione e puoi inviare transazioni.

<figure><img src="../.gitbook/assets/en-ct-01-connect-injected.png" alt=""><figcaption><p>Scegli Injected quando connetti il portafoglio</p></figcaption></figure>

### 2. Scegli il DEX, inserisci il token e il livello di commissione

In «Impostazioni copy trade» scegli prima il DEX (su BNB Chain: PancakeSwap V2/V3, Uniswap V2/V3), poi incolla l'indirizzo del contratto del token da seguire. Appena lo inserisci, il pannello cerca la pool e nella barra di riepilogo mostra la coppia, il prezzo di riferimento e le pool monitorate.

Se scegli un DEX V3 devi indicare anche il livello di commissione: PancakeSwap V3 ha 0.01% / 0.05% / 0.25% / 1%, Uniswap V3 ha 0.01% / 0.05% / 0.3% / 1%; i livelli senza pool su quel DEX sono in grigio. Ogni livello ha prezzi diversi: decidi tu quale seguire. Se lasci vuoto «Moneta di quotazione (pool)» usi la pool in moneta nativa (BNB); altrimenti puoi scegliere USDT o un'altra quotazione.

<figure><img src="../.gitbook/assets/en-ct-02-dex-token-pool.png" alt=""><figcaption><p>Scegli il DEX e inserisci il token: il pannello trova coppia e pool da monitorare</p></figcaption></figure>

### 3. Imposta whitelist, intervallo di importo e direzione

La **whitelist** vuole un indirizzo per riga e decide di quali indirizzi seguire le operazioni; se la lasci vuota non filtri nessuno, ma entrano nel conteggio tutte le operazioni della pool (la pagina te lo segnala in rosso). Gli **indirizzi esclusi** sono quelli da non seguire: i portafogli di esecuzione vengono aggiunti in automatico, così non fai copy trade su te stesso.

L'**intervallo di importo monitorato** si compila nella moneta di quotazione (per una pool in moneta nativa è BNB): se l'ordine sorgente è sotto il minimo o sopra il massimo non viene seguito; con il massimo vuoto non c'è limite. La **proporzione** è la percentuale della quantità dell'ordine sorgente, da 1 a 500: in acquisto si calcola sui BNB spesi dall'ordine sorgente (ordine da 1 BNB con proporzione 100% = 1 BNB, con proporzione 10% = 0.1 BNB); in vendita si calcola sulla quantità di token venduta. La **protezione slippage** serve a calcolare la quantità minima che incassi, default 10%.

Alla fine spunta la direzione: sugli ordini di acquisto puoi «comprare anche tu» o «vendere al contrario», sugli ordini di vendita «vendere anche tu» o «comprare al contrario»; puoi attivare anche un solo interruttore. Sotto questo blocco c'è il punto che conta: quando una regola scatta la transazione parte subito, senza seconda conferma, e su ogni operazione si paga il 5% dell'importo eseguito.

<figure><img src="../.gitbook/assets/en-ct-03-rules-whitelist-ratio.png" alt=""><figcaption><p>Whitelist, intervallo di importo, proporzione, slippage e direzione</p></figcaption></figure>

### 4. Prepara i portafogli di esecuzione

Apri la scheda «Portafogli di esecuzione»: è la stessa lista condivisa con il bot capitalizzazione, con la tabella indirizzo / saldo in moneta nativa / saldo del token / ordine di rotazione. Il copy trade li usa a rotazione e ognuno deve coprire «importo + 5% di commissione», lasciando un po' di moneta nativa per il gas.

Se non bastano o vuoi cambiarli, tocca «Gestisci portafogli» a destra della scheda per aprire «Portafogli del bot» e importare chiavi private o generare nuovi portafogli; mentre il copy trade gira non puoi modificare la lista, prima fermalo.

<figure><img src="../.gitbook/assets/en-ct-04-execution-wallets.png" alt=""><figcaption><p>Portafogli di esecuzione: indirizzo, saldi e ordine di rotazione</p></figcaption></figure>

### 5. Avvia il copy trade

Tocca «Avvia copy trade». Durante l'esecuzione in cima al pannello compare una barra rossa «copy trade in corso» con quattro contatori: scansione / corrispondenza / esecuzione / saltati. In quel momento le impostazioni sono bloccate: per cambiarle tocca prima «Ferma copy trade». Passare ad altre pagine del sito non lo ferma; chiudere o ricaricare la pagina, o cambiare chain, sì.

<figure><img src="../.gitbook/assets/en-ct-05-start-run.png" alt=""><figcaption><p>Tocca «Avvia copy trade» per iniziare a monitorare le operazioni della pool</p></figcaption></figure>

## Risultati e cose da sapere

Dopo l'avvio il log scrive riga per riga: coppia e numero di pool monitorate, impostazioni effettive, ogni copy trade eseguito o il motivo di ogni salto.

<figure><img src="../.gitbook/assets/en-ct-06-running-log.png" alt=""><figcaption><p>Log di esecuzione: pool monitorate, impostazioni attive e operazioni filtrate</p></figcaption></figure>

* L'hash marcato «ordine sorgente» è la transazione di qualcun altro che ha fatto scattare il copy trade; quello marcato «operazione» è la tua. Entrambi si aprono nell'explorer.
* I salti sono di due tipi: i filtri (fuori whitelist, indirizzo escluso, direzione non attiva) vengono raggruppati in una riga «filtrati nell'ultimo minuto» con il conteggio; importo fuori intervallo, saldo insufficiente, gas insufficiente vengono scritti subito come riga singola. Con «Nascondi i saltati» puoi nasconderli.
* Il 5% è solo una voce di costo: vanno aggiunte le commissioni della pool (V2 circa 0.25%–0.3%, V3 in base al livello scelto), lo slippage e il gas. Il copy trade copia le operazioni altrui secondo le regole: non garantisce che copiare un acquisto porti un guadagno.
* Con la whitelist vuota qualsiasi acquisto della pool dentro l'intervallo fa scattare il copy trade: meglio mettere uno o due indirizzi, proporzione intorno al 10%, provare un'operazione piccola e poi salire.
* Anche il copy trade inverso è denaro vero: comprare quando gli altri vendono, in un mercato che sale e basta, è uno short contro trend. Prima verifica con importi piccoli.
* Cambiare chain dalla barra in alto ferma subito il copy trade (stavi monitorando le pool della chain precedente); se cambi token o livello di commissione, ricontrolla le «pool monitorate» nella barra di riepilogo.
* Le chiavi private dei portafogli di esecuzione restano nel browser e vengono usate solo lì: il copy trade non ne salva né ne carica altre; la lista è la stessa del bot capitalizzazione.

## Domande frequenti

### D: Il copy trade usa le chiavi private?

**R:** I portafogli di esecuzione si generano o si importano nel pannello del bot capitalizzazione e la firma avviene nel browser; il copy trade non salva né carica chiavi private in più.

### D: Quali chain sono supportate?

**R:** BNB Chain, testnet BSC, Ethereum, Arbitrum, Polygon, Base, X Layer, Robinhood, Arc. Sulle altre compare «copy trade non disponibile su questa chain: non ci sono exchange V2/V3 configurati per il copy trade».

### D: Posso lasciare vuota la whitelist?

**R:** Sì, ma equivale a seguire tutte le operazioni della pool: qualsiasi acquisto nell'intervallo di importo fa scattare il copy trade. Se vuoi seguire solo certe persone, mettile in whitelist una per riga.

### D: Perché alcune operazioni non sono state seguite?

**R:** Intervallo di importo, whitelist, indirizzi esclusi e direzione filtrano già una parte; anche quando le regole scattano, saldo insufficiente, gas insufficiente o ritardi del nodo possono far saltare l'operazione. Il log scrive il motivo preciso e i motivi di filtro vengono contati in gruppo.

### D: Come si calcola la commissione?

**R:** 5% dell'importo eseguito, nella moneta di quotazione. Per esempio: pool in moneta nativa, proporzione 100% su un acquisto da 1 BNB = 1 BNB speso più 0.05 BNB di commissione (gas a parte); sulle vendite il 5% si trattiene dal ricavato.

### D: Che rapporto c'è tra copy trade e bot capitalizzazione?

**R:** Condividono gli stessi portafogli di esecuzione e la stessa lista di nodi, ma il copy trade è una pagina a sé (/bot/follow) e segue le operazioni reali della pool, non fa volume a intervalli; cambiando chain il copy trade si ferma.

### D: Cos'è il copy trade inverso?

**R:** È la direzione al contrario: se l'ordine sorgente compra, tu vendi; se vende, tu compri. Va bene per coperture o per prendere rimbalzi, ma sono comunque ordini reali e si può perdere: prima prova con importi piccoli.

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
