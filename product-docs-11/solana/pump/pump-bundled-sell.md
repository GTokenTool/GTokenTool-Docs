---
description: Vendere posizioni pump.fun da più portafogli in bundle, nello stesso blocco.
---

# Vendere su Pump con un clic

"Vendita in blocco da più portafogli" mette le vendite di un massimo di circa 34 indirizzi in un'unica esecuzione in bundle, così da concentrare l'uscita in un solo blocco. La pagina indica una commissione di servizio di **0.005 SOL per portafoglio** (0.001 SOL per gli abbonati). Su chi paga Jito e la mancia le note dei costi nel modulo e la presentazione in testa alla pagina non dicono esattamente la stessa cosa: fa fede quanto vedi in pagina prima di inviare (vedi i passaggi e le domande frequenti qui sotto).

## Video tutorial

{% embed url="https://youtu.be/-DFzeK39Wek" %}

## Preparativi

1. Un computer o uno smartphone con un portafoglio Solana installato ([come installare Phantom](../auxiliary-tutorial/phantom-wallet-installation.md)).
2. L'indirizzo del contratto del token da vendere e i portafogli che lo possiedono.
3. Ogni portafoglio che partecipa alla vendita deve tenere un po' di SOL per le commissioni di rete; la commissione di servizio, come indicato in pagina, viene addebitata una sola volta sul primo portafoglio.
4. **Costi (fa fede quanto mostra la pagina)**: commissione di servizio **0.005 SOL per portafoglio** (0.001 SOL per gli abbonati); fasce di mancia **0.0001** standard / **0.0003** veloce / **0.0008** SOL ultra, oppure un valore personalizzato. La guida indica un massimo di **34** indirizzi per operazione.

## Procedura

### 1. Apri la pagina di vendita in blocco

Apri: [https://sol.gtokentool.com/zh-CN/pump/pumpSell](https://sol.gtokentool.com/zh-CN/pump/pumpSell)

Il titolo della pagina è "Vendita in blocco da più portafogli". Clicca **Connect** per collegare il portafoglio e verifica **Solana Mainnet**. In questa pagina non c'è il menu DEX / tipo di pool; le voci PUMP / SEL nella barra in alto sono etichette statiche.

<figure><img src="../../.gitbook/assets/en-solpump-pump-sell-01-full.png" alt="Pagina Vendita in blocco da più portafogli non connessa, vista intera"><figcaption><p>Pagina non connessa: indirizzo del token, elenco portafogli e mancia di accelerazione; il pulsante è Connect</p></figcaption></figure>

### 2. Inserisci l'indirizzo del token

In "01 Indirizzo del token", seguendo il segnaposto "Scegli o inserisci l'indirizzo del token", indica il token da vendere.

<figure><img src="../../.gitbook/assets/en-solpump-pump-sell-02-token-empty.png" alt="Campo indirizzo del token vuoto"><figcaption><p>Scegli o inserisci l'indirizzo del token da vendere</p></figcaption></figure>

### 3. Importa i portafogli che vendono

In "02 Elenco portafogli" clicca "Importa portafoglio". Sono disponibili anche "Aggiorna portafogli", "Elimina tutto", "Trasferisci" e "Raccogli". Se l'elenco è vuoto, la pagina avvisa che non ci sono portafogli importati e invita a cliccare "Importa portafoglio". Le colonne della tabella sono: #, indirizzo, saldo SOL, azioni.

{% hint style="warning" %}
Importa le chiavi private solo dal modulo ufficiale della pagina e non inviarle a nessuno né incollarle in chat. Dopo l'importazione conviene cliccare "Aggiorna portafogli", controllare i saldi e poi proseguire.
{% endhint %}

<figure><img src="../../.gitbook/assets/en-solpump-pump-sell-03-wallets-empty.png" alt="Elenco portafogli vuoto"><figcaption><p>Con l'elenco vuoto clicca "Importa portafoglio"; sono disponibili aggiorna, elimina tutto, trasferisci e raccogli</p></figcaption></figure>

### 4. Controlla i costi e imposta la mancia

Le note sui costi nell'elenco portafogli dicono:

* Commissione di servizio: 0.005 SOL per portafoglio (0.001 SOL per gli abbonati), addebitata in un'unica soluzione sul **primo portafoglio**.
* Mancia: si paga una volta per invio, indipendentemente dal numero di portafogli; la nota indica che viene addebitata anch'essa sul **primo portafoglio**.
* Commissioni di rete: vengono addebitate su ogni transazione, a chi la invia.

In "03 Mancia di accelerazione" scegli **standard 0.0001** / **veloce 0.0003** / **ultra 0.0008**, oppure inserisci un valore personalizzato. Finché non sei connesso il pulsante in fondo è **Connect**; dopo la connessione, seleziona i portafogli, esegui la vendita con il pulsante della pagina e conferma nel portafoglio (in questa guida non ci sono screenshot di risultati riusciti).

La presentazione in testa alla pagina e la riga "Chi paga i costi" della guida aggiungono che il primo indirizzo paga la commissione di servizio e **l'ultimo indirizzo paga la mancia Jito**. Non coincide con la nota del modulo, secondo cui la mancia viene addebitata anch'essa sul primo portafoglio. Leggi entrambe le indicazioni e regolati sul testo effettivamente mostrato in pagina prima di inviare.

<figure><img src="../../.gitbook/assets/en-solpump-pump-sell-04-tip-fees.png" alt="Note sui costi e mancia di accelerazione"><figcaption><p>Controlla le note su commissione, mancia e rete e scegli la fascia di mancia</p></figcaption></figure>

## Risultato e cose da sapere

* La vendita in bundle serve a far condividere alle varie vendite lo stesso prezzo di partenza; restano transazioni reali on-chain, quindi fai prima una prova con un importo piccolo.
* Assicurati che il primo portafoglio abbia SOL sufficienti per la commissione di servizio (e per la mancia indicata nel modulo, se l'addebito funziona come descritto lì).
* Ogni portafoglio deve comunque tenere i SOL per le proprie commissioni di rete.
* In questa pagina non c'è il menu DEX: se il token ha già lasciato la curva di pump.fun, verifica prima che lo strumento sia ancora adatto.

## Domande frequenti

### D: Perché vendere in bundle invece di vendere uno per uno?

**R:** Sulla curva ogni vendita spinge il prezzo verso il basso, quindi vendere in sequenza peggiora il risultato a ogni passaggio; la vendita in bundle punta a concentrare le varie vendite nello stesso momento.

### D: Chi paga commissione di servizio e mancia?

**R:** Il riquadro dei costi nel modulo indica che commissione di servizio e mancia vengono addebitate sul primo portafoglio, mentre le commissioni di rete le paga il portafoglio che invia la transazione. La presentazione in testa e la guida aggiungono che **l'ultimo indirizzo paga la mancia Jito**. Quando le due indicazioni non coincidono, vale quanto mostrato in pagina prima dell'invio: tieni comunque SOL sufficienti su tutti i portafogli coinvolti.

### D: Quanti indirizzi sono supportati al massimo?

**R:** La guida in pagina indica un massimo di 34 indirizzi per esecuzione in bundle.

### D: Ogni portafoglio deve avere SOL?

**R:** Sì. Ogni indirizzo paga le commissioni di rete con il proprio saldo, anche quando la commissione di servizio è a carico del primo indirizzo.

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
