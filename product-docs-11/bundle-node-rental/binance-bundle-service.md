---
description: >-
  Integra l’API Bundle Binance/BSC di GTokenTool—simile a Jito su Solana,
  anti-MEV con tip, 0.001 BNB per hash.
icon: book
---

# Guida all’integrazione del Bundle Binance

GTokenTool offre un servizio simile a Jito su Solana. Aggiungendo un tip puoi raggruppare le transazioni e contribuire a contrastare i bot sandwich. Ogni hash costa solo 0.001 BNB. Di seguito la guida pratica.

## Parametri della richiesta

Abbiamo semplificato il payload. Per inviare una transazione bundle bastano due parametri—semplice e veloce.

`txs` può contenere fino a 50 metadati di transazione.

`maxBlockNumber` può essere impostato al massimo 100 blocchi dopo il blocco corrente e non può essere inferiore al blocco corrente.

URL della richiesta: https://bundle.gtokentool.com/sendBundleWithoutKey

| Parametro      | Obbligatorio | Formato   | Esempio                   | Note                                                                                                                                                                                     |
| -------------- | ------------ | --------- | ------------------------- | ---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| txs            | Sì           | string\[] | \["SIGNED\_RAW\_TX\_HEX"] | Metadati di raw tx firmate Nota: la prima raw tx deve trasferire al nostro indirizzo. Prezzo: 0.001 BNB per transazione. Indirizzo delle fee: 0x3Dc20503e9E423201685AeE8687c94b6C4f8D846 |
| maxBlockNumber | Sì           | uint64    | 39177941                  | Numero massimo di blocco fino a cui questo bundle resta valido                                                                                                                           |

### Esempio di richiesta <a href="#qing-qiu-shi-li" id="qing-qiu-shi-li"></a>

**Raw Bundle**

```
{
  "txs": ["SIGNED_RAW_TX_HEX"],
  "maxBlockNumber": 39177941
}
```

Invia questo JSON all’endpoint sopra con `Content-Type: application/json`.

### Esempio di risposta <a href="#fan-hui-shi-li" id="fan-hui-shi-li"></a>

**Successo**

```
{"jsonrpc":"2.0","id":1,"result": "0x11111111..."}
```

**Errore**

```
{"jsonrpc":"2.0","id":1,"jsonerror":{"code":-38000,"message":"nonce too low"}}
```

1.Domande frequenti: messaggio `nonce too low`

Causa: quando lo stesso indirizzo usa più servizi di binding insieme (es. approve + acquisto), ogni transazione necessita di un nonce diverso.

### 🤝 Collegati a GTokenTool <a href="#lian-jie-gtokentool" id="lian-jie-gtokentool"></a>

* **💬 Community Telegram**: [Entra nel gruppo ufficiale](https://t.me/gtokentool)
* **🐦 Twitter (X)**: [Seguici per gli aggiornamenti](https://x.com/gtokentool)
* **📚 Documentazione ufficiale**: [Consulta i docs GitBook](https://docs.gtokentool.com/it)
* **💻 Open source**: [Repository GitHub](https://github.com/Gtokentool/docs/blob/master/SUMMARY.md)
* **📺 Tutorial video**: [Iscriviti su YouTube](https://www.youtube.com/@GTokenTool)

> ⚠️ Avviso sui rischi e disclaimer
>
> GTokenTool si riserva il diritto di modificare, cambiare o annullare questo avviso in qualsiasi momento, a propria esclusiva discrezione e per qualsiasi motivo, senza preavviso.
>
> Le informazioni sopra sono solo di riferimento. GTokenTool non raccomanda né garantisce alcun asset virtuale, prodotto o promozione su questa piattaforma. I prezzi degli asset virtuali sono molto volatili e il trading comporta rischi elevati. **Investi con prudenza.**
