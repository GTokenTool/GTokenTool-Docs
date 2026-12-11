---
description: Compra il token direttamente sugli indirizzi che indichi, senza farlo passare prima dal portafoglio dei fondi.
---

# Acquisto mirato

L'acquisto mirato compra il token direttamente sugli indirizzi che inserisci, uno per riga: il token non passa prima dal portafoglio dei fondi. Puoi pagare in SOL, USDC o USDT e scegliere il venue. Ogni acquisto costa **0.001 SOL** di commissione di servizio, addebitata nella transazione stessa. Quando ogni indirizzo dell'elenco ha fatto un tentativo, il processo si ferma da solo.

## Preparativi

1. Un computer o un telefono con un portafoglio Solana installato ([come installare Phantom](../auxiliary-tutorial/phantom-wallet-installation.md)).
2. L'indirizzo del token da comprare e gli indirizzi dei portafogli che riceveranno il token (uno per riga).
3. Un portafoglio dei fondi. In questa pagina si importa in "Portafoglio dei fondi" tramite "Chiave privata"; non esiste un pulsante "Importazione locale". Non mandare la chiave privata a nessuno e non mostrarla in chat o screenshot. Questa guida non mostra campi compilati con chiavi private.
4. Nel portafoglio dei fondi abbastanza token di pagamento (all'apertura SOL, oppure USDC o USDT) e abbastanza SOL per gli **0.001 SOL** di commissione di servizio, le commissioni di rete e il rent per creare i conti token quando l'indirizzo che riceve non li ha ancora.
5. Il vecchio indirizzo `https://sol.gtokentool.com/zh-CN/airdropSection/buyToDesignatedAddress` reindirizza all'ingresso attuale.

## Procedura

### 1. Apri la pagina e verifica la rete

Apri: [https://sol.gtokentool.com/zh-CN/market/buyToDesignatedAddress](https://sol.gtokentool.com/zh-CN/market/buyToDesignatedAddress)

Clicca **Connect** in alto a destra e verifica che la rete sia **Solana Mainnet** e la lingua quella corretta. Gli screenshot di questa guida mostrano lo stato vuoto senza portafoglio collegato.

<figure><img src="../../.gitbook/assets/en-solal-tb-enter.png" alt="Pagina Acquisto mirato con Connect e Solana Mainnet in alto a destra"><figcaption><p>Entra nella pagina, collega il portafoglio e verifica la rete Solana Mainnet</p></figcaption></figure>

### 2. Indica il token, la valuta di pagamento e il DEX

In "01 Token da comprare" inserisci l'indirizzo del token nel campo "Token da comprare"; il segnaposto dice "Inserisci l'indirizzo del token".

Come valuta di pagamento puoi usare: SOL nativo (predefinito all'apertura), USDC stablecoin, USDT stablecoin.

Il "DEX" all'apertura è Raydium CLMM. Il menu ha 10 voci, nell'ordine: Raydium AMM, Raydium CPMM, Raydium CLMM, Bonk, Pump official, PumpFun Swap, BoopFun, Moonit, Meteora (Believe), Orca. La nota in pagina può scrivere Pump.fun e Boop.fun: fanno fede le etichette del menu. Dopo aver scelto un DEX, "Percorso di trading attuale" mostra il passaggio dalla valuta di pagamento al "token di destinazione", con il badge del venue.

La nota in pagina precisa che lo slippage è fisso al 10% (1000 bps). Qui non c'è un campo per modificarlo.

<figure><img src="../../.gitbook/assets/en-solal-tb-pay-dex-top.png" alt="Valuta di pagamento e DEX, prima parte del menu"><figcaption><p>Valuta di pagamento predefinita SOL; DEX predefinito Raydium CLMM. Prima parte del menu: Raydium AMM, Raydium CPMM, Raydium CLMM, Bonk, Pump official</p></figcaption></figure>

<figure><img src="../../.gitbook/assets/en-solal-tb-pay-dex-bottom.png" alt="Seconda parte del menu DEX"><figcaption><p>Seconda parte del menu: PumpFun Swap, BoopFun, Moonit, Meteora (Believe), Orca</p></figcaption></figure>

### 3. Importa il portafoglio dei fondi

In "02 Portafoglio dei fondi" il campo si chiama "Chiave privata"; lo stato vuoto mostra il badge "Non ancora importato" e il segnaposto "Inserisci la chiave privata in formato Base58". Il pulsante "Leggi portafoglio" a destra resta disattivato finché non importi. Dopo l'importazione vedi indirizzo, saldo SOL e saldo TOKEN.

Inserisci la chiave privata solo nella pagina ufficiale e non mandarla a nessuno. Gli screenshot di questa guida restano nello stato non importato e non mostrano chiavi private compilate.

Tutte le spese sono a carico del portafoglio dei fondi: gli 0.001 SOL di servizio per ogni acquisto, le commissioni di rete e il rent quando l'indirizzo che riceve non ha ancora il conto token.

<figure><img src="../../.gitbook/assets/en-solal-tb-funding-wallet.png" alt="Portafoglio dei fondi: chiave privata, non ancora importato, leggi portafoglio"><figcaption><p>Il portafoglio dei fondi si importa con la "chiave privata". Finché non importi compare "Non ancora importato" e "Leggi portafoglio" resta disattivato</p></figcaption></figure>

### 4. Inserisci gli indirizzi che riceveranno il token

In "03 Parametri di acquisto", nel campo "Indirizzi dei portafogli che ricevono il token" scrivi gli indirizzi, con il segnaposto "Un indirizzo per riga". Sotto compare "Un indirizzo per riga · numero di indirizzi dopo la rimozione dei duplicati", che a vuoto è 0.

<figure><img src="../../.gitbook/assets/en-solal-tb-receivers.png" alt="Indirizzi che ricevono il token, stato vuoto"><figcaption><p>Un indirizzo per riga; sotto vedi quanti restano dopo la rimozione dei duplicati</p></figcaption></figure>

### 5. Imposta l'importo d'acquisto

Per impostazione predefinita "Importo d'acquisto · casuale" è spento e il campo "Importo d'acquisto" vale 0.00001 SOL (fisso). Modificalo secondo la tua esigenza: non lasciare il valore predefinito a meno che tu non voglia comprare davvero così poco.

<figure><img src="../../.gitbook/assets/en-solal-tb-amount-default.png" alt="Importo fisso predefinito 0.00001 SOL"><figcaption><p>"Importo d'acquisto · casuale" spento, "Importo d'acquisto" a 0.00001 SOL</p></figcaption></figure>

Se ti serve un importo casuale, attiva "Importo d'acquisto · casuale" e compila "Minimo" e "Massimo". La nota in pagina chiarisce che l'importo casuale viene estratto una volta sola e in quel ciclo tutti gli indirizzi usano lo stesso numero; per una quantità precisa usa l'importo fisso.

<figure><img src="../../.gitbook/assets/en-solal-tb-amount-random.png" alt="Minimo e massimo dopo aver attivato Importo d'acquisto casuale"><figcaption><p>Attivato "Importo d'acquisto · casuale", compila minimo e massimo</p></figcaption></figure>

### 6. Clicca "Avvia" e guarda il registro

In "04 Parametri di esecuzione" il pulsante a riposo è "Avvia", con "Commissione 0.001 SOL" a destra. Le colonne del registro sono #, ora, indirizzo del portafoglio, HASH. Lo stato vuoto dice: "Ogni esecuzione compare qui con portafoglio, ora e hash della transazione."

Dopo "Avvia" gli indirizzi comprano uno dopo l'altro, in ordine. Terminato l'ultimo il processo si ferma; la nota in pagina precisa che puoi fermarti anche a metà. Se una riga fallisce, resta nel registro e si passa all'indirizzo successivo. Lascia la pagina aperta fino alla fine. Questa guida non include screenshot dei risultati.

<figure><img src="../../.gitbook/assets/en-solal-tb-execution.png" alt="Parametri di esecuzione: avvia, commissione 0.001 SOL, registro vuoto"><figcaption><p>Clicca "Avvia". La commissione è 0.001 SOL e a registro vuoto compare il testo di aiuto</p></figcaption></figure>

## Risultato e cose da sapere

* Il token arriva direttamente agli indirizzi indicati, senza passare dal portafoglio dei fondi.
* Ogni acquisto costa **0.001 SOL** di commissione di servizio, addebitata nella transazione, più le commissioni di rete Solana. Se l'indirizzo che riceve non ha ancora il conto token, anche il rent di apertura è a carico del portafoglio dei fondi.
* Lo slippage è fisso al 10% (1000 bps) e da questa pagina non si può cambiare.
* Non mandare la chiave privata del portafoglio dei fondi a nessuno e non mostrarla negli screenshot.
* Lascia la pagina aperta per tutta l'operazione. Ogni acquisto è una transazione on-chain reale.

## Domande frequenti

### D: Quanto costa l'acquisto mirato?

**R:** **0.001 SOL** di commissione di servizio per ogni acquisto, addebitata nella transazione. A parte restano le commissioni di rete Solana e, se l'indirizzo che riceve non ha il conto token, il rent di apertura a carico del portafoglio dei fondi.

### D: Con quali valute posso pagare? Quali DEX sono supportati?

**R:** Paghi in SOL, USDC o USDT (SOL è il predefinito). Le voci del menu DEX sono: Raydium AMM, Raydium CPMM, Raydium CLMM (predefinito), Bonk, Pump official, PumpFun Swap, BoopFun, Moonit, Meteora (Believe) e Orca. Lo slippage è fisso al 10%.

### D: In pagina c'è un pulsante "Importazione locale"?

**R:** No. Nell'area del portafoglio dei fondi vedi "Chiave privata", il badge "Non ancora importato", il segnaposto "Inserisci la chiave privata in formato Base58" e "Leggi portafoglio", disattivato finché non importi.

### D: Con l'importo casuale ogni indirizzo riceve una cifra diversa?

**R:** No. L'intervallo viene estratto una sola volta prima del primo acquisto e in quel ciclo tutti gli indirizzi usano lo stesso numero. Per una quantità precisa usa l'importo fisso.

### D: Cosa succede se un indirizzo fallisce?

**R:** Quella riga viene segnata come fallita nel registro e il processo passa all'indirizzo successivo. Il ciclo finisce quando termina l'ultimo indirizzo o quando lo fermi tu.

### D: La chiave privata del portafoglio dei fondi viene caricata da qualche parte?

**R:** Inseriscila solo nella pagina ufficiale e non mandarla a nessuno. Questa guida non mostra campi compilati con chiavi private.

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
