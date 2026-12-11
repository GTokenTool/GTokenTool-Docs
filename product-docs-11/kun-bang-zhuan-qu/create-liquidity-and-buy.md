---
description: "Creare il pool di liquidità PancakeSwap V2 e fare il primo acquisto da più portafogli contemporaneamente: creazione del pool e acquisti finiscono nello stesso blocco."
---

# Creare il pool e comprare subito (solo BNB)

Un token appena distribuito non ha prezzo perché non ha ancora una coppia: il prezzo esiste solo dentro il pool di liquidità. **Creare il pool e comprare subito** impacchetta "creazione del pool V2" e "primo acquisto da più portafogli" in un unico batch, così la transazione di creazione e gli acquisti dei portafogli finiscono per quanto possibile nello stesso blocco, riducendo la finestra in cui i bot possono infilarsi.

Tutto il processo **non richiede la connessione di un portafoglio browser**: la creazione del pool e la commissione di piattaforma partono dalla chiave privata del portafoglio di creazione che inserisci, mentre i portafogli che comprano si aggiungono importando la chiave privata o generandoli, e le chiavi private firmano solo in locale.

## Preparativi

1. Un computer o uno smartphone.
2. Un portafoglio BSC ([come installare MetaMask](../fu-zhu-xin-xi/metamask-installation.md)).
3. La chiave privata del portafoglio di creazione: è quello che crea il pool e paga commissione di piattaforma e gas.
4. Gli indirizzi di TokenA (valuta di prezzo) e TokenB (token del progetto) e le quantità da depositare.
5. Le chiavi private dei portafogli che partecipano al primo acquisto e i rispettivi importi.
6. Commissione di servizio 0,005 BNB per indirizzo, pagata dal portafoglio di creazione per tutti; ogni portafoglio che compra tiene a parte circa 0,001 BNB di gas.

## Passaggi

### 1. Apri la pagina e controlla la rete

Vai su [https://www.gtokentool.com/createLiquidityAndBuy?chainId=56](https://www.gtokentool.com/createLiquidityAndBuy?chainId=56) e verifica che in alto a destra la rete sia **BNB Chain**.

La pagina non richiede la connessione del portafoglio: il portafoglio che crea il pool si importa con la chiave privata al punto 2.

<figure><img src="../.gitbook/assets/en-bz-liqbuy-page.png" alt=""><figcaption><p>Creare il pool e comprare subito: creazione e primi acquisti nello stesso blocco</p></figcaption></figure>

### 2. Inserisci la chiave privata del portafoglio di creazione

In "Chiave privata del portafoglio di creazione" incolla la chiave privata (64 caratteri esadecimali, con o senza 0x).

Sotto compaiono **l'indirizzo del portafoglio** e **il saldo BNB** corrispondenti. Da quel saldo escono creazione del pool, commissione di piattaforma e gas del primo acquisto dello stesso portafoglio di creazione, quindi deve essere capiente.

{% hint style="danger" %}
Usa un portafoglio di creazione nuovo di zecca, non uno in cui tieni asset a lungo termine; la chiave privata firma solo in locale, non viene caricata né salvata su disco.
{% endhint %}

<figure><img src="../.gitbook/assets/en-bz-liqbuy-creator-key.png" alt=""><figcaption><p>Inserisci la chiave privata: la pagina mostra indirizzo e saldo BNB</p></figcaption></figure>

### 3. Compila i parametri di liquidità

* **TokenA**: la valuta di prezzo, WBNB per impostazione predefinita; puoi scegliere una valuta comune dal menu o incollare l'indirizzo del contratto ERC-20.
* **Quantità TokenA**: quanta valuta di prezzo mettere nel pool.
* **Indirizzo TokenB**: l'indirizzo del contratto del token che hai distribuito.
* **Quantità TokenB**: quanti token del progetto mettere nel pool.

Le due quantità fissano il prezzo di apertura: `quantità TokenA ÷ quantità TokenB` è il prezzo iniziale. Dopo la compilazione la pagina mostra simbolo, decimali e saldo del portafoglio.

<figure><img src="../.gitbook/assets/en-bz-liqbuy-liquidity-params.png" alt=""><figcaption><p>Inserisci indirizzi e quantità da depositare di TokenA / TokenB</p></figcaption></figure>

### 4. Imposta l'interruttore di trading (facoltativo)

Se il contratto di TokenB ha un metodo senza argomenti per attivare gli scambi (per esempio `openTrading`), puoi spuntare "Interruttore di trading" e inserire il nome del metodo. Dopo la creazione del pool viene chiamato quel metodo, così non devi andare ad aprire gli scambi a mano.

Se non sei sicuro che TokenB abbia quel metodo, lascia la casella non spuntata.

<figure><img src="../.gitbook/assets/en-bz-liqbuy-trading-switch.png" alt=""><figcaption><p>Interruttore di trading: dopo la creazione richiama il metodo senza argomenti di TokenB per aprire gli scambi</p></figcaption></figure>

### 5. Importa o genera i portafogli che comprano

In "Parametri di acquisto · toolbox" clicca "Genera portafogli" o "Importa portafogli":

* l'importo di acquisto di ogni portafoglio va scritto nella colonna "Importo di acquisto" della tabella, riga per riga;
* se l'importo è uguale per tutti puoi usare "Importo unico" + "Applica a tutti";
* lascia circa 0,001 BNB di gas in ogni portafoglio;
* commissione di piattaforma e costo di creazione del pool li paga il portafoglio di creazione indicato sopra, mentre i portafogli in tabella coprono solo il proprio acquisto e il proprio gas.

<figure><img src="../.gitbook/assets/en-bz-liqbuy-buy-wallets.png" alt=""><figcaption><p>Genera 3 portafogli di acquisto e compila gli importi riga per riga</p></figcaption></figure>

### 6. Clicca "Conferma"

Controlla "Totale commissioni di servizio" (0,005 BNB per indirizzo) e il totale degli acquisti, poi clicca "Conferma".

Prima la pagina simula l'intero bundle e si ferma se una sola operazione non passa, senza spendere nulla; se la simulazione va a buon fine firma in locale e invia:

1. commissione di servizio della piattaforma;
2. autorizzazione di TokenB (se serve);
3. creazione del pool di liquidità V2;
4. primo acquisto di ogni portafoglio.

A operazione riuscita lo stato diventa **on-chain** e sotto compare ogni transazione del bundle (con 3 portafogli sono 6 in tutto); con "Block explorer" apri l'hash.

<figure><img src="../.gitbook/assets/en-bz-liqbuy-on-chain.png" alt=""><figcaption><p>Pool e acquisti riusciti: commissione, creazione e acquisti impacchettati nello stesso blocco</p></figcaption></figure>

## Risultati e cose da sapere

* Creazione del pool e primi acquisti dei portafogli finiscono per quanto possibile nello stesso blocco, così ottieni una posizione di ingresso anticipata; questo riduce lo scarto di tempo, non garantisce il prezzo più basso.
* La commissione di servizio è 0,005 BNB per indirizzo ed è pagata dal portafoglio di creazione per tutti; ogni portafoglio che compra tiene a parte il proprio gas.
* Prima della creazione viene simulato l'intero bundle: se una sola operazione non passa ci si ferma senza spendere; solo dopo la simulazione si invia.
* Le chiavi private firmano solo in locale e non vengono caricate su nessun server. Meglio usare portafogli nuovi e cambiarli subito dopo.
* La pagina funziona sulla mainnet e sulla testnet di BNB Chain, ma la testnet non offre il vero impacchettamento nello stesso blocco: per distribuire un token per davvero vale la mainnet.

## Domande frequenti

### D: Perché la creazione con acquisto immediato fallisce?

**R:** Di solito perché il saldo BNB del portafoglio di creazione non copre commissione, creazione e gas, oppure perché un portafoglio che compra non ha abbastanza BNB. La pagina indica quale operazione non è passata; in fase di simulazione non si spende nulla.

### D: Come si calcola la commissione di servizio?

**R:** 0,005 BNB per indirizzo, pagata dal portafoglio di creazione per tutti; il gas di creazione e quello dei singoli portafogli sono a parte. Si possono usare fino a 46 portafogli.

### D: C'è un rapporto obbligatorio tra le quantità depositate?

**R:** No. Quantità TokenA ÷ quantità TokenB è il prezzo iniziale: impostalo secondo il tuo modello economico e il prezzo di apertura che ti aspetti.

### D: L'interruttore di trading va compilato per forza?

**R:** Serve solo se il contratto di TokenB ha un metodo senza argomenti per aprire gli scambi; altrimenti lascialo vuoto, non blocca creazione e acquisti.

### D: La pagina funziona in testnet?

**R:** Funziona su mainnet e testnet di BNB Chain, ma per distribuire un token per davvero fai riferimento alla mainnet; la testnet non ha il vero impacchettamento nello stesso blocco e il comportamento può essere diverso.

### D: Le chiavi private sono al sicuro?

**R:** Le chiavi private firmano solo in locale e non vengono caricate su nessun server. Usa portafogli nuovi dedicati e cambiali subito dopo la creazione del pool.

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
