---
description: L'ingresso Raydium apre lo stesso strumento di capitalizzazione, con DEX predefinito Raydium AMM.
---

# Bot volume Raydium

L'ingresso Raydium apre lo stesso strumento "Capitalizzazione": cambiano solo la navigazione a sinistra, che mostra Raydium, il pannello a destra con "Questo modulo · Area Raydium" e il DEX predefinito, che è Raydium AMM. Il titolo della pagina resta "Capitalizzazione" e le quattro modalità, l'elenco portafogli e il registro funzionano come dall'ingresso Jup. Coppie, modalità e costi sono descritti in dettaglio nella [guida al bot volume](jup-volume-bot.md).

## Video dimostrativo

{% embed url="https://youtu.be/y7C-xqEpGKQ" %}

## Preparativi

1. Un computer o un telefono con un portafoglio Solana installato ([come installare Phantom](../auxiliary-tutorial/phantom-wallet-installation.md)).
2. L'indirizzo del token di destinazione e il portafoglio che eseguirà le operazioni.
3. I portafogli importati devono avere SOL per commissione di servizio, commissioni di rete e commissione prioritaria; per i buy servono anche token di base sufficienti.
4. I costi sono gli stessi dell'ingresso Jup: **0.001 SOL per ogni operazione di portafoglio** (**0.0001 SOL** per i membri), più commissioni di rete, commissione prioritaria, costi del venue e slippage.
5. Durante l'esecuzione la pagina deve restare aperta.

## Procedura

### 1. Entra nella capitalizzazione dall'ingresso Raydium

Apri l'ingresso Raydium: [https://sol.gtokentool.com/zh-CN/market/jupMarket?dex=0](https://sol.gtokentool.com/zh-CN/market/jupMarket?dex=0)

Verifica che la navigazione a sinistra sia Raydium, che il pannello a destra dica "Questo modulo · Area Raydium" e che il "DEX" sia Raydium AMM. Clicca **Connect** in alto a destra e verifica che la rete sia **Solana Mainnet** e la lingua quella corretta. Gli screenshot di questa guida mostrano lo stato vuoto senza portafoglio collegato.

<figure><img src="../../.gitbook/assets/en-solmkt-raydium-enter.png" alt="Ingresso Raydium della capitalizzazione, DEX predefinito Raydium AMM"><figcaption><p>Dall'ingresso Raydium il titolo resta "Capitalizzazione" e il DEX predefinito è Raydium AMM</p></figcaption></figure>

<figure><img src="../../.gitbook/assets/en-solmkt-raydium-token-pair.png" alt="Coppia con DEX predefinito Raydium AMM"><figcaption><p>La sezione coppia è la stessa dell'ingresso Jup: cambia solo il DEX predefinito, Raydium AMM</p></figcaption></figure>

In pagina non esistono RaydiumV2, RaydiumV3 né un controllo separato "tipo di pool". Se vuoi cambiare pool nella famiglia Raydium, scegli Raydium AMM, Raydium CPMM o Raydium CLMM nel "DEX". L'elenco completo delle 11 voci e la discrepanza tra la nota in pagina su "Raydium Auto" e il menu a tendina sono descritti nella [guida al bot volume](jup-volume-bot.md).

### 2. Scegli la coppia, importa i portafogli e imposta la modalità

Come nella guida principale: in "Coppia" scegli token di destinazione e token di base, in "Elenco portafogli" clicca "Importa portafoglio" e poi scegli Pump, Dump, Volume di trading o Volume anti-sandwich. Vale anche l'avviso "Da leggere prima di usare": non alzare troppo lo slippage e non comprare troppo in fretta; se il token ha più pool, scegli il DEX corrispondente.

### 3. Clicca "Avvia" e lascia la pagina aperta

Anche nel "Registro esecuzione" i pulsanti sono "Avvia", "Ferma", "Svuota il registro" e "Controlla il pool di liquidità", con "Commissione: 0.001 SOL" a destra. Dopo "Avvia" lascia la pagina aperta e clicca "Ferma" quando devi finire. Questa guida non ha screenshot dei risultati e non usa "Controlla il pool di liquidità" né "Vendi tutto".

<figure><img src="../../.gitbook/assets/en-solmkt-raydium-logs.png" alt="Registro esecuzione: avvia, ferma, commissione 0.001 SOL"><figcaption><p>Il registro dell'ingresso Raydium è identico a quello Jup: commissione 0.001 SOL</p></figcaption></figure>

## Risultato e cose da sapere

* È l'ingresso Raydium dello stesso strumento "Capitalizzazione", non un altro prodotto. Il DEX predefinito è Raydium AMM, non PumpFun AMM.
* In pagina non esistono RaydiumV2, RaydiumV3 né un controllo separato "tipo di pool".
* Ogni operazione di portafoglio costa **0.001 SOL** di commissione di servizio (**0.0001 SOL** per i membri); a parte restano commissioni di rete, commissione prioritaria, costi del venue e slippage.
* Durante l'esecuzione la pagina deve restare aperta. Ogni operazione è una transazione on-chain reale.

## Domande frequenti

### D: Il vecchio indirizzo marketManagement dove porta adesso?

**R:** `https://sol.gtokentool.com/zh-CN/market/marketManagement` reindirizza all'ingresso Jup, `https://sol.gtokentool.com/zh-CN/market/jupMarket`. Per entrare dall'ingresso Raydium con Raydium AMM già selezionato usa `https://sol.gtokentool.com/zh-CN/market/jupMarket?dex=0`.

### D: Si può ancora scegliere Raydium V2 o V3?

**R:** Nell'interfaccia attuale non ci sono RaydiumV2, RaydiumV3 né un controllo separato "tipo di pool". Scegli direttamente Raydium AMM, Raydium CPMM o Raydium CLMM nel "DEX".

### D: Costi e modalità sono come nella guida Jup?

**R:** Sì. Le quattro modalità, l'elenco portafogli, il registro e i costi stanno nella stessa pagina. I passaggi completi sono nella [guida al bot volume](jup-volume-bot.md).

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
