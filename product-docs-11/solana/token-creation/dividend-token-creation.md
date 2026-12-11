---
description: "Creare su Solana un token con dividendi per i possessori basato su Token-2022: le commissioni sui trasferimenti vengono redistribuite in proporzione."
hidden: true
---

# Creare un token con dividendi per i possessori

Il token con dividendi per i possessori si basa sullo standard Token-2022: in creazione imposti l'aliquota di commissione sui trasferimenti e, da quel momento, il sistema redistribuisce automaticamente ai possessori una quota proporzionale delle commissioni incassate. In pratica ogni scambio produce dividendi. Tutto si configura da interfaccia, senza scrivere smart contract.

Se invece vuoi solo incassare tu le commissioni, vedi [Creare un token SPL Token-2022 con commissioni](token-2022-creation.md).

## Video tutorial

{% embed url="https://youtu.be/VOwUVTgkgu8?si=HKuPSJwaLkg08YdT" %}

## Preparativi

1. Un computer o uno smartphone.
2. Un portafoglio Solana, per esempio Phantom ([come installare Phantom](https://docs.gtokentool.com/solana/auxiliary-tutorial/phantom-wallet-installation)).
3. La commissione di servizio è di 0.05 SOL. Aggiungendo il rent dell'account, le commissioni di rete e le altre voci, nel portafoglio serve più di 0.05 SOL, con l'importo definitivo che vedi in pagina prima di inviare.
4. Un VPN o un acceleratore, per una connessione stabile alla mainnet Solana.

## Procedura

### 1. Collega il portafoglio Phantom

Apri la pagina di creazione: [https://sol.gtokentool.com/zh-CN/Token/createToken](https://sol.gtokentool.com/zh-CN/Token/createToken)

Clicca "Connetti portafoglio", conferma nel portafoglio e scegli il nodo **Main** (mainnet). Gli screenshot qui sotto sono fatti in testnet: per creare davvero il token scegli Main.

<figure><img src="../../.gitbook/assets/Snipaste_2025-08-23_15-20-20.png" alt=""><figcaption><p>Connessione del portafoglio e scelta della rete</p></figcaption></figure>

### 2. Scegli la modalità, compila i dati e le impostazioni delle commissioni

Seleziona "Dividendi ai possessori" in "Modalità token", poi compila i dati di base:

{% hint style="warning" %}
Dopo aver scelto "Dividendi ai possessori" la pagina avvisa che questo token funziona solo sull'exchange Raydium V3 e non è supportato dalle altre DApp: valutalo con attenzione.
{% endhint %}

<figure><img src="../../.gitbook/assets/Snipaste_2025-08-25_11-13-14.png" alt=""><figcaption><p>Compilazione dei dati di base del token</p></figcaption></figure>

**Nome del token**: il nome (per esempio GTOKEN). Accetta caratteri inglesi, cinesi o misti, fino a 32 caratteri.

**Simbolo del token**: il simbolo (per esempio G). Accetta caratteri inglesi, cinesi o misti, fino a 10 caratteri.

**Decimali**: il numero di cifre decimali, 9 per impostazione predefinita. Dai decimali dipende il limite massimo della supply.

**Supply totale**: la quantità emessa. Con 9 decimali non si superano i 10 miliardi, con 8 si arriva a 100 miliardi e così via.

**Descrizione (facoltativa)**: una breve presentazione del token.

**Logo**: l'immagine del token, mostrata nel portafoglio e altrove; il file non deve superare 2 MB.

Passa poi alle impostazioni delle commissioni:

<figure><img src="../../.gitbook/assets/Snipaste_2025-08-25_11-18-30.png" alt=""><figcaption><p>Impostazione dell'aliquota di trasferimento</p></figcaption></figure>

**Aliquota di trasferimento**: la percentuale di commissione applicata a ogni transazione o trasferimento.

**Commissione massima**: il tetto della commissione su una singola transazione o trasferimento.

**Indirizzo del portafoglio di autorità**: l'indirizzo che controlla tutte le autorità del token; per impostazione predefinita è il portafoglio collegato.

### 3. Aggiungi i contatti (facoltativo)

Se vuoi mostrare i canali social del progetto, attiva l'interruttore "`Aggiungi contatti`" e compila solo i campi che ti servono.

<figure><img src="../../.gitbook/assets/Snipaste_2025-08-23_15-23-45.png" alt=""><figcaption><p>Aggiunta dei contatti</p></figcaption></figure>

**Sito web**: l'indirizzo del sito del progetto.

**Telegram**: il link al gruppo o canale.

**Twitter**: il link a Twitter (X).

**Discord**: il link al server Discord.

### 4. Impostazioni avanzate (facoltative)

{% hint style="warning" %}
Se non conosci le funzioni avanzate descritte qui sotto, non compilare e non modificare nulla: lascia i valori predefiniti.
{% endhint %}

<figure><img src="../../.gitbook/assets/Snipaste_2025-08-25_11-19-34.png" alt=""><figcaption><p>Impostazioni avanzate</p></figcaption></figure>

**Delega delle autorità**: affida le autorità del token a un altro indirizzo, che potrà bruciare o trasferire qualsiasi quantità di token.

**Tasso di interesse % (0.00 - 100)**: imposta un interesse sul token, sul modello di obbligazioni e altri asset del mondo reale: chi lo detiene matura interessi nel tempo. Prima va impostata l'aliquota di trasferimento.

**Non trasferibile (soulbound token)**: disattivato per impostazione predefinita. Se lo attivi, il token non può essere trasferito ad altri indirizzi; si usa di solito per progetti come attestati e certificazioni.

### 5. Opzioni avanzate: contratto vanity e autorità (facoltative)

**Contratto vanity**: se vuoi un indirizzo del contratto con un formato personalizzato, generane uno con la funzione vanity e usalo per creare il token.

<figure><img src="../../.gitbook/assets/Snipaste_2025-08-23_15-24-43.png" alt=""><figcaption><p>Generazione del contratto vanity</p></figcaption></figure>

**Autorità**: qui decidi se rinunciare, già in creazione, alle seguenti autorità:

* **Rinuncia all'autorità di aggiornamento**: dopo la rinuncia non puoi più modificare i metadati del token (nome, simbolo, logo e così via).
* **Rinuncia all'autorità di congelamento**: dopo la rinuncia non puoi più congelare i token nei portafogli dei possessori.
* **Rinuncia all'autorità di mint**: dopo la rinuncia non puoi più creare nuovi token e la supply totale resta fissa. Rinunciare all'autorità di mint di solito rassicura gli investitori.

<figure><img src="../../.gitbook/assets/Snipaste_2025-08-25_10-49-34.png" alt=""><figcaption><p>Impostazione delle autorità</p></figcaption></figure>

### 6. Clicca "Confirm" per creare il token

Controllati tutti i dati, clicca "`Confirm`". Il portafoglio mostra la richiesta di conferma della transazione: clicca "`Confirm`" anche lì per pagare le commissioni e completare la creazione.

<figure><img src="../../.gitbook/assets/Snipaste_2026-04-20_11-32-57.png" alt=""><figcaption><p>Conferma nel portafoglio</p></figcaption></figure>

### 7. Controlla il token

A creazione riuscita la pagina apre prima la finestra con l'indirizzo del portafoglio di prelievo e poi mostra l'indirizzo del token.

<figure><img src="../../.gitbook/assets/Snipaste_2025-08-25_11-23-58.png" alt=""><figcaption><p>Visualizzazione della chiave privata del portafoglio di prelievo</p></figcaption></figure>

{% hint style="danger" %}
Nella finestra "Indirizzo del portafoglio di prelievo" viene mostrata la chiave privata di quel portafoglio, e una sola volta. Copiala e conservala con cura, non inviarla a nessuno e chiudi la finestra con "Conferma" solo dopo averla salvata.
{% endhint %}

<figure><img src="../../.gitbook/assets/Snipaste_2025-08-25_11-24-18.png" alt=""><figcaption><p>Indirizzo del contratto del token</p></figcaption></figure>

Da quel momento puoi entrare in "`Gestisci token`", trovare il token appena creato nell'elenco dei token con dividendi e gestirlo; in alternativa, cerca l'indirizzo del token nella barra di ricerca in alto.

<figure><img src="../../.gitbook/assets/Snipaste_2025-08-25_11-25-59.png" alt=""><figcaption><p>Elenco dei token</p></figcaption></figure>

<figure><img src="../../.gitbook/assets/Snipaste_2025-08-25_11-26-27.png" alt=""><figcaption><p>Risultato della ricerca del token</p></figcaption></figure>

Puoi anche cercare l'indirizzo del token su [https://solscan.io](https://solscan.io), l'esploratore della blockchain Solana.

<figure><img src="../../.gitbook/assets/Snipaste_2025-08-25_11-32-03.png" alt=""><figcaption><p>Il token visualizzato nell'esploratore di blocchi</p></figcaption></figure>

## Risultato e cose da sapere

* Se il popup mostra l'indirizzo del token e lo ritrovi nell'elenco dei token con dividendi in "Gestisci token" o su Solscan, la creazione è conclusa.
* La chiave privata del portafoglio di prelievo compare una sola volta: salvala prima di chiudere il popup.
* I token con dividendi ai possessori funzionano solo sull'exchange Raydium V3; le altre DApp non li supportano.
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
