---
description: "Crea un token Token-2022 con commissione sul trasferimento, senza scrivere codice: aliquota, tetto massimo e indirizzo di prelievo personalizzabili."
---

# Creare un token SPL Token-2022 con commissioni

Token-2022 è la nuova generazione dello standard token su Solana. A differenza di un normale token SPL, permette di impostare a livello di contratto una "commissione sul trasferimento": a ogni passaggio di token viene trattenuta automaticamente una percentuale secondo l'aliquota scelta, che poi il portafoglio di prelievo incassa e può usare per dividendi di progetto, buyback o marketing. GTokenTool trasforma queste impostazioni in un modulo guidato, senza dover scrivere codice.

Se ti serve un token normale, senza commissioni, vedi [Creare un token su Solana con un clic](token-creation.md); per incassare le commissioni maturate, vedi [Prelevare le commissioni di un token SPL Token-2022](solana-spl-token-2022-shui-fei-ti-qu-jiao-cheng.md).

## Video tutorial

{% embed url="https://youtu.be/_uG2YfnkbbM?si=LS8sMWPd410f9K1-" %}

## Preparativi

1. Un computer o uno smartphone.
2. Un portafoglio Solana ([come installare Phantom](https://docs.gtokentool.com/solana/auxiliary-tutorial/phantom-wallet-installation)).
3. La commissione di servizio è di 0.05 SOL. Aggiungendo il rent dell'account, le commissioni di rete e le altre voci, nel portafoglio serve più di 0.05 SOL: metti in conto circa 0.07 SOL, con l'importo definitivo che vedi in pagina prima di inviare.
4. Un VPN o un acceleratore, per avere una connessione stabile.

## Procedura

### 1. Collega il portafoglio Phantom

Apri la pagina di creazione: [https://sol.gtokentool.com/zh-CN/Token/createToken](https://sol.gtokentool.com/zh-CN/Token/createToken)

Clicca "Connetti portafoglio", conferma nel portafoglio e scegli il nodo **Main** (mainnet). Gli screenshot qui sotto sono fatti in testnet: per creare davvero il token scegli Main.

<figure><img src="../../.gitbook/assets/en-soltok-connect-modal.png" alt=""><figcaption><p>Scelta del portafoglio e connessione alla mainnet</p></figcaption></figure>

### 2. Scegli la modalità, compila i dati e le impostazioni delle commissioni

Seleziona "Token con commissioni" in "Modalità token", poi compila i dati di base:

<figure><img src="../../.gitbook/assets/en-soltok-fee-basic-info.png" alt=""><figcaption><p>Compilazione dei dati del token</p></figcaption></figure>

**Nome del token**: il nome (per esempio GTOKENTOOL). Accetta caratteri inglesi, cinesi o misti, fino a 32 caratteri.

**Simbolo del token**: il simbolo (per esempio GTOKEN). Accetta caratteri inglesi, cinesi o misti, fino a 10 caratteri.

**Decimali**: il numero di cifre decimali, 9 per impostazione predefinita. Dai decimali dipende il limite massimo della supply.

**Supply totale**: la quantità emessa. Con 9 decimali non si superano i 10 miliardi, con 8 si arriva a 100 miliardi e così via.

<figure><img src="../../.gitbook/assets/image (500).png" alt=""><figcaption><p>Valori di riferimento</p></figcaption></figure>

**Descrizione (facoltativa)**: una breve presentazione del token.

**Logo**: l'immagine del token, mostrata nel portafoglio e altrove; il file non deve superare 2 MB.

Passa poi alle impostazioni delle commissioni:

<figure><img src="../../.gitbook/assets/en-soltok-fee-rate.png" alt=""><figcaption><p>Impostazione dell'aliquota di trasferimento</p></figcaption></figure>

**Aliquota di trasferimento**: la percentuale di commissione applicata a ogni transazione o trasferimento.

**Commissione massima**: il tetto della commissione su una singola transazione o trasferimento. Se lo lasci vuoto, il valore predefinito è la supply.

**Indirizzo di proprietà**: l'indirizzo che controlla tutte le autorità del token; per impostazione predefinita è il portafoglio collegato.

**Indirizzo del portafoglio di prelievo**: l'indirizzo autorizzato a prelevare le commissioni generate dal token; per impostazione predefinita è il portafoglio collegato.

### 3. Aggiungi i contatti (facoltativo)

Se vuoi mostrare i canali social del progetto, attiva l'interruttore "`Aggiungi contatti`" e compila solo i campi che ti servono.

<figure><img src="../../.gitbook/assets/en-soltok-fee-rate-off.png" alt=""><figcaption><p>Aggiunta dei contatti</p></figcaption></figure>

**Sito web**: l'indirizzo del sito del progetto.

**Telegram**: il link al gruppo o canale.

**Twitter**: il link a Twitter (X).

**Discord**: il link al server Discord.

### 4. Impostazioni avanzate (facoltative)

{% hint style="warning" %}
Se non conosci le funzioni avanzate descritte qui sotto, non compilare e non modificare nulla: lascia i valori predefiniti.
{% endhint %}

<figure><img src="../../.gitbook/assets/en-soltok-fee-advanced-settings.png" alt=""><figcaption><p>Impostazioni avanzate</p></figcaption></figure>

**Delega delle autorità**: affida le autorità del token a un altro indirizzo, che potrà bruciare o trasferire qualsiasi quantità di token.

**Tasso di interesse % (0.00 - 100)**: imposta un interesse sul token, sul modello di obbligazioni e altri asset del mondo reale: chi lo detiene matura interessi nel tempo. Prima va impostata l'aliquota di trasferimento.

**Non trasferibile (soulbound token)**: disattivato per impostazione predefinita. Se lo attivi, il token non può essere trasferito ad altri indirizzi; si usa di solito per progetti come attestati e certificazioni.

### 5. Opzioni avanzate: contratto vanity e autorità (facoltative)

**Contratto vanity**: se vuoi un indirizzo del contratto con un formato personalizzato, generane uno con la funzione vanity e usalo per creare il token.

<figure><img src="../../.gitbook/assets/en-soltok-vanity-panel.png" alt=""><figcaption><p>Generazione del contratto vanity</p></figcaption></figure>

**Autorità**: qui decidi se rinunciare, già in creazione, alle seguenti autorità:

* **Rinuncia all'autorità di aggiornamento**: dopo la rinuncia non puoi più modificare i metadati del token (nome, simbolo, logo e così via).
* **Rinuncia all'autorità di congelamento**: dopo la rinuncia non puoi più congelare i token nei portafogli dei possessori.
* **Rinuncia all'autorità di mint**: dopo la rinuncia non puoi più creare nuovi token e la supply totale resta fissa. Rinunciare all'autorità di mint di solito rassicura gli investitori.

<figure><img src="../../.gitbook/assets/en-soltok-fee-authority.png" alt=""><figcaption><p>Impostazione delle autorità</p></figcaption></figure>

### 6. Clicca "Conferma" per creare il token

Controllati tutti i dati, clicca "`Conferma`". Il portafoglio mostra la richiesta di conferma della transazione: clicca "`Confirm`" anche lì per pagare le commissioni e completare la creazione.

<figure><img src="../../.gitbook/assets/image (373).png" alt=""><figcaption><p>Conferma nel portafoglio</p></figcaption></figure>

### 7. Controlla il token

A creazione riuscita compare un popup con l'indirizzo del token e l'hash della transazione: copiali e conservali.

<figure><img src="../../.gitbook/assets/image (375).png" alt=""><figcaption><p>Indirizzo del contratto e hash della transazione</p></figcaption></figure>

Puoi anche cercare quell'indirizzo su [https://solscan.io](https://solscan.io), l'esploratore della blockchain Solana.

<figure><img src="../../.gitbook/assets/Snipaste_2025-08-25_11-02-03.png" alt=""><figcaption><p>Il token visualizzato nell'esploratore di blocchi</p></figcaption></figure>

## Risultato e cose da sapere

* Se compare l'indirizzo del token e il token si trova su Solscan, la creazione è conclusa.
* Le commissioni generate dai trasferimenti non arrivano da sole: le deve prelevare il portafoglio di prelievo, come spiegato in [Prelevare le commissioni di un token SPL Token-2022](solana-spl-token-2022-shui-fei-ti-qu-jiao-cheng.md).
* Le rinunce alle autorità di aggiornamento, congelamento e mint sono definitive: pensaci bene prima di creare.
* Se qualcosa non è chiaro, entra nel gruppo Telegram ufficiale: [https://t.me/gtokentool](https://t.me/gtokentool)

## Domande frequenti

### D: Su Solana bisogna rendere pubblico il codice del contratto?

**R:** No. Su Solana i token sono account creati da un programma già pubblicato: tutti i token SPL usano lo stesso programma.

### D: Perché dopo la creazione il portafoglio mostra un token sconosciuto o nessun logo?

**R:** Phantom a volte aggiorna i dati in ritardo e servono un po' di minuti prima che compaiano logo e nome. Nel frattempo puoi cercare l'indirizzo del token su un esploratore Solana.

### D: Caricare il logo ha un costo?

**R:** No. La piattaforma usa IPFS e il caricamento è gratuito.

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
