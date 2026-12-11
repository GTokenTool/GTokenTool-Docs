---
description: "Scrive testo o dati esadecimali nel calldata di una transazione: iscrizione da un solo portafoglio o in blocco da più portafogli."
---

# Iscrizioni EVM: scrivere una stringa nei dati della transazione

L'iscrizione non chiama un contratto di mint: mette una stringa UTF-8 o dati esadecimali così come sono nel calldata della transazione, inviata al portafoglio stesso con 0 di moneta nativa allegata. Una transazione riuscita dice solo che i dati sono on-chain; se l'iscrizione è valida lo decide l'indexer del protocollo corrispondente.

## Preparativi

1. Apri lo strumento Iscrizioni: [https://www.gtokentool.com/tool/inscriber?chainId=56](https://www.gtokentool.com/tool/inscriber?chainId=56) e nella barra in alto scegli la rete su cui vuoi scrivere i dati.
2. Prepara il contenuto da scrivere: testo normale, un JSON in stile BSC-20 oppure direttamente il calldata esadecimale. Il limite per singola iscrizione è 64 KB: più lungo è il contenuto, più gas consuma.
3. Per l'iscrizione da un solo portafoglio basta connettere il portafoglio; per il blocco da più portafogli devi prima importare o generare i portafogli nella cassaforte locale. Il costo è solo il gas on-chain, nessuna commissione di servizio.

## Passaggi

### 1. Scegli un modello o scrivi il contenuto

In alto a destra della scheda "Dati dell'iscrizione" passa da `Modalità testo` a `Esadecimale`; nel menu `Modello di iscrizione` puoi scegliere "Testo generico · Raw", "Modello BSC-20 Mint" o "JSON personalizzato", e con `Inserisci il modello` il contenuto viene scritto nel campo, poi lo modifichi se serve. Sotto il campo compare in tempo reale il numero di byte, per esempio `59 byte · limite 64 KB per iscrizione`.

<figure><img src="../../.gitbook/assets/en-tool-ins-data.png" alt=""><figcaption><p>Inserisci un modello o scrivi a mano il contenuto: sotto vedi i byte</p></figcaption></figure>

La pagina codifica in UTF-8 senza modifiche: non riordina il JSON e non aggiunge caratteri. Il contenuto va on-chain esattamente come lo scrivi.

### 2. Controlla l'anteprima della transazione

A destra "Anteprima della transazione" elenca tutto quello che conta prima della firma: portafoglio di invio, indirizzo di destinazione (il portafoglio stesso), importo allegato `0 BNB`, saldo del portafoglio, gas stimato e gas usato, più il calldata finale e l'hash del contenuto.

<figure><img src="../../.gitbook/assets/en-tool-ins-preview.png" alt=""><figcaption><p>Prima della firma controlla calldata finale e gas stimato</p></figcaption></figure>

Con `Copia` in alto a destra del Calldata puoi tenere una copia di archivio; l'hash del contenuto deve coincidere con quello che hai verificato altrove.

### 3. Apri le impostazioni avanzate se serve

In "Impostazioni avanzate" puoi compilare `Gas price (Gwei)` (vuoto = automatico), `Gas limit` (vuoto = stima automatica), `Numero di esecuzioni` (1–50 per portafoglio) e il ritardo minimo / massimo (secondi); in modalità blocco c'è anche `Portafogli in parallelo` (da 1 a 5, con 1 come valore predefinito per l'esecuzione sequenziale).

<figure><img src="../../.gitbook/assets/en-tool-ins-advanced.png" alt=""><figcaption><p>Impostazioni avanzate: gas, numero di esecuzioni, ritardo e concorrenza</p></figcaption></figure>

### 4. Controlla e iscrivi

Clicca `Controlla e iscrivi`: si apre la finestra "Conferma la transazione di iscrizione" con portafoglio, chain, indirizzo di destinazione, importo allegato, dimensione dei dati e tutto il contenuto che verrà scritto. Se è tutto corretto clicca `Firma e invia` e conferma nel portafoglio.

<figure><img src="../../.gitbook/assets/en-tool-ins-confirm.png" alt=""><figcaption><p>La finestra di conferma elenca portafoglio, chain, dimensione dei dati e contenuto completo</p></figcaption></figure>

## Risultati e cose da sapere

* A transazione confermata i dati sono nel calldata: la "Registro delle esecuzioni locali" salva hash e stato, e con `Copia il registro` esporti tutto per il controllo.
* Iscrizione riuscita non significa mint riuscito. Se il ticker appare per la prima volta, l'offerta totale e i saldi degli holder li calcola l'indexer del protocollo: la pagina non finge quello stato.
* Con lo stesso portafoglio la pagina legge prima il nonce pending e poi trasmette in sequenza con nonce + 1, aspettando le ricevute solo alla fine; se un'altra scheda dello stesso browser sta iscrivendo, la pagina blocca la seconda esecuzione.
* Il blocco da più portafogli firma uno alla volta con i portafogli della cassaforte cifrata locale, le chiavi private non vengono caricate; con "Continua con gli altri portafogli dopo un errore" i portafogli falliti vengono saltati e si prosegue.
* Una volta on-chain il contenuto non si cambia: prima di inviare confronta calldata e hash.

## Domande frequenti

### D: Perché l'indirizzo di destinazione è il portafoglio stesso?

**R:** Queste iscrizioni non hanno un contratto di mint: il contenuto è la transazione. Una transazione inviata a se stessi non trasferisce nulla, scrive solo il calldata on-chain.

### D: Serve inserire l'indirizzo del contratto?

**R:** No. Lo strumento costruisce una normale transazione EVM, quindi servono solo contenuto, portafoglio e rete.

### D: Nel blocco da più portafogli devo confermare ognuno nel portafoglio?

**R:** No. In modalità blocco i portafogli della cassaforte firmano in locale e le transazioni partono una per una, in ordine (o con il numero di portafogli in parallelo scelto); le chiavi private restano in locale e non vengono caricate.

### D: Quanto può essere lunga una singola iscrizione?

**R:** Il limite è 64 KB. Più contenuto significa calldata più grande e gas più alto; oltre il limite compare un avviso sotto il campo.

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
