---
description: Creare un token su qualsiasi chain EVM con il bytecode distribuito direttamente dal portafoglio, la soluzione per le chain nuove e di nicchia non ancora integrate nel sito principale.
---

# Creare token su qualsiasi chain

La pagina di creazione del sito principale copre solo le reti più usate. Se la tua chain non è in elenco, usa [token.gtokentool.com](https://token.gtokentool.com/): qui non passi dal contratto della piattaforma, il bytecode va direttamente al tuo portafoglio, quindi funziona con qualsiasi chain EVM su cui riesci a spostarti.

## Differenze con la pagina del sito principale

| | Creare token su qualsiasi chain | Pagina del sito principale |
| --- | --- | --- |
| Reti supportate | Qualsiasi chain EVM su cui riesci a passare con il portafoglio | Le reti più usate già integrate |
| Modalità del token | Token standard, token con sole commissioni | 7 tipi di token |
| Deploy | Il bytecode lo distribuisce il portafoglio | Deploy dalla pagina della piattaforma |
| A chi serve | Chain nuove, chain di nicchia, reti di test | Progetti normali sulle chain più usate |

## Preparativi

1. Un portafoglio EVM, con RPC e chainId della rete di destinazione già aggiunti.
2. La moneta nativa della rete di destinazione, per pagare il deploy e il gas on-chain. La FEE in alto nella pagina mostra il costo di questo deploy e si vede dopo aver connesso il portafoglio.
3. I dati del token: nome, simbolo, decimali (predefiniti 18), offerta totale e indirizzo dell'amministratore.

## Passaggi

### 1. Apri la pagina e connetti il portafoglio

Apri [token.gtokentool.com](https://token.gtokentool.com/), clicca "Connetti portafoglio" in alto a destra e passa nel portafoglio alla rete su cui vuoi fare il deploy. La voce "Rete attuale" in alto nella pagina mostra la rete del portafoglio.
<figure><img src="../.gitbook/assets/en-any-connect-2026-12.png" alt=""><figcaption><p>Dopo la connessione in alto compaiono l'indirizzo, la FEE e la rete attuale, sopra l'area di creazione</p></figcaption></figure>


### 2. Scegli la modalità del token

- **Token standard**: solo nome, simbolo, decimali, offerta totale e proprietario, contratto pulito.
- **Token con sole commissioni**: al token standard aggiunge imposta marketing, imposta di burn e portafoglio marketing.
<figure><img src="../.gitbook/assets/en-any-mode-2026-12.png" alt=""><figcaption><p>Con "Token con sole commissioni" compaiono imposta marketing, imposta di burn e portafoglio marketing</p></figcaption></figure>


### 3. Compila i dati del token

Inserisci nome, simbolo, decimali, offerta totale e indirizzo dell'amministratore. Se hai scelto il token con sole commissioni, compila anche imposta marketing, imposta di burn e il portafoglio marketing che le riceve.

"Parametri open source" è chiuso per impostazione predefinita: aprilo solo se devi configurarli anche tu.
<figure><img src="../.gitbook/assets/en-any-form-2026-12.png" alt=""><figcaption><p>Compila nome, simbolo, decimali, offerta totale e indirizzo dell'amministratore</p></figcaption></figure>


### 4. Controlla i costi e fai il deploy

La sezione FEE mostra il costo di questo deploy, il gas on-chain è a parte. Controlla i dati e clicca "Crea token": nella finestra del portafoglio verifica rete e importo, poi conferma.
<figure><img src="../.gitbook/assets/en-any-tools-2026-12.png" alt=""><figcaption><p>Dopo il deploy puoi rinunciare alla proprietà del contratto da "Strumenti token"</p></figcaption></figure>


## Dopo il deploy

1. Copia l'indirizzo del contratto e controlla nome e offerta totale sul block explorer della rete di destinazione.
2. Nel portafoglio usa "Importa token" e incolla l'indirizzo del contratto per vedere il saldo.
3. Se vuoi che i siti di quotazioni mostrino l'icona, invia i dati come spiegato in [Come aggiungere un logo al token](../dai-bi-zen-me-shang-tou-xiang-logo.md).
4. In "Strumenti token", in basso nella pagina, inserisci l'indirizzo del token per rinunciare alla proprietà di quel contratto.
5. Per fare trading devi prima creare la liquidità, vedi [Liquidità e creazione della pool](../evm/liquidity/README.md).

## Risultato e cose da sapere

* Il deploy è completo quando la pagina restituisce la transazione e il block explorer della rete di destinazione trova l'indirizzo del contratto.
* La FEE è la commissione di deploy della piattaforma, il gas on-chain lo addebita la rete; per le diverse chain fa fede la FEE mostrata in pagina.
* Nome, simbolo, decimali e offerta totale, una volta scritti nel contratto, non si modificano.
* La rinuncia alla proprietà è irreversibile: falla solo quando sei sicuro di non dover più cambiare nulla.
* Emettere il token è solo il primo passo: prima di scambiarlo devi creare la pool e aggiungere liquidità.

## Domande frequenti

### D: Quali chain posso usare?

Tutte le reti EVM che riesci ad aggiungere e selezionare nel portafoglio, comprese le chain nuove e di nicchia non integrate nel sito principale. Le chain non EVM (Solana, TON, Sui, Tron) non stanno in questa pagina: ognuna ha il suo sito.

### D: Che differenza c'è con la pagina del sito principale?

Il sito principale è organizzato per reti integrate e 7 tipi di token, e il deploy lo esegue la pagina della piattaforma; la pagina per qualsiasi chain ha solo due modalità, token standard e token con sole commissioni, e il bytecode lo distribuisce direttamente il portafoglio: più adatta alle chain nuove.

### D: Quanto costa?

Il costo di questo deploy è nella sezione FEE della pagina: fa fede quello che vedi dopo aver connesso il portafoglio. Il gas on-chain lo addebita la rete ed è a parte.

### D: Dopo il deploy posso cambiare nome o offerta totale?

No. Nome, simbolo, decimali e offerta totale, una volta scritti nel contratto, non si modificano: controlla bene prima di inviare.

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
