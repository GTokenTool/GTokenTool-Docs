# Emissione Tron con un clic

Lo strumento di emissione Tron di GTokenTool serve a creare token TRC-20 standard o TRC-20 con imposta su TRON: compili nome, simbolo, decimali, supply totale e indirizzo amministratore, poi firmi il deploy dal portafoglio. Nessun codice da scrivere.

Il costo di deploy è fisso: **500 TRX**. L'energia necessaria all'emissione viene noleggiata automaticamente al prezzo di mercato nel momento in cui clicchi, senza bisogno di staking anticipato: un token standard richiede circa **720.000** di energia, uno con imposta circa **950.000**, e la pagina mostra il totale previsto con la quotazione in tempo reale.

## Video tutorial

{% embed url="https://youtu.be/MRlMsS9LBxg" %}

## Preparativi

1. TronLink, o un qualsiasi portafoglio browser che inietti l'oggetto di TRON.
2. Abbastanza TRX: 500 TRX di commissione + noleggio energia + un po' di banda; fa fede la quotazione in pagina.
3. Nome, simbolo, decimali e supply totale già decisi; i decimali vanno da 0 a 18 (interi), default 6.
4. Rete "Mainnet". Per prendere confidenza puoi passare alla testnet, ma i token emessi lì non hanno valore e non stanno nello stesso registro della mainnet.

## Procedura

### 1. Apri la pagina di emissione e collega il portafoglio

Apri la pagina: [https://tron.gtokentool.com/createToken](https://tron.gtokentool.com/createToken)

Controlla prima che in alto a destra la rete sia "Mainnet", poi clicca "Collega portafoglio", scegli TronLink nella finestra e autorizza. Il pannello "Piano energia" in alto mostra energia e banda dell'indirizzo attuale: se non hai energia non serve fare staking, al clic su "Avvia creazione" la parte mancante viene noleggiata al prezzo di mercato.

<figure><img src="../.gitbook/assets/en-tron2-create-connect.png" alt="Collegamento del portafoglio"><figcaption><p>In alto a destra controlla la rete e collega il portafoglio</p></figcaption></figure>

### 2. Scegli il tipo di token

La pagina offre due contratti TRC-20:

* **Token standard**: un TRC-20 normale, i trasferimenti non hanno tasse, il deploy richiede circa 720.000 di energia.
* **Token con imposta**: ogni trasferimento trattiene una commissione di mercato e una di burn, entrambe impostate al deploy (0–100 ciascuna) e non modificabili dopo; la parte di burn va a `0xdead`. Il deploy richiede circa 950.000 di energia.

Se ti serve un token normale, scegli quello standard.

<figure><img src="../.gitbook/assets/en-tron2-create-type.png" alt="Scelta del tipo di token"><figcaption><p>Scegli token standard o token con imposta</p></figcaption></figure>

### 3. Compila i dati del token

* **Nome completo**: il nome esteso, per esempio `GToken`.
* **Simbolo**: quello che mostrano portafogli e siti di quotazione, per esempio `GT`.
* **Decimali**: numero intero da 0 a 18, default 6.
* **Supply totale**: viene coniata per intero all'indirizzo amministratore al momento del deploy; il contratto non ha una funzione di mint, quindi la supply non cambia più.
* **Indirizzo amministratore**: l'indirizzo che possiederà i token, di solito quello collegato. Diventa l'owner del contratto, con i soli permessi di trasferimento (transferOwnership) e rinuncia (renounceOwnership): non ci sono funzioni di pausa, blacklist o modifica delle imposte.

<figure><img src="../.gitbook/assets/en-tron2-create-fields.png" alt="Compilazione dei dati del token"><figcaption><p>Compila i dati del token</p></figcaption></figure>

### 4. Controlla i costi e crea

In fondo al modulo vedi in tempo reale il costo del deploy:

* **Costo di deploy**: 500 TRX fissi, incassati dal contratto della piattaforma.
* **Noleggio energia**: l'energia necessaria viene noleggiata al prezzo di mercato in tempo reale, a partire da circa 63 TRX per un token standard e di più per uno con imposta; fa fede la quotazione in pagina.
* **Banda**: va tenuto da parte un po' di TRX per la banda bruciata.

Verifica che il totale "Stima necessaria" stia dentro il saldo, clicca "Avvia creazione" e controlla e conferma la transazione nella finestra di TronLink. A conferma on-chain la pagina mostra l'indirizzo del contratto del nuovo token e il codice sorgente usato per il deploy.

<figure><img src="../.gitbook/assets/en-tron2-create-fee.png" alt="Controllo dei costi e creazione"><figcaption><p>Controlla i costi e clicca "Avvia creazione"</p></figcaption></figure>

### 5. Se ti serve il codice aperto (facoltativo)

La pagina fornisce il codice Solidity usato per il deploy (Solidity v0.8.6, ottimizzatore attivo, 200 run, licenza MIT). Inviandolo alla verifica di TronScan il contratto risulta open source; i passaggi sono nella guida "Codice sorgente aperto del token".

{% hint style="info" %}
Il prezzo del noleggio energia cambia con il mercato: prima di inviare fai fede sul totale "Stima necessaria" mostrato in pagina.
{% endhint %}

## Risultato e cose da sapere

* Se la pagina mostra l'indirizzo del contratto e lo trovi su [TronScan](https://tronscan.org), il deploy è andato a buon fine.
* La supply viene coniata tutta al deploy e dopo non si può coniare altro.
* Nei token con imposta, commissione di mercato e di burn si fissano al deploy e non cambiano più; la parte di burn va a `0xdead`.
* L'owner ha solo i permessi di trasferimento e rinuncia: nessuna pausa, blacklist o modifica delle aliquote.
* Testnet e mainnet sono due chain separate: i token emessi in testnet non compaiono sulla mainnet.

## Domande frequenti

### D: Serve fare staking di energia prima di emettere?

**R:** No. Al clic su "Avvia creazione" l'energia mancante viene noleggiata al prezzo di mercato: nel portafoglio basta avere TRX sufficienti per commissione, noleggio e banda.

### D: Quanti TRX servono in totale?

**R:** 500 TRX fissi di commissione, più noleggio energia e un po' di banda. La pagina mostra il totale "Stima necessaria": non c'è una soglia fissa di TRX.

### D: Dopo il deploy posso coniare altri token?

**R:** No. Sia il token standard sia quello con imposta coniano tutta la supply nel costruttore e il contratto non ha una funzione mint.

### D: Come scelgo tra token standard e con imposta?

**R:** Se non ti serve una tassa sui trasferimenti scegli lo standard. Se vuoi trattenere commissione di mercato e burn a ogni trasferimento scegli quello con imposta: le due aliquote si impostano al deploy e non si cambiano più.

### D: Come rendo il contratto open source su TronScan?

**R:** Invia alla verifica di TronScan il codice Solidity fornito in pagina (v0.8.6, ottimizzatore 200 run, licenza MIT): superata la verifica il contratto risulta open source.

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
