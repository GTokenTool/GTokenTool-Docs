# Invio in blocco Tron

Lo strumento di invio in blocco di GTokenTool manda TRX o token TRC-20 da **un portafoglio** a molti indirizzi: incolli o carichi indirizzi e importi, ricontrolli e con una firma parte tutto a lotti. È pensato per airdrop, distribuzione di premi e trasferimenti verso più indirizzi.

La commissione di servizio è di **30 TRX per lotto**, ogni lotto arriva a **200** indirizzi e non si paga per indirizzo; l'energia di rete è a parte. TRX e qualsiasi token TRC-20 seguono lo stesso flusso.

## Video tutorial

{% embed url="https://youtu.be/DQ1YmRUB7MM" %}

## Preparativi

1. TronLink, o un qualsiasi portafoglio browser che inietti l'oggetto di TRON.
2. Il TRX o il token TRC-20 da inviare e la lista dei destinatari: bastano due colonne, indirizzo e importo.
3. Abbastanza TRX nel portafoglio: 30 TRX di commissione per lotto più l'energia di rete; oltre 200 indirizzi la lista viene spezzata in più lotti.
4. Rete "Mainnet". Il contratto dell'invio in blocco è deployato solo sulla mainnet: in testnet la funzione è disattivata.

## Procedura

### 1. Apri l'invio in blocco e collega il portafoglio

Apri la pagina: [https://tron.gtokentool.com/batchSender](https://tron.gtokentool.com/batchSender)

Clicca "Collega portafoglio" in alto a destra, autorizza TronLink e resta sulla rete "Mainnet".

<figure><img src="../.gitbook/assets/en-tron2-batch-connect.png" alt="Collegamento del portafoglio"><figcaption><p>In alto a destra controlla la rete e collega il portafoglio</p></figcaption></figure>

### 2. Scegli l'asset dell'airdrop

* **Indirizzo del token vuoto**: invii TRX nativo.
* **Indirizzo del contratto TRC-20**: invii quel token. Al primo invio devi prima autorizzare il contratto del batch per il totale del lotto; da lì una sola chiamata trasferisce il tuo importo riga per riga, senza firmare un indirizzo alla volta.

<figure><img src="../.gitbook/assets/en-tron2-batch-asset.png" alt="Scelta dell'asset"><figcaption><p>Lascia vuoto per TRX, inserisci l'indirizzo del contratto per TRC-20</p></figcaption></figure>

### 3. Prepara la lista dei destinatari

Due modi:

* Incolli direttamente nel campo, un indirizzo per riga.
* Carichi un file CSV, TXT o XLSX. Al foglio bastano due colonne, indirizzo e importo; il vecchio formato `.xls` non è supportato, quindi salva in `.xlsx` o CSV.

In pagina trovi il modello da scaricare. Prima di calcolare il totale gli indirizzi duplicati vengono accorpati in un unico invio e mostrati in elenco.

<figure><img src="../.gitbook/assets/en-tron2-batch-address.png" alt="Preparazione della lista"><figcaption><p>Incolla la lista oppure carica CSV / TXT / XLSX</p></figcaption></figure>

### 4. Imposta gli importi

Con la lista pronta imposti l'importo in due modi:

* **Importo uniforme**: la stessa cifra per tutti, la inserisci e clicchi "Applica a tutti".
* **Casuale nell'intervallo**: indichi minimo e massimo e la distribuzione avviene riga per riga, con un massimo di 6 decimali.

L'importo deve rispettare i decimali del token.

<figure><img src="../.gitbook/assets/en-tron2-batch-amount.png" alt="Impostazione degli importi"><figcaption><p>Importo uniforme o casuale nell'intervallo</p></figcaption></figure>

### 5. Ricontrolla l'anteprima e i costi

L'"Anteprima abbinamenti" elenca riga per riga indirizzo e importo: controlla tutto prima di inviare.

I costi sono due:

* **Commissione di servizio**: 200 indirizzi al massimo per lotto, 30 TRX fissi.
* **Energia di rete**: stimata riga per riga con una dry-run on-chain; senza dati si parte da 32.000 di energia come base, più un 10% di margine.

Oltre 200 indirizzi la lista viene divisa automaticamente in lotti consecutivi, ognuno con 30 TRX di commissione.

<figure><img src="../.gitbook/assets/en-tron2-batch-fee.png" alt="Anteprima e costi"><figcaption><p>Controlla l'anteprima e i costi, poi clicca "Avvia airdrop"</p></figcaption></figure>

### 6. Firma e invia

Una lista richiede una sola conferma di firma. Clicca "Avvia airdrop" e conferma nella finestra di TronLink; in basso a destra la pagina mostra avanzamento e stato delle transazioni e, alla fine, puoi controllare i risultati riga per riga.

{% hint style="info" %}
Inviando TRC-20 autorizzi il contratto del batch solo per il totale di quel lotto: il resto del saldo nel portafoglio non viene toccato.
{% endhint %}

## Risultato e cose da sapere

* Se la pagina segnala successo e trovi la transazione su [TronScan](https://tronscan.org) tramite hash o indirizzo di destinazione, il lotto è on-chain.
* Ogni lotto arriva a 200 indirizzi; liste più lunghe vengono divise in più lotti, ognuno con 30 TRX di commissione.
* Gli indirizzi duplicati vengono accorpati prima del calcolo del totale, così nessuno riceve due volte lo stesso pagamento.
* L'invio in blocco funziona solo sulla mainnet: in testnet la funzione non è disponibile.
* L'energia di rete è stimata con la dry-run; il consumo reale è quello on-chain.

## Domande frequenti

### D: L'invio in blocco si paga per indirizzo?

**R:** No. Un lotto fino a 200 indirizzi costa 30 TRX più l'energia di rete di quel lotto; un altro lotto costa altri 30 TRX.

### D: Come vengono gestiti gli indirizzi duplicati?

**R:** Vengono accorpati in un unico invio prima del calcolo del totale e il risultato dell'accorpamento è mostrato in pagina.

### D: Quanti indirizzi posso inviare al massimo?

**R:** 200 per lotto. Liste più lunghe vengono divise automaticamente in lotti consecutivi, ciascuno con 30 TRX di commissione.

### D: Perché in testnet l'invio in blocco non funziona?

**R:** Perché il contratto del batch è deployato e configurato solo sulla mainnet: in testnet la funzione è chiusa.

### D: Devo consegnare la chiave privata alla piattaforma?

**R:** No. Dopo aver collegato il portafoglio firmi con il tuo portafoglio e la piattaforma non conserva chiavi private.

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
