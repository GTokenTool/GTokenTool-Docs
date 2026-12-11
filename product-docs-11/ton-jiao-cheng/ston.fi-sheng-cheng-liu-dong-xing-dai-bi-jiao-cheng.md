---
description: "Aggiungere liquidità su STON.fi a un token TON e generare LP Token: tutti i passaggi."
---

# Creare token di liquidità STON.fi

STON.fi è uno dei principali exchange decentralizzati AMM su TON: permette di creare pool, aggiungere e rimuovere liquidità con TON e qualsiasi Jetton. Dopo aver aggiunto liquidità ricevi LP Token che rappresentano la tua quota nel pool; le commissioni generate dagli scambi si riflettono nel valore degli LP Token.

Questa guida segue l'ordine "collega il portafoglio → scegli il token → inserisci la quantità → conferma" e mostra il flusso completo per aggiungere liquidità su STON.fi e generare LP Token.

## Preparativi

1. Un portafoglio TON: Tonkeeper ([installazione](https://docs.gtokentool.com/ton-jiao-cheng/tonkeeper-qian-bao-an-zhuang-jiao-cheng)), OpenMask o MyTonWallet.
2. TON sulla mainnet per il gas, meglio almeno 5–10 TON.
3. La coppia di token con cui vuoi fornire liquidità, con i due lati di valore più o meno uguale.
4. Controlla indirizzo del contratto e quantità del token: creare il pool costa di solito circa 1,7 TON in più oltre al gas, quindi nel portafoglio servono almeno 2,7 TON per inviare la transazione.
5. Sicurezza: scarica i portafogli solo dai canali ufficiali, prova prima con importi piccoli e solo dopo muovi cifre importanti; tieni la frase di recupero offline.

## Procedura

### 1. Collega il portafoglio

Apri il sito ufficiale di STON.fi: [https://app.ston.fi/pools](https://app.ston.fi/pools) e clicca `Connect Wallet` in alto a destra per collegare il portafoglio.

<figure><img src="../.gitbook/assets/en-ton2-ston-pools.png" alt=""><figcaption></figcaption></figure>

Compare un elenco di portafogli: scegli Tonkeeper e nella finestra dell'estensione conferma il collegamento.

<figure><img src="../.gitbook/assets/en-ton2-ston-connect.png" alt=""><figcaption></figcaption></figure>

<figure><img src="../.gitbook/assets/en-ton2-ston-tonkeeper.png" alt=""><figcaption></figcaption></figure>

<figure><img src="../.gitbook/assets/4 (24).png" alt=""><figcaption></figcaption></figure>

### 2. Genera la liquidità

Clicca `Add liquidity` in pagina e scegli il token con cui vuoi aggiungere liquidità.

<figure><img src="../.gitbook/assets/en-ton3-ston-addliquidity.png" alt=""><figcaption></figcaption></figure>

Inserisci l'indirizzo del contratto del token e stabilisci la quantità da aggiungere.

<figure><img src="../.gitbook/assets/en-ton2-ston-addliquidity.png" alt=""><figcaption></figcaption></figure>

### 3. Conferma la transazione

Se tutto è corretto clicca `Confirm`: si apre il portafoglio e confermi.

## Risultato e cose da sapere

* Dopo la conferma, se nella pagina del pool vedi i corrispondenti LP Token, la liquidità è stata aggiunta.
* Creare il pool costa di solito circa 1,7 TON in più oltre al gas; nel portafoglio servono almeno 2,7 TON per inviare la transazione.
* Il valore degli LP Token segue la proporzione degli asset nel pool, cosa normale per un pool AMM, impermanent loss compreso; le commissioni guadagnate si riflettono nella crescita del valore degli LP Token e STON.fi non le mostra a parte.
* Se preferisci non operare direttamente su STON.fi, il sito TON di GTokenTool offre strumenti di liquidità con 2 TON per operazione di commissione di servizio e gas on-chain a parte: [Creare liquidità](https://ton.gtokentool.com/fluidity/create) · [Aggiungere liquidità](https://ton.gtokentool.com/fluidity/add) · [Rimuovere liquidità](https://ton.gtokentool.com/fluidity/remove) · [Bruciare liquidità](https://ton.gtokentool.com/fluidity/burn)

## Domande frequenti

### D: Su STON il token non ha l'immagine, come mai?

**R:** Per entrare nell'elenco predefinito di STON e ottenere l'immagine bisogna completare la richiesta e avere più di 10.000 USD di liquidità nel pool. Modulo di richiesta: [https://docs.google.com/forms/d/e/1FAIpQLScGTZjf5DVRutqykFKF477MHoFS9-qzPhkdbOKmo_hZn66FVA/viewform](https://docs.google.com/forms/d/e/1FAIpQLScGTZjf5DVRutqykFKF477MHoFS9-qzPhkdbOKmo_hZn66FVA/viewform)

### D: Creando la liquidità mi dice che il saldo non basta?

**R:** Creare un pool su STON costa circa 1,7 TON in più oltre al gas: nel portafoglio servono almeno 2,7 TON per inviare la transazione.

### D: Su STON si pagano commissioni per fare trading?

**R:** Ogni operazione costa lo 0,3%: lo 0,2% va ad aumentare il pool e viene pagato ai fornitori di liquidità, lo 0,1% al protocollo STON.fi.

### D: Perché il valore dei miei LP Token cambia?

**R:** È normale nei pool AMM: il valore segue la proporzione degli asset nel pool e include l'impermanent loss.

### D: Ho aggiunto liquidità ma non vedo guadagni?

**R:** I guadagni si riflettono nella crescita del valore degli LP Token; STON.fi non mostra le commissioni separatamente.

### D: Qual è la liquidità minima da aggiungere?

**R:** In teoria non c'è un minimo, ma con commissioni di gas troppo alte rispetto all'importo non conviene: meglio almeno 10 TON di valore.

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
