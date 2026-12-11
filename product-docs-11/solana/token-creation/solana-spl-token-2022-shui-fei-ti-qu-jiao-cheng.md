---
description: Con il portafoglio che detiene l'autorità di prelievo, incassa nel proprio account le commissioni trattenute negli account dei possessori dai token Token-2022.
---

# Prelevare le commissioni di un token SPL Token-2022

Nei token Token-2022 con l'estensione transfer fee, la commissione applicata a ogni trasferimento non arriva subito a destinazione: resta trattenuta nei vari account che possiedono il token. Lo strumento di prelievo scansiona questi importi trattenuti e li trasferisce nel token account del portafoglio che detiene l'autorità di prelievo.

Lo strumento funziona solo con token Token-2022 che hanno l'estensione transfer fee. Per i token SPL standard, i token più vecchi e i Token-2022 senza estensione delle commissioni, la pagina segnala già al caricamento dell'indirizzo che il token non è supportato: non trattengono commissioni, quindi non c'è nulla da incassare. Per creare un token con commissioni vedi [Creare un token SPL Token-2022 con commissioni](token-2022-creation.md).

## Preparativi

Prima di iniziare verifica due cose:

* **Il portafoglio collegato deve essere l'attuale autorità di prelievo del token** (withdraw withheld authority). Se l'autorità è stata rinunciata o non è mai stata impostata, le commissioni trattenute non si possono sbloccare e restano negli account dei possessori; anche la configurazione della tassa di trasferimento si può modificare solo con il portafoglio che detiene l'autorità.
* **Nel portafoglio servono almeno 0.052 SOL.** Lo strumento deve pagare prima commissioni di rete e priority fee per avviare la scansione, mentre la commissione di servizio di 0.05 SOL viene aggiunta all'ultima transazione di prelievo.

## Procedura

### 1. Scegli il token

Apri "Prelievo commissioni" e scegli un Token-2022 dall'elenco dei token del portafoglio, oppure incolla direttamente l'indirizzo del token. La pagina legge il mint on-chain e verifica se ha la configurazione della tassa di trasferimento.

<figure><img src="../../.gitbook/assets/en-soltokb-fee-address.png" alt=""><figcaption><p>Inserimento di un token Token-2022</p></figcaption></figure>

### 2. Collega il portafoglio che detiene l'autorità di prelievo

Collega il portafoglio con l'autorità di prelievo. L'indirizzo dell'autorità mostrato in pagina deve coincidere con quello del portafoglio collegato.

<figure><img src="../../.gitbook/assets/image (290).png" alt=""><figcaption><p>L'indirizzo dell'autorità di prelievo coincide con quello del portafoglio collegato</p></figcaption></figure>

### 3. Scansiona e preleva

Clicca per avviare la scansione e conferma il prelievo. Lo strumento analizza gli importi trattenuti in tutti i token account del token (compresi i vault dei pool e gli account dei programmi), inserisce nelle transazioni solo gli account con importi maggiori di 0 e mostra quanti account ha trovato.

<figure><img src="../../.gitbook/assets/image (294).png" alt=""><figcaption><p>Avvio della scansione e del prelievo</p></figcaption></figure>

* Ogni transazione contiene al massimo 30 account; tutte le transazioni condividono un unico blockhash, vengono firmate una volta e inviate in sequenza, con conferma una per una.
* Le commissioni trattenute arrivano nell'associated token account del token intestato a te. Se l'account non esiste viene creato nella prima transazione, con un rent di circa 0.00204 SOL che puoi recuperare chiudendo l'account.
* Alla fine la pagina mostra il link all'ultima transazione.

## Come leggere il risultato

* Il prelievo non minta nuovi token e non cambia la supply: le commissioni sono già state addebitate al pagatore a ogni trasferimento, il prelievo si limita a spostare gli importi trattenuti nel tuo account.
* La quantità reale può non coincidere con "volume della transazione × aliquota": l'aliquota dipende dai basis point e dal tetto per singola transazione, e l'importo trattenuto è la somma di più trasferimenti, anche a cavallo di una variazione dell'aliquota.
* Il messaggio "Nessuna commissione da prelevare" di solito significa che dopo l'attivazione della tassa non ci sono ancora stati trasferimenti, oppure che hai già prelevato. Anche i trasferimenti verso pool o account di programmi pagano la tassa e finiscono tra gli importi trattenuti.
* Non puoi prelevare le commissioni su un altro portafoglio: la transazione di prelievo è firmata dal portafoglio che detiene l'autorità e arriva solo nel suo token account. Per incassare su un altro indirizzo devi prima trasferirgli l'autorità di prelievo.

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
