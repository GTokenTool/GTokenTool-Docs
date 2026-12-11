---
description: Nella modalità "Importa portafogli in blocco" della pagina di recupero rent chiudi più conti e riprendi il rent; commissione 5%.
---

# Recuperare il rent in blocco su Solana

Il recupero del rent in blocco e quello sul "Portafoglio attuale" sono **due schede dello stesso strumento**. L'ingresso in blocco porta a:

[https://sol.gtokentool.com/zh-CN/walletManagement/rentRecovery?mode=batch](https://sol.gtokentool.com/zh-CN/walletManagement/rentRecovery?mode=batch)

(anche `/walletManagement/batchRentRecovery` reindirizza a questo indirizzo).

In questa modalità importi le chiavi private di più portafogli e chiudi in un colpo solo i conti inutilizzati. La commissione resta il **5%** dell'importo recuperato. La pagina avvisa che ogni indirizzo richiede circa **0.00001 GAS** e un saldo superiore a **0.001 SOL**; **conviene usare un portafoglio che paga il GAS** al posto degli altri. **USDC non viene recuperato.**

## Video tutorial

{% embed url="https://youtu.be/gRyFP1W362k" %}

## Preparativi

1. Un portafoglio Solana ([come installare Phantom](https://docs.gtokentool.com/solana/auxiliary-tutorial/phantom-wallet-installation)) per collegarti e, se vuoi, pagare il GAS.
2. L'elenco delle chiavi private dei portafogli da ripulire (una per riga) oppure un file da caricare.
3. SOL sufficienti sul portafoglio che paga il GAS o sui singoli portafogli (meglio la formula con pagamento accentrato).
4. Rete **Solana Mainnet**. Negli screenshot può non esserci una connessione reale: nell'uso vero scegli la mainnet.

## Procedura

### 1. Apri la modalità in blocco

Apri: [https://sol.gtokentool.com/zh-CN/walletManagement/batchRentRecovery](https://sol.gtokentool.com/zh-CN/walletManagement/batchRentRecovery)

Verifica di essere sulla scheda "Importa portafogli in blocco": il titolo resta "Chiudi conti e recupera SOL" e il sottotitolo parla di chiudere i conti inutilizzati in blocco e riprendere il rent.

<figure><img src="../../.gitbook/assets/en-solwal-bulk-top.png" alt="Modulo di recupero rent in blocco"><figcaption><p>Importa portafogli in blocco: commissione, importazione e chiusura di tutti i conti</p></figcaption></figure>

Puoi arrivare qui anche cambiando scheda dalla pagina [Recuperare il rent](rent-withdrawal.md).

### 2. Importa i portafogli

Clicca "Importa portafoglio" e scegli "Assistente wallet locale" o "Importazione manuale". Con l'importazione manuale incolli le chiavi private una per riga o carichi un file; i duplicati vengono eliminati. Puoi spuntare "Salva anche nell'assistente wallet locale".

<figure><img src="../../.gitbook/assets/en-solwal-bulk-import-modal.png" alt="Finestra di importazione in blocco"><figcaption><p>Finestra di importazione (una chiave privata per riga)</p></figcaption></figure>

{% hint style="warning" %}
Le chiavi private servono solo per firmare in locale. Dopo aver usato funzioni che le coinvolgono è meglio cambiare portafoglio; non trascurare la sicurezza per comodità.
{% endhint %}

Dopo l'importazione vedi: indirizzo del portafoglio, conti totali, conti vuoti, SOL ritirabili, stato e saldo. Con "Aggiorna portafogli" ripeti la scansione.

### 3. Scegli cosa chiudere

Per impostazione predefinita vengono trattati i conti vuoti. Attivando "Chiudi tutti i conti" vengono chiusi tutti i conti trovati: **sui conti non vuoti i token vengono prima bruciati**, quindi non si tratta più solo di conti vuoti. Attivalo solo dopo aver verificato che non ci sia nulla di valore.

### 4. GAS pagato da un altro portafoglio e indirizzo di incasso (consigliato)

Attiva "Paga il GAS per me (consigliato)" e usa un portafoglio con saldo sufficiente per coprire il GAS di tutti gli indirizzi.

Con "Indirizzo di ricezione" puoi far arrivare i SOL recuperati su un indirizzo specifico; se lo lasci vuoto tornano sul conto corrispondente. Puoi anche scegliere "Portafoglio attuale".

### 5. Conferma il recupero

Controllati il riepilogo (numero totale di conti, SOL ritirabili, quantità selezionata e così via), clicca "Recupera" e firma. Alla fine clicca "Aggiorna portafogli" per verificare lo stato.

<figure><img src="../../.gitbook/assets/en-solwal-bulk-list.png" alt="Elenco portafogli in blocco"><figcaption><p>Elenco portafogli: indirizzo, numero di conti, SOL ritirabili e stato</p></figcaption></figure>

{% hint style="danger" %}
1. Chiudere un conto non vuoto brucia token/NFT, senza possibilità di annullare.
2. L'importo recuperato non dipende da quanti token ci sono nel conto, ma solo dal rent del conto chiuso.
3. La stima può discostarsi leggermente dal valore reale.
4. Ogni indirizzo richiede circa 0.00001 GAS e un saldo superiore a 0.001 SOL; meglio far pagare un portafoglio dedicato.
5. USDC non viene recuperato.
{% endhint %}

## Risultato e cose da sapere

* Lo stato si aggiorna e i SOL arrivano (sull'indirizzo di origine o su quello indicato); puoi verificare su [Solscan](https://solscan.io).
* Commissione 5%; fa fede la riga "Commissione" in pagina.
* La logica di chiusura dei conti è la stessa della modalità "Portafoglio attuale", con in più il supporto a più chiavi private in blocco.

## Domande frequenti

### D: Posso incassare tutto il rent su un solo indirizzo?

**R:** Sì. Compila "Indirizzo di ricezione"; se lo lasci vuoto i SOL tornano sui rispettivi conti.

### D: Se i portafogli importati non hanno SOL, il recupero funziona lo stesso?

**R:** Sì, se attivi il pagamento del GAS da parte di un altro portafoglio: sarà quello a coprire le commissioni di rete. Assicurati che abbia saldo sufficiente.

### D: Che differenza c'è con il recupero sul "Portafoglio attuale"?

**R:** Sono due schede della stessa pagina. Quella attuale lavora sul portafoglio collegato; quella in blocco importa più chiavi private e le gestisce insieme.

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
