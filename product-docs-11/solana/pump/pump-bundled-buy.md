---
description: Comprare un token di pump.fun da più portafogli importati in un unico Jito Bundle.
---

# Comprare su Pump con un clic

"Acquisto in blocco da portafogli importati" permette a più portafogli di comprare insieme, passando dal router, in un unico Jito Bundle. La pagina spiega che su Pump (curva interna) e PumpSwap si possono usare fino a circa **10** portafogli, su Raydium circa **15**; la commissione di servizio è di **0.005 SOL per portafoglio** (0.001 SOL per gli abbonati) e, insieme alla mancia Jito, viene pagata dal **primo portafoglio importato**; lo slippage è fisso al 100%.

## Video tutorial

{% embed url="https://youtu.be/XoTYUGJOiRI" %}

## Preparativi

1. Un portafoglio Solana ([come installare Phantom](../auxiliary-tutorial/phantom-wallet-installation.md)), con rete **Solana Mainnet**.
2. L'indirizzo del token da comprare e i portafogli importati con cui comprare.
3. Per ogni portafoglio, come indicato nella guida in pagina, lascia: importo d'acquisto della riga × 1.01, più circa 0.007 SOL di gas; il primo portafoglio importato deve coprire anche il totale delle commissioni di servizio e la mancia Jito.
4. **Costi (fa fede quanto mostra la pagina)**: la commissione indicata è **0.005 SOL**; le fasce di mancia sono **0.0001** standard / **0.0003** veloce / **0.0008** SOL ultra.

## Procedura

### 1. Apri la pagina di acquisto in blocco

Apri: [https://sol.gtokentool.com/zh-CN/pump/pumpBuy](https://sol.gtokentool.com/zh-CN/pump/pumpBuy)

Il titolo della pagina è "Acquisto in blocco da portafogli importati". Clicca **Connect** per collegare il portafoglio.

<figure><img src="../../.gitbook/assets/en-solpump-pump-buy-01-full.png" alt="Pagina Acquisto in blocco da portafogli importati non connessa, vista intera"><figcaption><p>Pagina non connessa: token da comprare, elenco portafogli e mancia di accelerazione</p></figcaption></figure>

### 2. Indica il token da comprare

In "01 Token da comprare", seguendo il campo "Scegli o inserisci l'indirizzo del token", inserisci o seleziona il token.

<figure><img src="../../.gitbook/assets/en-solpump-pump-buy-02-token.png" alt="Campo token da comprare vuoto"><figcaption><p>Scegli o inserisci l'indirizzo del token da comprare</p></figcaption></figure>

### 3. (Facoltativo) Compra su un indirizzo specifico

Il campo "Compra il token su un indirizzo specifico (facoltativo)" spiega che il TOKEN acquistato viene inviato all'indirizzo indicato, altrimenti resta sull'account di riferimento. Puoi usare il pulsante "Portafoglio attuale" (segui le indicazioni in pagina).

<figure><img src="../../.gitbook/assets/en-solpump-pump-buy-03-recv-optional.png" alt="Campo facoltativo dell'indirizzo di ricezione"><figcaption><p>Puoi indicare un indirizzo di ricezione facoltativo; se lo lasci vuoto, il token arriva sull'account importato corrispondente</p></figcaption></figure>

### 4. Importa i portafogli e inserisci le quantità

In "02 Elenco portafogli" clicca "Importa portafoglio". Se l'elenco è vuoto la pagina avvisa che non ci sono portafogli importati e invita a cliccare "Importa portafoglio". Le colonne sono: #, indirizzo, saldo SOL, quantità d'acquisto, azioni. Il riepilogo mostra numero di indirizzi, saldo SOL e quantità totale da comprare.

{% hint style="warning" %}
La chiave privata viene usata solo in locale per firmare. Non inviarla a nessuno. Dopo l'importazione puoi cliccare "Aggiorna portafogli" per controllare i saldi e poi inserire la quantità di ogni riga.
{% endhint %}

<figure><img src="../../.gitbook/assets/en-solpump-pump-buy-04-wallets-empty.png" alt="Elenco portafogli vuoto per l'acquisto in blocco"><figcaption><p>Dopo l'importazione compila la quantità di ogni riga; finché non importi, l'elenco resta vuoto</p></figcaption></figure>

### 5. Imposta la mancia e invia

In "03 Mancia di accelerazione" scegli standard / veloce / ultra oppure un valore personalizzato. Finché non sei connesso il pulsante è **Connect**; dopo la connessione, controllata la quantità totale, invia con il pulsante della pagina e conferma nel portafoglio. Se il bundle non arriva on-chain, secondo la guida non vengono addebitati né commissione di servizio né mancia (in questa guida non ci sono screenshot di hash riusciti).

<figure><img src="../../.gitbook/assets/en-solpump-pump-buy-05-tip-fee.png" alt="Mancia di accelerazione e commissione di 0.005 SOL"><figcaption><p>Scegli la fascia di mancia; la commissione indicata è 0.005 SOL</p></figcaption></figure>

## Risultato e cose da sapere

* Tutti gli ordini partono insieme come un unico Jito Bundle: o tutti o nessuno.
* Il primo portafoglio importato deve coprire commissione di servizio × numero di portafogli, mancia Jito e, se hai indicato un indirizzo di ricezione, l'eventuale rent del token account.
* Gli importi possono essere diversi da un portafoglio all'altro; con righe vuote di solito non si può inviare.
* La pagina riconosce da sola se il token è ancora sulla curva o è già su PumpSwap; i token in migrazione potrebbero non essere acquistabili.

## Domande frequenti

### D: Quanto SOL serve su ogni portafoglio?

**R:** La guida in pagina indica: almeno l'importo della riga × 1.01, più 0.007 SOL di gas. Il primo portafoglio importato paga anche la commissione di servizio e la mancia Jito.

### D: Tutti i portafogli devono comprare lo stesso importo?

**R:** No. Ogni indirizzo importato ha il proprio campo per la quantità d'acquisto.

### D: Quanti portafogli posso usare al massimo?

**R:** La presentazione e la guida indicano: 10 per Pump (curva interna) e PumpSwap, 15 per Raydium. Fa fede quanto è scritto in pagina al momento dell'operazione.

### D: Se il bundle fallisce mi addebitano commissione e mancia?

**R:** Secondo la pagina, commissione di servizio e mancia viaggiano nella transazione raggruppata: se il bundle non arriva on-chain non vengono addebitate. Solo le transazioni davvero on-chain pagano le proprie commissioni di rete.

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
