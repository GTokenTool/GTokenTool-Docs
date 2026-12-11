---
description: Creare un token su Flap e fare il primo acquisto da più portafogli nello stesso blocco, con scelta tra solo mercato interno e lancio diretto sul mercato esterno, token standard o con imposte, Vault e indirizzi vanity.
---

# Creare su Flap e comprare in bundle

**Il mercato interno Flap di GTokenTool** impacchetta "creazione del token Flap" e "acquisto nel mercato interno da più portafogli" in un unico batch, con creazione e acquisti per quanto possibile nello stesso blocco. La pagina offre due modalità di lancio:

* **Solo mercato interno**: creazione e acquisti nel mercato interno nello stesso blocco, senza passare al mercato esterno.
* **Crea e lancia subito sul mercato esterno**: dopo aver riempito il mercato interno, si continua con il primo acquisto su PancakeSwap (servono almeno 3 portafogli).

Tutta la procedura **non richiede la connessione di un portafoglio browser**: pagamenti e creazione passano dai portafogli che importi o generi in pagina, e le chiavi private firmano solo in locale.

## Video tutorial

{% embed url="https://youtu.be/_ojrVjQIZ9g" %}

## Preparativi

1. Un computer o uno smartphone.
2. Un portafoglio BSC ([come installare MetaMask](../fu-zhu-xin-xi/metamask-installation.md)).
3. Diversi indirizzi di portafoglio **nuovi**: il primo crea e paga; per il solo mercato interno ne basta 1, per il lancio diretto sul mercato esterno ne servono almeno 3 (1 crea, 1 per il mercato interno, 1 per il mercato esterno).
4. BNB sufficiente sul primo portafoglio: commissione di servizio + costo di creazione + gas; gli altri tengono a parte circa 0,001 BNB di gas ciascuno.
5. L'importo di acquisto di ogni portafoglio.

{% hint style="info" %}
Nomi, indirizzi e saldi dei token negli screenshot sono solo esempi: quando operi usa i tuoi token e i tuoi portafogli.
{% endhint %}

## Passaggi

### 1. Apri il mercato interno Flap e scegli la modalità di lancio

Vai su `https://www.gtokentool.com/flap` e verifica che in alto a destra la rete sia **BNB Chain**.

In "Modalità di lancio" scegli:

* **Solo mercato interno**: solo creazione + acquisti nel mercato interno, senza passare al mercato esterno;
* **Crea e lancia subito sul mercato esterno**: dopo aver riempito il mercato interno si continua con il primo acquisto su PancakeSwap, servono almeno 3 portafogli (1 crea, 1 per il mercato interno, 1 per il mercato esterno).

<figure><img src="../.gitbook/assets/en-bz-flap-page-top.png" alt=""><figcaption><p>Mercato interno Flap: prima controlla la rete, poi scegli la modalità di lancio</p></figcaption></figure>

<figure><img src="../.gitbook/assets/en-bz-flap-launch-mode.png" alt=""><figcaption><p>Modalità di lancio: solo mercato interno / crea e lancia subito sul mercato esterno</p></figcaption></figure>

### 2. Prepara i portafogli

In "Portafogli in blocco" clicca "Genera portafogli" o "Importa portafogli":

* **Genera portafogli**: indica quanti ne servono e clicca "Genera": vengono salvati cifrati nel browser del tuo computer; esporta subito le chiavi private come backup.
* **Importa portafogli**: incolla una chiave privata per riga.

Il primo portafoglio crea il token e paga tutte le commissioni di servizio; lascia circa 0,001 BNB di gas per portafoglio. Fatto, clicca "Avanti".

<figure><img src="../.gitbook/assets/en-bz-flap-wallets-step.png" alt=""><figcaption><p>01 Preparazione portafogli: genera o importa, il primo crea e paga</p></figcaption></figure>

### 3. Compila i dati del token

In "Dati del token" compila:

* **Logo / URL del media**: carica un'immagine o incolla un link; sono accettati JPG / PNG / GIF / SVG e simili, meglio sotto 1 MB.
* **Nome del token / simbolo / descrizione**.
* **Moneta di base**: BNB (moneta nativa) per impostazione predefinita; puoi anche scegliere una delle valute o dei token azionari elencati in pagina, oppure incollare l'indirizzo del contratto.
* **Sito / X / Telegram**: facoltativi.

Compilati i campi, "Avanti" diventa cliccabile; se manca l'immagine o il nome, la procedura guidata lo segnala in cima.

<figure><img src="../.gitbook/assets/en-bz-flap-token-details.png" alt=""><figcaption><p>02 Dati del token: logo, nome, simbolo, descrizione, moneta di base e link social</p></figcaption></figure>

### 4. Imposta le imposte (facoltativo)

Se non ti servono imposte di transazione puoi saltare. Per un token con imposte spunta "Abilita imposte" e compila:

* **Imposta di acquisto / imposta di vendita**: 1%–10%;
* **Periodo di protezione anti "mining, withdraw, sell"**: 0–365 giorni, 0 significa disattivato;
* **Ripartizione delle imposte**: quota portafoglio, burn, dividendi, liquidità, quattro voci che **devono sommare esattamente 100%**;
* **Portafoglio che riceve**: obbligatorio se la quota del portafoglio non è 0;
* **Possesso minimo per i dividendi**: 10.000 token per impostazione predefinita;
* **Valuta dei dividendi**: la stessa della raccolta, il token stesso o un token personalizzato.

La pagina mostra in tempo reale "Totale attuale x%": si prosegue solo a 100%.

<figure><img src="../.gitbook/assets/en-bz-flap-tax-allocation.png" alt=""><figcaption><p>Le quattro voci della ripartizione devono sommare 100%</p></figcaption></figure>

### 5. Attiva il Vault (facoltativo)

Se devi configurare le imposte secondo le regole di un Vault, spunta "Vault" sotto "Mostra altre impostazioni". Il Vault richiede prima le imposte attive e una moneta di base BNB.

Ordine delle operazioni: scegli la factory del Vault (o incolla l'indirizzo) → clicca "Leggi i parametri del Vault" → compila i campi richiesti → prosegui. Se non ti serve il Vault, lascia la casella non spuntata.

<figure><img src="../.gitbook/assets/en-bz-flap-vault.png" alt=""><figcaption><p>Il Vault è una funzione facoltativa: richiede imposte attive e moneta di base BNB</p></figcaption></figure>

### 6. Imposta gli acquisti

In "Imposta gli acquisti" la pagina divide i portafogli in due gruppi, mercato interno e mercato esterno (con "Solo mercato interno" c'è solo il primo):

* ogni portafoglio che partecipa deve avere un **importo di acquisto maggiore di 0**;
* se l'importo è uguale per tutti puoi usare "Importo unico" + "Applica a tutti";
* per comprare tutto il saldo clicca "Massimo su tutti secondo il saldo";
* sui token standard c'è un **limite di possesso per portafoglio (circa il 2% dell'offerta)**: se vuoi riempire il mercato interno in un colpo solo la pagina indica quanti portafogli mancano e può generarli da sola;
* i token con imposte non hanno limite per portafoglio: l'ultima operazione riempie il mercato interno.

Il primo portafoglio crea e paga tutte le commissioni di servizio e può partecipare anche agli acquisti; gli altri si distribuiscono in ordine tra mercato interno ed esterno.

<figure><img src="../.gitbook/assets/en-bz-flap-buy-settings.png" alt=""><figcaption><p>03 Imposta gli acquisti: importi riga per riga, la pagina somma le commissioni</p></figcaption></figure>

### 7. Controlla e crea

In "Controlla e crea" clicca prima **Controlla la configurazione**:

* il controllo genera gli indirizzi vanity della creazione (suffisso 7777 per i token con imposte, 8888 per quelli standard, calcolati automaticamente dallo strumento);
* simula ogni transazione del bundle: **se il controllo passa non viene inviata nulla e non viene addebitato nulla**;
* solo dopo un controllo riuscito "Conferma la creazione" diventa cliccabile.

Dopo **Conferma la creazione** la pagina firma in locale e invia: commissione di servizio, creazione del token e acquisti dei portafogli entrano nello stesso bundle. A operazione riuscita compaiono "x transazioni inviate" e l'indirizzo del contratto del token creato.

<figure><img src="../.gitbook/assets/en-bz-flap-review-create.png" alt=""><figcaption><p>04 Controlla e crea: prima il controllo della configurazione, poi la conferma</p></figcaption></figure>

<figure><img src="../.gitbook/assets/en-bz-flap-check-passed.png" alt=""><figcaption><p>Controllo superato: nessuna transazione inviata e nessun addebito</p></figcaption></figure>

<figure><img src="../.gitbook/assets/en-bz-flap-created.png" alt=""><figcaption><p>Creazione riuscita: indirizzo del token e passaggi completati</p></figcaption></figure>

## Risultati e cose da sapere

* "Solo mercato interno" fa creazione + acquisti nel mercato interno; "Crea e lancia subito sul mercato esterno" prosegue con il primo acquisto su PancakeSwap e richiede almeno 3 portafogli.
* Sui token standard ogni portafoglio può tenere circa il 2% dell'offerta, quindi per riempire il mercato interno servono più portafogli; i token con imposte non hanno questo limite.
* I suffissi vanity sono generati automaticamente: 7777 per i token con imposte, 8888 per quelli standard; il controllo della configurazione calcola e simula soltanto, senza inviare transazioni né addebitare nulla.
* La commissione di servizio è fino a 10 indirizzi 0,03 BNB per indirizzo, oltre 10 indirizzi 0,005 BNB per indirizzo, pagata dal primo portafoglio; gas e importi di acquisto sono a parte.
* Le chiavi private firmano solo in locale: usa portafogli nuovi e cambiali subito dopo la creazione.

## Domande frequenti

### D: Quale modalità di lancio scelgo?

**R:** Se vuoi creare e fare il primo acquisto solo nel mercato interno scegli "Solo mercato interno"; se vuoi che, riempito il mercato interno, il token abbia subito un primo acquisto su PancakeSwap scegli "Crea e lancia subito sul mercato esterno" e prepara almeno 3 portafogli.

### D: Perché con un token standard compare "mancano ancora N portafogli"?

**R:** Ogni portafoglio può tenere circa il 2% dell'offerta. Per riempire il mercato interno in un colpo solo servono abbastanza portafogli; la pagina dice quanti ne mancano e può generarli. I token con imposte non hanno questo limite per portafoglio.

### D: Quanto costa questa funzione?

**R:** A scaglioni: fino a 10 indirizzi **0,03 BNB per indirizzo**, oltre 10 indirizzi **0,005 BNB per indirizzo**, pagata dal primo portafoglio per tutti. Costo di creazione, importi di acquisto e gas dei singoli portafogli sono a parte.

### D: "Controlla la configurazione" costa qualcosa?

**R:** No. Il controllo calcola solo gli indirizzi vanity e simula il bundle, senza inviare transazioni né addebitare nulla; solo dopo un controllo riuscito "Conferma la creazione" invia davvero.

### D: Cos'è un indirizzo vanity?

**R:** Flap richiede che l'indirizzo del token creato abbia un suffisso fisso: 7777 per i token con imposte, 8888 per quelli standard. Lo strumento lo trova da solo durante "Controlla la configurazione", calcolando il salt: non devi fare nulla a mano.

### D: Il Vault è obbligatorio?

**R:** No. È una funzione avanzata che configura le imposte secondo le regole del Vault scelto e richiede prima le imposte attive e una moneta di base BNB; per una distribuzione normale lascia la casella non spuntata.

### D: Le chiavi private sono al sicuro?

**R:** Le chiavi private firmano solo nel browser, in locale, e non vengono caricate su nessun server. Usa portafogli nuovi dedicati e cambiali subito dopo la creazione.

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
