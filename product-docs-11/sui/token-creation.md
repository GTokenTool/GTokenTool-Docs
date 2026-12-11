---
description: "Emissione di un token su Sui in un clic: colleghi il portafoglio, compili i campi e firmi."
---

# Creare token su Sui

Con lo strumento di emissione Sui di GTokenTool non serve scrivere una riga di codice: colleghi il portafoglio, inserisci nome e simbolo, carichi il logo e con una sola firma il token arriva on-chain su Sui. Nome, simbolo e decimali finiscono nei metadati on-chain e dopo l'emissione non si cambiano più; la quantità iniziale determina invece quanti token vengono coniati subito.

La commissione di servizio è di **10 SUI per deploy**, il gas di rete è a parte.

## Video tutorial

{% embed url="https://www.youtube.com/watch?v=DC1uqo8N6UU" %}

## Preparativi

1. Installa Sui Wallet (oggi si chiama Slush): [Installare e usare Sui Wallet](sui-wallet-qian-bao-an-zhuang-shi-yong-jiao-cheng.md).
2. Se non hai nessuno di questi due portafogli va bene anche OKX Web3 Wallet.
3. Nel portafoglio servono almeno **11 SUI**: 10 SUI di commissione più il gas di rete; se il saldo non basta l'emissione fallisce.
4. Da telefono conviene usare OKX Web3 Wallet e non TP Wallet: con TP non è possibile caricare il logo.

## Procedura

### 1. Apri la pagina di creazione e collega il portafoglio

Crea il token: [https://sui.gtokentool.com/zh-CN/Token/createToken](https://sui.gtokentool.com/zh-CN/Token/createToken)

Una volta in pagina, controlla in alto a destra che la rete sia **Mainnet**, clicca "Collega portafoglio" e autorizza l'estensione che compare. Se la connessione va a buon fine, in alto a destra vedi l'indirizzo del portafoglio.

<figure><img src="../.gitbook/assets/en-sui3-create-token-connect.png" alt="Collegamento del portafoglio in alto a destra"><figcaption><p>In alto a destra controlla la Mainnet e clicca "Collega portafoglio"</p></figcaption></figure>

### 2. Compila le informazioni di base

Nella sezione "Informazioni di base" ci sono quattro campi:

* **Nome del token:** massimo 32 caratteri, solo lettere, numeri e punteggiatura inglesi.
* **Simbolo:** entro 8 caratteri, il primo non può essere un numero.
* **Decimali:** consigliati 9; con 9 decimali la supply massima è 10.000.000.000.
* **Quantità iniziale:** solo numeri interi, viene coniata interamente sul portafoglio collegato.

<figure><img src="../.gitbook/assets/en-sui3-create-token-base-info.png" alt="Compilazione delle informazioni di base"><figcaption><p>Informazioni di base: nome, simbolo, decimali e quantità iniziale</p></figcaption></figure>

### 3. Carica logo e descrizione (facoltativo)

* **Logo (obbligatorio):** accetta PNG / JPG / GIF / WebP; puoi caricare un file o incollare il link dell'immagine. Meglio un'immagine quadrata (1000×1000).
* **Descrizione (facoltativa):** una breve presentazione del progetto, massimo 320 caratteri, che viene scritta nei metadati insieme al logo.

### 4. Scegli le opzioni

Le "Opzioni" cambiano le capacità del contratto on-chain e dopo l'emissione non si possono più aggiungere, quindi scegli con attenzione:

* **Blacklist:** dopo l'emissione puoi inserire indirizzi nella blacklist da "Gestione token → Blocca".
* **Suffisso personalizzato:** il suffisso entra nel nome del modulo del contratto e ammette solo lettere minuscole.

<figure><img src="../.gitbook/assets/en-sui3-create-token-features.png" alt="Opzioni"><figcaption><p>Opzioni: blacklist e suffisso personalizzato</p></figcaption></figure>

### 5. Controlla e firma l'emissione

Verifica che "Costo di deploy: **10 SUI**" sia corretto (il gas di rete è a parte), clicca "Emetti" e conferma nel portafoglio l'autorizzazione e il pagamento:

<figure><img src="../.gitbook/assets/en-sui3-create-token-launch.png" alt="Pulsante di emissione e costi"><figcaption><p>Area di emissione: costo di deploy 10 SUI</p></figcaption></figure>

A deploy completato trovi transazione e informazioni del token su [Sui Explorer](https://suiscan.xyz/):

<figure><img src="../.gitbook/assets/Snipaste_2025-09-08_11-44-43.png" alt=""><figcaption><p>La pagina del token su Suiscan</p></figcaption></figure>

<figure><img src="../.gitbook/assets/Snipaste_2025-09-08_11-44-26.png" alt="" width="497"><figcaption><p>I dati del token su Suiscan</p></figcaption></figure>

## Risultato e cose da sapere

* Se la pagina mostra l'hash della transazione e la trovi su Suiscan, l'emissione è andata a buon fine.
* La commissione è di **10 SUI per deploy**, il gas di rete è a parte; con saldo insufficiente l'operazione fallisce subito.
* Nome, simbolo, decimali e opzioni finiscono nel contratto on-chain: **dopo l'emissione non si modificano né si aggiungono**, quindi ricontrolla prima di inviare.
* La quantità iniziale viene coniata per intero sul portafoglio collegato; dopo il deploy puoi coniare altro o aggiornare i metadati da "Gestione token".
* Alla prima emissione conviene fare una prova con parametri minimi e passare alla versione definitiva solo quando tutto torna.

## Domande frequenti

### D: Dopo l'emissione posso cambiare nome, simbolo o supply?

**R:** Nome, simbolo e decimali no; la quantità iniziale è quella decisa al momento dell'emissione. In seguito puoi coniare altro da "Gestione token → Mint", ma serve l'autorità di mint.

### D: Perché il logo è obbligatorio?

**R:** Il logo viene scritto on-chain insieme ai metadati e portafogli ed explorer lo usano per mostrare l'icona del token: se lo lasci vuoto l'emissione fallisce.

### D: A cosa servono blacklist e suffisso personalizzato?

**R:** La blacklist dà al token la capacità di bloccare indirizzi, gestibile da "Gestione token → Blocca" dopo l'emissione; il suffisso personalizzato entra nel nome del modulo e rende il token più facile da riconoscere nell'explorer. Nessuno dei due si può aggiungere dopo l'emissione.

### D: Quanto costa creare un token?

**R:** Al momento **10 SUI per deploy**, più il gas di rete; fa fede il "Costo di deploy" mostrato in pagina.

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
