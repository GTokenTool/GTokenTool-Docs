---
description: "Invio in blocco TON: tutti i passaggi."
---

# Invio in blocco TON

Con lo strumento di invio in blocco mandi TON nativo o Jetton a più indirizzi in una volta: inserisci l'indirizzo del token, incolli o carichi la lista dei destinatari, controlli l'anteprima e firmi lotto per lotto nel portafoglio. Ogni lotto arriva a 100 indirizzi, la commissione di servizio è di 0,02 TON per indirizzo e il gas on-chain è a parte.

## Video tutorial

{% embed url="https://youtu.be/4CttLC6Gg10" %}

## Preparativi

1. Un portafoglio Tonkeeper ([Installare il portafoglio Tonkeeper](https://docs.gtokentool.com/ton-jiao-cheng/tonkeeper-qian-bao-an-zhuang-jiao-cheng)).
2. Se invii TON tieni pronti importo e gas; se invii Jetton lascia il gas indicato in pagina, la parte non usata viene restituita automaticamente.
3. La lista dei destinatari: due colonne, indirizzo e importo, da incollare oppure da caricare in CSV, TXT o XLSX; in pagina c'è anche "Scarica modello".
4. Massimo 100 indirizzi per lotto, 0,02 TON per indirizzo di commissione.
5. Di default si usa la mainnet di TON; per la testnet aggiungi `?testnet` in fondo all'URL.

## Procedura

### 1. Collega il portafoglio

Apri la pagina di invio in blocco [https://ton.gtokentool.com/send](https://ton.gtokentool.com/send), clicca "Collega portafoglio" in alto a destra, scegli Tonkeeper e conferma.

<figure><img src="../.gitbook/assets/ton-connect-wallet-2026-12.png" alt=""><figcaption><p>Clicca "Collega portafoglio" in alto a destra</p></figcaption></figure>

### 2. Scegli cosa inviare

* Per inviare **TON nativo** lascia vuoto l'indirizzo del token.
* Per inviare **altri token (Jetton)** inserisci l'indirizzo del contratto principale: la pagina legge da sola nome, simbolo e decimali.

<figure><img src="../.gitbook/assets/ton-send-object-2026-12.png" alt=""><figcaption><p>Con l'indirizzo del token vuoto si invia TON nativo</p></figcaption></figure>

### 3. Inserisci gli indirizzi di destinazione

Tre modi, ne basta uno:

* **Incolla diretto:** un indirizzo per riga, anche separati da virgola o spazio.
* **Carica lista:** CSV / TXT / XLSX con due colonne "indirizzo, importo"; in pagina c'è "Scarica modello".
* **Prima gli indirizzi, poi gli importi:** con molti indirizzi compila solo gli indirizzi e completa con "Importo uniforme" a destra.

Massimo 100 indirizzi per lotto: oltre, la lista viene divisa automaticamente.

### 4. Compila gli importi

Indirizzi e importi devono corrispondere riga per riga, con lo stesso numero di elementi:

* **Importo uniforme:** la stessa cifra per tutto il lotto; la inserisci e clicchi "Applica a tutti".
* **Casuale nell'intervallo:** inserisci minimo e massimo e ogni indirizzo riceve un importo casuale.

In cima alle due colonne vedi quante righe sono valide; gli indirizzi con formato errato e le righe senza importo diventano rossi e vanno sistemati prima di proseguire.

<figure><img src="../.gitbook/assets/ton-send-list-2026-12.png" alt=""><figcaption><p>Indirizzi e importi riga per riga; sotto c'è l'anteprima degli abbinamenti</p></figcaption></figure>

### 5. Controlla l'anteprima e invia

L'"Anteprima abbinamenti" elenca riga per riga indirizzo, importo e stato. Prima di firmare verifica:

* che numero di indirizzi validi e importo totale siano corretti;
* che la commissione corrisponda al numero di indirizzi (0,02 TON per indirizzo).

Se tutto torna clicca "Invia" e conferma nel portafoglio lotto per lotto:

* invio di TON: una conferma per lotto, poi parte subito;
* invio di Jetton: due conferme per lotto, prima l'autorizzazione al contratto del batch per il totale del lotto, poi la distribuzione.

Il contratto del batch trattiene una riserva per il gas e restituisce la parte non usata.

### 6. Costi

* **Commissione di servizio:** 0,02 TON per indirizzo.
* **Gas on-chain:** fa fede l'importo nella schermata di conferma del portafoglio.
* **Esempio:** 100 indirizzi = 2 TON di commissione (gas escluso), inviati automaticamente in un unico lotto.

## Risultato e cose da sapere

* Dopo la conferma nel portafoglio la pagina mostra i risultati per lotto; puoi verificare su un explorer TON con l'hash della transazione o con l'indirizzo di destinazione.
* Oltre 100 indirizzi la lista viene divisa in lotti, ognuno con una conferma; inviando Jetton ogni lotto richiede due conferme, autorizzazione e invio.
* La commissione si calcola sugli indirizzi effettivi, 0,02 TON ciascuno; il gas trattenuto dal contratto del batch e non usato viene restituito.
* Indirizzi e importi devono corrispondere riga per riga: le righe con numero diverso o formato errato diventano rosse, non ignorarle e inviare comunque.

## Domande frequenti

### D: L'invio di TON e di Jetton segue lo stesso flusso?

**R:** Lista e anteprima sono identiche, ma con i Jetton bisogna prima autorizzare il contratto del batch per il totale del lotto e poi distribuire: due conferme per lotto. Con TON si invia direttamente, con una sola conferma.

### D: Cosa succede se la lista supera 100 indirizzi?

**R:** Lo strumento la divide in lotti da 100 indirizzi e chiede la firma lotto per lotto. La commissione si calcola sugli indirizzi effettivi, 0,02 TON ciascuno.

### D: Perché nel portafoglio vedo un importo più alto della commissione?

**R:** L'importo da confermare comprende anche gas on-chain e riserva richiesta dal contratto del batch: la commissione di servizio è solo una parte, e il gas non usato di solito torna indietro.

### D: Perché inviando Jetton servono due conferme?

**R:** La prima autorizza il contratto del batch a usare il totale del lotto, la seconda distribuisce i token secondo la lista. L'invio si completa solo con entrambe.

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
