---
description: Comprare a ripetizione piccoli importi di un token pump.fun con portafogli importati, controllando importi, ordine e intervalli.
---

# Micro trading su Pump

Il "Micro trading" usa i portafogli importati per piazzare di continuo piccoli ordini di acquisto sul token scelto. Puoi impostare l'intervallo degli importi, la pausa tra un'esecuzione e l'altra, l'ordine dei portafogli e se limitare il numero di cicli. La comparsa in home page di Pump dipende dalle regole della piattaforma: lo strumento non può garantirla. Tieni la pagina aperta mentre il ciclo gira.

## Video tutorial

{% embed url="https://youtu.be/0AH0olcxezI" %}

## Preparativi

1. Un portafoglio Solana ([come installare Phantom](../auxiliary-tutorial/phantom-wallet-installation.md)), con rete **Solana Mainnet**.
2. L'indirizzo di un token ancora scambiabile sulla piattaforma scelta (la piattaforma predefinita in pagina è **Pump**; nel menu compaiono anche Raydium, PumpSwap, BonkFun e altri).
3. I portafogli importati da usare per gli acquisti: ognuno deve avere l'importo da comprare, le commissioni di rete e la commissione di servizio per ogni ordine.
4. **Costi (fa fede quanto mostra la pagina)**: **0.001 SOL per ordine**, addebitati insieme all'acquisto e pagati dal portafoglio che esegue.

## Procedura

### 1. Apri la pagina del micro trading

Apri: [https://sol.gtokentool.com/zh-CN/pump/pumpMicroTrade](https://sol.gtokentool.com/zh-CN/pump/pumpMicroTrade)

Il titolo della pagina è "Micro trading". Clicca **Connect** per collegare il portafoglio.

<figure><img src="../../.gitbook/assets/en-solpump-pump-micro-01-full.png" alt="Pagina Micro trading non connessa, vista intera"><figcaption><p>Pagina non connessa: token, elenco portafogli, impostazioni del ciclo e log delle esecuzioni vuoto</p></figcaption></figure>

### 2. Scegli token e piattaforma di scambio

In "01 Token", seguendo il campo "Scegli o inserisci l'indirizzo del token", indica il token e conferma la piattaforma di scambio (nello screenshot **Pump**). Nel menu ci sono Raydium, Pump, PumpSwap, BonkFun, BoopFun, Moonit, Meteora, Orca e altri. Se il token ha già lasciato la curva, la pagina potrebbe non proseguire: in quel caso scegli la piattaforma su cui si trova davvero.

<figure><img src="../../.gitbook/assets/en-solpump-pump-micro-02-token.png" alt="Campo token vuoto e scelta della piattaforma"><figcaption><p>Inserisci l'indirizzo del token e conferma la piattaforma (nell'esempio Pump)</p></figcaption></figure>

### 3. Importa i portafogli da usare

In "02 Elenco portafogli" clicca "Importa portafoglio". Se l'elenco è vuoto la pagina avvisa che non ci sono portafogli importati e invita a cliccare "Importa portafoglio". Le colonne sono: #, indirizzo, saldo SOL, numero di esecuzioni, azioni. Il riepilogo mostra numero di indirizzi, saldo SOL e saldo GTOKENTOOL.

{% hint style="warning" %}
Non incollare chiavi private in chat. Dopo l'importazione puoi aggiornare i saldi per controllarli; se il saldo è inferiore all'importo del singolo ordine più le commissioni riservate, il portafoglio può essere saltato.
{% endhint %}

<figure><img src="../../.gitbook/assets/en-solpump-pump-micro-03-wallets-empty.png" alt="Elenco portafogli vuoto"><figcaption><p>Importa i portafogli da usare per gli acquisti; finché non importi, l'elenco resta vuoto</p></figcaption></figure>

### 4. Imposta i parametri del ciclo

In "03 Impostazioni" configura (con il ciclo non ancora avviato):

* **Importo del singolo acquisto**: puoi indicare un intervallo (nell'esempio in pagina circa 0.01–0.02); con due valori uguali l'importo è fisso. Puoi attivare "Casuale".
* **Pausa tra le esecuzioni (secondi)**
* **Ordine dei portafogli**: "In sequenza" o "Casuale"
* **Commissione del miner (gas)**: "Standard", "Rapida" e così via
* **Numero di cicli**: se lo lasci disattivato il ciclo continua fino allo stop manuale; se lo attivi puoi fissare un numero di cicli e si ferma da solo

Finché non sei connesso il pulsante è **Connect**; dopo la connessione e la selezione dei portafogli, avvia con il pulsante della pagina. La commissione indicata è **0.001 SOL per ordine**. Per cambiare i parametri devi prima fermare il ciclo e poi riavviarlo.

<figure><img src="../../.gitbook/assets/en-solpump-pump-micro-04-settings.png" alt="Impostazioni del ciclo e costi"><figcaption><p>Imposta importo, pausa, ordine dei portafogli, gas e numero di cicli; la commissione è 0.001 SOL per ordine</p></figcaption></figure>

### 5. Controlla il log delle esecuzioni

Il "Log delle esecuzioni" è a 0 finché il ciclo non parte. La tabella vuota spiega che ogni esecuzione compare lì con portafoglio, orario e hash della transazione. In questa guida il log è vuoto: nessun hash reale.

<figure><img src="../../.gitbook/assets/en-solpump-pump-micro-05-log-empty.png" alt="Log delle esecuzioni vuoto"><figcaption><p>Prima dell'avvio il log è vuoto; poi mostra orario, portafoglio e hash di ogni ordine</p></figcaption></figure>

## Risultato e cose da sapere

* Ogni ordine è una transazione reale on-chain; chiudere o ricaricare la pagina interrompe il ciclo.
* La pagina avvisa che solo ordini da circa 0.01 SOL in su hanno più probabilità di comparire in home page di Pump, e che comunque non è garantito.
* Se un ordine fallisce di solito resta isolato e il ciclo riprende dopo la pausa; i portafogli senza saldo sufficiente possono essere saltati.
* I fondi nei portafogli li metti tu, ma on-chain quei portafogli possono comunque essere raggruppati come un unico soggetto dalle analisi.

## Domande frequenti

### D: Il micro trading garantisce la comparsa in home page di Pump?

**R:** No. L'ordinamento della home page lo decide Pump. Ripetere piccoli acquisti aumenta solo l'attività di scambio visibile, non garantisce un risultato.

### D: Quanto costa davvero un ordine?

**R:** 0.001 SOL di commissione di servizio per ordine, più commissioni di rete e priority fee; i SOL dell'acquisto diventano token nel portafoglio, quindi il costo reale è dato da commissioni e slippage.

### D: Cosa succede se un portafoglio non ha saldo sufficiente?

**R:** La guida in pagina spiega che il portafoglio viene saltato e si passa al successivo, senza interrompere l'intero ciclo.

### D: Le chiavi private vengono caricate?

**R:** Secondo la pagina, i portafogli importati vengono decodificati e firmati localmente nel browser e solo le transazioni firmate vanno on-chain; fai comunque un backup e non inviare le chiavi a nessuno.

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
