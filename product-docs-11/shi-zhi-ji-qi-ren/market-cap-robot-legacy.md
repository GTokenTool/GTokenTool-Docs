---
description: "Bot capitalizzazione (versione precedente): interfaccia e flusso della vecchia versione"
---

# Bot capitalizzazione (versione precedente)

> Questa è la guida alla versione precedente del bot. La nuova versione è online: interfaccia e funzioni sono in [Bot capitalizzazione](market-cap-robot.md).

## Video tutorial del bot capitalizzazione

{% embed url="https://www.youtube.com/watch?v=vPbpNPzt8qs" %}

## Chain e swap supportati dal bot

* ETH: Uniswap V2, Uniswap V3
* BSC: PancakeSwap V2, PancakeSwap V3, PancakeSwap V4(CLAMM), FOUR, Flap
* ARB: Uniswap V2, Uniswap V3
* BASE: Uniswap V2, Uniswap V3
* Polygon: QuickSwap V2, Uniswap V2, Uniswap V3
* X Layer: PotatoSwap V2
* Robinhood: Uniswap V2, Uniswap V3, Flap

## Come si usa, passo per passo

### 1. Connetti il portafoglio

Bot: [https://robotv2.gtokentool.com/#/marketbot](https://robotv2.gtokentool.com/#/marketbot)

Apri la pagina del bot, tocca in alto a destra per connettere il portafoglio (scegli MetaMask) e poi seleziona la chain. Nella demo uso la testnet BSC. Attenzione: la rete del portafoglio collegato deve coincidere con la chain scelta, per evitare perdite inutili.

<mark style="color:purple;">Costo per i non abbonati: 0.0001 BNB per transazione; le altre chain hanno prezzi diversi, fa fede quanto indicato in pagina.</mark> Toccando «`Sblocca i vantaggi dell'abbonamento`» si apre la pagina di attivazione.

<figure><img src="../.gitbook/assets/Snipaste_2025-11-19_15-55-01.png" alt=""><figcaption><p>Connetti il portafoglio</p></figcaption></figure>

<figure><img src="../.gitbook/assets/en-Snipaste_2025-11-19_15-56-14.png" alt=""><figcaption><p>Scegli la chain</p></figcaption></figure>

### 2. Configurazione di base

Scegli l'exchange, inserisci l'indirizzo del token e seleziona o digita il tipo di pool. Con PancakeSwap V3 devi scegliere anche il livello di commissione della pool.

<figure><img src="../.gitbook/assets/Snipaste_2025-11-19_16-01-29.png" alt=""><figcaption><p>Configura i dati del token</p></figcaption></figure>

Fatto questo, tocca «`Cerca pool`» e verifica che i dati della pool siano corretti. Se la ricerca fallisce, controlla i dati inseriti.

<figure><img src="../.gitbook/assets/Snipaste_2025-11-19_16-04-32.png" alt=""><figcaption><p>Cerca la pool</p></figcaption></figure>

### 3. Scegli la modalità e configura i parametri

Ci sono quattro modalità: pump, dump, volume di scambio e compra sui ribassi e rivendi sui rialzi.

#### Modalità pump:

* **Calcolo dell'acquisto:** importo, quantità (se i due valori coincidono l'importo è fisso)
* **Pausa:** 8~15 secondi di default, modificabile
* **Slippage:** obbligatorio, imposta secondo le tue esigenze
* **Impostazioni avanzate:** facoltative
* **Uso dei portafogli:** sequenziale, casuale
* **Prezzo target:** il programma si ferma al raggiungimento (<mark style="color:purple;">in modalità pump il prezzo target deve essere superiore al prezzo attuale</mark>)
* **gasLimit**_**gasPrice**_**portafogli in parallelo:** più portafogli comprano e vendono insieme (<mark style="color:purple;">in modalità pump è supportato solo l'acquisto con un clic e il calcolo d'acquisto deve essere per importo</mark>), con numero di esecuzioni impostabile (default una)

Se usi i portafogli in parallelo, prima tocca «`Autorizza`» e poi «`Acquisto con un clic`».

<figure><img src="../.gitbook/assets/en-Snipaste_2025-11-19_16-28-52.png" alt=""><figcaption><p>Parametri della modalità pump</p></figcaption></figure>

#### Modalità dump:

* **Calcolo della vendita:** percentuale, importo, quantità (se i due valori coincidono l'importo è fisso)
* **Pausa:** 8~15 secondi di default, modificabile
* **Slippage:** obbligatorio, imposta secondo le tue esigenze
* **Impostazioni avanzate:** facoltative
* **Uso dei portafogli:** sequenziale, casuale
* **Prezzo target:** il programma si ferma al raggiungimento (<mark style="color:purple;">in modalità dump il prezzo target deve essere inferiore al prezzo attuale</mark>)
* **gasLimit**_**gasPrice**_**portafogli in parallelo:** più portafogli comprano e vendono insieme (<mark style="color:purple;">in modalità dump è supportata solo la vendita con un clic e il calcolo della vendita deve essere per quantità o percentuale</mark>), con numero di esecuzioni impostabile (default una)

Se usi i portafogli in parallelo, prima tocca «`Autorizza`» e poi «`Vendita con un clic`».

<figure><img src="../.gitbook/assets/en-Snipaste_2025-11-19_16-36-20.png" alt=""><figcaption><p>Parametri della modalità dump</p></figcaption></figure>

#### Modalità volume di scambio:

* **Probabilità di acquisto:** la probabilità di vendita si calcola da sola (se l'acquisto è al 40%, la vendita è al 60%)
* **Calcolo dell'acquisto:** importo, quantità (se i due valori coincidono l'importo è fisso)
* **Calcolo della vendita:** percentuale, importo, quantità (se i due valori coincidono l'importo è fisso)
* **Pausa:** 8~15 secondi di default, modificabile
* **Prezzo minimo:** se durante l'esecuzione il prezzo scende sotto, il bot si ferma; default 0 (facoltativo)
* **Prezzo massimo:** se durante l'esecuzione il prezzo sale sopra, il bot si ferma; default infinito (facoltativo)
* **Slippage:** obbligatorio, imposta secondo le tue esigenze
* **Impostazioni avanzate:** facoltative
* **Uso dei portafogli:** sequenziale, casuale
* **gasLimit**_**gasPrice**_**portafogli in parallelo:** più portafogli comprano e vendono insieme (<mark style="color:purple;">la modalità volume non la supporta</mark>), con numero di esecuzioni impostabile (default una)

<figure><img src="../.gitbook/assets/en-Snipaste_2025-11-19_16-45-58.png" alt=""><figcaption><p>Parametri della modalità volume</p></figcaption></figure>

#### Modalità compra sui ribassi e rivendi sui rialzi:

* **Calcolo dell'acquisto:** importo, quantità (se i due valori coincidono l'importo è fisso)
* **Calcolo della vendita:** percentuale, importo, quantità (se i due valori coincidono l'importo è fisso)
* **Pausa:** 8~15 secondi di default, modificabile
* **Prezzo minimo:** sotto un certo prezzo inizia a comprare, per sostenere il prezzo nella gestione della capitalizzazione
* **Prezzo massimo:** sopra un certo prezzo inizia a vendere, come limite massimo nella gestione della capitalizzazione
* **Slippage:** obbligatorio, imposta secondo le tue esigenze
* **Impostazioni avanzate:** facoltative
* **Uso dei portafogli:** sequenziale, casuale
* **gasLimit**_**gasPrice**_**portafogli in parallelo:** più portafogli comprano e vendono insieme (<mark style="color:purple;">questa modalità non la supporta</mark>), con numero di esecuzioni impostabile (default una)

<figure><img src="../.gitbook/assets/en-Snipaste_2025-11-19_18-07-57.png" alt=""><figcaption><p>Parametri della modalità compra sui ribassi e rivendi sui rialzi</p></figcaption></figure>

### 4. Importa i portafogli

Tocca «`Importa portafoglio`», inserisci la chiave privata e conferma con «`Importa`».

<figure><img src="../.gitbook/assets/Snipaste_2025-11-19_18-12-47.png" alt=""><figcaption><p>Importa il portafoglio</p></figcaption></figure>

Dopo l'importazione, sotto compaiono saldo del portafoglio, saldo del token della pool e saldo del token. Se non compaiono, tocca «Aggiorna» per leggere i saldi più recenti.<mark style="color:purple;">Meglio aggiornare prima di ogni operazione, per evitare transazioni fallite per saldo insufficiente.</mark>

<figure><img src="../.gitbook/assets/Snipaste_2025-11-19_18-16-03.png" alt=""><figcaption><p>Portafoglio importato</p></figcaption></figure>

### 5. Avvia le operazioni

Tocca «`Avvia`» per iniziare. Se non hai impostato un prezzo target né attivato i portafogli in parallelo, devi fermare tu con «`Ferma`». A operazione riuscita compare l'hash: toccandolo si apre l'explorer della chain per vedere i dettagli.

#### Modalità pump:

<figure><img src="../.gitbook/assets/Snipaste_2025-11-19_18-23-16.png" alt=""><figcaption><p>Log della modalità pump</p></figcaption></figure>

Tocca «`Aggiorna`» per vedere se l'acquisto è andato a buon fine.

<figure><img src="../.gitbook/assets/Snipaste_2025-11-19_18-29-57.png" alt=""><figcaption><p>Esito della modalità pump</p></figcaption></figure>

#### Modalità dump:

<figure><img src="../.gitbook/assets/Snipaste_2025-11-19_18-31-34.png" alt=""><figcaption><p>Log della modalità dump</p></figcaption></figure>

Tocca «`Aggiorna`» per vedere se la vendita è andata a buon fine.

<figure><img src="../.gitbook/assets/Snipaste_2025-11-19_18-32-22.png" alt=""><figcaption><p>Esito della modalità dump</p></figcaption></figure>

#### Modalità volume di scambio:

<figure><img src="../.gitbook/assets/Snipaste_2025-11-19_18-52-06.png" alt=""><figcaption><p>Log della modalità volume</p></figcaption></figure>

Tocca «`Aggiorna`» per vedere se l'operazione è andata a buon fine.

<figure><img src="../.gitbook/assets/Snipaste_2025-11-19_18-41-33.png" alt=""><figcaption><p>Esito della modalità volume</p></figcaption></figure>

#### Modalità compra sui ribassi e rivendi sui rialzi:

<figure><img src="../.gitbook/assets/Snipaste_2025-11-19_18-56-42.png" alt=""><figcaption><p>Log della modalità compra sui ribassi e rivendi sui rialzi</p></figcaption></figure>

Tocca «`Aggiorna`» per vedere se l'operazione è andata a buon fine.

<figure><img src="../.gitbook/assets/Snipaste_2025-11-19_18-56-57.png" alt=""><figcaption><p>Esito della modalità compra sui ribassi e rivendi sui rialzi</p></figcaption></figure>

### 6. Altre funzioni

#### Genera portafogli:

Tocca «`Genera portafogli`», inserisci quanti e conferma con «`OK`».<mark style="color:purple;">Attenzione: la generazione sovrascrive i portafogli esistenti e non si può annullare. Salva sempre le chiavi private dei portafogli che hai già.</mark><mark style="color:purple;background-color:purple;">Uso gratuito.</mark>

<figure><img src="../.gitbook/assets/Snipaste_2025-11-19_19-00-32.png" alt=""><figcaption><p>Genera portafogli</p></figcaption></figure>

A generazione completata tocca «`Esporta chiavi private`».<mark style="color:purple;">Verifica che i dati siano stati scaricati completi, per evitare perdite inutili.</mark>

<figure><img src="../.gitbook/assets/Snipaste_2025-11-19_19-08-04.png" alt=""><figcaption><p>Esporta le chiavi private</p></figcaption></figure>

#### Trasferimento:

Tocca il pulsante `Trasferisci` accanto al token per distribuire il token dal portafoglio collegato a ogni portafoglio.<mark style="color:purple;">Ogni trasferimento costa 0.02 BNB, pagati dal portafoglio collegato; per gli abbonati è la metà.</mark>

<figure><img src="../.gitbook/assets/Snipaste_2025-11-19_19-10-37.png" alt=""><figcaption><p>Trasferimento in blocco</p></figcaption></figure>

A trasferimento riuscito compare una conferma; puoi anche toccare «`Aggiorna`» per vedere l'esito.

<figure><img src="../.gitbook/assets/Snipaste_2025-11-19_19-15-05.png" alt=""><figcaption><p>Trasferimento in blocco riuscito</p></figcaption></figure>

#### Vendita da singolo portafoglio:

Tocca `Vendi` accanto a un portafoglio per vendere tutti i token che contiene.<mark style="color:purple;">Il costo è lo stesso della modalità dump,</mark><mark style="color:purple;background-color:purple;">gratis per gli abbonati.</mark>

<figure><img src="../.gitbook/assets/Snipaste_2025-11-19_19-17-41.png" alt=""><figcaption><p>Vendita da singolo portafoglio</p></figcaption></figure>

#### Svuota tutto con un clic:

Tocca «`Svuota tutto con un clic`» per vendere i token di tutti i portafogli.<mark style="color:purple;">Il costo è lo stesso della modalità dump,</mark><mark style="color:purple;background-color:purple;">gratis per gli abbonati.</mark>

<figure><img src="../.gitbook/assets/Snipaste_2025-11-19_19-20-45.png" alt=""><figcaption><p>Svuota tutto con un clic</p></figcaption></figure>

#### Raccolta:

Tocca il pulsante di raccolta accanto al token per raccogliere i token di tutti i portafogli su un indirizzo scelto.<mark style="color:purple;background-color:purple;">Uso gratuito.</mark>

<figure><img src="../.gitbook/assets/Snipaste_2025-11-19_19-23-01.png" alt=""><figcaption><p>Raccolta in blocco</p></figcaption></figure>

## Domande frequenti

### D: I portafogli che comprano e vendono in blocco vengono riconosciuti come sandwich o bot?

**R:** No. Sandwich e bot sfruttano il front-running dei blocchi, quindi si riconoscono facilmente. Tutte le compravendite del sistema di gestione della capitalizzazione sono transazioni normali e non vengono identificate come bot.

### D: La piattaforma riceve le tue chiavi private?

**R:** Assolutamente no. Le chiavi private non vengono salvate sulla piattaforma: tutto gira lato frontend, puoi usarlo tranquillamente.

### D: Quanti portafogli posso importare al massimo?

**R:** Per mantenere stabilità e fluidità, meglio importarne meno di 100 alla volta.

### D: Costo del trasferimento per chain (metà per gli abbonati)?

**R:** Cambia da chain a chain, fa fede quanto indicato in pagina.

* Ethereum: 0.002 ETH
* BSC: 0.02 BNB
* Arbitrum: 0.002 ETH
* Base: 0.002 ETH
* Polygon: 0 POL
* X Layer: 0.05 OKB
* Robinhood: 0.002 ETH

### D: Costo per i non abbonati sulle varie chain?

**R:** Cambia da chain a chain, fa fede quanto indicato in pagina.

* Ethereum: 0.00003 ETH
* BSC: 0.0001 BNB
* Arbitrum: 0.00003 ETH
* Base: 0.00003 ETH
* Polygon: 0.2 POL
* X Layer: 0.001 OKB
* Robinhood: 0.00003 ETH

### D: Quali sono gli errori più comuni?

* C'è gas ma il token della pool non basta

<figure><img src="../.gitbook/assets/Snipaste_2025-11-24_10-08-38.png" alt=""><figcaption></figcaption></figure>

* Il token della pool basta ma il gas no

<figure><img src="../.gitbook/assets/Snipaste_2025-11-24_10-13-20.png" alt=""><figcaption></figcaption></figure>

* Mancano sia il gas sia il token della pool

<figure><img src="../.gitbook/assets/Snipaste_2025-11-24_10-10-19.png" alt=""><figcaption></figcaption></figure>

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
