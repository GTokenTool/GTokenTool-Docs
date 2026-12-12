---
description: Invia token da un solo indirizzo a più destinatari in una volta. Importa un file CSV e scegli importi uguali o diversi, con più trasferimenti in un'unica transazione e fino al 90% di gas risparmiato.
---

# Invio in blocco / airdrop

Lo strumento di invio in blocco è pensato per sviluppatori e team di progetto che devono distribuire token spesso e in grandi quantità. Con un'interfaccia essenziale, in un minuto si va dall'importazione degli indirizzi alla conferma del trasferimento.

## Tutorial video

{% embed url="https://youtu.be/_h8hc6uVms8" %}

## Preparativi

* Connetti il portafoglio e controlla la rete, con la moneta nativa per gas e commissione di servizio.
* Prepara l'asset da inviare: lascia vuoto l'indirizzo del token per inviare la moneta nativa, oppure inserisci l'indirizzo di un token ERC-20 / BEP-20.
* Prepara indirizzi e importi: un file CSV / TXT, oppure incolla direttamente "indirizzo,importo", una riga per voce.
* Commissione di servizio 0,01 nella moneta nativa ogni 200 indirizzi, addebitata per batch.

## Passaggi

### 1. Connetti il portafoglio

Apri [Invio in blocco](https://gtokentool.com/sendertoken?chainId=56), connetti il portafoglio e controlla la rete.

<figure><img src="../.gitbook/assets/en-batch2-send-connect.png" alt=""><figcaption><p>Connetti il portafoglio e controlla la rete</p></figcaption></figure>

### 2. Compila destinatari e lista

Se lasci vuoto l'indirizzo del token invii la moneta nativa; con un indirizzo ERC-20 viene prima fatta un'autorizzazione sull'importo totale. Indirizzi e importi si possono caricare da CSV/TXT o incollare direttamente, una riga per voce.

<figure><img src="../.gitbook/assets/en-batch2-send-list.png" alt=""><figcaption><p>Compilati indirizzi e importi, a destra compare quante voci sono valide</p></figcaption></figure>

### 3. Controlla la commissione e invia

Oltre 200 indirizzi la lista viene divisa in batch automaticamente e la commissione si paga per batch; controllato l'importo, clicca invia e conferma nel portafoglio batch per batch.

<figure><img src="../.gitbook/assets/en-batch2-send-submit.png" alt=""><figcaption><p>Controlla la commissione e invia</p></figcaption></figure>

## Risultati e cose da sapere

* Ogni batch contiene al massimo 200 indirizzi; oltre quella soglia la lista viene divisa e serve una conferma per batch.
* Il token ERC-20 viene autorizzato solo nel primo batch e poi riusato; la moneta nativa non richiede autorizzazione.
* La commissione si paga per batch, non dipende dal numero di indirizzi; il gas è a parte.
* Prima dell'invio indirizzi e importi vengono validati: i formati sbagliati sono segnalati prima del pagamento.

## Domande frequenti

### D: Cos'è l'invio in blocco?

**R:** Un modo per inviare token a molti indirizzi in una sola volta, efficiente e con meno gas.

### D: Come si calcolano le commissioni?

**R:** Ogni 200 indirizzi servono 0,01 BNB, meno di un trasferimento singolo.

### D: Posso inviare BNB?

**R:** Sì, l'invio in blocco funziona sia con i token sia con BNB.

### D: Se un invio fallisce torna indietro?

**R:** Gli importi falliti vengono restituiti automaticamente; la parte già riuscita resta inviata.

GTokenTool è uno strumento di automazione on-chain per Solana, efficiente e sicuro, pensato per distribuire SOL e token SPL in grandi quantità su più indirizzi senza scrivere codice.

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

