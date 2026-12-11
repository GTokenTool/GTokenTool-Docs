---
description: "Trasferimento molti-a-molti su Solana: ogni portafoglio mittente invia al destinatario scritto sulla stessa riga."
---

# Trasferimento molti-a-molti su Solana

Il trasferimento molti-a-molti di GTokenTool serve a spostare fondi da **più portafogli mittenti a più indirizzi di destinazione**: la riga N della chiave privata corrisponde alla riga N dell'indirizzo che riceve. Ogni coppia firma con il proprio portafoglio e paga le proprie commissioni, quindi è comodo per riequilibrare fondi tra più account. Si combina bene con l'[invio in blocco](transfer-token.md) (uno verso molti) e con la [raccolta in blocco](batch-collection.md) quando serve fare il percorso inverso.

La commissione di servizio è di **0.001 SOL per coppia** e la paga **il portafoglio mittente di quella coppia**, a cui si aggiungono le commissioni di rete.

## Video tutorial

{% embed url="https://youtu.be/vBxTNOHb1wE" %}

## Preparativi

1. Un portafoglio Solana ([come installare Phantom](https://docs.gtokentool.com/solana/auxiliary-tutorial/phantom-wallet-installation)) da collegare alla pagina, se richiesto.
2. La **chiave privata di ogni indirizzo mittente** e l'**indirizzo di destinazione corrispondente**: l'ordine delle righe deve coincidere (chiave N → destinatario N).
3. In ogni portafoglio mittente abbastanza SOL per **0.001 SOL** di commissione di servizio, per le commissioni di rete e per coprire l'asset da inviare.
4. Rete **Mainnet (Main)**. Negli screenshot il pulsante può apparire come "Connect" senza portafoglio collegato: nell'uso reale scegli la mainnet.
5. Le chiavi private vengono usate solo nel browser per firmare e non vengono caricate da nessuna parte. Resta comunque consigliato un portafoglio dedicato con pochi fondi, e verifica sempre il dominio ufficiale.

## Procedura

La pagina si divide in tre passaggi: **Prepara → Conferma → Invia**. Solo il passaggio 1 è illustrato con lo screenshot della piattaforma attuale; per i passaggi 2 e 3 la descrizione segue i testi presenti in pagina, quindi fai riferimento al modulo online mentre operi.

### 1. Apri la pagina e completa i preparativi

Apri: [https://sol.gtokentool.com/zh-CN/batchTool/batchTransfer/ManyToManyTransfer](https://sol.gtokentool.com/zh-CN/batchTool/batchTransfer/ManyToManyTransfer)

In alto a destra scegli **Solana Mainnet**. Nella sezione dei preparativi compila:

* **Indirizzo del token**: il mint del token da inviare; **se lo lasci vuoto invii SOL**
* **Indirizzi mittenti (chiavi private)**: una chiave privata per riga; puoi caricare un file o svuotare e riscrivere
* **Indirizzi di destinazione**: un indirizzo per riga, in corrispondenza delle chiavi a sinistra

Controlla che il numero di righe coincida e che gli indirizzi siano corretti, poi clicca "Avanti". In fondo alla pagina la commissione indicata è di circa **0.001 SOL** per coppia.

<figure><img src="../../.gitbook/assets/en-solliq-m2m-prepare.png" alt="Passaggio 1 del trasferimento molti-a-molti"><figcaption><p>Trasferimento molti-a-molti · passaggio 1: preparativi</p></figcaption></figure>

### 2. Conferma: quantità e intervalli

Nel passaggio di conferma la pagina riepiloga token, numero di coppie e costo stimato. Qui imposti:

**Quantità da inviare (scegline una):**

* **Importo fisso**: la stessa quantità per ogni coppia
* **Saldo intero**: invia tutto il saldo disponibile di quel token (o di SOL)
* **Mantieni un importo fisso**: lascia una quantità sul portafoglio e invia il resto
* **Intervallo casuale**: un valore casuale tra minimo e massimo
* **Importo personalizzato**: una quantità specifica per ogni coppia

**Intervallo di tempo (facoltativo):**

* **Nessun intervallo**: invia il più possibile in parallelo
* **Intervallo fisso / casuale**: invia **in sequenza**, così non concentri troppe richieste nello stesso momento

Aggiorna i saldi, verifica che ogni mittente abbia fondi sufficienti e poi passa al passaggio successivo.

{% hint style="warning" %}
Una transazione on-chain non si annulla. Un indirizzo sbagliato significa fondi persi: prima di inviare controlla riga per riga.
{% endhint %}

### 3. Invia e controlla l'esito

Nell'ultimo passaggio parte l'esecuzione. Più coppie ci sono, più tempo serve: non aggiornare la pagina mentre è in corso. Alla fine vedi lo stato e l'hash di ogni transazione, che puoi incollare su [Solscan](https://solscan.io) per verificare.

{% hint style="info" %}
Le chiavi private servono solo in locale per la firma: la piattaforma non le raccoglie né le carica. Nessuno del team ufficiale ti chiederà mai la chiave privata. Meglio usare portafogli dedicati con pochi fondi e prestare attenzione all'ambiente quando copi le chiavi.
{% endhint %}

## Risultato e cose da sapere

* Se lo stato è positivo e l'hash compare sul block explorer, quella coppia è andata on-chain.
* Il costo è di **0.001 SOL per coppia**, a carico del mittente corrispondente: basta un portafoglio senza SOL per far fallire la sua coppia.
* Senza intervallo gli invii partono in parallelo; con l'intervallo partono in sequenza. I nomi esatti dei controlli sono quelli mostrati in pagina (i passaggi 2 e 3 non hanno screenshot nuovi).

## Domande frequenti

### D: Come si abbinano chiavi private e destinatari?

**R:** Per riga: la chiave N manda al destinatario N. Il numero di righe dai due lati deve essere identico.

### D: Ogni coppia può avere un importo diverso?

**R:** Sì. Scegli "Importo personalizzato" oppure usa "Intervallo casuale" per generare quantità diverse.

### D: Le chiavi private sono al sicuro?

**R:** Vengono usate solo nel browser per firmare e non vengono salvate sui server. Resta consigliato un portafoglio dedicato con pochi fondi e la verifica di essere sul sito ufficiale.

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
