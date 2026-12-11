---
description: Crea in blocco nuovi indirizzi Solana da un portafoglio di finanziamento e compra il token in sequenza; "Ricompria sul portafoglio principale" è attivo di default.
---

# Comprare con nuovi indirizzi su Pump (↑Makers)

L'"Acquisto con nuovi indirizzi" crea in blocco nuovi indirizzi Solana: lo stesso portafoglio di finanziamento accredita ogni indirizzo e compra il token. Gli acquisti avvengono uno per uno, in sequenza. Con "Ricompria sul portafoglio principale" attivo (impostazione predefinita) i token acquistati tornano automaticamente al portafoglio principale: così aumentano solo l'attività di scambio e gli acquisti da indirizzi distinti, non il numero di possessori. In fondo alla pagina la commissione indicata è **0.001 SOL**; la guida della stessa pagina parla di **0.001 SOL per nuovo portafoglio**.

## Preparativi

1. Un computer o uno smartphone con un portafoglio Solana installato ([come installare Phantom](../auxiliary-tutorial/phantom-wallet-installation "relative-link")).
2. La chiave privata del portafoglio di finanziamento (va inserita solo nel campo "02 Portafoglio" della pagina ufficiale; non inviarla a nessuno e non incollarla in chat).
3. L'indirizzo del contratto del token da comprare.
4. Il portafoglio di finanziamento deve avere abbastanza SOL per: il margine di ricarica di ogni nuovo indirizzo, gli importi d'acquisto, la mancia, la commissione di servizio e le commissioni di rete; se attivi la raccolta serve anche il rent dell'ATA.
5. **Costi**: in fondo al modulo è scritto "Commissione 0.001 SOL"; la guida parla di "0.001 SOL per nuovo portafoglio". Le fasce di mancia sono **0.0001** standard / **0.0003** veloce / **0.0008** SOL ultra, oppure un valore personalizzato.

## Procedura

### 1. Apri la pagina di acquisto con nuovi indirizzi

Apri: [https://sol.gtokentool.com/zh-CN/pump/pumpMakerBuyers](https://sol.gtokentool.com/zh-CN/pump/pumpMakerBuyers)

Il titolo della pagina è "Acquisto con nuovi indirizzi". Nella barra in alto verifica **Solana Mainnet**; finché non sei connesso vedi **Connect**. "Ricompria sul portafoglio principale" è attivo per impostazione predefinita.

<figure><img src="https://content.gitbook.com/content/aUD1j15UCzdjC6ftyzSr/blobs/1Ccixdw5hMX4orVoRS6E/pump-makers-01-full.png" alt="Pagina Acquisto con nuovi indirizzi non connessa (raccolta attiva)"><figcaption><p>Pagina non connessa: token, portafoglio di finanziamento, parametri d'acquisto e di esecuzione; "Ricompria sul portafoglio principale" è attivo di default</p></figcaption></figure>

### 2. Scegli token e DEX

In "01 Token da comprare", seguendo il segnaposto "Scegli o inserisci l'indirizzo del token", indica il token. Il DEX predefinito è **Pump** (in questa guida il menu non viene modificato).

<figure><img src="https://content.gitbook.com/content/aUD1j15UCzdjC6ftyzSr/blobs/Xg3KnKFY9ZJkZZjoIzR3/pump-makers-02-token-dex.png" alt="Modulo vuoto di token e DEX"><figcaption><p>Scegli o inserisci l'indirizzo in "Token da comprare"; il DEX è impostato su Pump</p></figcaption></figure>

### 3. Inserisci la chiave privata del portafoglio di finanziamento

In "02 Portafoglio" inserisci la chiave privata del portafoglio di finanziamento nel campo "Chiave privata", seguendo il segnaposto "Inserisci la chiave privata". Puoi cliccare "Aggiorna saldo" per controllare indirizzo, saldo SOL e saldo TOKEN (quando i campi sono vuoti appare --).

{% hint style="warning" %}
Inserisci la chiave privata solo nella pagina ufficiale e non inviarla a nessuno né incollarla in chat. Dopo averla inserita conviene aggiornare il saldo prima di proseguire.
{% endhint %}

<figure><img src="https://content.gitbook.com/content/aUD1j15UCzdjC6ftyzSr/blobs/RW0jSBOJIGEu82kclPK5/pump-makers-03-payer-empty.png" alt="Campo chiave privata del portafoglio di finanziamento vuoto"><figcaption><p>Inserisci il portafoglio di finanziamento in "Chiave privata"; finché è vuoto indirizzo e saldo restano a --</p></figcaption></figure>

### 4. Imposta i parametri d'acquisto e la mancia

In "03 Parametri d'acquisto" imposta:

* Numero di indirizzi che comprano: puoi usare i preset **4 / 40 / 100 / 500 / 1000** oppure indicare un numero personalizzato.
* "Importo d'acquisto · casuale": se disattivato inserisci un unico "Importo d'acquisto" (l'esempio predefinito del sito è 0.00001 SOL).
* "Ricompria sul portafoglio principale": in questa guida resta **attivo**. Quando è attivo la nota spiega che i token acquistati tornano automaticamente al portafoglio principale: aumentano solo l'attività di scambio e gli acquisti da indirizzi distinti, non il numero di possessori. Se vuoi lasciare i token sui nuovi indirizzi per aumentare i possessori, vedi "Comprare con nuovi indirizzi su Pump (↑Holders)" (stesso strumento, interruttore spento).
* Mancia: scegli **0.0001** standard / **0.0003** veloce / **0.0008** ultra, oppure un valore personalizzato.

### 5. Controlla i costi e avvia

In "04 Parametri di esecuzione" il pulsante non ancora cliccato è "Avvia". La nota sotto il pulsante dice (testo originale): il primo clic genera i nuovi portafogli e scarica una tabella, il secondo clic conferma e solo allora partono le transazioni. La riga dei costi indica **0.001 SOL**. In questa pagina non esiste un pulsante separato "Genera portafoglio": l'equivalente è "Avvia".

La guida della stessa pagina aggiunge: commissione di servizio 0.001 SOL per nuovo portafoglio; il controllo del saldo è "quantità × (0.009 o 0.006 di margine di ricarica + importo d'acquisto + mancia + commissione di servizio + 0.000005)", più il rent dell'ATA se attivi la raccolta.

<figure><img src="https://content.gitbook.com/content/aUD1j15UCzdjC6ftyzSr/blobs/XrN2pcl9Ea4glDyIeKJi/pump-makers-04-params.png" alt="Parametri d'acquisto, pulsante Avvia e costi"><figcaption><p>Imposta numero di indirizzi, importo, raccolta e mancia; controlla la nota accanto ad "Avvia" e il costo di 0.001 SOL</p></figcaption></figure>

## Risultato e cose da sapere

* Gli acquisti partono **in sequenza**, un nuovo portafoglio alla volta: non sono raggruppati nello stesso blocco.
* Con la raccolta attiva (default) i token tornano al portafoglio di finanziamento e il numero di possessori non aumenta grazie a questo strumento.
* Il primo "Avvia" genera i nuovi portafogli e scarica una tabella; le transazioni partono solo dopo la seconda conferma. Conserva con cura il file scaricato; in questa guida non pubblichiamo chiavi generate né risultati inviati.
* Le FAQ in pagina dicono che "non viene esportato alcun file di chiavi private", mentre la nota accanto al pulsante dice che al primo clic viene scaricata una tabella. Conserva tu i file scaricati in locale.

## Domande frequenti

### D: Che differenza c'è tra "Ricompria sul portafoglio principale" attivo e spento?

**R:** Attivo (default di questa pagina): i token tornano automaticamente al portafoglio principale e aumentano soprattutto l'attività e gli acquisti da indirizzi distinti. Spento: i token restano sui nuovi indirizzi e aumentano i possessori, con un po' di SOL riservati dal sistema. Per i passaggi con l'interruttore spento vedi la guida Holders.

### D: Quanto costa la commissione di servizio?

**R:** In fondo al modulo è scritto 0.001 SOL; la guida parla di 0.001 SOL per nuovo portafoglio. Assicurati che il saldo del portafoglio di finanziamento superi il controllo del saldo della pagina.

### D: Perché non c'è un pulsante "Genera portafoglio"?

**R:** Sul sito attuale non c'è un comando separato per generare i portafogli. La nota accanto ad "Avvia" spiega: il primo clic genera i nuovi portafogli e scarica una tabella, il secondo clic conferma e fa partire le transazioni.

### D: Le chiavi private dei nuovi portafogli vengono esportate?

**R:** Le FAQ in pagina dicono di no: i nuovi portafogli vengono generati al momento nella pagina e il log mostra solo indirizzi e hash, senza file di chiavi private. La nota accanto al pulsante dice però che al primo clic viene scaricata una tabella. Conserva tu qualsiasi file scaricato in locale.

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
