---
description: Come aggiungere liquidità a una coppia di token su Uniswap V2.
---

# Aggiungere liquidità su Uniswap

Uniswap è l'exchange decentralizzato più usato su Ethereum. Qui seguiamo il flusso standard di Uniswap V2: si crea una coppia tra il token e ETH (o un altro token) e si aggiunge liquidità.

## Preparativi

1. Un portafoglio EVM (MetaMask, per esempio), con i due asset da aggiungere già pronti.
2. ETH sufficiente nel portafoglio per pagare il gas.
3. L'indirizzo del contratto del token verificato, così non finisci su un fake con lo stesso nome.
4. La pagina di liquidità di Uniswap V2.

## Passaggi

### 1. Apri la pagina di creazione della liquidità di Uniswap e connetti il portafoglio

[Apri la pagina per aggiungere liquidità su Uniswap](https://app.uniswap.org/positions/create/v2).

Una volta aperta, clicca in alto a destra per connettere il portafoglio.

<figure><img src=".gitbook/assets/en-misc-uniswap-connect-modal.png" alt=""><figcaption><p>Apri Uniswap</p></figcaption></figure>

<figure><img src=".gitbook/assets/en-misc-uniswap-wallet-list.png" alt=""><figcaption><p>Connetti il portafoglio</p></figcaption></figure>

### 2. Scegli V2

V2 è la versione storica di Uniswap: interfaccia e passaggi sono semplici, quindi è l'ideale per la prima volta che aggiungi liquidità.

### 3. Inserisci gli indirizzi della coppia

Scegli o incolla gli indirizzi dei contratti dei due token, formando la coppia su cui vuoi fornire liquidità.

### 4. Inserisci le quantità da aggiungere

Inserisci le quantità dei due token come indicato in pagina: il sistema calcola l'altro lato in base al rapporto attuale del pool.

### 5. Controlla e crea

Clicca "Rivedi", verifica che sia tutto corretto, clicca "Crea" e infine conferma la transazione nel portafoglio.

<figure><img src=".gitbook/assets/en-misc-uniswap-amounts.png" alt="" width="375"><figcaption><p>Inserisci le quantità</p></figcaption></figure>

<figure><img src="../.gitbook/assets/image (401).png" alt="" width="360"><figcaption><p>Conferma nel portafoglio</p></figcaption></figure>

## Risultati e cose da sapere

* Aggiunta la liquidità ricevi i token LP e guadagni le commissioni della coppia in proporzione.
* La prima volta che aggiungi liquidità per un token di solito serve un'autorizzazione (Approve) prima di confermare l'aggiunta.
* Al riscatto riprendi i due token secondo il rapporto attuale: le quantità possono essere diverse da quelle depositate, è la perdita impermanente.
* Ogni passaggio costa gas: controlla importo e indirizzo del contratto nel portafoglio prima di inviare.

## Domande frequenti

### D: Cosa succede ai miei asset dopo aver aggiunto liquidità?

**R:** Ricevi i token LP e guadagni in proporzione le commissioni di scambio della coppia (di solito lo 0,3%). I guadagni si accumulano automaticamente nel pool e li ritiri al riscatto.

### D: Perché il pulsante per aggiungere liquidità è grigio?

**R:** Le cause possibili sono:

* il portafoglio non è connesso (MetaMask, per esempio);
* saldo del token insufficiente;
* il contratto non è autorizzato a usare il token;
* la quantità inserita è 0 o non valida.

### D: Perché al riscatto ricevo meno token di quelli depositati?

**R:** Può dipendere dalla perdita impermanente o dalla volatilità dei prezzi. Se un token sale molto, al riscatto ricevi più token di quello che è sceso e meno di quello che è salito.

### D: Posso uscire quando voglio dopo aver aggiunto liquidità?

**R:** Sì, pagando il gas. All'uscita riscatti i due token secondo il rapporto attuale (comprese le commissioni accumulate).

### D: Perché una delle valute della coppia mostra "-"?

**R:** Può essere un token nuovo o con poca liquidità. Partecipa con cautela: pool di questo tipo possono nascondere rischi molto alti.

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
