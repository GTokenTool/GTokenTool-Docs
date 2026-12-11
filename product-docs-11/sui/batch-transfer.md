---
description: "Invio in blocco su Sui: da un portafoglio distribuisci SUI o token a molti indirizzi."
---

# Invio in blocco Sui

Gli strumenti di distribuzione in blocco di GTokenTool hanno quattro modalità: **uno-a-molti, molti-a-uno, molti-a-molti e trasferimento intermedio**. Questa guida spiega la più usata, "uno-a-molti": da un portafoglio invii SUI o token a molti indirizzi. Puoi incollare gli indirizzi o caricare una lista Excel / CSV / TXT, con importo uguale per tutti o casuale in un intervallo.

La commissione di servizio è di **2 SUI per operazione** (fa fede quanto mostra la pagina), il gas di rete è a parte.

## Video tutorial

{% embed url="https://www.youtube.com/watch?v=DC1uqo8N6UU" %}

## Preparativi

1. Installa Sui Wallet (oggi si chiama Slush): [Installare e usare Sui Wallet](sui-wallet-qian-bao-an-zhuang-shi-yong-jiao-cheng.md).
2. Abbastanza SUI nel portafoglio: oltre agli importi da inviare servono commissione e gas di rete.
3. La lista degli indirizzi di destinazione (uno per riga, con l'importo se vuoi).

## Procedura

### 1. Apri la pagina di invio in blocco

Invio in blocco: [https://sui.gtokentool.com/zh-CN/batchTool/batchTransfer/Token](https://sui.gtokentool.com/zh-CN/batchTool/batchTransfer/Token)

In alto a destra controlla che la rete sia "Mainnet" e clicca "Collega portafoglio". Il pannello "Questo modulo" a destra permette di passare tra le quattro modalità; quella attiva è "uno-a-molti".

<figure><img src="../.gitbook/assets/en-sui3-sui-header.png" alt="Collegamento del portafoglio in alto a destra"><figcaption><p>In alto a destra controlla la Mainnet e clicca "Collega portafoglio"</p></figcaption></figure>

### 2. Scegli il token da inviare

In "Destinatari dell'airdrop" clicca il token e scegli SUI o il token specifico; a destra vedi tipo di token, decimali e saldo del portafoglio.

<figure><img src="../.gitbook/assets/en-sui3-batch-airdrop-token.png" alt="Scelta del token dell'airdrop"><figcaption><p>Destinatari: scegli il token e controlla il saldo</p></figcaption></figure>

### 3. Inserisci gli indirizzi di destinazione

In "Indirizzo di destinazione" scrivi indirizzo e importo una riga per volta (`indirizzo,importo`), oppure:

* **Carica file**: importa Excel / CSV / TXT (due colonne: indirizzo e importo);
* **Incolla**: una riga per indirizzo, oppure separati da virgola o spazio;
* Se hai solo gli indirizzi, puoi prima riempire con "Importo uniforme" dal pannello di destra.

<figure><img src="../.gitbook/assets/en-sui3-batch-recipients.png" alt="Inserimento degli indirizzi"><figcaption><p>Indirizzi: carica un file o scrivi indirizzo e importo riga per riga</p></figcaption></figure>

### 4. Imposta l'importo

Nella sezione "Importo" scegli "Importo uniforme" o "Casuale nell'intervallo", inserisci il valore e clicca "Applica a tutti i N":

* **Importo uniforme**: tutti gli indirizzi ricevono la stessa quantità;
* **Casuale nell'intervallo**: per ogni indirizzo viene estratto un valore tra minimo e massimo.

<figure><img src="../.gitbook/assets/en-sui3-batch-amounts.png" alt="Impostazione dell'importo"><figcaption><p>Importo: uniforme o casuale nell'intervallo, poi applichi a tutti</p></figcaption></figure>

### 5. Invia e conferma nel portafoglio

Ricontrolla indirizzi e importi (le quantità devono corrispondere riga per riga agli indirizzi a sinistra), clicca il pulsante di invio e conferma nel portafoglio.

<figure><img src="../.gitbook/assets/en-sui3-batch-fee.png" alt="Costi e invio"><figcaption><p>Area costi: controlla totale e commissione prima di inviare</p></figcaption></figure>

## Risultato e cose da sapere

* Se la pagina segnala successo e la transazione si trova su Suiscan, il lotto è partito.
* La commissione è di **2 SUI per operazione** (fa fede la pagina), il gas di rete è a parte.
* Indirizzi e importi devono corrispondere riga per riga: se il numero non combacia la validazione fallisce.
* Puoi caricare liste Excel / CSV / TXT o incollare direttamente; prima di inviare ricontrolla gli indirizzi in pagina.
* Con molti indirizzi l'invio procede a lotti e devi confermare ogni lotto nel portafoglio.

## Domande frequenti

### D: Posso inviare importi diversi a ogni indirizzo?

**R:** Sì. Scrivi `indirizzo,importo` riga per riga, oppure usa "Casuale nell'intervallo" per generare importi diversi in blocco.

### D: Quali formati di lista sono supportati?

**R:** Incolla diretto, Excel, CSV e TXT; il foglio deve avere le colonne indirizzo e importo, e in pagina trovi il modello da scaricare.

### D: Dove sono le altre tre modalità?

**R:** Nel pannello "Questo modulo" a destra puoi passare a "molti-a-uno", "molti-a-molti" e "trasferimento intermedio".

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
