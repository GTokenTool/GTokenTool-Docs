---
hidden: true
---

# Vendita automatica Solana

## Preparativi

1. Un computer o un telefono.
2. Un portafoglio Solana ([come installare Phantom](https://docs.gtokentool.com/solana/auxiliary-tutorial/phantom-wallet-installation)).
3. Le chiavi private dei portafogli con cui fare le operazioni in blocco.
4. I token necessari per le operazioni in blocco.
5. Un po' di SOL per il gas.

## Da sapere

1. Il bot lavora in modalità **rotta singola**: un pool in SOL si trada solo con SOL.
2. Sono supportati tutti i tipi di pool.
3. Nei progetti appena aperti il prezzo è instabile e spesso serve **alzare lo slippage** perché l'operazione vada a buon fine.
4. Le cause più comuni di fallimento sono: saldo insufficiente (controlla se i parametri sono corretti), transazione scaduta (nodo lento), procedura non rispettata (per esempio aver iniziato senza controllare il pool), commissione del miner troppo bassa (puoi aumentarla).
5. Le chiavi private non vengono salvate sulla piattaforma: tutto avviene nel frontend, quindi puoi stare tranquillo. Se preferisci, usa un portafoglio nuovo.

## Procedura di vendita automatica

### 1. Collega il portafoglio

Apri la pagina: [https://sol.gtokentool.com/zh-CN/market/AutoSell](https://sol.gtokentool.com/zh-CN/market/AutoSell), clicca in alto a destra per collegare il portafoglio e scegli la rete Main.

<figure><img src="../../.gitbook/assets/Snipaste_2025-05-15_13-08-22.png" alt=""><figcaption></figcaption></figure>

### 2. Inserisci il token su cui operare in blocco

Cerca il token tramite il suo contratto e selezionalo.

<figure><img src="../../.gitbook/assets/Snipaste_2025-05-15_13-07-00.png" alt=""><figcaption></figcaption></figure>

Poi scegli il token di base corrispondente.

<figure><img src="../../.gitbook/assets/Snipaste_2025-05-15_13-06-19.png" alt=""><figcaption></figcaption></figure>

<figure><img src="../../.gitbook/assets/Snipaste_2025-05-15_11-11-26.png" alt=""><figcaption></figcaption></figure>

### 3. Controlla l'ID del pool

Dopo aver scelto il token, scorri fino al registro in fondo alla pagina per vedere l'ID del pool e il prezzo corrente. Con `Svuota il registro` cancelli i messaggi; se dopo averlo svuotato vuoi ricontrollare l'ID del pool, clicca `Controlla il pool`.

<figure><img src="../../.gitbook/assets/Snipaste_2025-05-15_13-04-44.png" alt=""><figcaption></figcaption></figure>

### 4. Imposta i parametri

**Modalità:** compra e poi vendi; solo vendita.

**Importo:** quattro possibilità.

* Tutto: compra tutti i token in un colpo, senza guardare prezzo e slippage.
* Casuale: compra un importo casuale nell'intervallo impostato.
* Fisso: compra un importo fisso di SOL.
* Percentuale casuale: compra in base a una percentuale casuale nell'intervallo impostato.

**Quantità da vendere (%):** la percentuale dell'importo da vendere.

**Variazione di prezzo (%):** il prezzo a cui vendere. <mark style="color:purple;">Compra e poi vendi</mark>: con una variazione del 2%, se compri a 100 vende a 102. <mark style="color:purple;">Solo vendita</mark>: con una variazione del 2%, se il prezzo attuale è 100 la vendita avviene a 102 e tutti i portafogli vendono a 102. <mark style="color:purple;">Se il prezzo non arriva a quel livello entro il tempo di vendita, la vendita avviene al prezzo del momento in cui scade il tempo.</mark>

**Tempo di vendita:** l'attesa dopo ogni acquisto prima di eseguire la vendita, in secondi.

**Intervallo di esecuzione:** l'attesa tra un portafoglio e l'altro, in secondi.

**Slippage:** la perdita massima accettata per ogni operazione. Con i token appena lanciati conviene tenerlo più alto.

**RPC:** il nodo predefinito è pubblico e più lento; se ti serve più velocità puoi inserire il tuo nodo RPC.

**PUMP non riesce a controllare il pool:** attiva questa opzione quando con PUMP il controllo del pool non funziona.

**Scelta automatica del DEX:** se conosci il DEX puoi sceglierlo a mano; se non lo conosci, attiva questa opzione. <mark style="color:purple;">Se con la scelta manuale del DEX la transazione non va a buon fine, passa alla scelta automatica e riprova.</mark>

**Gas:** incide sulla velocità: in linea di principio, più commissione dai, più la transazione è veloce.

* Default: 500000 gas in più, circa 0.000175 SOL.
* Veloce: 1000000 gas in più, circa 0.00035 SOL.
* Altro: inserisci il gas che preferisci.

{% hint style="warning" %}
Se il nostro nodo non soddisfa i requisiti di thread che ti servono, acquista un nodo dedicato.

Se clicchi "Ferma" e i thread non si fermano, clicca più volte. Se scegli di vendere tutto, si fermano da soli.
{% endhint %}

<figure><img src="../../.gitbook/assets/Snipaste_2025-05-15_11-12-07.png" alt=""><figcaption></figcaption></figure>

### 5. Importa i portafogli e imposta i parametri

Importa i portafogli in blocco e controllane i saldi; con `Aggiorna portafogli` li aggiorni, con `Elimina` togli un portafoglio e con vendi puoi vendere da un singolo portafoglio. Compila `Variazione di prezzo` e `Tempo di vendita`. <mark style="color:purple;">Se li hai già impostati sopra puoi anche non toccarli: tutti i portafogli usano i valori comuni, oppure puoi impostarli singolarmente.</mark>

<figure><img src="../../.gitbook/assets/Snipaste_2025-05-15_11-12-23.png" alt=""><figcaption></figcaption></figure>

### 6. Avvia le operazioni in blocco

Puoi seguire il registro in tempo reale.

<figure><img src="../../.gitbook/assets/Snipaste_2025-05-15_11-12-37.png" alt=""><figcaption></figcaption></figure>

[_**GTokenTool | Creare token, airdrop in blocco e bot di market making: la cassetta degli attrezzi per Solana**_](https://sol.gtokentool.com)

**Sicuro e open source, per un'esperienza Solana completa e senza attriti.**

Community GTokenTool:

Telegram: [**https://t.me/gtokentool**](https://t.me/gtokentool)

Twitter: [**https://x.com/gtokentool**](https://x.com/gtokentool)

Gitbook: [**https://docs.gtokentool.com/**](https://docs.gtokentool.com/)

Github: [**https://github.com/Gtokentool/docs/blob/master/SUMMARY.md**](https://github.com/Gtokentool/docs/blob/master/SUMMARY.md)

YouTube: [**https://www.youtube.com/@GTokenTool**](https://www.youtube.com/@GTokenTool)

<mark style="color:purple;background-color:orange;">**GTokenTool**</mark>_<mark style="color:purple;background-color:orange;">si riserva il diritto di modificare, cambiare o annullare questo avviso in qualsiasi momento, a sua esclusiva discrezione e per qualsiasi motivo, senza preavviso. Le informazioni sopra riportate sono solo di riferimento; GTokenTool non fornisce alcuna raccomandazione o garanzia su asset virtuali, prodotti o promozioni su questa piattaforma. Il prezzo degli asset virtuali è molto volatile e investire o negoziare asset virtuali comporta rischi elevati. Investi con prudenza.</mark>_
