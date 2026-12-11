---
description: Cos'è il rent di un account Solana, perché è rimborsabile e come si lega ad ATA e commissioni degli strumenti.
---

# Rent su Solana

Solana usa gli account per conservare i dati. Occupare spazio richiede un deposito di **rent**, espresso in SOL; l'importo dipende dalla dimensione dei dati dell'account.

## Punti chiave

* Quando ricevi per la prima volta un nuovo mint, di solito viene creato in automatico l'**ATA (associated token account)**, che blocca circa **0.00204 SOL** di rent (l'importo esatto dipende da rete e tipo di account).
* Nella maggior parte dei casi, **chiudendo l'account il rent torna** al proprietario.
* Strumenti come il [recupero del rent](../wallet-management/rent-withdrawal.md) di GTokenTool analizzano e chiudono i conti token non più necessari per riprendere il rent (con commissione di servizio a parte).

## Differenza rispetto alla commissione di servizio

* **Rent**: deposito per lo spazio occupato on-chain, rimborsabile (alla chiusura).
* **Commissione di servizio**: il prezzo dello strumento, come indicato in ogni pagina.
* **Commissioni di rete**: quanto si paga alla rete per ogni transazione.

## Domande frequenti

### D: Perché creare un pool o un mercato richiede subito tanti SOL?

**R:** Oltre alla commissione di piattaforma bisogna creare più account di programma e pagarne il rent (per esempio la coda OpenBook e l'account del pool). Non è il "miner che ricarica il prezzo": è il costo di creazione degli account.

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
