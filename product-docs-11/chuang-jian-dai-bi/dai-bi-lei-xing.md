---
description: Le differenze tra i 7 tipi di token di GTokenTool (standard, dividendi black hole, ritorno marketing, dividendi ai possessori, dividendi LP, interessi composti, dividendi NFT) e come scegliere quello giusto.
---

# Tipi di token (7)

Scegli il tipo una volta sola, in "Scegli il tipo di token" nella pagina di creazione: da lì dipendono il meccanismo di scambio e la struttura delle commissioni del contratto. Se scegli quello sbagliato devi rifare il deploy, quindi controlla prima la tabella qui sotto.

## Tutorial video

{% embed url="https://youtu.be/ez5duspVQEc" %}

| Tipo | Come funziona | A chi serve | Costo su BSC | Da sapere |
| --- | --- | --- | --- | --- |
| [Token standard](../evm/start/duo-lian-zhi-chi.md) | Nessuna imposta sulle transazioni e nessun meccanismo extra: contratto pulito | Progetti che vogliono un contratto generico e gestirsi l'operatività da soli | 0.05 BNB | Portafogli, DEX e block explorer lo trattano come token standard |
| [Dividendi black hole](black-hole-dividends.md) | Le commissioni di transazione finiscono nell'indirizzo black hole e vengono bruciate, diventando peso per i dividendi ai possessori | Chi punta su un modello deflazionistico e vuole restituire i volumi ai possessori | 0.01 BNB; 0.25% trattenuto a ogni transazione | Logica complessa e gas più alto: sconsigliato sulle chain dove il gas costa |
| [Ritorno marketing](liquidity-generator-token.md) | L'imposta rientra nel portafoglio marketing e serve a riacquistare e rimpinguare la liquidità | Chi ha un budget promozionale di lungo periodo e bisogno di fondi operativi continui | 0.05 BNB | Le aliquote di acquisto e di vendita si impostano separatamente |
| [Dividendi ai possessori](baby-token.md) | L'imposta viene distribuita ai possessori in un token principale, in proporzione alla quota detenuta | Progetti di community, chi vuole premiare chi tiene a lungo | 0.05 BNB | Si possono fissare soglia di accesso e possesso minimo; gas più alto |
| [Pool (dividendi LP)](add-pool-lp-dividend-token.md) | L'imposta viene distribuita in proporzione ai possessori di LP | Chi vuole una pool più profonda e slippage più basso | 0.05 BNB | Serve che gli utenti aggiungano prima liquidità, altrimenti non c'è LP da remunerare |
| [Interessi composti](interest-bearing-token.md) | Il saldo in portafoglio si capitalizza da solo e cresce con il tempo | Chi vuole incentivare il possesso di lungo periodo senza vendite rapide | 0.05 BNB | I parametri si cambiano prima dell'avvio, poi si bloccano; con la capitalizzazione spenta non maturano interessi e si può attivare dopo |
| [Dividendi NFT + LP](nft-dividend-token.md) | L'imposta va sia ai possessori di NFT sia ai fornitori di liquidità | Community NFT già avviate che vogliono legare NFT e token | 0.05 BNB | Serve un contratto NFT già pronto; si può regolare il peso dei dividendi NFT e LP |

I prezzi in tabella sono quelli del token standard su BSC. Su ETH, Base e Arbitrum sono 0.02 ETH, su X Layer 0.2 OKB, su Core 1 CORE; per le altre chain e per gli altri tipi fanno fede i valori mostrati nella pagina di creazione. Il gas on-chain è sempre a parte. Quali dei 7 tipi sono davvero selezionabili su ogni chain lo dice la pagina di creazione.

## Come scegliere: tre domande

1. **Ti serve un'imposta sulle transazioni?** Se no, prendi il token standard: contratto più semplice e meno vincoli quando poi colleghi gli strumenti.
2. **A chi va quell'imposta?** Ai possessori → dividendi ai possessori; alla promozione → ritorno marketing; alla pool → dividendi LP; alla deflazione → dividendi black hole.
3. **Hai altri asset?** Con una community NFT puoi aggiungere i dividendi NFT; se ti interessa la crescita per capitalizzazione, scegli gli interessi composti.

## Lo 0.25% non è un prelievo della piattaforma

Lo 0.25% che il token black hole trattiene sul volume delle transazioni lo applica il contratto del token, ed è una cosa diversa dalla commissione di servizio della piattaforma: quella si paga una sola volta, al deploy. Gli importi esatti sono nella pagina [Commissioni di servizio](../fu-wu-fei-yong.md).

## Domande frequenti

### D: Se scelgo un tipo con imposta, posso cambiare l'aliquota dopo?

Dipende dal contratto del tipo scelto: se espone un punto di modifica, la pagina di creazione lo indica. Se non c'è, l'aliquota resta fissata al momento del deploy.

### D: Quando si bloccano i parametri del token con interessi composti?

Prima di avviare la capitalizzazione puoi cambiare i parametri di distribuzione; una volta avviata si bloccano e non si toccano più. Spegnerla ferma solo la maturazione degli interessi, e più avanti puoi riaccenderla.

### D: Sulla stessa chain posso emettere un token standard e uno con dividendi?

Sì: sono due deploy separati, ottieni due contratti indipendenti e ognuno paga la sua commissione di servizio.

### D: Come combino tipo e chain?

I tipi valgono su tutte le chain EVM e la procedura è la stessa. Prima scegli il tipo qui, poi passa a [Creare un token su ogni chain](biao-zhun-dai-bi/README.md) per scegliere chain e punto di ingresso.

