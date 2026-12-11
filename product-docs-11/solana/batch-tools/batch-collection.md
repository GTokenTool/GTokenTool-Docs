---
description: "Raccolta in blocco su Solana: riunire in un solo indirizzo i SOL o i token sparsi su più portafogli."
---

# Raccogliere i fondi in blocco su Solana

Lo strumento di raccolta in blocco di GTokenTool porta i SOL o i token SPL di **più portafogli** su **un unico indirizzo di destinazione**. Importi i portafogli da svuotare, scegli la modalità ("invia tutto", "quantità da raccogliere", "mantieni un saldo") e lanci l'esecuzione in blocco: niente più trasferimenti uno per uno.

La commissione di servizio è di **0.0005 SOL per indirizzo**, calcolata sugli indirizzi effettivamente raccolti. Secondo la pagina, ogni transazione raggruppa circa **8** portafogli con SOL oppure circa **5** portafogli con token; fa fede comunque quanto mostrato prima dell'invio.

## Video tutorial

{% embed url="https://youtu.be/i-dLoyQJiQg" %}

## Preparativi

1. Un portafoglio Solana ([come installare Phantom](https://docs.gtokentool.com/solana/auxiliary-tutorial/phantom-wallet-installation)) per collegarti alla pagina e controllare l'esito.
2. La chiave privata dei portafogli da raccogliere (oppure i portafogli già salvati nell'assistente wallet locale) e l'indirizzo che riceverà tutto.
3. Un po' di SOL su ogni portafoglio mittente per le commissioni di rete; la commissione di servizio si paga sui portafogli raccolti.
4. Rete **Mainnet (Main)**. Negli screenshot il pulsante può apparire come "Connect": nell'uso reale collega il portafoglio e scegli la mainnet.
5. Prima di importare chiavi private conviene usare portafogli dedicati con pochi fondi. Le chiavi servono solo nel browser per firmare e non vengono caricate sui server, ma la sicurezza del dispositivo e dell'ambiente resta a carico tuo.

## Procedura

### 1. Apri la pagina di raccolta in blocco

Apri: [https://sol.gtokentool.com/zh-CN/batchTool/gather](https://sol.gtokentool.com/zh-CN/batchTool/gather)

In alto a destra scegli **Solana Mainnet** e, se serve, clicca "Connect" per collegare il portafoglio.

<figure><img src="../../.gitbook/assets/02-batch-gather-form-top.png" alt="Parte superiore della pagina di raccolta in blocco"><figcaption><p>Raccolta in blocco: destinazione ed elenco portafogli</p></figcaption></figure>

### 2. Indica destinazione e token da raccogliere

* **Indirizzo di destinazione**: dove arrivano i fondi raccolti; controllalo con attenzione.
* **Mint del token**: l'indirizzo del token da raccogliere; **se lo lasci vuoto raccogli SOL**. Sono supportati anche i token Token-2022 (compresi quelli con commissione); fa fede l'avviso in pagina.

### 3. Importa i portafogli da raccogliere

Nell'elenco portafogli clicca "Importa portafoglio". Puoi scegliere:

* **Assistente wallet locale**: usa i portafogli già salvati su questo dispositivo
* **Importazione manuale**: incolla o carica le chiavi private, una per riga

<figure><img src="../../.gitbook/assets/02-batch-gather-import-menu.png" alt="Menu di importazione portafoglio"><figcaption><p>Voce per importare i portafogli</p></figcaption></figure>

Al primo utilizzo dell'importazione manuale compare un avviso di sicurezza: le chiavi private servono solo in locale per firmare e la piattaforma non le memorizza; l'ambiente Web3 resta rischioso, meglio usare portafogli dedicati con pochi fondi e verificare di essere sul sito ufficiale.

<figure><img src="../../.gitbook/assets/02-batch-gather-import-security-warning.png" alt="Avviso di sicurezza prima dell'importazione"><figcaption><p>Avviso di sicurezza prima dell'importazione</p></figcaption></figure>

Nella finestra di importazione incolla le chiavi o carica il file, scegli se salvarle anche nell'assistente wallet locale e conferma.

<figure><img src="../../.gitbook/assets/02-batch-gather-import-modal.png" alt="Finestra di importazione manuale dei portafogli"><figcaption><p>Importazione manuale dei portafogli</p></figcaption></figure>

Dopo l'importazione l'elenco mostra indirizzo e saldo SOL. Con "Aggiorna" aggiorni i saldi, con il cestino togli i portafogli che non servono.

### 4. Scegli la modalità di raccolta

In "Scegli la modalità di raccolta" seleziona una sola opzione (non combinare impostazioni in conflitto):

* **Invia tutto / raccogli tutto**: prende il massimo saldo disponibile di quel token (o di SOL)
* **Quantità da raccogliere**: ogni portafoglio invia un importo fisso
* **Mantieni un saldo**: ogni portafoglio trattiene un importo indicato e invia il resto

<figure><img src="../../.gitbook/assets/02-batch-gather-mode-send-all.png" alt="Modalità di raccolta: invia tutto"><figcaption><p>Modalità: invia tutto</p></figcaption></figure>

<figure><img src="../../.gitbook/assets/02-batch-gather-mode-fixed-amount.png" alt="Modalità di raccolta: quantità fissa o saldo da mantenere"><figcaption><p>Modalità: quantità da raccogliere / mantieni un saldo (0.0005 SOL per indirizzo)</p></figcaption></figure>

### 5. Seleziona i portafogli e avvia la raccolta

Metti la spunta ai portafogli che partecipano e clicca "Raccogli". Il sistema ti chiede di confermare l'indirizzo di destinazione un'ultima volta: **on-chain non si torna indietro, controlla bene**. Dopo la conferma attendi la fine; con "Aggiorna" verifichi se il saldo è arrivato a destinazione.

{% hint style="warning" %}
Controlla l'indirizzo di destinazione prima di eseguire. Le chiavi private servono solo nel browser per firmare; se hai dubbi sulla sicurezza, prova prima con un portafoglio nuovo e un importo piccolo, poi passa all'operazione in blocco.
{% endhint %}

## Risultato e cose da sapere

* Il saldo dei portafogli in elenco scende, quello dell'indirizzo di destinazione sale e su Solscan trovi le transazioni: la raccolta è andata a buon fine.
* Il costo è di **0.0005 SOL per indirizzo**; ogni transazione raggruppa circa 8 portafogli con SOL o 5 con token, come indicato in pagina.
* Se un portafoglio mittente non ha SOL per le commissioni di rete, quella riga può fallire: rabbocca un po' di SOL e ripeti solo le righe fallite.

## Domande frequenti

### D: Perché alcuni indirizzi non sono stati raccolti?

**R:** Di solito perché quel portafoglio non ha abbastanza SOL per le commissioni di rete o perché la rete era congestionata in quel momento. Manda un po' di SOL all'indirizzo fallito, aggiorna e riprova.

### D: La piattaforma salva le mie chiavi private?

**R:** No. La firma avviene nel browser e le chiavi non vengono archiviate. Resta consigliato un portafoglio dedicato con pochi fondi e la verifica del dominio ufficiale.

### D: Si possono raccogliere token Token-2022?

**R:** Sì, la pagina supporta Token-2022 (compresi i token con commissione); per i dettagli sulla compatibilità fa fede l'avviso accanto al modulo.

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
