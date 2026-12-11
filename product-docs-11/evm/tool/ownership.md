---
description: Legge la funzione owner() on-chain per trasferire la proprietà del contratto a un nuovo indirizzo o rinunciarvi per sempre.
---

# Proprietà del contratto: trasferire o rinunciare

Lo strumento legge prima `owner()` dal contratto, ti mostra chi è il proprietario attuale e poi decidi se trasferire o rinunciare del tutto. Dopo la rinuncia, impostazioni come commissioni, mint aggiuntivo e blacklist non valgono più per nessuno, te compreso. Entrambe le scritture vengono simulate una volta prima della firma.

## Preparativi

1. Apri lo strumento Proprietà: [https://www.gtokentool.com/tool/ownership?chainId=56](https://www.gtokentool.com/tool/ownership?chainId=56) e nella barra in alto seleziona la rete del token.
2. Prepara **il portafoglio proprietario del contratto**: trasferimento e rinuncia può avviarli solo il proprietario attuale, con un altro portafoglio la pagina non lascia procedere.
3. Prima di trasferire decidi l'indirizzo del nuovo proprietario (deve essere un portafoglio gestibile nel tempo); prima di rinunciare verifica che il portafoglio marketing e i dividendi siano già arrivati regolarmente.

## Passaggi

### 1. Inserisci l'indirizzo del token e leggi il proprietario attuale

Nella scheda "Contratto del token" inserisci l'indirizzo e clicca `Leggi il proprietario`. Sotto il campo compaiono nome, simbolo e decimali dichiarati on-chain, utili per capire che l'indirizzo è giusto; la riga sotto mostra `Proprietario attuale: 0x…`. Se il contratto non ha il metodo `owner()`, la pagina segnala che la lettura è fallita.

<figure><img src="../../.gitbook/assets/en-tool-own-read.png" alt=""><figcaption><p>Legge owner() e mostra sotto il campo i dati del token e il proprietario attuale</p></figcaption></figure>

Se il portafoglio connesso non è il proprietario, sotto la scheda compare "Il portafoglio 0x… non è il proprietario di questo contratto (0x…): passa al portafoglio proprietario per operare" e i due pulsanti restano in grigio.

### 2. Trasferisci la proprietà

Nella scheda "Trasferisci la proprietà" inserisci l'indirizzo del nuovo proprietario, clicca `Trasferisci la proprietà` e conferma nel portafoglio. Lo stato passa da simulazione in corso a in attesa di firma fino a confermato. Nello screenshot di esempio il portafoglio connesso non è il proprietario, quindi il pulsante è grigio: passa al portafoglio proprietario e diventa cliccabile.

<figure><img src="../../.gitbook/assets/en-tool-own-transfer.png" alt=""><figcaption><p>Inserisci il nuovo proprietario e invia il trasferimento</p></figcaption></figure>

### 3. Rinuncia alla proprietà

La scheda "Rinuncia alla proprietà" spiega prima le conseguenze: verifica che portafoglio marketing e dividendi siano già arrivati, che le commissioni si accumulano fino alla "soglia impostata" per essere convertite automaticamente e che con volumi bassi, liquidità ridotta o burn eccessivo la soglia può non essere mai raggiunta, e dopo la rinuncia non potrai più abbassarla. Spunta `Capisco che la rinuncia alla proprietà è irreversibile e non si può annullare` e clicca il pulsante rosso `Rinuncia alla proprietà` (anche questo attivo solo dal portafoglio proprietario).

<figure><img src="../../.gitbook/assets/en-tool-own-renounce.png" alt=""><figcaption><p>Bisogna spuntare la conferma prima di inviare la rinuncia</p></figcaption></figure>

## Risultati e cose da sapere

* Dopo il trasferimento il proprietario diventa il nuovo indirizzo; dopo la rinuncia il proprietario è l'indirizzo zero e cliccando di nuovo `Leggi il proprietario` compare "(proprietà rinunciata)".
* La rinuncia è irreversibile: senza proprietario, i metodi di gestione come commissioni, mint aggiuntivo, limiti e blacklist non valgono più per nessuno.
* Solo il proprietario può inviare queste due transazioni: gli altri portafogli vedono un avviso e pulsanti in grigio, è una protezione della pagina, non un guasto.
* Entrambe le operazioni costano solo il gas on-chain, la pagina non aggiunge commissioni di servizio.
* Prima di scrivere la pagina simula l'esecuzione: se la simulazione fallisce non paghi gas inutilmente.

## Domande frequenti

### D: Si può tornare indietro dopo aver rinunciato alla proprietà?

**R:** No. Senza proprietario nessuno può più chiamare i metodi di gestione, ed è per questo che chi compra spesso la considera un segnale di sicurezza.

### D: Compare "non è il proprietario di questo contratto", cosa faccio?

**R:** Il portafoglio connesso non è l'owner. Passa al portafoglio che ha fatto il deploy o che ha rilevato il contratto, rileggi il proprietario e riprova.

### D: Perché la lettura del proprietario fallisce?

**R:** Il contratto può non avere il metodo `owner()`, oppure usare un altro modello di permessi (multisig, AccessControl, admin di proxy). Con contratti così questo strumento non può trasferire né rinunciare.

### D: Meglio trasferire o rinunciare?

**R:** Se qualcuno deve ancora gestire il contratto, trasferisci; se vuoi che nessuno possa più modificare nulla, rinuncia. Puoi trasferire e rinunciare in un secondo momento, ma non il contrario.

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
