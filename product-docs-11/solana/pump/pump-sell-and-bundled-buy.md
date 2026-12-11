---
description: Vendere con un portafoglio e ricomprare con più portafogli nello stesso Jito Bundle.
---

# Vendere e ricomprare in bundle su Pump

"Vendi e ricompra" vende i token con un portafoglio e ricompra con più portafogli diversi nello stesso Jito Bundle: vendita e acquisti avvengono nello stesso blocco. Ogni portafoglio che compra usa fondi e quantità propri. La pagina mostra una commissione di **0.005 SOL**; la nota dei costi nel modulo dice: commissione di servizio **0.005 SOL per portafoglio che compra selezionato** (0.001 SOL per gli abbonati), pagata in un'unica soluzione dal **portafoglio che vende**; la mancia viene addebitata una sola volta per ciclo ed è anch'essa a carico del portafoglio che vende. Il modulo vuoto non ha il menu DEX.

## Preparativi

1. Un computer o uno smartphone con un portafoglio Solana installato ([come installare Phantom](../auxiliary-tutorial/phantom-wallet-installation "relative-link")).
2. L'indirizzo del contratto del token; un portafoglio che vende, con il token; uno o più portafogli che comprano, con SOL.
3. Il portafoglio che vende deve avere abbastanza SOL per il totale delle commissioni di servizio, la mancia del ciclo e le commissioni di rete.
4. **Costi**: in fondo "Commissione 0.005 SOL". Testo del modulo: la commissione di servizio è per portafoglio che compra selezionato, 0.005 SOL ciascuno (0.001 SOL per gli abbonati), e il totale viene pagato in un'unica soluzione dal portafoglio che vende; la mancia si paga una volta per ciclo, a carico del portafoglio che vende e indipendentemente da quanti portafogli che comprano hai selezionato; le commissioni di rete si addebitano su ogni transazione. La guida aggiunge: commissione di servizio 0.005 SOL × numero di indirizzi che comprano (VIP 0.001), pagata in un'unica soluzione dal portafoglio che vende. Fasce di mancia **0.0001 / 0.0003 / 0.0008** SOL.

## Procedura

### 1. Apri la pagina "Vendi e ricompra"

Apri: [https://sol.gtokentool.com/zh-CN/pump/pumpSellAndBuy](https://sol.gtokentool.com/zh-CN/pump/pumpSellAndBuy)

Il titolo della pagina è "Vendi e ricompra". Finché non sei connesso l'azione principale è **Connect**. Il modulo vuoto non ha il selettore DEX.

<figure><img src="https://content.gitbook.com/content/aUD1j15UCzdjC6ftyzSr/blobs/KQQZRWeUWTVAEiPiqi10/pump-sellbuy-01-full.png" alt="Pagina Vendi e ricompra non connessa, vista intera"><figcaption><p>Pagina non connessa: indirizzo del token, portafoglio che vende, portafogli che comprano e mancia di accelerazione; l'azione principale è Connect</p></figcaption></figure>

### 2. Inserisci l'indirizzo del token

In "01 Indirizzo del token" compila il campo seguendo il segnaposto "Scegli o inserisci l'indirizzo del token".

<figure><img src="https://content.gitbook.com/content/aUD1j15UCzdjC6ftyzSr/blobs/SJGMG3AHJVlJa5PQI5ey/pump-sellbuy-02-token.png" alt="Campo indirizzo del token vuoto"><figcaption><p>Inserisci l'indirizzo del token da vendere e ricomprare</p></figcaption></figure>

### 3. Facoltativo: comprare su un indirizzo specifico

Se ti serve, apri o compila "Compra il token su un indirizzo specifico (facoltativo)". Se lo lasci vuoto, gli acquisti vanno ai rispettivi portafogli che comprano secondo la logica predefinita della pagina.

<figure><img src="https://content.gitbook.com/content/aUD1j15UCzdjC6ftyzSr/blobs/mzGYbIeOUukin014wlXk/pump-sellbuy-03-recv.png" alt="Campo facoltativo dell'indirizzo di ricezione"><figcaption><p>Il campo facoltativo "Compra il token su un indirizzo specifico"</p></figcaption></figure>

### 4. Configura il portafoglio che vende

In "Impostazioni del portafoglio che vende" inserisci la "Chiave privata" del portafoglio che vende e la "Quantità da vendere / TOKEN" (puoi usare MAX). Con i campi vuoti indirizzo e saldo restano vuoti.

{% hint style="warning" %}
Inserisci la chiave privata solo nella pagina ufficiale. Il portafoglio che vende paga anche la commissione di servizio e la mancia di questo ciclo: lascia SOL sufficienti.
{% endhint %}

<figure><img src="https://content.gitbook.com/content/aUD1j15UCzdjC6ftyzSr/blobs/aruElbJKthW7q9DsqqQe/pump-sellbuy-04-sell-wallet-empty.png" alt="Modulo del portafoglio che vende vuoto"><figcaption><p>Chiave privata e quantità da vendere del portafoglio che vende; finché sono vuote il saldo resta vuoto</p></figcaption></figure>

### 5. Importa i portafogli che comprano

In "02 Impostazioni dei portafogli che comprano" clicca "Importa portafoglio". Sono disponibili anche "Aggiorna portafogli", "Elimina tutto", "Trasferisci" e "Raccogli". Se l'elenco è vuoto la pagina avvisa che non ci sono portafogli importati e invita a cliccare "Importa portafoglio". La tabella ha colonne per la selezione, l'indirizzo, il saldo SOL, la quantità d'acquisto e altro.

<figure><img src="https://content.gitbook.com/content/aUD1j15UCzdjC6ftyzSr/blobs/xrJTcqPam4YaE6p0RnfR/pump-sellbuy-05-buy-wallets-empty.png" alt="Elenco dei portafogli che comprano vuoto"><figcaption><p>Con l'elenco vuoto clicca "Importa portafoglio" e compila le quantità d'acquisto</p></figcaption></figure>

### 6. Controlla costi e mancia

Testo delle note sui costi nel modulo:

* Commissione di servizio: per ogni portafoglio che compra selezionato, 0.005 SOL (0.001 SOL per gli abbonati); il totale è pagato in un'unica soluzione dal portafoglio che vende.
* Mancia: una sola volta per ciclo, a carico del portafoglio che vende e indipendente dal numero di portafogli che comprano selezionati.
* Commissioni di rete: addebitate su ogni transazione, a chi la invia.

In "03 Mancia di accelerazione" scegli una fascia o un valore personalizzato. Finché non sei connesso l'azione principale è **Connect**; in fondo la commissione è **0.005 SOL**.

<figure><img src="https://content.gitbook.com/content/aUD1j15UCzdjC6ftyzSr/blobs/tBU9A72QOpY4xXF6J7W3/pump-sellbuy-06-tip-fee.png" alt="Note sui costi e mancia di accelerazione"><figcaption><p>Controlla le note su commissione e mancia e scegli la fascia di mancia; non connesso il pulsante è Connect, commissione 0.005 SOL</p></figcaption></figure>

## Risultato e cose da sapere

* Vendita e acquisti vengono inviati nello stesso Jito Bundle: passano tutti o nessuno.
* La commissione di servizio si calcola sui **portafogli che comprano selezionati** ed è pagata dal portafoglio che vende: assicurati che abbia SOL a sufficienza.
* Il modulo vuoto non ha il menu DEX.
* In questa guida non pubblichiamo risultati firmati o inviati.

## Domande frequenti

### D: Su cosa si calcola la commissione e chi la paga?

**R:** Su ogni portafoglio che compra selezionato, 0.005 SOL (0.001 per gli abbonati), pagati in un'unica soluzione dal portafoglio che vende; anche la mancia, una per ciclo, è a carico del portafoglio che vende. La guida dice "0.005 SOL × numero di indirizzi che comprano (VIP 0.001), pagati in un'unica soluzione dal portafoglio che vende".

### D: Il modulo vuoto ha il menu DEX?

**R:** No.

### D: "Compra il token su un indirizzo specifico" è obbligatorio?

**R:** No, è indicato come facoltativo.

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
