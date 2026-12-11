---
description: Procedura completa del bot di capitalizzazione Pump.fun
hidden: true
---

# Bot di capitalizzazione Pump.fun

Il bot di capitalizzazione per Pump.fun è un sistema che opera in automatico, anche in blocco, sui token della curva interna di pump.fun e compra o vende al prezzo obiettivo che imposti. Gestisce più account, esegue le operazioni in blocco con efficienza, riduce tempi e costi e ottimizza l'uso del capitale.

## Video tutorial

{% embed url="https://youtu.be/wwexq1wDYP0" %}
Video tutorial
{% endembed %}

Con lo strumento di trading in blocco del bot puoi gestire più account senza sforzo, eseguire le operazioni con rapidità e contenere costi e tempi.

## Preparativi

1. Un computer o un telefono.
2. Un portafoglio Solana ([come installare Phantom](https://docs.gtokentool.com/solana/auxiliary-tutorial/phantom-wallet-installation)).
3. Le chiavi private dei portafogli con cui operare in blocco.
4. I token necessari per le operazioni.
5. Un po' di SOL per il gas.

## Da sapere

1. Il bot lavora in modalità **rotta singola**: un pool in SOL si trada solo con SOL.
2. Al momento il bot supporta i pool di pump.
3. Nei progetti appena aperti il prezzo è instabile e spesso serve **alzare lo slippage** perché l'operazione vada a buon fine.
4. Le cause più comuni di fallimento sono: saldo insufficiente (controlla se i parametri sono corretti), transazione scaduta (nodo lento), procedura non rispettata (per esempio aver iniziato senza controllare il pool), commissione del miner troppo bassa (puoi aumentarla).
5. Le chiavi private non vengono salvate sulla piattaforma: tutto avviene nel frontend, quindi puoi stare tranquillo. Se preferisci, usa un portafoglio nuovo.

## Procedura

### 1. Collega il portafoglio

Apri la pagina: [https://sol.gtokentool.com/zh-CN/market/pumpMarket](https://sol.gtokentool.com/zh-CN/market/pumpMarket), clicca in alto a destra per collegare il portafoglio e scegli la rete Main.

<figure><img src="../../.gitbook/assets/Snipaste_2025-08-11_11-33-41.png" alt=""><figcaption></figcaption></figure>

### 2. Inserisci il token su cui operare in blocco

Cerca il token tramite il suo contratto e selezionalo.

<figure><img src="../../.gitbook/assets/Snipaste_2025-08-11_11-36-33.png" alt=""><figcaption></figcaption></figure>

<figure><img src="../../.gitbook/assets/Snipaste_2025-08-11_11-37-03.png" alt=""><figcaption></figcaption></figure>

<figure><img src="../../.gitbook/assets/Snipaste_2025-08-11_11-37-13.png" alt=""><figcaption></figcaption></figure>

### 3. Controlla il prezzo corrente del token nel pool

Dopo aver scelto il token, scorri fino al registro in fondo alla pagina per vedere il prezzo corrente del token nel pool. Con `Svuota il registro` cancelli i messaggi; se dopo averlo svuotato vuoi ricontrollare il prezzo, clicca `Controlla il pool`.

<figure><img src="../../.gitbook/assets/Snipaste_2025-08-11_11-38-28.png" alt=""><figcaption></figcaption></figure>

### 4. Importa i portafogli

Importa i portafogli in blocco e controllane i saldi; con `Aggiorna portafogli` li aggiorni. Con `Elimina tutto` li togli tutti. Spuntati i portafogli, con `Vendi tutto` vendi in un colpo il token di destinazione che contengono. Il pulsante `Elimina` rimuove un singolo portafoglio, `Vendi` vende il token di destinazione di quel portafoglio, e l'icona di aggiornamento accanto al token ne rinfresca il saldo nel portafoglio.

<figure><img src="../../.gitbook/assets/Snipaste_2025-08-11_11-39-42.png" alt=""><figcaption></figcaption></figure>

### 5. Imposta i parametri

**Modalità di trading:** Pump → compra il token; Dump → vende il token; Volume di trading → compra e vende in modo casuale.

**Prezzo obiettivo:** in modalità Pump il <mark style="color:purple;">prezzo obiettivo deve essere più alto del prezzo attuale</mark>. In modalità Dump deve essere <mark style="color:purple;">più basso del prezzo attuale</mark>.

**Importo:** in modalità Pump è la quantità di SOL che spendi; in modalità Dump è la quantità di token che vendi.

* **Tutto:** vende tutti i token in un colpo, senza guardare prezzo e slippage.
* **Casuale:** compra o vende importi casuali nell'intervallo impostato.
* **Fisso:** compra un importo fisso di SOL oppure vende una quantità fissa di token.

**Probabilità di acquisto (%):** in modalità Volume, la probabilità di eseguire un acquisto.

**Probabilità di vendita (%):** in modalità Volume, la probabilità di eseguire una vendita.

**Importo d'acquisto:** l'intervallo di importo per comprare.

**Percentuale di vendita (%):** la percentuale di token da vendere.

**Soglia minima di token da vendere:** sotto questa quantità il bot smette di vendere e compra soltanto.

**Intervallo di esecuzione:** l'attesa tra un acquisto o una vendita e l'altro, in secondi.

**Slippage:** la perdita massima accettata per ogni operazione. Con i token appena lanciati conviene tenerlo più alto.

**Gas:** incide sulla velocità: in linea di principio, più commissione dai, più la transazione è veloce.

* Default: 500000 gas in più, circa 0.000175 SOL.
* Veloce: 1000000 gas in più, circa 0.00035 SOL.
* Altro: inserisci il gas che preferisci.

**Numero di cicli:** quante volte operare. <mark style="color:purple;">Se lo imposti, il bot si ferma da solo raggiunto il numero indicato, senza intervento manuale.</mark> Un ciclo equivale a un passaggio su tutti i portafogli.

**Multithread:** con il multithread i portafogli competono tra loro ed è normale che i portafogli nuovi falliscano; dopo un ciclo si assesta.

{% hint style="warning" %}
Se il nostro nodo non soddisfa i requisiti di thread che ti servono, acquista un nodo privato.

Se clicchi stop e i thread non si fermano, clicca più volte; scegliendo il dump totale si ferma da solo.
{% endhint %}

**Parametri della modalità Pump:**

<figure><img src="../../.gitbook/assets/Snipaste_2025-08-11_11-41-57.png" alt=""><figcaption></figcaption></figure>

**Parametri della modalità Dump:**

<figure><img src="../../.gitbook/assets/Snipaste_2025-08-11_11-49-31.png" alt=""><figcaption></figcaption></figure>

**Parametri della modalità Volume di trading:**

<figure><img src="../../.gitbook/assets/Snipaste_2025-08-11_11-51-18.png" alt=""><figcaption></figcaption></figure>

### 6. Avvia le operazioni in blocco

Spunta i portafogli e clicca `Avvia` per iniziare. Puoi seguire il registro in tempo reale. A fine operazione puoi cliccare `Vedi l'hash` nel registro, copiare l'hash e controllare la transazione sul [block explorer](https://solscan.io/), oppure usare l'icona di aggiornamento accanto al token per verificare che l'operazione sia andata a buon fine.

**Esempio in modalità Pump:**

<figure><img src="../../.gitbook/assets/Snipaste_2025-08-11_11-47-29.png" alt=""><figcaption></figcaption></figure>

<figure><img src="../../.gitbook/assets/Snipaste_2025-08-11_11-17-53.png" alt=""><figcaption></figcaption></figure>

{% hint style="warning" %}
**Nota**: questo bot opera soprattutto sui token della curva interna PUMP. Se il token è già passato su Raydium, usa l'altro bot e scegli Raydium AMM.
{% endhint %}

## Domande frequenti

### D: Perché non trova il mio pool?

**R:** Al momento il bot non supporta i token Token2022: per quel tipo di token il pool può non essere trovato.

### D: Se importo più indirizzi per il volume anti-sandwich, il numero di cicli vale per indirizzo o in totale?

**R:** Il numero è il totale su tutti gli indirizzi. Un ciclo è un acquisto più una vendita per indirizzo; i portafogli si alternano finché non si raggiunge il totale impostato.

### D: Questo bot serve per comprare meme appena lanciati?

**R:** Il bot di capitalizzazione è pensato per il controllo del prezzo da parte del team di progetto, non per comprare token appena lanciati. Puoi usarlo per tradare, ma non compra e vende rapidamente come i bot tipo PEPE BOT: questa funzione per ora non c'è.

### D: Quanti portafogli posso importare?

**R:** Per mantenere l'operazione stabile e fluida è meglio importare meno di 100 portafogli per volta.

### D: La piattaforma riceve le mie chiavi private?

**R:** Assolutamente no: le chiavi private non vengono salvate sulla piattaforma e tutte le operazioni avvengono nel frontend. Se preferisci, usa un portafoglio nuovo.

[_**GTokenTool | Creare token, airdrop in blocco e bot di market making: la cassetta degli attrezzi per Solana**_](https://sol.gtokentool.com)

**Sicuro e open source, per un'esperienza Solana completa e senza attriti.**

Community GTokenTool:

Telegram: [**https://t.me/gtokentool**](https://t.me/gtokentool)

Twitter: [**https://x.com/gtokentool**](https://x.com/gtokentool)

Gitbook: [**https://docs.gtokentool.com/**](https://docs.gtokentool.com/)

Github: [**https://github.com/Gtokentool/docs/blob/master/SUMMARY.md**](https://github.com/Gtokentool/docs/blob/master/SUMMARY.md)

YouTube: [**https://www.youtube.com/@GTokenTool**](https://www.youtube.com/@GTokenTool)

<mark style="color:purple;background-color:orange;">**GTokenTool**</mark>_<mark style="color:purple;background-color:orange;">si riserva il diritto di modificare, cambiare o annullare questo avviso in qualsiasi momento, a sua esclusiva discrezione e per qualsiasi motivo, senza preavviso. Le informazioni sopra riportate sono solo di riferimento; GTokenTool non fornisce alcuna raccomandazione o garanzia su asset virtuali, prodotti o promozioni su questa piattaforma. Il prezzo degli asset virtuali è molto volatile e investire o negoziare asset virtuali comporta rischi elevati. Investi con prudenza.</mark>_
