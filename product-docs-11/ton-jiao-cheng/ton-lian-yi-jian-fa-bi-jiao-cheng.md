---
description: Come funziona l'emissione di un token TON in un clic.
---

# Emissione TON con un clic

**L'emissione in un clic TON** è uno strumento pensato per team e sviluppatori che vogliono creare in fretta un token personalizzato su TON: **nessun codice da scrivere, conferma on-chain rapidissima e un'impostazione dei parametri semplice**. Si compilano i dati del token e si deploya il contratto con un clic.

Sul sito TON di GTokenTool inserisci nome, simbolo, decimali, quantità iniziale, descrizione e logo, colleghi il portafoglio e firmi la transazione di deploy: il tuo Jetton è su TON, senza scrivere codice.

## Video tutorial

{% embed url="https://youtu.be/O-lJQJFjF0A" %}

## Preparativi

1. Un portafoglio Tonkeeper ([Installare il portafoglio Tonkeeper](https://docs.gtokentool.com/ton-jiao-cheng/tonkeeper-qian-bao-an-zhuang-jiao-cheng)).
2. La commissione di servizio è di **5 TON**, il gas on-chain è a parte e fa fede l'importo mostrato nella schermata di conferma del portafoglio: tieni quindi 5 TON per la commissione e un po' di gas.
3. Logo del token: immagine entro 1 MB, meglio un PNG 256×256 con sfondo trasparente; puoi anche usare il link dell'immagine.
4. Dati del token: nome completo, simbolo, decimali (default 9), quantità iniziale e descrizione (facoltativa).
5. Di default si usa la mainnet di TON; per la testnet aggiungi `?testnet` in fondo all'URL.

## Procedura

### 1. Collega il portafoglio

Apri la pagina di emissione [https://ton.gtokentool.com/create](https://ton.gtokentool.com/create) e clicca "Collega portafoglio" in alto a destra.

Nella finestra scegli **Wallets** e poi **Tonkeeper**, quindi conferma il collegamento nel portafoglio.

<figure><img src="../.gitbook/assets/en-ton2-connect-wallet.png" alt=""><figcaption><p>Clicca "Collega portafoglio" in alto a destra</p></figcaption></figure>

### 2. Compila i dati del token

**Logo:** clicca "Carica immagine" e scegli un file locale (massimo 1 MB), oppure incolla il link dell'immagine nel campo. Meglio un PNG 256×256 con sfondo trasparente.

**Nome completo:** il nome del token, per esempio `GToken esempio`, spazi ammessi, di solito 1–3 parole.

**Simbolo:** quello che compare nel saldo del portafoglio, per esempio `GTD`, di solito 3–5 lettere maiuscole.

**Decimali:** le cifre decimali, 9 per default, che è anche il valore tipico su TON.

**Quantità di token creata:** quanti token vengono coniati al deploy e inviati al portafoglio che crea il token, decimali ammessi.

**Descrizione:** facoltativa, una frase per presentare il progetto.

<figure><img src="../.gitbook/assets/en-ton2-create-form.png" alt=""><figcaption><p>Compila i dati del token</p></figcaption></figure>

### 3. Controlla i costi e deploia

In fondo alla pagina il "Dettaglio costi" elenca la commissione di servizio di **5 TON**; per il gas on-chain fa fede l'importo nella schermata di conferma del portafoglio.

Se i dati sono corretti clicca "Deploy", conferma la transazione in Tonkeeper e paga, poi attendi la conferma on-chain. (Il titolo della finestra del portafoglio può essere Keeper: è lo stesso portafoglio. Finché non hai collegato il portafoglio il pulsante è "Collega portafoglio", e diventa "Deploy" solo dopo il collegamento.)

<figure><img src="../.gitbook/assets/en-ton3-create-deploy.png" alt=""><figcaption><p>Conferma la transazione nel portafoglio</p></figcaption></figure>

### 4. Dopo il deploy

A deploy completato si apre automaticamente la pagina del token, dove vedi indirizzo del contratto, possessori e dati del token.

* Per coniare altri token, modificare nome/simbolo/descrizione o rinunciare ai permessi di amministratore passa a "Gestione token".
* Il nuovo token non compare da solo tra gli asset di Tonkeeper: puoi attivarlo a mano nelle "Impostazioni token" del portafoglio.

## Risultato e cose da sapere

* Se la pagina passa al dettaglio del token e l'indirizzo del contratto compare su un explorer TON, il deploy è completato.
* La commissione di servizio è di 5 TON, il gas on-chain è a parte; l'importo esatto è quello nella schermata di conferma del portafoglio.
* Il portafoglio che crea il token è l'amministratore: può modificare nome, simbolo, descrizione e logo e può coniare altri token; quando non serve più può rinunciare ai permessi (2 TON di commissione, gas a parte, operazione irreversibile).

## Domande frequenti

### D: Cosa significa l'errore 503?

**R:** Che la connessione non è stabile: ricarica la pagina e riprova.

### D: Perché non vedo il token in Tonkeeper?

**R:** Prima controlla l'indirizzo del portafoglio: gli indirizzi TON hanno più versioni e devi usare quella con cui hai emesso il token. Poi verifica nelle "Impostazioni token" del portafoglio che il token sia attivato.

### D: Quanti TON servono sul portafoglio?

**R:** 5 TON di commissione di servizio più il gas on-chain: tieni 5 TON per la commissione e un po' di gas.

### D: Nome e simbolo hanno limiti di caratteri?

**R:** Segui quanto indica la pagina: di solito il nome completo sta in 1–3 parole e il simbolo in 3–5 lettere maiuscole.

### D: Dopo il deploy posso modificare i dati del token?

**R:** Sì. Il portafoglio che l'ha creato è l'amministratore e da "Gestione token" può cambiare nome, simbolo, descrizione e logo e coniare altri token; quando non serve più può rinunciare ai permessi (2 TON di commissione, gas a parte, operazione irreversibile).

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
