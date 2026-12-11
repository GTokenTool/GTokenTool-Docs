---
description: Sposta i token dal portafoglio collegato o dai portafogli importati su un indirizzo di destinazione; circa 0.001 SOL per portafoglio.
---

# Migrare gli asset Solana

Lo strumento **Migrazione asset del portafoglio** di GTokenTool trasferisce i token da un portafoglio di origine a un indirizzo di destinazione. Funziona con **un solo portafoglio** (quello collegato) oppure con **più portafogli** (importati e migrati in blocco). È utile quando cambi portafoglio, quando riunisci i fondi o quando vuoi separare gli asset a rischio.

La piattaforma applica una commissione indicata in pagina: **circa 0.001 SOL per portafoglio** (la guida in pagina parla di 0.001 SOL per ogni conto token migrato, il riepilogo stima 0.001 SOL per portafoglio). Se il destinatario non ha ancora i conti token corrispondenti, il mittente paga anche circa **0.00204 SOL** di rent per ciascun conto. Lo strumento **non chiude** i conti token vuoti e **non restituisce** il rent.

## Preparativi

1. Un portafoglio Solana ([come installare Phantom](https://docs.gtokentool.com/solana/auxiliary-tutorial/phantom-wallet-installation)).
2. SOL sufficienti nel portafoglio di origine: commissione di servizio, commissioni di rete e rent per i nuovi conti token del destinatario.
3. L'indirizzo di destinazione esatto (ricontrollalo più volte: su chain non si torna indietro).
4. Rete **Solana Mainnet**. Negli screenshot il pulsante può apparire come "Connect" senza portafoglio collegato: nell'uso reale collega il portafoglio e scegli la mainnet.

## Procedura

### 1. Apri la pagina di migrazione e collega il portafoglio

Apri: [https://sol.gtokentool.com/zh-CN/walletManagement/migrateAssets](https://sol.gtokentool.com/zh-CN/walletManagement/migrateAssets)

In alto a destra scegli **Solana Mainnet** e clicca "Connect" per collegare il portafoglio.

<figure><img src="../../.gitbook/assets/en-solwal-migrate-source.png" alt="Migrazione con un solo portafoglio"><figcaption><p>Portafoglio di origine: singolo / multiplo</p></figcaption></figure>

### 2. Portafoglio singolo: seleziona gli asset e indica la destinazione

La modalità predefinita "Portafoglio singolo" analizza il portafoglio collegato. Puoi cliccare "Aggiorna elenco", usare "Seleziona tutto" o spuntare le singole voci; se serve attiva "Includi trasferimento SOL".

Nel campo dell'indirizzo di destinazione inserisci quello di arrivo. In fondo trovi il riepilogo con numero di portafogli selezionati, numero di token e costo stimato.

<figure><img src="../../.gitbook/assets/en-solwal-migrate-list.png" alt="Elenco dei token"><figcaption><p>Aggiorna l'elenco, spunta gli asset e attiva "Includi trasferimento SOL"</p></figcaption></figure>

### 3. Più portafogli: importa e poi migra (facoltativo)

Passa a "Portafogli multipli" e clicca "Importa portafoglio". Puoi scegliere:

* **Assistente wallet locale**
* **Importazione manuale del portafoglio**

Con l'importazione manuale incolli le chiavi private una per riga oppure carichi un file; i duplicati vengono eliminati. Puoi anche spuntare "Salva anche nell'assistente wallet locale".

<figure><img src="../../.gitbook/assets/en-solwal-migrate-multi-wallet.png" alt="Modalità con più portafogli"><figcaption><p>Modalità multipla: importa i portafogli e migra in blocco</p></figcaption></figure>

<figure><img src="../../.gitbook/assets/en-solwal-migrate-import-menu.png" alt="Menu di importazione portafoglio"><figcaption><p>Menu: assistente wallet locale / importazione manuale</p></figcaption></figure>

<figure><img src="../../.gitbook/assets/en-solwal-migrate-import-modal.png" alt="Finestra di importazione portafoglio"><figcaption><p>Importazione manuale: una chiave privata per riga, con caricamento file</p></figcaption></figure>

{% hint style="warning" %}
Le chiavi private servono solo in locale per firmare. Dopo un'operazione che le ha coinvolte conviene cambiare portafoglio; non incollare mai chiavi private in ambienti di cui non ti fidi.
{% endhint %}

### 4. Controlla i costi e conferma la migrazione

Verificati indirizzo di destinazione e asset selezionati, clicca il pulsante di migrazione e conferma la firma nel portafoglio. Le commissioni di rete effettive possono variare leggermente: fa fede il risultato on-chain.

<figure><img src="../../.gitbook/assets/en-solwal-migrate-receive.png" alt="Indirizzo di destinazione e costi"><figcaption><p>Destinazione, riepilogo e costi; dopo "Connect" si firma</p></figcaption></figure>

## Risultato e cose da sapere

* Se su [Solscan](https://solscan.io) gli asset risultano arrivati all'indirizzo di destinazione, la migrazione è riuscita.
* I costi sono quelli indicati in fondo alla pagina (circa 0.001 SOL per portafoglio; circa 0.00204 SOL per ogni nuovo ATA del destinatario, a carico del mittente).
* La migrazione sposta solo gli asset: non modifica i permessi del contratto del token e non chiude i conti vuoti né restituisce il rent. Per recuperare il rent usa [Recuperare il rent](rent-withdrawal.md).

## Domande frequenti

### D: La migrazione tocca i permessi del token o i diritti sugli airdrop?

**R:** In genere no. Sposti solo la posizione su un nuovo indirizzo; contratto e permessi restano com'erano. Finché non bruci e non vendi, i diritti legati al possesso seguono l'indirizzo.

### D: Perché il costo stimato non coincide con quello reale?

**R:** Se al destinatario mancano i conti token si paga rent in più, e anche le commissioni di rete oscillano. Fa fede quanto avviene dopo l'esecuzione.

### D: Posso chiudere i conti vuoti e recuperare il rent nella stessa operazione?

**R:** No, questo strumento non chiude i conti vuoti. Vai alla pagina di recupero del rent.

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
