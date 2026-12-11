---
description: I messaggi di Program Error più frequenti su Solana e in GTokenTool, con le relative soluzioni.
---

# Errori comuni on-chain su Solana

Gli errori on-chain nascono quasi sempre dal fallimento di una specifica istruzione. Nell'`Instruction #N Failed` di portafoglio o pagina, N è il numero dell'istruzione che ha fallito; qui raccogliamo i casi più frequenti.

## Preparativi

1. Copia il testo completo dell'errore, numero di istruzione compreso.
2. Apri la firma della transazione su [Solscan](https://solscan.io) e leggi i log.
3. Verifica di essere sulla Mainnet e che il portafoglio abbia saldo sufficiente.

## Errori frequenti

### Account is frozen

**Significato:** il conto token è congelato. Se l'autorità di congelamento non è stata rinunciata, chi la detiene può congelare l'ATA e impedire trasferimenti e scambi.

**Cosa fare:** se sei tu l'emittente, controlla di non aver congelato per errore; se è congelato il conto della controparte, lo scambio non può avvenire. Dopo l'emissione, se vuoi andare su un DEX, di solito devi rinunciare all'autorità di congelamento.

### Instruction #N Failed - InvalidInput / null

**Significato:** i parametri dell'istruzione N non sono validi oppure l'input è vuoto.

**Cosa fare:** controlla indirizzo del token, quantità, tipo di pool, slippage e orario di apertura; aggiorna la pagina e riprova; non inviare sulla mainnet indirizzi del testnet.

### insufficient funds

**Significato:** saldo insufficiente (SOL o un token SPL).

**Cosa fare:** aggiungi SOL (commissione di servizio + rent + commissione prioritaria) o la quantità di token necessaria e invia di nuovo.

### Ordine di controllo per gli altri casi

1. Cambia RPC ufficiale o riprova più tardi (con la rete congestionata è facile andare in timeout).
2. Svuota la cache del sito (vedi [Pulire la cache di Chrome](../auxiliary-tutorial/gu-ge-liu-lan-qi-qing-chu-huan-cun-jiao-cheng.md)).
3. Verifica di aver scelto il tipo di pool giusto (con il DEX sbagliato la pagina dice che non ci sono posizioni).
4. Quando scrivi nel gruppo Telegram allega la **firma della transazione** e uno screenshot.

## Domande frequenti

### D: I numeri #3, #5 nell'errore hanno un significato fisso?

**R:** Il numero indica solo l'ordine dell'istruzione: per capire la causa devi leggere i log del programma di quella istruzione, il numero da solo non basta.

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
