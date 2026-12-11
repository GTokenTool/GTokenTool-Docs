---
description: Installa il portafoglio MetaMask dal sito ufficiale, crea o importa un portafoglio, fai il backup della frase di recupero e aggiungi la rete BNB Chain.
---

# Come installare il portafoglio MetaMask

MetaMask è un portafoglio come estensione del browser: funziona su Chrome, Edge, Brave e Firefox, ed esiste anche l'app per smartphone. Chiavi private e frase di recupero restano solo sui tuoi dispositivi: GTokenTool non può e non vuole custodirle.

Questa guida parte dall'installazione sul browser desktop e arriva all'aggiunta della rete **BNB Chain**; le note sull'app mobile sono in fondo.

## Video tutorial

{% embed url="https://youtu.be/LWRh4G8Bxkc" %}

## Cosa preparare

1. Un computer con Chrome, Edge, Brave o Firefox installato.
2. Circa 10 minuti di tempo e un posto **offline** dove annotare la frase di recupero (bastano carta e penna).
3. Un po' di BNB per il gas delle operazioni successive (installare il portafoglio è gratuito).

{% hint style="warning" %}
Installa solo dal sito ufficiale `metamask.io` o dallo store ufficiale del browser. Nei risultati di ricerca possono comparire estensioni false con lo stesso nome: prima di installare, controlla che l'autore sia **metamask.io**.
{% endhint %}

## Passaggi

### 1. Installare l'estensione del browser

Apri la [pagina di download del sito ufficiale MetaMask](https://metamask.io/download/) e scegli il tuo browser; in alternativa puoi cercare **MetaMask** direttamente nel Chrome Web Store.

Controlla l'icona della volpe e l'autore `metamask.io`, clicca "Add to Chrome" → "Aggiungi estensione" e, a installazione conclusa, fissa l'icona nella barra degli strumenti del browser per ritrovarla facilmente.

<figure><img src="../.gitbook/assets/en-aux-metamask-webstore-search.png" alt=""><figcaption><p>Cerca MetaMask nel Chrome Web Store e verifica che l'autore sia metamask.io</p></figcaption></figure>

<figure><img src="../.gitbook/assets/en-aux-metamask-download-chrome.png" alt=""><figcaption><p>Clicca "Add to Chrome" per installare l'estensione</p></figcaption></figure>

<figure><img src="../.gitbook/assets/3 (1).png" alt=""><figcaption><p>Nella finestra del browser clicca "Aggiungi estensione"</p></figcaption></figure>

<figure><img src="../.gitbook/assets/4 (1).png" alt=""><figcaption><p>A installazione conclusa, fissa l'icona di MetaMask nella barra degli strumenti</p></figcaption></figure>

### 2. Creare un nuovo portafoglio o importarne uno esistente

Alla prima apertura di MetaMask scegli:

* **Crea un nuovo portafoglio**: genera un portafoglio nuovo di zecca, la scelta giusta al primo utilizzo.
* **Importa un portafoglio**: se hai già una frase di recupero o una chiave privata, scegli questa opzione e inserisci le 12 parole per ripristinare il portafoglio originale.

Creando un nuovo portafoglio devi impostare una **password di accesso**. Serve solo a sbloccare MetaMask su questo dispositivo: non è la frase di recupero e non è una password on-chain. Se la dimentichi, puoi reimportare il portafoglio con la frase di recupero.

### 3. Fare il backup della frase di recupero

Dopo la creazione MetaMask mostra 12 parole in inglese: è la **frase di recupero (Secret Recovery Phrase)**, l'unica credenziale del portafoglio:

* copiala in ordine su carta e conservala in un posto accessibile solo a te;
* non fare screenshot, non salvarla sul cloud e non inviarla in chat;
* chiunque entri in possesso di queste 12 parole può trasferire tutti gli asset del portafoglio;
* clicca le parole nell'ordine richiesto per la conferma, poi entri nella home del portafoglio.

{% hint style="danger" %}
Se perdi la frase di recupero, portafoglio e asset sono irrecuperabili; se la divulghi, è come consegnare il portafoglio a qualcun altro. L'assistenza di GTokenTool non ti chiederà mai la frase di recupero o la chiave privata.
{% endhint %}

### 4. Aggiungere la rete BNB Chain

MetaMask mostra la rete Ethereum per impostazione predefinita. Clicca il selettore di rete in alto nel portafoglio e cerca **Binance Smart Chain / BNB Chain** nell'elenco:

* se compare "Aggiungi", cliccalo e poi conferma con "Approva" nella finestra del portafoglio;
* se è già attiva, selezionala e basta.

Dopo l'aggiunta passa alla BNB Chain: l'indirizzo del portafoglio resta lo stesso, cambia solo l'unità del saldo, che diventa BNB.

<figure><img src="../.gitbook/assets/5 (30).png" alt=""><figcaption><p>Clicca il selettore di rete in alto nel portafoglio</p></figcaption></figure>

<figure><img src="../.gitbook/assets/6 (29).png" alt=""><figcaption><p>Cerca Binance Smart Chain nell'elenco e clicca "Aggiungi"</p></figcaption></figure>

<figure><img src="../.gitbook/assets/7 (22).png" alt=""><figcaption><p>Controlla i dati della rete nella finestra del portafoglio e clicca "Approva"</p></figcaption></figure>

<figure><img src="../.gitbook/assets/8 (17).png" alt=""><figcaption><p>Passa a Binance Smart Chain</p></figcaption></figure>

<figure><img src="../.gitbook/assets/9 (15).png" alt=""><figcaption><p>Dopo il cambio l'indirizzo resta uguale e il saldo è in BNB</p></figcaption></figure>

{% hint style="info" %}
Se la BNB Chain non compare nell'elenco delle reti, clicca "Aggiungi rete personalizzata" e compila:

* Nome rete: BNB Chain
* URL RPC: `https://bsc-dataseed.binance.org/`
* Chain ID: `56`
* Simbolo valuta: `BNB`
* Block explorer: `https://bscscan.com`

Salva e passa alla rete.
{% endhint %}

### 5. App per smartphone (facoltativa)

Sul telefono cerca **MetaMask** su App Store o Google Play, verificando lo sviluppatore; in alternativa scansiona il QR code dalla pagina di download del sito ufficiale.

Telefono e computer possono usare lo stesso portafoglio: sull'app scegli "Importa portafoglio" e inserisci le stesse 12 parole per ritrovare indirizzo e asset identici. Non importare mai la frase di recupero sul telefono di qualcun altro o su un dispositivo di cui non ti fidi.

## Risultato e cose da sapere

* Nella barra del browser compare l'icona della volpe, la rete è impostata su **BNB Chain** e l'indirizzo inizia con `0x`.
* Se prelevi BNB da un exchange verso questo indirizzo, scegli la rete **BNB Chain (BEP-20)**: con la rete sbagliata gli asset potrebbero non arrivare.
* Conserva la frase di recupero solo offline; se sospetti una fuga di dati, crea subito un nuovo portafoglio e sposta lì gli asset.
* Installare il portafoglio è gratuito: serve BNB come gas solo per le operazioni on-chain.

## Domande frequenti

### D: Dopo l'installazione non trovo l'icona della volpe?

**R:** Clicca l'icona delle estensioni in alto a destra nel browser, trova MetaMask nell'elenco e clicca il pulsante di fissaggio accanto. Puoi anche aprire `chrome://extensions` per verificare che l'estensione sia attiva.

### D: Ho dimenticato la password di accesso, cosa faccio?

**R:** La password serve solo a sbloccare il portafoglio su questo dispositivo. Nella schermata di accesso di MetaMask scegli "Password dimenticata", reimporta il portafoglio con la frase di recupero e imposta una nuova password.

### D: Se perdo la frase di recupero posso recuperarla?

**R:** No. È l'unica credenziale del portafoglio: né MetaMask né GTokenTool possono recuperarla. Fai sempre il backup offline al momento della creazione.

### D: Perché il portafoglio mostra 0 BNB?

**R:** È normale per un portafoglio nuovo. Il saldo compare dopo aver ricevuto BNB da un exchange o da un altro portafoglio; al momento del trasferimento scegli la rete BNB Chain.

### D: È obbligatorio aggiungere la BNB Chain?

**R:** Serve per usare gli strumenti BSC di GTokenTool. Le versioni recenti di MetaMask potrebbero già includere la BNB Chain nell'elenco: basta selezionarla o cliccare "Aggiungi".

### D: Computer e telefono usano lo stesso portafoglio?

**R:** Se importi la stessa frase di recupero, sì: sono lo stesso portafoglio e lo stesso indirizzo. Se non la importi, sono due portafogli distinti.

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
