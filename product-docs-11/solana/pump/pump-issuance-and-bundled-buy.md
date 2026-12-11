---
description: Crea un token su Pump.fun e metti il primo acquisto del portafoglio creatore e gli acquisti dei portafogli importati nello stesso Jito Bundle.
---

# Lanciare un token su PUMP e comprare in bundle

Aperta la pagina "Apri su Pump e compra", puoi compilare i dati del token e caricare il logo, e nello stesso Jito Bundle che crea il token su pump.fun puoi fare il primo acquisto del portafoglio creatore e, se vuoi, gli acquisti di più portafogli importati. Il bundle è atomico: va a buon fine tutto oppure niente. Finché il portafoglio non è collegato, il pulsante in fondo alla pagina mostra **Connect**; solo dopo la connessione compaiono "Crea subito" e le fasce di mancia.

## Video tutorial

{% embed url="https://youtu.be/RXyiSEgt90o" %}

## Preparativi

1. Un portafoglio Solana ([come installare Phantom](../auxiliary-tutorial/phantom-wallet-installation.md)). Controlla che nella barra in alto la rete sia **Solana Mainnet**.
2. Abbastanza SOL nel portafoglio creatore per: il primo acquisto ("Quantità d'acquisto" del portafoglio creatore), la commissione di servizio della piattaforma, la mancia Jito (si imposta dopo la connessione), le commissioni di rete e, se la usi, l'opzione "Genera in anticipo il contratto del token" (0.08 SOL).
3. Nome, simbolo, descrizione e logo del token (consigliato 256×256, png / jpg / jpeg / gif).
4. Se attivi "Importa portafogli secondari per comprare per primi", prepara anche i portafogli importati e i rispettivi importi d'acquisto; non incollare chiavi private in chat o nella documentazione.
5. **Costi (fa fede quanto mostra la pagina)**: la sezione di emissione indica **0.02 SOL** per indirizzo, pagati dal portafoglio creatore. La guida nella stessa pagina riporta anche: VIP 0.001; con "Apri e migra comprando" attivo si passa a 0.1 SOL a forfait. Nella guida il "limite di indirizzi per operazione" è Pump massimo 16 indirizzi importati e LetsBonk 12, mentre il modulo di emissione dice "massimo 12 indirizzi": se i due valori non coincidono, vale quello che vedi in pagina mentre operi.

## Procedura

### 1. Apri la pagina "Apri su Pump e compra"

Apri: [https://sol.gtokentool.com/zh-CN/pump/bundle](https://sol.gtokentool.com/zh-CN/pump/bundle)

Il titolo della pagina è "Apri su Pump e compra". Clicca **Connect** in alto a destra per collegare il portafoglio e verifica che la rete sia **Solana Mainnet**. Il selettore della lingua mostra "Cinese".

<figure><img src="../../.gitbook/assets/en-solpump-pump-bundle-01-full-unconnected.png" alt="Pagina Apri su Pump e compra non connessa, vista intera"><figcaption><p>Pagina non connessa: dati del token, icona, opzioni, parametri di acquisto degli altri portafogli, contratto e sezione di emissione; il pulsante è Connect</p></figcaption></figure>

### 2. Compila i dati del token e scegli la valuta di raccolta

In "Dati del token" compila:

* **Nome del token**
* **Simbolo del token**
* **Quantità d'acquisto (SOL)**: è l'importo del primo acquisto del portafoglio creatore nella transazione di apertura. La pagina spiega che su pump tutti i token finiscono in liquidità e puoi comprarne subito una parte: assicurati che il portafoglio creatore abbia il saldo necessario.
* **Descrizione**
* **Valuta di raccolta**: SOL o USDC

<figure><img src="../../.gitbook/assets/en-solpump-pump-bundle-02-token-fields.png" alt="Campi dei dati del token"><figcaption><p>Compila nome, simbolo e quantità d'acquisto e scegli la valuta di raccolta, SOL o USDC</p></figcaption></figure>

### 3. Carica l'icona del token

In "Icona del token" trascina o clicca per caricare il logo. Dimensione consigliata 256×256 pixel; formati png, jpg, jpeg, gif. Se non si carica, prova a cambiare rete.

<figure><img src="../../.gitbook/assets/en-solpump-pump-bundle-03-logo-upload.png" alt="Area di caricamento dell'icona vuota"><figcaption><p>Area dell'icona: trascina o clicca per caricare, 256×256 consigliato</p></figcaption></figure>

### 4. Attiva le opzioni che ti servono

In "Opzioni" puoi attivare o disattivare (di default sono spente):

* **Aggiungi contatti (facoltativo)**
* **Modalità caos**
* **Premi per i possessori**
* **Apri e migra comprando**

All'inizio conviene lasciare spente le ultime tre e attivarle solo dopo aver chiarito costi e requisiti del primo acquisto. Attivando "Aggiungi contatti" puoi compilare i campi facoltativi sito web, Telegram, Twitter e così via.

<figure><img src="../../.gitbook/assets/en-solpump-pump-bundle-04-options.png" alt="Interruttori delle opzioni tutti spenti"><figcaption><p>Opzioni: aggiungi contatti, modalità caos, premi per i possessori, apri e migra comprando</p></figcaption></figure>

<figure><img src="../../.gitbook/assets/en-solpump-pump-bundle-07-contacts-empty.png" alt="Campi vuoti dopo l'apertura di Aggiungi contatti"><figcaption><p>Attivando "Aggiungi contatti" puoi compilare sito web, Telegram e Twitter (facoltativi)</p></figcaption></figure>

### 5. (Facoltativo) Importa portafogli secondari per comprare per primi

In "Parametri d'acquisto degli altri portafogli" attiva "Importa portafogli secondari per comprare per primi" e, come indicato in pagina, aggiungi i portafogli importati con il rispettivo importo d'acquisto. La commissione di servizio la paga il portafoglio creatore.

{% hint style="warning" %}
Le chiavi private importate servono solo per firmare localmente nel browser. Non inviarle a nessuno e non mostrarle negli screenshot dei tutorial o in chat. L'importo d'acquisto di ogni portafoglio importato non deve consumare tutto il saldo: lascia spazio alle commissioni di rete.
{% endhint %}

<figure><img src="../../.gitbook/assets/en-solpump-pump-bundle-05-import-wallets-off.png" alt="Interruttore Importa portafogli secondari spento"><figcaption><p>Area dei parametri con "Importa portafogli secondari per comprare per primi" spento; attivalo solo se serve e importa come indicato in pagina</p></figcaption></figure>

### 6. Controlla costi e opzioni del contratto, poi crea dopo la connessione

In "Contratto del token" puoi scegliere "Genera in anticipo il contratto del token (0.08 SOL)". La sezione di emissione indica: massimo 12 indirizzi, tutte le commissioni di servizio a carico del portafoglio creatore, 0.02 SOL per indirizzo.

Finché non sei connesso il pulsante di emissione è **Connect**. Dopo aver collegato il portafoglio, scegli la fascia di mancia seguendo la sezione "Come fare" della pagina (gli esempi della guida sono 0.0001 / 0.0003 / 0.0008 oppure un valore personalizzato), controlla tutta la configurazione, clicca "Crea subito" e conferma la firma nel portafoglio. Il popup finale mostra l'indirizzo del contratto e altre informazioni (in questa guida non pubblichiamo screenshot di risultati già firmati).

Il limite di indirizzi indicato nella guida della pagina può non coincidere con il "massimo 12 indirizzi" del modulo: vale il testo che vedi in pagina prima di inviare.

<figure><img src="../../.gitbook/assets/en-solpump-pump-bundle-06-tip-and-fee.png" alt="Costi della sezione di emissione e guida in pagina"><figcaption><p>Costi nella sezione di emissione e, nella guida "Come comprare in bundle su pump.fun" della stessa pagina, limite di indirizzi e commissioni di servizio</p></figcaption></figure>

## Risultato e cose da sapere

* Creazione e acquisti vengono inviati come un unico Jito Bundle: o passa tutto o non passa niente. La guida precisa che, se il bundle non arriva on-chain, creazione, acquisti, commissioni di servizio e mancia non vengono addebitati.
* Salva l'indirizzo del contratto del token dal risultato: puoi verificarlo su Solscan o su Pump.fun.
* I metadati rinunciati o fissati (nome, simbolo e così via) dopo la creazione sono difficili da cambiare: ricontrolla prima di inviare.
* "Modalità caos", "Premi per i possessori" e "Apri e migra comprando" cambiano costi e requisiti del primo acquisto: leggi le note in pagina prima di attivarle.

## Domande frequenti

### D: Gli altri portafogli comprano insieme?

**R:** Sì. Creazione del token, primo acquisto del portafoglio creatore, commissione di servizio e mancia viaggiano nello stesso bundle; gli ordini dei portafogli importati partono subito dopo, in gruppo. La pagina spiega che il bundle viene inviato contemporaneamente a più Jito block engine.

### D: Quanti indirizzi posso portare in un'apertura?

**R:** Il modulo di emissione dice "massimo 12 indirizzi". La guida della stessa pagina dice Pump massimo 16 indirizzi importati e LetsBonk 12. Vale quanto vedi in pagina mentre operi: non superare quel limite.

### D: Come si calcola la commissione di servizio e chi la paga?

**R:** La sezione di emissione indica 0.02 SOL per indirizzo, pagati dal portafoglio creatore. Le FAQ della stessa pagina riportano anche VIP 0.001; con "Apri e migra comprando" attivo si passa a 0.1 SOL a forfait; la generazione anticipata del contratto costa altri 0.08 SOL.

### D: Cos'è la "Quantità d'acquisto" in creazione?

**R:** È l'importo del primo acquisto del portafoglio creatore. Il saldo di quel portafoglio deve coprire primo acquisto, commissione di servizio, mancia Jito e commissioni di rete.

### D: Se il bundle fallisce mi addebitano qualcosa?

**R:** Secondo la guida in pagina il bundle è atomico: se non arriva on-chain, creazione, acquisti, commissione di servizio e mancia non vengono addebitati.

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
