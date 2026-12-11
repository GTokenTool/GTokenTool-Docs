---
description: "Crea una tornata IDO: tempi, importi, cambio e fino a 8 livelli di bonus referral, più il template del sito del progetto."
---

# Creare IDO

L'IDO è il modo con cui un progetto apre on-chain la sottoscrizione dei token: gli utenti cambiano la moneta indicata in token del progetto a un cambio fisso, i fondi raccolti entrano in tempo reale all'indirizzo di incasso che indichi e, dopo la sottoscrizione, i token si ritirano dalla pagina dell'IDO.

Alla creazione si impostano tempi, importi, cambio e bonus referral; nome del progetto, logo, banner, link social e token del progetto si completano dopo nella console. La piattaforma trattiene il 2% sui fondi raccolti.



## Preparativi

1. Un portafoglio EVM ([Come installare il portafoglio MetaMask](https://docs.gtokentool.com/fu-zhu-xin-xi/metamask-installation)), con moneta nativa per la commissione di deploy e il gas.
2. Decidi con quale moneta partecipano gli utenti (BNB o un ERC-20).
3. Se attivi i bonus referral e scegli di pagarli in token del progetto, prepara i token e trasferiscili in anticipo nella console.
4. Materiali del progetto: nome, logo, banner, link al sito e ai social. Puoi aggiungerli nella console dopo la creazione.
5. Facoltativo: un dominio tuo, da usare se vuoi presentare il progetto come sito ufficiale. Non serve per creare l'IDO.

## Passaggi

### 1. Connetti il portafoglio e scegli la rete

Apri [https://www.gtokentool.com/idov2?chainId=56](https://www.gtokentool.com/idov2?chainId=56), connetti il portafoglio e scegli la rete. Commissione di deploy e commissione di piattaforma sono mostrate in base alla rete corrente.

<figure><img src="../.gitbook/assets/en-mx-ido-form.png" alt=""><figcaption><p>Compila i parametri dell'IDO</p></figcaption></figure>

### 2. Imposta inizio e fine

<figure><img src="../.gitbook/assets/en-mx2-ido-1.png" alt=""><figcaption><p>Imposta inizio e fine della sottoscrizione</p></figcaption></figure>

* **Inizio**: gli utenti possono sottoscrivere solo da quel momento.
* **Fine**: deve essere successivo all'inizio.

Dopo la creazione entrambi si possono modificare dalla console.

### 3. Scegli con cosa pagano gli utenti e a che cambio

<figure><img src="../.gitbook/assets/en-mx-ido-form.png" alt=""><figcaption><p>Scegli la moneta di pagamento e il cambio</p></figcaption></figure>

* **Moneta di pagamento (raccolta)**: decide cosa usano gli utenti per comprare; puoi scegliere BNB oppure inserire qualsiasi indirizzo ERC-20. Non è il token del progetto che poi ricevono.
* **Acquisto minimo / massimo**: il minimo e il massimo per singolo indirizzo. Vuoto significa nessun limite.
* **Cambio**: quanti token del progetto dà 1 moneta di partecipazione; per esempio `10000` significa 1 BNB = 10.000 token del progetto. Il cambio non si modifica dopo la creazione.
* **Indirizzo di incasso**: la moneta versata dagli utenti arriva qui in tempo reale.

### 4. Imposta i bonus referral (facoltativo)

Attivando «Bonus referral» puoi configurare fino a **8 livelli**: ogni livello restituisce all'invitante di quel livello una percentuale dell'importo sottoscritto, fino al 100% per livello.

Il pagamento è una delle due opzioni:

* **Nella moneta di pagamento, subito**: il bonus va all'invitante nella moneta di partecipazione al momento della sottoscrizione, con accredito immediato.
* **In token del progetto**: il bonus viene convertito in token del progetto e ritirato insieme alla quota dell'utente. Per questa opzione devi prima collegare il token del progetto nella console e pre-caricarlo.

<figure><img src="../.gitbook/assets/en-mx-ido-referral.png" alt=""><figcaption><p>Imposta i livelli dei bonus referral</p></figcaption></figure>

### 5. Indirizzo vanity (facoltativo)

In «Indirizzo vanity» inserisci un suffisso esadecimale e tocca `Avvia scansione`: la pagina cerca in background un indirizzo di contratto che finisca con quei caratteri. Puoi anche creare senza scansionare: verrà usato un indirizzo generato dal timestamp.

### 6. Scegli il template del sito del progetto

<figure><img src="../.gitbook/assets/en-mx2-ido-2.png" alt=""><figcaption><p>Scegli il template del sito del progetto</p></figcaption></figure>

Alla creazione puoi scegliere un template per questa tornata IDO; la console poi usa lo stesso:

* **#1 Classico a colonna singola**: nero pieno, minimal.
* **#2 Console deep space**: nero e oro, poster a sinistra e console d'acquisto a destra.
* **#3 Aurora**: gradienti deep space e glassmorphism.
* **#4 Ordine silenzioso**: carta di riso, atmosfera zen, poster a tutta pagina e scheda di sottoscrizione a destra.
* **#5 Orizzonte**: carta color crema, schermata che si apre allo scroll e pannello di sottoscrizione a destra.

<figure><img src="../.gitbook/assets/en-mx-ido-templates.png" alt=""><figcaption><p>Scegli il template del sito del progetto</p></figcaption></figure>

### 7. Controlla i costi e crea

In fondo alla pagina vedi la commissione di deploy e «2% di commissione di piattaforma sui fondi raccolti». Controllati i parametri, tocca `Conferma creazione IDO` e paga commissione di deploy e gas dal portafoglio.

A creazione completata la pagina assegna a questa tornata IDO un dominio temporaneo: puoi aprirlo subito per vedere il sito del progetto.

<figure><img src="../.gitbook/assets/en-mx2-ido-submit.png" alt=""><figcaption><p>Controlla i costi e crea l'IDO</p></figcaption></figure>

## Risultati e cose da sapere

Entra in [I miei IDO](https://www.gtokentool.com/idov2/list?chainId=56), seleziona questa tornata e apri la console: da qui puoi continuare con:

* **Completare i dati del progetto**: nome, descrizione, logo, banner, sito, Telegram, Twitter e così via, che compaiono sul sito del progetto.
* **Cambiare tempi e importi**: inizio/fine, acquisto minimo/massimo per indirizzo e indirizzo di incasso si possono ancora ritoccare.
* **Collegare il token del progetto e pre-caricarlo**: imposti l'indirizzo del token che gli utenti ritireranno e lo depositi nel montepremi; puoi anche decidere se il ritiro è immediato.
* **Attivare gli interruttori**: acquisti ripetuti, modalità airdrop (bonus referral anche senza partecipare all'IDO), mostra totale raccolto, importo del private sale virtuale e così via.
* **Modificare i bonus referral**: i livelli si possono ancora ritoccare.
* **Collegare un dominio tuo**: compra il dominio dal registrar e configura la risoluzione come indicato nella console; dopo il collegamento il sito del progetto si apre sul tuo dominio. Se non sai configurarla, chiedi supporto all'amministratore.

## Domande frequenti

### D: I soldi versati dagli utenti passano prima dalla piattaforma?

**R:** No. Al momento del pagamento i fondi vanno in tempo reale all'indirizzo di incasso che hai indicato; la piattaforma trattiene il 2% sui fondi raccolti.

### D: Posso cambiare il cambio dopo la creazione?

**R:** No. Il cambio si fissa alla creazione: per cambiarlo serve una nuova tornata IDO. Tempi, importi e indirizzo di incasso si possono invece modificare dalla console.

### D: Quando ricevono i token del progetto gli utenti?

**R:** Prima devi collegare il token del progetto nella console e pre-caricarlo nel montepremi, poi la distribuzione segue l'impostazione sul ritiro immediato. Senza collegamento o con montepremi insufficiente gli utenti non possono ritirare.

### D: Quanti livelli di referral ci sono? In cosa si pagano?

**R:** Fino a 8. Puoi pagarli subito nella moneta di pagamento oppure convertirli in token del progetto e distribuirli al momento del ritiro.

### D: Posso cambiare il dominio dell'IDO?

**R:** Sì. Alla creazione ricevi un dominio temporaneo; collegando il tuo, il sito del progetto si apre sul tuo dominio. Il dominio va comprato e configurato dal registrar.

### D: Perché la creazione dell'IDO fallisce?

**R:** Cause comuni: fine precedente all'inizio, indirizzo della moneta di partecipazione illeggibile, formato di cambio o importo errato, indirizzo di incasso errato oppure moneta nativa insufficiente per le commissioni. La pagina elenca il motivo prima dell'invio.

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
