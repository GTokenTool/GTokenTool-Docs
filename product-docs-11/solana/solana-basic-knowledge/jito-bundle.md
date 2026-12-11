---
description: Come il Jito Bundle fa eseguire più transazioni in modo atomico e a cosa serve in GTokenTool.
---

# Jito bundle

## Cos'è un Jito Bundle?

Un Jito Bundle raggruppa più transazioni e cerca di eseguirle in ordine e in modo **atomico**: le transazioni del pacchetto vanno on-chain tutte insieme come previsto, oppure, nei casi di fallimento, si evita la situazione in cui "metà sono andate a buon fine" (fa fede comunque l'esito del validatore o del costruttore di blocchi).

Un esempio semplice: se "creare liquidità + comprare" stanno nello stesso bundle, cala il rischio che vengano sandwichate o infilate da altre operazioni mentre sarebbero separate.

## Come si lega a GTokenTool

1. **Mancia a validatori e costruttori**: aumenta la priorità di inclusione.
2. **Strategie in più passaggi**: negli strumenti che creano il pool, comprano o fanno trasferimenti intermedi dopo l'emissione, se la pagina offre un'opzione Jito puoi attivarla seguendo le indicazioni.
3. **Non è una garanzia**: con parametri sbagliati, saldo insufficiente o permessi dell'account errati il bundle fallisce come tutto il resto; quando fallisce di solito non si paga la commissione di servizio, ma un costo di rete può comunque esserci.

## Domande frequenti

### D: Tutte le operazioni di GTokenTool passano da Jito?

**R:** No. Solo alcuni strumenti e modalità lo offrono: guarda se in pagina compare la mancia del bundle o un interruttore legato a Jito.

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
