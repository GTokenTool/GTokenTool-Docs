---
description: Creare un token su Four.meme e fare il primo acquisto da più portafogli nello stesso blocco. Logo, imposte personalizzate e importi di acquisto separati per ogni portafoglio.
---

# Creare su FOUR e comprare in bundle

**L'area Four di GTokenTool** impacchetta "creazione del token su Four.meme" e "primo acquisto da più portafogli" in un unico batch: la transazione di creazione e gli acquisti dei portafogli finiscono per quanto possibile nello stesso blocco, riducendo la finestra di front-running tra creazione e primi acquisti.

Tutto il processo **non richiede la connessione di un portafoglio browser**: pagamenti e creazione passano dai portafogli che importi o generi in pagina, e le chiavi private firmano solo in locale.

## Video tutorial

{% embed url="https://youtu.be/Z6dwlMSAwb0?si=6PkKVAq0GoyS4xI9" %}

## Preparativi

1. Un computer o uno smartphone.
2. Un portafoglio BSC ([come installare MetaMask](../fu-zhu-xin-xi/metamask-installation.md)).
3. Diversi indirizzi di portafoglio **nuovi**: almeno 1 (crea e paga); se vuoi che più portafogli facciano il primo acquisto, preparane altri.
4. BNB sufficiente sul primo portafoglio: commissione di servizio + costo di creazione + gas; gli altri tengono a parte circa 0,001 BNB di gas ciascuno.
5. L'importo di acquisto di ogni portafoglio (in BNB o nella moneta di base scelta).

{% hint style="info" %}
Nomi, indirizzi e saldi dei token negli screenshot sono solo esempi: quando operi usa i tuoi token e i tuoi portafogli.
{% endhint %}

## Passaggi

### 1. Apri l'area Four e controlla la rete

Vai su `https://www.gtokentool.com/bundle` e verifica che in alto a destra la rete sia **BNB Chain**.

L'area Four funziona solo sulla mainnet di BNB Chain; se in cima compare l'avviso "solo BNB Chain", cambia prima rete.

<figure><img src="../.gitbook/assets/en-kunbang-four-create-01.png" alt=""><figcaption><p>Area Four: crea il token su Four.meme e fai il primo acquisto da più portafogli nello stesso blocco</p></figcaption></figure>

### 2. Compila i dati del token e carica il logo

In "Dati del token" compila:

* **Logo URL**: incolla il link dell'immagine su `static.four.meme` ottenuto dopo l'upload su Four.meme, vedi [caricare il logo su FOURMEME](fourmeme-upload-logo.md). Sono accettati JPG / PNG / GIF / SVG, meglio sotto 1 MB.
* **Nome del token**: per esempio `Token demo area Four`.
* **Simbolo del token**: per esempio `FOURDEMO`.
* **Descrizione**: una frase che presenta il token.
* **Sito / X / Telegram**: facoltativi, se li compili finiscono nei parametri di creazione.

<figure><img src="../.gitbook/assets/en-kunbang-four-create-02.png" alt=""><figcaption><p>Compila i dati del token e carica il logo; i link social sono facoltativi</p></figcaption></figure>

### 3. Scegli la moneta di base

"Moneta di base" è **BNB** per impostazione predefinita, così compri direttamente in BNB; dal menu puoi anche scegliere USDT, USD1, BUSD, U, DOGE, FIST oppure incollare l'indirizzo del contratto del token.

A destra compaiono il totale della raccolta, l'importo della prima fascia e la scaletta dei prezzi di quel pool; ogni pool ha parametri diversi, fai riferimento a quanto mostrato in pagina.

<figure><img src="../.gitbook/assets/en-kunbang-four-create-03.png" alt=""><figcaption><p>Scegli la moneta di base: a destra vedi totale della raccolta e scaletta dei prezzi</p></figcaption></figure>

### 4. Imposta le imposte (facoltativo)

Senza imposte il token è standard e compravendite non vengono tassate. Se ti serve un token con imposte spunta "Abilita imposte" e compila:

* **Imposta di acquisto / imposta di vendita**: 1%–10%.
* **Destinazione delle imposte**: portafoglio (marketing/donazioni), burn, dividendi, rientro in liquidità, quattro voci che **devono sommare esattamente 100%**.
* **Indirizzo che riceve la quota del portafoglio**: obbligatorio se la quota del portafoglio non è 0.
* **Possesso minimo per i dividendi**: serve superare questa quantità per ricevere dividendi, minimo 10.000 token.

La pagina mostra in tempo reale "Totale attuale x%": puoi inviare solo quando è 100%.

<figure><img src="../.gitbook/assets/en-kunbang-four-create-04.png" alt=""><figcaption><p>Con le imposte attive le quattro voci devono sommare 100%</p></figcaption></figure>

### 5. Importa o genera i portafogli

In "Portafogli in blocco" clicca "Genera portafogli" o "Importa portafogli":

* **Genera portafogli**: indica quanti ne servono e clicca "Genera": i portafogli vengono salvati cifrati nel browser del tuo computer; esporta subito le chiavi private come backup.
* **Importa portafogli**: incolla una chiave privata per riga.

Da tenere presente:

* usa **indirizzi nuovi** per tutti i portafogli;
* il primo portafoglio crea il token e paga tutte le commissioni di servizio, quindi deve avere saldo sufficiente;
* lascia circa 0,001 BNB di gas per l'acquisto su ogni portafoglio;
* le chiavi private firmano solo in locale, non vengono caricate né salvate su disco; dopo l'uso meglio cambiare portafogli.

<figure><img src="../.gitbook/assets/en-kunbang-four-create-05a.png" alt=""><figcaption><p>Gestione portafogli: importa le chiavi private o genera portafogli nuovi</p></figcaption></figure>

### 6. Imposta l'importo di acquisto di ogni portafoglio

Compila riga per riga la colonna "Importo di acquisto (BNB)". Se l'importo è uguale per tutti puoi usare "Importo unico" + "Applica a tutti"; per comprare tutto il saldo clicca "Massimo" sulla riga.

La pagina somma "Totale acquisti" e commissioni. Con 3 portafogli, per esempio, partiranno **5 transazioni**: creazione + commissione di servizio + 3 acquisti.

<figure><img src="../.gitbook/assets/en-kunbang-four-create-05.png" alt=""><figcaption><p>Genera 3 portafogli e compila gli importi di acquisto riga per riga</p></figcaption></figure>

### 7. Clicca "Crea e compra subito"

Controllati commissioni e totale acquisti, clicca "Crea e compra subito". La pagina esegue in ordine:

1. firma e login sull'API di Four;
2. upload del logo (se hai scelto un'immagine locale);
3. preparazione dei parametri di creazione;
4. calcolo dell'indirizzo del token che verrà creato;
5. simulazione dell'intero bundle: se una sola operazione non passa si ferma, senza spendere;
6. firma in locale e invio delle transazioni.

A operazione riuscita sotto compare **l'indirizzo del contratto del token** creato: puoi copiarlo oppure cliccare "Vai al bot capitalizzazione" per continuare con quell'indirizzo.

<figure><img src="../.gitbook/assets/en-kunbang-four-create-06.png" alt=""><figcaption><p>Controlla commissioni e totale acquisti, poi clicca crea e compra subito</p></figcaption></figure>

<figure><img src="../.gitbook/assets/en-bz-four-create-created.png" alt=""><figcaption><p>Creazione riuscita: indirizzo del token e passaggi completati</p></figcaption></figure>

## Risultati e cose da sapere

* Creazione, commissione di servizio e primi acquisti finiscono per quanto possibile nello stesso blocco; di solito la conferma arriva in 1–2 minuti, ma il prezzo più basso non è garantito.
* La commissione di servizio è a scaglioni per indirizzo: fino a 10 indirizzi 0,03 BNB per indirizzo, oltre 10 indirizzi 0,005 BNB per indirizzo, pagata dal primo portafoglio per tutti; costo di creazione, importi di acquisto e gas dei singoli portafogli sono a parte.
* Se una sola operazione della simulazione non passa ci si ferma senza spendere; a creazione riuscita salva l'indirizzo del contratto mostrato in pagina.
* Le quattro voci delle imposte devono sommare 100% e dopo la creazione è difficile cambiarle: ricontrolla prima di inviare.
* Le chiavi private firmano solo in locale: usa portafogli nuovi e cambiali subito dopo la creazione.

## Domande frequenti

### D: Quanto costa questa funzione?

**R:** A scaglioni: fino a 10 indirizzi **0,03 BNB per indirizzo**, oltre 10 indirizzi **0,005 BNB per indirizzo**, pagata dal primo portafoglio per tutti. Costo di creazione, importi di acquisto e gas dei singoli portafogli sono a parte.

### D: Quanti BNB servono?

**R:** Il primo portafoglio deve coprire "tutte le commissioni di servizio + costo di creazione + il proprio importo di acquisto + gas"; gli altri devono avere "importo di acquisto + circa 0,001 BNB di gas" ciascuno. In pagina trovi "Totale commissioni" e "Totale acquisti" per il controllo.

### D: Perché compare "simulazione fallita"?

**R:** Di solito perché un portafoglio non ha abbastanza BNB, la moneta di base non basta oppure la ripartizione delle imposte non somma 100%. La pagina indica quale operazione non è passata; completa quello che manca e riprova, la simulazione non costa nulla.

### D: Dove vedo il token dopo la creazione?

**R:** La pagina mostra l'indirizzo del contratto: puoi copiarlo su Four.meme o su un block explorer. Quando la curva di Four.meme arriva al 100% il token migra su PancakeSwap; per le regole esatte fai riferimento a Four.meme.

### D: Meglio token standard o con imposte?

**R:** Se non ti servono imposte di transazione lascia "Abilita imposte" non spuntato; attivale se vuoi marketing, dividendi, burn o rientro in liquidità. Le quattro voci devono comunque sommare 100%.

### D: Le chiavi private sono al sicuro?

**R:** Le chiavi private firmano solo nel browser, in locale, e non vengono caricate su nessun server. Usa portafogli nuovi dedicati e cambiali subito dopo la creazione, senza operare su portafogli dove tieni asset a lungo termine.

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
